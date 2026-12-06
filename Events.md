# Events

Laravel events fired by `zilleali/mikrotik-laravel`.

---

## Available Events

| Event | Fired When |
|---|---|
| `SessionCreated` | PPPoE/Hotspot session manually dispatched |
| `SessionDisconnected` | PPPoE/Hotspot session manually dispatched |
| `RouterConnected` | Successful connection to router |
| `RouterUnreachable` | Router unreachable after all retry attempts |

---

## Setup

Register listeners in `EventServiceProvider`:

```php
use ZillEAli\MikrotikLaravel\Events\SessionCreated;
use ZillEAli\MikrotikLaravel\Events\SessionDisconnected;
use ZillEAli\MikrotikLaravel\Events\RouterConnected;
use ZillEAli\MikrotikLaravel\Events\RouterUnreachable;

protected $listen = [
    SessionCreated::class => [
        UpdateSubscriberStatusListener::class,
        LogSessionListener::class,
    ],
    SessionDisconnected::class => [
        UpdateSubscriberStatusListener::class,
    ],
    RouterConnected::class => [
        LogRouterConnectionListener::class,
    ],
    RouterUnreachable::class => [
        SendNocAlertListener::class,
        LogRouterDownListener::class,
    ],
];
```

---

## SessionCreated

Fired when a PPPoE or Hotspot session starts.
Must be dispatched manually from your application.

```php
MikroTik::dispatchSessionCreated(
    username: 'ali-home',
    ip:       '10.0.0.1',
    service:  'pppoe',    // 'pppoe' or 'hotspot'
    mac:      'AA:BB:CC:DD:EE:FF'
);
```

**Event properties:**
```php
$event->username;   // 'ali-home'
$event->ip;         // '10.0.0.1'
$event->router;     // 'default' or named router
$event->service;    // 'pppoe' or 'hotspot'
$event->macAddress; // 'AA:BB:CC:DD:EE:FF' or null
```

---

## SessionDisconnected

Fired when a PPPoE or Hotspot session ends.

```php
MikroTik::dispatchSessionDisconnected(
    username: 'ali-home',
    ip:       '10.0.0.1',
    uptime:   '2h14m',
    reason:   'manual'
);
```

**Event properties:**
```php
$event->username; // 'ali-home'
$event->router;   // router the session was dropped on, e.g. 'default' or 'branch'
$event->service;  // 'pppoe' or 'hotspot'
$event->ip;       // '10.0.0.1' or null
$event->uptime;   // '2h14m' or null
$event->reason;   // see table below
```

**Fired automatically by `PppoeManager`** whenever it drops a live session:

| Method | `reason` |
|---|---|
| `kickSession($name)` | `manual` |
| `suspend($name)` *(v1.9.0)* | `suspended` |
| `changeProfile($name, $profile)` *(v1.9.0)* | `profile-changed` |

`$event->router` is the router the call ran on — `MikroTik::on('branch')`, a one-shot `MikroTik::router('branch')`, or each router of `MikroTik::fleet()`. *(Before v1.9.0 these automatic events always reported `default`.)*

```php
Event::listen(SessionDisconnected::class, function (SessionDisconnected $event) {
    if ($event->reason === 'suspended') {
        Subscriber::where('username', $event->username)
            ->update(['status' => 'suspended', 'nas' => $event->router]);
    }
});
```

---

## RouterConnected

Fired automatically when a connection to a router succeeds.

**Event properties:**
```php
$event->host;   // '192.168.88.1'
$event->port;   // 8728
$event->router; // 'default' or named router
```

**Example listener:**
```php
class LogRouterConnectionListener
{
    public function handle(RouterConnected $event): void
    {
        Log::info("Router connected: {$event->router} ({$event->host}:{$event->port})");
    }
}
```

---

## RouterUnreachable

Fired automatically when all retry attempts fail.

**Event properties:**
```php
$event->host;      // '192.168.88.1'
$event->port;      // 8728
$event->router;    // 'default' or named router
$event->attempts;  // 3
$event->error;     // 'Connection refused'
$event->exception; // ConnectionException instance or null
```

**Example listener — NOC alert:**
```php
class SendNocAlertListener
{
    public function handle(RouterUnreachable $event): void
    {
        // Send alert to NOC team
        Notification::send(
            User::role('noc')->get(),
            new RouterDownNotification($event->router, $event->host)
        );

        Log::critical("Router unreachable: {$event->router}", [
            'host'     => $event->host,
            'attempts' => $event->attempts,
            'error'    => $event->error,
        ]);
    }
}
```

---

← [Configuration](Configuration) | [Artisan Commands →](Artisan-Commands)

---

> 📝 **Found an error or missing info?**  
> [Edit this page](https://github.com/Zilleali/mikrotik-laravel/wiki) or [open an issue](https://github.com/Zilleali/mikrotik-laravel/issues/new?template=bug_report.yml) to suggest improvements.