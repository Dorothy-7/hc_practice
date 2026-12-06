# twitter_erd
 
Twitter のデータモデリング課題です。
 
- ER図（論理設計）: `twitter.er` / `out.pdf`
- テーブル定義（物理設計）: この README
## ER図の作成方法
 
```
docker run -i ghcr.io/burntsushi/erd:latest < twitter.er >| out.pdf
```
 
## テーブル一覧
 
| テーブル | 役割 |
|---|---|
| users | ユーザー |
| tweets | ツイート |
| likes | いいね（users と tweets の中間テーブル） |
| retweets | リツイート（users と tweets の中間テーブル） |
| bookmarks | ブックマーク（users と tweets の中間テーブル） |
| follows | フォロー（users と users の中間テーブル） |
| direct_messages | ダイレクトメッセージ |
| notifications | 通知（いいね・フォロー） |
 
## テーブル定義
 
全テーブル共通で、`id` は主キー（bigint、自動採番）、`created_at` と `updated_at` は `datetime, not null` です。
 
### users
 
| カラム | 型 | NULL | 制約 | 説明 |
|---|---|---|---|---|
| id | bigint | NO | PK | |
| email | varchar(255) | NO | UNIQUE | サインアップに使う |
| user_name | varchar(15) | YES | UNIQUE | 例: tomoya_yoshida（@ は保存しない） |
| phone_number | varchar(15) | YES | UNIQUE | 先頭の 0 を保持するため文字列 |
| display_name | varchar(50) | YES | | 名前（表示名） |
| profile | varchar(160) | YES | | 自己紹介 |
| location | varchar(30) | YES | | 場所 |
| website | varchar(255) | YES | | ウェブサイトの URL |
| birthday | date | YES | | 生年月日 |
| profile_image_url | varchar(255) | YES | | プロフィール画像の保存先 URL |
| avatar_image_url | varchar(255) | YES | | アバター画像の保存先 URL |
| created_at | datetime | NO | | |
| updated_at | datetime | NO | | |
 
email 以外はサインアップ後に登録するため、NULL を許可しています。
 
### tweets
 
| カラム | 型 | NULL | 制約 | 説明 |
|---|---|---|---|---|
| id | bigint | NO | PK | |
| user_id | bigint | NO | FK(users) | 投稿者 |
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
 
- 複合 UNIQUE: `(user_id, tweet_id)`（同じツイートへの二重登録を防ぐ）
- インデックス: `tweet_id`
### follows
 
| カラム | 型 | NULL | 制約 | 説明 |
|---|---|---|---|---|
| id | bigint | NO | PK | |
| follower_id | bigint | NO | FK(users) | フォローする側 |
| followed_id | bigint | NO | FK(users) | フォローされる側 |
| created_at | datetime | NO | | |
| updated_at | datetime | NO | | |
 
- 複合 UNIQUE: `(follower_id, followed_id)`（同じ相手への二重フォローを防ぐ）
- インデックス: `followed_id`
### direct_messages
 
| カラム | 型 | NULL | 制約 | 説明 |
|---|---|---|---|---|
| id | bigint | NO | PK | |
| sender_id | bigint | NO | FK(users) | 送信者 |
| receiver_id | bigint | NO | FK(users) | 受信者 |
| content | text | NO | | 本文（文字数制限なし） |
| created_at | datetime | NO | | |
| updated_at | datetime | NO | | |
 
インデックス: `(sender_id, receiver_id)`、`receiver_id`
 
### notifications
 
| カラム | 型 | NULL | 制約 | 説明 |
|---|---|---|---|---|
| id | bigint | NO | PK | |
| receiver_id | bigint | NO | FK(users) | 通知を受け取るユーザー |
| actor_id | bigint | NO | FK(users) | いいね・フォローをしたユーザー |
| action | varchar(20) | NO | | `like` または `follow` |
| tweet_id | bigint | YES | FK(tweets) | いいねされたツイート。フォロー通知では NULL |
| created_at | datetime | NO | | |
| updated_at | datetime | NO | | |
 
インデックス: `receiver_id`
 
## 設計で判断したこと
 
- **users を1つにまとめた**: メールもプロフィール項目も1人に1つの情報で、いつも一緒に使うため、users と profiles には分けませんでした。
    入力するタイミングの違いは NULL 許可で表現しています。
- **多対多は中間テーブルにした**: いいね、リツイート、ブックマークは「ユーザー × ツイート」、フォローは「ユーザー × ユーザー」の多対多なので、それぞれ中間テーブルにしました。
- **二重登録は複合 UNIQUE で防ぐ**: 同じ人が同じツイートに2回いいねできないよう、`(user_id, tweet_id)` の組み合わせを重複禁止にしました。
    片方だけに付けると「1人1回しかいいねできない」になるためです。
- **画像は URL を保存する**: 画像ファイル本体は別の場所に置き、DB には保存先の URL だけを持たせました。
- **電話番号は varchar**: 数値型だと先頭の 0 が消えるためです。
- **DM の本文は text**: 140文字の制限はツイートだけなので、DM は長文用の型にしました。
- **通知は1テーブルにまとめた**: `action` で種類（like / follow）を区別します。
- フォローの通知には対象のツイートがないため、`tweet_id` だけ NULL を許可しました。
- **DM は送信者と受信者を直接持つ**: 仕様が1対1の送信だけなので、ルーム（会話）テーブルは作っていません。