* vim /var/www/data/class/pages/admin/products/LC_Page_Admin_Products_Product.php
```
        $this->arrAgencyCategory = $masterData->getMasterData('mtb_agency_product_category');
----------------------------------------
        $objFormParam->addParam('区分', 'agency_product_category_id', INT_LEN, 'n', array('EXIST_CHECK', 'NUM_CHECK', 'MAX_LENGTH_CHECK'));
----------------------------------------
$sqlval['agency_product_category_id'] = $arrList['agency_product_category_id'];
▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎
 $sqlVal['agency_product_category_id'] = implode(",", $arrList['agency_product_category_id']);
----------------------------------------
            case 'edit':
                // パラメーター初期化, 取得
                $this->lfInitFormParam($objFormParam, $_POST);
                $arrForm = $objFormParam->getHashArray();
                // L140 add
               $ids = explode(',', $arrForm['agency_product_category_id']);
                $arrForm['agency_product_category_ids'] = $ids;
                $agency_product_category = '';
                foreach ( $ids as $id ) {
                    $agency_product_category .= $this->arrAgencyCategory[$id] . ' ';
                }
                $array['agency_product_category'] = $agency_product_category;
                $arrForm[$key] = $array;
```
* vim /var/www/data/Smarty/templates/admin/products/product.tpl
```
        <tr>
            <th>区分<span class="attention"> *</span></th>
            <td>
                <!--{html_radios name="agency_product_category_id" options=$arrAgencyCategory selected=$arrForm.agency_product_category_id separator='&nbsp;&nbsp;'}-->
▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎
<!--{html_checkboxes name="agency_product_category_id" options=$arrAgencyCategory selected=$arrForm.agency_product_category_ids separator='&nbsp;&nbsp;'}-->
            </td>
        </tr>
```
* vim /var/www/data/Smarty/templates/admin/products/confirm.tpl
```
            <tr>
                <th>区分</th>
                <td>
                    <!--{$arrAgencyCategory[$arrForm.agency_product_category_id]}-->
▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎▶︎
                    <!--{$arrAgencyCategory[$arrForm.agency_product_category]}-->
                </td>
            </tr>
```


* vim /var/www/data/class/pages/admin/products/LC_Page_Admin_Products.php
```
       $this->arrAgencyCategory = $masterData->getMasterData('mtb_agency_product_category');
-----------------------------------
        $objFormParam->addParam('区分', 'search_agency_product_category_id', INT_LEN, 'n', array('NUM_CHECK', 'MAX_LENGTH_CHECK'));
-----------------------------------
            // 代理店商品区分
            case 'search_agency_product_category_id':
                $where .= ' AND agency_product_category_id = ?';
                $arrValues[] = sprintf('%d', $objFormParam->getValue($key));
                break;
------------------------------------
        // 読み込む列とテーブルの指定
        $col = 'product_id, name, main_list_image, status, product_code_min, product_code_max, price02_min, price02_max, stock_min, stock_max, stock_unlimited_min, stock_unlimited_max, update_date, agency_product_category_id';
        //$col = 'product_id, name, main_list_image, status, product_code_min, product_code_max, price02_min, price02_max, stock_min, stock_max, stock_unlimited_min, stock_unlimited_max, update_date';
```
* vim /var/www/class/Smarty/templates/admin/products/index.tpl
```
            <tr>
                <th>区分</th>
                <td>
                    <!--{assign var=key value="search_agency_product_category_id"}-->
                    <span class="attention"><!--{$arrErr[$key]|h}--></span>
                    <!--{html_radio name="$key" options=$arrAgencyCategory selected=$arrForm[$key].value}-->
                </td>
            </tr>
----------------------------
                        <th rowspan="2">区分</th>
----------------------------
                            <!--{assign var=key value=$arrProducts[cnt].agency_product_category_id}-->
                            <td class="menu" rowspan="2"><!--{$arrAgencyCategory[$key]}--></td>
```
* vim /var/www/data/class/SC_Product.php L681
```
,dtb_products.agency_product_category_id
```