* 代理店コードカラム追加
 - ALTER TABLE dtb_customer ADD agency_code text;
* vim /var/www/data/Smarty/templates/bootcube/frontparts/form_personal_input.tpl
```
    <tr>
        <th>登録コード</th>
        <td>
            <!--{assign var=key1 value="`$prefix`agency_code"}-->
            <!--{if $arrErr[$key1]}-->
                <div class="attention"><!--{$arrErr[$key1]}--></div>
            <!--{/if}-->
            <div class="form-group">
              <div class="col-sm-12">
                <input type="text" name="<!--{$key1}-->" value="<!--{$arrForm[$key1].value|h}-->" maxlength="<!--{$arrForm[$key1].length}-->" style="<!--{$arrErr[$key1]|sfGetErrorColor}-->; ime-mode: active;" class="box300 form-control" />
              </div>
            </div>
        </td>
    </tr>
```
*  vim /var/www/data/class/helper/SC_Helper_Customer.php L612
```
$objFormParam->addParam('登録コード', $prefix . 'agency_code', 5, 'n', array('EXIST_CHECK', 'SPTAB_CHECK' ,'NUM_CHECK', 'NUM_COUNT_CHECK'));
------------------------------------------------------------------
        //if ($objCustomer->isLoginSuccess(true)
        if ( !SC_Helper_Customer_Ex::sfCustomerAgencyCodeDuplicationCheck( $objFormParam->getValue('agency_code')) ) {
            $objErr->arrErr['agency_code'] .= '※ 正しい登録コードを入力してください。<br />';
        }
------------------------------------------------------------------
    public function sfCustomerAgencyCodeDuplicationCheck($agency_code)
    {
        $objQuery =& SC_Query_Ex::getSingletonInstance();

        $arrResults = $objQuery->getRow('agency_code',
                                        'dtb_member', 'agency_code = ?',
                                        array($agency_code));

        $return = strlen($arrResults['agency_code']) >= 1 && $agency_code === $arrResults['agency_code'];

        return $return;
    }

```
* vim /var/www/data/Smarty/templates/bootcube/frontparts/form_personal_confirm.tpl
```
    <tr>
        <th>登録コード</th>
        <td>
            <!--{assign var=key1 value="`$prefix`agency_code"}-->
            <!--{$arrForm[$key1].value|h}-->
        </td>
    </tr>
```
* vim /var/www/data/Smarty/templates/admin/customer/edit.tpl
```
            <tr>
                <th>代理店コード</th>
                <td>
                    <span class="attention"><!--{$arrErr.agency_code}--></span>
                    <input type="text" name="agency_code" value="<!--{$arrForm.agency_code|h}-->" size="30" class="box30" <!--{if $arrErr.agency_code != ""}--><!--{sfSetErrorStyle}--><!--{/if}--> />
                </td>
            </tr>
```
* vim /var/www/data/Smarty/templates/admin/customer/edit_confirm.tpl
```
            <tr>
                <th>代理店コード</th>
                <td><!--{$arrForm.agency_code|h}--></td>
            </tr>
```
* vim /var/www/data/Smarty/templates/bootcube/shopping/confirm.tpl
```
                    <tr>
                        <th scope="row">登録コード</th>
                        <td><!--{$arrForm.agency_code|h}--></td>
                    </tr>
```
* vim /var/www/data/Smarty/templates/bootcube/mail_templates/order_mail.tpl
```
　登録コード：<!--{$arrOrder.agency_code}-->
```
* /var/www/data/Smarty/templates/admin/adminparts/form_customer_search.tpl
```
<tr>
    <th>代理店コード</th>
    <td colspan="3">
    <!--{assign var=key value="search_agency_code"}-->
    <!--{if $arrErr[$key]}--><span class="attention"><!--{$arrErr[$key]}--></span><!--{/if}-->
    <input type="text" name="<!--{$key}-->" maxlength="<!--{$arrForm[$key].length}-->" value="<!--{$arrForm[$key].value|h}-->" size="60" class="box60" <!--{if $arrErr[$key]}--><!--{sfSetErrorStyle}--><!--{/if}-->/>
    </td>
</tr>
```
* vim /var/www/data/class/SC_CustomerList.php
```
        // 代理店コード
        if (!isset($this->arrSql['search_agency_code'])) $this->arrSql['search_agency_code'] = '';
        if (strlen($this->arrSql['search_agency_code']) > 0) {
            $this->setWhere('agency_code =  ?');
            $this->arrVal[] = $this->arrSql['search_agency_code'];
        }


--------------------------agency_code追記
    // 検索用SQL
    public function getList()
    {
        $this->select = 'SELECT customer_id,name01,name02,kana01,kana02,sex,email,email_mobile,tel01,tel02,tel03,pref,status,update_date,mailmaga_flg,agency_code FROM dtb_customer ';

        return $this->getSql(2);
    }

```
* /var/www/data/class/helper/SC_Helper_Customer.php sfSetSearchParamに以下追加
```
  $objFormParam->addParam('代理店コード', 'search_agency_code', 4, 'n', array('NUM_CHECK','MAX_LENGTH_CHECK'));
```