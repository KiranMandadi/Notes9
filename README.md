cd ~/projects/research

mv vulnerability-remediator vulnerability-remediator-old2
unzip -q ~/Downloads/vulnerability-remediator-main.zip -d ~/projects/research
mv vulnerability-remediator-main vulnerability-remediator
cd vulnerability-remediator

cp ../vulnerability-remediator-old2/org-profile.example.json org-profile.json

python3 tools/localize.py --profile org-profile.json --apply

rm org-profile.json

python3 tools/run_all_tests.py