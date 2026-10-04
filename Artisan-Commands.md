# Artisan Commands

Four built-in Artisan commands for router management.

---

## Available Commands

| Command | Description |
|---|---|
| `mikrotik:ping` | Test router TCP connectivity |
| `mikrotik:sync` | Sync router data to Laravel cache |
| `mikrotik:monitor` | Live terminal health monitor |
| `mikrotik:fleet` | Health + sessions table for all routers *(v1.8.0)* |

---

## mikrotik:ping

Test TCP connectivity to the router.

```bash
# Default router
php artisan mikrotik:ping

# Named router
php artisan mikrotik:ping --router=branch
php artisan mikrotik:ping --router=edge
```

**Output:**
Testing connection to 192.168.88.1:8728...
✓ Connected successfully
Router: MyISPRouter
RouterOS: 7.14.3
Uptime: 14d6h32m

**Use cases:**
- Test router connectivity after config change
- Verify credentials are correct
- Health check in deployment scripts

---

## mikrotik:sync

Sync router data to Laravel cache for fast dashboard loading.

```bash
# Sync default router
php artisan mikrotik:sync

# Sync named router
php artisan mikrotik:sync --router=main
```

**What gets cached:**
- Active PPPoE sessions
- Active Hotspot hosts
- System resources (CPU, RAM, uptime)
- Interface list and status

**Schedule in Kernel.php:**
```php
// app/Console/Kernel.php
protected function schedule(Schedule $schedule): void
{
    // Sync every minute for NOC dashboard
    $schedule->command('mikrotik:sync')->everyMinute();

    // Sync all routers
    $schedule->command('mikrotik:sync --router=main')->everyMinute();
    $schedule->command('mikrotik:sync --router=branch')->everyMinute();
}
```

---

## mikrotik:monitor

Real-time terminal health monitor — live updating display.

```bash
# Monitor default router
php artisan mikrotik:monitor

# Monitor named router
php artisan mikrotik:monitor --router=main

# Custom refresh interval (seconds)
php artisan mikrotik:monitor --interval=5
```

**Display includes:**
```Output
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
MikroTik Monitor — MyISPRouter
192.168.88.1 | RouterOS 7.14.3
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CPU Load:      12%
RAM Usage:     45%
Uptime:        14d6h32m
Temperature:   48°C
PPPoE Sessions:   142
Hotspot Hosts:     38
Total Active:     180
Last updated: 14:30:05
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Press Ctrl+C to exit
```

> **Fixed in v1.8.0:** `mikrotik:sync --router=X` and `mikrotik:monitor --router=X` now send every query to router X. Before v1.8.0 only the first query went to X; system and hotspot data came from the default router.

---

## mikrotik:fleet

One-screen overview of every configured router (v1.8.0).

```bash
php artisan mikrotik:fleet                          # all routers
php artisan mikrotik:fleet --group=karachi          # routers tagged with a group
php artisan mikrotik:fleet --router=main --router=branch
php artisan mikrotik:fleet --json                   # machine-readable
```

Shows status, identity, RouterOS version, CPU, RAM, uptime and PPPoE / Hotspot sessions per router. Exits non-zero when any router is down, so it works as a cron or uptime check.

See [Fleet Management](Fleet-Management) for router groups and the `MikroTik::fleet()` API.

---

← [Events](Events) | [Multi-Router Setup →](Multi-Router-Setup)

---

> 📝 **Found an error or missing info?**  
> [Edit this page](https://github.com/Zilleali/mikrotik-laravel/wiki) or [open an issue](https://github.com/Zilleali/mikrotik-laravel/issues/new?template=bug_report.yml) to suggest improvements.