if (Test-Path "$HOME\tools\vulnerability-remediator") { Remove-Item "$HOME\tools\vulnerability-remediator" -Recurse -Force }

Expand-Archive "<shared drive path>\vulnerability-remediator.zip" -DestinationPath "$HOME\tools" -Force

mkdir -p ~/tools

rm -rf ~/tools/vulnerability-remediator

unzip -q "<shared drive path>/vulnerability-remediator.zip" -d ~/tools -x "__MACOSX/*"