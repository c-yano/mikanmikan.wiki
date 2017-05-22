## はじめに
tig最新版をCloud9上でインストールしたログは以下の通り  
最後に古い(ver. 1.2)tigは、Cloud9上で使えるようになっていたことが判明したので、古い版でも構わなければ以下は不要で普通にtig使って下さい。コンパイル自体は以下の手順で簡単に完了するので、最新版をインストールした方が（たぶん）使い勝手が良いんじゃないかと思います

## ソースファイルのダウンロード
tigのインストールガイドを見ると、ソースをダウンロードして、make & make installというオールドスタイルでインストールするらしいので、難しいことを考えずに、最新のtgzファイル（ソースファイル）をダウンロードします。  
Tigの最新版をwgetを使ってダウンロード
```
isamukoseda:~/workspace (master) $ wget http://jonas.nitro.dk/tig/releases/tig-2.2.tar.gz
--2017-05-22 04:26:40--  http://jonas.nitro.dk/tig/releases/tig-2.2.tar.gz
Resolving jonas.nitro.dk (jonas.nitro.dk)... 178.63.52.6, 2a01:4f8:120:7384::103
Connecting to jonas.nitro.dk (jonas.nitro.dk)|178.63.52.6|:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 1030062 (1006K) [application/x-gzip]
Saving to: ‘tig-2.2.tar.gz’

100[==========================================================================================================================================>] 1,030,062    203KB/s   in 4.9s   

2017-05-22 04:26:46 (203 KB/s) - ‘tig-2.2.tar.gz’ saved [1030062/1030062]

isamukoseda:~/workspace (master) $ 
```

rootにならないと/usr/local配下にディレクトリやファイルを作れない（と思うの）で、suコマンドでrootに昇格
```
isamukoseda:~/workspace (master) $ sudo su
root@isamukoseda-mikan-4734533:/home/ubuntu/workspace# 
```
tigをダウンロードしたディレクトリを確認する
```
root@isamukoseda-mikan-4734533:/home/ubuntu/workspace# pwd
/home/ubuntu/workspace
```
tigソースファイルの展開先ディレクトリ（/usr/local/src）を確認する（無ければ、/usr/loca/srcを作成）  
/usr/local/srcディレクトリに移動する
```
root@isamukoseda-mikan-4734533:/home/ubuntu/workspace# cd /usr/local/
root@isamukoseda-mikan-4734533:/usr/local# ls
bin  etc  games  heroku  include  lib  man  rvm  sbin  share  src
root@isamukoseda-mikan-4734533:/usr/local# cd src
```
## ソースファイルの展開
tarコマンドを使って、ダウンロードしたファイルを展開する  
（gtarの方が簡単だったかなぁ〜）
```
root@isamukoseda-mikan-4734533:/usr/local/src# ls /home/ubuntu/workspace/
Dockerfile  README.md  common  dump.sql  gazou  httpd.conf  my.cnf.client  my.cnf.server  product  shop  sqldata.sql  staff  staff_login  supervisord.conf  tig-2.2.tar.gz
root@isamukoseda-mikan-4734533:/usr/local/src# tar -xzvf /home/ubuntu/workspace/tig-2.2.tar.gz 
tig-2.2/
tig-2.2/.gitignore
tig-2.2/.mailmap
tig-2.2/.travis.yml
 :
 :
 :
tig-2.2/config.h.in
tig-2.2/configure
tig-2.2/tig.spec
root@isamukoseda-mikan-4734533:
```
## ソースコードのコンパイル
展開されたディレクトリに移動して、tigをコンパイルする  
コンパイル方法は、tigのインストールガイドを参考にmakeだけでも動きそうな感じだが、Cloud9の環境は少し特殊な気もするので、./configure & makeで実施
```
root@isamukoseda-mikan-4734533:/usr/local/src# ls
tig-2.2
root@isamukoseda-mikan-4734533:/usr/local/src# cd tig-2.2/
root@isamukoseda-mikan-4734533:/usr/local/src/tig-2.2# ls
COPYING       Makefile   README.adoc   aclocal.m4  config.h.in     configure.ac  include      test        tig.spec     tigrc.5
INSTALL.adoc  NEWS.adoc  README.html   autogen.sh  config.make.in  contrib       manual.html  tig.1       tigmanual.7  tigrc.5.html
INSTALL.html  NEWS.html  acinclude.m4  compat      configure       doc           src          tig.1.html  tigrc        tools
root@isamukoseda-mikan-4734533:/usr/local/src/tig-2.2# ./configure 
checking for gcc... gcc
checking whether the C compiler works... yes
checking for C compiler default output file name... a.out
 :
 :
 :
configure: creating ./config.status
config.status: creating config.make
config.status: creating config.h
```
./configureで特にエラーは出なかったので、makeを実行
```
root@isamukoseda-mikan-4734533:/usr/local/src/tig-2.2# make
        CC  src/tig.o
        CC  src/types.o
        CC  src/string.o
 :
 :
 :
      LINK  test/tools/test-graph
        CC  tools/doc-gen.o
      LINK  tools/doc-gen
root@isamukoseda-mikan-4734533:/usr/local/src/tig-2.2# 
```
makeでもエラーは出なかったので、コンパイルは無事完了

## tigコマンドのインストール  
make installで、/usr/local/binにtigコマンドをインストール  
./configure実行時にオプション指定をしなかったので、/usr/local/binディレクトリにtigコマンドはインストールされます。インストール先ディレクトリを指定したい場合には、--bindir=DIRで指定可能。設定オプションは、./configure --helpにて確認可能
```
root@isamukoseda-mikan-4734533:/usr/local/src/tig-2.2# make install
   INSTALL  src/tig -> /usr/local/bin
   INSTALL  tigrc -> /usr/local/etc
root@isamukoseda-mikan-4734533:/usr/local/src/tig-2.2# 
```
以上でコンパイルとインストールが完了  
念のため、tigの情報を確認する
```
root@isamukoseda-mikan-4734533:/usr/local/src/tig-2.2# which tig
/usr/bin/tig
```
あれ？/usr/local/binにインストールされた筈なんだけど...  
バージョンを確認すると
```
root@isamukoseda-mikan-4734533:/usr/local/src/tig-2.2# tig --version
tig version 1.2.1
```
と、古いバージョンとなっているので、Cloud9上に既に（古い）tigがインストールされていたことが発覚  
一応、ファイルを比べてみると
```
root@isamukoseda-mikan-4734533:/usr/local/src/tig-2.2# ls -l /usr/bin/tig 
-rwxr-xr-x 1 root root 170192 Nov 23  2013 /usr/bin/tig
root@isamukoseda-mikan-4734533:/usr/local/src/tig-2.2# ls -l /usr/local/bin/tig 
-rwxr-xr-x 1 root root 1218871 May 22 04:30 /usr/local/bin/tig
```
と、やっぱり古いtigがインストール済みっぽい  
インストールした方のバージョンを念のため確認すると
```
root@isamukoseda-mikan-4734533:/usr/local/src/tig-2.2# /usr/local/bin/tig --version
tig version 2.2
```
と表示されたので、PATHに/usr/local/binを追加してあげれば新しい方のtigが使えるようになる筈  
ということで、rootから抜けて一般ユーザへ戻ります
```
root@isamukoseda-mikan-4734533:/usr/local/src/tig-2.2# exit
exit
isamukoseda:~/workspace (master) $ 
```
どっちのtigが選択されるか確認します
```
isamukoseda:~/workspace (master) $ which tig
/usr/local/bin/tig
```
予想外に今回インストールした新しい方が選択されているっぽいので、念のためPATHを確認してみます
```
isamukoseda:~/workspace (master) $ echo $PATH
/home/ubuntu/.nvm/versions/node/v4.7.3/bin:/usr/local/rvm/gems/ruby-2.3.0/bin:/usr/local/rvm/gems/ruby-2.3.0@global/bin:/usr/local/rvm/rubies/ruby-2.3.0/bin:/mnt/shared/bin:/home/ubuntu/workspace/node_modules/.bin:/home/ubuntu/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/mnt/shared/sbin:/opt/gitl:/opt/go/bin:/mnt/shared/c9/app.nw/bin:/usr/local/rvm/bin
isamukoseda:~/workspace (master) $ 
```
と、/usr/local/bin:/usr/sbin:/usr/binという順番に設定されていたので、新しいtigが選択されるようになっていました。

## tig起動
Cloud9上でワークスペースを新規作成する際にgitの情報も含めていれば、workspaceディレクトリ（ホームディレクトリ）がgitのワークツリーのトップになっている筈なので、何も考えずにtigコマンドを実行します。
```
isamukoseda:~/workspace (master) $ pwd
/home/ubuntu/workspace
isamukoseda:~/workspace (master) $ tig
```
普通にtigが立ち上がれば完了です