## MySQLの起動
Cloud9上でMySQLを使い始める時に最初に参照するドキュメントは、[Setting Up MySQL](https://community.c9.io/t/setting-up-mysql/1718)なので、細かい手順等で迷ったらココを参照して下さい。  
Cloud9上でMySQLを起動させるには、mysql-ctl startコマンドを使います。以下は、mysql-ctlコマンドの例です
```
YourName:~/workspace $ mysql-ctl ?
Usage: mysql-ctl [start|restart|stop|status|cli|install]
YourName:~/workspace $ mysql-ctl status
MySQL is stopped
YourName:~/workspace $ mysql-ctl start
Installing MySQL
 * Stopping MySQL database server mysqld
   ...done.
 * Starting MySQL database server mysqld
   ...done.
 * Checking for tables which need an upgrade, are corrupt or were 
not closed cleanly.

MySQL 5.5 database added.  Please make note of these credentials:

       Root User: YourName
   Database Name: c9

 * Starting MySQL database server mysqld
   ...done.
YourName:~/workspace $ 
```

## 文字コードの確認
MySQLを起動させたら、以下のMySQLコマンドでシステムの文字コードを確認します。日本語を含む文字コードを扱う場合には、通常UTF8を指定します。
```
YourName:~/workspace (master) $ mysql-ctl cli
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 55
Server version: 5.5.54-0ubuntu0.14.04.1 (Ubuntu)

Copyright (c) 2000, 2016, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> show variables like "char%";
+--------------------------+----------------------------+
| Variable_name            | Value                      |
+--------------------------+----------------------------+
| character_set_client     | utf8                       |
| character_set_connection | utf8                       |
| character_set_database   | utf8                       |
| character_set_filesystem | binary                     |
| character_set_results    | utf8                       |
| character_set_server     | utf8                       |
| character_set_system     | utf8                       |
| character_sets_dir       | /usr/share/mysql/charsets/ |
+--------------------------+----------------------------+
8 rows in set (0.00 sec)
mysql> 
```
上記の設定になっている場合には、UTF8で文字コードが処理される状態となります。
通常、Cloud9上のMySQLを起動した直後は
```
mysql> show variables like "char%";
+--------------------------+----------------------------+
| Variable_name            | Value                      |
+--------------------------+----------------------------+
| character_set_client     | utf8                       |
| character_set_connection | utf8                       |
| character_set_database   | latin1                     |
| character_set_filesystem | binary                     |
| character_set_results    | utf8                       |
| character_set_server     | latin1                     |
| character_set_system     | utf8                       |
| character_sets_dir       | /usr/share/mysql/charsets/ |
+--------------------------+----------------------------+
8 rows in set (0.00 sec)
```
と、latain1に設定されている状態となるので、/etc/mysql/my.confファイルでシステムの文字コードがUTF8になるように設定を変更してください。

## 文字コードの修正
Cloud9上のMySQLの設定ファイル(my.conf)は、/etc/mysql/my.confにあるので、このmy.confファイルをsudoを使って編集します。
```
$ sudo vi /etc/mysql/my.cnf
```
MySQLの文字コードをUTF8に設定するには、[client]と[mysqld]の2箇所にそれぞれ文字コードがUTF8で扱うように設定を追加します。
```
[client]
port            = 3306
socket          = /var/run/mysqld/mysqld.sock
default-character-set   = utf8
 
 :
 :
[mysqld]
#
 :
 :
# ssl-key=/etc/mysql/server-key.pem
character-set-server    = utf8
```
my.confファイルの編集後、mysqldを再起動する必要があるので、mysql-ctl restartコマンドでmysqldをリスタートさせます。
```
$ mysql-ctl restart
```
リスタート完了後は、show variablesコマンドで、データベースシステムの文字コードが変更されていることを確認します
```
$ mysql-ctl cli
mysql> show variables like "char%";
```

## Databaseのリストア
文字コードの設定が完了したら、課題で使うデータベース(Shop）とテーブル（shop_product, shop_staff）を作成します。トレーニング開始時には、データベースの作成、テーブルの作成を行ましたが、dump.sqlファイルに必要なデータベースとテーブルの作成を含めているので、以下のmysqlコマンドを実行することでリストアが完了します。
```
$ mysql -f -u root -p < dump.sql
Enter password: 
ERROR 1049 (42000) at line 10: Unknown database 'Shop'
ERROR 1046 (3D000) at line 12: No database selected
ERROR 1046 (3D000) at line 13: No database selected
ERROR 1008 (HY000) at line 14: Can't drop database 'Shop'; database doesn't exist
$
```
新規の場合には、上記のように4つエラーが表示されますが、-fオプションでエラーは無視して次のSQL文を実行するのでdump.sqlが全て実行されているはずです。

Shopデータベースが作成されているか、確認をして完了となります。
---
$ mysql-ctl cli
mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| Shop               |
| c9                 |
| mysql              |
| performance_schema |
| phpmyadmin         |
+--------------------+
6 rows in set (0.00 sec)

mysql> 
---