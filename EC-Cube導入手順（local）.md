* cd /usr/src/
* wget http://downloads.ec-cube.net/src/eccube-2.13.2.tar.gz
* tar zvxf eccube-2.13.2.tar.gz
* cp -Rp eccube-2.13.2/* /var/www/.
* nginx ssl.conf書き換え
* vim /etc/nginx/conf.d/ssl.conf
````
* L31     # root /var/www/public;
* L32     root /var/www/html;
`````
* service nginx restart
** vagrantはdefualtで/var/www配下が777
** local環境以外では以下実行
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
* pear install MDB2_Driver_mysql