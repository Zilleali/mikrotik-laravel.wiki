# Versions

All released versions of `zilleali/mikrotik-laravel`.

| Version | Release Date | Highlights | Install |
|---|---|---|---|
| [v1.9.0](v1.9.0) | 2026-12-06 | Subscriber lifecycle, RouterOS 7 WiFi, complete logging, `findX()` lookups | `^1.9.0` |
| [v1.8.1](v1.8.1) | 2026-12-06 | Security dependency refresh, Dependabot targets develop | `^1.8.1` |
| [v1.8.0](v1.8.0) | 2026-10-04 | Fleet management — all routers from one place | `^1.8.0` |
| [v1.7.0](v1.7.0) | 2026-07-04 | MikrotikFake, Pulse card, Diagnostics, SSH export | `^1.7.0` |
| [v1.6.0](v1.6.0) | 2026-06-24 | Centralized logging (MikrotikLogger) | `^1.6.0` |
| [v1.5.0](v1.5.0) | 2026-06-16 | Input validation + silent failure fixes | `^1.5.0` |
| [v1.4.0](v1.4.0) | 2026-05-26 | PHPStan + Better Exceptions | `^1.4.0` |
| [v1.3.0](v1.3.0) | 2026-05-22 | Laravel 13 support | `^1.3.0` |
| [v1.2.0](v1.2.0) | 2026-05-19 | 10 ISP managers | `^1.2.0` |
| [v1.1.0](v1.1.0) | 2026-05-18 | SSL, Bridge, Pool | `^1.1.0` |
| [v1.0.0](v1.0.0) | 2026-05-16 | Initial release | `^1.0.0` |

## Install Specific Version

```bash
# Latest
composer require zilleali/mikrotik-laravel

# Specific version
composer require zilleali/mikrotik-laravel:^1.9.0
composer require zilleali/mikrotik-laravel:^1.8.1
composer require zilleali/mikrotik-laravel:^1.8.0
composer require zilleali/mikrotik-laravel:^1.7.0
```

## Version Support

| Version | PHP | Laravel | Status |
|---|---|---|---|
| v1.9.x | ^8.2 | 11.x / 12.x / 13.x | ✅ Active |
| v1.8.x | ^8.2 | 11.x / 12.x / 13.x | ⚠️ Upgrade to v1.9 |
| v1.3.x – v1.7.x | ^8.2 | 11.x / 12.x / 13.x | ⚠️ Upgrade to v1.9 |
| v1.0.x – v1.2.x | ^8.2 | 11.x / 12.x | ⚠️ Upgrade to v1.9 |

## Manager Count Per Version

| Version | Managers | Tests |
|---|---|---|
| v1.9.x | 25 | 849 |
| v1.8.x | 25 | 540 |
| v1.7.x | 24 | 489 |
| v1.6.x | 22 | 443 |
| v1.5.x | 22 | 433 |
| v1.2.x | 22 | 350+ |
| v1.1.x | 13 | 246+ |
| v1.0.x | 12 | 70+ |