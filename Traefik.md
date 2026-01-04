This project uses [Traefik](https://doc.traefik.io/traefik/) as its reverse-proxy.

Traefik handles certificate requests and renewals from [LetsEncrypt](https://letsencrypt.org/) and routes network traffic to the appropriate service.

## Certificate requests and renewals

```mermaid
erDiagram
  LetsEncrypt }o--|| traefik : "Requests Certs" 
  traefik ||--o{ ACME : "Writes JSON"
  cert-exporter ||--o{ ACME : "Reads JSON"
  cert-exporter ||--o{ CERTS : "Exports PEM"
  CERTS }o--|| postfix : Uses
  cert-exporter ||--o{ postfix : "Restarts Container"

  style ACME fill:#f9f,stroke:#333,stroke-width:4px
  style CERTS fill:#f9f,stroke:#333,stroke-width:4px
  style LetsEncrypt fill:#9f9
```

The `traefik` container requests ("reads") certificates from Letsencrypt and then stores ("writes") certificates in a JSON file inside the `traefik-acme` volume.

Postfix can't read/use this format, therefore we need `cert-exporter` to read the certificates from the `traefik-acme` volume and writes the same certificates (but in crt/key/pem format, as readable by postfix container) to the `certs` volume.

The `traefik-acme` volume is shared between the `traefik` container (write/read) and the `cert-exporter` container (read / watch).
The `certs` volume is shared between `cert-exporter` (write) and the `postfix` container (read).

Bonus: every time traefik-certificate-exporter exported new certificates, it restarts postfix container, because postfix (binary) reads certificates only once at startup. After renewal, it needs to be restarted to pick up and use the new ones.