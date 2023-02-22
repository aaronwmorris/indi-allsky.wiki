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
# no ssl
"SQLALCHEMY_DATABASE_URI": "mysql+mysqlconnector://username:password@localhost/indi_allsky",

# ssl
"SQLALCHEMY_DATABASE_URI": "mysql+mysqlconnector://username:password@localhost/indi_allsky?ssl_ca=/etc/ssl/certs/ca-certificates.crt&ssl_verify_identity",
```

### PyMySQL
```
# no ssl
"SQLALCHEMY_DATABASE_URI": "mysql+pymysql://username:password123@localhost/indi_allsky",

# ssl
"SQLALCHEMY_DATABASE_URI": "mysql+pymysql://username:password123@localhost/indi_allsky?ssl_ca=/etc/ssl/certs/ca-certificates.crt&ssl_verify_identity=false",
```