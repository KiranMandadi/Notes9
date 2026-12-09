cd ~/projects/research/vulnerability-remediator

find . -name __pycache__ -type d -prune -exec rm -rf {} +

find . -name .pytest_cache -type d -prune -exec rm -rf {} +

grep -c VULN_REMEDIATOR_CONFIG tools/run_all_tests.py

ls frameworks/security/vulnerability-remediator/.github/skills/vuln-qa/scripts/common/repojars.py