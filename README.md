perl -pi -e 's/\r\n/\n/' gradlew

chmod +x gradlew

./gradlew --version

git add -A

git commit -m "Local trial copy"

git status --short