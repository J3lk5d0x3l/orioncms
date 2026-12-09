

<p align="center"><a href="https://github.com/orion-server/cms" target="_blank"><img src="https://i.imgur.com/ZqE16Ph.png" width="263" alt="OrionCMS Logo"></a></p>

<p align="center">
<a href="https://github.com/orion-server/cms"><img src="https://img.shields.io/github/license/orion-server/cms" alt="License"></a>
<a href="https://github.com/orion-server/cms"><img src="https://img.shields.io/github/last-commit/orion-server/cms" alt="Last Commit"></a>
<a href="https://github.com/orion-server/cms"><img src="https://img.shields.io/github/stars/orion-server" alt="Stars"></a>
</p>

## ⚠️ An important notice about OrionCMS

The original OrionCMS development was paused by its author and the upstream repository was archived. **This fork is actively maintained by J3lk5d0x3l** and is where OrionCMS now lives and evolves.

If you use OrionCMS or are reading this intending to use it, **listen up: it is still a safe system to use, and you can use it without any problems**. This fork keeps the original features and look, with PHP 8.4 compatibility fixes, localized images (no more third-party hotlinks), session/CSRF fixes and Spanish translation fixes applied on `main`.

The web CMS is fully functional locally today (register/login, home, articles, community, shop, profiles and the Filament housekeeping panel). The emulator + Nitro client entry and a Laravel 12/13 + Filament 4 upgrade are on the roadmap — brought to you by the same community spirit that made Orion great.

**OBS: Important updates (such as vulnerabilities) will continue to be published here.**
**Fork notice:** This repository is maintained by J3lk5d0x3l as a living fork of the archived upstream. It keeps the original OrionCMS features and look, with PHP 8.4 compatibility fixes, localized images (no more Imgur hotlinks), session/CSRF fixes and an in-progress upgrade to Laravel 12/13 + Filament 4. The web CMS is fully functional locally; emulator/Nitro client support is on the roadmap.

## 🌀 Introduction

**OrionCMS** (Content Management System) is a system that promotes **usability** and **manageability** for your hotel. Orion's purpose is to make your experience and that of your players the best experience possible.

**Built with the most modern technologies for websites**, OrionCMS will provide a lot of security and modernity for your hotel, in addition to containing exclusive systems that will make a difference in your day-to-day.

Touching on the subject of differences, the Orion dashboard will surely surprise you. Fully responsive, elegant, secure, and real-time. Most of the updates made to the panel will be reflected in the game, **and that's really surreal**.

# 🌟 What technologies are used in OrionCMS?

The main technologies that make up the structure of Orion and its systems are:

- [Laravel ^10](https://laravel.com/) (locked at 10.48.29 in this fork; Laravel 12/13 upgrade in progress)
- [AlpineJS](https://alpinejs.dev/)
- [TailwindCSS](https://tailwindcss.com/)
- [Filament](https://filamentphp.com/)
- PHP 8.4 (tested) and MariaDB 11.4 (tested) for local development

However, there are several other technologies that make the magic happen:

- [Turbolinks](https://hotwired.dev/)
- [SASS](https://sass-lang.com/)
- [Vite](https://vitejs.dev/)
- [TippyJS](https://atomiks.github.io/tippyjs/)

And others...

# ✅ Supported Emulators

Currently, the only emulator supported by OrionCMS is [Arcturus](https://git.krews.org/morningstar/Arcturus-Community).

## 💻 Local installation (verified on Windows)

Cold-cloning and booting this fork locally (PHP 8.4, MariaDB 11.4):

1. Import the Arcturus Morningstar BaseDB SQL FIRST (the CMS migrations alter emulator tables such as users and permissions): create the database, import BaseDB MS 3.5.5.sql, then continue.
2. Copy .env.example to .env and set DB_PORT/DB_DATABASE/DB_USERNAME/DB_PASSWORD, APP_URL=http://127.0.0.1:8020 and FORCE_HTTPS=false. SESSION_DOMAIN must match the host you browse with (127.0.0.1 if APP_URL uses 127.0.0.1) — otherwise forms fail with 419 Page Expired.
3. Install and migrate:

       composer install
       php artisan key:generate
       php artisan migrate --force
       php artisan db:seed --force

4. Build the frontend and optimize Filament discovery (required on Windows, otherwise pages take 10-30s to boot):

       yarn install
       yarn build
       php artisan filament:optimize

5. Serve:

       php artisan serve --host=127.0.0.1 --port=8020

Notes:
- Some images that upstream hotlinked from Imgur are localized under public/assets/images/local/ (not committed). A fresh clone needs those files downloaded there or the images will appear broken.
- On PHP 8.4 + Windows, if the logged-in home exhausts memory with OPcache JIT enabled, serve with php -d opcache.jit=off artisan serve (see your PHP startup flags).
- Social login buttons stay hidden until real OAuth client IDs are configured (values other than YOUR_CLIENT_ID in .env).
- Never run APP_DEBUG=true or the Debugbar in production.

## 📕 Wiki (Installation)

If you want to install **OrionCMS** in your hotel, know that we have an installation page ready to help you. We have an example in **Linux** and **Windows**.

The wiki site can be accessed [here](https://github.com/Orion-Server/cms/wiki).

## ⚡ Contributors

We have a list of contributors who have helped us in the development of OrionCMS. We are very grateful to everyone who has contributed to the project, and we hope to continue to count on your help.

- **J3lk5d0x3l** - Fork maintainer (this repository)
- **Ekrisium** - FR translations
- **Duckietm** - Linux/NGINX tutorials
- **Object** - DA translations and Docker file
- **Kaio** - Windows/IIS tutorials
- **Lariesse** - TR translations
- **Kamil** - DE translations
- **Assholic** - Amazing GFX

## ✍ Leability Notice

**OrionCMS** is just **a hobby for educational and open-source studies**, so **you agree to assume** all **responsibility for the use of OrionCMS** in your project. The **creator and its developers cannot be held responsible for the misuse of the system**. Rest assured that by using Orion you agree to assume responsibility and consequences for using this system.

## License

The OrionCMS is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
