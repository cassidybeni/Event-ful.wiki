# Backend Routes Table 
> Still unsure / may be altered

### If we are not doing service providers:


| HTTP Method | Controller | Action | URL
| ----------- | ----------- | ----------- | ----------- |
| POST | Users | CREATE | /users/ |
| GET | Users | SHOW | /users/:user_id |
| PUT |Users | UPDATE | /users/:user_id |
| POST | Checklist | CREATE | /checklist/:user_id |
| GET | Checklist | SHOW | /checklist/:user_id |
| PUT | Checklist | UPDATE | /checklist/:user_id |
| DELETE | Checklist | DESTROY | /checklist/:user_id |
| | | |
| | | |


### If we are doing service providers:

| HTTP Method | Controller | Action | URL
| ----------- | ----------- | ----------- | ----------- |
| POST | Users | CREATE | /users/planners |
| GET | Users | SHOW | /users/planners/:user_id |
| PUT |Users | UPDATE | /users/planners/:user_id |
| POST | Checklist | CREATE | /checklist/:user_id |
| GET | Checklist | SHOW | /checklist/:user_id |
| PUT | Checklist | UPDATE | /checklist/:user_id |
| DELETE | Checklist | DESTROY | /checklist/:user_id |
| POST | Users | CREATE | /users/providers |
| GET | Users | SHOW | /users/providers/:user_id |
| PUT |Users | UPDATE | /users/providers:user_id |
| DELETE | Users| DESTROY | /users/providers:user_id  |
| | | |
| | | |