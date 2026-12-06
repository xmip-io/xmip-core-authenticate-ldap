# xmip-core-authenticate-ldap

Authenticate by LDAP (Lightweight Directory Access Protocol): proves a username and password by a simple bind at the directory, RFC 4511 inside TLS (Transport Layer Security). A technology of [xmip-core-authenticate](https://github.com/xmip-io/xmip-core-authenticate).

It is inward alone: the bind checks a password a sender presented, and
nothing is presented outward. The module declares its mechanism, `ldap`
(`mechanism()`), so a Receive Location can say which verifier it accepts a
username by. `xmip-service` does not link it (open problem 33).

A simple bind carries the password as it is, so the bind travels only inside
TLS, the estate's own (`xmip-core-library-tls`): StartTLS on the directory's
ordinary port by default (RFC 4511 section 4.14), or LDAPS, TLS from the first
byte, with `over_ldaps`. The directory's certificate must reach the operating
system's trust store, or the one handed over with `trusting`. A directory that
refuses StartTLS is refused, and no bind is sent in the clear.

`in_the_clear` binds without TLS, and only to a directory on this machine: the
endpoint must name `localhost` or a loopback address before anything is
connected, and the peer connected to must be a loopback address before
anything is sent.

The directory is connected to through `net::connect`, the estate's one TCP
connect: every address its name resolves to, inside the timeout.

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
