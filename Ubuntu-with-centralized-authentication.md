## Setup centralized authentication in Ubuntu

Mainly taken from `https://ubuntu.com/server/docs/service-ldap-usage` and `https://ubuntu.com/server/docs/service-sssd-ldap`.

In the examples, `vm2` is the LDAP server and `vm3` is the client.

### Configure the LDAP server

Install an OpenLDAP following the instructions elsewhere in this wiki.

TLS must be enabled. Obviously, the CA certificate must be installed in the client machines.

Use `sudo dpkg-reconfigure slapd` to change the default database to some organization different than example. For instance, `dc=telco,dc=minsait,dc=com` and create a management account with a known password. In the examples, `cn=admin,dc=telco,dc=minsait,dc=com` with password `admin` will be used.

### Configure the client machine

#### Certificates

Install the CA certificate used in the OpenLDAP server, copying it to `/usr/local/share/ca-certificates` in `crt` format and executing `update-ca-certificates`.

Check that TLS enabled access is possible to the LDAP server

```
ldapwhoami -x -ZZ -H ldap://vm2
```

#### sssd

Install sssd

```
sudo apt install sssd-ldap ldap-utils
```

Create the `/etc/sssd/sssd.conf` configuration file, with permissions 0600 and ownership root:root, and this content:

```
[sssd]
config_file_version = 2
domains = telco.minsait.com

[domain/example.com]
id_provider = ldap
auth_provider = ldap
ldap_uri = ldap://vm2
cache_credentials = True
ldap_search_base = dc=telco,dc=minsait,dc=com
# Optionally
debug_level = 6
```

If `cache_credentials` is `False`, the unavailability of the LDAP server will cause users not logging in.

Restart the service with `sudo systemctl start sssd.service`.

The logs will be written in the directory `/var/log/sssd/`.

#### Enable automatic home directory creation

```
sudo pam-auth-update --enable mkhomedir
```

#### Helper scripts for user management

The scripts in the `ldapscripts` package are used to initialize the LDAP server and manage users and groups.

```
sudo apt-get update
sudo apt install ldapscripts
```

The configuration file resides in `/etc/ldapscripts/ldapscripts.conf`.

Edit the following entries
```
# DEBIAN: value from /etc/nslcd.conf (uri) is used.
SERVER="ldap://vm2"

# Suffixes
# DEBIAN: values from /etc/nslcd.conf (base maps) are used.
SUFFIX="dc=telco,dc=minsait,dc=com" # Global suffix
GSUFFIX="ou=Groups"        # Groups ou (just under $SUFFIX)
USUFFIX="ou=People"         # Users ou (just under $SUFFIX)
MSUFFIX="ou=Computers"      # Machines ou (just under $SUFFIX)

# Simple authentication parameters
# The following BIND* parameters are ignored if SASLAUTH is set
BINDDN="cn=admin,dc=telco,dc=minsait,dc=com"
```

The bind password is located in the file `/etc/ldapscripts/ldapscripts.passwd`. It should be generated with 

```
echo -n "<password> > /etc/ldapscripts/ldapscripts.passwd
```

Logs are writen in `/var/log/ldapscripts.log`, but this can be changed in the configuration file.

Templates can be used. Examples are located in `/etc/ldapscripts/ldapscripts.conf`.

#### Usage

From the machine where ldapscripts are installed

```
sudo ldapinit
sudo ldapgroupadd mygroup
sudo ldapuseradd myself mygroup
# Follow the instructions
sudo ldapsetpasswd myself
```









