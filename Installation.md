# Installation

## Required Software
* JDK 8
* Maven 3
* MySQL 5.x 
* MongoDB 2.x
* Tomcat 7.x
* git


## System environment
* CentOS 6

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
# wget http://apache.mirror.cdnetworks.com/tomcat/tomcat-7/v7.0.57/bin/apache-tomcat-7.0.57.tar.gz
# tar xzf apache-tomcat-7.0.57.tar.gz -C /usr/share/
# mv /usr/share/apache-tomcat-7.0.57/ /usr/share/tomcat7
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
