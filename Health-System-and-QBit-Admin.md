You can use AdminBuilder to create an admin utils.


```bash
curl http://localhost:6001/services/qbit-admin/ok 
```

Returns true if all internal service queues are running.
Returns false if any are failing.

```bash
curl http://localhost:6001/services/qbit-admin/all-nodes/

```

Returns list of nodes healthy or not:

```javascript
[
    "api.proxy.unpackerService",
    "api.proxy.healthService",
    "api.proxy.forwarderService",
    "api.proxy.bouncerService"
]
```

Only return healthy nodes:
curl http://localhost:6001/services/qbit-admin/healthy-nodes


```javascript
[
    "api.proxy.unpackerService",
    "api.proxy.healthService",
    "api.proxy.forwarderService",
    "api.proxy.bouncerService"
]
```

Return extended stats


curl http://localhost:6001/services/qbit-admin/load-nodes

```javascript
[
    {
        "name": "api.proxy.unpackerService",
        "ttlInMS": 10000,
        "lastCheckIn": 1434003690275,
        "status": "PASS"
    },
    {
        "name": "api.proxy.healthService",
        "ttlInMS": 10000,
        "lastCheckIn": 1434003690275,
        "status": "PASS"
    },
    {
        "name": "api.proxy.forwarderService",
        "ttlInMS": 10000,
        "lastCheckIn": 1434003690275,
        "status": "PASS"
    },
    {
        "name": "api.proxy.bouncerService",
        "ttlInMS": 10000,
        "lastCheckIn": 1434003690275,
        "status": "PASS"
    }
]
```
