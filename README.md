# Postgres compose setup

This compose file contain potgres 17 setup with `Adminer` to access postgres database.

## Setup

- Run following command in being in current directory to run services. 
    ```
    docker compose up -d
    ```
- Open http://localhost:8080 and login with credentials. Add following credentials
    ```
    System: PostgresSQL
    Server: postgres_container
    Username: root
    password: root
    ```

## Postgres DB Info
- host: localhost
- port: 5432
- user: root
- password: root
- default database: test_db