# auth-monitor-sdk

Lightweight shared Auth + API Monitor module for team projects.

It provides JWT authentication, refresh tokens, PHP SDK, browser JS SDK, API request logs, error logs and security event monitoring.

## JS SDK

```html
<script src="http://210.47.163.181/DepartmentIFO/auth-monitor/sdk/js/auth-monitor.min.js"></script>
<script>
AuthMonitor.init({ appId: "member-platform", apiBase: "http://210.47.163.181/DepartmentIFO/auth-monitor/api/v1", autoTrack: true });
</script>
```

## PHP SDK

```php
require_once __DIR__ . '/AuthMonitorClient.php';
$auth = new AuthMonitorClient([
  'app_id' => getenv('AUTH_MONITOR_APP_ID'),
  'app_secret' => getenv('AUTH_MONITOR_APP_SECRET'),
  'api_base' => 'http://210.47.163.181/DepartmentIFO/auth-monitor/api/v1',
]);
$user = $auth->requireAuth();
```

Do not commit real `.env`, secrets or logs.
