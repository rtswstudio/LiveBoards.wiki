## Summary

| Method   | URI                                 | Description                          |
|----------|-------------------------------------|--------------------------------------|
| `GET`    | `/api/[VERSION]`                    | OpenAPI 2.0 compliant API definition |
| `GET`    | `/api/[VERSION]/health`             | Health check                         |
| `POST`   | `/api/[VERSION]/boards`             | Create new board                     |
| `GET`    | `/api/[VERSION]/boards`             | List board names                     |
| `GET`    | `/api/[VERSION]/boards/[NAME]`      | Render board in HTML                 |
| `DELETE` | `/api/[VERSION]/boards/[NAME]`      | Delete existing board                |
| `POST`   | `/api/[VERSION]/tables`             | Create new table                     |
| `GET`    | `/api/[VERSION]/tables`             | List table names                     |
| `DELETE` | `/api/[VERSION]/tables/[NAME]`      | Delete existing table                |
| `POST`   | `/api/[VERSION]/tables/[NAME]/rows` | Add new row to existing table        |

### Health check

**Method**

`GET`

**Authentication**

`None`

**URI and Parameters**

`/api/[VERSION]/health`

**Consumes**

`None`

**Produces**

`application/json`

**Example**

```
curl http://localhost:8888/api/1/health

{
  "processors": {
    "available": 16
  },
  "time": "30.09.2023 10:25:21",
  "boards": {
    "count": 3
  },
  "tables": {
    "count": 3
  },
  "memory": {
    "total": 83886080,
    "max": 8589934592,
    "free": 56860968
  },
  "version": "0.1"
  }
```