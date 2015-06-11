# Installation

## Required Software
* JDK 8
* Maven 3
* MySQL 5.x 
* MongoDB 2.x
* Tomcat 7.x
* git


## System environment
* I tested CSN runtime system on CentOS 7

### Install JDK
* http://tecadmin.net/install-java-8-on-centos-rhel-and-fedora/

### Install Mysql
```Shell
# yum install mysql-server
# /sbin/service mysqld start
# mysql_secure_installation
# /sbin/service mysqld start
# chkconfig mysqld on
```
* [Reference](http://www.rackspace.com/knowledge_center/article/installing-mysql-server-on-centos)

### Import CSN Schema
```Shell
# mysql -uroot -p < csn_db_schema.sql
```

### MongoDB Install
* [Manual](http://docs.mongodb.org/manual/tutorial/install-mongodb-on-red-hat-centos-or-fedora-linux/)

### Tomcat Install
```Shell
# sudo wget http://mirror.apache-kr.org/tomcat/tomcat-8/v8.0.23/bin/apache-tomcat-8.0.23.tar.gz
# sudo tar xzf apache-tomcat-8.0.23.tar.gz -C /usr/share/
# sudo mv /usr/share/apache-tomcat-8.0.23/ /usr/share/tomcat8
```
### Packaging
* csn-middleware 폴더에서 먼저 csn-middleware.jar를 패키징
```Shell
# mvn install
```

* csn-restapi 폴더에서 먼저 csn-restapi.war를 패키징
```Shell
# mvn install
```
