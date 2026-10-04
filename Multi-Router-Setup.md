# Multi-Router Setup

Manage multiple MikroTik routers from one Laravel application.

---

## Configuration

```php
// config/mikrotik.php
return [
    // Default router
    'host'     => env('MIKROTIK_HOST', '192.168.88.1'),
    'username' => env('MIKROTIK_USERNAME', 'admin'),
    'password' => env('MIKROTIK_PASSWORD', ''),

    // Named routers
    'routers' => [
        'main' => [
            'host'     => '192.168.1.1',
            'port'     => 8728,
            'username' => 'admin',
            'password' => 'secret',
            'timeout'  => 10,
        ],
        'branch-khi' => [
            'host'     => '192.168.2.1',
            'port'     => 8728,
            'username' => 'admin',
            'password' => 'secret',
        ],
        'branch-lhr' => [
            'host'     => '10.0.0.1',
            'port'     => 8729,
            'username' => 'admin',
            'password' => 'secret',
            'ssl'      => true,
        ],
        'edge-pop1' => [
            'host'     => '172.16.0.1',
            'username' => 'monitor',
            'password' => 'readonly',
            'timeout'  => 5,
        ],
    ],
];
```

---

## Usage

```php
// Default router (from top-level config)
MikroTik::pppoe()->getActiveSessions();

// Named router — resets to default after each call
MikroTik::router('main')->pppoe()->getActiveSessions();
MikroTik::router('branch-khi')->system()->getCpuLoad();
MikroTik::router('branch-lhr')->hotspot()->getActiveHosts();

// Chain multiple calls on same router — use on() (v1.8.0)
$main     = MikroTik::on('main');
$sessions = $main->pppoe()->getActiveSessions();
$cpu      = $main->system()->getCpuLoad();
// router() resets to default after every manager call; on() stays pinned

// Check all routers health — one call (v1.8.0)
$health = MikroTik::fleet()->health();

foreach ($health->successful() as $router => $h) {
    echo "{$router}: CPU {$h['cpu_load']}% | Uptime {$h['uptime']}";
}

foreach ($health->failed() as $router => $e) {
    echo "{$router}: UNREACHABLE — {$e->getMessage()}";
}
```

> **v1.8.0:** for health, session lookup, kicks and router groups across every router, see [Fleet Management](Fleet-Management).

---

## ConnectionPool with Multi-Router

```php
// Pool caches connections per router name
MikroTik::router('main')->pppoe()->getActiveSessions();   // connects
MikroTik::router('main')->system()->getCpuLoad();          // reuses connection
MikroTik::router('branch-khi')->pppoe()->getActiveSessions(); // new connection

// Pool status
$pool = MikroTik::getPool();
$pool->getNames();    // ['main', 'branch-khi']
$pool->count();       // 2
$pool->getSummary();  // ['main' => ['connected' => true], ...]

// Disconnect specific router
MikroTik::disconnect('branch-khi');

// Disconnect all
MikroTik::disconnectAll();
```

---

## NexaLink Pattern — ISP Multi-Site

```php
// Get all sites summary for NOC dashboard
class NocDashboardService
{
    protected array $routers = ['pop1', 'pop2', 'pop3', 'pop4'];

    public function getAllSitesSummary(): array
    {
        $summary = [];

        foreach ($this->routers as $router) {
            try {
                $summary[$router] = [
                    'status'   => 'online',
                    'cpu'      => MikroTik::router($router)->system()->getCpuLoad(),
                    'sessions' => MikroTik::router($router)->sessionMonitor()->getSummary(),
                    'uptime'   => MikroTik::router($router)->system()->getUptime(),
                ];
            } catch (\Exception $e) {
                $summary[$router] = [
                    'status' => 'offline',
                    'error'  => $e->getMessage(),
                ];
            }
        }

        // Cleanup connections
        MikroTik::disconnectAll();

        return $summary;
    }
}
```

---

← [Artisan Commands](Artisan-Commands) | [Fleet Management →](Fleet-Management)

---

> 📝 **Found an error or missing info?**  
> [Edit this page](https://github.com/Zilleali/mikrotik-laravel/wiki) or [open an issue](https://github.com/Zilleali/mikrotik-laravel/issues/new?template=bug_report.yml) to suggest improvements.