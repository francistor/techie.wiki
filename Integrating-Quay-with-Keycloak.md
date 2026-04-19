Only one user database can be active in Quay at a time. If Keycloak integration is enabled, local accounts will not work.

For this reason, one of the accounts in Keycloak must have ADMIN permissions in Quay. See below. 

## Quay Configuration

The `config.yaml` file must include the following

```yaml
SUPER_USERS:
  - $QUAY_ADMIN_USER
AUTHENTICATION_TYPE: OIDC 
KEYCLOAK_LOGIN_CONFIG: 
  CLIENT_ID: quay
  CLIENT_SECRET: afb8gwAbT8QX7JCt5lW5mZ7RLCrSGs2H
  LOGIN_SCOPES:
    - openid
    - email
    - profile
    - groups
  OIDC_SERVER: https://keycloak.franciscocardosogil.me:8443/realms/franciscocardosogil.me/ 
  SERVICE_NAME: keycloak 
  PREFERRED_USERNAME_CLAIM_NAME: preferred_username
  VERIFIED_EMAIL_CLAIM_NAME: email
  PREFERRED_GROUP_CLAIM_NAME: groups
  OIDC_DISABLE_USER_ENDPOINT: false 
```
Where `$QUAY_ADMIN_USER` is the username that will have administrative privileges. Can be a list.

`CLIENT_ID` and `CLIENT_SECRET` must be as configured in Keycloak.

In addition, the certificate for Keycloak must be trusted by Quay. To do this, copy the certificate to the `config/extra_ca_certs` folder in Quay (will be mounted to the container).

## Keycloak configuration

Not much to describe here. `Require PKCE` must be disabled. The redirection URI is the usual cause for problems, since it may be simple or with the full dns name. Use the asterisk wisely.





