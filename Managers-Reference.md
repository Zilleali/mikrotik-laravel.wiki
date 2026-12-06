# Managers Reference

Complete reference for the managers available in `zilleali/mikrotik-laravel`.

---

## Quick Reference Table

| Manager | Facade Method | Since | Description |
|---|---|---|---|
| PppoeManager | `MikroTik::pppoe()` | v1.0.0 | PPPoE secrets, profiles, sessions, plan changes, suspend |
| HotspotManager | `MikroTik::hotspot()` | v1.0.0 | Hotspot users, profiles, vouchers, active hosts |
| QueueManager | `MikroTik::queue()` | v1.0.0 | Simple/tree queues, bulk limits |
| FirewallManager | `MikroTik::firewall()` | v1.0.0 | Filter, NAT, mangle, address lists |
| SystemManager | `MikroTik::system()` | v1.0.0 | Resources, health, logs, ping |
| InterfaceManager | `MikroTik::interfaces()` | v1.0.0 | Traffic, VLANs, enable/disable |
| DhcpManager | `MikroTik::dhcp()` | v1.0.0 | Leases, static leases, servers |
| WirelessManager | `MikroTik::wireless()` | v1.0.0 | Registration table, access list — legacy wireless and RouterOS 7 WiFi |
| IpPoolManager | `MikroTik::ipPool()` | v1.0.0 | Pools, used addresses, utilization |
| RadiusManager | `MikroTik::radius()` | v1.0.0 | Servers, incoming CoA |
| RouterUserManager | `MikroTik::routerUsers()` | v1.0.0 | Users, groups, sessions |
| VpnManager | `MikroTik::vpn()` | v1.0.0 | WireGuard, L2TP, PPTP |
| BridgeManager | `MikroTik::bridge()` | v1.1.0 | Bridges, ports, host table, filters |
| IpAddressManager | `MikroTik::ipAddress()` | v1.2.0 | IP address CRUD, enable/disable |
| ArpManager | `MikroTik::arp()` | v1.2.0 | ARP table, static entries, MAC lookup |
| DnsManager | `MikroTik::dns()` | v1.2.0 | Static DNS, cache, domain blocking |
| RouteManager | `MikroTik::routes()` | v1.2.0 | Static routes, default gateway |
| NtpManager | `MikroTik::ntp()` | v1.2.0 | NTP config, timezone, sync status |
| ScriptManager | `MikroTik::scripts()` | v1.2.0 | Scripts, schedulers |
| SyslogManager | `MikroTik::syslog()` | v1.2.0 | Remote logging, rules |
| SessionMonitor | `MikroTik::sessionMonitor()` | v1.2.0 | PPPoE + Hotspot session tracking |
| UsageTracker | `MikroTik::usageTracker()` | v1.2.0 | Per-user bandwidth monitoring |
| DiagnosticsManager | `MikroTik::diagnostics()` | v1.7.0 | Health check, API latency, connection info |
| ExportManager | `MikroTik::export()` | v1.7.0 | SSH config export and diff |
| FleetManager | `MikroTik::fleet()` | v1.8.0 | Multi-router health, session lookup, kicks, groups |

---

## Support Classes

| Class | Namespace | Since | Description |
|---|---|---|---|
| RouterosClient | `Connections` | v1.0.0 | Plain TCP API connection |
| RouterosClientSSL | `Connections` | v1.1.0 | TLS encrypted API connection |
| ConnectionPool | `Connections` | v1.1.0 | Persistent connection management |
| CachingProxy | `Support` | v1.0.0 | TTL caching layer |
| RateLimiter | `Support` | v1.2.0 | API call throttling |
| FleetResult | `Support` | v1.8.0 | Per-router results and failures from fleet operations |

---

## Lookups: `getX()` vs `findX()` *(v1.9.0)*

Every lookup that can come back empty has two forms:

| Method | Not found | Use when |
|---|---|---|
| `findX()` | returns `null` | "not found" is a normal outcome |
| `getX()` | returns `null` in 1.x, **throws `ResourceNotFoundException` from v2.0** | the resource must exist |

```php
// Normal outcome — may be null
if ($secret = MikroTik::pppoe()->findSecret('ali-home')) {
    // ...
}

// Must exist — in v2.0 this throws instead of returning null
$secret = MikroTik::pppoe()->getSecret('ali-home');
```

To prepare for v2.0, switch `if (! $x = ...->getX())` checks to `findX()`. `SystemManager::getTemperature()` is not affected — `null` means the router has no sensor.

---

## PppoeManager

**Facade:** `MikroTik::pppoe()`  
**Since:** v1.0.0

| Method | Description |
|---|---|
| `getSecrets()` | All PPPoE secrets |
| `getSecret($name)` | Single secret by name |
| `createSecret($data)` | Create new secret |
| `deleteSecret($name)` | Delete secret |
| `enableSecret($name)` | Enable secret |
| `disableSecret($name)` | Disable secret |
| `bulkEnable($names)` | Enable multiple secrets |
| `bulkDisable($names)` | Disable multiple secrets |
| `getActiveSessions()` | All active PPPoE sessions |
| `getSecretByIp($ip)` | Session by IP address |
| `kickSession($name)` | Disconnect user session |
| `bulkKick($names)` | Disconnect multiple sessions |
| `getProfiles()` | All PPPoE profiles |
| `findSecret($name)` | Like `getSecret()` but returns `null` when not found *(v1.9.0)* |
| `updateSecret($name, $data)` | Update an existing PPPoE secret by username |
| `findSecretByIp($ip)` | Like `getSecretByIp()` but returns `null` when not found *(v1.9.0)* |
| `changeProfile($name, $profile, $kick)` | Move a subscriber to another profile (plan upgrade / downgrade) *(v1.9.0)* |
| `bulkChangeProfile($names, $profile, $kick)` | Change the profile of many subscribers, continuing past failures *(v1.9.0)* |
| `suspend($name)` | Suspend a subscriber: disable the secret and disconnect any live session *(v1.9.0)* |
| `unsuspend($name)` | Restore a suspended subscriber by re-enabling the secret *(v1.9.0)* |
| `getSecretsByProfile($profile)` | Get every secret assigned to a profile — e.g. all subscribers on a plan *(v1.9.0)* |
| `createProfile($data)` | Create a new PPPoE profile (bandwidth plan) |
| `streamSecrets()` | Stream PPPoE secrets (users) one row at a time |
| `streamSessions()` | Stream active PPPoE sessions one row at a time |

---

## HotspotManager

**Facade:** `MikroTik::hotspot()`  
**Since:** v1.0.0

| Method | Description |
|---|---|
| `getUsers()` | All hotspot users |
| `getUser($name)` | Single user by name |
| `createUser($data)` | Create new user |
| `deleteUser($name)` | Delete user |
| `enableUser($name)` | Enable user |
| `disableUser($name)` | Disable user |
| `getActiveHosts()` | Active hotspot sessions |
| `kickHost($name)` | Disconnect active host |
| `generateVouchers($count, $profile, $prefix)` | Generate vouchers |
| `getProfiles()` | All hotspot profiles |
| `findUser($name)` | Like `getUser()` but returns `null` when not found *(v1.9.0)* |
| `updateUser($name, $data)` | Update an existing hotspot user |
| `kickUser($name)` | Disconnect EVERY active session of a hotspot user *(v1.9.0)* |
| `createProfile($data)` | Create a new hotspot user profile |
| `updateProfile($name, $data)` | Update a hotspot user profile — e.g. change a plan's rate-limit *(v1.9.0)* |
| `deleteProfile($name)` | Delete a hotspot user profile *(v1.9.0)* |
| `streamUsers()` | Stream hotspot users one row at a time |
| `streamSessions()` | Stream active hotspot sessions one row at a time |

---

## QueueManager

**Facade:** `MikroTik::queue()`  
**Since:** v1.0.0

| Method | Description |
|---|---|
| `getSimpleQueues()` | All simple queues |
| `getSimpleQueue($name)` | Single queue by name |
| `createSimpleQueue($data)` | Create new queue |
| `updateQueue($name, $data)` | Update queue |
| `deleteQueue($name)` | Delete queue |
| `setLimit($name, $upload, $download)` | Set bandwidth limit |
| `bulkSetLimit($users)` | Set limits for multiple users |
| `enableQueue($name)` | Enable queue |
| `disableQueue($name)` | Disable queue |
| `getTreeQueues()` | All tree queues |
| `findSimpleQueue($name)` | Like `getSimpleQueue()` but returns `null` when not found *(v1.9.0)* |
| `createTreeQueue($data)` | Create a new tree queue |
| `streamQueues()` | Stream simple queues one row at a time |

---

## FirewallManager

**Facade:** `MikroTik::firewall()`  
**Since:** v1.0.0

| Method | Description |
|---|---|
| `getFilterRules()` | All filter rules |
| `addFilterRule($data)` | Add filter rule |
| `getNatRules()` | All NAT rules |
| `addNatRule($data)` | Add NAT rule |
| `getMangleRules()` | All mangle rules |
| `addMangleRule($data)` | Add mangle rule |
| `getAddressLists()` | All address lists |
| `addToAddressList($ip, $list, $comment)` | Add IP to list |
| `removeFromAddressList($ip, $list)` | Remove IP from list |
| `isIpInList($ip, $list)` | Check if IP is in list |
| `removeFilterRule($id)` | Remove a firewall filter rule by its RouterOS ID |
| `getAddressList($listName)` | Get all entries from a specific address list |

---

## SystemManager

**Facade:** `MikroTik::system()`  
**Since:** v1.0.0

| Method | Description |
|---|---|
| `getResources()` | CPU, RAM, uptime, version |
| `getHealth()` | Temperature, voltage |
| `getIdentity()` | Router name |
| `getLogs($count)` | System logs |
| `getCpuLoad()` | CPU load percentage |
| `getUptime()` | Router uptime string |
| `ping($host)` | Ping from router |
| `reboot()` | Reboot router |
| `getFreeMemory()` | Get free memory in bytes |
| `getTotalMemory()` | Get total memory in bytes |
| `getVersion()` | Get RouterOS firmware version string |
| `getTemperature()` | Get board temperature in Celsius as integer |
| `setIdentity($name)` | Set the router's identity (hostname) |
| `getLogsByTopic($topic, $limit)` | Get log entries filtered by topic |
| `isReachable($address)` | Check if a host is reachable from the router |

---

## InterfaceManager

**Facade:** `MikroTik::interfaces()`  
**Since:** v1.0.0

| Method | Description |
|---|---|
| `getInterfaces()` | All interfaces |
| `getInterface($name)` | Single interface |
| `getRunningInterfaces()` | Running interfaces only |
| `getDisabledInterfaces()` | Disabled interfaces only |
| `getVlans()` | VLAN interfaces only |
| `getEthernetInterfaces()` | Ethernet interfaces only |
| `enableInterface($name)` | Enable interface |
| `disableInterface($name)` | Disable interface |
| `getTraffic($name)` | TX/RX traffic stats |
| `findInterface($name)` | Like `getInterface()` but returns `null` when not found *(v1.9.0)* |

---

## DhcpManager

**Facade:** `MikroTik::dhcp()`  
**Since:** v1.0.0

| Method | Description |
|---|---|
| `getLeases()` | All DHCP leases |
| `getLeaseByMac($mac)` | Lease by MAC address |
| `getLeaseByIp($ip)` | Lease by IP address |
| `makeLeaseStatic($mac)` | Convert lease to static |
| `deleteLease($mac)` | Delete lease |
| `getServers()` | All DHCP servers |
| `getActiveLeasesCount()` | Count active leases |
| `findLeaseByMac($mac)` | Like `getLeaseByMac()` but returns `null` when not found *(v1.9.0)* |
| `findLeaseByIp($ip)` | Like `getLeaseByIp()` but returns `null` when not found *(v1.9.0)* |
| `addStaticLease($ip, $mac, $server, $comment)` | Reserve an IP for a device — create a static DHCP lease *(v1.9.0)* |
| `enableServer($name)` | Enable a DHCP server by name *(v1.9.0)* |
| `disableServer($name)` | Disable a DHCP server by name — clients stop getting leases from it *(v1.9.0)* |
| `streamLeases()` | Stream DHCP leases one row at a time |

---

## WirelessManager

**Facade:** `MikroTik::wireless()`  
**Since:** v1.0.0 — RouterOS 7 WiFi support since v1.9.0

Works with the legacy `/interface/wireless` package and the RouterOS 7 WiFi package (`/interface/wifi`, `/interface/wifiwave2` on 7.12 and earlier). The driver is detected per router on first use; force one with `MIKROTIK_WIRELESS_DRIVER` (`auto` | `wireless` | `wifi` | `wifiwave2`) — see [Configuration](Configuration). On the WiFi package, registration rows also expose `signal` as `signal-strength`.

| Method | Description |
|---|---|
| `getInterfaces()` | Wireless interfaces |
| `getRegistrationTable()` | Connected clients |
| `getRegistrationByInterface($iface)` | Clients on interface |
| `getConnectedClientsCount()` | Total connected clients |
| `getAccessList()` | Access list entries |
| `addToAccessList($mac)` | Add MAC to access list |
| `removeFromAccessList($mac)` | Remove MAC from list |
| `getDriver()` | The wireless stack this manager talks to: wireless | wifi | wifiwave2 *(v1.9.0)* |
| `isWifiPackage()` | True when the router uses the RouterOS 7 WiFi package (wifi / wifiwave2) *(v1.9.0)* |

---

## IpPoolManager

**Facade:** `MikroTik::ipPool()`  
**Since:** v1.0.0

| Method | Description |
|---|---|
| `getPools()` | All IP pools |
| `getPool($name)` | Single pool by name |
| `createPool($data)` | Create new pool |
| `deletePool($name)` | Delete pool |
| `getUsedAddresses($pool)` | Used addresses in pool |
| `getUsedCount($pool)` | Count used addresses |
| `findPool($name)` | Like `getPool()` but returns `null` when not found *(v1.9.0)* |
| `getUtilization($poolName)` | Pool utilization — how full a pool is. Use it to alert before *(v1.9.0)* |
| `getAllUtilization()` | Utilization of every pool, using two API calls in total *(v1.9.0)* |
| `countRangeAddresses($ranges)` | Count the IPv4 addresses described by a RouterOS `ranges` value *(v1.9.0)* |

---

## RadiusManager

**Facade:** `MikroTik::radius()`  
**Since:** v1.0.0

| Method | Description |
|---|---|
| `getServers()` | All RADIUS servers |
| `getServer($ip)` | Server by IP |
| `addServer($data)` | Add RADIUS server |
| `removeServer($ip)` | Remove server |
| `enableServer($ip)` | Enable server |
| `disableServer($ip)` | Disable server |
| `isServerActive($ip)` | Check if server active |
| `getIncomingConfig()` | CoA incoming config |
| `findServer($address)` | Like `getServer()` but returns `null` when not found *(v1.9.0)* |
| `updateServer($address, $data)` | Update an existing RADIUS server configuration |
| `enableIncoming()` | Enable RADIUS incoming (CoA / Disconnect-Message) |

---

## RouterUserManager

**Facade:** `MikroTik::routerUsers()`  
**Since:** v1.0.0

| Method | Description |
|---|---|
| `getUsers()` | All router users |
| `getUser($name)` | Single user |
| `addUser($data)` | Add user |
| `deleteUser($name)` | Delete user |
| `changePassword($name, $pass)` | Change password |
| `enableUser($name)` | Enable user |
| `disableUser($name)` | Disable user |
| `getGroups()` | All user groups |
| `getActiveSessions()` | Active Winbox/SSH/API sessions |
| `isUserActive($name)` | Check if user has active session |
| `findUser($name)` | Like `getUser()` but returns `null` when not found *(v1.9.0)* |
| `updateUser($name, $data)` | Update a router user's properties |
| `addGroup($name, $policy)` | Add a custom user group with specific policies |

---

## VpnManager

**Facade:** `MikroTik::vpn()`  
**Since:** v1.0.0

| Method | Description |
|---|---|
| `getWireGuardInterfaces()` | WireGuard interfaces |
| `getWireGuardPeers()` | All WireGuard peers |
| `getWireGuardPeersByInterface($iface)` | Peers on interface |
| `addWireGuardPeer($data)` | Add WireGuard peer |
| `removeWireGuardPeer($key)` | Remove peer by public key |
| `getL2tpSessions()` | Active L2TP sessions |
| `getL2tpSecrets()` | L2TP secrets |
| `getPptpSessions()` | Active PPTP sessions |
| `getActiveVpnCount()` | Total VPN sessions |
| `getConnectedWireGuardCount()` | Get count of connected WireGuard peers |

---

## BridgeManager

**Facade:** `MikroTik::bridge()`  
**Since:** v1.1.0

| Method | Description |
|---|---|
| `getBridges()` | All bridges |
| `getBridge($name)` | Single bridge |
| `addBridge($data)` | Create bridge |
| `removeBridge($name)` | Remove bridge |
| `getBridgePorts()` | All bridge ports |
| `getBridgePortsByBridge($bridge)` | Ports on bridge |
| `getPortCount($bridge)` | Port count on bridge |
| `addBridgePort($data)` | Add port to bridge |
| `removeBridgePort($interface)` | Remove port |
| `getBridgeHosts()` | Bridge host table |
| `getBridgeHostsByBridge($bridge)` | Hosts on bridge |
| `getBridgeFilters()` | L2 filter rules |
| `addBridgeFilter($data)` | Add filter rule |
| `findBridge($name)` | Like `getBridge()` but returns `null` when not found *(v1.9.0)* |

---

## IpAddressManager

**Facade:** `MikroTik::ipAddress()`  
**Since:** v1.2.0

| Method | Description |
|---|---|
| `getAddresses()` | All assigned IPs |
| `getAddress($address)` | Single address |
| `getAddressesByInterface($iface)` | IPs on interface |
| `getAddressCount()` | Total address count |
| `isAddressAssigned($address)` | Check if IP assigned |
| `addAddress($data)` | Add IP to interface |
| `updateAddress($address, $data)` | Update address |
| `removeAddress($address)` | Remove address |
| `enableAddress($address)` | Enable address |
| `disableAddress($address)` | Disable address |
| `findAddress($address)` | Like `getAddress()` but returns `null` when not found *(v1.9.0)* |

---

## ArpManager

**Facade:** `MikroTik::arp()`  
**Since:** v1.2.0

| Method | Description |
|---|---|
| `getArpTable()` | Full ARP table |
| `getArpByIp($ip)` | Entry by IP |
| `getArpByMac($mac)` | Entry by MAC |
| `getArpByInterface($iface)` | Entries by interface |
| `getStaticArpEntries()` | Static entries only |
| `getMacByIp($ip)` | MAC address for IP |
| `getIpByMac($mac)` | IP address for MAC |
| `addStaticArp($ip, $mac, $iface, $comment)` | Add static entry |
| `removeArp($ip)` | Remove entry |
| `flushArpCache()` | Flush dynamic entries |
| `findArpByIp($ip)` | Like `getArpByIp()` but returns `null` when not found *(v1.9.0)* |
| `findArpByMac($mac)` | Like `getArpByMac()` but returns `null` when not found *(v1.9.0)* |
| `findMacByIp($ip)` | Like `getMacByIp()` but returns `null` when not found *(v1.9.0)* |
| `findIpByMac($mac)` | Like `getIpByMac()` but returns `null` when not found *(v1.9.0)* |

---

## DnsManager

**Facade:** `MikroTik::dns()`  
**Since:** v1.2.0

| Method | Description |
|---|---|
| `getSettings()` | DNS settings |
| `setServers($servers)` | Set upstream servers |
| `enableRemoteRequests()` | Enable DNS server |
| `disableRemoteRequests()` | Disable DNS server |
| `isRemoteRequestsAllowed()` | Check DNS server status |
| `getCacheEntries()` | DNS cache entries |
| `flushCache()` | Flush DNS cache |
| `getStaticEntries()` | All static entries |
| `getStaticEntry($name)` | Single static entry |
| `addStaticEntry($name, $address, $ttl, $comment)` | Add entry |
| `updateStaticEntry($name, $data)` | Update entry |
| `removeStaticEntry($name)` | Remove entry |
| `blockDomain($domain, $comment)` | Block domain |
| `unblockDomain($domain)` | Unblock domain |
| `findStaticEntry($name)` | Like `getStaticEntry()` but returns `null` when not found *(v1.9.0)* |

---

## RouteManager

**Facade:** `MikroTik::routes()`  
**Since:** v1.2.0

| Method | Description |
|---|---|
| `getRoutes()` | All routes |
| `getActiveRoutes()` | Active routes only |
| `getDefaultRoute()` | Default gateway route |
| `getRouteByDestination($dst)` | Route by destination |
| `getRoutesByGateway($gw)` | Routes by gateway |
| `addRoute($dst, $gw, $distance, $comment)` | Add static route |
| `updateRoute($dst, $data)` | Update route |
| `removeRoute($dst)` | Remove route |
| `enableRoute($dst)` | Enable route |
| `disableRoute($dst)` | Disable route |
| `findDefaultRoute()` | Like `getDefaultRoute()` but returns `null` when not found *(v1.9.0)* |
| `findRouteByDestination($destination)` | Like `getRouteByDestination()` but returns `null` when not found *(v1.9.0)* |

---

## NtpManager

**Facade:** `MikroTik::ntp()`  
**Since:** v1.2.0

| Method | Description |
|---|---|
| `getClientSettings()` | NTP client config |
| `isEnabled()` | Check if NTP enabled |
| `isSynced()` | Check sync status |
| `enable()` | Enable NTP client |
| `disable()` | Disable NTP client |
| `setServers($primary, $secondary)` | Set by IP |
| `setServersByDns($primary, $secondary)` | Set by DNS |
| `getSyncStatus()` | Full sync details |
| `getSystemClock()` | Clock info |
| `getCurrentTime()` | Current time string |
| `getCurrentDate()` | Current date string |
| `getTimezone()` | Current timezone |
| `setTimezone($tz)` | Set timezone |

---

## ScriptManager

**Facade:** `MikroTik::scripts()`  
**Since:** v1.2.0

| Method | Description |
|---|---|
| `getScripts()` | All scripts |
| `getScript($name)` | Single script |
| `getScriptCount()` | Total script count |
| `addScript($name, $source, $policy, $comment)` | Add script |
| `updateScript($name, $data)` | Update script |
| `removeScript($name)` | Remove script |
| `runScript($name)` | Execute script |
| `getSchedulers()` | All schedulers |
| `getScheduler($name)` | Single scheduler |
| `addScheduler($name, $onEvent, $interval, $startTime, $comment)` | Add scheduler |
| `updateScheduler($name, $data)` | Update scheduler |
| `removeScheduler($name)` | Remove scheduler |
| `findScript($name)` | Like `getScript()` but returns `null` when not found *(v1.9.0)* |
| `findScheduler($name)` | Like `getScheduler()` but returns `null` when not found *(v1.9.0)* |

---

## SyslogManager

**Facade:** `MikroTik::syslog()`  
**Since:** v1.2.0

| Method | Description |
|---|---|
| `getTargets()` | All logging targets |
| `getTarget($name)` | Single target |
| `getRemoteTargets()` | Remote targets only |
| `hasRemoteLogging()` | Check if remote configured |
| `addRemoteTarget($name, $ip, $port, $comment)` | Add remote target |
| `updateTarget($name, $data)` | Update target |
| `removeTarget($name)` | Remove target |
| `getRules()` | All logging rules |
| `addRule($topics, $action)` | Add rule |
| `removeRule($topics, $action)` | Remove rule |
| `setupRemoteSyslog($name, $ip, $port, $topics)` | One-call setup |
| `findTarget($name)` | Like `getTarget()` but returns `null` when not found *(v1.9.0)* |

---

## SessionMonitor

**Facade:** `MikroTik::sessionMonitor()`  
**Since:** v1.2.0

| Method | Description |
|---|---|
| `getAllActiveSessions()` | PPPoE + Hotspot combined |
| `getTotalSessionCount()` | Total active sessions |
| `getPppoeSessionCount()` | PPPoE session count |
| `getHotspotSessionCount()` | Hotspot session count |
| `isUserOnline($username)` | Check if user online |
| `getUserSession($username)` | User session details |
| `getSessionsLongerThan($minutes)` | Sessions by uptime |
| `getSessionsByIp($ip)` | Sessions by IP |
| `getSummary()` | NOC dashboard summary |
| `findUserSession($username)` | Like `getUserSession()` but returns `null` when not found *(v1.9.0)* |
| `streamActiveSessions()` | Stream all active sessions (PPPoE + Hotspot combined) one row at a time |

---

## UsageTracker

**Facade:** `MikroTik::usageTracker()`  
**Since:** v1.2.0

| Method | Description |
|---|---|
| `getInterfaceTraffic($iface)` | Interface traffic stats |
| `getAllInterfaceTraffic()` | All interfaces traffic |
| `getPppoeUserUsage($username)` | Per-user bandwidth |
| `getAllPppoeUsage()` | All users bandwidth |
| `getTopUsers($limit)` | Top bandwidth consumers |
| `getTotalNetworkUsage()` | Network totals |
| `bytesToMb($bytes)` | Convert bytes to MB |
| `bytesToGb($bytes)` | Convert bytes to GB |
| `findPppoeUserUsage($username)` | Like `getPppoeUserUsage()` but returns `null` when not found *(v1.9.0)* |

---

## DiagnosticsManager

**Facade:** `MikroTik::diagnostics()`  
**Since:** v1.7.0 — details: [v1.7.0](v1.7.0)

| Method | Description |
|---|---|
| `isAlive()` | `true` when the router answers the API |
| `ping()` | Host, port, connected, alive, latency and error in one array |
| `latency($samples)` | Average API round-trip in ms |
| `getRaw($command, $params)` | Raw protocol words for a command |
| `connectionInfo()` | Protocol (API / API-SSL), host and port |

---

## ExportManager

**Facade:** `MikroTik::export()`  
**Since:** v1.7.0 — uses SSH, not the API port; details: [v1.7.0](v1.7.0)

| Method | Description |
|---|---|
| `exportFull($flags)` | Full `/export` of the router config |
| `exportSection($section, $flags)` | Export one section, e.g. `/ip/firewall/filter` |
| `parseConfig($raw)` | Parse an export into sections |
| `diffConfigs($before, $after)` | Added / removed lines and changed sections |

---

## FleetManager

**Facade:** `MikroTik::fleet()`  
**Since:** v1.8.0 — full guide: [Fleet Management](Fleet-Management)

| Method | Description |
|---|---|
| `routers()` | Selected router names |
| `only(...$names)` / `except(...$names)` | Limit / exclude routers |
| `group($name)` | Routers tagged with a group |
| `each($callback)` | Run any operation per router → `FleetResult` |
| `health()` | Identity, version, CPU, RAM, uptime, latency per router |
| `reachable()` / `unreachable()` | Router names by API reachability |
| `activeSessionCounts()` | PPPoE + Hotspot counts per router |
| `totalActiveSessions()` | Fleet-wide session totals |
| `findPppoeSession($username)` | Router(s) a PPPoE user is online on |
| `findSessionByIp($ip)` | Router(s) an IP is active on |
| `findHotspotSession($username)` | Router(s) a Hotspot user is on |
| `kickPppoeEverywhere($username)` | Kick user on every router — logged critical |
| `except($names)` | Exclude the given routers from the current selection |
| `unreachable()` | Router names that failed to respond |

---

← [v1.2.0](v1.2.0) | [Configuration →](Configuration)

---

> 📝 **Found an error or missing info?**  
> [Edit this page](https://github.com/Zilleali/mikrotik-laravel/wiki) or [open an issue](https://github.com/Zilleali/mikrotik-laravel/issues/new?template=bug_report.yml) to suggest improvements.