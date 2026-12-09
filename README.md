# OrionCMS

OrionCMS is a Habbo Retro hotel CMS built with Laravel, Filament, AlpineJS and TailwindCSS.
This repository is a maintained fork of the original Orion-Server/cms (archived upstream),
kept alive with PHP 8.4 compatibility fixes, security hardening and local asset fixes.

> The hotel web (home, articles, community, shop, profiles, housekeeping) is fully
> functional. The emulator/client side (Arcturus Morningstar + Nitro) is the next
> milestone on the roadmap below.

## Features

- News/articles with reactions and comments, photos, leaderboards, staff pages and teams
- Player profiles with customizable home widgets, referrals and notifications
- Web shop (credits, duckets, diamonds, points), purchases history
- Filament housekeeping panel at /admin (missions, bans, hotel settings, logs)
- Two-factor authentication, social login (Google/Facebook/Discord, needs OAuth keys)
- Multi-language UI (en, es, pt_BR, tr, da, nl, fi, fr, de)
- Nitro (HTML5) client entry at /hotel/nitro and legacy Flash entry at /hotel/flash

## Requirements

- PHP 8.4 (tested; composer.json allows ^8.1) with extensions: pdo_mysql, sockets,
  gd, curl, fileinfo, mbstring, openssl, tokenizer, xml, ctype, json
- MariaDB 10.4+ (tested with MariaDB 11.4) or MySQL 5.7+
- Composer 2
- Node.js 20+ (tested on 24) and Yarn classic 1.x
- An Arcturus Morningstar 3.5.5 database (its BaseDB SQL must be imported
  BEFORE running the CMS migrations, the CMS alters emulator tables)

## Local installation (verified on Windows / PHP 8.4)

Clone and install PHP dependencies:

    git clone https://github.com/J3lk5d0x3l/orioncms.git
    cd orioncms
    composer install

Copy and edit the environment file:

    cp .env.example .env

Important local values (adjust to your machine):

    DB_PORT=3308
    DB_DATABASE=orioncms
    DB_USERNAME=orion
    DB_PASSWORD=your-password
    APP_URL=http://127.0.0.1:8020
    FORCE_HTTPS=false
    FLASH_ENABLED=false

Session domain gotcha (this bites everyone):
    SESSION_DOMAIN must match the host you browse with.
    If APP_URL uses 127.0.0.1, set SESSION_DOMAIN=127.0.0.1.
    With a mismatch the session cookie is never sent back and every
    form fails with a 419 "Page Expired" (CSRF token mismatch).

Import the emulator database first, then migrate and seed the CMS:

    mysql -u root -e "CREATE DATABASE orioncms CHARACTER SET utf8mb4;"
    mysql orioncms < "BaseDB MS 3.5.5.sql"
    php artisan key:generate
    php artisan migrate --force
    php artisan db:seed --force

Build the frontend (required, pages need the Vite manifest):

    yarn install
    yarn build

Optimize Filament component discovery (required on Windows,
otherwise every page takes 10-30 seconds to boot):

    php artisan filament:optimize

Serve locally:

    php artisan serve --host=127.0.0.1 --port=8020

Then open http://127.0.0.1:8020/ and register your first account.
To use the housekeeping panel, promote a user (rank 7) in the
database and visit /admin.

### Known local workaround: OPcache JIT

With OPcache JIT enabled, the logged-in home can exhaust memory
during Blade rendering on PHP 8.4 + Windows (guest pages are fine).
If you hit "Allowed memory size exhausted" only when logged in,
serve with JIT disabled:

    php -d opcache.jit=off artisan serve --host=127.0.0.1 --port=8020

## Local assets note

Hotlinked Imgur images (header icons, section icons, navigation icons
and several DB-seeded images) were localized to
public/assets/images/local/ for reliability. Those files are
intentionally NOT committed to this repository (see .git/info/exclude
convention used by maintainers). A fresh clone shows broken images
until those files are downloaded into that folder.

## Security notes

- Laravel 10 is end-of-life upstream. This fork is being modernized
  (Laravel 12/13 + Filament 4 line) — see git history on main.
- Never run APP_DEBUG=true or the Debugbar in production.
- Run composer audit regularly; social login buttons stay hidden
  until real OAuth client credentials are configured in .env.

## Roadmap

- [x] Web CMS fully working locally (register/login/home/shop/community)
- [x] PHP 8.4 compatibility fixes, localized hotlinked images
- [ ] Arcturus Morningstar emulator boot + NitroWebsockets plugin
- [ ] Nitro HTML5 client build and in-hotel entry
- [ ] Local avatar imaging service (replace external imager default)
- [ ] Laravel 12/13 + Filament 4 upgrade

## Credits

Based on OrionCMS by Orion-Server (archived), originally by Nicollas Silva.
Laravel by Taylor Otwell, Filament by Dan Harrin, Habbo Hotel by Sulake.
This fork is maintained by J3lk5d0x3l.

## License

MIT. See LICENSE.
