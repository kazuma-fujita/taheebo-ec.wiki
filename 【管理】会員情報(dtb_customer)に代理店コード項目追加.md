* vim /var/www/data/Smarty/templates/bootcube/frontparts/form_personal_input.tpl
```
■登録コード追加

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
---------------------------------------------------------------
■非表示
・会社名、FAX、職業
    <tr style="display:none;">
        <th>会社名</th>
        <td>
            <!--{assign var=key1 value="`$prefix`company_name"}-->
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

    <tr style="display:none;">
        <th>FAX</th>
        <td>
            <!--{assign var=key1 value="`$prefix`fax01"}-->
            <!--{assign var=key2 value="`$prefix`fax02"}-->
            <!--{assign var=key3 value="`$prefix`fax03"}-->
            <!--{if $arrErr[$key1] || $arrErr[$key2] || $arrErr[$key3]}-->
                <div class="attention"><!--{$arrErr[$key1]}--><!--{$arrErr[$key2]}--><!--{$arrErr[$key3]}--></div>
            <!--{/if}-->
            <div class="form-group">
                <div class="col-sm-12">
                  <input type="text" name="<!--{$key1}-->" value="<!--{$arrForm[$key1].value|h}-->" maxlength="<!--{$arrForm[$key1].length}-->" style="<!--{$arrErr[$key1]|sfGetErrorColor}-->; ime-mode: disabled;" class="box60 form-control min" />&nbsp;-&nbsp;
                  <input type="text" name="<!--{$key2}-->" value="<!--{$arrForm[$key2].value|h}-->" maxlength="<!--{$arrForm[$key2].length}-->" style="<!--{$arrErr[$key2]|sfGetErrorColor}-->; ime-mode: disabled;" class="box60 form-control min" />&nbsp;-&nbsp;
                  <input type="text" name="<!--{$key3}-->" value="<!--{$arrForm[$key3].value|h}-->" maxlength="<!--{$arrForm[$key3].length}-->" style="<!--{$arrErr[$key3]|sfGetErrorColor}-->; ime-mode: disabled;" class="box60 form-control min" />
                </div>
            </div>
        </td>
    </tr>

        <tr style="display:none;">
            <th>職業</th>
            <td>
                <!--{assign var=key1 value="`$prefix`job"}-->
                <!--{if $arrErr[$key1]}-->
                    <div class="attention"><!--{$arrErr[$key1]}--></div>
                <!--{/if}-->
                <select name="<!--{$key1}-->">
                    <option value="" selected="selected">選択してください</option>
                    <!--{html_options options=$arrJob selected=$arrForm[$key1].value}-->
                </select>
            </td>
        </tr>

・値にダミー仕込んで表示削除▶︎メールマガジン送付について、パスワード忘れた時のヒント

			<tr style="display:none;">
				<th>パスワードを忘れた時のヒント<span class="attention">※</span></th>
				<td>
					<!--{assign var=key1 value="`$prefix`reminder"}-->
					<!--{assign var=key2 value="`$prefix`reminder_answer"}-->
					<!--{if $arrErr[$key1] || $arrErr[$key2]}-->
						<div class="attention"><!--{$arrErr[$key1]}--><!--{$arrErr[$key2]}--></div>
					<!--{/if}-->
					<div class="form-group">
					  <label class="col-sm-3 control-label">質問</label>
					  <div class="col-sm-9">
						<select class="form-control" name="<!--{$key1}-->" style="<!--{$arrErr[$key1]|sfGetErrorColor}-->">
							<option value="" selected="selected">選択してください</option>
<!--{if false}-->
							<!--{html_options options=$arrReminder selected=$arrForm[$key1].value}-->
<!--{/if}-->
							<!--{html_options options=$arrReminder selected=1}-->
						</select>
					  </div>
					</div>
					<div class="clearfix"></div>
					<div class="form-group">
					  <label class="col-sm-3 control-label">答え</label>
					  <div class="col-sm-9">
<!--{if false}-->
						<input type="text" name="<!--{$key2}-->" value="<!--{$arrForm[$key2].value|h}-->" style="<!--{$arrErr[$key2]|sfGetErrorColor}-->; ime-mode: active;" class="box260 form-control" />
<!--{/if}-->
						<input type="text" name="<!--{$key2}-->" value="dummy" style="<!--{$arrErr[$key2]|sfGetErrorColor}-->; ime-mode: active;" class="box260 form-control" />
					  </div>
					</div>
				</td>
			</tr>
			<tr style="display:none;">
				<th>メールマガジン送付について<span class="attention">※</span></th>
				<td>
					<!--{assign var=key1 value="`$prefix`mailmaga_flg"}-->
					<!--{if $arrErr[$key1]}-->
						<div class="attention"><!--{$arrErr[$key1]}--></div>
					<!--{/if}-->
					<span style="<!--{$arrErr[$key1]|sfGetErrorColor}-->">
<!--{if false}-->
						<!--{html_radios name=$key1 options=$arrMAILMAGATYPE selected=$arrForm[$key1].value separator='<br />'}-->
<!--{/if}-->
						<!--{html_radios name=$key1 options=$arrMAILMAGATYPE selected=1 separator='<br />'}-->
					</span>
				</td>
			</tr>
```
*  vim /var/www/data/class/helper/SC_Helper_Customer.php L612
```
メルマガ、パスワード確認等の必須解除
    public function sfCustomerRegisterParam(&$objFormParam, $isAdmin = false, $is_mypage = false, $prefix = '')
    {
        $objFormParam->addParam('パスワード', $prefix . 'password', PASSWORD_MAX_LEN, '', array('EXIST_CHECK', 'SPTAB_CHECK', 'ALNUM_CHECK'));
        //$objFormParam->addParam('パスワード確認用の質問の答え', $prefix . 'reminder_answer', STEXT_LEN, '', array('EXIST_CHECK', 'SPTAB_CHECK', 'MAX_LENGTH_CHECK'));
        //$objFormParam->addParam('パスワード確認用の質問', $prefix . 'reminder', STEXT_LEN, 'n', array('EXIST_CHECK', 'NUM_CHECK', 'MAX_LENGTH_CHECK'));
        $objFormParam->addParam('パスワード確認用の質問の答え', $prefix . 'reminder_answer', STEXT_LEN, '', array('SPTAB_CHECK', 'MAX_LENGTH_CHECK'));
        $objFormParam->addParam('パスワード確認用の質問', $prefix . 'reminder', STEXT_LEN, 'n', array('NUM_CHECK', 'MAX_LENGTH_CHECK'));
        $objFormParam->addParam('性別', $prefix . 'sex', INT_LEN, 'n', array('EXIST_CHECK', 'NUM_CHECK', 'MAX_LENGTH_CHECK'));
        $objFormParam->addParam('職業', $prefix . 'job', INT_LEN, 'n', array('NUM_CHECK', 'MAX_LENGTH_CHECK'));
        $objFormParam->addParam('年', $prefix . 'year', 4, 'n', array('NUM_CHECK', 'MAX_LENGTH_CHECK'), '', false);
        $objFormParam->addParam('月', $prefix . 'month', 2, 'n', array('NUM_CHECK', 'MAX_LENGTH_CHECK'), '', false);
        $objFormParam->addParam('日', $prefix . 'day', 2, 'n', array('NUM_CHECK', 'MAX_LENGTH_CHECK'), '', false);

        //$objFormParam->addParam('メールマガジン', $prefix . 'mailmaga_flg', INT_LEN, 'n', array('EXIST_CHECK', 'NUM_CHECK', 'MAX_LENGTH_CHECK'));
        $objFormParam->addParam('メールマガジン', $prefix . 'mailmaga_flg', INT_LEN, 'n', array('NUM_CHECK', 'MAX_LENGTH_CHECK'));
------------------------------------------------------------------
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
■登録コード追加
    <tr>
        <th>登録コード</th>
        <td>
            <!--{assign var=key1 value="`$prefix`agency_code"}-->
            <!--{$arrForm[$key1].value|h}-->
        </td>
    </tr>
-----------------------------------------------------------------
■非表示
・会社名、FAX、職業
・メールマガジン送付について、パスワード忘れた時のヒント
    <tr style="display:none;">
        <th>会社名</th>
        <td>
            <!--{assign var=key1 value="`$prefix`company_name"}-->
            <!--{$arrForm[$key1].value|h}-->
        </td>
    </tr>

    <tr style="display:none;">
        <th>FAX</th>
        <td>
            <!--{assign var=key1 value="`$prefix`fax01"}-->
            <!--{assign var=key2 value="`$prefix`fax02"}-->
            <!--{assign var=key3 value="`$prefix`fax03"}-->
            <!--{if strlen($arrForm[$key1].value) > 0 && strlen($arrForm[$key2].value) > 0 && strlen($arrForm[$key3].value) > 0}-->
                <!--{$arrForm[$key1].value|h}--> - <!--{$arrForm[$key2].value|h}--> - <!--{$arrForm[$key3].value|h}-->
            <!--{else}-->
                未登録
            <!--{/if}-->
        </td>
    </tr>

        <tr style="display:none;">
            <th>職業</th>
            <td>
                <!--{assign var=key1 value="`$prefix`job"}-->
                <!--{assign var="job_id" value=$arrForm[$key1].value}-->
                <!--{$arrJob[$job_id]|default:"未登録"|h}-->
            </td>
        </tr>

        <!--{if $flgFields > 2}-->
           <tr>            
                <th>希望するパスワード</th>
                <td><!--{$passlen}--></td>
            </tr>
            <tr style="display:none;">
                <th>パスワードを忘れた時のヒント</th>
                <td>
                    <!--{assign var=key1 value="`$prefix`reminder"}-->
                    <!--{assign var=key2 value="`$prefix`reminder_answer"}-->
                    <!--{assign var="reminder_id" value=$arrForm[$key1].value}-->
                    質問：<!--{$arrReminder[$reminder_id]|h}--><br />
                    答え：<!--{$arrForm[$key2].value|h}-->
                </td>
            </tr>
            <tr style="display:none;">
                <th>メールマガジン送付について</th>
                <td>
                    <!--{assign var=key1 value="`$prefix`mailmaga_flg"}-->
                    <!--{assign var="mailmaga_flg_id" value=$arrForm[$key1].value}-->
                    <!--{$arrMAILMAGATYPE[$mailmaga_flg_id]|h}-->
                </td>
            </tr>
        <!--{/if}-->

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
-----------------------------------------
■非表示
・会社名
            <tr style="display:none;">
                <th>会社名</th>
                <td>
                    <span class="attention"><!--{$arrErr.company_name}--></span>
                    <input type="text" name="company_name" value="<!--{$arrForm.company_name|h}-->" maxlength="<!--{$smarty.const.STEXT_LEN}-->" size="30" class="box30" <!--{if $arrErr.company_name != ""}--><!--{sfSetErrorStyle}--><!--{/if}--> />
                </td>
            </tr>
・FAX
            <tr style="display:none;">
                <th>FAX</th>
                <td>
                    <span class="attention"><!--{$arrErr.fax01}--><!--{$arrErr.fax02}--><!--{$arrErr.fax03}--></span>
                    <input type="text" name="fax01" value="<!--{$arrForm.fax01|h}-->" maxlength="<!--{$smarty.const.TEL_ITEM_LEN}-->" size="6" class="box6" <!--{if $arrErr.fax01 != ""}--><!--{sfSetErrorStyle}--><!--{/if}--> /> - <input type="text" name="fax02" value="<!--{$arrForm.fax02|h}-->" maxlength="<!--{$smarty.const.TEL_ITEM_LEN}-->" size="6" class="box6" <!--{if $arrErr.fax01 != "" || $arrErr.fax02 != ""}--><!--{sfSetErrorStyle}--><!--{/if}--> /> - <input type="text" name="fax03" value="<!--{$arrForm.fax03|h}-->" maxlength="<!--{$smarty.const.TEL_ITEM_LEN}-->" size="6" class="box6" <!--{if $arrErr.fax01 != "" || $arrErr.fax03 != ""}--><!--{sfSetErrorStyle}--><!--{/if}--> />
                </td>
            </tr>
・職業
            <tr style="display:none;">
                <th>ご職業</th>
                <td>
                    <span class="attention"><!--{$arrErr.job}--></span>
                    <select name="job" <!--{if $arrErr.job != ""}--><!--{sfSetErrorStyle}--><!--{/if}--> >
                    <option value="" selected="selected">選択してください</option>
                    <!--{html_options options=$arrJob selected=$arrForm.job}-->
                    </select>
                </td>
            </tr>
・ パスワードを忘れたときのヒントに値入れて非表示
            <tr style="display:none;">
                <th>パスワードを忘れたときのヒント<span class="attention"> *</span></th>
                <td>
                    <span class="attention"><!--{$arrErr.reminder}--><!--{$arrErr.reminder_answer}--></span>
                    質問：
                    <select class="top" name="reminder" <!--{if $arrErr.reminder != ""}--><!--{sfSetErrorStyle}--><!--{/if}--> >
                        <option value="" selected="selected">選択してください</option>
<!--{if false}-->
                        <!--{html_options options=$arrReminder selected=$arrForm.reminder}-->
<!--{/if}-->
                        <!--{html_options options=$arrReminder selected=1}-->
                    </select><br />
                    答え：
<!--{if false}-->
                    <input type="text" name="reminder_answer" value="<!--{$arrForm.reminder_answer|h}-->" size="30" class="box30" <!--{if $arrErr.reminder_answer != ""}--><!--{sfSetErrorStyle}--><!--{/if}--> />
<!--{/if}-->
                    <input type="text" name="reminder_answer" value="dummy" size="30" class="box30" <!--{if $arrErr.reminder_answer != ""}--><!--{sfSetErrorStyle}--><!--{/if}--> />
                </td>
            </tr>
```
* vim /var/www/data/Smarty/templates/admin/customer/edit_confirm.tpl
```
            <tr>
                <th>代理店コード</th>
                <td><!--{$arrForm.agency_code|h}--></td>
            </tr>
-----------------------------------------
■非表示
・会社名
         <tr style="display:none;">
                <th>会社名</th>
                <td><!--{$arrForm.company_name|h}--></td>
            </tr>
・FAX
            <tr style="display:none;">
                <th>FAX</th>
                <td><!--{if strlen($arrForm.fax01) > 0}--><!--{$arrForm.fax01|h}--> - <!--{$arrForm.fax02|h}--> - <!--{$arrForm.fax03|h}--><!--{else}-->未登録<!--{/if}--></td>
            </tr>
・ご職業
            <tr style="display:none;">
                <th>ご職業</th>
                <td><!--{$arrJob[$arrForm.job]|default:"未登録"|h}--></td>
            </tr>
・パスワードを忘れたときのヒント
            <tr style="display:none;">
                <th>パスワード</th>
                <td><!--{$smarty.const.DEFAULT_PASSWORD}--></td>
            </tr>
            <tr style="display:none;">
                <th>パスワードを忘れたときのヒント</th>
                <td>
                    質問： <!--{$arrReminder[$arrForm.reminder]|h}--><br />
                    答え： <!--{$smarty.const.DEFAULT_PASSWORD}-->
                </td>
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
* vim /var/www/data/Smarty/templates/admin/adminparts/form_customer_search.tpl
```
<tr>
    <th>代理店コード</th>
    <td colspan="3">
    <!--{assign var=key value="search_agency_code"}-->
    <!--{if $arrErr[$key]}--><span class="attention"><!--{$arrErr[$key]}--></span><!--{/if}-->
    <input type="text" name="<!--{$key}-->" maxlength="<!--{$arrForm[$key].length}-->" value="<!--{$arrForm[$key].value|h}-->" size="60" class="box60" <!--{if $arrErr[$key]}--><!--{sfSetErrorStyle}--><!--{/if}-->/>
    </td>
</tr>
------------------------------------------------------------
■職業非表示
<tr style="display:none;">
    <th>職業</th>
    <td colspan="3">
        <!--{assign var=key value="search_job"}-->
        <!--{html_checkboxes name=$key options=$arrJob separator="&nbsp;" selected=$arrForm[$key].value}--></td>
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
  $objFormParam->addParam('代理店コード', 'search_agency_code', 5, 'n', array('NUM_CHECK','MAX_LENGTH_CHECK'));
```