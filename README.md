git ls-files --eol -s gradlew

git config --get core.autocrlf

git config core.autocrlf input

rm gradlew

git checkout -- gradlew

chmod +x gradlew

echo 'export SSL_CERT_FILE="$HOME/firm-ca.pem"' >> ~/.zshenv