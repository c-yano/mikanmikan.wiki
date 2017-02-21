# コードの取得
`# git pull https://github.com/c-yano/mikanmikan.git`

# イメージのビルド
```
# cd mikanmikan
# docker build -t <image_name>:<tag_name> .
```
# コンテナの起動
サンプルデータを利用しない場合  
`# docker run -d -p 80:80 --name <container_name> <image_name>:<tag_name>` 
 
サンプルデータを利用する場合  
`# docker run -d -v $PWD/dump.sql:/dump.sql -v $PWD/sqldata.sql:/sqldata.sql -p 80:80 --name <container_name> <image_name>:<tag_name>`  

# サンプルデータのインポート(Option)
```
# docker exec -it <container_name> /bin/bash
# mysql
mysql> create database Shop;
mysql> exit
# mysql Shop < dump.sql
# mysql Shop < sqldata.sql
# exit
```