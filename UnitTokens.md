UnitTokens
==========

The `UnitToken` object stores information about the amount of Tokens a player will receive when completing a unit in lite or normal difficulty.

Structure
---------

| Field  | Type    | Description                                                 |
|--------|---------|-------------------------------------------------------------|
| lite   | Integer | The amount of tokens for the completion of a lite unit.     |
| normal | Integer | The amount of tokens for the completion of a non-lite unit. |

Example
-------

```JSON
{
  "lite": 200,
  "normal": 400
}
```