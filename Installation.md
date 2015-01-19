# Installation

## Required Software
* MySQL 5.x 
* MongoDB 2.x
* Tomcat 7.x

## System environment
* CentOS 6

### Install Mysql
`yum install mysql-server`
`/sbin/service mysqld start`
`mysql_secure_installation`
`/sbin/service mysqld start`
`chkconfig mysqld on`

* [Reference](http://www.rackspace.com/knowledge_center/article/installing-mysql-server-on-centos)

### Import CSN Schema
`mysql -uroot -p < csn_db_schema.sql`

### MongoDB Install
* [Manual](http://docs.mongodb.org/manual/tutorial/install-mongodb-on-red-hat-centos-or-fedora-linux/)
