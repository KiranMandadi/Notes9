echo 'export PATH="/opt/homebrew/opt/python@3.12/libexec/bin:$PATH"' >> ~/.zprofile

source ~/.zprofile

hash -r

python3 --version