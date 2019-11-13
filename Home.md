## Get started by including the package to your project

`const mc = include("mc-server-stats");`

## Hypixel

#### Get Hypixel Player statistics
`mc.hypixelPlayer(username, "hypixel-api-key-here").then(result => console.log(result));`

#### Get Watchdog statistics
`mc.hypixelWatchdog("hypixel-api-key-here").then(result => console.log(result));`

#### Get active boosters information
`mc.hypixelBoosters("hypixel-api-key-here").then(result => console.log(result));`

#### Get your API key's statistics
`mc.hypixelKey("hypixel-api-key-here").then(result => console.log(result));`


To be continued...

