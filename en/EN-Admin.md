# InGame Admins

The plugin has its own admin control to the normal OP system of Minecraft.

It is possible to assign rights to individual players in the table 'MCS_player'.

The following columns exist:
isSupporter, isModerator, isAdmin, isDonator

The columns can be filled with a 0 or 1. 0 stands for NO and 1 for YES.

## What effect do the flags have.

### isSupporter = 1

An InGame Supporter is supposed to support the Admins in managing the server.
They are automatically in the support chat and have a few rights to support your work in the arbitration.

#### Available commands

`/kick` kicks a player from the server the player can directly join again
`/fly` the supporter can fly
`/teleport` the supporter can teleport to someone

### isModerator = 1

An InGame Moderator is the preliminary stage to the Admin and is like the Supporter in Chat Support.
In addition to the rights of the supporter, he has further commands.

#### Available commands

All commands a supporter can use plus:

`/timeban` the moderator can ban a player from the server for a certain time
`/miner` the moderator can display the dismantling log of a player
`/gm` the moderator can change his GameMode between Creative and Survivel

### isAdmin = 1

An InGame Admin is the maximum rights level of the plugin. He still has no OP on the server and cannot use the general Minecraft OP commands, but is sufficiently equipped with his commands.

#### Available commands

All commands a moderator and supporter can use plus:

`/ban` the admin can permanently exclude a player from the server
`/money` the admin can generate money for players
`/debug` the admin can get more information in debug mode
`/give` the admin can give items to players
`/balance` thee admin can view the account balance of a player
