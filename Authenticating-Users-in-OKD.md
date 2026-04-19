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

### Keycloak setup


 