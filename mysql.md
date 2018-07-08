安装

## 1.安装yum源  https://dev.mysql.com/downloads/mysql/
linux选Red Hat Enterprise Linux / Oracle Linux
点击对应版本的Download后，进入的页面下方的 【No thanks, just start my download.】链接，复制其url地址

```
wget https://dev.mysql.com/get/Downloads/MySQL-8.0/mysql-community-server-8.0.11-1.el7.x86_64.rpm
sudo rpm -Uvh mysql-community-server-8.0.11-1.el7.x86_64.rpm
```
    
## 2.yum安装
```
yum install mysql-community-server
```
## 3.启动
```
service mysqld start
```
## 4.修改密码
默认用户为root，rpm安装时，会生成一个默认的临时密码
会在日志文件打印出来 /var/log/mysqld.log
```
grep 'temporary password' /var/log/mysqld.log
```
mysql用户的密码默认必须包含大小写字母、数字、符号，所以如果想设置简单密码类似
```
alter user 'root'@'localhost' identified by 'root123';
```

如果想设置简单密码
则 mysql8 之前
```
set global validate_password_policy=0;
set global validate_password_length=1;
```
mysql8
```
set global validate_password.policy=0;
set global validate_password.length=1;
```
## 5.创建用户
```
create user 'root'@'%' identified by 'root123';
grant all privileges on *.* to 'root'@'%';
flush priveleges;
```
## 6.忘记root密码
#### 6.1 关闭mysql服务
#### 6.2 以安全模式启动mysql
```
cd /usr/local/mysql/bin 
sudo su
./mysqld_safe --skip-grant-tables &
```
#### 6.3 修改密码
新开终端
```
alias mysql=/usr/local/mysql/bin/mysql;
mysql;
mysql>use mysql;
mysql>flush privileges;
mysql>set password for 'root'@'localhost'=password('新密码');
```
#### 6.4 重启mysql服务
ps -ef | grep mysql
通过kill命令关闭所有mysql进程

重新启动mysql
```
service mysqld start
```