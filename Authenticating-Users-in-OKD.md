## Experiment with user authentication in OKD

Kubernetes does not authenticate users. When using the API, users must already present a X.509 client certificate, a JWT Token or an OIDC signed with a trusted CA.

Openshift is more opinionated and includes Identity Providers as well as a "login" command.

In this lab, we'll set up a simple Identity Provider that uses login and password and will generate tokens for Kubernetes, enabling the use of the "login" command. We'll use the htpasswd provider. The first step is to create an `htpasswd` file with the login and hashed password and put it in a secret. Then, we'll create an Openshift OAuth Custom Resource using that password file.

```
# Create the password file
htpasswd -c -B -b users.htpasswd <username> <password>

# Create the secret with the password file contents
oc create secret generic htpass-secret --from-file=htpasswd=<path_to_users.htpasswd> -n openshift-config 

# Create the OAuth Custom Resource. The name must be "cluster"
echo "
apiVersion: config.openshift.io/v1
kind: OAuth
metadata:
  name: cluster
spec:
  identityProviders:
  - name: my_htpasswd_provider
    mappingMethod: claim 
    type: HTPasswd
    htpasswd:
      fileData:
        name: htpass-secret
" | ./oc apply -f -
```

We should be able to login now, but it will not work because `oc` does not trust the certificate of the ingress that sends the requests to the Identity Provider. We must get its certificate and use it for the login

```
# Get the CA of the ingress (https://access.redhat.com/solutions/4505101)
./oc rsh -n openshift-authentication oauth-openshift-76b97dd656-2hx8p cat /run/secrets/kubernetes.io/serviceaccount/ca.crt > ingress-ca.crt

# Explicitly use that CA
./oc login -u testuser --certificate-authority=ingress-ca.crt
```

## Integrating with IODC using Keycloak

The key points are the following:
* In Keycloak, define a clientId and a client secret
* The valid urls should be * or `https://oauth-openshift.apps.mycluster.franciscocardosogil.me/*`. They are used only for validation. The client will send the full URL
* Setup an `OAuth` object in Openshift, with the name `cluster` the same as above, specifying
  * The client secret, which must be the same one defined in keycloak for the clientId. Stored in a secret
  * The certificate for the keycloak site, in order to be trusted
  * As issuer, use `https://<keycloak-url-and-port>/realms/<realm>`

### Keycloak setup

Keycloak can easily be installed using docker.

We'll avoid the developer setup. We need to have a certificate and key, which can be easily generated with the usual script

```bash
  openssl req -x509 -nodes -newkey rsa:4096 -keyout $SCRIPT_DIR/keycloakKey.pem -out $SCRIPT_DIR/keycloakCert.crt -sha256 -days 3650 -config <(
  cat <<EOF
[req]
default_bits = 4096
prompt = no
default_md = sha256
x509_extensions = v3_req
distinguished_name = dn

[dn]
C=ES
ST=Madrid
L=Madrid
O=End Point
OU=Testing Domain
emailAddress=albert.einstein@nobody.com
CN = nobody.com

[v3_req]
subjectAltName = @alt_names

[alt_names]
DNS.1 = keycloak
DNS.2 = keycloak.franciscocardosogil.me
DNS.3 = localhost
IP.1 = $KEYCLOAK_IP_ADDRESS
EOF
)
```
The certificate and key must be mounted on a Docker directory.

The second needed setting for avoiding the developer setup, is to specify a hostname when launching docker. 

For docker, we can use a configuration file, command line options or environment variables like `KC_<something>`. We'll use the third approach

```bash
sudo podman run -d --restart=unless-stopped -p 8443:8443 --name keycloak \
  -e KC_BOOTSTRAP_ADMIN_USERNAME=admin \
  -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin \
  -e KC_HTTPS_CERTIFICATE_FILE=/certs/keycloakCert.crt \
  -e KC_HTTPS_CERTIFICATE_KEY_FILE=/certs/keycloakKey.pem \
  -e KC_HOSTNAME=keycloak.franciscocardosogil.me \
  -v $HOME/certs:/certs:Z \
  quay.io/keycloak/keycloak:26.6.1 start
```

Now, define a realm (`franciscocardosogil.me`), a user in that realm, and configure OpenId Connect

We should use the standard flow, avoid `PKCE` because Openshitf does not use it, and for the valid redirect URIs use the setting above. The rest can be left blank. The Client secret is automatically generated and can be retrieved in the `Clients` tab.

### Openshift setup

Create a secret for the Client secret

```bash
./oc create secret generic -n openshift-config keycloak-secret --from-literal=clientSecret=<the secret in keycloak>
```

Create a configmap with the certificate of keycloak. Can be the one generated above, or retrieved from the site using openssl

```bash
./oc create configmap keycloak-ca --from-file=ca.crt=$HOME/okd/tools/keycloakCert.crt -n openshift-config
```

Edit the `cluster` `OAuth` object. The below assumes the clientId configured in keycloak is `openshift`

```bash
spec:
  identityProviders:
  - mappingMethod: claim
    name: oidckeycloak
    openID:
      ca:
        name: keycloak-ca
      claims:
        preferredUsername:
        - sub
      clientID: openshift
      clientSecret:
        name: keycloak-secret
      issuer: https://keycloak.franciscocardosogil.me:8443/realms/franciscocardosogil.me
    type: OpenID
```
Wait until the pods in the `openshift-authentication` are up. In case of configuration errors, most of then can be catched using

```bash
./oc get clusteroperators
```






 