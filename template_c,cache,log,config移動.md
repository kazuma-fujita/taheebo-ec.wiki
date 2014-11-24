* template_cディレクトリ移動
 - tempalte_c用ディレクトリ作成
  - mkdir -p /var/cache/eccube/templates_c
  - mkdir -p /var/cache/eccube/cache
  - chmod -R 777 /var/cache/eccube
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


 