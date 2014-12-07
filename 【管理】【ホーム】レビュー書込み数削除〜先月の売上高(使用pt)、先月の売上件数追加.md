* レビュー書込み数 削除
 - vim /var/www/data/Smarty/templates/admin/home.tpl
```
<!--{if false}-->
                <tr>
                    <th>昨日のレビュー書き込み数</th>
                    <td><!--{$review_yesterday_cnt|default:"0"}-->件</th>
                </tr>
<!--{/if}-->
                <tr>
                    <th>会員の保持ポイント合計</th>
                    <td><!--{$customer_point|default:"0"}-->pt</td>
                </tr>
<!--{if false}-->
                <tr>
                    <th>レビュー書き込み非表示数</th>
                    <td><!--{$review_nondisp_cnt|default:"0"}-->件</td>
                </tr>
<!--{/if}-->
<!--{if false}-->
                <tr>
                    <th>品切れ商品</th>
                    <td>
                    <!--{section name=i loop=$arrSoldout}-->
                    <!--{$arrSoldout[i].product_id}-->:<!--{$arrSoldout[i].name|h}--><br />
                    <!--{/section}-->
                    </td>
                </tr>
<!--{/if}-->
```
* 先月の売上高(使用pt)、先月の売上件数追加
 - vim /var/www/data/Smarty/templates/admin/home.tpl
```
                <tr>
                    <th><span>先月の売上高</span><span>(使用pt)</span></th>
                    <td><!--{$order_last_month_amount|default:"0"|number_format}-->円 (<!--{$order_month_point|default:"0"|number_format}-->pt)</td>
                </tr>
                <tr>
                    <th><span>先月の売上件数 </span></th>
                    <td><!--{$order_last_month_cnt|default:"0"|number_format}-->件</td>
                </tr>
```
 - /var/www/data/class/pages/admin/LC_Page_Admin_Home.php
 - lfGetOrderMonthの引数にその月と先月のdateを渡すようにした
```
        // 今月の売上高
        //$this->order_month_amount = $this->lfGetOrderMonth('SUM');
        $this->order_month_amount = $this->lfGetOrderMonth('SUM', $month);

        // 今月の売上件数
        //$this->order_month_cnt = $this->lfGetOrderMonth('COUNT');
        $this->order_month_cnt = $this->lfGetOrderMonth('COUNT', $month);

        // 今月の使用pt
        //$this->order_month_point = $this->lfGetOrderMonthPoint();
        $this->order_month_point = $this->lfGetOrderMonthPoint(, $month);

        $month = date('Y/m', strtotime($begin_month."-1 month"));

        // 先月の売上高
        $this->order_last_month_amount = $this->lfGetOrderMonth('SUM', $month);

        // 先月の売上件数
        $this->order_last_month_cnt = $this->lfGetOrderMonth('COUNT', $month);

        // 先月の使用pt
        $this->order_last_month_point = $this->lfGetOrderMonthPoint($month);


-------------------------------------------------------------
    public function lfGetOrderMonthPoint($month)
    {
        $objQuery =& SC_Query_Ex::getSingletonInstance();
        //$month = date('Y/m', mktime());

    public function lfGetOrderMonth($method, $month)
    {
        $objQuery =& SC_Query_Ex::getSingletonInstance();
        //$month = date('Y/m', mktime());

```
