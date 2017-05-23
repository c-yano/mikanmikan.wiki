## はじめに
tig最新版をCloud9上でインストールしたログは以下の通り  
Cloud9上では、古いバージョン(ver. 1.2)のtigがインストール済みなので、古い版でも問題なければインストール作業は不要で、普通にtigコマンドが使えるようになっています。    
tigコマンドのインストールは、ソースコードをダンロード＆展開してからconfigure & make; make installで素直に完了するので、非常に簡単にインストール可能になっています。  
ソースコードのダウンロード＆展開方法には  
1. wgetを使ってダウンロード＆tarで展開  
2. gitでクローン  

のどちらでも可能。gitでクローンする方が最新リリース版を意識することなく最新リリース版のソースファイルを入手出来るのと展開する手間が省けるので、 **gitでクローン** を選択する場合には、 [ **ソースファイルのダウンロード** ](https://github.com/c-yano/mikanmikan/wiki/Cloud9%E4%B8%8A%E3%81%ABtig%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95/_edit#%E3%82%BD%E3%83%BC%E3%82%B9%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AE%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89)
と[ **ソースファイルの展開** ](https://github.com/c-yano/mikanmikan/wiki/Cloud9%E4%B8%8A%E3%81%ABtig%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95/_edit#%E3%82%BD%E3%83%BC%E3%82%B9%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AE%E5%B1%95%E9%96%8B)の手順をスキップして、[ **gitを使ったコードの取得** ](https://github.com/c-yano/mikanmikan/wiki/Cloud9%E4%B8%8A%E3%81%ABtig%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95#git%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%9F%E3%82%B3%E3%83%BC%E3%83%89%E3%81%AE%E5%8F%96%E5%BE%97)から進めて下さい。

## ソースファイルのダウンロード
tigのインストールガイドを見ると、ソースをダウンロードして、make & make installというオールドスタイルでインストールするらしいので、難しいことを考えずに、最新のtgzファイル（ソースファイル）をダウンロードします。  
tigの最新版をwgetを使ってダウンロード
```
isamukoseda:~/workspace (master) $ wget https://github.com/jonas/tig/releases/download/tig-2.2.2/tig-2.2.2.tar.gz
--2017-05-22 07:04:22--  https://github.com/jonas/tig/releases/download/tig-2.2.2/tig-2.2.2.tar.gz
Resolving github.com (github.com)... 192.30.253.112, 192.30.253.113
Connecting to github.com (github.com)|192.30.253.112|:443... connected.
HTTP request sent, awaiting response... 302 Found
Location: https://github-cloud.s3.amazonaws.com/releases/140656/8fd4dc74-3248-11e7-9f10-ba0761fc8e0e.gz?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAISTNZFOVBIJMK3TQ%2F20170522%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20170522T070422Z&X-Amz-Expires=300&X-Amz-Signature=e9fea5e3defb0f2f4d7001a3da0ee355f624ddd65c42491d9d2b4657a9a47b73&X-Amz-SignedHeaders=host&actor_id=0&response-content-disposition=attachment%3B%20filename%3Dtig-2.2.2.tar.gz&response-content-type=application%2Foctet-stream [following]
--2017-05-22 07:04:23--  https://github-cloud.s3.amazonaws.com/releases/140656/8fd4dc74-3248-11e7-9f10-ba0761fc8e0e.gz?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAISTNZFOVBIJMK3TQ%2F20170522%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20170522T070422Z&X-Amz-Expires=300&X-Amz-Signature=e9fea5e3defb0f2f4d7001a3da0ee355f624ddd65c42491d9d2b4657a9a47b73&X-Amz-SignedHeaders=host&actor_id=0&response-content-disposition=attachment%3B%20filename%3Dtig-2.2.2.tar.gz&response-content-type=application%2Foctet-stream
Resolving github-cloud.s3.amazonaws.com (github-cloud.s3.amazonaws.com)... 52.216.227.88
Connecting to github-cloud.s3.amazonaws.com (github-cloud.s3.amazonaws.com)|52.216.227.88|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 1046910 (1022K) [application/octet-stream]
Saving to: ‘tig-2.2.2.tar.gz’

100%[====================================================================================================================================================================================>] 1,046,910    133KB/s   in 13s    

2017-05-22 07:04:36 (81.1 KB/s) - ‘tig-2.2.2.tar.gz’ saved [1046910/1046910]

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
```
root@isamukoseda-mikan-4734533:/usr/local/src# ls /home/ubuntu/workspace/
Dockerfile  README.md  common  dump.sql  gazou  httpd.conf  my.cnf.client  my.cnf.server  product  shop  sqldata.sql  staff  staff_login  supervisord.conf  tig-2.2.tar.gz

root@isamukoseda-mikan-4734533:/usr/local/src# tar --version
tar (GNU tar) 1.27.1
Copyright (C) 2013 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Written by John Gilmore and Jay Fenlason.
root@isamukoseda-mikan-4734533:/usr/local/src# 
root@isamukoseda-mikan-4734533:/usr/local/src# tar -xvf /home/ubuntu/workspace/tig-2.2.2.tar.gz 
tig-2.2.2/
tig-2.2.2/.gitignore
tig-2.2.2/.mailmap
 :
 :
 :
tig-2.2.2/config.h.in
tig-2.2.2/configure
tig-2.2.2/tig.spec
root@isamukoseda-mikan-4734533:/usr/local/src# 
```
### wgetとtarを合わせて使う
wgetしたファイルをローカルに保存しないでファイルを展開する方法はコマンドを繋ぐことで実現可能（単機能のコマンドを連結させて欲しい機能を実現するというUNIX的な考え方）  
コマンドは以下の通り。tarで出力先を/usr/local/srcを指定しているので、このディレクトリに書き込み権限を持つアカウントが必要なので、rootで実行している
```
root@isamukoseda-mikan-4734533:/home/ubuntu/workspace# wget -O - https://github.com/jonas/tig/releases/download/tig-2.2.2/tig-2.2.2.tar.gz | tar zxvf - -C /usr/local/src
--2017-05-23 01:45:05--  https://github.com/jonas/tig/releases/download/tig-2.2.2/tig-2.2.2.tar.gz
Resolving github.com (github.com)... 192.30.253.113, 192.30.253.112
Connecting to github.com (github.com)|192.30.253.113|:443... connected.
HTTP request sent, awaiting response... 302 Found
Location: https://github-cloud.s3.amazonaws.com/releases/140656/8fd4dc74-3248-11e7-9f10-ba0761fc8e0e.gz?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAISTNZFOVBIJMK3TQ%2F20170523%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20170523T014506Z&X-Amz-Expires=300&X-Amz-Signature=e202718fc38e9b03f47f60fef2519d92a166f4292f0ea310bf26503d4df1f265&X-Amz-SignedHeaders=host&actor_id=0&response-content-disposition=attachment%3B%20filename%3Dtig-2.2.2.tar.gz&response-content-type=application%2Foctet-stream [following]
--2017-05-23 01:45:06--  https://github-cloud.s3.amazonaws.com/releases/140656/8fd4dc74-3248-11e7-9f10-ba0761fc8e0e.gz?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAISTNZFOVBIJMK3TQ%2F20170523%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20170523T014506Z&X-Amz-Expires=300&X-Amz-Signature=e202718fc38e9b03f47f60fef2519d92a166f4292f0ea310bf26503d4df1f265&X-Amz-SignedHeaders=host&actor_id=0&response-content-disposition=attachment%3B%20filename%3Dtig-2.2.2.tar.gz&response-content-type=application%2Foctet-stream
Resolving github-cloud.s3.amazonaws.com (github-cloud.s3.amazonaws.com)... 54.231.98.96
Connecting to github-cloud.s3.amazonaws.com (github-cloud.s3.amazonaws.com)|54.231.98.96|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 1046910 (1022K) [application/octet-stream]
Saving to: ‘STDOUT’

 2% [===>                                                                                                                                                                                 ] 25,165      24.5KB/s             t
 :
 :
 :
root@isamukoseda-mikan-4734533:/home/ubuntu/workspace# ls -l /usr/local/src/
total 8
drwxr-xr-x 12 root root 4096 May 22 09:49 tig
drwxrwxr-x  9 root root 4096 May  6 14:37 tig-2.2.2
```

## gitを使ったコードの取得
tigのgitリポジトリが公開されているので、ここからcloneするのが最新のリリース版を確実に入手する方法な気がするので、git cloneからコンパイルの前準備までを補足的に追加
```
isamukoseda:~/workspace (master) $ sudo su
root@isamukoseda-mikan-4734533:/home/ubuntu/workspace# cd /usr/local/src/
root@isamukoseda-mikan-4734533:/usr/local/src# git clone git://github.com/jonas/tig.git
Cloning into 'tig'...
remote: Counting objects: 11801, done.
remote: Total 11801 (delta 0), reused 0 (delta 0), pack-reused 11800
Receiving objects: 100% (11801/11801), 4.97 MiB | 2.33 MiB/s, done.
Resolving deltas: 100% (8131/8131), done.
root@isamukoseda-mikan-4734533:/usr/local/src# cd tig
root@isamukoseda-mikan-4734533:/usr/local/src/tig# ./autogen.sh 
root@isamukoseda-mikan-4734533:/usr/local/src/tig# ls
COPYING       Makefile   README.adoc   aclocal.m4  autom4te.cache  book.md  config.h.in     configure     contrib  include  test   tools
INSTALL.adoc  NEWS.adoc  acinclude.m4  autogen.sh  book.json       compat   config.make.in  configure.ac  doc      src      tigrc
```
rootになって、/usr/local/srcディレクトに移動してgit cloneでtigのコードをクローンしています。  
次に、tigディレクトに移動して、./autogen.shでmakeする為に必要なファイルを生成します。
この後は、次の「ソースコードのコンパイル」の手順に従って進めます。(次からは、 ***tigディレクトリ*** を ***tig-2.2.2*** に読み替えてね）

## ソースコードのコンパイル
展開されたディレクトリに移動して、tigをコンパイルする  
コンパイル方法は、tigのインストールガイドを参考にmakeだけでも動きそうな感じだが、Cloud9の環境は少し特殊な気もするので、./configure & makeで実施
```
root@isamukoseda-mikan-4734533:/usr/local/src# ls
tig-2.2.2
root@isamukoseda-mikan-4734533:/usr/local/src# cd tig-2.2.2/
root@isamukoseda-mikan-4734533:/usr/local/src/tig-2.2.2# ls
COPYING       INSTALL.html  NEWS.adoc  README.adoc  acinclude.m4  autogen.sh  book.md  config.h.in     configure     contrib  include      src   tig.1       tig.spec     tigrc    tigrc.5.html
INSTALL.adoc  Makefile      NEWS.html  README.html  aclocal.m4    book.json   compat   config.make.in  configure.ac  doc      manual.html  test  tig.1.html  tigmanual.7  tigrc.5  tools
root@isamukoseda-mikan-4734533:/usr/local/src/tig-2.2.2# ./configure 
checking for gcc... gcc
checking whether the C compiler works... yes
checking for C compiler default output file name... a.out
 :
 :
 :
checking for docbook2pdf... no
configure: creating ./config.status
config.status: creating config.make
config.status: creating config.h
root@isamukoseda-mikan-4734533:/usr/local/src/tig-2.2.2# 
```
./configureで特にエラーは出なかったので、makeを実行
```
root@isamukoseda-mikan-4734533:/usr/local/src/tig-2.2.2# make
        CC  src/tig.o
        CC  src/types.o
        CC  src/string.o
 :
 :
 :
      LINK  test/tools/test-graph
        CC  tools/doc-gen.o
      LINK  tools/doc-gen
root@isamukoseda-mikan-4734533:/usr/local/src/tig-2.2.2# 
```
makeでもエラーは出なかったので、コンパイルは無事完了

## tigコマンドのインストール  
make installで、/usr/local/binにtigコマンドをインストール  
./configure実行時にオプション指定をしなかったので、/usr/local/binディレクトリにtigコマンドはインストールされます。インストール先ディレクトリを指定したい場合には、--bindir=DIRで指定可能。設定オプションは、./configure --helpにて確認可能
```
root@isamukoseda-mikan-4734533:/usr/local/src/tig-2.2.2# make install
   INSTALL  src/tig -> /usr/local/bin
   INSTALL  tigrc -> /usr/local/etc
root@isamukoseda-mikan-4734533:/usr/local/src/tig-2.2.2# 
```
以上でコンパイルとインストールが完了  
念のため、tigの情報を確認する
```
root@isamukoseda-mikan-4734533:/usr/local/src/tig-2.2.2# which tig
/usr/bin/tig
```
あれ？/usr/local/binにインストールされた筈なんだけど...  
バージョンを確認すると
```
root@isamukoseda-mikan-4734533:/usr/local/src/tig-2.2.2# tig --version
tig version 1.2.1
```
と、古いバージョンとなっているので、Cloud9上に既に（古い）tigがインストールされていたことが発覚  
一応、ファイルを比べてみると
```
root@isamukoseda-mikan-4734533:/usr/local/src/tig-2.2.2# ls -l /usr/bin/tig
-rwxr-xr-x 1 root root 170192 Nov 23  2013 /usr/bin/tig
root@isamukoseda-mikan-4734533:/usr/local/src/tig-2.2.2# ls -l /usr/local/bin/tig 
-rwxr-xr-x 1 root root 1238152 May 22 07:14 /usr/local/bin/tig
```
と、やっぱり古いtigがインストール済みっぽい  
インストールした方のバージョンを念のため確認すると
```
root@isamukoseda-mikan-4734533:/usr/local/src/tig-2.2.2# /usr/local/bin/tig --version
tig version 2.2.2
```
と表示されたので、PATHに/usr/local/binを追加してあげれば新しい方のtigが使えるようになる筈  
ということで、rootから抜けて一般ユーザへ戻ります
```
root@isamukoseda-mikan-4734533:/usr/local/src/tig-2.2.2# exit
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