The Postgres database can be backed up with the following command:

```sh
docker compose -f /opt/simplelogin/docker-compose.yaml exec postgres \
  pg_dump -U user -F c -b -v -f "/var/lib/postgresql/data/simplelogin.backup" simplelogin
```

- `-F c` is _custom format_ compressed
- `-b` is _including blobs`
- `-v` is _verbose`
- `-f`is the _backup file name_
