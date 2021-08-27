# Frontend Routes Table 
> Still unsure / may be altered
> favorites is still under consideration

### If we are not doing service providers:

| Front-end Route | Backend API | 
| ----------- | ----------- | 
| /signup | POST /users|
| /login | GET /users| 
| /my-profile | GET /users/:user_id | 
| /services/category | [input api endpoint] | 
| /services/(category?)/:service_id | [input api endpoint]|
| /settings | DELETE /planner-profile/:user_id |
| /setting | UPDATE / planner-profile/:user_id |
| | | 
| | | 
| | | 
| | | 

> If we're doing favorites:

| Front-end Route | Backend API | 
| ----------- | ----------- | 
| /favorites |GET /favorites/:user_id | 
| /favorites | POST /favorites/:user_id| 
| /favorites |DELETE /favorites/:user_id |


### If we are doing service providers:

(KEEP ALL TABLES IF DOING SERVICE PROVIDERS)


| Front-end Route | Backend API | 
| ----------- | ----------- | 
| /profile/create | POST /provider-profile/:user_id |
| /profile/edit | DELETE /provider-profile/:user_id |
| /profile/edit| UPDATE /provider-profile/:user_id |
| | |
| | |
| | |
| | |