# Frontend Routes Table 
> Still unsure / may be altered

> Favorites is still under consideration

### If we are not doing service providers:

| Front-end Route | Backend API | 
| ----------- | ----------- | 
| /signup | POST /users|
| /login | GET /users| 
| /my-profile | GET /users/:user_id | 
| /settings | GET /users/:user_id |
| /settings | DELETE /users/:user_id |
| /settings | UPDATE /users/:user_id|
| /checklist| POST | /checklist/:user_id |
| /checklist | UPDATE | /checklist/:user_id |
| /checklist| DELETE | /checklist/:user_id |
| /checklist | GET | /checklist/:user_id |
| /services/category | [input api endpoint] | 
| /services/(category?)/:service_id | [input api endpoint]|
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
| /planner-profile | GET /users/planner/:user_id | 
| /settings | DELETE /users/planner/:user_id |
| /settings | UPDATE /users/planner/:user_id |
| /checklist| POST | /checklist/:user_id |
| /checklist | UPDATE | /checklist/:user_id |
| /checklist| DELETE | /checklist/:user_id |
| /checklist | GET | /checklist/:user_id |
| /provider-profile | GET /users/provider/:providerUser_id |
| /profile/edit | DELETE /users/provider/:providerUser_id  |
| /profile/edit| UPDATE /users/provider/:providerUser_id  |
| /services/category | GET /provider/category | 
| /services/(category?)/:providerUser_id  | GET /provider/:providerUser_id |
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