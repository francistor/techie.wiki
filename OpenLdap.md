## Installation

Install a specifc version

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

## Tune initial configuration

Use `sudo dpkg-reconfigure slapd` to modify the default DIT and change the organization to `dc=minsait,dc=com`

## Initial data

Initially there will be an entry of type `organization` with dn `dc=minsait,dc=com` and an entry of type `organizationalrole` with dn `cn=admin,dc=minsait,dc=com`, which will be the rootDN (assuming the corresponding values have been configured using dpkg-reconfigure)

This can be verified using integrated authentication

```
ldapsearch -H ldapi:/// -Y EXTERNAL -b "dc=minsait,dc=com"
```

Or basic authentication

```
ldapsearch -x -wadmin -D "cn=admin,dc=minsait,dc=com" -b "dc=minsait,dc=com"
```

## Add additional database

The directory that hosts the database file needs to be created previously, owned by the user `openldap`

Also, apparmor configured with the correct permissions. Edit `/etc/apparmor.d/usr.sbin.slapd` with the following, and then restart apparmor with `sudo service apparmor restart`

```
# the databases and logs
/var/lib/ldap/ r,
/var/lib/ldap/** rwk,
/var/lib/ldap-additional/ r,
/var/lib/ldap-additional/** rwk,

# lock file
/var/lib/ldap/alock kw,
/var/lib/ldap-additional/alock kw,
```

The following ldif excerpt creates a new database with the mdb backend. It is a modification of the one created by default and available in `/etc/ldap/slapd.d/cn=config/olcDatabase={1}mdb.ldif`. Take into account that the `dn` has to be appended `cn=config`

```ldif
dn: olcDatabase={2}mdb,cn=config
changetype: add
objectClass: olcDatabaseConfig
objectClass: olcMdbConfig
olcDatabase: {2}mdb
olcDbDirectory: /var/lib/ldap-additional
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

The utilities need to be executed as root, and in some circumstances, the created configuration files will have the wrong permissions. Udpate using `chown -R openldap:openldap *` to fix the issue.

## Replication

Load the syncrepl module

```
cat > enable-syncprov.ldif
dn: cn=module{0},cn=config
changetype: modify
add: olcModuleLoad
olcModuleLoad: syncprov.la
^D

sudo ldapadd -Y EXTERNAL -H ldapi:/// -f enable-syncprov.ldif
```

### Provider configuration

Configure the overlay for the desired database. `SpCheckpoint <operations> <minutes> `defines the size/interval of checkpoints

```
cat > syncprov-options.ldif
# Add indexes to the frontend db.
dn: olcDatabase={3}mdb,cn=config
changetype: modify
add: olcDbIndex
olcDbIndex: entryCSN eq
-
add: olcDbIndex
olcDbIndex: entryUUID eq

# syncrepl Provider for desired db
dn: olcOverlay=syncprov,olcDatabase={3}mdb,cn=config
changetype: add
objectClass: olcOverlayConfig
objectClass: olcSyncProvConfig
olcOverlay: syncprov
olcSpCheckpoint: 100 1
olcSpSessionLog: 1000000
^D

sudo ldapadd -Y EXTERNAL -H ldapi:/// -f syncprov-options.ldif
```

Create the replication user

```
cat > replication-user.ldif
dn: cn=syncrepl,ou=aaa,o=ggc
objectClass: simpleSecurityObject
objectClass: organizationalRole
cn: syncrepl
description: Replication user
userPassword: syncrepl
^D

# This user is created in the users database, where integrated authentication is not configured
sudo ldapadd -c -x -wadmin -D "cn=admin,ou=aaa,o=ggc" -f replication-user.ldif

# For a better way to create the user, see https://ubuntu.com/server/docs/service-ldap-replication
```

Add permissions to the replication user, and remove limits

```
cat > replication-user-config.ldif
dn: olcDatabase={3}mdb,cn=config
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
^D

sudo ldapadd -c -Y EXTERNAL -H ldapi:/// -f replication-user-config.ldif
```

## Checkings

In the master Galicia database, check that the syncrepl user is created using

```
ldapsearch -x -wadmin -D "cn=admin,ou=aaa,o=ggc" -b "cn=syncrepl,ou=aaa,o=ggc"
```




