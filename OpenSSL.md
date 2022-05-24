## One liner for generating a certificate and private key

```
openssl req -x509 -nodes -newkey rsa:4096 -keyout key.pem -out cert.pem -sha256 -days 3650 -config <(
cat <<EOF
[req]
default_bits = 4096
prompt = no
default_md = sha256
req_extensions = req_ext
distinguished_name = dn

[ dn ]
C=ES
ST=Madrid
L=Madrid
O=End Point
OU=Testing Domain
emailAddress=francisco.cardosogil@gmail.com
CN = www.your-new-domain.com

[ req_ext ]
subjectAltName = @alt_names

[ v3_req ]
subjectAltName = @alt_names

[ alt_names ]
DNS.1 = your-new-domain.com
DNS.2 = www.your-new-domain.com
DNS.3 = localhost
IP.1  = 127.0.0.1
IP.2  = ::1
EOF
)
```

## View the contents of the certificate

```
openssl x509 -in cert.pem -text
```
