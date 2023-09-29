# Concepts

Concepts can be best explained by introducing a real use case. Let's say we want a pie chart to show the distribution of used browsers, for example based on some web server log feed. The next sections will show how to configure this in **LiveBoards**.

## Tables

Tables define the data structures in the in-memory database to hold our data. The model is familiar from traditional relational databases; **tables** contain **columns** with fixed **types**.

### Schema

````json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "name": {
      "type": "string"
    },
    "columns": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "name": {
            "type": "string"
          },
          "type": {
            "type": "string",
            "enum": ["string", "integer", "decimal", "boolean", "timestamp"]
          }
        },
        "required": ["name", "type"]
      }
    },
    "capacity": {
      "type": "integer"
    }
  },
  "required": ["name", "columns"]
}
````

For our example, we will configure a `browsers` table. It will have columns to hold a row identifier, the name of the browser, as well as a timestamp for the event.

### Example

````json
{
  "name": "browsers",
  "columns": [
    {
      "name": "id",
      "type": "integer"
    },
    {
      "name": "name",
      "type": "string"
    },
    {
      "name": "time",
      "type": "timestamp"
    }
  ],
  "capacity": 1000
}
````

## Boards

Boards define the views to our data. Each board contains a single visualization, defined by a **label** (*what to measure*) and calculated **values** (*how to measure*). Optional **filters** can be defined to reduce the amount of data published to boards.

### Schema

````json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "name": {
      "type": "string"
    },
    "type": {
      "type": "string",
      "enum": ["pie", "bar", "line"]
    },
    "label": {
      "type": "object",
      "properties": {
        "title": {
          "type": "string"
        },
        "table": {
          "type": "string"
        },
        "column": {
          "type": "string"
        }
      },
      "required": ["table", "column"]
    },
    "values": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "table": {
            "type": "string"
          },
          "column": {
            "type": "string"
          },
          "aggregate": {
            "type": "string",
            "enum": ["count", "distinct", "sum", "minimum", "maximum", "average", "first", "last", "range", "mode"]
          },
          "category": {
            "type": "string"
          }
        },
        "required": ["table", "column", "aggregate", "category"]
      }
    },
    "filters": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "type": {
            "type": "string",
            "enum": ["head", "tail", "match"]
          },
          "properties": {
            "type": "object",
            "properties": {
              "table": {
                "type": "string"
              },
              "column": {
                "type": "string"
              },
              "operation": {
                "type": "string",
                "enum": ["above", "below", "equals", "equals_or_above", "equals_or_below"]
              },
              "value": {
                "oneOf": [
                  {
                    "type": "string"
                  },
                  {
                    "type": "integer"
                  },
                  {
                    "type": "decimal"
                  },
                  {
                    "type": "boolean"
                  }
                ]
              }
            },
            "required": ["value"]
          },
          "required": ["type", "properties"]
        }
      }
    }
  },
  "required": ["name", "type", "label", "values"]
}
````

See *References* for more information on aggregate functions and filters.

For our example, we will configure a `browsers` board, and display results using a **pie chart**. For the **label**, we will use the `name` column previously introduced in our table. For each label, we will **count** the number of occurrences based on the `id` column from the same table.

### Example

````json
{
  "name": "browsers",
  "type": "pie",
  "label": {
    "title": "Browser",
    "table": "browsers",
    "column": "name"
  },
  "values": [
    {
      "table": "browsers",
      "column": "id",
      "aggregate": "count",
      "category": "Count"
    }
  ],
  "filters": [
  ]
}
````

### Customizing Board Visualizations

An optional `options` block can be added to the board configuration. This allows passing through options to the rendered visualization, which is done via **Chart.js**. For example:

````
...
"options": {
 "maintainAspectRatio": false,
 "animation": false,
 "scales": {
   "y": {
     "beginAtZero": true
   }
 }
}
...
````

Please refer to the [Chart.js](https://www.chartjs.org/docs/latest/general/options.html) documentation for details.
