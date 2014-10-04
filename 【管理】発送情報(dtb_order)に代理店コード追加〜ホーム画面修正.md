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

* /var/www/data/./Smarty/templates/admin/home.tpl
```
$smarty.session.authority == 0(管理者)画面出し分け
仕様変更▶︎▶︎▶︎
システム情報非表示
------------------------------------------
            <!--{* システム情報ここから *}-->
<!--{if false}-->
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
                    <td><a href="<!--{$smarty.const.ROOT_URLPATH}--><!--{$smarty.const.ADMIN_DIR}-->system/system.php">>システム設定＞システム情報</a></td>
                </tr>
            </table>
            <!--{/if}-->
<!--{/if}-->
            <!--{* システム情報ここまで *}-->
-------------------------------------------------------
■広告非表示
    <!--{* お知らせここから *}-->
<!--{if false}-->
    <div id="home-info">
    <!--{if $smarty.session.authority == 0}-->

        <!--{foreach item=info from=$arrInfo}-->
            <dl class="home-info-item">
                <dt class="date"><!--{$info.disp_date|sfDispDBDate:false|h}--></dt>
                <dt class="title"><!--{$info.title}--></dt>
                <dd class="body"><!--{$info.body}--></dd>
            </dl>
        <!--{/foreach}-->

    <!--{/if}-->
    </div>
<!--{/if}-->
    <!--{* お知らせここまで *}-->
------------------------------------------
■新規受付一覧 使用Pt、代理店項目追加
------------------------------------------
            <!--{* 新規受付一覧ここから *}-->
            <h2>新規受付一覧</h2>
            <table summary="新規受付一覧" id="home-order">
                <tr>
                    <th class="center">受注日</th>
                    <th class="center">お名前</th>
                    <th class="center">代理店名</th>
                    <th class="center">購入商品</th>
                    <th class="center">支払方法</th>
                    <th class="center">購入金額(円)</th>
                    <th class="center">使用pt</th>
                </tr>
                <!--{section name=i loop=$arrNewOrder}-->
                <tr>
                    <td><!--{$arrNewOrder[i].create_date}--></td>
                    <td><!--{$arrNewOrder[i].name01|h}--> <!--{$arrNewOrder[i].name02|h}--></td>
                    <td><!--{$arrNewOrder[i].agency_name|h}--></td>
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
    /**
     * 代理店用SQL発行
     *
     * @return integer sql文
     */
    public function createByAgencySql()
    {
        $authority = $_SESSION['authority'];
        $sql = null;
        if ( $authority == 1 ) {
            $sql = ' AND agency_code IN(SELECT agency_code FROM dtb_member WHERE member_id = ? ) ';
        }
        return $sql;
    }
```
vim  /var/www/data/class/pages/admin/LC_Page_Admin_Home.php
```
■新規受付一覧へ使用pt追加
------------------------------------------
    public function lfGetNewOrder()
                      :
                      :
            dtb_order.use_point,
            dtb_order.agency_code,
------------------------------------------
■新規受付一覧へ代理店名追加 L390付近
------------------------------------------
        $objQuery2 =& SC_Query_Ex::getSingletonInstance();
        $cols2 = 'agency_name';
        $table2 = 'dtb_member';
        $where2 = 'agency_code = ?';
        foreach ($arrNewOrder as $key => $val) {
            $arrNewOrder[$key]['create_date'] = str_replace('-', '/', substr($val['create_date'], 0,19));
            $obj = $objQuery2->select($cols2, $table2, $where2, array($arrNewOrder[$key]['agency_code']));
            $arrNewOrder[$key]['agency_name'] = $obj[0]['agency_name'];
        }
------------------------------------------
    /**
     * 現在の会員数の取得
     *
     * @return integer 会員数
     */
    public function lfGetCustomerCnt()
    {
        $objQuery =& SC_Query_Ex::getSingletonInstance();
        $col = 'COUNT(customer_id)';
        $table = 'dtb_customer';
        $where = 'del_flg = 0 AND status = 2';

        $agency_sql = $this->createByAgencySql();
        if ( !empty($agency_sql) ) {
            $where .= $agency_sql;
            return $objQuery->get($col, $table, $where, array($_SESSION['member_id']) );
        }
        else {
            return $objQuery->get($col, $table, $where);
        }
    }
------------------------------------------
    /**
     * 昨日の売上データの取得
     *
     * @param  string  $method 取得タイプ 件数:'COUNT' or 金額:'SUM'
     * @return integer 結果数値
     */
    public function lfGetOrderYesterday($method)
    {
        $objQuery =& SC_Query_Ex::getSingletonInstance();

        // TODO: DBFactory使わないでも共通化できそうな気もしますが
        $dbFactory = SC_DB_DBFactory_Ex::getInstance();
        $sql = $dbFactory->getOrderYesterdaySql($method);

        $agency_sql = $this->createByAgencySql();
        if ( !empty($agency_sql) ) {
            $sql .= $agency_sql;
            return $objQuery->getOne( $sql, array($_SESSION['member_id']) );
        }
        else {
            return $objQuery->getOne($sql);
        }
    }
------------------------------------------
    public function lfGetOrderYesterdayPoint()
    {
        $objQuery =& SC_Query_Ex::getSingletonInstance();
        $dbFactory = SC_DB_DBFactory_Ex::getInstance();
        $sql = $dbFactory->getOrderYesterdayPointSql();

        $agency_sql = $this->createByAgencySql();
        if ( !empty($agency_sql) ) {
            $sql .= $agency_sql;
            return $objQuery->getOne( $sql, array($_SESSION['member_id']) );
        }
        else {
            return $objQuery->getOne($sql);
        }
    }
------------------------------------------
    /**
     * 今月の売上データの取得
     *
     * @param  string  $method 取得タイプ 件数:'COUNT' or 金額:'SUM'
     * @return integer 結果数値
     */
    public function lfGetOrderMonth($method)
    {
        $objQuery =& SC_Query_Ex::getSingletonInstance();
        $month = date('Y/m', mktime());

        // TODO: DBFactory使わないでも共通化できそうな気もしますが
        $dbFactory = SC_DB_DBFactory_Ex::getInstance();
        $sql = $dbFactory->getOrderMonthSql($method);

        $agency_sql = $this->createByAgencySql();
        if ( !empty($agency_sql) ) {
            $sql .= $agency_sql;
            return $objQuery->getOne($sql, array($month, $_SESSION['member_id']));
        }
        else {
            return $objQuery->getOne($sql, array($month));
        }
        //return $objQuery->getOne($sql, array($month));
    }
------------------------------------------
    public function lfGetOrderMonthPoint()
    {
        $objQuery =& SC_Query_Ex::getSingletonInstance();
        $month = date('Y/m', mktime());

        // TODO: DBFactory使わないでも共通化できそうな気もしますが
        $dbFactory = SC_DB_DBFactory_Ex::getInstance();
        $sql = $dbFactory->getOrderMonthPointSql();

        $agency_sql = $this->createByAgencySql();
        if ( !empty($agency_sql) ) {
            $sql .= $agency_sql;
            return $objQuery->getOne($sql, array($month, $_SESSION['member_id']));
        }
        else {
            return $objQuery->getOne($sql, array($month));
        }
    }
------------------------------------------
    /**
     * 会員の保持ポイント合計の取得
     *
     * @return integer 会員の保持ポイント合計
     */
    public function lfGetTotalCustomerPoint()
    {
        $objQuery =& SC_Query_Ex::getSingletonInstance();

        $col = 'SUM(point)';
        $where = 'del_flg = 0';
        $from = 'dtb_customer';

        $agency_sql = $this->createByAgencySql();
        if ( !empty($agency_sql) ) {
            $where .= $agency_sql;
            return $objQuery->get($col, $from, $where, array($_SESSION['member_id']) );
        }
        else {
            return $objQuery->get($col, $from, $where);
        }
    }
------------------------------------------
    /**
     * 昨日のレビュー書き込み数の取得
     *
     * @return integer 昨日のレビュー書き込み数
     */
    public function lfGetReviewYesterday()
    {
        $objQuery =& SC_Query_Ex::getSingletonInstance();

        // TODO: DBFactory使わないでも共通化できそうな気もしますが
        $dbFactory = SC_DB_DBFactory_Ex::getInstance();
        $sql = $dbFactory->getReviewYesterdaySql();

        $agency_sql = $this->createByAgencySql();
        if ( !empty($agency_sql) ) {
            $sql .= $agency_sql;
            return $objQuery->getOne($sql, array($_SESSION['member_id']));
        }
        else {
            return $objQuery->getOne($sql);
        }
    }
```
* vim /var/www/data/./class/db/dbfactory/SC_DB_DBFactory_MYSQL.php
```
    public function andStatusParam()
    {
         return   " AND status <> " . ORDER_CANCEL
                . " AND status <> " . ORDER_NEW
                . " AND status <> " . ORDER_PENDING
                . " AND status <> " . ORDER_PAY_WAIT;
    }

    /**
     * 昨日の売上高・売上件数を算出する SQL を返す.
     *
     * @param  string $method SUM または COUNT
     * @return string 昨日の売上高・売上件数を算出する SQL
     */
    public function getOrderYesterdaySql($method)
    {
        return 'SELECT ' . $method . '(total) FROM dtb_order '
               . 'WHERE del_flg = 0 '
               . 'AND cast(create_date as date) = DATE_ADD(current_date, interval -1 day) '
               //. 'AND status <> ' . ORDER_CANCEL;
               .$this->andStatusParam();
    }

    public function getOrderYesterdayPointSql()
    {
        return 'SELECT SUM(use_point) FROM dtb_order '
               . 'WHERE del_flg = 0 '
               . 'AND cast(create_date as date) = DATE_ADD(current_date, interval -1 day) '
               //. 'AND status <> ' . ORDER_CANCEL;
               .$this->andStatusParam();
    }

    /**
     * 当月の売上高・売上件数を算出する SQL を返す.
     *
     * @param  string $method SUM または COUNT
     * @return string 当月の売上高・売上件数を算出する SQL
     */
    public function getOrderMonthSql($method)
    {
        return 'SELECT '.$method.'(total) FROM dtb_order '
               . 'WHERE del_flg = 0 '
               . "AND date_format(create_date, '%Y/%m') = ? "
               . "AND date_format(create_date, '%Y/%m/%d') <> date_format(CURRENT_TIMESTAMP, '%Y/%m/%d') "
               //. 'AND status <> ' . ORDER_CANCEL;
               .$this->andStatusParam();
    }

    public function getOrderMonthPointSql()
    {
        return 'SELECT SUM(use_point) FROM dtb_order '
               . 'WHERE del_flg = 0 '
               . "AND date_format(create_date, '%Y/%m') = ? "
               . "AND date_format(create_date, '%Y/%m/%d') <> date_format(CURRENT_TIMESTAMP, '%Y/%m/%d') "
               //. 'AND status <> ' . ORDER_CANCEL;
               .$this->andStatusParam();
    }
```
vim /var/www/data/class/db/dbfactory/SC_DB_DBFactory_MYSQL.php
```
    public function andStatusParam()
    {
         return   " AND status <> " . ORDER_CANCEL
                . " AND status <> " . ORDER_NEW
                . " AND status <> " . ORDER_PENDING
                . " AND status <> " . ORDER_PAY_WAIT;
    }

    /**
     * 昨日の売上高・売上件数を算出する SQL を返す.
     *
     * @param  string $method SUM または COUNT
     * @return string 昨日の売上高・売上件数を算出する SQL
     */
    public function getOrderYesterdaySql($method)
    {
        return 'SELECT ' . $method . '(total) FROM dtb_order '
               . 'WHERE del_flg = 0 '
               //. 'AND cast(create_date as date) = DATE_ADD(current_date, interval -1 day) '
               . 'AND cast(update_date as date) = CURRENT_DATE '
               //. 'AND status <> ' . ORDER_CANCEL;
               .$this->andStatusParam();
    }

    public function getOrderYesterdayPointSql()
    {
        return 'SELECT SUM(use_point) FROM dtb_order '
               . 'WHERE del_flg = 0 '
               //. 'AND cast(create_date as date) = DATE_ADD(current_date, interval -1 day) '
               . 'AND cast(update_date as date) = CURRENT_DATE '
               //. 'AND status <> ' . ORDER_CANCEL;
               .$this->andStatusParam();
    }

    /**
     * 当月の売上高・売上件数を算出する SQL を返す.
     *
     * @param  string $method SUM または COUNT
     * @return string 当月の売上高・売上件数を算出する SQL
     */
    public function getOrderMonthSql($method)
    {
        return 'SELECT '.$method.'(total) FROM dtb_order '
               . 'WHERE del_flg = 0 '
               . "AND date_format(update_date, '%Y/%m') = ? "
               //. "AND date_format(create_date, '%Y/%m/%d') <> date_format(CURRENT_TIMESTAMP, '%Y/%m/%d') "
               //. 'AND status <> ' . ORDER_CANCEL;
               .$this->andStatusParam();
    }

    public function getOrderMonthPointSql()
    {
        return 'SELECT SUM(use_point) FROM dtb_order '
               . 'WHERE del_flg = 0 '
               . "AND date_format(update_date, '%Y/%m') = ? "
               //. "AND date_format(create_date, '%Y/%m/%d') <> date_format(CURRENT_TIMESTAMP, '%Y/%m/%d') "
               //. 'AND status <> ' . ORDER_CANCEL;
               .$this->andStatusParam();
    }

```
