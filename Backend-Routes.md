# Backend Routes Table 


| HTTP Method | Controller | Action | URL
| ----------- | ----------- | ----------- | ----------- |
| POST | Users | CREATE | /users/ |
| GET | Users | SHOW | /users/:user_id |
| PUT |Users | UPDATE | /users/:user_id |
| POST | Checklist | CREATE | /checklist/:user_id |
| GET | Checklist | SHOW | /checklist/:user_id |
| PUT | Checklist | UPDATE | /checklist/:user_id |
| DELETE | Checklist | DESTROY | /checklist/:user_id |
| GET | Favorites | SHOW | /favorites/:user_id |
| POST | Favorites| CREATE | /favorites/:user_id |
| DELETE | Favorites| DESTROY | /favorites/:user_id |
| PUT |Favorites | UPDATE | /favorites/:user_id |
| GET | Checklist | SHOW | /booked/:user_id |
| POST | Checklist| CREATE | /booked/:user_id|
| DELETE | Checklist| DESTROY | /booked/:user_id |
| PUT | Checklist | UPDATE | /booked/:user_id |

