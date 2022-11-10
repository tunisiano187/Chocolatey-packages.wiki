```
[xml]$nuspec = New-Object System.Xml.XmlDocument
[xml]$nuspec = Get-content($filePath)
$child = $nuspec.CreateElement("newElement")
$nuspec.DocumentElement.AppendChild($child)
```