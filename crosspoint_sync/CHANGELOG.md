# Changelog

## 1.5.1
- Upstream CrossPoint Sync updated to [0.5.1](https://github.com/crosspoint-reader/crosspoint-sync/releases/tag/v0.5.1) 

## 1.5.0

- Upstream CrossPoint Sync updated to [0.5.0](https://github.com/crosspoint-reader/crosspoint-sync/releases/tag/v0.5.0) 
- **Database migrations run on first start.** Take a backup before updating.

## 1.4.0

- Upstream CrossPoint Sync updated to [0.4.0](https://github.com/crosspoint-reader/crosspoint-sync/releases/tag/v0.4.0) 
- **Database migrations run on first start.** Take a backup before updating.



## 1.3.0

- Upstream CrossPoint Sync updated to [0.3.0](https://github.com/crosspoint-reader/crosspoint-sync/releases/tag/v0.3.0) 
- **Database migrations run on first start.** Take a backup before updating.

## 1.2.0

- Rebuilt on current `node:24-alpine`: Node 24.22.3 (16 CVEs, incl. a TLS
  client-side certificate-policy bug) and nginx 1.30.7 (NGINX2Root, unauthenticated
  RCE — HTTP/2 is not enabled in this app, so it was not reachable).
- No functional changes.

## 1.1.1

- Upstream CrossPoint Sync updated to 0.2.1

## 1.1.0

- Upstream CrossPoint Sync updated from 0.1.0 to 0.2.0.
- New: KOReader reading-history uploads, bookmark sync API,
  KOReader plugin 0.2.0 support.
- **Database migrations run on first start.** Take a backup before updating.

## 1.0.5

- Updated third party notices
- Updated documentation

## 1.0.4

- AppArmor profile (`apparmor.txt`) now enforcing, not complain.
- Container runs with a restrictive profile: only `/data` is writable state,
  outbound file access limited to CA certificates.

## 1.0.2

- Set AppArmor to enforce

## 1.0.1

- Added AppArmor

## 1.0.0

- First public release. Packages CrossPoint Sync **0.1.0** (upstream commit cf86947).
- Packages CrossPoint Sync behind nginx on port 8080; Node listens on 127.0.0.1:8081.
- Options: `token_enc_key`, `registration_disabled`, `trust_proxy`,
  `allow_http_localhost`, `https_hack`.
- `https_hack` is **off by default**. It was implicitly enabled in earlier local
  builds by a hardcoded nginx directive; enabling it is now an explicit opt-in.
  Existing connector links keep working with it off — only new credential writes
  are gated.
