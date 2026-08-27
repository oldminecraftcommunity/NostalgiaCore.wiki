WIP

# Achievement Events
## achievement.grant
### Data
> player
* class instanceof Player
> achievementID
* id of achievement
## achievement.broadcast
### Data
> player
* class instanceof Player
> achievementID
* id of achievement

# Tile Events
## tile.remove

# Time Events
## time.change

# Item Events
## item.drop

# Player Events
## player.equipment.change
## player.armor
## player.action
## player.pickup
## player.block.break
## player.block.break.spawn
## player.block.break.bypass
## player.block.break.invalid
## player.block.place
## player.block.place.spawn
## player.block.place.invalid
## player.block.place.bypass
## player.block.activate
## player.block.touch
## player.chat
### Data
> player
* class instanceof Player
> message
* message to send
## player.connect
## player.container.slot
### Data
> tile
*
> slot
* slot id
> offset
* 
> slotdata
* 
> itemdata
* class instanceof Item
> player
* class instanceof Player
## player.craft
## player.death
## player.drop
### Data
> eid
* id pf entity
> unknown
*
> item
* id of item
> player
* class instanceof Player
## player.equipment.change
## player.flying
## player.gamemode.change
## player.interact
### Data
> target
* 
> eid
*
> action
* Action ID. Hold: 1, Attack: 2, Exit Vehicle: 3
> targetentity
* Target Entity<eid?>
> entity
* Player instance
## player.join
## player.move
## player.offline.get
## player.offline.save
## player.respawn
### Data
* class instanceof Player
## player.spawn
### Data
* class instanceof Player
## player.teleport
## player.teleport.level
## player.quit


# Entity Events
## entity.add
## entity.animate
### Data
> entity
* class instanceof Entity
> action
* animation id
## entity.explosion
## entity.move
## entity.motion
## entity.animate
## entity.event
## entity.metadata
## entity.remove
## entity.metadata
## entity.health.change
## entity.event


# Block Events
## tile.container.slot
## tile.update

# Server Events
## server.chat
## server.debug
## server.noauthpacket.{$packet->pid()}


# Console Events
## console.command
## console.command.{$cmd}
## console.command.unknown
## console.check

# Ban Events
## api.ban.ip.check
## api.ban.check
## api.ban.whitelist.check

# Query Events
## query.update

# Other Events
## op.check
## mcinterface.read
## async.curl.get