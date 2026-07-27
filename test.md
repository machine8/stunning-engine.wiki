```
param(
    [Parameter(Mandatory=$true)]
    [string]$InputFile,

    [string]$OutputFile = ".\server-config.json"
)

$content = Get-Content -Path $InputFile -Raw

$instanceBlocks = [regex]::Matches($content, 'var\s+(\w+)\s*=\s*new\s+CfnInstance\(this,\s*"(\w+)",\s*new\s+CfnInstanceProps\s*\{(.*?)\}\);', 
    [System.Text.RegularExpressions.RegexOptions]::Singleline)

$results = [ordered]@{}

foreach ($m in $instanceBlocks) {

    $constructName = $m.Groups[2].Value
    $body          = $m.Groups[3].Value

    function Get-Field($pattern, $b) {
        $r = [regex]::Match($b, $pattern)
        if ($r.Success) { return $r.Groups[1].Value.Trim() }
        return $null
    }

    $instanceType   = Get-Field 'InstanceType\s*=\s*"([^"]+)"' $body
    $imageId        = Get-Field 'ImageId\s*=\s*"([^"]+)"' $body
    $keyName        = Get-Field 'KeyName\s*=\s*"([^"]+)"' $body
    $subnetId       = Get-Field 'SubnetId\s*=\s*"([^"]+)"' $body
    $privateIp      = Get-Field 'PrivateIpAddress\s*=\s*"([^"]+)"' $body
    $iamProfile     = Get-Field 'IamInstanceProfile\s*=\s*"([^"]+)"' $body
    $az             = Get-Field 'AvailabilityZone\s*=\s*"([^"]+)"' $body
    $userData       = Get-Field 'UserData\s*=\s*"([^"]+)"' $body

    # Security groups
    $sgMatch = [regex]::Match($body, 'SecurityGroupIds\s*=\s*new\[\]\s*\{([^}]+)\}')
    $securityGroupIds = @()
    if ($sgMatch.Success) {
        $securityGroupIds = [regex]::Matches($sgMatch.Groups[1].Value, '"([^"]+)"') | ForEach-Object { $_.Groups[1].Value }
    }

    # Block device mappings - handles any number of disks
    $blockDevices = @()
    $bdmMatches = [regex]::Matches($body, 'new\s+CfnInstance\.BlockDeviceMappingProperty\s*\{(.*?)\}\s*\}(?:,|\s*\})', 
        [System.Text.RegularExpressions.RegexOptions]::Singleline)

    foreach ($bdm in $bdmMatches) {
        $bdmBody = $bdm.Groups[1].Value

        $deviceName   = Get-Field 'DeviceName\s*=\s*"([^"]+)"' $bdmBody
        $volSize      = Get-Field 'VolumeSize\s*=\s*(\d+)' $bdmBody
        $volType      = Get-Field 'VolumeType\s*=\s*"([^"]+)"' $bdmBody
        $iops         = Get-Field 'Iops\s*=\s*(\d+)' $bdmBody
        $encrypted    = Get-Field 'Encrypted\s*=\s*(true|false)' $bdmBody
        $kmsKeyId     = Get-Field 'KmsKeyId\s*=\s*"([^"]+)"' $bdmBody
        $deleteOnTerm = Get-Field 'DeleteOnTermination\s*=\s*(true|false)' $bdmBody

        if ($deviceName) {
            $blockDevices += [ordered]@{
                DeviceName = $deviceName
                Ebs        = [ordered]@{
                    DeleteOnTermination = if ($deleteOnTerm) { [bool]::Parse($deleteOnTerm) } else { $null }
                    VolumeSize          = if ($volSize) { [int]$volSize } else { $null }
                    VolumeType          = $volType
                    Iops                = if ($iops) { [int]$iops } else { $null }
                    Encrypted           = if ($encrypted) { [bool]::Parse($encrypted) } else { $null }
                    KmsKeyId            = $kmsKeyId
                }
            }
        }
    }

    # Tags
    $tags = @()
    $tagMatches = [regex]::Matches($body, 'new\s+CfnTag\s*\{\s*Key\s*=\s*"([^"]+)",\s*Value\s*=\s*"([^"]+)"\s*\}')
    foreach ($t in $tagMatches) {
        $tags += [ordered]@{ Key = $t.Groups[1].Value; Value = $t.Groups[2].Value }
    }

    # Nag suppressions
    $nagSuppressions = @()
    $suppressionBlockPattern = 'NagSuppressions\.AddResourceSuppressions\(' + [regex]::Escape($constructName) + ',\s*new\[\]\s*\{(.*?)\}\);'
    $suppMatch = [regex]::Match($content, $suppressionBlockPattern, [System.Text.RegularExpressions.RegexOptions]::Singleline)
    if ($suppMatch.Success) {
        $suppEntries = [regex]::Matches($suppMatch.Groups[1].Value, 'new\s+NagPackSuppression\s*\{\s*Id\s*=\s*"([^"]+)",\s*Reason\s*=\s*"([^"]+)"\s*\}')
        foreach ($s in $suppEntries) {
            $nagSuppressions += [ordered]@{ Id = $s.Groups[1].Value; Reason = $s.Groups[2].Value }
        }
    }

    # ServerName - visibility only, derived from construct name
    $serverNameMatch = [regex]::Match($constructName, '^instance(.+?)([A-Za-z0-9]{2,6})$')
    $serverName = if ($serverNameMatch.Success) { $serverNameMatch.Groups[1].Value } else { $constructName -replace '^instance', '' }

    $results[$constructName] = [ordered]@{
        ServerName          = $serverName
        InstanceType        = $instanceType
        ImageId             = $imageId
        KeyName             = $keyName
        SubnetId            = $subnetId
        SecurityGroupIds    = $securityGroupIds
        PrivateIpAddress    = $privateIp
        IamInstanceProfile  = $iamProfile
        AvailabilityZone    = $az
        UserData            = $userData
        BlockDeviceMappings = $blockDevices
        Tags                = $tags
        NagSuppressions     = $nagSuppressions
    }
}

$results | ConvertTo-Json -Depth 10 | Out-File -FilePath $OutputFile -Encoding utf8

Write-Host "Extracted $($results.Count) instance(s) to $OutputFile"