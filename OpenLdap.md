`https://ubuntu.com/server/docs/service-ldap`

## Installation

To install an OpenLdap version using the ubuntu repositories

```
sudo apt-get install slapd=2.4.49+dfsg-2ubuntu1.9
```

The available versions can be obtained using

```
apt-cache policy slapd

# or

apt-cache madison slapd
```

It seems that normally there is only one version available. So, fine control over which version to install is not possible.

## Initial configuration

The installer prompts for the root user of a default database. The configuration database uses integrated authentication: root can make changes. We will not use this database and this user for anything. By default, dc=example,dc=nodomain is used as the root.

Initially there will be an entry of type `organization` with dn `dc=example,dc=nodomain` and an entry of type `organizationalrole` with dn `cn=admin,dc=example,dc=nodomain`, which will be the rootDN

To check that the installation is correct, and assuming the `admin` password has been set, use the following command

```
ldapsearch -x -wadmin -D "cn=admin,dc=example,dc=nodomain" -b "dc=example,dc=nodomain"
```

To check the initial configuration, use `slapcat -n 0`

## Fine tuning of initial configuration

If for any reason we want to tune this initial, default database, we can use later `sudo dpkg-reconfigure slapd`, but in this exercise we'll create another database for holding the aaa data.

## Add additional database

The directory that hosts the database file needs to be created previously, owned by the user `openldap`

Also, apparmor configured with the correct permissions. Edit `/etc/apparmor.d/usr.sbin.slapd` with the following, and then restart apparmor with `sudo service apparmor restart`

```
# the databases and logs
/var/lib/ldap/ r,
/var/lib/ldap/** rwk,
/var/lib/ldap-ggc/ r,
/var/lib/ldap-ggc/** rwk,

# lock file
/var/lib/ldap/alock kw,
/var/lib/ldap-ggc/alock kw,
```

The following ldif excerpt creates a new database with the mdb backend. It is a modification of the one created by default and available in `/etc/ldap/slapd.d/cn=config/olcDatabase={1}mdb.ldif`. Take into account that the `dn` has to be appended `cn=config`

```ldif
dn: olcDatabase={2}mdb,cn=config
changetype: add
objectClass: olcDatabaseConfig
objectClass: olcMdbConfig
olcDatabase: {2}mdb
olcDbDirectory: /var/lib/ldap-ggc
olcSuffix: dc=minsait2,dc=com
olcAccess: {0}to attrs=userPassword by self write by anonymous auth by * non
 e
olcAccess: {1}to attrs=shadowLastChange by self write by * read
olcAccess: {2}to * by * read
olcLastMod: TRUE
olcRootDN: cn=admin,dc=minsait2,dc=com
olcRootPW:: e1NTSEF9eXkrQkVLZ0Y4N3dwaUJpN2MvR3FacEIxcW9GYjlkNFo=
olcDbCheckpoint: 512 30
olcDbIndex: objectClass eq
olcDbIndex: cn,uid eq
olcDbIndex: uidNumber,gidNumber eq
olcDbIndex: member,memberUid eq
olcDbMaxSize: 1073741824
```

## Backup and restore

With the service stopped, `slapcat -n <database-number> -l <ldif-file>` will dump the contents to an ldif file.

`slapadd -n <database-number> -c -v -l <ldif-file> `will load the contents into the specified database `-c` will force continuing even if errors are found.

The utilities need to be executed as root, and in some circumstances, the created configuration files will have the wrong permissions. Udpate using `chown -R openldap:openldap *` to fix the issue. Another option is to `sudo -u openldap` for executing slapadd

## Replication

Load the syncrepl module

```
dn: cn=module{0},cn=config
changetype: modify
add: olcModuleLoad
olcModuleLoad: syncprov.la
```

### Provider configuration

Configure the overlay for the desired database. `SpCheckpoint <operations> <minutes> `defines the size/interval of checkpoints

Make sure that the required indexes already exist
```
cat > syncprov-options.ldif
# syncrepl Provider for desired db
dn: olcOverlay=syncprov,olcDatabase={2}mdb,cn=config
changetype: add
objectClass: olcOverlayConfig
objectClass: olcSyncProvConfig
olcOverlay: syncprov
olcSpCheckpoint: 100 1
olcSpSessionLog: 1000000
```

Create the replication user

```
dn: cn=syncrepl,ou=aaa,o=ggc
objectClass: simpleSecurityObject
objectClass: organizationalRole
cn: syncrepl
description: Replication user
userPassword: syncrepl

# This user is created in the users database, where integrated authentication is not configured
sudo ldapadd -c -x -wadmin -D "cn=admin,ou=aaa,o=ggc" -f <replication-user-file>.ldif

# For a better way to create the user, see https://ubuntu.com/server/docs/service-ldap-replication
```

Add permissions to the replication user, and remove limits

```
# This is to be applied in the configuration database
dn: olcDatabase={2}mdb,cn=config
changetype: modify
add: olcAccess
olcAccess: {0}to *
  by dn.exact="cn=syncrepl,ou=aaa,o=ggc" read
  by * break
-
add: olcLimits
olcLimits: dn.exact="cn=syncrepl,ou=aaa,o=ggc"
  time.soft=unlimited time.hard=unlimited
  size.soft=unlimited size.hard=unlimited
```

### Consumer configuration

Also load the syncprov module.

Make sure that an index exists for entryUUID, and the remote hostname already exists in the `/etc/hosts` file. A referrer is also added as the last entry.

```
dn: olcDatabase={2}mdb,cn=config
changetype: modify
# Configure remote
add: olcSyncrepl
olcSyncrepl: rid=0
  provider=ldap://n2
  bindmethod=simple
  binddn="cn=syncrepl,ou=aaa,o=ggc" credentials=syncrepl
  searchbase="ou=aaa,o=ggc"
  schemachecking=on
  type=refreshAndPersist retry="60 +"
-
add: olcUpdateRef
olcUpdateRef: ldap://n2
```

## Configure logging

```
# Configure logging
dn: cn=config
changeType: modify
replace: olcLogLevel
olcLogLevel: stats sync
```

Apply using `sudo ldapmodify -c -Y external -H ldapi:/// -f <replic-file.ldif>`

The logging is written to the syslog. To filter use `grep slapd`

## Configure monitoring

Make sure the monitoring module is loaded. Check with `sudo ldapsearch -Y EXTERNAL -H ldapi:/// -b "cn=module{0},cn=config" -LLL`. If not enabled, do so

```
# Load module
dn: cn=module{0},cn=config
changetype: modify
add: olcModuleLoad
olcModuleLoad: {1}back_monitor
```

Now, create the hardcoded monitoring database

```
# Enable monitoring
dn: olcDatabase={4}Monitor,cn=config
changetype: add
objectClass: olcDatabaseConfig
objectClass: olcMonitorConfig
olcDatabase: {4}Monitor
# Used if restricting to monitoring user
# olcAccess: {0}to dn.subtree="cn=Monitor" by dn.base="<NEW_MONITORING_USER_DISTINGUISHED_NAME>" read by * none
```

This will dump the monitoring objects

```
sudo ldapsearch -Y EXTERNAL -H ldapi:/// -b "cn=Monitor" -s sub 1.1
```

For instance, to check the uptime

```
sudo ldapsearch -Y EXTERNAL -H ldapi:/// -b "cn=Uptime,cn=Time,cn=Monitor" -s base '*' '+'
```

## Checkings

In the master Galicia database, check that the syncrepl user is created using

```
ldapsearch -x -wadmin -D "cn=admin,ou=aaa,o=ggc" -b "cn=syncrepl,ou=aaa,o=ggc"
```

## Enable TLS

Source `https://www.golinuxcloud.com/configure-openldap-with-tls-certificates/` except for the last step of generating the server certificate.

### Generate the certificates and keys

If existing (probably only in bionic), comment the line `RANDFILE = $ENV::HOME/.rnd` in `/usr/lib/ssl/openssl.cnf` to avoid an error about not being able to open rand file.

Generate key and certificate for root CA

```
openssl genrsa -out ca.key 4096
openssl req -new -x509 -days 3560 -key ca.key -out ca.cert.pem
```

Generate key and server certificate

```
# Private key
openssl genrsa -out myldap.key 4096

# Certificate signing request. In the common name, set the name of the server
openssl req -new -key myldap.key -out myldap.csr

```

Generate extension file for the CSR with the following contents. It seems that the Subject Alternative Names are important. Name `myldap.cnf`

```
[v3_ca]
basicConstraints = CA:FALSE
nsCertType = server
nsComment = "OpenSSL Generated Server Certificate"
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid,issuer:always
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names
[alt_names]
DNS.1 = myldap 
```

Generate the server certificate

```
openssl x509 -req -sha512 -days 3650 -extfile myldap.cnf -CA ca.cert.pem -CAkey ca.key -CAcreateserial -in myldap.csr -out myldap.crt -extensions v3_ca
```

Check the output, including the SAN (Subject Alternative Names)

```
openssl x509 -noout -text -in myldap.crt
```

Check that the created certificate can be validated by the root CA

```
openssl verify -CAfile ca.cert.pem myldap.crt
```

### Enable TLS in the server

Source `https://www.golinuxcloud.com/configure-openldap-with-tls-certificates/`

The best way is to enable StartTLS instead of ldaps. This uses port 389, the same as for LDAP, but the connection is upgraded, instead of port 636.

Copy the key and server certificate to some location in the server, and the CA certificate in another location. For example

```
# Copy here myldap.crt and myldap.key
mkdir /usr/local/etc/openldap/certs

# Copy here ca.cert.pem
mkdir /usr/local/etc/openldap/cacerts
```

Those directories must be enabled in apparmor config, adding `/usr/local/etc/openldap/** r,` to `/etc/apparmor.d/usr.sbin.slapd`.

Modify the configuration to enable TLS in the server, using the below variables, pointing to the certificates copied. TLSVerifyClient should be allow by default but it isn't, and needs to be modified. There is a configuration also to set the Root CA, which should be done first according to some error reports in Stack Overflow.

```
cat <<EOF > modifyConfigForCerts.ldif
dn: cn=config
changetype: modify
add: olcTLSCACertificateFile
olcTLSCACertificateFile: /usr/local/etc/openldap/cacerts/ca.cert.pem

dn: cn=config
changetype: modify
replace: olcTLSCertificateKeyFile
olcTLSCertificateKeyFile: /usr/local/etc/openldap/certs/myldap.key
-
replace: olcTLSCertificateFile
olcTLSCertificateFile: /usr/local/etc/openldap/certs/myldap.crt
-
replace: olcTLSVerifyClient
olcTLSVerifyClient: allow


# Apply configuration
ldapmodify -w secret -D "cn=admin,cn=config"  -f modifyConfigForCerts.ldif
```

The server configuration is enabled in this way. No need to udpate any other configuration file.

### Enable TLS in the client

Modify the client configuration (in the client machine) to trust the certification authority certificate, adding in `/usr/local/etc/openldap/ldap.conf`

```
TLS_CACERT /usr/local/etc/openldap/cacerts/ca.cert.pem
```

To add the certificate globally in the machine, rename `ca.cert.pem` to `ca.cert.crt` and copy to `/usr/local/share/ca-certificates`. Then execute `update-ca-certificates -f`. Some hints here:

* The certificate must have a .crt extension. pem and crt are the same format and a simple rename can be done.
* The `-f` flag is for "flushing". It will recreate the whole certificate structure
* The message `rehash: warning: skipping ca-certificates.crt,it does not contain exactly one certificate or CRL` can be ingnored. But other messages should not be ignored

If this is done, there is no need to modify `TLS_CACERT`

To verify that TLS is working, use

```
# Notice that the dns name in the certificate must be used
ldapsearch -x -ZZ -H ldap://myldap
```








