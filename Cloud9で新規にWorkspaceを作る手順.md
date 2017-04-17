Cloud9でワークスペースを作成する際に、gitのリポジトリが指定可能なので、リポジトリを指定することで、gitの初期設定とcloneまでをCloud9側に任せられるので非常に簡単です。手順は以下の通りとなります。
1. Cloud9のダッシュボードから「Create a new workspace」を選択します。
2. Clone from Git or Mercurial URLの欄に https://github.com/c-yano/mikanmikan.git を入力します。
3. Workspace nameとDescriptionは適当に入力します。
4. templateは、「PHP, Apache &...」を選択します。
5. 「Create workspace」をクリックして、新しいworkspaceが出来上がるのを待ちます。

新規ワークスペースを作成する時に、gitリポジトリの指定を忘れた場合は、以下の手順でgit環境を作成可能でした（結構、力技）
1. workspaceの親ディレクトリに移動して、git cloneを実行
```
YourName:~/workspace $ cd ..
YourName:~ $ ls
lib/  sessions/  workspace/
YourName:~ $ git clone https://github.com/c-yano/mikanmikan.git mikan
Cloning into 'mikan'...
remote: Counting objects: 121, done.
remote: Total 121 (delta 0), reused 0 (delta 0), pack-reused 121
Receiving objects: 100% (121/121), 70.47 KiB | 0 bytes/s, done.
Resolving deltas: 100% (48/48), done.
YourName:~ $ 
YourName:~ $ ls mikan/
Dockerfile  common/   gazou/      my.cnf.client  product/  sqldata.sql  staff_login/
README.md   dump.sql  httpd.conf  my.cnf.server  shop/     staff/       supervisord.conf
```

2. mikanフォルダーにcloneしたファイルをworkspaceへ移動して、git initを（おまじない的に）実行
```
YourName:~ $ cd mikan/
YourName:~/mikan (master) $ mv * ../workspace/
YourName:~/mikan (master) $ mv .git ../workspace/
YourName:~/mikan $ cd ../workspace/
YourName:~/workspace (master) $ git init 
Reinitialized existing Git repository in /home/ubuntu/workspace/.git/
YourName:~/workspace (master) $ git pull
Already up-to-date.
```
以上で、gitの設定が完了（しているはず）