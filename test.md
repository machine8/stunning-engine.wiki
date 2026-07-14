```
<#
.SYNOPSIS
    Convert CDK C# CfnInstance blocks (from an Ec2ImportStack-style .cs file)
    into the JSON config schema used for the non-dev-managed server list.

.DESCRIPTION
    PowerShell port of the original Python script - same logic, same field
    mapping, same gaps.

.PARAMETER InputFile
    Path to the .cs file containing CfnInstance blocks

.PARAMETER OutputFile
    Output JSON file. If omitted, prints to stdout.

.EXAMPLE
    .\Convert-CsToJson.ps1 -InputFile input.cs
    .\Convert-CsToJson.ps1 -InputFile input.cs -OutputFile output.json

.NOTES
    Known gaps (fields the .cs doesn't contain, so they come out null):
      - AmiSsmParameter: the .cs has a resolved ImageId (ami-xxxx), not the SSM
        parameter path. Raw ImageId is kept under "_ImageId" for reference.
      - Prefix, OperatingSystem, CreateAlb, AlarmEmail, DomainName: not present
        in the CfnInstance block itself, left null for manual fill-in.
      - ExtraDisks[].Mount (drive letter): not derivable from DeviceName alone
        (e.g. "xvdg" doesn't tell you it's E:). Left null - fill in manually
        unless you have a separate device->mount mapping convention.
      - ExtraDisks[].Label: same, not present in .cs, left null.
#>

[CmdletBinding()]
param(
    [Parameter(Mandatory = $true, Position = 0)]
    [string]$InputFile,

    [Parameter(Position = 1)]
    [string]$OutputFile
)

# ---------------------------------------------------------------------------
# Default values used when a field can't be found in the .cs (either because
# it's genuinely absent from CfnInstance/tags, or a regex didn't match).
# Edit these as needed - set to $null to leave a field null instead of
# defaulting it.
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
}

function Get-WithDefault {
    param($Value, [string]$Key)
    if ($null -ne $Value -and $Value -ne '') { return $Value }
    return $Defaults[$Key]
}

function Get-BalancedBlock {
    <#
        Given the index of an opening brace, return the substring from that
        index through its matching closing brace, plus the index just after
        the close. Mirrors extract_balanced() in the Python version.
    #>
    param(
        [string]$Text,
        [int]$StartIndex,
        [char]$OpenChar = '{',
        [char]$CloseChar = '}'
    )
    $depth = 0
    for ($i = $StartIndex; $i -lt $Text.Length; $i++) {
        if ($Text[$i] -eq $OpenChar) { $depth++ }
        elseif ($Text[$i] -eq $CloseChar) {
            $depth--
            if ($depth -eq 0) {
                return @{
                    Body      = $Text.Substring($StartIndex, $i - $StartIndex + 1)
                    NextIndex = $i + 1
                }
            }
        }
    }
    return @{ Body = $null; NextIndex = $StartIndex }
}

$InstanceHeaderRegex = [regex]'var\s+(?<var>\w+)\s*=\s*new\s+CfnInstance\s*\(\s*this\s*,\s*"(?<id>[^"]+)"\s*,\s*new\s+CfnInstanceProps\s*'

function Find-InstanceBlocks {
    param([string]$Text)

    $blocks = @()
    foreach ($m in $InstanceHeaderRegex.Matches($Text)) {
        $braceStart = $Text.IndexOf('{', $m.Index + $m.Length)
        if ($braceStart -lt 0) { continue }
        $result = Get-BalancedBlock -Text $Text -StartIndex $braceStart
        if ($result.Body) {
            $blocks += [PSCustomObject]@{
                VarName = $m.Groups['var'].Value
                CfnId   = $m.Groups['id'].Value
                Body    = $result.Body
            }
        }
    }
    return $blocks
}

function Get-Field {
    param([string]$Pattern, [string]$Body)
    $m = [regex]::Match($Body, $Pattern)
    if ($m.Success) { return $m.Groups[1].Value }
    return $null
}

function Get-Tags {
    param([string]$Body)
    $tags = [ordered]@{}
    $tagRegex = [regex]'new\s+CfnTag\s*\{\s*Key\s*=\s*"([^"]+)"\s*,\s*Value\s*=\s*"([^"]*)"\s*\}'
    foreach ($tm in $tagRegex.Matches($Body)) {
        $tags[$tm.Groups[1].Value] = $tm.Groups[2].Value
    }
    return $tags
}

function Get-BlockDeviceMappings {
    <# Returns a list of disk objects in declared order (first = root volume). #>
    param([string]$Body)

    $disks = @()
    $bmMatch = [regex]::Match($Body, 'BlockDeviceMappings\s*=\s*new\[\]\s*')
    if (-not $bmMatch.Success) { return $disks }

    $braceStart = $Body.IndexOf('{', $bmMatch.Index + $bmMatch.Length)
    if ($braceStart -lt 0) { return $disks }
    $bmResult = Get-BalancedBlock -Text $Body -StartIndex $braceStart
    $bmBody = $bmResult.Body

    $propRegex = [regex]'new\s+CfnInstance\.BlockDeviceMappingProperty\s*'
    foreach ($pm in $propRegex.Matches($bmBody)) {
        $pBraceStart = $bmBody.IndexOf('{', $pm.Index + $pm.Length)
        if ($pBraceStart -lt 0) { continue }
        $pResult = Get-BalancedBlock -Text $bmBody -StartIndex $pBraceStart
        $pBody = $pResult.Body

        $deviceName = Get-Field -Pattern 'DeviceName\s*=\s*"([^"]+)"' -Body $pBody
        $volumeSize = Get-Field -Pattern 'VolumeSize\s*=\s*(\d+)' -Body $pBody
        $encrypted  = Get-Field -Pattern 'Encrypted\s*=\s*(true|false)' -Body $pBody

        $disks += [PSCustomObject]@{
            DeviceName = $deviceName
            SizeGB     = if ($volumeSize) { [int]$volumeSize } else { $null }
            Encrypted  = ($encrypted -eq 'true')
        }
    }
    return $disks
}

function Convert-BlockToConfig {
    param($Block)

    $body  = $Block.Body
    $tags  = Get-Tags -Body $body
    $disks = Get-BlockDeviceMappings -Body $body

    $serverName = if ($tags.Contains('Name')) { $tags['Name'] } else { $Block.CfnId -replace '^instance', '' }

    $rootVolumeSize = if ($disks.Count -gt 0) { $disks[0].SizeGB } else { $null }
    $rootEncrypted  = if ($disks.Count -gt 0) { $disks[0].Encrypted } else { $false }

    $extraDisks = @()
    if ($disks.Count -gt 1) {
        foreach ($d in $disks[1..($disks.Count - 1)]) {
            $extraDisks += [ordered]@{
                Mount  = $Defaults['ExtraDiskMount']
                SizeGB = $d.SizeGB
                Label  = $Defaults['ExtraDiskLabel']
            }
        }
    }

    $config = [ordered]@{
        ServerName        = $serverName
        Prefix            = $Defaults['Prefix']
        Role              = Get-WithDefault -Value ($tags['Role']) -Key 'Role'
        AWSInstanceType   = Get-WithDefault -Value (Get-Field -Pattern 'InstanceType\s*=\s*"([^"]+)"' -Body $body) -Key 'AWSInstanceType'
        OperatingSystem   = $Defaults['OperatingSystem']
        VolumeSize        = Get-WithDefault -Value $rootVolumeSize -Key 'VolumeSize'
        EncryptVolume     = if ($disks.Count -gt 0) { $rootEncrypted } else { $Defaults['EncryptVolume'] }
        CreateAlb         = $Defaults['CreateAlb']
        AlarmEmail        = $Defaults['AlarmEmail']
        AmiSsmParameter   = $Defaults['AmiSsmParameter']
        ProjectId         = Get-WithDefault -Value ($tags['ProjectId']) -Key 'ProjectId'
        AWSAccount        = Get-WithDefault -Value ($tags['AWSAccount']) -Key 'AWSAccount'
        DomainName        = $Defaults['DomainName']
        ServerDescription = Get-WithDefault -Value ($tags['Description']) -Key 'ServerDescription'
        AvailabilityZone  = Get-WithDefault -Value (Get-Field -Pattern 'AvailabilityZone\s*=\s*"([^"]+)"' -Body $body) -Key 'AvailabilityZone'
        ExtraDisks        = $extraDisks
        _ImageId          = Get-Field -Pattern 'ImageId\s*=\s*"([^"]+)"' -Body $body
        _SubnetId         = Get-Field -Pattern 'SubnetId\s*=\s*"([^"]+)"' -Body $body
        _KeyName          = Get-Field -Pattern 'KeyName\s*=\s*"([^"]+)"' -Body $body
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

# -Raw with Get-Content on PowerShell Core strips a UTF-8 BOM automatically,
# matching the Python script's utf-8-sig handling.
$text = Get-Content -Path $InputFile -Raw -Encoding UTF8

$blocks = Find-InstanceBlocks -Text $text
if ($blocks.Count -eq 0) {
    Write-Error "No CfnInstance blocks found in $InputFile"
    exit 1
}

$result = [ordered]@{}
foreach ($b in $blocks) {
    $cfg = Convert-BlockToConfig -Block $b
    $key = if ($cfg.ServerName) { $cfg.ServerName } else { $b.VarName }
    $result[$key] = $cfg
}

$outputText = $result | ConvertTo-Json -Depth 10

if ($OutputFile) {
    Set-Content -Path $OutputFile -Value $outputText -Encoding UTF8
    Write-Host "Wrote $($blocks.Count) instance(s) to $OutputFile"
} else {
    Write-Output $outputText
}
