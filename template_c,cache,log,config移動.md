* 各種ディレクトリ作成
 - tempalte_c用ディレクトリ作成
  - mkdir -p /var/cache/eccube/templates_c
  - mkdir -p /var/cache/eccube/cache
  - mkdir -p /var/log/eccube
  - chmod -R 777 /var/log/eccube
  - chmod -R 777 /var/cache/eccube
  - chown -R apache:apache /var/cache/eccube
 - ディレクトリ削除
  - rm -R /var/www/eccube/data/Smarty/templates_c/*
  - rm /var/www/eccube/data/cache/*
  - rm -R /var/www/eccube/data/logs/*
* template_cディレクトリ移動
 - 管理画面のマスター全て変更
  - COMPILE_ADMIN_REALDIR
```
DATA_REALDIR . "Smarty/templates_c/admin/" ➡ "/var/cache/eccube/templates_c/admin/"
```
  -  MOBILE_COMPILE_REALDIR
```
DATA_REALDIR . "Smarty/templates_c/" . MOBILE_TEMPLATE_NAME . "/" ➡ "/var/cache/eccube/templates_c/" . MOBILE_TEMPLATE_NAME . "/"
```
  -  SMARTPHONE_COMPILE_REALDIR 
```
DATA_REALDIR . "Smarty/templates_c/" . MOBILE_TEMPLATE_NAME . "/" ➡ "/var/cache/eccube/templates_c/" . MOBILE_TEMPLATE_NAME . "/" 
```
  - COMPILE_REALDIR 
```
DATA_REALDIR . "Smarty/templates_c/" . TEMPLATE_NAME . "/" ➡ "/var/cache/eccube/templates_c/" . TEMPLATE_NAME . "/" 
```
* cache移動
 - MASTER_DATA_REALDIR パラメータ変更
```
DATA_REALDIR . "cache/" ➡ "/var/cache/eccube/cache"
```
* log移動
 - パラメータ変更
 - LOG_REALFILE 
```
DATA_REALDIR . "logs/site.log" ➡ "/var/log/eccube/site.log"
```
 -  CUSTOMER_LOG_REALFILE 
```
DATA_REALDIR . "logs/customer.log" ➡ "/var/log/eccube/customer.log"
```
 - ADMIN_LOG_REALFILE 
```
 DATA_REALDIR . "logs/admin.log" ➡ "/var/log/eccube/admin.log"
```
 - ERROR_LOG_REALFILE 
```
 DATA_REALDIR . "logs/error.log" ➡ "/var/log/eccube/error.log"
```
 - DB_LOG_REALFILE 
```
 DATA_REALDIR . "logs/db.log" ➡ "/var/log/eccube/db.log"
```
 - PLUGIN_LOG_REALFILE 
```
 DATA_REALDIR . "logs/plugin.log" ➡ "/var/log/eccube/plugin.log"
```
 - OSTORE_LOG_REALFILE 
```
 DATA_REALDIR . "logs/ownersstore.log" ➡ "/var/log/eccube/ownersstore.log"
```