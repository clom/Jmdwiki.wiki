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
  - id int
  - name varchar(256)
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
    - Article()
    - Article(int articleId)
      - idをもとにデーターベースから現在のデータを取得
    - Article(int articleId, int contentId)
      - id,contentIdをもとにそのバージョンのデータを取得
    - String getTitle()
    - String getContent()
    - int getArticleId()
    - void setTitle(String title)
    - void setContent(String content)
* History
  - field
    - List\<Article\> articleList
  - method
    - History(){何もしない}
    - History(int articleId)
      - articleIdより全バージョンのarticleを作成
    - List\<String\> getDiffList(?)
      - 差分表示
* User
  - field
    - int id
    - String name
    - String passwordDigest
  - method
    - User()
    - User(String name, String passwordDigest)
    - String getName()
    - String getPasswordDigest()
    - void setName()
    - void setPasswordDigest()

## Controller
* UserController
  - method
    - new
      - 新規作成画面
    - create
      - ユーザ作成
    - edit
      - 変更画面
    - update
      - 変更の更新
    - destroy
      - ユーザ削除

* LoginController
  - method
    - boolean login()

* LogoutController
  - method
    - boolean Logout()

* ArticleController
  - method
    - index()
      - 一覧
    - show()
      - 各ページ
    - edit()
    - new()
    - update()
    - destroy()
    - create()
    - revert()
      - 過去のバージョンへ変更

## URL
* /user/ POST 新規作成 create
* /user/new/ GET 新規作成画面
* /user/id DELETE 削除 destroy
* /user/id PUT 更新 update
* /user/id/edit GET 編集画面 edit
* /login GET ログイン画面
* /login POST ログイン処理
* /logout POST ログアウト処理
* /article/ GET 一覧 index
* /article/ POST 新規作成 create
* /article/new/ GET 新規作成画面
* /article/id GET 詳細 show
* /article/id DELETE 削除 destroy
* /article/id PUT 更新 update
* /article/id/edit GET 編集画面 edit

## これからすること
* view をなんとかする
* ページ関係を終わらせる

2時間