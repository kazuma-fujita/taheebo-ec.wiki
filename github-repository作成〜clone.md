* taheebo-ecサーバで実行
 - cd /var/www/eccube/
 - git init
 - touch dummy.txt
 - git add dummy.txt
 - git commit -m "first commit."
 - git remote set-url origin https://kazuma-fujita@github.com/kazuma-fujita/taheebo-ec.git
 - git push -u origin master
 ```
Password: [jonny4649]
Counting objects: 3, done.
Writing objects: 100% (3/3), 207 bytes, done.
Total 3 (delta 0), reused 0 (delta 0)
To https://kazuma-fujita@github.com/kazuma-fujita/taheebo-ec.git
 * [new branch]      master -> master
Branch master set up to track remote branch master from origin.
 ```
* 他のファイルもadd〜push
 - git add .
  + これで全てのファイルをadd
 - git commit -m "all file commt."
 - git push -u origin master
```
Password:[jonny4649]
Counting objects: 3149, done.
Compressing objects: 100% (3067/3067), done.
Writing objects: 100% (3148/3148), 15.88 MiB | 2.94 MiB/s, done.
Total 3148 (delta 1447), reused 0 (delta 0)
To https://kazuma-fujita@github.com/kazuma-fujita/taheebo-ec.git
   19e92ca..7a19185  master -> master
Branch master set up to track remote branch master from origin.
```

* localへclone
 - cd /Users/kaihatsu/Dropbox/vagrant/taheebo_ec
 - git clone https://kazuma-fujita@github.com/kazuma-fujita/taheebo-ec.git www
```
Cloning into 'www'...
remote: Counting objects: 3151, done.
remote: Compressing objects: 100% (3067/3067), done.
remote: Total 3151 (delta 1447), reused 0 (delta 0)
Receiving objects: 100% (3151/3151), 15.88 MiB | 340.00 KiB/s, done.
Resolving deltas: 100% (1447/1447), done.
Checking connectivity... done.
```

* taheeboサーバ(remote)で再clone.
```
[root]# cd /var/www/                                                                               [/var/www]
[root]# git clone https://kazuma-fujita@github.com/kazuma-fujita/taheebo-ec.git eccube             [/var/www]
Initialized empty Git repository in /var/www/eccube/.git/
Password:
remote: Counting objects: 5317, done.
remote: Total 5317 (delta 0), reused 0 (delta 0)
Receiving objects: 100% (5317/5317), 21.13 MiB | 4.49 MiB/s, done.
Resolving deltas: 100% (3013/3013), done.
```