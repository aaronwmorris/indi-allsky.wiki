## Install
```
sudo apt-get install mariadb-server
```

## Create database
```
# assuming no password connecting to root from localhost
sudo mysql -u root

CREATE DATABASE indi_allsky
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

## Create user
```
# no ssl
GRANT ALL PRIVILEGES ON indi_allsky.* TO 'indi_allsky_own'@'localhost' IDENTIFIED BY 'password';

# ssl
GRANT ALL PRIVILEGES ON indi_allsky.* TO 'indi_allsky_own'@'%' IDENTIFIED BY 'password' REQUIRE SSL;
```

## Connection strings

File:  `/etc/indi-allsky/flask.json`

### mysqlconnector
```
# socket
"SQLALCHEMY_DATABASE_URI": "mysql+mysqlconnector://indi_allsky_own:password@/indi_allsky?unix_socket=/var/run/mysqld/mysqld.sock",

# no ssl
"SQLALCHEMY_DATABASE_URI": "mysql+mysqlconnector://indi_allsky_own:password@localhost:3306/indi_allsky",

# ssl
"SQLALCHEMY_DATABASE_URI": "mysql+mysqlconnector://indi_allsky_own:password@hostname:3306/indi_allsky?ssl_ca=/etc/ssl/certs/ca-certificates.crt&ssl_verify_identity",
```

### PyMySQL
```
# socket
"SQLALCHEMY_DATABASE_URI": "mysql+pymysql://indi_allsky_own:password@/indi_allsky?unix_socket=/var/run/mysqld/mysqld.sock",

# no ssl
"SQLALCHEMY_DATABASE_URI": "mysql+pymysql://indi_allsky_own:password@localhost:3306/indi_allsky",

# ssl
"SQLALCHEMY_DATABASE_URI": "mysql+pymysql://indi_allsky_own:password@hostname:3306/indi_allsky?ssl_ca=/etc/ssl/certs/ca-certificates.crt&ssl_verify_identity=false",
```

## SSL config
```
# File: /etc/mysql/mariadb.conf.d/50-server.cnf

[mysqld]
bind-address = 127.0.0.1
#bind-address = 0.0.0.0

...

ssl-ca = /etc/mysql/ssl/indi-allsky_mysql.pem
ssl-cert = /etc/mysql/ssl/indi-allsky_mysql.pem
ssl-key = /etc/mysql/ssl/indi-allsky_mysql.key

require-secure-transport = on

...

innodb_file_per_table = 1
lower_case_table_name = 0
innodb_flush_log_at_trx_commit = 0
```

## Database setup
* If you have existing configuration in a sqlite database, you can follow these instructions to migrate
    * https://github.com/aaronwmorris/indi-allsky/wiki/Database-conversion
* If you want to start from scratch, delete the existing migrations from the sqlite database and ensure the connection URL is updated in `/etc/indi-allsky/flask.json`

        rm -f /var/lib/indi-allsky/migrations/versions/*.py
        flask db revision --autogenerate
        flask db upgrade head