# API 文档

### 1、用户相关
- `POST /session` 用户登录
- `DELETE /session` 用户注销登录
- `GET /session` 得到当前登录用户的信息
- `POST /user` 添加用户
- `GET /user/{id}` 查询单个用户信息
- `DELETE /user/{id}` 删除单个用户
- `PUT /user/{id}` 更新用户信息
- `GET /users?...` 查询多个用户信息

- `POST /user/{id}/attention` 关注
- `PUT /user/{id}/attention` 取消关注
### 2、帖子相关
- `POST /posts` 增加一个帖子
- `GET /posts/{id}` 查询单个帖子信息
- `DELETE /posts/{id}` 删除单个帖子
- `PUT /posts/{id}` 更新帖子信息
- `GET /postss?...` 查询多个帖子信息

- `POST /posts/{id}/like` 点赞
- `PUT /posts/{id}/like` 取消点赞

- `POST /posts/{id}/collection` 收藏帖子
- `PUT /posts/{id}collection` 取消收藏

### 3、评论相关
- `POST /posts/{id}/comments` 添加评论
- `GET /posts/{id}/comments/{id}` 查询某条评论信息
- `DELETE /posts/{id}/comments/{id}` 删除某个回复

- `POST /posts/{id}/comments/{id}/like` 点赞回复
- `PUT /posts/{id}/comments/{id}/like` 取消点赞

- `POST /posts/{id}/comments/{id}/comments` 评论回复

### 4、板块相关
- `POST /board` 增加板块
- `DELETE /board/{id}` 删除板块
- `GET /board/{id}` 查询板块信息
- `PUT /board/{id}` 更新板块信息

- `POST /board/{id}/member` 添加板块管理员
- `DELETE /board/{id}/member/{id}` 移除板块管理员
- `PUT /board/{id}/member/{id}` 更新板块管理员相关信息
