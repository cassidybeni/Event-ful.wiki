# Backend Routes Table 


| HTTP Method | Controller | Action | URL
| ----------- | ----------- | ----------- | ----------- |
| POST | Users | CREATE | /users/ |
| GET | Users | SHOW | /users/:user_id |
| PUT |Users | UPDATE | /users/:user_id |
| POST | Events | CREATE | /events/:user_id |
| GET | Events | SHOW | /events/:user_id/:event_id |
| PUT | Events | UPDATE | /events/:user_id/:event_id |
| DELETE | Events | DESTROY | /events/:user_id/:event_id|
| POST | Checklist | CREATE | /checklist/:user_id/:event_id |
| GET | Checklist | SHOW | /checklist/:user_id/:event_id |
| PUT | Checklist | UPDATE | /checklist/:user_id/:event_id |
| DELETE | Checklist | DESTROY | /checklist/:user_id/:event_id |
| GET | Favorites | SHOW | /favorites/:user_id |
| POST | Favorites| CREATE | /favorites/:user_id |
| DELETE | Favorites| DESTROY | /favorites/:user_id |
| PUT |Favorites | UPDATE | /favorites/:user_id |
| GET | Booked | SHOW | /booked/:user_id/:event_id  |
| POST | Booked| CREATE | /booked/:user_id/:event_id |
| DELETE | Booked| DESTROY | /booked/:user_id/:event_id |
| PUT | Booked | UPDATE | /booked/:user_id/:event_id |

