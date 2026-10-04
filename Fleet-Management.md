# Fleet Management

Run the same operation on every router from one place. Available since **v1.8.0**.

`MikroTik::fleet()` loops over every configured router, runs your operation on each one and returns a `FleetResult`. An unreachable POP is recorded as a failure and the rest of the fleet still runs. One dead site never breaks the whole dashboard.

---

## Configuration

Fleet uses the same `routers` array as [Multi-Router Setup](Multi-Router-Setup). Add an optional `groups` key to tag routers by region, tier or link type:

```php
// config/mikrotik.php
'routers' => [
    'pop-khi-1' => [
        'host'     => '10.10.1.1',
        'username' => 'api',
        'password' => env('MIKROTIK_KHI1_PASS'),
        'groups'   => ['karachi', 'fiber'],
    ],
    'pop-khi-2' => [
        'host'     => '10.10.2.1',
        'username' => 'api',
        'password' => env('MIKROTIK_KHI2_PASS'),
        'groups'   => ['karachi', 'wireless'],
    ],
    'pop-lhr-1' => [
        'host'     => '10.20.1.1',
        'username' => 'api',
        'password' => env('MIKROTIK_LHR1_PASS'),
        'groups'   => ['lahore', 'fiber'],
    ],
],

'fleet' => [
    // Also include the top-level "default" router in fleet operations.
    // Set false when the default router is also listed in 'routers',
    // so it isn't queried (and its sessions counted) twice.
    'include_default' => (bool) env('MIKROTIK_FLEET_INCLUDE_DEFAULT', true),
],
```

```env
MIKROTIK_FLEET_INCLUDE_DEFAULT=false
```

---

## Selecting Routers

```php
MikroTik::fleet()->routers();                        // ['default', 'pop-khi-1', 'pop-khi-2', 'pop-lhr-1']

MikroTik::fleet()->group('karachi')->routers();      // ['pop-khi-1', 'pop-khi-2']
MikroTik::fleet()->only('pop-khi-1', 'pop-lhr-1');   // explicit list, throws for unknown names
MikroTik::fleet()->except('default');                // everything else
MikroTik::fleet()->group('fiber')->except('pop-lhr-1');

MikroTik::getRouterNames();                          // all configured names
MikroTik::getRouterNames('lahore');                  // ['pop-lhr-1']
```

Selection methods return a new instance and never modify the original fleet. The `default` router is never part of a group.

---

## Monitoring

```php
// Health snapshot per router
$health = MikroTik::fleet()->health();

$health->get('pop-khi-1');
// [
//     'identity'            => 'POP-KHI-1',
//     'version'             => '7.16.1',
//     'board'               => 'CCR2004-1G-12S+2XS',
//     'uptime'              => '23d4h12m',
//     'cpu_load'            => 18,
//     'free_memory'         => 3221225472,
//     'total_memory'        => 4294967296,
//     'memory_used_percent' => 25.0,
//     'latency_ms'          => 14.2,
// ]

$health->failedRouters();      // ['pop-lhr-1']
$health->error('pop-lhr-1');   // ConnectionException

// Reachability
MikroTik::fleet()->reachable();     // ['pop-khi-1', 'pop-khi-2']
MikroTik::fleet()->unreachable();   // ['pop-lhr-1']

// Sessions
MikroTik::fleet()->activeSessionCounts()->successful();
// ['pop-khi-1' => ['pppoe' => 812, 'hotspot' => 40], ...]

MikroTik::fleet()->group('karachi')->totalActiveSessions();
// ['pppoe' => 1530, 'hotspot' => 95, 'total' => 1625]
```

`totalActiveSessions()` only counts routers that responded.

---

## Subscriber Lookup

Find which NAS a subscriber is on without knowing it in advance. This is useful for support tickets and billing.

```php
MikroTik::fleet()->findPppoeSession('ali-home');
// ['pop-khi-2' => ['name' => 'ali-home', 'address' => '100.64.12.9', 'uptime' => '3h12m', ...]]

MikroTik::fleet()->findSessionByIp('100.64.12.9');   // PPPoE session by IP
MikroTik::fleet()->findHotspotSession('voucher-77'); // Hotspot active host by user
```

Each method returns `router name => row`, or `[]` when the user is offline. A user can show up on more than one router (stale sessions or shared credentials), so every match is returned. Unreachable routers are skipped.

---

## Billing Suspension Across All Routers

```php
// 1. Disable the secret wherever it is defined (centralised secrets example)
MikroTik::on('pop-khi-1')->pppoe()->disableSecret('ali-home');

// 2. Kick the live session on every router the user is online on
$kicked = MikroTik::fleet()->kickPppoeEverywhere('ali-home');   // ['pop-khi-2']
```

Each kick is logged at `critical` with the router name. A failed kick on one router is logged and skipped; the routers that succeeded are returned.

---

## Custom Operations — `each()`

`each()` runs any callback on every selected router. The callback gets a manager **pinned** to that router, plus the router name:

```php
use ZillEAli\MikrotikLaravel\MikrotikManager;

$queues = MikroTik::fleet()->group('fiber')->each(
    fn (MikrotikManager $router, string $name) => $router->queue()->getSimpleQueues()
);

foreach ($queues as $routerName => $rows) {
    // successful routers only
}

// Several calls in one callback all hit the same router
$report = MikroTik::fleet()->each(fn (MikrotikManager $r) => [
    'identity' => $r->system()->getIdentity(),
    'leases'   => count($r->dhcp()->getLeases()),
    'pppoe'    => count($r->pppoe()->getActiveSessions()),
]);
```

Any exception thrown inside the callback is caught, logged as a warning and stored in the result.

---

## FleetResult

| Method | Returns |
|---|---|
| `successful()` | `array<router, value>` for routers that succeeded |
| `failed()` | `array<router, Throwable>` |
| `get($router, $default = null)` | Value for one router, or the default |
| `error($router)` | Exception for one router, or `null` |
| `succeeded($router)` | `bool` |
| `succeededRouters()` / `failedRouters()` | Router name lists |
| `hasFailures()` / `allSucceeded()` | `bool` |
| `map(fn ($value, $router) => ...)` | New `FleetResult`, errors kept |
| `toArray()` | `['results' => [...], 'errors' => [router => message]]` — JSON-ready |
| `count()` | Successes + failures |

`FleetResult` is iterable over the successful results only.

---

## Pinned Router — `MikroTik::on()`

`router()` resets to `default` after one manager call. `on()` returns a manager that stays on the router, so you can make several calls in a row. It shares the connection pool, so no extra TCP connections are opened.

```php
$khi = MikroTik::on('pop-khi-1');

$cpu      = $khi->system()->getCpuLoad();
$sessions = $khi->pppoe()->getActiveSessions();
$leases   = $khi->dhcp()->getLeases();

$khi->currentRouterName();   // 'pop-khi-1'
```

`on()` throws `ConnectionException` straight away for an unknown router name.

---

## Artisan — `mikrotik:fleet`

```bash
php artisan mikrotik:fleet                          # all routers
php artisan mikrotik:fleet --group=karachi          # one group
php artisan mikrotik:fleet --router=pop-khi-1 --router=pop-lhr-1
php artisan mikrotik:fleet --json                   # for scripts / monitoring
```

```Output
+-----------+--------+-----------+---------+-----+-------+-----------+------------+
| Router    | Status | Identity  | Version | CPU | RAM   | Uptime    | PPPoE / HS |
+-----------+--------+-----------+---------+-----+-------+-----------+------------+
| pop-khi-1 | UP     | POP-KHI-1 | 7.16.1  | 18% | 25%   | 23d4h12m  | 812 / 40   |
| pop-khi-2 | UP     | POP-KHI-2 | 7.15.3  | 31% | 41.2% | 9d1h3m    | 718 / 55   |
| pop-lhr-1 | DOWN   | -         | -       | -   | -     | -         | -          |
+-----------+--------+-----------+---------+-----+-------+-----------+------------+
  [pop-lhr-1] Failed to connect to router 'pop-lhr-1' (10.20.1.1:8728) after 3 attempt(s).
2/3 routers reachable.
```

Exits with a non-zero code when any router is down, so you can run it from cron or an uptime check:

```php
$schedule->command('mikrotik:fleet --json')
    ->everyFiveMinutes()
    ->onFailure(fn () => Notification::route('mail', 'noc@example.com')->notify(new PopDown()));
```

---

## Testing

`MikrotikFake` covers `on()` and `fleet()`. Every router shares one fake client, so assertions see all queries:

```php
$fake = MikrotikFake::fake([
    '/ppp/active/print' => [['.id' => '*1', 'name' => 'ali-home']],
]);

MikroTik::fleet()->kickPppoeEverywhere('ali-home');

$fake->assertQueried('/ppp/active/remove');
```

---

← [Multi-Router Setup](Multi-Router-Setup) | [SSL Setup →](SSL-Setup)

---

> 📝 **Found an error or missing info?**  
> [Edit this page](https://github.com/Zilleali/mikrotik-laravel/wiki) or [open an issue](https://github.com/Zilleali/mikrotik-laravel/issues/new?template=bug_report.yml) to suggest improvements.