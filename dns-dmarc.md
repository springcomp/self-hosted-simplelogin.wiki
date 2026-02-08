## Overview

From Wikipedia <https://en.wikipedia.org/wiki/DMARC>

> It (DMARC) is designed to give email domain owners the ability to protect their domain from unauthorized use, commonly known as email spoofing

Setting up DMARC is also recommended.

## DNS configuration

Create a **TXT record** for `_dmarc.mydomain.com.` with the following value

```plaintext
v=DMARC1; p=quarantine; adkim=r; aspf=r
```

This is a `relaxed` DMARC policy. You can also use a more strict policy with `v=DMARC1; p=reject; adkim=s; aspf=s` value.

To verify, the following command

```bash
dig @1.1.1.1 _dmarc.mydomain.com txt
```

should return the set value.

For more information on DMARC, please consult <https://tools.ietf.org/html/rfc7489>
