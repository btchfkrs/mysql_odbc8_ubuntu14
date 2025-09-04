# MySQL ODBC 8.0 Connector on Ubuntu 14 for Asterisk

## Problem Description
On **Ubuntu 14**, the default ODBC driver (5.3) is too old to connect to **MySQL 8 / Percona 8** databases when users are created with the `caching_sha2_password` authentication plugin.  
ODBC 5.3 only supports `mysql_native_password`.  
The required ODBC 8 driver is not provided for Ubuntu 14 (only for Ubuntu 16 and newer).

> Yeah, I know, extremely rare case one might need something like this. But hey, I needed it in an old project that the company was not interested in spending resources to save from tech debt, so I had to work with what was given. Shared it, as it may prove to be of use to someone else as well.

## Solution Overview
The workaround is to download the official **MySQL Connector/ODBC 8.0.11** (Linux - Generic, Architecture Independent, DEB package tarball), manually install it on Ubuntu 14, and adapt the environment to load it.  
This enables **Asterisk** to interact with a MySQL 8 database from Ubuntu 14.

---

## Installation and Configuration Steps

### 1. Download the DEB package manually
Visit the MySQL downloads page, choose **Linux - Generic (Architecture Independent), DEB Package**, and download the tarball (part of this repository just in case):
```
https://downloads.mysql.com/archives/c-odbc/

mysql-connector-odbc-8.0.11-linux-glibc2.12-x86-64bit.tar.gz
```

### 2. Extract the files
```bash
tar -xzf mysql-connector-odbc-8.0.11-linux-glibc2.12-x86-64bit.tar.gz
cd mysql-connector-odbc-8.0.11-linux-glibc2.12-x86-64bit/
```

### 3. Install manually to a custom location
```bash
mkdir -p /opt/odbc8
cp lib/*.so /opt/odbc8/
```

### 4. Register the new driver in `/etc/odbcinst.ini`
```ini
[MySQL8]
Description = MySQL ODBC 8.0 Driver (manual)
Driver      = /opt/odbc8/libmyodbc8w.so
```

### 5. Verify driver registration
```bash
odbcinst -q -d
odbcinst -q -d -n "MySQL8"
```

Expected output:
```
[MySQL8]
Description = MySQL ODBC 8.0 Driver (manual)
Driver      = /opt/odbc8/libmyodbc8w.so
```

### 6. Configure DSN in `/etc/odbc.ini`
```ini
[project]
Driver   = MySQL8
Server   = 127.0.0.1
Port     = 6446
Database = project_db
User     = project_user
Password = db_password
```

### 7. Fix missing shared libraries
If dependencies are missing:
```bash
ldd /opt/odbc8/libmyodbc8w.so
```

On Ubuntu 14, it usually shows:
```
libodbcinst.so.2 => not found
```

Fix by installing unixODBC (if not yet installed) and creating a symlink:
```bash
sudo apt-get install unixodbc

sudo ln -s /usr/lib/x86_64-linux-gnu/libodbcinst.so.1.0.0 /usr/lib/x86_64-linux-gnu/libodbcinst.so.2
```

Re-check:
```bash
ldd /opt/odbc8/libmyodbc8w.so
```

### 8. Test the DSN
```bash
isql -v project
```

### 9. Configure Asterisk `res_odbc.conf`
```ini
[project]
enabled => yes
dsn => project
username => project_user
password => db_password
pre-connect => yes
max_connections => 50
sanitysql => SELECT 1
```

Reload:
```bash
module reload res_odbc.so
odbc show
```

Expected output:
```
ODBC DSN Settings
-----------------
Name:   project
DSN:    project
Username: project_user
Connected: yes
```

✅ `Connected: yes` confirms success.  
❌ If it says `Connected: no`, check the logs.

### 10. Configure `func_odbc.conf` (optional)
```ini
[QUERY_project]
dsn = project
readsql = ${${ARG1}}
writesql = ${${ARG1}}
mode = multirow
synopsis = Run MySQL query via project DSN
```

Test:
```bash
odbc show dsn
```

---

## Conclusion
By manually installing **MySQL Connector/ODBC 8.0.11** and fixing library compatibility, you can make **Ubuntu 14 + Asterisk** work with **MySQL 8** using `caching_sha2_password` authentication.
