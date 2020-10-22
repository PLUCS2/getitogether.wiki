## Users Table
| column_name     	| data_type 	| details      	|
|-----------------	|-----------	|--------------	|
| username        	| string    	| null: false  	|
| email           	| string    	| null: false  	|
| password_digest 	| string    	| null: false  	|
| session_token   	| string    	| null: false  	|
| phone_number    	| integer   	|              	|

## Goals Table 
| column_name   	| data_type 	| details      	|
|---------------	|-----------	|--------------	|
| user_id       	| integer   	| null: false  	|
| goalable_id   	| integer   	| null: false  	|
| goalable_type 	| string    	| null: false  	|

