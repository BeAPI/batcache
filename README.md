# Batcache

**Contributors:** automattic, andy, orensol, markjaquith, vnsavage, batmoo, yoavf  
**Tags:** cache, memcache, memcached, redis, object-cache, speed, performance, load, server  
**Requires at least:** 3.2  
**Tested up to:** 5.3.2  
**Stable tag:** 1.7.1	 

Batcache uses the WordPress object cache API to store and serve rendered pages (Redis, Memcached, or any compatible backend).

## Description

Batcache uses the WordPress object cache API to store and serve rendered pages. It works with any object cache backend compatible with the WordPress Object Cache (e.g. Redis, Memcached). It can also optionally cache redirects. It's not as fast as Donncha's WP-Super-Cache but it can be used where file-based caching is not practical or not desired. For instance, any site that is run on more than one server should use Batcache because it allows all servers to use the same storage.

Development testing showed a 40x reduction in page generation times: pages generated in 200ms were served from the cache in 5ms. Traffic simulations with Siege demonstrate that WordPress can handle up to twenty times more traffic with Batcache installed.

Batcache is aimed at preventing a flood of traffic from breaking your site. It does this by serving old pages to new users. This reduces the demand on the web server CPU and the database. It also means some people may see a page that is a few minutes old. However this only applies to people who have not interacted with your web site before. Once they have logged in or left a comment they will always get fresh pages.

Possible future features:

- Comments, edits, and new posts will trigger cache regeneration
- Online installation assistance
- Configuration page
- Stats

## Installation

1. Get a WordPress object cache backend working (Redis, Memcached, or other). See below.

2. Upload `advanced-cache.php` to the `/wp-content/` directory

3. Add this line to the top of `wp-config.php` to activate Batcache:

   ```php
   define('WP_CACHE', true);
   ```

4. Test by reloading a page in your browser several times and then viewing the source. Just above the `</head>` closing tag you should see some Batcache stats.

5. Tweak the options near the top of `advanced-cache.php`

6. *Optional* Upload `batcache.php` (and `batcache-cli.php` in the same folder) to the `/wp-content/plugins/` directory.

### WP-CLI

With [WP-CLI](https://wp-cli.org/) and the optional Batcache Manager plugin active, the following commands are available:

- **`wp batcache flush`** — Flushes the entire object cache (`wp_cache_flush()`). Use with care on multisite or shared Redis/Memcached, since this clears all object cache data, not only HTML page cache.
- **`wp batcache flush --group=<name>`** — Flushes a single object cache group when the backend supports it (`flush_group`, e.g. some Redis setups on WordPress 6.1+). Example: `wp batcache flush --group=batcache` clears only keys in Batcache’s default group (see `$batcache->group` in `advanced-cache.php` if you changed it).

Examples:

```bash
wp batcache flush
wp batcache flush --group=batcache --url=https://example.com/
```

### Object cache backend

Batcache requires a drop-in or plugin that implements the WordPress Object Cache API (e.g. Redis, Memcached, or another compatible backend). Install and configure one before using Batcache.

- **Memcached (reference setup):** Install [memcached](https://memcached.org/) on at least one server (default: `127.0.0.1:11211`), the [PECL memcached extension](http://pecl.php.net/package/memcache), and the [Memcached Object Cache](https://wordpress.org/plugins/memcached/) plugin. This was the original Batcache dependency and remains a common choice.
- **Redis:** Use a Redis object cache drop-in or plugin (e.g. Redis Object Cache) and configure your Redis server.
- Other backends compatible with the WordPress Object Cache API will work as well.

## Frequently Asked Questions

### Should I use this?

Batcache can be used with any WordPress object cache backend (e.g. Redis, Memcached). WP-Super-Cache is preferred for most blogs. If you have more than one web server, try Batcache.

### Why was this written?

Batcache was written to help WordPress.com cope with the massive and prolonged traffic spike on Gizmodo's live blog during Apple events. Live blogs were famous for failing under the load of traffic. Gizmodo's live blog stays up because of Batcache.

Actually all of WordPress.com stays up during Apple events because of Batcache. The traffic is twice the average during Apple events. But the web servers and databases barely feel the difference.

### What does it have to do with bats?

Batcache was named "supercache" when it was written. (It's still called that on WordPress.com.) A few months later, while "supercache" was still private, Donncha released the WP-Super-Cache plugin. It wouldn't be fun to dispute the name or create confusion for users so a name change seemed best. The move from "Super" to "Bat" was inspired by comic book heroes. It has nothing to do with the fact that the author's city is home to the [world's largest urban bat colony](http://www.batcon.org/our-work/regions/usa-canada/protect-mega-populations/cab-intro).

## Development

### PHP quality tools

Install dev dependencies with Composer:

```bash
composer install
```

- **Lint (PHPCS):** `composer lint` — WordPress Coding Standards (WPCS)
- **Auto-fix (PHPCBF):** `composer format` — fix many lint violations automatically
- **Static analysis (PHPStan):** `composer analyze` — level 5 with WordPress stubs

Configuration: `.phpcs.xml.dist`, `phpstan.neon`, `phpstan-baseline.neon`, `.editorconfig`.

## Changelog

The version history is maintained in [changelog.md](changelog.md).
