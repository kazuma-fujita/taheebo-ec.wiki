* Myページ側のテンプレートを新規会員登録と同じくにする
 - vim /var/www/data/Smarty/templates/bootcube/mypage/change.tpl
 - form-inline、undercolumn_entryクラスを追加してmycontents_areaクラスのdivブロックを削除
 - frontparts/form_personal_input.tplのflgFields=0にして必要最低限の項目のみ登録変更させる
```
<div id="undercolumn">
    <div id="undercolumn_entry">

    <ol class="breadcrumb">
        <li><a href="<!--{$smarty.const.TOP_URL}-->">トップ</a></li>
        <li class="active"><!--{$tpl_title|h}--></li>
    </ol>

    <h2 class="cat_title"><!--{$tpl_title|h}--></h2>
    <!--{include file=$tpl_navi}-->

    <!--div id="mycontents_area"-->
        <h3 class="title"><!--{$tpl_subtitle|h}--></h3>
        <p>下記項目にご入力ください。「<span class="attention">※</span>」印は入力必須項目です。<br />
            入力後、一番下の「確認ページへ」ボタンをクリックしてください。</p>

        <!--form name="form1" id="form1" method="post" action="?"-->
        <form name="form1" id="form1" method="post" action="?" class="form-inline">
            <input type="hidden" name="<!--{$smarty.const.TRANSACTION_ID_NAME}-->" value="<!--{$transactionid}-->" />
            <input type="hidden" name="mode" value="confirm" />
            <input type="hidden" name="customer_id" value="<!--{$arrForm.customer_id.value|h}-->" />
            <table class="table table-bordered" summary="会員登録内容変更 ">
            <!--{include file="`$smarty.const.TEMPLATE_REALDIR`frontparts/form_personal_input.tpl" flgFields=0 emailMobile=false prefix=""}-->

```
 - vim /var/www/data/Smarty/templates/bootcube/mypage/change.tpl
```
            <table class="table table-bordered" summary="">
                <!--{include file="`$smarty.const.TEMPLATE_REALDIR`frontparts/form_personal_confirm.tpl" flgFields=3 emailMobile=true prefix=""}-->

→

                <!--{include file="`$smarty.const.TEMPLATE_REALDIR`frontparts/form_personal_confirm.tpl" flgFields=2 emailMobile=false prefix=""}-->
```


* 発送先登録も合わせる 
 /var/www/data/Smarty/templates/bootcube/mypage/delivery_addr.tpl
```
<div id="window_area" class="container">

  <div id="undercolumn_entry">

    <h2 class="cat_title"><!--{$tpl_title|h}--></h2>
    <p>下記項目にご入力ください。「<span class="attention">※</span>」印は入力必須項目です。<br />
        入力後、一番下の「登録する」ボタンをクリックしてください。</p>

    <form class="form-inline" name="form1" id="form1" method="post" action="?" onsubmit="return false;">
        <input type="hidden" name="<!--{$smarty.const.TRANSACTION_ID_NAME}-->" value="<!--{$transactionid}-->" />
        <input type="hidden" name="mode" value="edit" />
        <input type="hidden" name="other_deliv_id" value="<!--{$smarty.session.other_deliv_id|h}-->" />
        <input type="hidden" name="ParentPage" value="<!--{$ParentPage}-->" />

        <table class="table table-bordered" summary="お届け先登録">
            <!--{include file="`$smarty.const.TEMPLATE_REALDIR`frontparts/form_personal_input.tpl" flgFields=1 emailMobile=false prefix=""}-->
```
* /var/www/data/Smarty/templates/bootcube/mypage/delivery.tpl
```
            <!--{if $tpl_login}-->
                <p class="add_address">
<!--{if false}-->
                    <a href="<!--{$smarty.const.ROOT_URLPATH}-->mypage/delivery_addr.php" onclick="eccube.openWindow('./delivery_addr.php','delivadd','600','640',{menubar:'no'}); return false;" target="_blank" class="btn btn-default btn-sm">新しいお届け先を追加</a>
<!--{/if}-->
                    <a href="<!--{$smarty.const.ROOT_URLPATH}-->mypage/delivery_addr.php" onclick="eccube.openWindow('./delivery_addr.php','delivadd','770','640',{menubar:'no'}); return false;" target="_blank" class="btn btn-default btn-sm">新しいお届け先を追加</a>
                </p>
            <!--{/if}-->



----------------------------------------------------
                                <a href="./delivery_addr.php" onclick="eccube.openWindow('./delivery_addr.php?other_deliv_id=<!--{$arrOtherDeliv[cnt].other_deliv_id}-->','deliv_disp','770','640'); return false;">変更</a>

```
* 必須チェックでひっかかるのでflgFieldsが３以下はdisplay:none
 - /var/www/data/Smarty/templates/bootcube/frontparts/form_personal_input.tpl
```
        <tr <!--{if $flgFields < 3}-->style="display:none;"<!--{/if}-->>
            <th>メールアドレス<span class="attention">※</span></th>

        <tr <!--{if $flgFields < 3}-->style="display:none;"<!--{/if}-->>
            <th>性別<span class="attention">※</span></th>

        <tr <!--{if $flgFields < 3}-->style="display:none;"<!--{/if}-->>
            <th>生年月日<span class="attention">※</span></th>

            <tr <!--{if $flgFields < 2}-->style="display:none;"<!--{/if}-->>
                <th>希望するパスワード<span class="attention">※</span><br />

        <tr <!--{if $flgFields < 3}-->style="display:none;"<!--{/if}-->>
          <th>登録コード<span class="attention">※</span></th>
```
 - /var/www/data/Smarty/templates/bootcube/frontparts/form_personal_confirm.tpl
```
        <tr <!--{if $flgFields < 3}-->style="display:none;"<!--{/if}-->>
            <th>メールアドレス</th>

        <tr <!--{if $flgFields < 3}-->style="display:none;"<!--{/if}-->>
            <th>性別</th>

        <tr <!--{if $flgFields < 3}-->style="display:none;"<!--{/if}-->>
            <th>生年月日</th>

        <tr <!--{if $flgFields < 2}-->style="display:none;"<!--{/if}-->>
            <th>希望するパスワード</th>

        <tr <!--{if $flgFields < 3}-->style="display:none;"<!--{/if}-->>
            <th>登録コード</th>
```
* その他のお届け先(dtb_other_deliv)に代理店コード追加
```
ALTER TABLE dtb_other_deliv ADD agency_code text;
```
* 登録コードの必須チェックでひっかかるので外す
 - /var/www/data/class/helper/SC_Helper_Customer.php
```
        //$objFormParam->addParam('登録コード', $prefix . 'agency_code', 5, 'n', array('EXIST_CHECK', 'SPTAB_CHECK' ,'NUM_CHECK', 'NUM_COUNT_CHECK'));
        $objFormParam->addParam('登録コード', $prefix . 'agency_code', 5, 'n', array('SPTAB_CHECK' ,'NUM_CHECK', 'NUM_COUNT_CHECK'));
```