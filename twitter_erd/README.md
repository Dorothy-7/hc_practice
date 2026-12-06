# twitter_erd
 
Twitter のデータモデリング課題です。
 
| ファイル | 内容 |
|---|---|
| `twitter.er` | ER図の元ファイル |
| `out.pdf` | erd で生成したER図（論理設計） |
| `README.md` | テーブル定義（物理設計）と、設計で判断したこと |
 
ER図は次のコマンドで生成しています。
 
```
docker run -i --platform linux/amd64 ghcr.io/burntsushi/erd:latest < twitter.er >| out.pdf
```
 
## 全体像
 
テーブルは8つで、役割ごとに4つのグループに分かれます。
 
| グループ | テーブル | 1行が表すもの |
|---|---|---|
| 主役 | users | ユーザー1人 |
| 主役 | tweets | ツイート1件 |
| 人とツイートをつなぐ | likes / retweets / bookmarks | 「誰が、どのツイートに」した記録1件 |
| 人と人をつなぐ | follows | 「誰が、誰を」フォローした記録1件 |
| 人と人をつなぐ | direct_messages | 「誰が、誰に」送ったメッセージ1通 |
| お知らせ | notifications | 誰かに届いた通知1件 |
 
## テーブル定義
 
### 表の見方
 
| 列 | 意味 |
|---|---|
| NULL | `NO` は空欄禁止、`YES` は空欄OK |
| PK | 主キー。行を特定する番号 |
| FK(テーブル名) | 外部キー。そのテーブルの `id` を指す |
| UNIQUE | 他の行と同じ値は登録できない |
 
全テーブル共通で、`id`（主キー）、`created_at`（作成日時）、`updated_at`（更新日時）を持ちます。
 
### users
 
| カラム | 型 | NULL | 制約 | 説明 |
|---|---|---|---|---|
| id | bigint | NO | PK | |
| email_encrypted | varchar(255) | YES | | メールアドレス（暗号化）。メール送信時に復号して使う |
| email_hashed | varchar(64) | YES | UNIQUE | メールアドレス（ハッシュ化）。検索と重複チェックに使う |
| password_hashed | varchar(255) | NO | | パスワード（ハッシュ化） |
| username | varchar(15) | NO | UNIQUE | @xxxxx の部分 |
| phone_number_encrypted | varchar(255) | YES | | 電話番号（暗号化） |
| phone_number_hashed | varchar(64) | YES | UNIQUE | 電話番号（ハッシュ化）。検索と重複チェックに使う |
| display_name | varchar(50) | YES | | 名前（表示名） |
| profile | varchar(160) | YES | | 自己紹介 |
| location | varchar(30) | YES | | 場所 |
| website | varchar(100) | YES | | ウェブサイトの URL |
| birthday_encrypted | varchar(255) | YES | | 生年月日（暗号化） |
| profile_image_url | varchar(255) | YES | | プロフィール画像の保存先 URL |
| avatar_image_url | varchar(255) | YES | | アバター画像の保存先 URL |
| created_at | datetime | NO | | |
| updated_at | datetime | NO | | |
 
### tweets
 
| カラム | 型 | NULL | 制約 | 説明 |
|---|---|---|---|---|
| id | bigint | NO | PK | |
| user_id | bigint | NO | FK(users) | 投稿したユーザー |
| content | varchar(140) | NO | | 本文（140文字まで） |
| created_at | datetime | NO | | |
| updated_at | datetime | NO | | |
 
インデックス: `user_id`
 
### likes / retweets / bookmarks
 
3テーブルとも同じ構造です。
 
| カラム | 型 | NULL | 制約 | 説明 |
|---|---|---|---|---|
| id | bigint | NO | PK | |
| user_id | bigint | NO | FK(users) | 操作したユーザー |
| tweet_id | bigint | NO | FK(tweets) | 対象のツイート |
| created_at | datetime | NO | | |
| updated_at | datetime | NO | | |
 
- 複合 UNIQUE: `(user_id, tweet_id)`
- インデックス: `tweet_id`
 
### follows
 
| カラム | 型 | NULL | 制約 | 説明 |
|---|---|---|---|---|
| id | bigint | NO | PK | |
| follower_id | bigint | NO | FK(users) | フォローする側 |
| followed_id | bigint | NO | FK(users) | フォローされる側 |
| created_at | datetime | NO | | |
| updated_at | datetime | NO | | |
 
- 複合 UNIQUE: `(follower_id, followed_id)`
- インデックス: `followed_id`
 
### direct_messages
 
| カラム | 型 | NULL | 制約 | 説明 |
|---|---|---|---|---|
| id | bigint | NO | PK | |
| sender_id | bigint | NO | FK(users) | 送信者 |
| receiver_id | bigint | NO | FK(users) | 受信者 |
| content_encrypted | text | NO | | 本文（暗号化） |
| created_at | datetime | NO | | |
| updated_at | datetime | NO | | |
 
インデックス: `(sender_id, receiver_id)`、`receiver_id`
 
### notifications
 
| カラム | 型 | NULL | 制約 | 説明 |
|---|---|---|---|---|
| id | bigint | NO | PK | |
| receiver_id | bigint | NO | FK(users) | 通知を受け取るユーザー |
| actor_id | bigint | NO | FK(users) | いいね・フォローをしたユーザー |
| notification_type | varchar(20) | NO | | 通知の種類。`like` または `follow` |
| tweet_id | bigint | YES | FK(tweets) | いいねされたツイート。フォロー通知では NULL |
| created_at | datetime | NO | | |
| updated_at | datetime | NO | | |
 
インデックス: `receiver_id`
 
## 設計で判断したこと
 
迷ったところと、そう決めた理由を5つのテーマでまとめます。
 
### 1. テーブルをどう分けたか
 
「その情報は、1人につきいくつあるか」で分けました。
 
| 情報 | 1人にいくつ？ | 置き場所 |
|---|---|---|
| ユーザー名、自己紹介、画像など | 1つだけ | users の列 |
| ツイート | いくつも | 別テーブル（tweets） |
| いいね、フォロー、DM、通知 | いくつも | それぞれ別テーブル |
 
- **users と profiles に分けなかった**：プロフィール項目は1人に1つずつで、表示のたびに一緒に使うためです。
- **多対多は中間テーブルにした**：いいねは「1人がたくさんのツイートに」「1つのツイートがたくさんの人から」と両方がたくさんになるので、間に likes を置きました。リツイート、ブックマーク、フォローも同じ形です。
- **DM にルーム（会話）テーブルは作らなかった**：仕様が1対1の送信だけなので、送信者と受信者を直接持たせました。
 
### 2. 空欄（NULL）をどう決めたか
 
「行ができた瞬間に、その値が入っているか」で決めました。
 
| カラム | 行ができた瞬間 | 設定 |
|---|---|---|
| username | 入っている（登録時に決まる） | NOT NULL |
| password_hashed | 入っている | NOT NULL |
| 自己紹介、場所、画像など | 入っていない（後から登録する） | NULL |
| email / phone_number | どちらか一方だけ入っている | 両方 NULL |
| notifications.tweet_id | フォロー通知では入らない | NULL |
 
- **username を NOT NULL にした**：@xxxxx はユーザーを見分けるのに使うので、空のユーザーを作れないようにしました。「後から本人が変えられる」ことと「空欄の時期がある」ことは別だと考えています。
- **email と phone_number を両方 NULL にした**：メールアドレスか電話番号のどちらかで登録できる想定のためです。「どちらか一方は必須」のチェックはアプリ側で行います。
- **notifications.tweet_id を NULL にした**：フォローの通知には対象のツイートがないためです。NOT NULL だと、フォローの通知を登録できなくなります。
 
### 3. 重複をどう防いだか
 
| 防ぎたいこと | 設定 |
|---|---|
| 同じ username の人が2人いる | `username` に UNIQUE |
| 同じメールアドレス、電話番号で2回登録する | `email_hashed`、`phone_number_hashed` に UNIQUE |
| 同じ人が同じツイートに2回いいねする | `(user_id, tweet_id)` の組み合わせに UNIQUE |
| 同じ人が同じ相手を2回フォローする | `(follower_id, followed_id)` の組み合わせに UNIQUE |
 
いいねとフォローは、2つの列の組み合わせで指定しています。`user_id` だけに UNIQUE を付けると、「1人につき1回しかいいねできない」という意味になってしまうためです。
 
### 4. 個人情報をどう守ったか
 
DB の中身が流出しても読まれないよう、個人情報（PII）は平文で保存していません。
 
| 方式 | 元に戻せるか | 使った列 |
|---|---|---|
| 暗号化 | 鍵があれば戻せる | メールアドレス、電話番号、生年月日、DM の本文 |
| ハッシュ化 | 戻せない | パスワード、メールアドレスと電話番号の検索用 |
 
- **メールアドレスと電話番号は2列ずつ持つ**：暗号化した値は、同じ入力でも毎回違う文字列になるので、検索や重複チェックに使えません。そこで、同じ入力なら必ず同じ結果になるハッシュ化の列を別に持ちました。`_encrypted` が「送るための値」、`_hashed` が「探すための値」です。
- **パスワードはハッシュ化だけ**：入力が合っているか確認できればよく、元の値を知る必要がないためです。
- **生年月日は date ではなく varchar**：暗号化すると日付ではなく文字列になるためです。DB での検索や並べ替えはできなくなりますが、使う場面が少ないので安全性を優先しました。
 
### 5. 型と文字数をどう決めたか
 
| 決めたこと | 理由 |
|---|---|
| varchar に上限を付けた | アプリ側のチェックに加えて、DB 側でも長すぎるデータを防ぐため |
| ツイートは `varchar(140)`、DM は `text` | 140文字の制限があるのはツイートだけのため |
| 画像は URL を保存する | 画像本体は別の場所に置き、DB を重くしないため |
| 外部キーは `bigint` | 指している先の `id` と同じ型にそろえるため |
 
### 規約に合わせたところ
 
いいね、リツイート、ブックマーク、フォローは、追加と削除しか起きないテーブルです。書き換えが起きないので `updated_at` は実質不要ですが、課題の規約（全テーブルに `created_at` と `updated_at` を追加する）に合わせて、全テーブルに付けています