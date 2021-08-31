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


### events

| Column Name | Datatype | Constraints |
| ----------- | ----------- | ----------- |
| user_id | INT | f_key: ref users(user_id) |
| event_id | SERIAL PRIMARY KEY|  |
| event_name | VARCHAR(255) | not null |
| event_date|  VARCHAR(255) | not null |


### tasks

| Column Name | Datatype | Constraints |
| ----------- | ----------- | ----------- |
| user_id | INT | f_key: ref users(user_id) |
| event_id | INT | f_key: ref events(event_id) |
| task_id | SERIAL PRIMARY KEY|  |
| task_name | VARCHAR(255) | not null |
| is_completed| BOOLEAN | not null default false|
| created_on | TIMESTAMP | not null |
| created_on | TIMESTAMP | not null |


### booked

| Column Name | Datatype | Constraints |
| ----------- | ----------- | ----------- |
| user_id | INT | f_key: ref users(user_id)  |
| task_id | INT | f_key: ref tasklist(task_id) |
| vendor_name | VARCHAR(255) | not null |
| vendor_address| VARCHAR(255) | not null |
| vendor_phone_number | INT | not null |
| amount | INT | not null |


### favorites

| Column Name | Datatype | Constraints |
| ----------- | ----------- | ----------- |
| user_id | INT | f_key: ref users(user_id) |
| vendor_name | VARCHAR(255) | not null |
| vendor_address| VARCHAR(255) | not null |
| vendor_phone_number | INT | not null |






