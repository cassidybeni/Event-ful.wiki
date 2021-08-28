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
| POST | Users | CREATE | /users/planner |
| GET | Users | SHOW | /users/planner/:user_id |
| PUT |Users | UPDATE | /users/planner/:user_id |
| POST | Checklist | CREATE | /checklist/:user_id |
| GET | Checklist | SHOW | /checklist/:user_id |
| PUT | Checklist | UPDATE | /checklist/:user_id |
| DELETE | Checklist | DESTROY | /checklist/:user_id |
| POST | Users | CREATE | /users/provider |
| GET | Users | SHOW | /users/provider/:providerUser_id  |
| PUT |Users | UPDATE | /users/provider/:providerUser_id |
| DELETE | Users| DESTROY | /users/provider/:providerUser_id  |
| GET | Services | SHOW| /provider/:category |
| GET | Services | SHOW | /provider/:providerUser_id 