Won't increase performance but will improve privacy.

`[Environment]::SetEnvironmentVariable('POWERSHELL_TELEMETRY_OPTOUT', '1', 'Machine')`

`[Environment]::SetEnvironmentVariable('POWERSHELL_UPDATECHECK', 'Off', 'Machine')`

This stops powershell 7 from sending data to microsoft and from checking for updates. The script only sets these if they aren't already set.

https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_telemetry?view=powershell-7.5