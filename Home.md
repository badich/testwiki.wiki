
# GIT
Have git in your path. Command line binaries for GIT can be obtained from here: https://git-scm.com/downloads

When using GIT from the CGI network, use the following commands to set up the proxy connection:
```shell
git config --global http.proxy http://fr-proxy.groupinfra.com:3128
git config --global https.proxy  http://fr-proxy.groupinfra.com:3128
```

Disable SSL when cloning :
```shell
git -c https.sslVerify=false clone [URL]
```

# MySQL Installation
Download the community edition installer from http://dev.mysql.com/downloads/mysql/5.6.html#downloads
Version 5.6 is the target version used in Michelin environments.

You just need to install the server part : perform a “Server Only” installation.    
Use **michelin** as the server password when prompted.
You don’t need to create anything else during installation, we will create the needed database and user manually.

## Create the M2T database
Launch the MySQL Command Line client with the shortcut that was created by the MySQL installer.    
Enter the password when prompted (**michelin**).
Type the following commands :
```sql
CREATE USER M2T_DBA@'localhost' IDENTIFIED BY 'M2T_DBA';
CREATE DATABASE M2T CHARACTER SET utf8 COLLATE utf8_bin;
GRANT ALL ON M2T.* TO M2T_DBA@'localhost';
```
If you ever need to drop this database in the future, simply type 
```sql
DROP DATABASE M2T;
```
It can be useful if liquibase can’t update the DB because some changes were manually made in migrations.xml. In this case, just drop and recreate the database:
```sql
DROP DATABASE M2T;
CREATE DATABASE M2T CHARACTER SET utf8 COLLATE utf8_bin;
```
Liquibase will then recreate all the missing parts.

# Frontend application development tools
## Install Node.js
### Set the proxy for the NPM tool
When using NPM from the CGI network, use the following commands to set up the proxy connection:
```shell
npm config set proxy http://fr-proxy.groupinfra.com:3128
npm config set https-proxy http://fr-proxy.groupinfra.com:3128
```
If you ever need to unset the proxy for npm, the following commands should be used:
```shell
npm config delete proxy
npm config delete https-proxy
```
### Install gulp & gulp-concat
Source : https://medium.com/@dickeyxxx/best-practices-for-building-angular-js-apps-266c1a4a6917#.xsypumwn9
```shell
npm install --global gulp
npm install --save-dev gulp gulp-concatconfig 
```
## Set the proxy for bower
Edit the npc-angular/.bowerrc file  
Add the 2 following lines:
```txt
"proxy":"http://fr-proxy.groupinfra.com:3128",
"https-proxy":"http://fr-proxy.groupinfra.com:3128"
```

## Start the angular application
```shell
cd npc-angular
npm start
```
Open http://localhost:8000/app to access the login screen.

## Connecting to the application
To connect you must use an account defined in the tomcat-users.xml file. This user must have at least the “User” role.

## Eclipse
In Eclipse, make sure that Tomcat is given plenty of time to start. The Liquibase task that we execute during the application startup can take a very long time the first time it is run ( approx. 10 minutes ).

## Install for Tomcat.

To launch Tomcat, you need .keyStore in your user folder. Use the following command and answer all question to generate .keyStore.
```shell
keytool -genkeypair
```