# Frontend Routes Table 

### If we are not doing service providers:

**Event Planner:**
> favorites is still under consideration

| Front-end Route | Backend API | 
| ----------- | ----------- | 
| /signup | POST /users|
| /login | GET /users| 
| /my-profile | GET /users/:id | 
| /services/category | GET /services/category | 
| /services/(category?)/:id | GET /services/(category?)/:service_id |
| /favorites |GET /favorites | 
| /favorites | POST /favorites/:service_id | 
| /favorites |DELETE /favorites/:service_id |
| | | 
| | | 
| | | 
| | | 

### If we are doing service providers:
(KEEP BOTH TABLES IF DOING SERVICE PROVIDERS)

**Service Provider:**

| Front-end Route | Backend API | 
| ----------- | ----------- | 
| /signup | POST /users|
| /login | GET /users| 
| /my-profile | GET /users/user_id | 
| /add-service	 | POST /services |
| /my-profile/edit | DELETE /services/(category?)/:service_id |
| /my-profile/edit| UPDATE /services/(category?)/:service_id |
| | |
| | |
| | |
| | |