* https://github.com/nagaki/eccube-bootstrap参考
* cd /usr/local/src
* git clone https://github.com/nagaki/eccube-bootstrap.git
* cp -R eccube-bootstrap/* /var/www/.
* vim /var/www/data/class/SC_Display.php
```
    // 以下3行コメントアウト
    public static function detectDevice($reset = FALSE)
    {
        if (is_null(SC_Display_Ex::$device) || $reset) {
            $nu = new Net_UserAgent_Mobile();
            // $su = new SC_SmartphoneUserAgent_Ex();
            if ($nu->isMobile()) {
                SC_Display_Ex::$device = DEVICE_TYPE_MOBILE;
            // } elseif ($su->isSmartphone()) {
            //     SC_Display_Ex::$device = DEVICE_TYPE_SMARTPHONE;
            } else {
                SC_Display_Ex::$device = DEVICE_TYPE_PC;
            }
        }
        return SC_Display_Ex::$device;
    }
```
* mysql -u taheebo_user -p1qaz2wsx taheebo_db
```
mysql> INSERT INTO dtb_templates VALUES ("bootstrap", 10, "bootstrap", now(), now());
Query OK, 1 row affected (0.01 sec)
```
* 管理画面操作
 - デザイン管理→PC→テンプレート設定→bootstrap選択→この内容で登録する
