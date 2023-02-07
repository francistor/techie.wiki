## Installation

```
sudo apt-get install mysql-server
```
After this, the auth_socket authentication plugin only is enabled. So you must connect to the database using `sudo` on the same host.

```
sudo mysql
```


## Enabling remote connections

Create a user francisco that can connect from any host

```
sudo mysql
CREATE USER 'francisco'@'%' IDENTIFIED BY 'francisco';
GRANT ALL PRIVILEGES ON *.* TO 'francisco'@'%' WITH GRANT OPTION;
```

## Replication test

Create the configuration files to be imported in the master and in the replica, as my.cnf in the directories `conf-main.d` and `conf-replica1.d` respectively

For the master

```
[mysqld]

skip-host-cache
skip-name-resolve
datadir=/var/lib/mysql
socket=/var/run/mysqld/mysqld.sock
secure-file-priv=/var/lib/mysql-files
user=mysql

pid-file=/var/run/mysqld/mysqld.pid

# Added for GTID replication
# MASTER
server-id = 1
log-bin = mysql-bin
binlog_format = row
gtid-mode=ON
enforce-gtid-consistency=ON
log-slave-updates

[client]
socket=/var/run/mysqld/mysqld.sock

```

For the replica

```
[mysqld]

skip-host-cache
skip-name-resolve
datadir=/var/lib/mysql
socket=/var/run/mysqld/mysqld.sock
secure-file-priv=/var/lib/mysql-files
user=mysql

pid-file=/var/run/mysqld/mysqld.pid

# Added for GTID replication
# REPLICA-1
server-id = 11
log-bin = mysql-bin
relay-log = relay-log-server
gtid-mode=ON
enforce-gtid-consistency=ON
log-replica-updates=ON
#read-only = ON

[client]
socket=/var/run/mysqld/mysqld.sock
```

Launch two mysql docker instances

```
# Start source
docker run --name mysql-main -p  13306:3306 -v /home/francisco/mysql/conf-main.d:/etc/mysql/conf.d -e MYSQL_ROOT_PASSWORD=root -d mysql:8.0.32

# Start replica
docker run --name mysql-replica1 -p  23306:3306 -v /home/francisco/mysql/conf-replica1.d:/etc/mysql/conf.d -e MYSQL_ROOT_PASSWORD=root -d mysql:8.0.32
```
Create the replication user in the main server

```
# Create replication user
cat << EOF | mysql -h 127.0.0.1 -P 13306 -u root -proot
  CREATE USER 'replication_user'@'%' IDENTIFIED WITH mysql_native_password BY 'secret';
  GRANT REPLICATION SLAVE ON *.* TO 'replication_user'@'%';
  FLUSH PRIVILEGES;
EOF
```

Insert some test data

```
# Create some test data
cat << EOF | mysql -h 127.0.0.1 -P 13306 -u root -proot
  CREATE DATABASE IF NOT EXISTS test;
  USE test;
  CREATE TABLE IF NOT EXISTS test (Id INT AUTO_INCREMENT PRIMARY KEY, Val VARCHAR(32) NOT NULL);
  INSERT INTO test (Val) values (1);
  INSERT INTO test (Val) values (2);
EOF
```
Backup everything

```
# Dump database
mysqldump --all-databases -flush-privileges --single-transaction --flush-logs --triggers --routines --events -hex-blob --host=127.0.0.1 --port=13306 --user=root --password=root> backup.sql
```

Import into replica

```
# Import database
mysql -h 127.0.0.1 -P 23306 -u root -proot < backup.sql
```

Setup the replica. Notice that we need the ip address of the host.

```
# Configure replica
cat << EOF | mysql -h 127.0.0.1 -P 23306 -u root -proot
  CHANGE REPLICATION SOURCE TO
  SOURCE_USER='replication_user',
  SOURCE_PASSWORD='secret',
  SOURCE_HOST='192.168.0.19',
  SOURCE_PORT=13306,
  SOURCE_AUTO_POSITION=1;
  
  START REPLICA;
EOF
```

Check the replication status

```
echo "show replica status\G"|mysql -h 127.0.0.1 -P 23306 -u root -proot
```

Add additional test data

```
# Add some test data
cat << EOF | mysql -h 127.0.0.1 -P 13306 -u root -proot
  USE test;
  INSERT INTO test (Val) values (3);
  INSERT INTO test (Val) values (4);
EOF
```