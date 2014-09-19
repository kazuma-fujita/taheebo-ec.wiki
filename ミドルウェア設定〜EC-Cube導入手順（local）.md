* cd /usr/local/src/
* wget http://downloads.ec-cube.net/src/eccube-2.13.1.tar.gz
* tar zvxf eccube-2.13.1.tar.gz
* cp -Rp eccube-2.13.1/* /var/www/.
 - vagrantはdefualtで/var/www配下が777
 - local環境以外では以下実行
````
# chmod -R 777 /var/www/data/cache/
# chmod -R 777 /var/www/html/install/temp		
# chmod -R 777 /var/www/html/user_data/	
# chmod -R 777 /var/www/html/upload/	
# chmod -R 777 /var/www/data/class	
# chmod -R 777 /var/www/data/Smarty/	
# chmod -R 777 /var/www/data/downloads/	
# chmod -R 777 /var/www/data/upload/csv	
# chmod 777 /var/www/html	
# chmod 777 /var/www/data/logs	
# chmod 777 /var/www/data/config
````
* php系全て入れ直す
* iusリポジトリ追加
 - cd /usr/local/src
 - wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/x86_64/ius-release-1.0-11.ius.el6.noarch.rpm
 - rpm -Uvh ius-release-1.0-11.ius.el6.noarch.rpm
````
# これを削除
[root@vagrant-centos65 src]# yum list installed |grep php
php.x86_64            5.4.28-1.el6.remi @remi
php-cli.x86_64        5.4.28-1.el6.remi @remi
php-common.x86_64     5.4.28-1.el6.remi @remi
php-devel.x86_64      5.4.28-1.el6.remi @remi
php-fpm.x86_64        5.4.28-1.el6.remi @remi
php-mbstring.x86_64   5.4.28-1.el6.remi @remi
php-pdo.x86_64        5.4.28-1.el6.remi @remi
[root@vagrant-centos65 src]# yum remove php php-cli php-common php-devel php-fpm php-mbstring php-pdo php-pear
# これを入れる
[root@vagrant-centos65 src]# yum install php54 php54-cli php54-common php54-devel php54-fpm php54-mbstring php54-pdo php54-mysql php54-pear php54-gd php54-xml
[root@vagrant-centos65 ~]# yum list installed |grep php
php54.x86_64          5.4.32-1.ius.el6  @ius
php54-cli.x86_64      5.4.32-1.ius.el6  @ius
php54-common.x86_64   5.4.32-1.ius.el6  @ius
php54-devel.x86_64    5.4.32-1.ius.el6  @ius
php54-fpm.x86_64      5.4.32-1.ius.el6  @ius
php54-gd.x86_64       5.4.32-1.ius.el6  @ius
php54-mbstring.x86_64 5.4.32-1.ius.el6  @ius
php54-mysql.x86_64    5.4.32-1.ius.el6  @ius
php54-pdo.x86_64      5.4.32-1.ius.el6  @ius
php54-pear.noarch     1:1.9.4-2.ius.el6 @ius
````

* pear install MDB2
* pear install MDB2_Driver_mysql

* SSH Portの変更
 - vi /etc/ssh/sshd_config
 
* 管理画面インストール
 - 店名※ いいねっと
 - メールアドレス※ nqh25110@gmail.com
 - ログインID※ taheebo 
 - パスワード※ taheeboec
 - DBの種類 mysql
 - DBサーバー localhost	 
 - ポート
 - DB名※ taheebo_db	 
 - DBユーザ taheebo_user
 - DBパスワード 1qaz2wsx
```
サイトURL：http://192.168.218.200/
店名：いいねっと
EC-CUBEバージョン：2.13.1
PHP情報：5.4.32
DB情報：MySQL 5.6.17
OS情報：Linux vagrant-centos65.vagrantup.com 2.6.32-431.el6.x86_64 #1 SMP Fri Nov 22 03:15:09 UTC 2013 x86_64 Apache/2.2.15 (CentOS)
```