## やったこと
* view 系以外は全部

## 困っている事
* model を作りたい
* Route ファイルを作成したい
  - Controller の作成
  - View もある程度つくる
* Play わかんない

## model
* article
  - id int
  - title varchar
  - content_id int
  - created_at timestamp
* history
  - content_id int
  - article_id int
  - contents longtext
  - create_at timestamp
* user
  - id varchar
  - pass varchar sha256

## これからすること
* view をなんとかする
* ページ関係を終わらせる