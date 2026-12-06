# Configuration

Full reference for `config/mikrotik.php`.

---

## Publish Config

```bash
php artisan vendor:publish --tag=mikrotik-config
```

> **Upgrading to v1.9.0 with a published config?** Add the `logging` and `wireless` blocks below, or republish with `--force`. Without the `logging` block the `MIKROTIK_LOG_*` variables have no effect.

---

## Full Configuration

```php
// config/mikrotik.php

return [

    // ─── Default Router ───────────────────────────────────────
    'host'     => env('MIKROTIK_HOST', '192.168.10.1'),
    'port'     => (int) env('MIKROTIK_PORT', 8728),
    'username' => env('MIKROTIK_USER', 'test'),
    'password' => env('MIKROTIK_PASS', 'test'),
    'timeout'  => (int) env('MIKROTIK_TIMEOUT', 10),

    // ─── SSL ──────────────────────────────────────────────────
    'ssl'          => env('MIKROTIK_SSL', false),
    'verify_peer'  => env('MIKROTIK_SSL_VERIFY', false),
    'ca_cert_path' => env('MIKROTIK_SSL_CA_CERT', null),

    // ─── Retry ────────────────────────────────────────────────
    'retry_attempts' => (int) env('MIKROTIK_RETRY_ATTEMPTS', 3),
    'retry_delay'    => (int) env('MIKROTIK_RETRY_DELAY', 1000), // milliseconds

    // ─── Socket ───────────────────────────────────────────────
    'socket_timeout'          => (int) env('MIKROTIK_SOCKET_TIMEOUT', 30),
    'socket_blocking'         => (bool) env('MIKROTIK_SOCKET_BLOCKING', true),
    'throw_timeout_exception' => (bool) env('MIKROTIK_THROW_TIMEOUT_EXCEPTION', true),

    // ─── SSH (ExportManager) ──────────────────────────────────
    'ssh_port'        => (int) env('MIKROTIK_SSH_PORT', 22),
    'ssh_private_key' => env('MIKROTIK_SSH_KEY', '~/.ssh/id_rsa'),
    'ssh_timeout'     => (int) env('MIKROTIK_SSH_TIMEOUT', 30),

    // ─── Logging (v1.9.0) ─────────────────────────────────────
    'logging' => [
        'enabled' => (bool) env('MIKROTIK_LOG_ENABLED', true),
        'channel' => env('MIKROTIK_LOG_CHANNEL', 'stack'),
        'level'   => env('MIKROTIK_LOG_LEVEL', 'info'),
    ],

    // ─── Multi-Router ─────────────────────────────────────────
    'routers' => [
        // 'branch' => [
        //     'host'     => '10.0.0.1',
        //     'port'     => 8728,
        //     'username' => 'api',
        //     'password' => env('MIKROTIK_BRANCH_PASS', ''),
        //     'ssl'      => false,
        //     'groups'   => ['north'],           // used by MikroTik::fleet()->group()
        // ],
    ],

    // ─── Fleet (v1.8.0) ───────────────────────────────────────
    'fleet' => [
        'include_default' => (bool) env('MIKROTIK_FLEET_INCLUDE_DEFAULT', true),
    ],

    // ─── Wireless (v1.9.0) ────────────────────────────────────
    'wireless' => [
        'driver' => env('MIKROTIK_WIRELESS_DRIVER', 'auto'),
    ],

];
```

---

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `MIKROTIK_HOST` | `192.168.10.1` | Router IP address |
| `MIKROTIK_PORT` | `8728` | API port (8728 plain, 8729 SSL) |
| `MIKROTIK_USER` | `test` | RouterOS username |
| `MIKROTIK_PASS` | `test` | RouterOS password |
| `MIKROTIK_TIMEOUT` | `10` | Connection timeout in seconds |
| `MIKROTIK_SSL` | `false` | Enable SSL connection |
| `MIKROTIK_SSL_VERIFY` | `false` | Verify SSL certificate |
| `MIKROTIK_SSL_CA_CERT` | `null` | CA certificate path |
| `MIKROTIK_RETRY_ATTEMPTS` | `3` | Max connection attempts |
| `MIKROTIK_RETRY_DELAY` | `1000` | Delay between retries (ms) |
| `MIKROTIK_SOCKET_TIMEOUT` | `30` | Seconds to wait for a reply word |
| `MIKROTIK_SOCKET_BLOCKING` | `true` | Blocking socket mode |
| `MIKROTIK_THROW_TIMEOUT_EXCEPTION` | `true` | `false` returns an empty result on timeout instead of throwing |
| `MIKROTIK_SSH_PORT` | `22` | SSH port for ExportManager |
| `MIKROTIK_SSH_KEY` | `~/.ssh/id_rsa` | SSH private key for ExportManager |
| `MIKROTIK_SSH_TIMEOUT` | `30` | SSH timeout in seconds |
| `MIKROTIK_LOG_ENABLED` | `true` | `false` turns all package logging off *(v1.9.0)* |
| `MIKROTIK_LOG_CHANNEL` | `stack` | Log channel from `config/logging.php` *(v1.9.0)* |
| `MIKROTIK_LOG_LEVEL` | `info` | Level for routine writes — see [Logging](#logging) *(v1.9.0)* |
| `MIKROTIK_FLEET_INCLUDE_DEFAULT` | `true` | Include the top-level router in fleet operations |
| `MIKROTIK_WIRELESS_DRIVER` | `auto` | `auto`, `wireless`, `wifi` or `wifiwave2` — see [Wireless](#wireless) *(v1.9.0)* |

> Before v1.9.0 this page listed `MIKROTIK_USERNAME` / `MIKROTIK_PASSWORD`. The package reads **`MIKROTIK_USER`** / **`MIKROTIK_PASS`**.

---

## Logging

Every manager write — create, update, delete, kick, suspend, plan change — is logged through `MikrotikLogger`.

| Kind of write | Level |
|---|---|
| Destructive (remove, delete, flush, kick, suspend) | `warning`, always |
| Enable / disable, security-sensitive (router users, firewall, scripts, RADIUS, routes, WireGuard) | `warning` |
| Routine creates / updates | `MIKROTIK_LOG_LEVEL` (default `info`) |

Passwords and secrets are never written to logs: creates log identifying fields only, updates log the names of changed fields.

```env
# Send package logs to their own channel
MIKROTIK_LOG_CHANNEL=mikrotik

# Keep routine writes out of an info-threshold channel, keep the audit trail
MIKROTIK_LOG_LEVEL=debug

# Turn package logging off entirely
MIKROTIK_LOG_ENABLED=false
```

---

## Wireless

`MikroTik::wireless()` supports both MikroTik wireless stacks with the same methods:

| Driver | Menu | Routers |
|---|---|---|
| `wireless` | `/interface/wireless` | RouterOS 6, RouterOS 7 on older hardware |
| `wifi` | `/interface/wifi` | RouterOS 7.13+ WiFi package |
| `wifiwave2` | `/interface/wifiwave2` | WiFi package on RouterOS 7.12 and earlier |
| `auto` (default) | detected | probed once per router on first use |

`auto` works for fleets that mix old and new routers. Force a driver only if detection does not suit your setup:

```env
MIKROTIK_WIRELESS_DRIVER=wifi
```

```php
MikroTik::wireless()->getDriver();       // 'wireless' | 'wifi' | 'wifiwave2'
MikroTik::wireless()->isWifiPackage();   // true on RouterOS 7 WiFi
```

---

## Examples

### Basic Setup
```env
MIKROTIK_HOST=192.168.88.1
MIKROTIK_PORT=8728
MIKROTIK_USER=admin
MIKROTIK_PASS=your-password
MIKROTIK_TIMEOUT=10
```

### SSL Setup
```env
MIKROTIK_HOST=192.168.88.1
MIKROTIK_PORT=8729
MIKROTIK_SSL=true
MIKROTIK_SSL_VERIFY=false
MIKROTIK_USER=admin
MIKROTIK_PASS=your-password
```

### With Retry
```env
MIKROTIK_RETRY_ATTEMPTS=3
MIKROTIK_RETRY_DELAY=2000
```

### Multi-Router
```php
// config/mikrotik.php
'routers' => [
    'main' => [
        'host'     => '192.168.1.1',
        'username' => 'admin',
        'password' => 'secret',
    ],
    'branch' => [
        'host'     => '192.168.2.1',
        'username' => 'admin',
        'password' => 'secret',
        'ssl'      => true,
        'port'     => 8729,
    ],
    'edge' => [
        'host'     => '10.0.0.1',
        'username' => 'monitor',
        'password' => 'readonly',
        'timeout'  => 5,
    ],
],
```

```php
// Usage
MikroTik::router('main')->pppoe()->getActiveSessions();
MikroTik::router('branch')->system()->getCpuLoad();
MikroTik::router('edge')->interfaces()->getRunningInterfaces();
```

---

← [Managers Reference](Managers-Reference) | [Events →](Events)

---

> 📝 **Found an error or missing info?**  
> [Edit this page](https://github.com/Zilleali/mikrotik-laravel/wiki) or [open an issue](https://github.com/Zilleali/mikrotik-laravel/issues/new?template=bug_report.yml) to suggest improvements.
