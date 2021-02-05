# Postgres Database Schema

## `users`

| column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| `id`              	| integer   	| not null, primary key     	|
| `email`           	| string    	| not null, indexed, unique 	|
| `password_digest` 	| string    	| not null                  	|
| `session_token`   	| string    	| not null, indexed, unique 	|
| `created_at`      	| datetime  	| not null                  	|
| `updated_at`      	| datetime  	| not null                  	|

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`


## `properties`

| column name       	| data type 	| details               	|
|-------------------	|-----------	|-----------------------	|
| `id`                	| integer   	| not null, primary key 	|
| `title`              	| string    	| not null              	|
| `body`           	| integer    	| not null              	|
| `bedroom`           	| integer    	| not null              	|
| `bathroom`           	| integer    	| not null              	|
| `sqft`           	| integer   	| not null              	|
| `address`           	| string    	| not null              	|
| `city`              	| string    	| not null              	|
| `state`             	| string    	| not null              	|
| `zipcode`           	| integer   	| not null              	|
| `longitude`         	| integer   	| not null              	|
| `altitude`          	| integer   	| not null              	|
| `price`             	| integer   	| not null              	|
| `rent`              	| integer   	| not null              	|
| `cap_rate`            | integer   	| not null              	|
| `total_return`       	| integer   	| not null              	|
| `annualized_return`	| integer   	| not null              	|
| `gross_yield`       	| integer   	| not null              	|
| `cash_flow`         	| integer   	| not null              	|
| `appreciation`      	| integer   	| not null              	|
| `created_at`        	| datetime  	| not null              	|
| `updated_at`        	| datetime  	| not null              	|

* index on `owner_id`
* `total_return` refers to 10-year total return

## `favorites`

| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| `id`         	| integer   	| not null, primary key          	|
| `user_id`    	| integer   	| not null, indexed, foreign key 	|
| `property_id`	| integer   	| not null, indexed, foreign key 	|
| `created_at` 	| datetime  	| not null                       	|
| `updated_at` 	| datetime  	| not null                       	|

* `user_id` references `users`
* `property_id` references `properties`
* index on `[:user_id, :property_id], unique: true`

## `offers`(shopping cart feature)

| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| `id`          | integer   	| not null, primary key          	|
| `user_id`    	| integer   	| not null, indexed, foreign key 	|
| `property_id`	| integer   	| not null, indexed, foreign key 	|
| `offer_price` | integer   	| not null          	                |
| `down_payment`| integer   	| not null         	                |
| `loan`        | integer   	| not null         	                |
| `created_at` 	| datetime  	| not null                       	|
| `updated_at` 	| datetime  	| not null                       	|

* `user_id` references `users`
* `property_id` references `properties`
* index on `[:user_id, :property_id], unique: true`