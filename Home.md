# zilleali/mikrotik-laravel

> MikroTik RouterOS API for Laravel — Built by an MTCNA-certified ISP engineer.

## Quick Install

```bash
composer require zilleali/mikrotik-laravel
php artisan vendor:publish --tag=mikrotik-config
```
## Documentation

| Page | Description |
|---|---|
| [Getting Started](Getting-Started) | Installation, configuration, basic usage |
| [v1.0.0 — Initial Release](v1.0.0) | 12 managers, events, commands, caching |
| [v1.1.0 — SSL & Bridge](v1.1.0) | SSL connection, Bridge Manager, ConnectionPool |
| [v1.2.0 — ISP Managers](v1.2.0) | 10 new ISP-focused managers |
| [v1.2.1 — Security Fix](v1.2.1) | CI hardening, gitignore fix |
| [Managers Reference](Managers-Reference) | All 22 managers — methods and examples |
| [Configuration](Configuration) | config/mikrotik.php — all options |
| [Events](Events) | Laravel events — SessionCreated, RouterUnreachable |
| [Artisan Commands](Artisan-Commands) | mikrotik:ping, mikrotik:sync, mikrotik:monitor |
| [Multi-Router Setup](Multi-Router-Setup) | Managing multiple routers |
| [SSL Setup](SSL-Setup) | TLS encrypted API connection |
| [Caching](Caching) | CachingProxy — reduce router API load |
| [Rate Limiting](Rate-Limiting) | RateLimiter — throttle API calls |
| [NexaLink Integration](NexaLink-Integration) | Using package in ISP SaaS |
| [Changelog](Changelog) | Full version history |

## Versions

| Version | Date | Highlights |
|---|---|---|
| [v1.2.1](v1.2.1) | 2026-05-20 | Security fixes |
| [v1.2.0](v1.2.0) | 2026-05-19 | 10 ISP managers |
| [v1.1.0](v1.1.0) | 2026-05-18 | SSL, Bridge, Pool |
| [v1.0.0](v1.0.0) | 2026-05-16 | Initial release |

## Links

- **GitHub:** https://github.com/Zilleali/mikrotik-laravel
- **Packagist:** https://packagist.org/packages/zilleali/mikrotik-laravel
- **Author:** https://zilleali.com
- **Issues:** https://github.com/Zilleali/mikrotik-laravel/issues