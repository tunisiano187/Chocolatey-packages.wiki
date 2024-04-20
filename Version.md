To get version from a file

```PowerShell
$version=[System.Diagnostics.FileVersionInfo]::GetVersionInfo($File).FileVersion
```