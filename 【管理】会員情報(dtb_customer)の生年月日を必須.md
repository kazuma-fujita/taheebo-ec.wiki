* vim /var/www/data/class/helper/SC_Helper_Customer.php
```
    /**
     * 会員登録編集共通の相関チェック
     *
     * @param  SC_CheckError $objErr  SC_CheckError インスタンス
     * @param  boolean       $isAdmin 管理画面チェック時:true
     * @return SC_CheckError $objErr エラー情報
     */
    public function sfCustomerRegisterErrorCheck(&$objErr, $isAdmin = false)
    {
        //$objErr->doFunc(array('生年月日', 'year', 'month', 'day'), array('CHECK_BIRTHDAY'));
        $objErr->doFunc(array('生年月日', 'year', 'month', 'day'), array('EXIST_CHECK','CHECK_BIRTHDAY'));
```
* vim /var/www/data/Smarty/templates/bootcube/frontparts/form_personal_input.tpl
```
            <th>生年月日<span class="attention">※</span></th>
```
vim /var/www/data/Smarty/templates/admin/customer/edit.tpl
```
<th>生年月日<span class="attention"> *</span></th>
```
