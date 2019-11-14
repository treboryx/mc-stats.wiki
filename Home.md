## Get started by including the package to your project

`const mc = include("mc-server-stats");`

## Hypixel - https://hypixel.net/

#### Get Hypixel Player statistics
`mc.hypixelPlayer("player-username-here", "hypixel-api-key-here").then(result => console.log(result));`

#### Get Watchdog statistics
`mc.hypixelWatchdog("hypixel-api-key-here").then(result => console.log(result));`

#### Get active boosters information
`mc.hypixelBoosters("hypixel-api-key-here").then(result => console.log(result));`

#### Get your API key's statistics
`mc.hypixelKey("hypixel-api-key-here").then(result => console.log(result));`

## BlocksMC - https://blocksmc.com/

#### Get player statistics
`mc.blocksmc(""player-username-here").then(result => console.log(result));`

## HiveMC - https://blocksmc.com/

#### Get player statistics
`mc.hivemc(""player-username-here", type*).then(result => console.log(result));

*type can be: `profile`, `SG`, `BP`, `CAI`, `CR`, `DR`, `HB`

## FunCraft - https://www.funcraft.net/fr 

#### Get player statistics
`mc.funcraft(""player-username-here").then(result => console.log(result));`

## Mineplex - https://www.mineplex.com/home/

#### Get player statistics
`mc.mineplex(""player-username-here").then(result => console.log(result));` - ???

## ManaCube - https://manacube.com/

#### Get player statistics
`mc.manacube(""player-username-here").then(result => console.log(result));`

## MineSaga - https://www.minesaga.org/

#### Get player statistics
`mc.minesaga(""player-username-here").then(result => console.log(result));`

## GommeHD - https://www.gommehd.net/

#### Get player statistics
`mc.gommehd(""player-username-here").then(result => console.log(result));`

## Timolia - https://www.timolia.de/

#### Get player statistics
`mc.timolia(""player-username-here").then(result => console.log(result));`

## VeltPvP - https://www.veltpvp.com/

#### Get player statistics
`mc.veltpvp(""player-username-here").then(result => console.log(result));`

## UniversoCraft - https://www.universocraft.com/

#### Get player statistics
`mc.universocraft(""player-username-here").then(result => console.log(result));`

To be continued...

