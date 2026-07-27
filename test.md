```
param(
    [Parameter(Mandatory=$true)]
    [string[]]$InstanceIds,

    [string]$OutputPath = ".\imported-instances.json"
)

$results = @()

foreach ($id in $InstanceIds) {

    $ec2 = (Get-EC2Instance -InstanceId $id).Instances[0]

    # Walk every block device, however many there are
    $blockDeviceMappings = @()
    foreach ($bdm in $ec2.BlockDeviceMappings) {
        $vol = Get-EC2Volume -VolumeId $bdm.Ebs.VolumeId

        $blockDeviceMappings += [ordered]@{
            DeviceName = $bdm.DeviceName
            Ebs        = [ordered]@{
                DeleteOnTermination = $bdm.Ebs.DeleteOnTermination
                VolumeSize          = $vol.Size
                VolumeType          = $vol.VolumeType.Value
                Iops                = $vol.Iops
                Encrypted           = $vol.Encrypted
                KmsKeyId            = $vol.KmsKeyId
            }
        }
    }

    $iamProfileName = $null
    if ($ec2.IamInstanceProfile -and $ec2.IamInstanceProfile.Arn) {
        $iamProfileName = ($ec2.IamInstanceProfile.Arn -split '/')[-1]
    }

    $tags = @()
    foreach ($t in $ec2.Tags) {
        $tags += [ordered]@{ Key = $t.Key; Value = $t.Value }
    }

    # Logical/construct name - matches your existing "instanceDCSXAPP01538DE" style
    # Adjust this derivation to match whatever your role/naming logic already does
    $nameTag = ($ec2.Tags | Where-Object { $_.Key -eq "Name" }).Value
    $constructName = "instance" + ($nameTag -replace '[^a-zA-Z0-9]', '')

    $obj = [ordered]@{
        InstanceId          = $ec2.InstanceId        # for the "// Instance: i-xxxx" comment line
        ConstructName       = $constructName          # e.g. instanceDCSXAPP01538DE
        InstanceType        = $ec2.InstanceType.Value
        ImageId             = $ec2.ImageId
        KeyName             = $ec2.KeyName
        SubnetId            = $ec2.SubnetId
        SecurityGroupIds    = @($ec2.SecurityGroups | ForEach-Object { $_.GroupId })
        PrivateIpAddress    = $ec2.PrivateIpAddress
        IamInstanceProfile  = $iamProfileName
        AvailabilityZone    = $ec2.Placement.AvailabilityZone
        UserData            = $ec2.UserData
        BlockDeviceMappings = $blockDeviceMappings
        Tags                = $tags
    }

    $results += $obj
}

$results | ConvertTo-Json -Depth 10 | Out-File -FilePath $OutputPath -Encoding utf8

Write-Host "Wrote $($results.Count) instance(s) to $OutputPath"