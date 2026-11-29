## Start or update ChangeLens on a VM

Save the block below as `start-changelens.bat` in a folder outside the repo (for example
`C:\CodeBase\`), then create a desktop shortcut to it. Double-click the shortcut to stop,
update, install (only when there is new code) and start ChangeLens. The log
`changelens-start.log` is written next to the .bat file. If the repo is in a different
folder on a VM, change only the `REPO=` line.

```bat
@echo off
setlocal
title ChangeLens
set "REPO=C:\CodeBase\changelens"
set "LOG=%~dp0changelens-start.log"

echo ==== %date% %time% start ====>>"%LOG%"

rem --- 1. Sanity checks ---
if not exist "%REPO%\.venv\Scripts\activate.bat" (
  echo ERROR: virtual environment not found in %REPO%\.venv
  echo %date% %time% ERROR no venv>>"%LOG%"
  pause & exit /b 1
)
cd /d "%REPO%" || (echo ERROR: cannot open %REPO% & pause & exit /b 1)
call .venv\Scripts\activate.bat

rem --- 2. Stop any running copy ---
echo Stopping any running ChangeLens...
crq ui --stop >nul 2>&1
timeout /t 3 /nobreak >nul

rem --- 3. Update code (skipped safely on any problem) ---
git diff --quiet && git diff --cached --quiet
if errorlevel 1 (
  echo WARNING: local changes on this VM - skipping update. Run "git status" to see them.
  echo %date% %time% SKIP update: local changes>>"%LOG%"
  goto start
)
for /f %%h in ('git rev-parse HEAD') do set "BEFORE=%%h"
echo Updating code...
git pull --ff-only
if errorlevel 1 (
  echo WARNING: git pull failed - starting the current version.
  echo %date% %time% WARN git pull failed>>"%LOG%"
  goto start
)
for /f %%h in ('git rev-parse HEAD') do set "AFTER=%%h"
if "%BEFORE%"=="%AFTER%" (
  echo No new code - skipping install.
  goto doctor
)

rem --- 4. Install dependencies the same way as the README ---
echo New code - installing...
python -m pip install -r requirements.lock --quiet --disable-pip-version-check
if errorlevel 1 goto pipfail
python -m pip install --no-deps -e . --quiet --disable-pip-version-check
if errorlevel 1 goto pipfail
echo %date% %time% INSTALLED %AFTER%>>"%LOG%"
goto doctor

:pipfail
echo WARNING: pip install failed - starting the current version.
echo %date% %time% WARN pip install failed>>"%LOG%"
goto start

:doctor
crq doctor
if errorlevel 1 (
  echo WARNING: crq doctor reported a problem - see above.
  echo %date% %time% WARN crq doctor failed>>"%LOG%"
)

:start
for /f "delims=" %%c in ('git log -1 --format^="%%h %%s"') do set "COMMIT=%%c"
echo Starting ChangeLens at %COMMIT%
echo %date% %time% START %COMMIT%>>"%LOG%"
crq ui
if errorlevel 1 (
  echo ERROR: ChangeLens stopped with an error - see above.
  echo %date% %time% ERROR crq ui exited>>"%LOG%"
  pause
)
endlocal
```