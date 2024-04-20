---
```PowerShell
function global:au_BeforeUpdate {
  $Latest.Checksum32 = Get-RemoteChecksum $Latest.URL32
  Get-RemoteFiles -Purge -NoSuffix
  Install-Module VirusTotalAnalyzer -Force
  Import-Module VirusTotalAnalyzer -NoClobber -Force
  $vt = (Get-VirusScan -ApiKey $env:VT_APIKEY -Url $Latest.URL32).data.attributes.reputation
  if ( $vt -gt 5 ) {
    Write-Error "Ignoring $($Latest.PackageName) package due to virus total results - $vt positives"
    return 'ignore'
  }
}
```
and
```Powershell
        ".\tools\VERIFICATION.txt" = @{
          "(?i)(\s+x64:).*"                   = "`${1} $($Latest.URL64)"
          "(?i)(Get-RemoteChecksum).*"        = "`${1} $($Latest.URL64)"
          "(?i)(\s+checksum64:).*"            = "`${1} $($Latest.Checksum64)"
        }
```
---
Replace line
```PowerShell
(Get-Content $NuspecPath) -replace '<version>.*',"<version>0.0</version>" | Set-Content $NuspecPath
```
---
Release Notes update
```PowerShell
		"$($Latest.PackageName).nuspec" = @{
			"(\<releaseNotes\>).*?(\</releaseNotes\>)"		= "`${1}$($Latest.ReleaseNotes)`$2"
			"(\<copyright\>).*?(\</copyright\>)" 	= "`${1}IVPN.net $((Get-Date).year)`$2"
		}
```
and 
```PowerShell
$releaseNotes="https://github.com/$($Owner)/$($repo)/releases/tag/$($tags[0].tag_name)"
```
+
```PowerShell
$Latest = @{ URL32 = $url32; Version = $version; ReleaseNotes = $releaseNotes }
```


## For version not updating, check checksum
```PowerShell
    $current_checksum = (Get-Item $PSScriptRoot\tools\chocolateyInstall.ps1 | Select-String '\bchecksum\b') -split "=|'" | Select-Object -Last 1 -Skip 1
    if ($current_checksum.Length -ne 64) { throw "Can't find current checksum" }
    $remote_checksum  = Get-RemoteChecksum $url
    if ($current_checksum -ne $remote_checksum) {
        Write-Host 'Remote checksum is different then the current one, forcing update'
        $global:au_old_force = $global:au_force
        $global:au_force = $true
    }
```


## To exclude known updating errors
```PowerShell
    try {
        update
    } catch {
        $ignore = "You cannot call a method on a null-valued expression."
        if ($_ -match $ignore) { Write-Output $ignore; 'ignore' } else { throw $_ }
    }
```

[Get the version from a file](https://github.com/tunisiano187/Chocolatey-packages/wiki/Version)