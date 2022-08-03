## 概要
BigQueryについて、またはBigQueryに付随する情報をこのwikiにてまとめる。

## BigQueryからGCSのインポートサイズ
BigQueryからGCSのインポート時のMAXサイズは1GB
1GBを超える場合は、オブジェクトが分割される

## GCS オブジェクトのMAXサイズ
GCSの1つのオブジェクトのMAXサイズが1つのオブジェクトの最大サイズは 5 TiB(テビバイト)
https://cloud.google.com/storage/quotas?hl=ja#objects

## BigQueryテーブルへの読み込み

* テーブルあたりの最大列数:	10,000 列
* CSVの最大セルサイズ: 100 MB
* CSVの行の最大サイズ: 100 MB
* JSONの行の最大サイズ100 MB
* CSV&JSONの最大ファイルサイズ (圧縮): 4GB
* CSV&JSONの最大ファイルサイズ (非圧縮): 5TB 

他の項目の上限については以下を参照

https://cloud.google.com/bigquery/quotas?hl=ja#load_jobs




