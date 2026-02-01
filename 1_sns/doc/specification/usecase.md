※ usecase = DDD のドメインサービスとする
* APIと1-1対応する


# UserUseCase

- 機能要件としては不要だが、ユーザが複数ないと投稿もフォローもできないので作成する

## create

## update

## read

## readFollowers

- user_ids
- offset
- limit 

## followByUserId

## unFollowbyUserId

# PostUseCase

## create

## read

## reads

- post_ids
- offset
- limit 

# LikeUseCase

## crate

## delete
