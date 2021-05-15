# Advanced Setup

This page documents optional setup procedures for additional functionality.

## HTTPS

DRES natively supports communication via HTTPS. Enabling secure connections can be required in order for modern browsers to use Cross-Origin Resource Sharing. To enable HTTPS, DRES requires a [Java KeyStore](https://en.wikipedia.org/wiki/Java_KeyStore) with the certificates to be used, which has to be specified via the [configuration](https://github.com/dres-dev/DRES/wiki/Setup-Guide#backend-configuration) file. The following shows an example on how to generate such a KeyStore file using a certificate from [Let's Encrypt](https://letsencrypt.org/) obtained using [certbot](https://certbot.eff.org/). The following example assumes that the user has root privileges.

```bash
certbot certonly --standalone --preferred-challenges http -d <domain>
cat /etc/letsencrypt/live/<domain>/*.pem > fullchain.pem
openssl pkcs12 -export -out fullchain.pkcs12 -in fullchain.pem
keytool -genkey -keyalg RSA -alias sfdcsec -keystore keystore.jks
keytool -delete -alias sfdcsec -keystore keystore.jks
keytool -v -importkeystore -srckeystore fullchain.pkcs12 -destkeystore keystore.jks -deststoretype JKS

```