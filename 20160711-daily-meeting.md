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
  - title varchar(255)
  - content_id int
  - created_at timestamp
* history
  - content_id int
  - article_id int
  - content longtext
  - created_at timestamp
* user
  - id varchar
  - password_digest varchar(64) 
    - sha256

## これからすること
* view をなんとかする
* ページ関係を終わらせる