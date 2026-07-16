```

$result = [ordered]@{}
$roleCounts = @{}
$i = 0
foreach ($inst in $instances) {
    $i++
    $cfg = Convert-InstanceToConfig -Instance $inst

    $roleKey = $cfg.Role
    if (-not $roleKey) {
        $roleKey = "UNKNOWN"
        Write-Warning "Instance #$i (ServerName: $($cfg.ServerName)) has no derivable Role - grouping under 'UNKNOWN'."
    }

    if (-not $roleCounts.ContainsKey($roleKey)) { $roleCounts[$roleKey] = 0 }
    $roleCounts[$roleKey]++
    $key = "{0}{1:D2}" -f $roleKey, $roleCounts[$roleKey]

    $result[$key] = $cfg
}