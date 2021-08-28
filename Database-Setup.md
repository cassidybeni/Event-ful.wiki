# PSQL Database Schema 

```

DROP DATABASE IF EXISTS providers_dev;
CREATE DATABASE providers_dev;
\c providers_dev;


DROP TABLE IF EXISTS ;
CREATE TABLE quotes (
    id SERIAL PRIMARY KEY, 
    provider_name TEXT, 
    service TEXT,
    price INTEGER,
    private_events BOOLEAN, 
    event_types TEXT,
    has_equipment BOOLEAN,
    available BOOLEAN
);

```
