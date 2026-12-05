# dsavell/grav

![grav](https://getgrav.org/user/pages/media/grav-logo.svg)

Grav is a Fast, Simple, and Flexible file-based Web-platform. There is Zero
installation required. Although Grav follows principles similar to other
flat-file CMS platforms, it has a different design philosophy than most.

The underlying architecture of Grav is built using well established and
best-in-class technologies. This is to ensure that Grav is simple to use and
easy to extend. Some of these key technologies include:

- Twig Templating: for powerful control of the user interface
- Markdown: for easy content creation
- YAML: for simple configuration
- Parsedown: for fast Markdown and Markdown Extra support
- Doctrine Cache: for performance
- Pimple Dependency Injection Container: for extensibility and maintainability
- Symfony Event Dispatcher: for plugin event handling
- Symfony Console: for CLI interface
- Gregwar Image Library: for dynamic image manipulation

## Supported Architectures

We utilise the docker manifest for multi-platform awareness. More information
is available from the Docker
[manifest list documentation](https://github.com/docker/distribution/blob/master/docs/spec/manifest-v2-2.md#manifest-list).

The `admin` and `core` tags are multi-platform images. Docker automatically selects the matching image for your architecture.

The architectures supported by this image are:

| Architecture | Available | Tag                       |
| :-----------: | :-------: | ------------------------- |
|    x86-64     |    ✅     | linux/amd64               |
|     arm64     |    ✅     | linux/arm64               |
|     armhf     |    ❌     | arm32v7-\<version tag\>   |

## Container Registries

Images are published to both [Docker Hub](https://hub.docker.com/r/dsavell/grav)
and [GitHub Container Registry](https://github.com/dsavell/docker-grav/pkgs/container/docker-grav)
with the same tags. Pull the admin image with Docker or Podman:

```bash
# GitHub Container Registry
docker pull ghcr.io/dsavell/docker-grav:admin
# or
podman pull ghcr.io/dsavell/docker-grav:admin
# Docker Hub
docker pull dsavell/grav:admin
# or
podman pull dsavell/grav:admin
```

Use the `core` tag for Grav without the Admin plugin. Versioned and dated tags
are also available in both registries; see the tag table below. CI builds and
smoke-tests the images before triggering the release workflow.

## Version Tags

This image provides various versions that are available via tags.

|              Tag               | Available | Description                                     |
| :----------------------------: | :-------: | ----------------------------------------------- |
|             admin              |    ✅     | Stable Grav Core + Admin plugin releases        |
|              core              |    ✅     | Stabe Grav Core releases                        |
|         admin-\<date\>         |    ✅     | Stable Grav Core + Admin plugin releases + date |
|         core-\<date\>          |    ✅     | Stabe Grav Core releases + date                 |
|     admin-\<version tag\>      |    ✅     | Pinned Grav Core + Admin plugin releases        |
|      core-\<version tag\>      |    ✅     | Pinned Grav Core releases                       |
| admin-\<version tag\>-\<date\> |    ✅     | Pinned Grav Core + Admin plugin releases + date |
| core-\<version tag\>-\<date\>  |    ✅     | Pinned Grav Core releases + date                |

## Application Setup

WebUI can be found at `http://<your-ip>`

More information can be found in the official
[installation documentation](https://learn.getgrav.org/17/basics/installation#webservers).

## Usage

Here are some example snippets to help you get started creating a container.

### docker-compose

```yaml
---
services:
  grav:
    image: dsavell/grav:<TAG>
    container_name: grav
    restart: unless-stopped
    environment:
      - DUID=1000
      - DGID=1000
      - TZ=Europe/London # optional
    volumes:
      - /data/containers/grav/backup:/var/www/html/backup
      - /data/containers/grav/user:/var/www/html/user
    ports:
      - 80:80
```

### docker cli ([Docker CLI documentation](https://docs.docker.com/engine/reference/commandline/cli/))

```bash
docker create \
  --name=grav \
  --restart unless-stopped \
  -e DUID=1000 \
  -e DGID=1000 \
  -p 8080:80 \
  -e TZ=Europe/London `# optional` \
  -v /data/containers/grav/backup:/var/www/html/backup \
  -v /data/containers/grav/user:/var/www/html/user \
  dsavell/grav:<TAG>
docker start grav
```

### Podman rootless

`DUID` and `DGID` change the IDs assigned to `www-data` inside the container.
They do not change Podman's user-namespace mapping. For rootless Podman, map
your host user to the container's default `www-data` IDs (`33:33`) with
`keep-id`, and leave `DUID` and `DGID` unset:

```bash
podman create \
  --name=grav \
  --restart unless-stopped \
  --userns=keep-id:uid=33,gid=33 \
  --user=root \
  -p 8080:80 \
  -v /data/containers/grav/backup:/var/www/html/backup \
  -v /data/containers/grav/user:/var/www/html/user \
  dsavell/grav:admin
podman start grav
```

`--user=root` keeps the startup process able to configure and launch services;
nginx and PHP-FPM workers still run as `www-data`. If you change the
`www-data` IDs with `DUID` or `DGID`, update the `uid` or `gid` in
`--userns=keep-id` to match.

## Custom `robots.txt`

Set `ROBOTS_DISALLOW=true` to serve a bundled `robots.txt` that asks all
crawlers not to crawl the site:

```yaml
environment:
  ROBOTS_DISALLOW: "true"
```

By default, `ROBOTS_DISALLOW` is `false` and Grav's own `robots.txt` is used.
You can instead provide your own file by bind mounting it at
`/var/www/html/robots.txt`:

```yaml
volumes:
  - /data/containers/grav/robots.txt:/var/www/html/robots.txt:ro
```

The custom mounted file takes precedence over `ROBOTS_DISALLOW=true` and is
served at `/robots.txt`. This setting only gives crawlers a request; it does not
restrict access to the site.

## Automatic Grav plugin updates

The image runs Grav's built-in scheduler every minute as `www-data`. This is
separate from plugin updates, which are opt-in. Set
`GRAV_PLUGIN_UPDATE_ON_STARTUP=true` to update installed plugins each time the
container starts, or set `GRAV_PLUGIN_UPDATE_CRON` to a five-field cron
schedule to update them periodically. You can enable either option or both.
These settings update plugins only; they do not update Grav core or themes.

For example, to update plugins at startup and every day at 03:00:

```yaml
environment:
  GRAV_PLUGIN_UPDATE_ON_STARTUP: "true"
  GRAV_PLUGIN_UPDATE_CRON: "0 3 * * *"
```

The cron setting accepts numeric cron fields with wildcards, lists, ranges,
and steps. Scheduled update output is appended to
`/var/www/html/logs/plugin-updates.log`. If an enabled startup update fails,
container startup fails; scheduled update errors are recorded in that log.

## Parameters

Container images are configured using parameters passed at runtime (such as
those above). These parameters are separated by a colon and indicate
`<external>:<internal>` respectively. For example, `-p 8080:80` would expose
port `80` from inside the container to be accessible from the host's IP on port
`8080` outside the container.

|               Parameter               | Function                                                         |
| :-----------------------------------: | ---------------------------------------------------------------- |
|                `-p 80`                | Http webUI                                                       |
|            `-e DUID=1000`             | User ID used by nginx/PHP-FPM workers and Grav's scheduled task  |
|            `-e DGID=1000`             | Group ID used by nginx/PHP-FPM workers and Grav's scheduled task |
| `-e NGINX_CLIENT_MAX_BODY_SIZE=64m`   | Maximum request body size (default: `1m`)                        |
|     `-e ROBOTS_DISALLOW=true`         | Serve a robots.txt asking crawlers not to crawl the site         |
| `-e GRAV_PLUGIN_UPDATE_ON_STARTUP=true` | Update installed Grav plugins at startup                         |
| `-e GRAV_PLUGIN_UPDATE_CRON="0 3 * * *"` | Cron schedule for installed Grav plugin updates                  |
|      `-e TZ=Europe/London`            | Set your timezone                                                |
| `-v /host/path:/var/www/html/backup`  | Persistent location for Grav backups                             |
|  `-v /host/path:/var/www/html/user`   | Persistent location for Grav content and configuration           |

`NGINX_CLIENT_MAX_BODY_SIZE` accepts a size in bytes, optionally suffixed with
`k` or `m` (for example, `64m`). Set it to `0` to disable the limit.
The image includes Alpine's timezone database for named `TZ` values such as
`Europe/London`.

## User / Group Identifiers

The container uses `DUID` and `DGID` to set the IDs for the `www-data`
account. Nginx and PHP-FPM workers, along with Grav's scheduled task, run as
that account. The startup process remains root so it can configure the account
and start the services.

When using bind mounts, make sure the host directories are accessible to the
configured IDs. For example, to use your current user's IDs:

```bash
id -u username
id -g username
```

If either variable is omitted, the image's default `www-data` ID is retained.
IDs must be between 1 and 2147483647 and must not already belong to another
account or group in the container.

## Issues

## Changelog

- **05/12/2026:**
  - Upgraded the base image from Alpine 3.24 to Alpine 3.25.
  - Removed explicit upgrades of musl, zlib, and OpenSSL; packages now come from the Alpine 3.25 repositories.
- **24/11/2026:**
  - Added OpenSSL to the explicitly upgraded base libraries.
- **10/11/2026:**
  - Migrated the container base image from Debian to Alpine Linux.
  - Reduced image size from 256.8 MB to 53.27 MB (79.3% smaller).
  - Included timezone data for named `TZ` values.
  - Documented the built-in Grav scheduler separately from optional plugin updates.
  - Added a CI smoke test for cron wildcard, list, range, and step handling.
  - Fixed the Grav scheduler crontab command for Admin status detection.
  - Made the BusyBox crontab readable to Grav's `www-data` process.
- **01/11/2026:**
  - Added `ROBOTS_DISALLOW=true` to serve a bundled robots.txt that disallows all crawlers, with support for custom robots.txt bind mounts.
  - Added opt-in Grav plugin updates at startup or on a cron schedule.
  - Added `NGINX_CLIENT_MAX_BODY_SIZE` to configure the Nginx request body limit.
  - Added a CI smoke test for the disallow-all robots.txt response.
  - Disabled PHP session upload progress.
  - Added Docker Hub pull examples.
- **25/10/2026**
  - BREAKING CHANGES!!!!!
  - Updated OS from bookworm to trixie
  - Updated to PHP 8.4 INCLUDES FIX FOR LATEST CVE!!!!
  - Include ARM image
  - Stripped back to one docker file with ARGS.
  - Removed confusing logic in init-admin and init-core.
  - Stripped back nginx configuration and moved to gravs own /etc/nginx/conf.d/grav.conf
  - Reverted back to just /var/www/html instead of /var/www/grav data should persist if mounting just update to /var/www/html/*
  - Regressed plugin install (FOR NOW)
  - Regressed robots.txt disallow (FOR NOW)
  - Regressed multisite (FOR NOW)
  - Regressed running user back to root (FOR NOW)
  - Fixed scheduler crontab ownership when using DUID
  - Updated pre-commit-config
  - Pinned all github actions
  - Updated github actions references to latest.
  - Updated Renovate bot to include GitHub actions.
- **03/10/2023:**
  - Removed cumbersome DevOps steps.
  - Updated GitHub workflows with nodejs 20.x
  - Updated pre-commit hooks.
  - Updated OS from bullseye to bookworm.
  - Updated PHP 7.4 to 8.2. Thanks to [funilrys](https://github.com/funilrys) [#56](https://github.com/dsavell/docker-grav/pull/56)
  - Updated some documentation regarding installation steps.
  - Added ability to install plugins. Thanks to [tyzbit](https://github.com/tyzbit) [#64](https://github.com/dsavell/docker-grav/pull/64)
- **24/07/2022:**
  - Added moved from `master branch` to `main` branch.
  - Added `commitlint` function to verify proper commit messages.
  - Added `.editorconfig` to ensure standards across IDE's.
  - Added `.gitattributes` to ensure standards across git CLI.
  - Added build to NPM/YARN to locally verify code & commit messages.
  - removed build shell script.
  - Added GitHub Actions CI/CD workflows
    - 1:00am everyday builds.
    - Build on any new change to main branch.
    - Code standards check.
    - Docker lint check.
    - Docker build check.
  - Added prettier codebase formatting.
  - Added pre-commit yaml to validate code syntax / format.
  - Added MIT license.
  - Added pre-commit husky utility to trigger pre-commit & commitlint with prettier for local development.
  - Correct hadolint errors in the Dockerfiles.
- **18/05/2022:**
  - Added `subdomain` as an option for `GRAV_MULTISITE`
  - Added `NGINX_CLIENT_MAX_BODY_SIZE` to specify the nginx config client_max_body_size
  - Updated to Grav 1.7.33
- **16/10/2021:**
  - Updated to Grav 1.7.23
  - Updated curl script in Docker file to correctly pull latest version of grav.
  - Updated to Debian 11.x (bullseye)
  - Changed crontab logic, however it works, just complains in the UI, known bug in admin plugin above.
  - Added check for `bin/grav/ scheduler -i` to startup output.
  - Added check for `crontab -l` to startup output.
- **15/04/2021:**
  - Updated to Grav 1.7.12
  - Added nano text editor to the image.
- **10/04/2021:**
  - Updated to Grav 1.7.10
  - Updated to PHP 7.4.x
  - Fix permissions on startup because of topic names with whitespaces. Thanks to [Miroka96](https://github.com/Miroka96) [#22](https://github.com/dsavell/docker-grav/pull/23)
  - Added support for multisite subdirectory. Thanks to [hughbris](https://github.com/hughbris) [#21](https://github.com/dsavell/docker-grav/pull/21)
  - Fixed uploading to the CMS using a tmp directory this is now /var/www/grav/tmp.
- **11/10/2020:**
  - Updated to Grav 1.6.28
- **02/08/2020:**
  - Updated to Grav 1.6.26
- **01/06/2020:**
  - Updated to Grav 1.6.25
- **22/04/2020:**
  - Fix permissions for cron & GRAV Scheduler. Thanks to [SykieChen](https://github.com/SykieChen) [#19](https://github.com/dsavell/docker-grav/pull/19)
- **12/04/2020:**
  - Updated to Grav 1.6.23
- **20/02/2020:**
  - Updated to Grav 1.6.21
- **09/12/2019:**
  - Fixed missing php7.3-mbstring on admin tag. Thanks to [Miroka96](https://github.com/Miroka96) [#13](https://github.com/dsavell/docker-grav/pull/13)
- **08/12/2019:**
  - Updated to Grav 1.6.19
  - Fixed crontab schedules. Thanks to [coldestheart](https://github.com/coldestheart) [#11](https://github.com/dsavell/docker-grav/pull/11)
- **30/11/2019:**
  - Updated baseimage from stretch to buster. Thanks to [coldestheart](https://github.com/coldestheart) [#10](https://github.com/dsavell/docker-grav/pull/10)
  - Added cron & added cronjob allows jobs to be run on a periodic basic, GRAV relies on this. Thanks to [coldestheart](https://github.com/coldestheart) [#10](https://github.com/dsavell/docker-grav/pull/10)
  - Added php7.3-intl for Multilang support for twig tools. Thanks to [coldestheart](https://github.com/coldestheart) [#10](https://github.com/dsavell/docker-grav/pull/10)
  - Enabled caching in Nginx for tools that analyze speed performance (like gtmetrix) Thanks to [coldestheart](https://github.com/coldestheart) [#10](https://github.com/dsavell/docker-grav/pull/10)
  - Startup scripts now enable cron. Thanks to [coldestheart](https://github.com/coldestheart) [#10](https://github.com/dsavell/docker-grav/pull/10)
- **15/11/2019:**
  - Fixed working directory this is now set to /var/ww/grav, now commands like bin/grav & bin/gpm can be used directly. Thanks to [aptonline](https://github.com/aptonline) [#9](https://github.com/dsavell/docker-grav/issues/9)
- **10/08/2019:**
  - Fixed GRAV user directory being overwritten when rebuilding container. Thanks to [Miroka96](https://github.com/Miroka96) [#6](https://github.com/dsavell/docker-grav/issues/6)
- **18/06/2019:** The Better Release?
  - Better File/Volume control
  - Better tagging / versioning of GRAV Core.
  - Better User/Group management.
  - Better Documentation.
- **10/06/2019:** The Refactor Release
  - Converted to minideb for better package management.
  - Updated to PHP 7.3.
  - Better logic to pull latest version when building.
  - Better logging.
  - blog image removed.
  - GRAV Core & GRAV Core + Admin Plugin only images for now.
  - Smaller Docker layering.
  - Fixed nginx configuration thanks to [esapy](https://github.com/esapy) [#1](https://github.com/dsavell/docker-grav/issues/1)
- **10/04/2018:** The Volume Release
  - The /var/www volume can now be mounted.
- **02/01/2018:** The 2018 Release
  - Improved Code
  - Now using github API to pull latest GRAV release
- **27/07/2017:** The Automated Release
  - Updated tag "blog" to now use github API to download latest [Blog-Skeleton](http://demo.getgrav.org/blog-skeleton) zip file
  - Improved code on all tags
  - Typo corrections on the README.md
- **29/06/2017:** The Blog Release
  - added tag **blog** This is a skeleton of [Blog-Skeleton](http://demo.getgrav.org/blog-skeleton)
- **28/06/2017:** The Even Smaller Release
  - Now uses image from ej52/alpine-nginx-php
  - Size has reduced from 657 to 267mb & with admin plugin 277mb
- **22/06/2017:** The Better Release
  - Now uses image from php:7.0-apache
  - Size has reduced from 1.2gb to 657mb & with admin plugin 682mb
  - Corrected GRAV permissions
  - Less packages installed during Docker build + cleanup
- **21/06/2017:** Initial Release
  - First Initial Release
  - No Optimization
  - Full Operating System of centos used
  - No Custom Features
