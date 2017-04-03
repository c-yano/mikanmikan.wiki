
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
上記の設定になっていない場合には、my.cnf.clientとmy.cnf.serverをコピーしてシステムの文字コードを設定してください。

## Databaseのリストア
文字コードの設定が完了したら、課題で使うデータベース(Shop）とテーブル（sho???）を作成します。トレーニング開始時には、データベースの作成、テーブルの作成を行ましたが、dump.sqlファイルにリストア処理を含めているので、以下のmysqlコマンドを実行することでリストアが完了します。
```
$ mysql -f -u root -p < dump.sql
```
