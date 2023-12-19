The Postgres database can be backed up with the following command:

```sh
docker compose -f /opt/simplelogin/docker-compose.yaml \
  exec postgres pg_dump -U user simplelogin >/tmp/simplelogin.sql
```