## やったこと
* view 系以外は全部

## 困っている事
* model を作りたい
* Route ファイルを作成したい
  - Controller の作成
  - View もある程度つくる
* Play わかんない

## DB Table
* article
  - id int
  - title varchar(255)
  - content_id int
* history
  - content_id int
  - article_id int
  - title varchar(255)
  - content longtext
  - created_at timestamp
* user
  - id varchar(256)
  - password_digest varchar(64) 
    - sha256

## model
* Article
  - field
    - int id
    - String title
    - String content
  - method
    - Article(int id)
    - String getTitle()
    - String getContent()
    - int getArticleId()
* History
  - field
    - List<Article> articles
  - method
    - History(int articleId)
    - List<String> getDiff()
* User
  - String id
  - String password_digest

## Controller
* RegisterController
  - method
    - boolean createAccount(String userId, String password)
    - boolean deleteAccount(String userId, String password)
    - boolean modifyAccount(String userId, String oldPassword, String newPassword)
* WriterController
  - field
    - History history;
  - method
    - createPage()
    - modifyPage()
    - deletePage()
    - getLatestArticle()

## これからすること
* view をなんとかする
* ページ関係を終わらせる