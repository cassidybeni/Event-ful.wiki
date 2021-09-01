# Frontend Routes Table 

| Front-end Route | Backend API | 
| ----------- | ----------- | 
| /signup | POST /users|
| /login | GET /users| 
| /dashboard | GET /users/:user_id |
| /dashboard | DELETE /users/:user_id |
| /dashboard | UPDATE /users/:user_id|
| /dashboard| POST /events/:user_id |
| /dashboard | UPDATE /events/:user_id |
| /dashboard| DELETE /events/:user_id |
| /dashboard | GET  /events/:user_id |
| /event/:event_id| POST /checklist/:user_id/:event_id |
| /event/:event_id | UPDATE /checklist/:user_id/:event_id |
| /event/:event_id| DELETE /checklist/:user_id/:event_id|
| /event/:event_id | GET  /checklist/:user_id/:event_id |
| /:category | [input api endpoint] | 
| /:category/:provider_id | [input api endpoint]|
| /favorites |GET /favorites/:user_id | 
| /favorites | POST /favorites/:user_id| 
| /favorites |DELETE /favorites/:user_id |
| /favorites |UPDATE /favorites/:user_id |
| /booked/:event_id |GET /booked/:user_id/:event_id  | 
| /booked/:event_id | POST /booked/:user_id/:event_id | 
| /booked/:event_id |DELETE /booked/:user_id/:event_id |
| /booked/:event_id |UPDATE /booked/:user_id/:event_id |


