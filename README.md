## Start or update ChangeLens on a VM

Save the block below as `C:\CodeBase\start-changelens.bat` (outside the repo),
then create a desktop shortcut to it. Double-click the shortcut to stop, update,
install and start ChangeLens. Log: `C:\CodeBase\changelens-start.log`.

```bat
@echo off
setlocal
title ChangeLens
set "REPO=C:\CodeBase\changelens"
set "LOG=C:\CodeBase\changelens-start.log"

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
echo Updating code...
git pull --ff-only
if errorlevel 1 (
  echo WARNING: git pull failed - starting the current version.
  echo %date% %time% WARN git pull failed>>"%LOG%"
  goto start
)

rem --- 4. Install dependencies the same way as the README ---
echo Installing...
python -m pip install -r requirements.lock --quiet
if errorlevel 1 goto pipfail
python -m pip install --no-deps -e . --quiet
if errorlevel 1 goto pipfail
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