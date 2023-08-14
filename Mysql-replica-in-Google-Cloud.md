## Create a mysql instance in the local machine

```bash
# Make sure the container does not exist already
docker stop mysql-main
docker rm mysql-main

export MYSQL_ROOT_PASSWORD=secret
export NUMBER_OF_ENTRIES=1000

# Launch master
# See available options with "docker run -it --rm mysql:8.0.32 --verbose --help"
docker run --name mysql-main --network sql-net -p 13306:3306 -e MYSQL_ROOT_PASSWORD=$MYSQL_ROOT_PASSWORD -d mysql:8.0.32 --gtid-mode=ON --server-id=1 --log-bin=mysql-bin --enforce-gtid-consistency=ON

# Wait for mysql to be responding
until docker exec mysql-main sh -c "MYSQL_PWD=$MYSQL_ROOT_PASSWORD mysql -u root -e 'select 1'"; do echo 'waiting for mysql to start'; sleep 1; done;

docker exec mysql-main sh -c "
  export MYSQL_PWD=$MYSQL_ROOT_PASSWORD
  echo \"

  -- Create replication user
  FLUSH PRIVILEGES;
  CREATE USER IF NOT EXISTS 'replication_user'@'%' IDENTIFIED WITH mysql_native_password BY 'replication_secret';
  GRANT REPLICATION SLAVE ON *.* TO 'replication_user'@'%';
  FLUSH PRIVILEGES;

  -- Some test data
  DROP DATABASE IF EXISTS MM;
  CREATE DATABASE MM;
  USE MM;

  CREATE TABLE IF NOT EXISTS clients (
      ClientId INT AUTO_INCREMENT PRIMARY KEY,
      ExternalClientId VARCHAR(64) NOT NULL,
      ContractId VARCHAR(64),
      PersonalId VARCHAR(64),
      SecondaryId VARCHAR(64),
      ISP VARCHAR(32),
      BillingCycle INT,
      PlanName VARCHAR(32) NOT NULL,
      BlockingStatus INT NOT NULL,
      PlanOverride VARCHAR(64),
      PlanOverrideExpDate TIMESTAMP,
      AddonProfileOverride VARCHAR(64),
      AddonProfileOverrideExpDate TIMESTAMP,
      NotificationExpDate TIMESTAMP, 
      Parameters JSON, 
      Version INT Default 0
  );


  CREATE UNIQUE INDEX ClientsExternalClientId_idx ON clients (ExternalClientId);
  CREATE INDEX ClientsContractId_idx ON clients (ContractId);
  CREATE INDEX ClientsPersonalId_idx ON clients (PersonalId);

  DELIMITER //
  DROP PROCEDURE IF EXISTS populate //
  CREATE PROCEDURE populate(IN entries INT)
  BEGIN    
      DECLARE i INT unsigned;
      SET i = 0;
      DELETE FROM clients;
      WHILE i < entries DO
          SET i = i+1;
          insert into clients (ExternalClientId, ContractId, PersonalId, PlanName, BlockingStatus) values (CONCAT('External', i), CONCAT('Contract', i), CONCAT('Personal', i), CONCAT('Plan', i), 0);  
      END WHILE;
  END // 
  delimiter ;
  
\"| mysql -u root"

# Populate
docker exec mysql-main sh -c "
  export MYSQL_PWD=$MYSQL_ROOT_PASSWORD
  echo \"
    use MM;
    set autocommit=0;
    call populate($NUMBER_OF_ENTRIES); 
    commit;
\"| mysql -u root"

# Check entries created
docker exec mysql-main sh -c "
  export MYSQL_PWD=$MYSQL_ROOT_PASSWORD
  echo \"
    select count(1) as entries from MM.clients;
\"| mysql -u root"
```

## Create the VM in Google Cloud

Use a container optimized image. E2 Medium size (2GB) is enough for this experiment.

Inject the ssh keys

Create a reverse tunnel to the created VM

```
# ssh -nNT -o TCPKeepAlive=yes -R <remote port>:localhost:<local port>francisco@<remote ip address>
ssh -nNT -o TCPKeepAlive=yes -R 13306:localhost:13306 francisco@34.175.180.157
```

Run the script

```bash
docker stop mysql-replica
docker rm mysql-replica

export MYSQL_ROOT_PASSWORD=secret

docker run --name mysql-replica --network host -e MYSQL_ROOT_PASSWORD=$MYSQL_ROOT_PASSWORD -d mysql:8.0.32 --gtid-mode=ON --server-id=11 --log-bin=mysql-bin --enforce-gtid-consistency=ON

# Wait until available
until docker exec mysql-replica sh -c "MYSQL_PWD=$MYSQL_ROOT_PASSWORD mysql -u root -e 'select 1'"; do echo 'waiting for mysql to start'; sleep 1; done;

# Initial configuration
docker exec mysql-replica sh -c "

  export MYSQL_PWD=$MYSQL_ROOT_PASSWORD

  # Get backup from master
  mysqldump --all-databases --flush-privileges --single-transaction --flush-logs --triggers --routines --events --hex-blob --host=127.0.0.1 -P 13306 --user=root --password=$MYSQL_ROOT_PASSWORD | mysql --init-command='SET autocommit=0;' -u root

  echo \"
    CHANGE REPLICATION SOURCE TO
    SOURCE_USER='replication_user',
    SOURCE_PASSWORD='replication_secret',
    SOURCE_HOST='127.0.0.1',
    SOURCE_PORT=13306,
    GET_MASTER_PUBLIC_KEY=1,
    SOURCE_AUTO_POSITION=1
    FOR CHANNEL 'main';

    START REPLICA;
\"| mysql -u root"

sleep 10;

# Check data has been copied
docker exec mysql-replica mysql -u root -p$MYSQL_ROOT_PASSWORD -e 'select count(1) as entries from MM.clients';
```

