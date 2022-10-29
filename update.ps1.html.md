---
```
function global:au_BeforeUpdate {
  $Latest.Checksum32 = Get-RemoteChecksum $Latest.URL32
  Get-RemoteFiles -Purge -NoSuffix
  $file = (Get-ChildItem -Path .\tools -Exclude *.txt,*.ps1 | Select-Object -First 1).FullName
  if($file.count -gt 0) {
    Install-Module VirusTotalAnalyzer -Force
    Import-Module VirusTotalAnalyzer -NoClobber -Force
    $vt = (Get-VirusScan -ApiKey $env:VT_APIKEY -File $file).data.attributes.reputation
    if ( $vt -gt 5 ) {
          Write-Error "Ignoring $($Latest.PackageName) package due to virus total results - $vt positives"
          return 'ignore'
    }
  }
}
```
---
Replace line
```
(Get-Content $NuspecPath) -replace '<version>.*',"<version>0.0</version>" | Set-Content $NuspecPath
```
