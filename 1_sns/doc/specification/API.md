# Follow

- POST /v1/users/{userId}/followees/{followeeUserId}

- DELETE /v1/users/{userId}/followees{followeeUserId}
  - pathの命名をわかりやすくした方が良いかも？

# Post

- POST /v1/postsx

- POST /v1/posts/{postId}/reposts

- GET /v1/posts?postIds={postId1,postId2}

- GET /v1/timeline?offset={offset},limit={limit}
  - 

# Like

- POST /v1/posts/{postId}/likes

- DELETE /v1/posts/{postId}/likes


# media

- POST /v1/media/uploads
  - presigned URL を取得


