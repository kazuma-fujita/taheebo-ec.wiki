* 公式導入方法
 - http://designup.jp/bootcube-install-164/
* rootにモジュール転送しておく
*  tar -vxf /root/plugin/bootcube_bloc.tar.gz
* cp /root/plugin/bloc/class/* /var/www/eccube/data/class/pages/frontparts/bloc/.
* cp /root/plugin/bloc/class_ex/* var/www/eccube/data/class_extends/page_extends/frontparts/bloc/.
* cp /root/plugin/bloc/html_ex/* /var/www/eccube/html/frontparts/bloc/.

* query流す
```
update dtb_bloc set php_path='frontparts/bloc/calendar.php' where bloc_id=13;
update dtb_bloc set php_path='frontparts/bloc/news.php' where bloc_id=22;
update dtb_bloc set php_path='frontparts/bloc/bc_newProducts.php' where bloc_id=24;
update dtb_bloc set php_path='frontparts/bloc/bc_ranking.php' where bloc_id=26;
update dtb_bloc set php_path='frontparts/bloc/recommend.php' where bloc_id=27;
update dtb_bloc set php_path='frontparts/bloc/search_products.php' where bloc_id=21;
update dtb_bloc set php_path='frontparts/bloc/cart.php' where bloc_id=19;
update dtb_bloc set php_path='frontparts/bloc/bc_category.php' where bloc_id=16;
update dtb_bloc set php_path='frontparts/bloc/login_header.php' where bloc_id=20;
update dtb_bloc set php_path='frontparts/bloc/login.php' where bloc_id=28;
update dtb_bloc set php_path='frontparts/bloc/bc_ranking.php' where bloc_id=29;
update dtb_bloc set php_path='frontparts/bloc/bc_category.php' where bloc_id=18;
update dtb_bloc set php_path='frontparts/bloc/bc_category.php' where bloc_id=15;
update dtb_bloc set php_path='frontparts/bloc/login.php' where bloc_id=23;
```