## Users Table
| column_name     	| data_type 	| details      	|
|-----------------	|-----------	|--------------	|
| username        	| string    	| null: false  	|
| email           	| string    	| null: false  	|
| password_digest 	| string    	| null: false  	|
| session_token   	| string    	| null: false  	|
| phone_number    	| integer   	|              	|

## Profile Info 
| column_name       	| data_type 	| details                         	|
|-------------------	|-----------	|---------------------------------	|
| user_id           	| integer   	| null: false                     	|
| private           	| boolean   	| null: false                     	|
| contact_method    	| string    	| phone, email, or none           	|
| contact_frequency 	| string    	| daily, weekly, monthly, or none 	|

## Goals Table 
| column_name   	| data_type 	| details      	|
|---------------	|-----------	|--------------	|
| user_id       	| integer   	| null: false  	|
| goalable_id   	| integer   	| null: false  	|
| goalable_type 	| string    	| null: false  	|

