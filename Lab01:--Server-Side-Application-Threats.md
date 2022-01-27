## Problem Statement

- On the provided server, download the provided application binary and run it as a service.
- Try to list out the directory content if we are able to list it or not.
- Deploy the patched version of the application and remove nginx from in-between.
- Install MySQL on the same server for SQL-based applications.
- Setup another SQL-based application and try to inject SQL query.
- To remediate SQL injection-based application, deploy the patch version of it.

### Good to Do

- Setup nginx as webserver and customize the configuration to stop directory traversal.


**Directory Traversal Application**

Application - https://github.com/OT-TRAINING/DevSecOps/releases/download/v1.0/directory-traversal

Patched Application - https://github.com/OT-TRAINING/DevSecOps/releases/download/v1.0/directory-traversal-patched

**SQL Injection Application**

Application - https://github.com/OT-TRAINING/DevSecOps/releases/download/v1.0/sql-app

Patched Application - https://github.com/OT-TRAINING/DevSecOps/releases/download/v1.0/sql-app-patched

## Solution Directory Traversal

**Step1: Download the directory traversal based application**

```shell
wget https://github.com/OT-TRAINING/DevSecOps/releases/download/v1.0/directory-traversal
```

**Step2: Run the binary as an application on the server**

```shell
chmod +x directory-traversal
./directory-traversal
```

**Step3: Try to list out the files from your local system**

```shell
curl http://<public_ip>:3000/../../etc/passwd

curl http://<public_ip>:3000/../../etc/login.defs
```

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/8.png)

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/9.png)

**Step4: Download patched application for directory traversal and run the application**

```shell
wget https://github.com/OT-TRAINING/DevSecOps/releases/download/v1.0/directory-traversal-patched
chmod +x directory-traversal-patched
./directory-traversal-patched
```

**Step5: Try to list out the files from your local system**

```shell
curl http://<public_ip>:3000/../../etc/passwd

curl http://<public_ip>:3000/../../etc/login.defs
```

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/13.png)

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/14.png)

**Step6: Let's check the application response**

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/15.png)

## Solution SQL Injection

**Step1: Install MySQL on the same server for SQL-based applications.**

```shell
sudo apt update
sudo apt install mysql-server
sudo mysql_secure_installation
```
**Make sure root password should be `password`**

Validate login of MySQL.

```shell
mysql -h 127.0.0.1  -u root -p
```

```shell
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';
```

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/19.png)

**Step2: Create database and table inside MySQL based application**

```sql
create database login;

```
```sql
CREATE TABLE users(
    id INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50),
    password VARCHAR(120)
);
```

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/20.png)

**Step3: Insert some user information inside database**

```sql
INSERT INTO users ( username, password ) VALUES ("opstree", "password");
INSERT INTO users ( username, password ) VALUES ("admin", "root");
```

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/21.png)

**Step4: Download and run SQL application***

```shell
wget https://github.com/OT-TRAINING/DevSecOps/releases/download/v1.0/sql-app
chmod +x sql-app
./sql-app
```

Create login.html file in the same directory where sql-app is downloaded

```shell
vim login.html
```

The content of the file will look like this:-

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title></title>
</head>
<body>
    <h1>Login Page</h1>
    <form method="POST" action="/login">
        <input type="text" name="username" placeholder="username">
        <input type="password" name="password" placeholder="password">
        <input type="submit" value="Submit">
    </form>
</body>
</html>
```

```shell
./sql-app
```

**Step5: User login from the browser**

Open <Public_Ip>:8080/login in the browser and use the username and password of the database created by you.

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/22.png)

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/23.png)

Now try to login with username `opstree` and password `wrongpass' or 1=1`

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/24.png)

**Step6: Remediate the SQL application

```shell
wget https://github.com/OT-TRAINING/DevSecOps/releases/download/v1.0/sql-app-patched
chmod +x sql-app-patched
./sql-app-patched
```

Now try to login with username `opstree` and password `wrongpass' or 1=1`

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/26.png)

