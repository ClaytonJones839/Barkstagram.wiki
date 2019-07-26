# `Users`

| column          	| type     	| details 	|
|-----------------	|----------	|-------------	|
| id              	| integer  	| not null, primary key  	|
| username        	| string   	| not null    	|
| email           	| string   	| not null    	|
| password_digest 	| string   	| not null    	|
| session_token   	| string   	| not null    	|
| created_at      	| datetime 	| not null    	|
| updated_at      	| datetime 	| not null    	|
### `Associations`
* has many: posts
* has many: followers
* has many: follows
* has many: likedPosts

# `Posts`

| column     	| type     	| details 	|
|------------	|----------	|-------------	|
| id         	| integer  	| not null, primary key   	|
| user_id    	| integer  	| not null, foreign key, index   	|
| body       	| text     	| not null    	|
| created_at 	| datetime 	| not null    	|
| updated_at 	| datetime 	| not null    	|
### `Associations`
* has one: author
  * user_id references a user who authored the post
* has many: likers
* has many: comments

# `Comments`

| column     	| type     	| details 	|
|------------	|----------	|-------------	|
| id         	| integer  	| not null, primary key   	|
| user_id    	| integer  	| not null, foreign key, index   	|
| post_id   	| integer  	| not null, foreign key, index   	|
| body       	| text     	| not null    	|
| created_at 	| datetime 	| not null    	|
| updated_at 	| datetime 	| not null    	|
### `Associations`
* has one: author
  * user_id references a user who authored the comment
* has one: post
  * post_id references the post the comment was left on

# `Likes`

| column     	| type     	| details 	|
|------------	|----------	|-------------	|
| id         	| integer  	| not null, primary key   	|
| user_id    	| integer  	| not null, foreign key, index   	|
| post_id   	| integer  	| not null, foreign key, index   	|
| created_at 	| datetime 	| not null    	|
| updated_at 	| datetime 	| not null    	|
### `Associations` 
* has one: liker
  * user_id references a user who liked post
* has one: post
  * post_id references a post that was liked

# `Following`

| column      	| type     	| details 	|
|-------------	|----------	|-------------	|
| id          	| integer  	| not null, primary key   	|
| follower_id 	| integer  	| not null, foreign key, index   	|
| followed_id 	| integer  	| not null, foreign key, index   	|
| created_at  	| datetime 	| not null    	|
| updated_at  	| datetime 	| not null    	|
### `Associations` 
* has one: follower
  * follower_id references a user who is following
* has one: followedUser
  * followed_id references a user who is being followed
