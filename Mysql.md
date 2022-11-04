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