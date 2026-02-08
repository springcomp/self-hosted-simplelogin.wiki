## DNS configuration

Create an **A record** that points `app.mydomain.com.` to your server IP.
To verify, the following command:

```bash
dig @1.1.1.1 app.mydomain.com a
```

should return your server IP.
