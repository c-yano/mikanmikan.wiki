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
MySQLを起動させたら、以下のMySQLコマンドでシステムの文字コードを確認します。日本語を含む文字コードを扱う場合には、通常UTF-8を指定します。
```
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
上記の設定になっている場合には、UTF-8で文字コードが処理される状態となります。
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
と、latain1に設定されている状態となるので、my.cnf.clientとmy.cnf.serverをコピーしてシステムの文字コードがUTF-8になるように設定を変更してください。

## Databaseのリストア
文字コードの設定が完了したら、課題で使うデータベース(Shop）とテーブル（sho???）を作成します。トレーニング開始時には、データベースの作成、テーブルの作成を行ましたが、dump.sqlファイルにリストア処理を含めているので、以下のmysqlコマンドを実行することでリストアが完了します。
```
$ mysql -f -u root -p < dump.sql
```
