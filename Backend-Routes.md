# Backend Routes Table 
> Still unsure / may be altered

### If we are not doing service providers:


| HTTP Method | Controller | Action | URL
| ----------- | ----------- | ----------- | ----------- |
| POST | Users | CREATE | /users |
| GET | Users | SHOW | /users/:userid |
| POST | Checklist | CREATE | /checklist/:userid |
| GET | Checklist | SHOW | /checklist/:userid |
| PUT | Checklist | UPDATE | /checklist/:userid |
| DELETE | Checklist | DESTROY | /checklist/:userid |
| | | |
| | | |


### If we are doing service providers:

| HTTP Method | Controller | Action | URL
| ----------- | ----------- | ----------- | ----------- |
| POST | Users | CREATE | /users |
| GET | Users | SHOW | /users/:userid |
| POST | Checklist | CREATE | /checklist/:userid |
| GET | Checklist | SHOW | /checklist/:userid |
| PUT | Checklist | UPDATE | /checklist/:userid |
| DELETE | Checklist | DESTROY | /checklist/:userid |
| POST | ServiceProfile | CREATE | /profile/:userid |
| GET | ServiceProfile | SHOW | /profile/:userid |
| PUT | ServiceProfile| UPDATE | /profile/:userid |
| DELETE | ServiceProfile | DESTROY | /profile/:userid |
| | | |
| | | |