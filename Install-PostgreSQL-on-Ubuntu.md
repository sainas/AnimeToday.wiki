## apt install postgres
```
sudo apt-get install postgresql postgresql-contrib
```
```
sudo service postgresql start
```
## Create new user 

```
sudo su - postgres
psql
```
```
postgres=# CREATE DATABASE airflow;
CREATE DATABASE
postgres=# CREATE USER airflow PASSWORD 'airflow';
CREATE ROLE
postgres=# GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO airflow;
GRANT
```
```
sudo service postgresql restart
```

## Configuration: hba_file and postgresql.conf
Two ways to find the position of these file
### Find the config ile
```
sudo su - postgres
psql
```
Then
```SHOW hba_file;```

OR

```
ps aux  | grep 'postgres *-D'
```

https://askubuntu.com/questions/256534/how-do-i-find-the-path-to-pg-hba-conf-from-the-shell
### pg_hba.conf
Open the file with a text editor (vi, emacs or nano), and change the ipv4 address to 0.0.0.0/0 and the ipv4 connection method from md5 (password) to trust if you don't want to use a password to connect to the database.
```
# Modify /usr/local/var/postgres/pg_hba.conf to add Client Authentication Record
host    all         all         0.0.0.0/0          md5 
# 0.0.0.0/0 stands for all ips; use CIDR address to restrict access; md5 for pwd authentication
```

### postgresql.conf
```
# Change the Listen Address in /usr/local/var/postgres/postgresql.conf
listen_addresses = '*'
```
 Sometime there is a `# ` ahead!! Remove it!!!!
```
sudo service postgresql restart
```
## Test
Try

```
psql    --host=18.235.220.83    --port=5432    --username=airflow    --password    --dbname=airflow
```

`host` can be : 

- 18.235.220.83
- ec2-18-235-220-83.compute-1.amazonaws.com
- ip-10-0-0-7 (if they need to be in the same cluster or security group? Haven't test)

If not work Check:

- `pg_hba.conf` change the ipv4 address to 0.0.0.0/0 and the ipv4 connection method from md5 (password) to trust 

- `postgresql.conf` file to open the listen address to all ip addresses:

  ```listen_addresses = '*'.```

  Sometime there is a `# ` ahead!! Remove it!!!!

- Restart postgre service

  ```
  sudo service postgresql restart
  ```

- AWS security group : Inbound TCP ALL (But All traffic may include this, unsure if it's necessary)

- Your password is wrong! Reset user and password.

## install python library psycopg2

```
pip install psycopg2-binary
```
Optional
```
pip install futures pandas SQLAlchemy psycopg2 celery redis flower flask-bcrypt boto3 ldap3 pymssql azure-servicebus
```
