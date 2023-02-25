## Create database
```
CREATE DATABASE indi_allsky
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

## Create user
```
# no ssl
GRANT ALL PRIVILEGES ON indi_allsky.* TO 'username'@'localhost' IDENTIFIED BY 'password';

# ssl
GRANT ALL PRIVILEGES ON indi_allsky.* TO 'username'@'%' IDENTIFIED BY 'password' REQUIRE SSL;
```

## Connection strings

### mysqlconnector
```
# socket
"SQLALCHEMY_DATABASE_URI": "mysql+mysqlconnector://username:password@/indi_allsky?unix_socket=/var/run/mysqld/mysqld.sock",

# no ssl
"SQLALCHEMY_DATABASE_URI": "mysql+mysqlconnector://username:password@localhost:3306/indi_allsky",

# ssl
"SQLALCHEMY_DATABASE_URI": "mysql+mysqlconnector://username:password@hostname:3306/indi_allsky?ssl_ca=/etc/ssl/certs/ca-certificates.crt&ssl_verify_identity",
```

### PyMySQL
```
# socket
"SQLALCHEMY_DATABASE_URI": "mysql+pymysql://username:password@/indi_allsky?unix_socket=/var/run/mysqld/mysqld.sock",

# no ssl
"SQLALCHEMY_DATABASE_URI": "mysql+pymysql://username:password@localhost:3306/indi_allsky",

# ssl
"SQLALCHEMY_DATABASE_URI": "mysql+pymysql://username:password@hostname:3306/indi_allsky?ssl_ca=/etc/ssl/certs/ca-certificates.crt&ssl_verify_identity=false",
```

## SSL config
```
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