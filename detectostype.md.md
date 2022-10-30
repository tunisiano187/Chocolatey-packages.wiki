### This helps to detect the OS type

```PowerShell
$osInfo = Get-CimInstance -ClassName Win32_OperatingSystem
$osInfo.ProductType
```
if the result is :
- 1 => Workstation
- 2 => Domain controller
- 3 => Simple Server