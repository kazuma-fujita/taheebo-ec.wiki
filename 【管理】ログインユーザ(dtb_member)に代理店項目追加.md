* mtb_agency_product_categoryマスターデータ作成
 - CREATE TABLE mtb_agency_product_category (id smallint(6) not null primary key DEFAULT 0,name text,rank smallint(6) not null DEFAULT 0);

* 管理画面からマスターデータ挿入
 - システム設定　> マスターデータ管理 > mtb_agency_product_category選択
 - ID1 :食系
 - ID2 :薬系
 - ID3 :共通

* dtb_memberに代理店各種項目追加
 - ALTER TABLE dtb_member ADD agency_name text;
 - ALTER TABLE dtb_member ADD agency_name_kana text;
 - ALTER TABLE dtb_member ADD zip01 text;
 - ALTER TABLE dtb_member ADD zip02 text;
 - ALTER TABLE dtb_member ADD zipcode text;
 - ALTER TABLE dtb_member ADD pref smallint(6);
 - ALTER TABLE dtb_member ADD addr01 text;
 - ALTER TABLE dtb_member ADD addr02 text;
 - ALTER TABLE dtb_member ADD email text;
 - ALTER TABLE dtb_member ADD tel01 text;
 - ALTER TABLE dtb_member ADD tel02 text;
 - ALTER TABLE dtb_member ADD tel03 text;
 - ALTER TABLE dtb_member ADD agency_product_category_id smallint(6);
 - ALTER TABLE dtb_member ADD agency_code text;

* vim /var/www/data/class/pages/admin/system/LC_Page_Admin_System_Input.php
```
        $objFormParam->addParam('代理店名', 'agency_name', STEXT_LEN, 'aKV', array('EXIST_CHECK','NO_SPTAB', 'SPTAB_CHECK', 'MAX_LENGTH_CHECK'));
        $objFormParam->addParam('代理店名(フリガナ)', 'agency_name_kana', STEXT_LEN, 'CKV', array('EXIST_CHECK','NO_SPTAB', 'SPTAB_CHECK' ,'MAX_LENGTH_CHECK', 'KANA_CHECK'));

        $objFormParam->addParam('郵便番号1', 'zip01', ZIP01_LEN, 'n', array('EXIST_CHECK', 'SPTAB_CHECK' ,'NUM_CHECK', 'NUM_COUNT_CHECK'));
        $objFormParam->addParam('郵便番号2', 'zip02', ZIP02_LEN, 'n', array('EXIST_CHECK', 'SPTAB_CHECK' ,'NUM_CHECK', 'NUM_COUNT_CHECK'));
        $objFormParam->addParam('都道府県', 'pref', INT_LEN, 'n', array('EXIST_CHECK', 'NUM_CHECK'));

        $objFormParam->addParam('住所1', 'addr01', MTEXT_LEN, 'aKV', array('EXIST_CHECK', 'SPTAB_CHECK', 'MAX_LENGTH_CHECK'));
        $objFormParam->addParam('住所2', 'addr02', MTEXT_LEN, 'aKV', array('EXIST_CHECK', 'SPTAB_CHECK', 'MAX_LENGTH_CHECK'));
        $objFormParam->addParam('お電話番号1', 'tel01', TEL_ITEM_LEN, 'n', array('EXIST_CHECK', 'SPTAB_CHECK', 'NUM_CHECK', 'MAX_LENGTH_CHECK'));
        $objFormParam->addParam('お電話番号2', 'tel02', TEL_ITEM_LEN, 'n', array('EXIST_CHECK', 'SPTAB_CHECK', 'NUM_CHECK', 'MAX_LENGTH_CHECK'));
        $objFormParam->addParam('お電話番号3', 'tel03', TEL_ITEM_LEN, 'n', array('EXIST_CHECK', 'SPTAB_CHECK', 'NUM_CHECK', 'MAX_LENGTH_CHECK'));
        $objFormParam->addParam('メールアドレス', 'email', null, 'a', array('NO_SPTAB', 'EXIST_CHECK', 'EMAIL_CHECK', 'SPTAB_CHECK' ,'EMAIL_CHAR_CHECK'));

----------------------------------------------------
    public function getMemberData($id)
    {
        $table   = 'dtb_member';
        $columns = 'name,department,login_id,authority,work, agency_name, agency_name_kana,zip01, zip02, zipcode, pref, addr01, addr02, email, tel01, tel02, tel03, agency_product_category_id, agency_code';
        //$columns = 'name,department,login_id,authority, work';
        $where   = 'member_id = ?';
-----------------------------------------------------
// insert,updateで以下記述追加
        $sqlVal['gency_name'] = $arrMemberData['gency_name'];
        $sqlVal['agency_name_kana'] = $arrMemberData['gency_name_kana'];
        $sqlVal['zip01'] = $arrMemberData['zip01'];
        $sqlVal['zip02'] = $arrMemberData['zip02'];
        $sqlVal['zipcode'] = $arrMemberData['zipcode'];
        $sqlVal['pref'] = $arrMemberData['pref'];
        $sqlVal['addr01'] = $arrMemberData['addr01'];
        $sqlVal['addr02'] = $arrMemberData['addr02'];
        $sqlVal['email'] = $arrMemberData['email'];
        $sqlVal['tel01'] = $arrMemberData['tel01'];
        $sqlVal['tel02'] = $arrMemberData['tel02'];
        $sqlVal['tel03'] = $arrMemberData['tel03'];
        $sqlVal['agency_code'] = $arrMemberData['agency_code'];
        $sqlVal['agency_product_category_id'] = $arrMemberData['agency_product_category_id'];
        // TODO 一回selectしてユニークの値にしたい
        $ransu = '';
        for($i = 0; $i < 5; $i++){
            $num = mt_rand(0,9);
            $ransu .= $num;
        }
        $sqlVal['agency_code'] = $ransu;

```
vim /var/www/data/class/pages/admin/system/LC_Page_Admin_System.php
```
$this->arrAgencyCategory = $masterData->getMasterData('mtb_agency_product_category');
```
vim /var/www/data/Smarty/templates/admin/system/input.tpl
```
■名前(ダミー値入れた)、所属項目非表示
        <tr style="display:none;">
            <th>名前</th>
            <td>
                <!--{if $arrErr.name}--><span class="attention"><!--{$arrErr.name}--></span><!--{/if}-->
<!--{if false}-->
                <input type="text" name="name" size="30" class="box30" value="<!--{$arrForm.name|h}-->" maxlength="<!--{$smarty.const.STEXT_LEN}-->" style="<!--{$arrErr.name|sfGetErrorColor}-->" />
<!--{/if}-->
                <input type="text" name="name" size="30" class="box30" value="dummy" maxlength="<!--{$smarty.const.STEXT_LEN}-->" style="<!--{$arrErr.name|sfGetErrorColor}-->" />
                <span class="attention">※必須入力</span>
            </td>
        </tr>
        <tr style="display:none;">
            <th>所属</th>
            <td>
                <!--{if $arrErr.department}--><span class="attention"><!--{$arrErr.department}--></span><!--{/if}-->
                <input type="text" name="department" size="30" class="box30" value="<!--{$arrForm.department|h}-->" maxlength="<!--{$smarty.const.STEXT_LEN}-->" style="<!--{$arrErr.department|sfGetErrorColor}-->" />
            </td>
        </tr>

```
vim /var/www/data/Smarty/templates/admin/system/index.tpl
```
            <tr>
                <th>権限</th>
                <!--th>名前</th-->
                <!--th>所属</th-->
                <th>稼働</th>
                <th>代理店名</th>
                <th>代理店コード</th>
                <th>区分</th>
                <th>編集</th>
                <th>削除</th>
                <th>移動</th>
            </tr>
            <!--{section name=data loop=$list_data}--><!--▼メンバー<!--{$smarty.section.data.iteration}-->-->
            <tr>
                <!--{assign var="auth" value=$list_data[data].authority}--><td><!--{$arrAUTHORITY[$auth]|h}--></td>
<!--{if false}-->
                <td><!--{$list_data[data].name|h}--></td>
                <td><!--{$list_data[data].department|h}--></td>
<!--{/if}-->
                <!--{assign var="work" value=$list_data[data].work}--><td><!--{$arrWORK[$work]|h}--></td>
                <td><!--{$list_data[data].agency_name|h}--></td>
                <td><!--{$list_data[data].agency_code|h}--></td>
                <!--{assign var="agency_product_category_id" value=$list_data[data].agency_product_category_id}--><td><!--{$arrAgencyCategory[$agency_product_category_id]|h}--></td>
```