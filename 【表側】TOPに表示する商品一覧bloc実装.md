* 以下参考にするといいかも
 - http://ec-cube.nakweb.com/blog/844.html
 - 以下queryを流す 
```
mysql> insert into dtb_bloc values(10,33,'product_list','product_list.tpl','product_list',now(),now(),'frontparts/bloc/product_list.php',0,null);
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