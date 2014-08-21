* cd /usr/src/
* wget http://downloads.ec-cube.net/src/eccube-2.13.2.tar.gz
* tar zvxf eccube-2.13.2.tar.gz
* cp -Rp eccube-2.13.2/* /var/www/.
* nginx ssl.conf書き換え
* vim /etc/nginx/conf.d/ssl.conf
<pre>
* L31     # root /var/www/public;
* L32     root /var/www/html;
</pre>