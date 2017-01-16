### Disabled Redis Caching

For disable caching in a single request, you must send a property in header called ***cached*** with value equals to ***false*** like this:

```curl
curl -H "Content-Type: application/json" -H "cached: false" -X POST -d  '{"query": {"select": ["name","email","created_at","updated_at"], "from": "users","where": {"id": 10}}}' http://localhost:3000/cgs/gateway/_search
```