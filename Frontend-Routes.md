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


| Front-end Route | Backend API | 
| ----------- | ----------- | 
| /signup | POST /users|
| /login | GET /users| 
| /planner-profile | GET /users/planners/:user_id | 
| /settings | DELETE /users/planners/:user_id |
| /setting | UPDATE /users/planners/:user_id |
| /provider-profile | GET /users/providers/:user_id |
| /profile/create | POST /users/providers/:user_id |
| /profile/edit | DELETE /users/providers/:user_id |
| /profile/edit| UPDATE /users/providers/:user_id |
| /services/category | GET /provider/category | 
| /services/(category?)/:service_id | GET /provider_id|
| | |
| | |
| | |
| | |