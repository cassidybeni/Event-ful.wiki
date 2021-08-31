# PSQL Database Schema 


### users

| Column Name | Datatype | Constraints |
| ----------- | ----------- | ----------- |
| user_id | SERIAL PRIMARY KEY|  |
| username | VARCHAR(50)| unique not null |
| password | VARCHAR(50) | not null |
| email| VARCHAR(50) | unique not null |
| created_on | TIMESTAMP | not null |
| last_login | TIMESTAMP | |


### task_list

| Column Name | Datatype | Constraints |
| ----------- | ----------- | ----------- |
| user_id | FOREIGN KEY REFERENCES users(user_id)|  |
| task_id | SERIAL PRIMARY KEY|  |
| task_name | VARCHAR(255) | not null |
| is_completed| BOOLEAN | not null default false|
| created_on | TIMESTAMP | not null |
| created_on | TIMESTAMP | not null |


### booked

| Column Name | Datatype | Constraints |
| ----------- | ----------- | ----------- |
| user_id | FOREIGN KEY REFERENCES users(user_id)|  |
| task_id | FOREIGN KEY REFERENCES tasklist(task_id)|  |
| vendor_name | VARCHAR(255) | not null |
| vendor_address| VARCHAR(255) | not null |
| vendor_phone_number | INTEGER | not null |
| amount | INT | not null |


### favorites

| Column Name | Datatype | Constraints |
| ----------- | ----------- | ----------- |
| user_id | FOREIGN KEY REFERENCES users(user_id)|  |
| vendor_name | VARCHAR(255) | not null |
| vendor_address| VARCHAR(255) | not null |
| vendor_phone_number | INTEGER | not null |






