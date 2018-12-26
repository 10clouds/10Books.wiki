This repo includes `docker-compose.yml` file with predefined config that will allow you to launch 10Books.

* Run `docker-compose up` to boot the app. It will spawn on http://localhost:4000
* Run `cat priv/repo/postgres_dump.sql | docker exec -i YOUR_CONTAINER_ID psql -U postgres` to upload seed data. Where `YOUR_CONTAINER_ID` is a container id from `docker ps`