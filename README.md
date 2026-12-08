# Case study: one WordPress Multisite, three local sites on mixed domains and sub-folders

## Summary

One WordPress Multisite install serves three separate local websites: one on its own hostname and two in sub-folders of a shared hostname. Getting there took five fixes, and none of them needed a plugin.

| Site | Address |
| --- | --- |
| Network admin (main site) | `http://wpms.localhost/` |
| WP Site 1 | `http://localhost-wp-site1/` |
| WP Site A | `http://localhost-wp-site2/site-a-sub-dir/` |
| WP Site B | `http://localhost-wp-site2/site-b-sub-dir/` |

Stack: Ubuntu, nginx, PHP-FPM 8.5, MariaDB 11.8, WP-CLI. Everything runs on one machine, on port 80.

## Starting point

The project began as a copy of an existing single-site WordPress install from a test folder.

- **Web server:** PHP's built-in server, `php -S localhost:8082`, run from the project folder.
- **Site URL** (`home` and `siteurl` in the database): `http://localhost:8082`.
- **Database:** MariaDB database `wp_learn`, also used by the original test site.
- **Config:** `wp-config.php` builds `ABSPATH` from `__DIR__`, so no file path is hard-coded.

## Issue 1: the copied install shared its database

**Problem.** Copying the WordPress files works, because the code stores no absolute paths. But the database lives in MariaDB, not in the folder. Both copies pointed at `wp_learn`, so turning on Multisite in the new copy would have rewritten the original test site too.

There was a second catch: the machine runs MariaDB 11.8, which ships `mariadb` and `mariadb-dump`, not `mysql` and `mysqldump`. WP-CLI's `wp db export` and `wp db import` may call the `mysql*` names.

**Fix.** Give the copy its own database, using the MariaDB tools directly:

```bash
sudo mariadb-dump wp_learn > wp_learn.sql
sudo mariadb -e "CREATE DATABASE wp_multisite; GRANT ALL PRIVILEGES ON wp_multisite.* TO 'wpuser'@'localhost';"
sudo mariadb wp_multisite < wp_learn.sql
```

Then change `DB_NAME` to `'wp_multisite'` in `wp-config.php`. The database user only had rights on `wp_learn`, so the `CREATE` and `GRANT` steps need root.

**Before pushing to Git.** Add a `.gitignore` first. Without one, `wp-config.php` (database password, auth keys and salts) and `wp-content/uploads/` get committed. This repository ignores both; copy `wp-config-sample.php` to `wp-config.php` after cloning and fill in your own values.

## Issue 2: the sub-domain option was hidden

**Problem.** After adding `define('WP_ALLOW_MULTISITE', true);`, the Network Setup page offered only sub-directories, with this message:

> Because your installation is in a directory, the sites in your WordPress network must use sub-directories.

The install was not in a directory. The real cause is in `wp-admin/includes/network.php`, function `allow_subdomain_install()`:

```php
if ( parse_url( $home, PHP_URL_PATH ) || 'localhost' === $domain || preg_match( '|^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+$|', $domain ) ) {
	return false;
}
```

WordPress turns sub-domains off when the `home` URL has a path, or its host is `localhost` or an IP address. The site URL was `http://localhost:8082`, so the hostname alone blocked it. The message text is misleading for this case.

**Fix.** Use a hostname under `.localhost`. Browsers and systemd-resolved send every `*.localhost` name to the local machine, so sub-domains like `site1.wpms.localhost` work without `/etc/hosts` entries.

```bash
wp search-replace 'http://localhost:8082' 'http://wpms.localhost:8082' --all-tables
```

After logging in again at `http://wpms.localhost:8082/wp-admin/network.php`, the Sub-domains option appeared.

## Issue 3: a false wildcard DNS warning

**Problem.** Choosing Sub-domains showed this warning:

> Warning! Wildcard DNS may not be configured correctly! The installer attempted to contact a random hostname (8c36ba.wpms.localhost:8082) on your domain. This resulted in an error message: cURL error 28: Operation timed out after 5002 milliseconds with 0 bytes received

DNS was fine: a test request to `http://abc123.wpms.localhost:8082/` returned `200`. The cause was the server. `php -S` handles one request at a time. While it was busy with the Network Setup request, the installer called a test sub-domain on the same server. That call waited in the queue and timed out.

**Fix.** Ignore the warning in this case. To stop self-requests (installer checks, wp-cron, Site Health) from timing out, run the built-in server with several workers:

```bash
PHP_CLI_SERVER_WORKERS=4 php -S 127.0.0.1:8082
```

## Issue 4: one network, own domain plus sub-folders

**Problem.** The goal mixed two address styles in one sub-domain network: a site on its own hostname, and two sites in folders of another hostname. Three things stood in the way:

1. `php -S` serves one folder on one port and has no rewrite rules, which sub-folder sites need.
2. Names like `localhost-wp-site1` do not end in `.localhost`, so they do not resolve on their own.
3. In a sub-domain install, WordPress sets login cookies on `.wpms.localhost`, so logins fail on any other hostname.

**Why it can work at all.** When `DOMAIN_CURRENT_SITE` is set, `ms_load_current_site_and_network()` in `wp-includes/ms-load.php` finds each site by hostname plus the first path segment. So a sub-domain network can also hold sites on other domains and in folders.

**Fix 1: hostnames.**

```bash
echo "127.0.0.1 localhost-wp-site1 localhost-wp-site2" | sudo tee -a /etc/hosts
```

**Fix 2: one nginx server block for every hostname** (`/etc/nginx/sites-available/wpms`):

```nginx
server {
    listen 127.0.0.1:80;
    listen [::1]:80;
    server_name wpms.localhost *.wpms.localhost localhost-wp-site1 localhost-wp-site2;

    root /path/to/wordpress-multisite;
    index index.php;
    client_max_body_size 64m;

    location ~ /\. { deny all; }
    location ~* \.(sql|gz|log|env)$ { deny all; }
    location = /wp-config.php { deny all; }

    # Sub-folder sites: /site-a-sub-dir/wp-admin/... uses the core /wp-admin/...
    if (!-e $request_filename) {
        rewrite /wp-admin$ $scheme://$host$request_uri/ permanent;
        rewrite ^(/[^/]+)?(/wp-.*) $2 last;
        rewrite ^(/[^/]+)?(/.*\.php) $2 last;
    }

    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.5-fpm.sock;
        fastcgi_buffer_size 64k;
        fastcgi_buffers 16 32k;
        fastcgi_busy_buffers_size 64k;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/wpms /etc/nginx/sites-enabled/wpms
sudo nginx -t && sudo systemctl reload nginx
```

The rewrite rules strip the site folder from requests for core files, so `/site-a-sub-dir/wp-admin/` runs the shared `/wp-admin/`. The `listen [::1]:80` line is there because `*.localhost` names resolve to IPv6 first. The larger FastCGI buffers prevent `502 Bad Gateway` on wp-admin pages with many cookies. Run the PHP-FPM pool as the user who owns the files, so uploads stay writable.

**Fix 3: move the network to port 80 and make cookies host-only.** In `wp-config.php`:

```php
define( 'DOMAIN_CURRENT_SITE', 'wpms.localhost' );
define( 'COOKIE_DOMAIN', '' );
```

```bash
wp search-replace 'wpms.localhost:8082' 'wpms.localhost' --all-tables
```

All sites must share one server and one port, so the `:8082` port goes away everywhere, including the `wp_site` and `wp_blogs` tables.

## Issue 5: redirects to a port nothing listened on

**Problem.** After the move to nginx, every URL still redirected to `wpms.localhost:8082`, where no server ran any more. The new sites redirected to `http://wpms.localhost:8082/wp-signup.php?new=...`. WP-CLI printed the clue:

```
PHP Warning:  Constant DOMAIN_CURRENT_SITE already defined
```

`wp-config.php` defined the constant twice: the old line from Network Setup and the new one added under it. PHP keeps the first `define()` and ignores the second, so the old `:8082` value won.

```php
define( 'DOMAIN_CURRENT_SITE', 'wpms.localhost:8082' ); // first: this one wins
// ...
define( 'DOMAIN_CURRENT_SITE', 'wpms.localhost' );      // second: ignored
```

**Fix.** Edit the existing line instead of adding a new one. Keep each constant once. The final multisite block:

```php
define( 'WP_ALLOW_MULTISITE', true );
define( 'MULTISITE', true );
define( 'SUBDOMAIN_INSTALL', true );
define( 'DOMAIN_CURRENT_SITE', 'wpms.localhost' );
define( 'PATH_CURRENT_SITE', '/' );
define( 'SITE_ID_CURRENT_SITE', 1 );
define( 'BLOG_ID_CURRENT_SITE', 1 );
define( 'COOKIE_DOMAIN', '' );
```

## Creating and mapping the three sites

Network Admin › Sites › Add New accepts only a sub-domain name in a sub-domain install. So each site is created with a temporary name, then given its real address.

1. Add New three times, with Site Address `site1`, `sitea` and `siteb`.
2. In Sites › All Sites, open Edit for each site and change Site Address (URL):
    - `site1` → `http://localhost-wp-site1/`
    - `sitea` → `http://localhost-wp-site2/site-a-sub-dir/`
    - `siteb` → `http://localhost-wp-site2/site-b-sub-dir/`
3. In each site, open Settings › Permalinks and click Save.

The same mapping from WP-CLI, for blog IDs 2, 3 and 4:

```bash
wp db query "UPDATE wp_blogs SET domain='localhost-wp-site1', path='/'                WHERE blog_id=2"
wp db query "UPDATE wp_blogs SET domain='localhost-wp-site2', path='/site-a-sub-dir/' WHERE blog_id=3"
wp db query "UPDATE wp_blogs SET domain='localhost-wp-site2', path='/site-b-sub-dir/' WHERE blog_id=4"

for u in http://localhost-wp-site1/ http://localhost-wp-site2/site-a-sub-dir/ http://localhost-wp-site2/site-b-sub-dir/; do
  wp option update home    "${u%/}" --url="$u"
  wp option update siteurl "${u%/}" --url="$u"
done
wp cache flush
```

**Result.** All checks passed with `curl`:

| URL | Response |
| --- | --- |
| `http://localhost-wp-site1/` | 200, title "WP Site 1" |
| `http://localhost-wp-site2/site-a-sub-dir/` | 200, title "WP Site A" |
| `http://localhost-wp-site2/site-b-sub-dir/` | 200, title "WP Site B" |
| `.../wp-admin/` on each site | 302 to that site's own `wp-login.php` |
| `.../sample-page/` on each site | 200 |
| `/site-a-sub-dir/wp-includes/css/dashicons.min.css` | 200 |

Two behaviours to expect. Each hostname has its own login cookie, so you log in once per hostname. `http://localhost-wp-site2/` by itself has no site and redirects to the main site, unless `NOBLOGREDIRECT` points somewhere else.

## How the pieces fit

One nginx and one PHP-FPM service serve every site, all on port 80. No project needs its own port or its own server process.

```mermaid
flowchart LR
    B["Browser<br/>requests a hostname on port 80"] --> N["nginx<br/>matches server_name<br/>serves static files<br/>sends .php to PHP-FPM"]
    N --> P["PHP-FPM<br/>runs WordPress code<br/>finds site by host + first folder"]
    P --> D["MariaDB<br/>wp_blogs holds each site's host and path"]
    S["php -S (test shortcut)<br/>replaces nginx + PHP-FPM:<br/>one folder, one port, one request at a time"] -.- N
    S -.- P
```

The hostname in the request decides the site: nginx matches it against `server_name`, and WordPress matches host plus first folder against `wp_blogs`. PHP-FPM alone serves nothing, because it listens only on a socket. nginx alone serves static files, but PHP pages return `502 Bad Gateway`. Without MariaDB, WordPress shows "Error establishing a database connection".

**Resource use.** Measured idle on a 16 GB laptop, the three services used about 270 MB of RAM and 0% CPU: MariaDB 150 MB, PHP-FPM 65 MB, nginx 58 MB. An idle site costs nothing extra; a PHP worker uses memory only while a request runs. For manual control, keep the services disabled at boot and start them when needed:

```bash
sudo systemctl start mariadb php8.5-fpm nginx
sudo systemctl stop nginx php8.5-fpm mariadb
```

## Lessons learned

- **Files copy, databases do not.** Check `DB_NAME` before you change anything in a copied WordPress site.
- **Read the core code when a message seems wrong.** The "installation is in a directory" message hid a hostname check that is four lines long.
- **`*.localhost` is a free wildcard domain** for local Multisite work, with no DNS or hosts-file setup.
- **`php -S` is single-threaded.** Any feature that calls its own site (installer checks, wp-cron, Site Health) can time out. Use `PHP_CLI_SERVER_WORKERS` or a real web server.
- **A sub-domain network can hold any domain and path.** Create the site with a temporary sub-domain, then edit its Site Address.
- **Set `COOKIE_DOMAIN` to `''`** when sites use hostnames outside the network domain.
- **Each `define()` once.** PHP keeps the first value, so a second line added below the old one changes nothing.
