TryJump Plugin Configuration
============================

On this page I will explain to you how to configure TryJump. The config JSON file is located at `../plugins/TryJumpCoreModule/config.json`.

Config Structure
----------------

| Field                | Type             | Description                                  |
|----------------------|------------------|----------------------------------------------|
| rankingPointsPerUnit | Integer          | Ranking points per unit given to a player.   |
| coinsPerUnit         | Integer          | Coins per unit given to a player.            |
| jumpPhaseDuration    | Integer          | Duration in minutes the jump phase wil last. |
| deathmatchDuration   | Integer          | Duration in minutes the deathmatch phase will last. |
| buyPhaseDuration     | Integer          | Duration in minutes the buy phase will last.        |
| zeroFailsTokenBoost  | Integer          | Amoun of Tokens the player will receive after completing jump phase with zero fails |
| selectionStrategy    | String           | Enumerated string value specifying the unit selection strategy. For more information about selection strategies, [look here](link/to/doc).
| zeroFailsMessage     | String Array     | Array containing messages for when a player finishes jump phase with zero fails. There will be only one message randomly selected and displayed to the player.
| easyTokens           | UnitToken Object | Specifies the amount of Tokens the player recieves when completing a unit on lite or default difficulty. |
| mediumTokens         | UnitToken Object | Specifies the amount of Tokens the player recieves when completing a unit on lite or default difficulty. |
| hardTokens           | UnitToken Object | Specifies the amount of Tokens the player recieves when completing a unit on lite or default difficulty. |
| extremeTokens        | UnitToken Object | Specifies the amount of Tokens the player recieves when completing a unit on lite or default difficulty. |
| isTeamSession        | Boolean          | Value indicating whether or not the session supports teams. |

Example
-------

TODO
```JSON
{}
```