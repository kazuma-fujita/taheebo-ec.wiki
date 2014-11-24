* template_cディレクトリ移動
 - tempalte_c用ディレクトリ作成
  - mkdir /var/www/tempaltes_c/
  - chmod 777 /var/www/tempaltes_c/
 - 管理画面のマスター全て変更
  - COMPILE_ADMIN_REALDIR
```
DATA_REALDIR . "Smarty/templates_c/admin/" ➡ "/var/www/templates_c/admin/"
```
  -  MOBILE_COMPILE_REALDIR
```
DATA_REALDIR . "Smarty/templates_c/" . MOBILE_TEMPLATE_NAME . "/" ➡ "/var/www/templates_c/" . MOBILE_TEMPLATE_NAME . "/"
```
  -  SMARTPHONE_COMPILE_REALDIR 
```
DATA_REALDIR . "Smarty/templates_c/" . MOBILE_TEMPLATE_NAME . "/" ➡ "/var/www/templates_c/" . MOBILE_TEMPLATE_NAME . "/" 
```
  - COMPILE_REALDIR 
```
DATA_REALDIR . "Smarty/templates_c/" . TEMPLATE_NAME . "/" ➡ "/var/www/templates_c/" . TEMPLATE_NAME . "/" 
```
 
