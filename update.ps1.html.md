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