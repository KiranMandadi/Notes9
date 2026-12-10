$kept = ($userPath -split ';') | Where-Object { $_ -and $_ -notmatch 'java|jdk|jre' }

[Environment]::SetEnvironmentVariable("Path", ((@("$jdk\bin") + $kept) -join ';'), "User")

if (!(Test-Path $PROFILE)) { New-Item -ItemType File -Path $PROFILE -Force }

Add-Content $PROFILE '$env:Path = "$env:JAVA_HOME\bin;" + $env:Path'

Set-ExecutionPolicy -Scope CurrentUser RemoteSigned