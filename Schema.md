# Users

| column          	| type     	| details 	|
|-----------------	|----------	|-------------	|
| id              	| integer  	| not null    	|
| username        	| string   	| not null    	|
| email           	| string   	| not null    	|
| password_digest 	| string   	| not null    	|
| session_token   	| string   	| not null    	|
| created_at      	| datetime 	| not null    	|
| updated_at      	| datetime 	| not null    	|

* has many: photos
* has many: followers
* has many: follows
* has many: likedPhotos

# Photos

| column     	| type     	| details 	|
|------------	|----------	|-------------	|
| id         	| integer  	| not null    	|
| user_id    	| integer  	| not null    	|
| body       	| text     	| not null    	|
| created_at 	| datetime 	| not null    	|
| updated_at 	| datetime 	| not null    	|

* has one: author
* has many: likers
* has many: comments

# Comments

| column     	| type     	| details 	|
|------------	|----------	|-------------	|
| id         	| integer  	| not null    	|
| user_id    	| integer  	| not null    	|
| photo_id   	| integer  	| not null    	|
| body       	| text     	| not null    	|
| created_at 	| datetime 	| not null    	|
| updated_at 	| datetime 	| not null    	|

* has one: author
* has one: photo

# Likes

| column     	| type     	| details 	|
|------------	|----------	|-------------	|
| id         	| integer  	| not null    	|
| user_id    	| integer  	| not null    	|
| photo_id   	| integer  	| not null    	|
| created_at 	| datetime 	| not null    	|
| updated_at 	| datetime 	| not null    	|

* has one: liker
* has one: photo

# Following

| column      	| type     	| details 	|
|-------------	|----------	|-------------	|
| id          	| integer  	| not null    	|
| follower_id 	| integer  	| not null    	|
| followed_id 	| integer  	| not null    	|
| created_at  	| datetime 	| not null    	|
| updated_at  	| datetime 	| not null    	|

* has one: follower
* has one: followedUser