## `users`
| **Column Name**   	| **Datatype** 	| **Details**                    	|
|-------------------	|--------------	|--------------------------------	|
| `id`              	| integer      	| primary key, not null, indexed 	|
| `first_name`      	| string       	| not null                       	|
| `last_name`       	| string       	| not null                       	|
| `email`           	| string       	| not null, indexed, unique      	|
| `zip_code`        	| integer      	| not null                       	|
| `birthday`        	| date         	| not null                       	|
| `password_digest` 	| string       	| not null                       	|
| `session_token`   	| string       	| not null, indexed, unique      	|
| `created_at`      	| datetime     	| not null                       	|
| `updated_at`      	| datetime     	| not null                       	|

* `user` has many `reviews`

## `businesses`
| **Column Name** 	| **Datatype** 	| **Details**                    	|
|-----------------	|--------------	|--------------------------------	|
| `id`            	| integer      	| primary key, not null, indexed 	|
| `business_name` 	| string       	| not null, indexed                     |
| `cuisine_id`       	| integer      	| foreign_key, not null, indexed 	|
| `address`       	| string       	| not null, indexedm unique             |
| `city_id`       	| integer       | foreign_key, not null, indexed 	|
| `zip_code`      	| integer      	| not null                       	|
| `state`       	| string      	| not null                       	|
| `hours`         	| string       	| not null                       	|
| `description`   	| text         	| not null, indexed, unique      	|
| `long`         	| integer      	| not null                       	|
| `lat`         	| integer      	| not null                       	|
| `created_at`    	| datetime     	| not null                       	|
| `updated_at`    	| datetime     	| not null                       	|

* `business` has many `reviews`
* `business` belongs to a `city`
* `business` belongs to a `cuisine`

## `cuisine`
| **Column Name** 	| **Datatype** 	| **Details**                    	|
|-----------------	|--------------	|--------------------------------	|
| `id`            	| integer      	| primary key, not null, indexed 	|
| `cuisine`          	| string       	| not null, indexed, unique             |
| `created_at`    	| datetime     	| not null                       	|
| `updated_at`    	| datetime     	| not null                       	|

* `cuisine` has many `businesses`

## `business_cuisine` (joins)
| **Column Name** 	| **Datatype** 	| **Details**                    	|
|-----------------	|--------------	|--------------------------------	|
| `id`            	| integer      	| primary key, not null, indexed 	|
| `business_id`   	| integer      	| foreign_key, not null, indexed 	|
| `cuisine_id`    	| integer      	| foreign_key, not null, indexed 	|
| `created_at`    	| datetime     	| not null                       	|
| `updated_at`    	| datetime     	| not null                       	|

* `business_cuisine` belongs to a `business`
* `business_cuisine` belongs to a `cuisine`

## `reviews`
| **Column Name** 	| **Datatype** 	| **Details**                    	|
|-----------------	|--------------	|--------------------------------	|
| `id`            	| integer      	| primary key, not null, indexed 	|
| `content`       	| string       	| not null                       	|
| `rating`        	| integer      	| not null                       	|
| `user_id`       	| integer      	| foreign_key, not null, indexed 	|
| `business_id`   	| integer      	| foreign_key, not null, indexed 	|
| `created_at`    	| datetime     	| not null                       	|
| `updated_at`    	| datetime     	| not null                       	|

* `review` belongs to a `user`
* `review` belongs to a `business`

## `cities`
| **Column Name** 	| **Datatype** 	| **Details**                    	|
|-----------------	|--------------	|--------------------------------	|
| `id`            	| integer      	| primary key, not null, indexed 	|
| `city`          	| string       	| not null                       	|
| `created_at`    	| datetime     	| not null                       	|
| `updated_at`    	| datetime     	| not null                       	|

* `city` has many `businesses`