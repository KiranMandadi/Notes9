$jdk = "C:\Program Files\Java\jdk-21"   # change to your JDK folder, without \bin

[Environment]::SetEnvironmentVariable("JAVA_HOME", $jdk, "User")

$userPath = [Environment]::GetEnvironmentVariable("Path","User")
$kept = ($userPath -split ';') | Where-Object { $_ -and $_ -notmatch '\\Java\\|javapath|\\jdk|\\jre' }
[Environment]::SetEnvironmentVariable("Path", ((@("$jdk\bin") + $kept) -join ';'), "User")