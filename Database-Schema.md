## Users
| Column Name    	| Data Type   	| Details          	|
|----------------	|-------------	|------------------	|
| id             	| integer     	| primary key      	|
| name    	        | string(50)  	| not null         	|
| email          	| string(150) 	| not null, unique 	|
| bio            	| text  	| not null       	|
| profile_pic          	| string(255)  	| allow null       	|
| is_superhost      	| boolean      	| allow null         	|
| hashed_password 	| string(255) 	| not null         	|
| createdAt      	| datetime    	| not null         	|
| updatedAt      	| datetime    	| not null         	|

<br>
<br>

## Reviews
| Column Name    	| Data Type   	| Details          	|
|----------------	|-------------	|------------------	|
| id             	| integer     	| primary key      	|
| user_id       	| integer  	| foreign key        	|
| spot_id       	| integer  	| foreign key        	|
| clean_rating        	| integer  	| not null         	|
| accur_rating        	| integer  	| not null         	|
| comm_rating        	| integer  	| not null         	|
| location_rating      	| integer  	| not null         	|
| check_in_rating      	| integer  	| not null         	|
| value_rating        	| integer  	| not null         	|
| review_text          	| text  	| not null      	|
| createdAt      	| datetime    	| not null         	|
| updatedAt      	| datetime    	| not null         	|

- user_id references Users(id)
- spot_id references Spots(id)


<br>
<br>

## Spots
| Column Name    	| Data Type   	| Details          	|
|----------------	|-------------	|------------------	|
| id             	| integer     	| primary key      	|
| name          	| string(100)  	| foreign key        	|
| price         	| float  	| not null         	|
| description        	| text  	| not null         	|
| type          	| string(100)  	| not null         	|
| num_bedrooms        	| integer  	| not null         	|
| num_beds        	| integer  	| not null         	|
| num_baths        	| integer  	| not null         	|
| total_guests        	| integer  	| not null         	|
| city          	| string(100)  	| not null         	|
| st_address        	| string(255)  	| not null         	|
| longitude       	| float  	| not null         	|
| latitude        	| float  	| not null         	|
| user_id        	| integer  	| foreign key.          |
| createdAt      	| datetime    	| not null         	|
| updatedAt      	| datetime    	| not null         	|

- user_id references Users(id)


<br>
<br>

## Bookings
| Column Name    	| Data Type   	| Details          	|
|----------------	|-------------	|------------------	|
| id             	| integer     	| primary key      	|
| spot_id          	| integer  	| foreign key           |
| user_id        	| integer  	| foreign key         	|
| start_date       	| datetime  	| not null         	|
| end_date        	| datetime  	| not null         	|
| num_guests        	| integer  	| not null         	|
| createdAt      	| datetime    	| not null         	|
| updatedAt      	| datetime    	| not null         	|

- spot_id references Spots(id)
- user_id references Users(id)

<br>
<br>

## SpotPics
| Column Name    	| Data Type   	| Details          	|
|----------------	|-------------	|------------------	|
| id             	| integer     	| primary key      	|
| spot_id          	| integer  	| foreign key           |
| img_url       	| String(255)  	| not null       	|
| createdAt      	| datetime    	| not null         	|
| updatedAt      	| datetime    	| not null         	|

- spot_id references Spots(id)

<br>
<br>

## Db Diagram
![](https://github.com/Ckessler30/AirBnBPics/blob/main/FigmaPics/Air%20BNB%20Solo%20Project%20(4).png?raw=true)