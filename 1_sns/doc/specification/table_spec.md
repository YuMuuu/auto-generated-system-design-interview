# RDB

## user テーブル

| column          | type         | nullable | UK   | FK   | comment      ｜
| ----            | ----         | ----     | ---- | ---- | ----         |
| user_id         | SNOWFLAKE_ID | notnull  | PK,1    |      | ユーザID      |
| encrypted_email | VARCHAR      | notnull  | 1    |      | 認証基盤などに利用するための暗号化されたemail|
| user_name       | VARCHAR(256) | notnull  |      |      | ユーザの表示名 |
| created_at      | DATETIME     | notnull  |      |      | 作成日時      |
| updated_at      | DATETIME     | notnull  |      |      | 更新日時      |

- ※ユーザのプロフィールやプロフィール画像が必要になった場合ここに追加する
- 1. 削除は論削。同一idでのユーザ再作成は新しいレコードを作成する

## user_follow テーブル

| column           | type         | nullable | UK   | FK            | comment      ｜
| ----             | ----         | ----     | ---- | ----          | ----         |
| follow_id        | ULID         | notnull  | PK,1 |               | 主キー用カラム |
| user_id          | SNOWFLAKE_ID | notnull  | PK   | user.user_id  | ユーザID      | 
| followee_user_id | SNOWFLAKE_ID | notnull  | PK   | user.user_id  | userがフォローしたユーザのId
| created_at       | DATETIME     | notnull  |      |               | 作成日時      |
| deleted_at       | DATETIME     | null     | 1,   |               | 削除日時      |

- 1.仕様ではfollowee一覧やfollowee一覧を利用したクエリを作成するが、follower一覧は利用しない

## post　テーブル

| column     | type         | nullable | UK   | FK            | comment   |
| ----       | ----         | ----     | ---- | ----          | ----      |
| post_id    | SNOWFLAKE_ID | notnull  | PK,1    |               | ポストID   |
| user_id    | SNOWFLAKE_ID | notnull  | PK,    | user.user_id  | ユーザID   |
| post_type  | VARCHAR(1)   | notnull  |      |               | ポスト種別  |
| created_at | DATETIME     | notnull  |     |               | 作成日時   |
| deleted_at | DATETIME     | null     | 1   |               | 削除日時   |

- post_type: 1:=normal_post、2:=retuweet_post

## normal_post テーブル

| column       | type         | nullable | UK   | FK   | comment      |
| ----         | ----         | ----     | ---- | ---- | ----         |
| post_id      | SNOWFLAKE_ID | notnull  | PK,1    | post.post_id  | ポストID      |
| text_content | VARCHAR      | notnull  |      |      | ポスト内容、内容が無ければ空文字|
| image1_content_path | VARCHAR | nullable  |      |     | 画像1枚目 |
| image1_md5 | VARCHAR | nullable  |      |     | 画像1枚目のmd5 |
| image2_content_path | VARCHAR | nullable  |      |     | 画像1枚目 |
| image2_md5 | VARCHAR | nullable  |      |     | 画像1枚目のmd5 |
| image3_content_path | VARCHAR | nullable  |      |     | 画像1枚目 |
| image3_md5 | VARCHAR | nullable  |      |     | 画像1枚目のmd5 |
| image4_content_path | VARCHAR | nullable  |      |     | 画像1枚目 |
| image4_md5 | VARCHAR | nullable  |      |     | 画像1枚目のmd5 |
| created_at | DATETIME     | notnull  |      |      | 作成日時      |
| deleted_at | DATETIME     | null     | 1    |      | 削除日時      |

- 1. content pathはs3のpathなどを想定し、ユーザにはPresigned URLを発行し画像をダウンロードしてもらう想定
- ※created_at,deleted_at不要かも

## re_post　テーブル

| column          | type         | nullable | UK    | FK   | comment      |
| ----            | ----         | ----     | ----  | ---- | ----         |
| post_id         | SNOWFLAKE_ID | notnull  | PK,1 | post.post_id  | ポストID      |
| origin_post_id  | SNOWFLAKE_ID | notnull  | PK   | post.post_id   | リポスト元のId|
| created_at      | DATETIME     | notnull  |      |      | 作成日時      |
| deleted_at      | DATETIME     | null     | 1    |      | 削除日時      |

- 引用RTは想定しない
- ※created_at,deleted_at不要かも

## like テーブル

| column     | type         | nullable | UK   | FK   | comment      ｜
| ----       | ----         | ----     | ---- | ---- | ----         |
| like_id    | SNOWFLAKE_ID | notnull  |      |      | ライクID      |
| post_id    | SNOWFLAKE_ID | notnull  | PK   | post.post_id | ポストID | 
| user_id    | SNOWFLAKE_ID | notnull  | PK   | user.user_id  | ユーザID      | 
| created_at | DATETIME     | notnull  |      |      | 作成日時      |
| deleted_at | DATETIME     | null     | PK   |      | 削除日時      |