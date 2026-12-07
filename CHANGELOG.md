# Changelog

`1.31-4` (2026-12-07)
- new response header `X-Served-By` (`php` or `nginx`) shows whether PHP-FPM was called, e.g. for monitoring

`1.31-3` (2026-11-27)
- honor X-Real-Ip header from Traefik to correctly see real client IP addresses e.g. for rate limiting
- only POST and PUT requests count towards the vscan-scan rate limit, as only those are virus-scanned

`1.31-2` (2026-11-23)
- upgrade to openresty 1.31.9.1

`1.31-1` (2026-11-05)
- upgrade to openresty 1.31.8.1
- implement some security improvements

`1.29-4` (2026-06-29)
- upgrade to openresty 1.29.2.5

`1.29-3` (2026-03-30)
- remove wait_for feature as it's usually not needed and can be accomplished in K8s directly

`1.29-2` (2026-03-27)
- allow overriding the ssl listen port (LISTEN_PORT_SSL)
- upgrade to openresty 1.29.2.2

`1.29-1` (2026-03-06)
- new version based on openresty 1.29.2

`1.27-8` (2026-03-06)
- raise openresty version to latest 1.27

`1.27-7` (2025-03-24)
- fix craftcms.conf (duplicate config directives)

`1.27-6` (2025-03-05)
- virus scanner: correctly handle large GET request bodies when forwarding requests 

`1.27-5` (2025-02-13)
- really fix: passing uri arguments to the CLAMAV_FORWARD_ROUTE

`1.27-4` (2025-02-10)
- fix: passing uri arguments to the CLAMAV_FORWARD_ROUTE

`1.27-3` (2024-12-19)
- add avif to craftcms cached file types
- change default error logging to stderr instead of file
  
`1.27-2` (2024-12-11)
- add 'always' parameter to default security headers

`1.27-1` (2024-11-22)
- new stream for newest openresty base image based on nginx 1.27

`1.25-vscan-8` (2024-11-22)
- vscan: improve logging and allow forwarding to named locations

`1.25-vscan-7` (2024-11-14)
- vscan: better handling of many files in a multipart request 

`1.25-vscan-6` (2024-11-12)
- vscan: allow all methods for virus scanning endpoints - clamav will only handle PUT & POST requests

`1.25-vscan-5` (2024-11-12)
- vscan: rename CLAMAV_PORT to CLAMAV_SERVICE_PORT as K8s automatically creates env variables overriding our default 

`1.25-vscan-4` (2024-09-10)
- fix cleanup script to not download package index on startup

`1.25-vscan-3` (2024-09-06)
- add extension point for main config

`1.25-vscan-2` (2024-08-06)
- add healthcheck configuration
- add basic rate limiting for virus scanning

`1.25-vscan-1` (2024-07-24)
- add virus scanning feature
- move to OpenResty as base nginx image
- change default error logging to stderr
- add environment variables for adjusting the logging

`1.24-unprivileged-5` (2024-01-12)
- remove apk after startup & remove symlinks to some net tools 

`1.24-unprivileged-4` (2023-12-20)
- enable multi platform builds

`1.24-unprivileged-3` (2023-11-13)
- make the "listen" port configurable (default 80 - again)

`1.24-unprivileged-2` (2023-11-10)
- image listens now on port 8080 because podman can't bind to port 80

`1.24-unprivileged-1` (2023-11-03)
- add unprivileged image variant based on nginxinc/nginx-unprivileged
- remove unneeded system packages after startup
- unified logging into /var/log/nginx/error.log
- configurable access_log

`1.24-1` (2023-06-05)
- update to new stable version 1.24

`1.22-7` (2023-02-20)
- README update

`1.22-6` (2022-12-23)
- add ssl to craftcms-blitz.conf

`1.22-5` (2022-12-23)
- add new craftcms-blitz.conf

`1.22-4` (2022-12-23)
- updated some parameters in ssl.conf

`1.22-3` (2022-12-13)
- use -dsaparam option to speedup dhparam.pem generation

`1.22-2` (2022-12-13)
- add SSL support

`1.22-1` (2022-11-24)
- new nginx version 1.22

`1.20-5` (2022-08-18)
- larger fast_cgi_buffer_size 

`1.20-4` (2022-06-28)
- change header X-Frame-Options to SAMEORIGIN

`1.20-3` (2022-06-13)
- special craftcms config for backend

`1.20-2` (2022-06-07)
- default security headers

`1.20-1` (2022-02-28)
- new nginx version

`1.14-22` (2020-12-04)
- add new variable UPSTREAM_HOST
- replace startup routine to copy and substitute UPSTREAM_HOST variable
- add variable UPSTREAM_HOST to all framework config files

`1.14-21` (2020-08-19)
- add try_files for robots.txt location (craftcms only)

`1.14-20` (2020-06-25)
- populate real scheme for craftcms

`1.14-18` (2020-03-06)
- add 'craftcms-simplecache' configuration

`1.14-16`, `1.14.17` (2019-12-19)
- fixes to symfony config

`1.14-15` (2019-12-17)
- Fix build script

`1.14-14` (2019-11-15)
- Fix Symfony4 config

`1.14-13` (2019-11-15)
- add Symfony4 config

`1.14-12` (2019-10-07)
- craftms config: updated cache settings for background and locking

...
