```
<#
.SYNOPSIS
    Convert flat EC2 instance JSON (instance_id, instance_type, ami_id,
    block_device_mappings, tags, etc.) into the JSON config schema used for
    the non-dev-managed server list.

.DESCRIPTION
    Same target schema as Convert-CsToJson.ps1, but reads from EC2-style
    JSON export instead of parsing CDK C# source. Accepts either a single
    instance object or a JSON array of instance objects.

.PARAMETER InputFile
    Path to the .json file containing one instance object or an array of them.

.PARAMETER OutputFile
    Output JSON file. If omitted, prints to stdout.

.EXAMPLE
    .\Convert-Ec2JsonToConfig.ps1 -InputFile instance.json
    .\Convert-Ec2JsonToConfig.ps1 -InputFile instances.json -OutputFile output.json

.NOTES
    Known gaps (fields this JSON doesn't contain, so they come out null):
      - AmiSsmParameter: source has the resolved ami_id, not the SSM parameter
        path. Raw ami_id is kept under "_ImageId" for reference.
      - Prefix, Role, ProjectId, AWSAccount, DomainName, AlarmEmail: not
        present in tags for this source, left null for manual fill-in
        (adjust the tag names below if your environment does have them).
      - ExtraDisks[].Mount (drive letter): not derivable from device_name
        alone (e.g. "xvdf" doesn't tell you it's E:). Left null.
      - ExtraDisks[].Label: same, left null.
#>

[CmdletBinding()]
param(
    [Parameter(Mandatory = $true, Position = 0)]
    [string]$InputFile,

    [Parameter(Position = 1)]
    [string]$OutputFile
)

# ---------------------------------------------------------------------------
# Default values used when a field can't be found in the JSON. Edit these as
# needed - set to $null to leave a field null instead of defaulting it.
# ---------------------------------------------------------------------------
$Defaults = @{
    Prefix            = $null
    OperatingSystem   = 'Windows'
    CreateAlb         = $false
    AlarmEmail        = $null
    AmiSsmParameter   = $null
    DomainName        = $null
    Role              = $null
    ProjectId         = $null
    AWSAccount        = $null
    ServerDescription = $null
    AvailabilityZone  = $null
    AWSInstanceType   = $null
    VolumeSize        = $null
    EncryptVolume     = $true
    ExtraDiskMount    = $null
    ExtraDiskLabel    = $null
    ServerAdmin       = $null
}

function Get-WithDefault {
    param($Value, [string]$Key)
    if ($null -ne $Value -and $Value -ne '') { return $Value }
    return $Defaults[$Key]
}

function Get-TagValue {
    <#
        $Tags may be:
          - a flat object/hashtable, e.g. { "Name": "server01", ... }
          - an AWS-style list of pairs, e.g. [ { "Key": "Name", "Value": "server01" }, ... ]
        Handles either shape so this works regardless of which one the source export uses.
    #>
    param($Tags, [string]$Name)
    if ($null -eq $Tags) { return $null }

    if ($Tags -is [System.Collections.IEnumerable] -and $Tags -isnot [string] -and $Tags -isnot [System.Collections.IDictionary]) {
        # Looks like an array - try the [{Key,Value}] shape
        foreach ($t in $Tags) {
            if ($t.Key -eq $Name) { return $t.Value }
            if ($t.key -eq $Name) { return $t.value }
        }
        return $null
    }

    # Flat object/hashtable shape
    if ($Tags -is [System.Collections.IDictionary]) {
        if ($Tags.Contains($Name)) { return $Tags[$Name] }
        return $null
    }
    $prop = $Tags.PSObject.Properties[$Name]
    if ($prop) { return $prop.Value }
    return $null
}

function Convert-InstanceToConfig {
    param($Instance)

    $tags  = $Instance.tags
    $disks = @($Instance.block_device_mappings)

    $serverName = Get-TagValue -Tags $tags -Name 'Name'
    if (-not $serverName) { $serverName = $Instance.instance_id }

    $rootVolumeSize = if ($disks.Count -gt 0) { $disks[0].volume_size } else { $null }
    $rootEncrypted  = if ($disks.Count -gt 0) { [bool]$disks[0].encrypted } else { $false }

    $extraDisks = @()
    if ($disks.Count -gt 1) {
        foreach ($d in $disks[1..($disks.Count - 1)]) {
            $extraDisks += [ordered]@{
                Mount  = $Defaults['ExtraDiskMount']
                SizeGB = $d.volume_size
                Label  = $Defaults['ExtraDiskLabel']
            }
        }
    }

    $config = [ordered]@{
        ServerName        = $serverName
        Prefix            = $Defaults['Prefix']
        Role              = Get-WithDefault -Value (Get-TagValue -Tags $tags -Name 'Role') -Key 'Role'
        AWSInstanceType   = Get-WithDefault -Value $Instance.instance_type -Key 'AWSInstanceType'
        OperatingSystem   = $Defaults['OperatingSystem']
        VolumeSize        = Get-WithDefault -Value $rootVolumeSize -Key 'VolumeSize'
        EncryptVolume     = if ($disks.Count -gt 0) { $rootEncrypted } else { $Defaults['EncryptVolume'] }
        CreateAlb         = $Defaults['CreateAlb']
        AlarmEmail        = $Defaults['AlarmEmail']
        AmiSsmParameter   = $Defaults['AmiSsmParameter']
        ProjectId         = Get-WithDefault -Value (Get-TagValue -Tags $tags -Name 'ProjectId') -Key 'ProjectId'
        AWSAccount        = Get-WithDefault -Value (Get-TagValue -Tags $tags -Name 'AWSAccount') -Key 'AWSAccount'
        DomainName        = $Defaults['DomainName']
        ServerDescription = Get-WithDefault -Value (Get-TagValue -Tags $tags -Name 'Description') -Key 'ServerDescription'
        AvailabilityZone  = Get-WithDefault -Value $Instance.availability_zone -Key 'AvailabilityZone'
        ServerAdmin       = $Defaults['ServerAdmin']
        ExtraDisks        = $extraDisks
        # reference-only fields, not part of the target schema but useful for
        # manually filling in the gaps above / sanity-checking the import
        _ImageId          = $Instance.ami_id
        _SubnetId         = $Instance.subnet_id
        _VpcId            = $Instance.vpc_id
        _KeyName          = $Instance.key_name
        _SecurityGroups   = $Instance.security_groups
        _PrivateIp        = $Instance.private_ip
        _PublicIp         = $Instance.public_ip
        _IamInstanceProfile = $Instance.iam_instance_profile
        _AllTags          = $tags
    }
    return $config
}

# ---------------------------------------------------------------------------
# Main
# ---------------------------------------------------------------------------
if (-not (Test-Path $InputFile)) {
    Write-Error "Input file not found: $InputFile"
    exit 1
}

$raw = Get-Content -Path $InputFile -Raw -Encoding UTF8
$data = $raw | ConvertFrom-Json

# Normalize to an array whether the file holds one object or a list.
$instances = @($data)

if ($instances.Count -eq 0) {
    Write-Error "No instances found in $InputFile"
    exit 1
}

$result = [ordered]@{}
$i = 0
foreach ($inst in $instances) {
    $i++
    $cfg = Convert-InstanceToConfig -Instance $inst

    $key = $cfg.ServerName
    if (-not $key) { $key = $inst.instance_id }
    if (-not $key) {
        $key = "UnknownInstance_$i"
        Write-Warning "Instance #$i has no tags.Name and no instance_id - using placeholder key '$key'. Check this record in $InputFile."
    }

    if ($result.Contains($key)) {
        Write-Warning "Duplicate key '$key' at instance #$i - it will overwrite the earlier entry. Check for repeated Name tags or instance_ids."
    }

    $result[$key] = $cfg
}

$outputText = $result | ConvertTo-Json -Depth 10

if ($OutputFile) {
    Set-Content -Path $OutputFile -Value $outputText -Encoding UTF8
    Write-Host "Wrote $($instances.Count) instance(s) to $OutputFile"
} else {
    Write-Output $outputText
}
