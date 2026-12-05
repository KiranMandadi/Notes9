cd ~/projects/research/vulnerability-remediator/tests/reports

python3 -c "import tempfile, pathlib, sample_runs as s; r = s.render('ready-high', pathlib.Path(tempfile.mkdtemp())); print(r.stdout); print(r.stderr)"

cd ../..

git --version

git config --show-origin --get-regexp 'commit.gpgsign|core.hookspath|core.autocrlf|core.excludesfile|core.fsmonitor|init.templatedir|safe.directory'