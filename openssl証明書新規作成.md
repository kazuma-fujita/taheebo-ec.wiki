* 参考
 - http://www.maruko2.com/mw/Apache/SSL%E8%87%AA%E5%B7%B1%E8%A8%BC%E6%98%8E%E6%9B%B8%E3%81%AE%E4%BD%9C%E6%88%90%E3%81%A8mod_ssl%E3%81%AE%E8%A8%AD%E5%AE%9A
 - https://jp.globalsign.com/support/csr/04.html

* cd /etc/httpd/conf/
* mkdir ssl.csr
* mkdir ssl.key
* openssl genrsa -des3 -out ./ssl.key/ssl.geotrust_20140901.key 2048
 - CSRを生成します。パスフレーズ入力後、各項目を半角英数字で入力します。コマンドは1行です。
```
[root]#  openssl genrsa -des3 -out ./ssl.key/ssl.geotrust_20140901.key 2048                 [/etc/httpd/conf]
Generating RSA private key, 2048 bit long modulus
....................................+++
..+++
e is 65537 (0x10001)
Enter pass phrase for ./ssl.key/ssl.geotrust_20140901.key:[taheeboec]
Verifying - Enter pass phrase for ./ssl.key/ssl.geotrust_20140901.key:[taheeboec]
[root]#                                                                                     [/etc/httpd/conf]
[root]#                                                                                     [/etc/httpd/conf]
[root]# ls -la ./ssl.key/ssl.geotrust_20140901.key                                          [/etc/httpd/conf]
-rw-r--r-- 1 root root 1743  9月  1 11:39 2014 ./ssl.key/ssl.geotrust_20140901.key
[root]#
```
* openssl req -new -key ./ssl.key/ssl.geotrust_20140901.key -out ./ssl.csr/ssl.geotrust_20140901.csr
```
[root]# openssl req -new -key ./ssl.key/ssl.geotrust_20140901.key -out ./ssl.csr/ssl.geotrust_20140901.csr
Enter pass phrase for ./ssl.key/ssl.geotrust_20140901.key:
140256037824328:error:28069065:lib(40):UI_set_result:result too small:ui_lib.c:869:You must type in 4 to 8191 characters
Enter pass phrase for ./ssl.key/ssl.geotrust_20140901.key:
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [XX]:JP
State or Province Name (full name) []:Tokyo
Locality Name (eg, city) [Default City]:shibuyaku
Organization Name (eg, company) [Default Company Ltd]:taheebo-e inc.
Organizational Unit Name (eg, section) []:-
Common Name (eg, your name or your server's hostname) []:taheebo-e.net
Email Address []:

Please enter the following 'extra' attributes
to be sent with your certificate request
A challenge password []:
An optional company name []:
./ssl.csr/ssl.geotrust_20140901.csr: No such file or directory
140256037824328:error:02001002:system library:fopen:No such file or directory:bss_file.c:398:fopen('./ssl.csr/ssl.geotrust_20140901.csr','w')
140256037824328:error:20074002:BIO routines:FILE_CTRL:system lib:bss_file.c:400:
```
