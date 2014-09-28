* vim /var/www/data/class/helper/SC_Helper_Purchase.php
```
    public function saveOrderTemp($uniqId, $params, &$objCustomer = NULL)
    {
             :
             :
        ///////// add
        $agency_code = $_SESSION['customer']['agency_code'];
        if ( !empty($agency_code) ) {
            $sqlval['agency_code'] = $agency_code;
        }
```

* システム設定＞マスターデータ管理 > mtb_authority
 - 以下記述
```
ID 0 :システム管理者
ID 1 :代理店
```
* オーナーズストア＞プラグイン管理
 - 管理画面表示制御プラグイン 2.13版 > プラグイン設定
 - 代理店 > 編集 > 全て非表示に設定すること

* /var/www/data/./Smarty/templates/admin/home.tpl
```
$smarty.session.authority == 0(管理者)画面出し分け
------------------------------------------
            <!--{* システム情報ここから *}-->
            <!--{if $smarty.session.authority == 0}-->
            <h2>システム情報</h2>
            <table summary="システム情報" class="shop-info">
                <tr>
                    <th>EC-CUBEバージョン</th>
                    <td><!--{$smarty.const.ECCUBE_VERSION}--></td>
                </tr>
                <tr>
                    <th>PHPバージョン</th>
                    <td><!--{$php_version}--></td>
                </tr>
                <tr>
                    <th>DBバージョン</th>
                    <td><!--{$db_version}--></td>
                </tr>
                <tr>
                    <th>詳細</th>
                    <td><a href="<!--{$smarty.const.ROOT_URLPATH}--><!--{$smarty.const.ADMIN_DIR}-->system/system.php">システム設定＞システム情報</a></td>
                </tr>
            </table>
            <!--{/if}-->
            <!--{* システム情報ここまで *}-->
------------------------------------------
■使用pt追加
------------------------------------------
    public function lfGetNewOrder()
                      :
                      :
            dtb_order.use_point,
------------------------------------------
            <!--{* 新規受付一覧ここから *}-->
            <h2>新規受付一覧</h2>
            <table summary="新規受付一覧" id="home-order">
                <tr>
                    <th class="center">受注日</th>
                    <th class="center">お名前</th>
                    <th class="center">購入商品</th>
                    <th class="center">支払方法</th>
                    <th class="center">購入金額(円)</th>
                    <th class="center">使用pt</th>
                </tr>
                <!--{section name=i loop=$arrNewOrder}-->
                <tr>
                    <td><!--{$arrNewOrder[i].create_date}--></td>
                    <td><!--{$arrNewOrder[i].name01|h}--> <!--{$arrNewOrder[i].name02|h}--></td>
                    <td><!--{$arrNewOrder[i].product_name|h}--></td>
                    <td><!--{$arrNewOrder[i].payment_method|h}--></td>
                    <td class="right"><!--{$arrNewOrder[i].total|number_format}-->円</td>
                    <td class="right"><!--{$arrNewOrder[i].use_point|number_format}-->pt</td>
                </tr>
                <!--{/section}-->
            </table>
            <!--{* 新規受付一覧ここまで *}-->
------------------------------------------
        // 昨日の使用pt
        $this->order_yesterday_point = $this->lfGetOrderYesterdayPoint();
        // 今月の使用pt
        $this->order_month_point = $this->lfGetOrderMonthPoint();
------------------------------------------
    public function lfGetOrderMonthPoint()
    {
        $objQuery =& SC_Query_Ex::getSingletonInstance();
        $month = date('Y/m', mktime());

        // TODO: DBFactory使わないでも共通化できそうな気もしますが
        $dbFactory = SC_DB_DBFactory_Ex::getInstance();
        $sql = $dbFactory->getOrderMonthPointSql();

        return $objQuery->getOne($sql, array($month));
    }
------------------------------------------
    public function lfGetOrderYesterdayPoint()
    {
        $objQuery =& SC_Query_Ex::getSingletonInstance();
        $dbFactory = SC_DB_DBFactory_Ex::getInstance();
        $sql = $dbFactory->getOrderYesterdayPointSql();

        return $objQuery->getOne($sql);
    }
```
* vim /var/www/data/./class/db/dbfactory/SC_DB_DBFactory_MYSQL.php
```
    public function getOrderYesterdayPointSql()
    {
        return 'SELECT SUM(use_point) FROM dtb_order '
               . 'WHERE del_flg = 0 '
               . 'AND cast(create_date as date) = DATE_ADD(current_date, interval -1 day) '
               . 'AND status <> ' . ORDER_CANCEL;
    }

    public function getOrderMonthPointSql()
    {
        return 'SELECT SUM(use_point) FROM dtb_order '
               . 'WHERE del_flg = 0 '
               . "AND date_format(create_date, '%Y/%m') = ? "
               . "AND date_format(create_date, '%Y/%m/%d') <> date_format(CURRENT_TIMESTAMP, '%Y/%m/%d') "
               . 'AND status <> ' . ORDER_CANCEL;
    }
```