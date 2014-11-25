* 以下参考にするといいかも
 - http://ec-cube.nakweb.com/blog/844.html
 - 以下queryを流す 
```
mysql> insert into dtb_bloc values(10,33,'product_list','product_list.tpl','product_list',now(),now(),'frontparts/bloc/product_list.php',0,null);
```
* データ取得ロジック実装
 - vim /var/www/data/class/pages/frontparts/bloc/LC_Page_FrontParts_Bloc_Product_List.php
```
```

* 表側テンプレ編集
 - vim /var/www/data/Smarty/templates/bootcube/frontparts/bloc/product_list.tpl
```
```


* 以下は失敗
 - 商品一覧取得部分を改変
 - vim /var/www/data/class/pages/frontparts/bloc/LC_Page_FrontParts_Bloc_Product_List.php
```
    /**
     * Page のプロセス.
     *
     * @return void
     */
    function process() {
        if (defined("MOBILE_SITE") && MOBILE_SITE) {
            $objView = new SC_MobileView();
        } else {
            $objView = new SC_SiteView();
        }

        require_once CLASS_REALDIR . 'SC_Product.php';
        require_once CLASS_REALDIR . 'pages/products/LC_Page_Products_List.php';
        $objProduct = new SC_Product();
        $productList = new LC_Page_Products_List();
        $productList->orderby = 'date';
        // add
        $this->arrProducts  = $productList->lfGetProductsList($arrSearchCondition, 100, 0, $objProduct);

        //$objQuery = new SC_Query_Ex();
        //$objProduct = new SC_Product_Ex();

        //$objQuery->setLimitOffset(10);
        //$objQuery->setOrder("update_date desc");
        //$this->arrProducts = $objProduct->lists($objQuery);

        $objView->assignobj($this);
        $objView->display($this->tpl_mainpage);
    }
```
 - デザイン管理＞PC＞ブロック設定 ブロック名 商品一覧 ファイル名 product_list
```
<!--{strip}-->
<div class="block_outer clearfix">

    <!--▼ページナビ(本文)-->
    <!--{foreach from=$arrProducts item=arrProduct name=arrProducts}-->

        <!--{assign var=id value=$arrProduct.product_id}-->
        <!--{assign var=arrErr value=$arrProduct.arrErr}-->
        <!--▼商品-->
        <form class="form-inline" name="product_form<!--{$id|h}-->" action="?" onsubmit="return false;">
            <input type="hidden" name="<!--{$smarty.const.TRANSACTION_ID_NAME}-->" value="<!--{$transactionid}-->" />
            <input type="hidden" name="product_id" value="<!--{$id|h}-->" />
            <input type="hidden" name="product_class_id" id="product_class_id<!--{$id|h}-->" value="<!--{$tpl_product_class_id[$id]}-->" />


            <div class="list_area">
            <div class="row">
                <a name="product<!--{$id|h}-->"></a>

                <div class="listphoto col-xs-12 col-sm-3">
                    <!--★画像★-->
                    <a href="<!--{$smarty.const.P_DETAIL_URLPATH}--><!--{$arrProduct.product_id|u}-->">
                        <img src="<!--{$smarty.const.IMAGE_SAVE_URLPATH}--><!--{$arrProduct.main_large_image|sfNoImageMainList|h}-->" alt="<!--{$arrProduct.name|h}-->" class="picture" /></a>
                </div>

                <div class="listrightbloc col-xs-12 col-sm-9">
                    <!--▼商品ステータス-->
                    <!--{if count($productStatus[$id]) > 0}-->
                        <ul class="status_icon list-inline">
                            <!--{foreach from=$productStatus[$id] item=status}-->
                                <li>
                                    <img src="<!--{$TPL_URLPATH}--><!--{$arrSTATUS_IMAGE[$status]}-->" width="60" height="17" alt="<!--{$arrSTATUS[$status]}-->"/>
                                </li>
                            <!--{/foreach}-->
                        </ul>
                    <!--{/if}-->
                    <!--▲商品ステータス-->

                    <!--★商品名★-->
                    <h3 class="title">
                        <a href="<!--{$smarty.const.P_DETAIL_URLPATH}--><!--{$arrProduct.product_id|u}-->"><!--{$arrProduct.name|h}--></a>
                    </h3>

                    <div class="detail_area">
                        <!--★価格★-->
                        <div class="pricebox sale_price">
                            <!--{$smarty.const.SALE_PRICE_TITLE}-->(税込)：
                            <span class="price">
                                <span id="price02_default_<!--{$id}-->"><!--{strip}-->
                                    <!--{if $arrProduct.price02_min_inctax == $arrProduct.price02_max_inctax}-->
                                        <!--{$arrProduct.price02_min_inctax|number_format}-->
                                    <!--{else}-->
                                        <!--{$arrProduct.price02_min_inctax|number_format}-->～<!--{$arrProduct.price02_max_inctax|number_format}-->
                                    <!--{/if}-->
                                </span><span id="price02_dynamic_<!--{$id}-->"></span><!--{/strip}-->
                                円</span>
                        </div>

                        <!--★コメント★-->
                        <div class="listcomment"><!--{$arrProduct.main_list_comment|h|nl2br}--></div>

                        <!--★商品詳細を見る★-->
                        <div class="detail_btn">
                            <!--{assign var=name value="detail`$id`"}-->
                            <a href="<!--{$smarty.const.P_DETAIL_URLPATH}--><!--{$arrProduct.product_id|u}-->" class="btn btn-default btn-sm">商品詳細を見る</a>
                        </div>
                    </div>

                    <!--▼買い物かご-->
                    <div class="cart_area">
                        <!--{if $tpl_stock_find[$id]}-->
                            <!--{if $tpl_classcat_find1[$id]}-->
                                <div class="classlist">
                                        <!--▼規格1-->
                                    <ul class="size01 list-inline">
                                            <li><!--{$tpl_class_name1[$id]|h}-->：</li>
                                            <li>
                                                <select name="classcategory_id1" style="<!--{$arrErr.classcategory_id1|sfGetErrorColor}-->">
                                                    <!--{html_options options=$arrClassCat1[$id] selected=$arrProduct.classcategory_id1}-->
                                                </select>
                                                <!--{if $arrErr.classcategory_id1 != ""}-->
                                                    <p class="attention">※ <!--{$tpl_class_name1[$id]}-->を入力して下さい。</p>
                                                <!--{/if}-->
                                            </li>
                                    </ul>
                                    <!--▲規格1-->
                                    <!--{if $tpl_classcat_find2[$id]}-->
                                            <!--▼規格2-->
                                        <ul class="size02 list-inline">
                                            <li><!--{$tpl_class_name2[$id]|h}-->：</li>
                                            <li>
                                                <select name="classcategory_id2" style="<!--{$arrErr.classcategory_id2|sfGetErrorColor}-->">
                                                </select>
                                                <!--{if $arrErr.classcategory_id2 != ""}-->
                                                    <p class="attention">※ <!--{$tpl_class_name2[$id]}-->を入力して下さい。</p>
                                                <!--{/if}-->
                                            </li>
                                        </ul>
                                        <!--▲規格2-->
                                    <!--{/if}-->
                                </div>
                            <!--{/if}-->
                            <div class="cartin">
                                <div class="quantity">
                                    数量：<input type="text" name="quantity" class="box form-control" value="<!--{$arrProduct.quantity|default:1|h}-->" maxlength="<!--{$smarty.const.INT_LEN}-->" style="<!--{$arrErr.quantity|sfGetErrorColor}-->" />
                                    <!--{if $arrErr.quantity != ""}-->
                                        <br /><span class="attention"><!--{$arrErr.quantity}--></span>
                                    <!--{/if}-->
                                </div>
                                <div class="cartin_btn">
                                    <!--★カゴに入れる★-->
                                    <div id="cartbtn_default_<!--{$id}-->">
                                        <input type="submit" value="カートに入れる" id="cart<!--{$id}-->" onclick="fnInCart(this.form); return false;" class="btn btn-default" />
                                    </div>
                                </div>
                            </div>

                            <div class="attention" id="cartbtn_dynamic_<!--{$id}-->"></div>
                        <!--{else}-->
                            <!--div class="cartbtn attention">申し訳ございませんが、只今品切れ中です。</div-->
                        <!--{/if}-->
                    </div>
                    <!--▲買い物かご-->

                </div>
                <!-- /listrightbloc -->
            </div><!-- row -->
            </div>
            <!-- /list_area -->
        </form>
        <!--▲商品-->
    <!--{/foreach}-->
</div>
<!--{/strip}-->
```






* ビジネスロジック実装部分
 - cp /var/www/data/class/pages/frontparts/bloc/LC_Page_FrontParts_Bloc_BcRanking.php /var/www/data/class/pages/frontparts/bloc/LC_Page_FrontParts_Bloc_BcList.php
```
```
* cp /var/www/html/frontparts/bloc/bc_ranking.php /var/www/html/frontparts/bloc/bc_list.php
```
require_once realpath(dirname(__FILE__)) . '/../../require.php';
require_once CLASS_EX_REALDIR . 'page/frontparts/bloc/LC_Page_FrontParts_Bloc_BcList.php';

$objPage = new LC_Page_FrontParts_BLoc_BcRanking();
$objPage->blocItems = $params['items'];
$objPage->init();
$objPage->process();
```
* cp /var/www/data/class_extends/page_extends/frontparts/bloc/LC_Page_FrontParts_Bloc_BcRanking_Ex.php /var/www/data/class_extends/page_extends/frontparts/bloc/LC_Page_FrontParts_Bloc_BcList_Ex.php
```
require_once CLASS_REALDIR . 'pages/frontparts/bloc/LC_Page_FrontParts_Bloc_BcList.php';

class LC_Page_FrontParts_Bloc_BcList_Ex extends LC_Page_FrontParts_Bloc_BcList
{
    /**
     * Page を初期化する.
     *
     * @return void
     */
    function init()
    {
        parent::init();
    }

    /**
     * Page のプロセス.
     *
     * @return void
     */
    function process()
    {
        parent::process();
    }
}
```
* ブロックの登録
 - 管理画面->デザイン管理->ブロック設定画面でコピーしたコードをペーストし、ブロック名などを入力
 - ブロック名 :bc_リスト
 - ファイル名 :bc_list
```
<!--{strip}-->
<!--{if count($arrBestProducts) > 0}-->
<div class="clearfix"></div>
<div class="block_outer">
	<div id="bc_ranking">
		<h4 class="title">セールスランキング</h4>
		<div class="content_panel co-xs-12">
			<div class="row">

			<!--{*
				ランキングの取得数はデフォルトで10位まで取得、変更するには以下の場所から設定する
				class/pages/frontparts/LC-xxx-BcRanking.php/lfGetRanking()
			*}-->
			<!--{foreach from=$arrBestProducts8 item=arrProduct name="bestseller"}-->
				<div class="item_panel col-xs-6 col-sm-3">

					<div class="item_image">
						<a href="<!--{$smarty.const.P_DETAIL_URLPATH}--><!--{$arrProduct.product_id|u}-->">
							<img src="<!--{$smarty.const.IMAGE_SAVE_URLPATH}--><!--{$arrProduct.main_list_image|sfNoImageMainList|h}-->" alt="<!--{$arrProduct.name|h}-->" />
						</a>
					</div>

					<div class="item_meta">
						<p class="title">
							<!--{* ループインデックスで順位表示 *}-->
							<span class="rank_num num-<!--{$smarty.foreach.bestseller.iteration}-->">
									<!--{$smarty.foreach.bestseller.iteration}-->位.
							</span>
							<a href="<!--{$smarty.const.P_DETAIL_URLPATH}--><!--{$arrProduct.product_id|u}-->">
								<!--{$arrProduct.name|h}-->
							</a>
						</p>
						
						<!--{*
							メーカー名の表示
						*}-->
						<!--{foreach from=$arrMakerList item=arrMaker key="key" name="maker_list"}-->
							<!--{if $arrMaker.product_id == $arrProduct.product_id}-->
								<p class="maker"><!--{$arrMaker.neme}--></p>
							<!--{/if}-->
						<!--{/foreach}-->

						<!--{*
							レビュー数の表示
							$arrReviewListの値を検索し、現在のproduct_idと同じなら、そのidのおすすめ度を出力
						*}-->
						<!--{foreach from=$arrReviewList item=arrReview key="key" name="review_list"}-->
							<!--{if $arrReview.product_id == $arrProduct.product_id}-->
								<p class="review">
									<!--{if $arrReview.recommend_level==5}-->
										<i class="fa fa-star"></i><i class="fa fa-star"></i><i class="fa fa-star"></i><i class="fa fa-star"></i><i class="fa fa-star"></i>
									<!--{elseif $arrReview.recommend_level==4}-->
										<i class="fa fa-star"></i><i class="fa fa-star"></i><i class="fa fa-star"></i><i class="fa fa-star"></i><i class="fa fa-star-o"></i>
									<!--{elseif $arrReview.recommend_level==3}-->
										<i class="fa fa-star"></i><i class="fa fa-star"></i><i class="fa fa-star"></i><i class="fa fa-star-o"></i><i class="fa fa-star-o"></i>
									<!--{elseif $arrReview.recommend_level==2}-->
										<i class="fa fa-star"></i><i class="fa fa-star"></i><i class="fa fa-star-o"></i><i class="fa fa-star-o"></i><i class="fa fa-star-o"></i>
									<!--{elseif $arrReview.recommend_level==1}-->
										<i class="fa fa-star"></i><i class="fa fa-star-o"></i><i class="fa fa-star-o"></i><i class="fa fa-star-o"></i><i class="fa fa-star-o"></i>
									<!--{else}-->
										<i class="fa fa-star-o"></i><i class="fa fa-star-o"></i><i class="fa fa-star-o"></i><i class="fa fa-star-o"></i><i class="fa fa-star-o"></i>
									<!--{/if}-->
									<span class="count"> (<!--{$arrReview.recommend_count}-->)</span>
								</p>
							<!--{/if}-->
						<!--{/foreach}-->

						<p class="sale_price">
							<span class="price">
								<!--{$arrProduct.price02_min_inctax|number_format}--> 円
							</span>
						</p>
					</div>
				</div>
			<!--{/foreach}-->
			</div>
		</div>
	</div>
</div>
<!--{/if}-->
<!--{/strip}-->
```
* データベースでphp_pathを登録
```
update dtb_bloc set php_path='frontparts/bloc/bc_list.php' where bloc_id=31;

mysql> update dtb_bloc set php_path='frontparts/bloc/bc_list.php' where bloc_id=31;
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

|      31 | bc_リスト                         | frontparts/bloc/bc_list.php         |

```