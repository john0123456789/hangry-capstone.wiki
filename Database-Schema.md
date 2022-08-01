# DB SCHEMA
![image](https://user-images.githubusercontent.com/8033523/182244677-9ae240c1-9ff4-4a02-8c1d-5ebb619c5701.png)

## users table
| column name     | data type  | details               | 
|-----------------|------------|-----------------------| 
| id              | integer    | not null, primary key | 
| username        | varchar(25)| not null, unique      | 
| email           | varchar(50)| not null, unique      |  
| hashed_password | varchar(50)| not null              | 
| createdAt       | timestamp  | not null              | 
| updatedAt       | timestamp  | not null              | 

* `username` unique: true
* `email` unique: true

## businesses table
| column name     | data type   | details               | 
|-----------------|-------------|-----------------------| 
| id              | integer     | not null, primary key | 
| user_id         | integer     | not null              | 
| name            | varchar(50) | not null              |  
| address         | varchar(255)| not null              |
| zipcode         | varchar(50) | not null              | 
| city            | varchar(50) | not null              | 
| state           | varchar(50) | not null              |  
| country         | varchar(50) | not null              |
| phone_number    | varchar(50) | not null              |  
| website         | varchar(255)| not null              |    
| createdAt       | timestamp   | not null              | 
| updatedAt       | timestamp   | not null              | 

* `user_id` references `users` table

## reviews table
| column name     | data type   | details               | 
|-----------------|-------------|-----------------------| 
| id              | integer     | not null, primary key | 
| user_id         | integer     | not null              | 
| business_id     | integer     | not null              |  
| review          | varchar(255)| not null              |
| rating          | integer     | not null              |  
| createdAt       | timestamp   | not null              | 
| updatedAt       | timestamp   | not null              | 

* `user_id` references `users` table
* `business_id` references `businesses` table

## images table
| column name     | data type   | details               | 
|-----------------|-------------|-----------------------| 
| id              | integer     | not null, primary key | 
| user_id         | integer     | not null              | 
| business_id     | integer     | not null              |  
| url             | varchar(255)| not null              |

* `user_id` references `users` table
* `business_id` references `businesses` table