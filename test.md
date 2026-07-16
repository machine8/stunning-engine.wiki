```
param([string]$ServerName)
    if (-not $ServerName -or $ServerName.Length -le 4) { return $null }

    $afterPrefix = $ServerName.Substring(4)
    $m = [regex]::Match($afterPrefix, '^([A-Za-z]+)\d+[A-Za-z]*$')
    if ($m.Success) { return $m.Groups[1].Value }
    return $null




Get-RoleFromServerName -ServerName $ServerName
