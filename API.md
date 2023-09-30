## Summary

| Method   | URI                                 | Description                   |
|----------|-------------------------------------|-------------------------------|
| `GET`    | `/api/[VERSION]`                    | API Definition                |
| `GET`    | `/api/[VERSION]/health`             | Health Check                  |
| `POST`   | `/api/[VERSION]/boards`             | Create New Board              |
| `GET`    | `/api/[VERSION]/boards`             | List Board Names              |
| `GET`    | `/api/[VERSION]/boards/[NAME]`      | Render Board in HTML          |
| `DELETE` | `/api/[VERSION]/boards/[NAME]`      | Delete Existing Board         |
| `POST`   | `/api/[VERSION]/tables`             | Create New Table              |
| `GET`    | `/api/[VERSION]/tables`             | List Table Names              |
| `DELETE` | `/api/[VERSION]/tables/[NAME]`      | Delete Existing Table         |
| `POST`   | `/api/[VERSION]/tables/[NAME]/rows` | Add New Row to Existing Table |

## Reference

### API Definition

*TODO*

### Health Check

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