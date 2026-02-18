## Commands & Permissions

***

### Backpack Command
* `/backpack, /bp` - Open team backpack. (Required Backpacks Scenario)

### Border Command - `misty.command.border`
* `/border <size>` - Force shrink the current border.

### Chat Command - `misty.command.chat`
* `/chat <mute/unmute>` - Enable/Disable global chat.

### Config Command
* `/config, /configuration` - Open current game config gui.

### Item Craft Command
* `/itemcraft <item>` - Open pre-crafting menu for Custom Item.

### Data Command - `misty.command.data`
* `/data` - Main command to manage player data.
```
/data wipe - Reset all players data.
/data reset <player> - Reset player data.
/data add <player> <data> <amount> - Add player data.
/data remove <player> <data> <amount> - Remove player data.
/data set <player> <data> <amount> - Set player data.
```

### Disqualify Command - `misty.command.disqualify`
* `/disqualify` - Open a gui for disqualify offline player.

### Health Command
* `/health <player>` - Check player health.

### Hologram Command - `misty.command.hologram`
* `/uhcholo <create/delete> <leaderboard>` - Create a hologram for leaderboard player.

### Inventory See Command - `misty.command.invsee`
* `/invsee <player>` - Check player inventory.

### Top Kill Command
* `/topkill` - Check current top kill player.

### Kit Command - `misty.command.kit`
* `/kit` - Main command for manage kit.
```
/kit gui - Open Kit gui.
/kit default <id> - Set the kit to default kit.
```

### Late Scatter Command
* `/latescatter` - Late Scatter to the game.
```
`misty.latescatter.other` - Allow to late scatter player other player.
`misty.latescatter.bypass` - Bypass the late scatter time.
```

### Leaderboard Command
* `/leaderboard` - Open Leaderboard gui.

### Misty Command - `misty.host`
* `/misty` - Main command for debug.
```
/misty teaminfo <player> - Check player team information.
/misty listteam - Show current alive teams.
/misty listalive - Show current alive players.
/misty listspec - Show current spectators.
/misty checkwinner - Check If the game should end or not.
```

### Practice Command
* `/practice` - Join/Leave Practice area.
```
Practice Command for Admin - `misty.command.practice`
/practice toggle - Toggle enable/disable practice arena.
/practice help - Show this page.
/practice setmax <number> - Set practice's max slot.
/practice setkit - Set practice's kit.
/practice setlocation - Set practice's location.
```

### Recipe Command
* `/recipe` - Open Custom Item recipe menu. (Required Custom Item Scenario)

### Re-Scatter Command - `misty.command.rescatter`
* `/rescatter` - Re-Scatter player to the game.
```
The player need permission `misty.rescatter.usage.<x>` for limit how many that player can use this command.
> misty.rescatter.usage.* - Unlimited.
```

### Respawn Command - `misty.command.respawn`
* `/respawn <player>` - Respawn player to the game.

### Red vs Blue Command - `misty.command.rvb`
* `/rvb` - Main command for manage rvb scenario.
```
/rvb red <player> - Assign a player to be the red team captain.
/rvb blue <player> - Assign a player to be the blue team captain.
/rvb reset - Reset the team captains.
/rvb info - Get information about the team captains.
```

### Scenario Command
* `/scenario` - View current active scenarios.
```
Scenario Command for Admin - `misty.command.scenario`
/scenario admin - Show all scenarios.
/scenario toggle <scenario> - Toggle on/off scenario.
```

### Schedule Scenario - `misty.command.schedule`
* `/schedule <time>` - Set the schedule for start the game.
```
The <time> can be use in 2 form.
1. Clock Time 
> Ex: /schedule @21:00 - Schedules the game for a specific time in 24-hour format.

2. Countdown 
> Ex: /schedule 1h5m30s - Starts a countdown from the current moment.
```

### Stats Command
* `/stats <player>` - Check player stats.

### UHC Command - `misty.command.uhc`
* `/uhc` - Main command for setup the game.
```
/uhc host <player> - Set or remove game's host.
/uhc settings - Open main uhc settings.
/uhc setspawn - Set main lobby spawn.
/uhc checkbp <player> - Open player's team backpack.
/uhc clearlag - Kill all animals and monster.
/uhc customitem <item> - Give yourself a Custom Item.
/uhc forcepvp - Force pvp to be enabled.
/uhc forcefinalheal - Force final heal to be executed.
```

### Whitelist Command - `misty.command.whitelist`
* `/wl` - Main command for control server whitelist.
```
/wl add <player> - Add player to whitelist.
/wl remove <player> - Remove player from whitelist.
/wl toggle - Toggle enable/disable whitelist.
/wl list - List all whitelisted players.
```

### Team Command
* `/team` - Main command for team/party.
```
/team create - Create team.
/team invite <player> - Send team invite to player.
/team list <player> - View player's team information.
/team random - Toggle on/off random teammate.
/team leave - Leave from the team.
/team accept <player> - Accept and join the team.
/team request <player> - Send request to join the team.
```

### Send Coordinate Command
* `/coords` - Send your coordinate to team member.

### Team Chat Command
* `/tc <message>` - Send your message to team member.

### Looking For Team Command - `misty.commmand.lft`
* `/lft` - Send a message that you are looking for a team/teammate.

### Other Permissions
* `misty.host` - The main permission that make you can do most thing.
* `misty.spectate.bypass` - Bypass the spectating area 100x100.
* `misty.alerts` - Get a notification about player trying to iPvP or player combat with other.