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













