# Overview
The Action API allows you to control the behavior of indi-allsky via HTTP POST requests.

## Data format
Data must be posted in JSON format with the username and password attributes

```json
{
  "username" : "foo",
  "password" : "bar"
}
```

### curl example
```bash
curl \
  -i \
  -H "Content-Type: application/json" \
  -X POST \
  --data '{"username": "foo", "password": "bar"}' \
  https://localhost/indi-allsky/action/pause
```

## Endpoints
| Endpoint | Description |
| -------- | ----------- |
| /indi-allsky/action/pause     | Pauses image capture |
| /indi-allsky/action/unpause   | Unpauses image capture |