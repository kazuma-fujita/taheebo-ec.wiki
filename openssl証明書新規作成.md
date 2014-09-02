* 参考
 - http://www.maruko2.com/mw/Apache/SSL%E8%87%AA%E5%B7%B1%E8%A8%BC%E6%98%8E%E6%9B%B8%E3%81%AE%E4%BD%9C%E6%88%90%E3%81%A8mod_ssl%E3%81%AE%E8%A8%AD%E5%AE%9A
 - https://jp.globalsign.com/support/csr/04.html

* cd /etc/httpd/conf/
* mkdir ssl.csr
* mkdir ssl.key
* mkdir ssl.ssl.crt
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
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [XX]:JP
State or Province Name (full name) []:Tokyo
Locality Name (eg, city) [Default City]:Sendai
Organization Name (eg, company) [Default Company Ltd]:taheebo-e.Co.,ltd
Organizational Unit Name (eg, section) []:.
Common Name (eg, your name or your server's hostname) []:taheebo-e.net
Email Address []:

Please enter the following 'extra' attributes
to be sent with your certificate request
A challenge password []:
An optional company name []:
```
* ssl.geotrust_20140901.csrファイルをGioTrustに登録
* 中間証明CAファイルが送られてくる
* vim /etc/httpd/conf/ssl.crt/ssl.geotrust_20140901.ca-bundle
```
-----BEGIN CERTIFICATE-----
MIID+jCCAuKgAwIBAgIDAjbSMA0GCSqGSIb3DQEBBQUAMEIxCzAJBgNVBAYTAlVT
MRYwFAYDVQQKEw1HZW9UcnVzdCBJbmMuMRswGQYDVQQDExJHZW9UcnVzdCBHbG9i
YWwgQ0EwHhcNMTAwMjI2MjEzMjMxWhcNMjAwMjI1MjEzMjMxWjBhMQswCQYDVQQG
EwJVUzEWMBQGA1UEChMNR2VvVHJ1c3QgSW5jLjEdMBsGA1UECxMURG9tYWluIFZh
bGlkYXRlZCBTU0wxGzAZBgNVBAMTEkdlb1RydXN0IERWIFNTTCBDQTCCASIwDQYJ
KoZIhvcNAQEBBQADggEPADCCAQoCggEBAKa7jnrNpJxiV9RRMEJ7ixqy0ogGrTs8
KRMMMbxp+Z9alNoGuqwkBJ7O1KrESGAA+DSuoZOv3gR+zfhcIlINVlPrqZTP+3RE
60OUpJd6QFc1tqRi2tVI+Hrx7JC1Xzn+Y3JwyBKF0KUuhhNAbOtsTdJU/V8+Jh9m
cajAuIWe9fV1j9qRTonjynh0MF8VCpmnyoM6djVI0NyLGiJOhaRO+kltK3C+jgwh
w2LMpNGtFmuae8tk/426QsMmqhV4aJzs9mvIDFcN5TgH02pXA50gDkvEe4GwKhz1
SupKmEn+Als9AxSQKH6a9HjQMYRX5Uw4ekIR4vUoUQNLIBW7Ihq28BUCAwEAAaOB
2TCB1jAOBgNVHQ8BAf8EBAMCAQYwHQYDVR0OBBYEFIz02ZMKR7wAoErOS3VuoLaw
sn78MB8GA1UdIwQYMBaAFMB6mGiNifurBWQMEX2qfWW4ysxOMBIGA1UdEwEB/wQI
MAYBAf8CAQAwOgYDVR0fBDMwMTAvoC2gK4YpaHR0cDovL2NybC5nZW90cnVzdC5j
b20vY3Jscy9ndGdsb2JhbC5jcmwwNAYIKwYBBQUHAQEEKDAmMCQGCCsGAQUFBzAB
hhhodHRwOi8vb2NzcC5nZW90cnVzdC5jb20wDQYJKoZIhvcNAQEFBQADggEBADOR
NxHbQPnejLICiHevYyHBrbAN+qB4VqOC/btJXxRtyNxflNoRZnwekcW22G1PqvK/
ISh+UqKSeAhhaSH+LeyCGIT0043FiruKzF3mo7bMbq1vsw5h7onOEzRPSVX1ObuZ
lvD16lo8nBa9AlPwKg5BbuvvnvdwNs2AKnbIh+PrI7OWLOYdlF8cpOLNJDErBjgy
YWE5XIlMSB1CyWee0r9Y9/k3MbBn3Y0mNhp4GgkZPJMHcCrhfCn13mZXCxJeFu1e
vTezMGnGkqX2Gdgd+DYSuUuVlZzQzmwwpxb79k1ktl8qFJymyFWOIPllByTMOAVM
IIi0tWeUz12OYjf+xLQ=
-----END CERTIFICATE-----
```
* vim /etc/httpd/conf/ssl.crt/ssl.geotrust_20140901.crt
```
-----BEGIN CERTIFICATE-----
MIIFSDCCBDCgAwIBAgIDCfuAMA0GCSqGSIb3DQEBBQUAMGExCzAJBgNVBAYTAlVT
MRYwFAYDVQQKEw1HZW9UcnVzdCBJbmMuMR0wGwYDVQQLExREb21haW4gVmFsaWRh
dGVkIFNTTDEbMBkGA1UEAxMSR2VvVHJ1c3QgRFYgU1NMIENBMB4XDTE0MDgzMTE1
Mzk0OVoXDTE1MDkwMzA2MTUwMVowgcQxKTAnBgNVBAUTIHA0T3ZCalFSSFJsdGRp
Znk2YVo3RUlqbVBXSy16dFFxMRMwEQYDVQQLEwpHVDU5MDQ5MTA1MTEwLwYDVQQL
EyhTZWUgd3d3Lmdlb3RydXN0LmNvbS9yZXNvdXJjZXMvY3BzIChjKTE0MTcwNQYD
VQQLEy5Eb21haW4gQ29udHJvbCBWYWxpZGF0ZWQgLSBRdWlja1NTTChSKSBQcmVt
aXVtMRYwFAYDVQQDEw10YWhlZWJvLWUubmV0MIIBIjANBgkqhkiG9w0BAQEFAAOC
AQ8AMIIBCgKCAQEAujyksTO1dGavXPGspKXMC9c805lWq2x9/yJvVJDxqnGaWW2k
2UPoxVSYjnN2fvq6ZAXMUgXNkcAWODno5OQxRTyLDNV0ujrR2IP4VW8NlGVzlKKI
HYjrQNd81csC86v5nER0pvurGBEuAnRoJ4vEAChaK8Uk2WeterFdIA0qAECj7HzD
V6GBigJ6Ua1HeDBqAhiAUp6yP89q8pLri3oWPut8pkLRv00SwaGUoXXTe9HALFqa
SfZ2y2pIVBteS47k/j9tzbokX8CWrGYZWL7TtY0x1Zu4ChRf2Ug2jvsa7PKsjavy
ydsfLbDHZFL9M05tDNFhPJHlo7aWp4pJKlCF2wIDAQABo4IBozCCAZ8wHwYDVR0j
BBgwFoAUjPTZkwpHvACgSs5LdW6gtrCyfvwwDgYDVR0PAQH/BAQDAgWgMB0GA1Ud
JQQWMBQGCCsGAQUFBwMBBggrBgEFBQcDAjAYBgNVHREEETAPgg10YWhlZWJvLWUu
bmV0MEEGA1UdHwQ6MDgwNqA0oDKGMGh0dHA6Ly9ndHNzbGR2LWNybC5nZW90cnVz
dC5jb20vY3Jscy9ndHNzbGR2LmNybDAdBgNVHQ4EFgQU/f9cj4MXr29pjUS5TxU5
Zk6gBuQwDAYDVR0TAQH/BAIwADB1BggrBgEFBQcBAQRpMGcwLAYIKwYBBQUHMAGG
IGh0dHA6Ly9ndHNzbGR2LW9jc3AuZ2VvdHJ1c3QuY29tMDcGCCsGAQUFBzAChito
dHRwOi8vZ3Rzc2xkdi1haWEuZ2VvdHJ1c3QuY29tL2d0c3NsZHYuY3J0MEwGA1Ud
IARFMEMwQQYKYIZIAYb4RQEHNjAzMDEGCCsGAQUFBwIBFiVodHRwOi8vd3d3Lmdl
b3RydXN0LmNvbS9yZXNvdXJjZXMvY3BzMA0GCSqGSIb3DQEBBQUAA4IBAQByOtLq
N0T3e5ezIABDoCswdMDdmDd7F+oM7n8N1mF14axnKh7g5z6jFhOHAQZwAkqy1ktF
W757MvglaRvAr3UalDW8besVmziI6Em5Npbc611AsRefjz0hXxLrhRdiU8Cfh7VP
Xiii0OXrXcH5HdL/IeKrtstwCiWJfxfWkgdY8tmWIsWo8C3tk9sES+0XsQeX56DM
JeNFUYNjDe3214bnbKmG9a6+ivG/YkVv6KhIFxbWncJWsFeJLlnCGCGC/5E5ukqe
9Po738lZJTwa3lGwF+TSAYvbPIWArTfOdfbwHSozMMAV7nh0Pvk+4az895IO1+5j
dAunNTsJCUIwPy7c
-----END CERTIFICATE-----
```
* vim /etc/httpd/conf.d/ssl.conf
 - SSLCertificateFile /etc/httpd/conf/ssl.crt/ssl.geotrust_20140901.crt
 - SSLCertificateKeyFile /etc/httpd/conf/ssl.key/ssl.geotrust_20140901.key
 - SSLCertificateChainFile /etc/httpd/conf/ssl.crt/ssl.geotrust_20140901.ca-bundle
* service httpd restart
```
[root]# service httpd restart                                                       [/etc/httpd/conf]
httpd を起動中: Apache/2.2.15 mod_ssl/2.2.15 (Pass Phrase Dialog)
Some of your private key files are encrypted for security reasons.
In order to read them you have to provide the pass phrases.

Server localhost:443 (RSA)
Enter pass phrase:[taheeboec]

OK: Pass Phrase Dialog successful.
```
