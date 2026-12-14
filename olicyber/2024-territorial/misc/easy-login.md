# Easy login

| | |
|---|---|
| **Section** | OliCyber 2024 Selezione Territoriale |
| **Category** | misc |
| **Solves** | 428 |

## Overview

We are given a packet capture of a user logging into a web application. The goal is to recover the flag from the traffic.

## Solve

Opening `capture (3).pcapng` in Wireshark and following the HTTP stream shows a POST to the login endpoint with:

- username: `admin`
- password: `admin`
- TOTP: `123456`

The response sets a session cookie and redirects to `/flag`. At capture time `/flag` only contained a placeholder, because the challenge had not started yet. The TOTP is time-based, so replaying the same code against the live instance fails.

The useful part is the session cookie in the `Set-Cookie` header. The session was created after a successful login and was still valid, so replaying it against the live challenge returns the flag:

```http
GET /flag HTTP/1.1
Host: easylogin.challs.olicyber.it
Cookie: session=<captured session cookie>
```

or with curl:

```bash
curl 'http://easylogin.challs.olicyber.it/flag' \
  -H 'Cookie: session=<captured session cookie>'
```

The server responds with the flag. There is no need to regenerate the TOTP: the captured session itself is the credential.
