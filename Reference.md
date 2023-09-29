# Reference

## Aggregate Functions

| Name        | Description                                                   | Accepted Types                    |
|-------------|---------------------------------------------------------------|-----------------------------------|
| `count`     | Return ther number of elements                                | All                               |
| `distinct`  | Return the number of unique elements                          | All                               |
| `sum`       | Return the sum of all elements                                | `integer`, `decimal`              |
| `minimum`   | Return the element with the minimum value                     | `integer`, `decimal`, `timestamp` |
| `maximum`   | Return the element with the maximum value                     | `integer`, `decimal`, `timestamp` |
| `average`   | Return the average value of all elements                      | `integer`, `decimal`              |
| `first`     | Return the first occurred element                             | All                               |
| `last`      | Return the last occurred element                              | All                               |
| `mode`      | Return the element which occurs the most                      | `integer`, `decimal`              |
| `range`     | Return the difference between the minimum and maximum element | `integer`, `decimal`              |

## Filters

| Name | Description                                    | Parameters                                                                                                                                                                                                                                        |
|------|------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `head` | Return elements from the start of the series | - `value`: the number of elements                                                                                                                                                                                                                 |
| `tail` | Return elements from the end of the series   | - `value`: the number of elements                                                                                                                                                                                                                 |
| `match` | Return elements matching a certain criteria | - `table`: the table to match<br/>- `column`: the column in the table to match<br/>- `operation`: the operation to apply for matching values (`above`, `below`, `equals`, `equals_or_above`, `equals_or_below`)<br/>- `value`: the value to match |
