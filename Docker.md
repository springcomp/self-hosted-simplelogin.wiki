## Overview

Self-Hosted SimpleLogin runs on Docker.

### Dependencies

The containers run in the following dependency tree:

```txt
├─ postgres
|  └─ migration
│     └─ init
│        ├─ app
│        │  └─ traefik-certificate-exporter
│        │     └─ postfix
│        └─ email
│           └─ job_runner
├─ dns
|  └─ postfix
└─ traefik
```
