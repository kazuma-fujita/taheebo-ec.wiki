* 商品情報(dtb_products)に代理店商品区分追加
```
ALTER TABLE dtb_products ADD agency_product_category_id smallint(6);
```
* 発送情報(dtb_order)に代理店コード追加
```
ALTER TABLE dtb_order ADD agency_code text;
```
* 一時的発送情報(dtb_order_temp)に代理店コード追加
```
ALTER TABLE dtb_order_temp ADD agency_code text;
```
* 会員情報(dtb_customer)に代理店コード追加
```
ALTER TABLE dtb_customer ADD agency_code text;
```
* その他のお届け先(dtb_other_deliv)に代理店コード追加
```
ALTER TABLE dtb_other_deliv ADD agency_code text;
```
* レビュー情報(dtb_review)に代理店コード追加
```
ALTER TABLE dtb_review ADD agency_code text;
```

* mtb_agency_product_categoryマスターデータ作成
```
CREATE TABLE mtb_agency_product_category (id smallint(6) not null primary key DEFAULT 0,name text,rank smallint(6) not null DEFAULT 0);
```
* dtb_memberに代理店各種項目追加
```
ALTER TABLE dtb_member ADD agency_name text;
ALTER TABLE dtb_member ADD agency_name_kana text;
ALTER TABLE dtb_member ADD zip01 text;
ALTER TABLE dtb_member ADD zip02 text;
ALTER TABLE dtb_member ADD zipcode text;
ALTER TABLE dtb_member ADD pref smallint(6);
ALTER TABLE dtb_member ADD addr01 text;
ALTER TABLE dtb_member ADD addr02 text;
ALTER TABLE dtb_member ADD email text;
ALTER TABLE dtb_member ADD tel01 text;
ALTER TABLE dtb_member ADD tel02 text;
ALTER TABLE dtb_member ADD tel03 text;
ALTER TABLE dtb_member ADD agency_product_category_id smallint(6);
ALTER TABLE dtb_member ADD agency_code text;
```
* 注文テーブルに伝票番号カラム追加
```
ALTER TABLE dtb_order ADD COLUMN deliv_number text;
```

```
alter table テーブル名 modify カラム名　データ型;

ALTER TABLE dtb_member modify agency_product_category_id text;
ALTER TABLE dtb_products modify agency_product_category_id text;
```