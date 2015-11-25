**NOTE:** The following guide assumes you want to run all services on the same machine. If you deploy these on different machines, use the respective IPs and Paths as suited/desired.


1. Copy the conf-folder: `cp -r conf conf.local` if you haven't done that already.
1. Change all instances of `localhost` in the configurations to your computername/ip/domain
1. Change all instances of key-store (and the like) to point to `Path/To/Keystore/somefile` (e.g. in matcher-service.properties, node.properties and owner.properties) (I used `C:/WoN/Keystore/`)
1. Change the accompanying passwords to something at least 6-letter long (e.g. `"changeit"`)
1. In owner.properties set `http.port` and `node.default.http.port` to `8443`
1. Copy the SSL connector statement given below to $TOMCAT/conf/server.xml as a child of the `<Service name="Catalina">`-node and change the password and key-folders there to those values as well
```xml
    <Connector
    clientAuth="wanted" port="8443" minSpareThreads="5" maxSpareThreads="75"
    enableLookups="true" disableUploadTimeout="true"
    acceptCount="100" maxThreads="200"
    scheme="https" secure="true" SSLEnabled="true"
    SSLCertificateFile="C:/WoN/Keystore/t-cert.pem"
    SSLCertificateKeyFile="C:/WoN/Keystore/t-key.pem"
    SSLPassword="changeit"
    SSLVerifyClient="optionalNoCA"
    SSLVerifyDepth="2"
    sslProtocol="TLS"/>
```
1. Adapt and run the following lines:
```sh
openssl req -x509 -newkey rsa:2048 -keyout t-key.pem -out t-cert.pem  -passout pass:changeit -days 365 -subj "//CN=192.168.124.53"
openssl pkcs12 -export -out sometmpfile_deletme -passout pass:changeit -inkey t-key.pem -passin pass:changeit -in t-cert.pem
:/cygdrive/c/Program\ Files/Java/jdk1.8.0_45/bin/keytool.exe -importkeystore -srckeystore sometmpfile_deletme -srcstoretype pkcs12 -destkeystore t-keystore.jks -deststoretype JKS -srcstorepass changeit  -deststorepass changeit
rm sometmpfile_deletme
```
1. The other keys will be generated automatically when the app is run. Depending on your java-setup it might not be able to generate keys of a relevant length, download and install the [Java Cryptography Extension](http://www.oracle.com/technetwork/java/javase/downloads/jce-7-download-432124.html). There's a readme in the zip detailing it's setup. At the time of this writing, this consists of copying the two jars into `$JAVA_HOME/(jre/)lib/security`. If you don't do this or the jars are in the wrong folder, you'll get an exception like `java.security.InvalidKeyException: Illegal key size` when trying to run the app.

**NOTE:** If you're upgrading a previous setup: During the steps layed out above, I've also updated to Tomcat 8 and I haven't verified that the app also runs on Tomcat 7.
