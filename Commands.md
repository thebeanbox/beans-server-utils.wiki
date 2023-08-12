# Commands

Commands can be ran from the chatbox using the prefix `!`, or ran silently to hide their message by using the prefix `/`.

Commands can be ran from the console using the concommand `bsu <name> [arguments...]`, or ran silently to hide their message by using `sbsu <name> [arguments...]`.

## Command List

### Fun
Name|Description|Default Access
:-:|:-|:-:
god|Enable godmode on a player|Admin
ungod|Disable godmode on a player|Admin
ragdoll|Set players into ragdoll mode|Admin
unragdoll|Set players out of ragdoll mode|Admin
freeze|Make players unable to move|Admin
unfreeze|Make players able to move again|Admin
health|Set health of players|Admin
armor|Set armor of players|Admin
launch|Launch players|Admin
respawn|Respawn players|Admin
slay|Slay players|Admin
disintegrate|Disintegrate players|Admin
explode|Explode players|Admin
enter|Force a player into the vehicle you're looking at|Admin
eject|Eject players from the vehicle they're in|Admin
notification|Send a notification to players|Admin
earthquake|Shake the ground for players|Admin
bathe|Throw a bathtub at players|Admin
trainwreck|Throw a train at players|Admin
gimp|Gimp players in text chat, making them say bizarre things|Admin
ungimp|Ungimp players|Admin
ignite|Light players on fire|Admin
unignite|Extinguish players on fire|Admin
jail|Prosecute players|Admin
unjail|Unjail players|Admin

### Moderation
Name|Description|Default Access
:-:|:-|:-:
||

### Utility
Name|Description|Default Access
:-:|:-|:-:
||

### Misc
Name|Description|Default Access
:-:|:-|:-:
nothing|Do nothing to players|Anyone
afk|Set yourself as afk|Anyone

## Creating A Command

Example:
```lua
BSU.SetupCommand("god", function(cmd)
	cmd:SetDescription("Enables godmode on a player")
	cmd:SetCategory("utility")
	cmd:SetAccess(BSU.CMD_ADMIN)
	cmd:SetFunction(function(self, _, targets)
		local godded = {}

		for _, v in ipairs(targets) do
			if self:CheckExclusive(v, true) and not v.bsu_godded then
				v:AddFlags(FL_GODMODE)
				v.bsu_godded = true
				table.insert(godded, v)
			end
		end

		if next(godded) ~= nil then
			self:BroadcastActionMsg("%caller% godded %godded%", { godded = godded })
		end
	end)
	cmd:AddPlayersArg("targets", { default = "^", filter = true })
end)
BSU.AliasCommand("build", "god")
```