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

# Photos

| column     	| type     	| details 	|
|------------	|----------	|-------------	|
| id         	| integer  	| not null    	|
| user_id    	| integer  	| not null    	|
| body       	| text     	| not null    	|
| created_at 	| datetime 	| not null    	|
| updated_at 	| datetime 	| not null    	|

# Comments

| column     	| type     	| details 	|
|------------	|----------	|-------------	|
| id         	| integer  	| not null    	|
| user_id    	| integer  	| not null    	|
| photo_id   	| integer  	| not null    	|
| body       	| text     	| not null    	|
| created_at 	| datetime 	| not null    	|
| updated_at 	| datetime 	| not null    	|

# Likes

| column     	| type     	| details 	|
|------------	|----------	|-------------	|
| id         	| integer  	| not null    	|
| user_id    	| integer  	| not null    	|
| photo_id   	| integer  	| not null    	|
| created_at 	| datetime 	| not null    	|
| updated_at 	| datetime 	| not null    	|

# Following

| column      	| type     	| details 	|
|-------------	|----------	|-------------	|
| id          	| integer  	| not null    	|
| follower_id 	| integer  	| not null    	|
| followed_id 	| integer  	| not null    	|
| created_at  	| datetime 	| not null    	|
| updated_at  	| datetime 	| not null    	|