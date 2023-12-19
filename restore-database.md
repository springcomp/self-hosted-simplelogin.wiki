
```sh
docker compose -f /opt/simplelogin/docker-compose.yaml exec postgres \
  psql -U user
docker compose -f /opt/simplelogin/docker-compose.yaml exec postgres \
  pg_restore -U user
```

