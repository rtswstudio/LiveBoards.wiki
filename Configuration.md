## Configuration

**Schema**

````json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "server": {
      "type": "object",
      "properties": {
        "host": {
          "type": "string"
        },
        "port": {
          "type": "integer"
        }
      }
    },
    "client": {
      "type": "object",
      "properties": {
        "host": {
          "type": "string"
        },
        "port": {
          "type": "integer"
        }
      }
    },     
    "tables": {
      "type": "object",
      "properties": {
        "path": {
          "type": "string"
        }
      }
    },
    "boards": {
      "type": "object",
      "properties": {
        "path": {
          "type": "string"
        }
      }
    }    
  },
  "required": ["server"]
}
````

**Example**

````json
{
  "server": {
    "host": "127.0.0.1",
    "port": 8888
  }, 
  "client": {
    "host": "127.0.0.1",
    "port": 8888
  },
  "tables": {
    "path": "examples/tables"
  },
  "boards": {
    "path": "examples/boards"
  }
}
````
