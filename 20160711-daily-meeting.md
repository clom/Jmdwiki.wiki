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
  - field
    - id int
    - title varchar(255)
    - content_id int
    - created_at timestamp
  - method
    - boolean save()
    - String getTitle()
    - int getContentId()
* history
  - field
    - content_id int
    - article_id int
    - content longtext
    - created_at timestamp
  - method
    - int save(int article_id, String content)
      - return content_id
    - String getContent(int content_id)
* user
  - id varchar(256)
  - password_digest varchar(64) 
    - sha256
* register
  - method
    - boolean createAccount()
    - boolean deleteAccount()
    - boolean modifyAccount()
## これからすること
* view をなんとかする
* ページ関係を終わらせる