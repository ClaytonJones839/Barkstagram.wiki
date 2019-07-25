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
### `References`
* user_id references a user
### `Associations`
* has one: author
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
### `References`
* post_id references a post
* user_id references a user
### `Associations`
* has one: author
* has one: post

# `Likes`

| column     	| type     	| details 	|
|------------	|----------	|-------------	|
| id         	| integer  	| not null, primary key   	|
| user_id    	| integer  	| not null, foreign key, index   	|
| post_id   	| integer  	| not null, foreign key, index   	|
| created_at 	| datetime 	| not null    	|
| updated_at 	| datetime 	| not null    	|
### `References`
* post_id references a post
* user_id references a user
### `Associations` 
* has one: liker
* has one: post

# `Following`

| column      	| type     	| details 	|
|-------------	|----------	|-------------	|
| id          	| integer  	| not null, primary key   	|
| follower_id 	| integer  	| not null, foreign key, index   	|
| followed_id 	| integer  	| not null, foreign key, index   	|
| created_at  	| datetime 	| not null    	|
| updated_at  	| datetime 	| not null    	|
### `References`
* follower_id references a user
* followed_id references a user
### `Associations` 
* has one: follower
* has one: followedUser

