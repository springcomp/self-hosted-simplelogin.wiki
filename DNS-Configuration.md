> **Please note** that DNS changes could take up to 24 hours to propagate. In practice, it's a lot faster though (~1 minute or so in our test). In DNS setup, we usually use domain with a trailing dot (`.`) at the end to to force using absolute domain.

You will need to setup the following DNS records:

- [**A**](./dns-a): Maps your domain to your server's IPv4 address.
- **AAAA**: Maps your domain to your server's IPv6 address.
- [**MX**](./dns-mx): Directs incoming emails to your mail server (Supports [wildcard subdomains](./dns-wildcard-subdomains)).
- [**PTR**](./dns-ptr): Maps your server's IP address back to your domain name.

Set up mandatory security policies:

- [**DKIM**](./dns-dkim): Digitally signs outgoing emails to verify authenticity.
- [**DMARC**](./dns-dmarc): Defines how email receivers should handle messages failing authentication.
- [**SPF**](./dns-spf): Authorizes specific mail servers to send emails from your domain.

Additional steps:

- [**CAA**](./dns-caa): Specifies which certificate authorities are allowed to issue SSL certificates for your domain.
- [**MTA-STS**](./dns-mta-sts): Enforces secure, encrypted connections between mail servers.
- [**TLS-RPT**](./dns-tls-rpt): Reports TLS connection failures to improve email delivery security.

**Warning**: setting up a CAA record will restrict which certificate authority can successfully issue SSL certificates for your domain.
This will prevent certificate issuance from Let’s Encrypt staging servers. You may want to differ this DNS record until after SSL certificates are successfully issued for your domain.
