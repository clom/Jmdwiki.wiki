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
    - int articleId
    - int contentId
    - String title
      - タイトル
    - String content
      - 本文
    - Timestamp timestamp
  - method
    - Article(int articleId)
      - idをもとにデーターベースから現在のデータを
    - Article(int articleId, int contentId)
      - id,contentIdをもとにそのバージョンのデータを
    - String getTitle()
    - String getContent()
    - int getArticleId()
* History
  - field
    - List\<Article\> articles
  - method
    - History(int articleId)
      - articleIdより全バージョンのarticleを作成
    - List\<String\> getDiff(?)
      - 差分表示
* User
  - field
    - String id
    - String password_digest
  - method
    - User(String id, String password)
    - String getId()
    - String getPassword()

## Controller
* AccountController
  - method
    - boolean createAccount(User user)?
      - view の form からUserインスタンスを生成しデータベースへ
    - boolean deleteAccount(User user)?
    - boolean modifyAccount(User user, String newPassword)?

* SignInController
  - method
    - boolean authenticate()
      - ログインのとこ

* WriterController
  - field
    - History history;
  - method
    - createPage()
      - view よりArticleインスタンスを生成しデータベースへ
    - modifyPage()
    - revertPage()
      - historyとか使って過去ページをば
    - deletePage()
    - getLatestArticle()
      - 最新Articleを取得

## これからすること
* view をなんとかする
* ページ関係を終わらせる