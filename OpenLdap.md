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

The directory that hosts the database file needs to be created previously, owned by the user `openldap`

Also, apparmor configured with the correct permissions. Edit `/etc/apparmor.d/usr.sbin.slapd` with the following, and then restart apparmor with `sudo service apparmor restart`

```
# the databases and logs
/var/lib/ldap/ r,
/var/lib/ldap/** rwk,
/var/ldip/ldap-additional r,
/var/lib/ldap-additional/** rwk,

# lock file
/var/lib/ldap/alock kw,
/var/lib/ldap-additional/alock kw,
```

## Backup and restore

With the service stopped, `slapcat -n <database-number> -l <ldif-file>` will dump the contents to an ldif file.

`slapadd -n <database-number> -c -v -l <ldif-file> `will load the contents into the specified database `-c` will force continuing even if errors are found.

The utilities need to be executed as root, and in some circumstances, the created configuration files will have the wrong permissions. Udpate using `chown -R openldap:openldap *` to fix the issue.





