git config --show-origin --get core.autocrlf    # where "true" comes from (useful to know)
git ls-files --eol gradlew                       # expect "i/lf  w/crlf"
git config --global core.autocrlf input
git rm --cached -r -q . && git reset --hard
git ls-files --eol gradlew                       # now expect "i/lf  w/lf"
git status --short                               # only the 5 untracked files