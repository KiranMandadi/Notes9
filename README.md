security find-certificate -a -p /Library/Keychains/System.keychain > ~/firm-ca.pem

security find-certificate -a -p /System/Library/Keychains/SystemRootCertificates.keychain >> ~/firm-ca.pem

security find-certificate -a -p ~/Library/Keychains/login.keychain-db >> ~/firm-ca.pem

echo 'export SSL_CERT_FILE="$HOME/firm-ca.pem"' >> ~/.zshrc

source ~/.zshrc


keytool -list -rfc -keystore "$(/usr/libexec/java_home)/lib/security/cacerts" -storepass changeit | awk '/BEGIN CERTIFICATE/,/END CERTIFICATE/' >> ~/firm-ca.pem

echo $MAVEN_OPTS
cat ~/.mavenrc