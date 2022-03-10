# SQL Tables

|Realm|Name|Description|
|-|-|-
|SERVER|[SQL_GROUPS](https://github.com/Bonyoze/BSU/blob/main/lua/bsu/base/server/sql.lua#L3-L22)|Stores group data
|SERVER|[SQL_PLAYERS](https://github.com/Bonyoze/BSU/blob/main/lua/bsu/base/server/sql.lua#L24-L43)|Stores important player data
|SERVER|[SQL_BANS](https://github.com/Bonyoze/BSU/blob/main/lua/bsu/base/server/sql.lua#L45-L71)|Stores and logs data for player bans/kicks
|SERVER|[SQL_GROUP_PRIVS](https://github.com/Bonyoze/BSU/blob/main/lua/bsu/base/server/sql.lua#L73-L89)|Stores privilege data for groups
|SERVER|[SQL_PLAYER_PRIVS](https://github.com/Bonyoze/BSU/blob/main/lua/bsu/base/server/sql.lua#L91-L107)|Stores privilege data for individual players
|SERVER|[SQL_GROUP_LIMITS](https://github.com/Bonyoze/BSU/blob/main/lua/bsu/base/server/sql.lua#L109-L124)|Stores limits data for groups
|SERVER|[SQL_PLAYER_LIMITS](https://github.com/Bonyoze/BSU/blob/main/lua/bsu/base/server/sql.lua#L109-L124)|Stores limits data for individual players
|SERVER|SQL_PDATA|Stores misc player data<br>**(currently not implemented)**
|CLIENT|[SQL_PP](https://github.com/Bonyoze/BSU/blob/main/lua/bsu/base/client/sql.lua#L3-L15)|Stores prop protection settings

### Privileges

|Name|Description
|-|-
|PRIV_MODEL|Allow/Restrict spawning in certain models
|PRIV_NPC|Allow/Restrict spawning in certain npcs
|PRIV_SENT|Allow/Restrict spawning in certain scripted entities
|PRIV_SWEP|Allow/Restrict spawning in and picking up certain scripted weapons
|PRIV_TOOL|Allow/Restrict the usage of certain tools
|PRIV_CMD|Allow/Restrict the usage of certain BSU commands<br>**(currently not implemented)**

### Prop Protection Grants

|Name|Description
|-|-
|PP_PHYSGUN|Grant/Deny ability to use the physics gun on owned props
|PP_GRAVGUN|Grant/Deny ability to use the gravity gun on owned props
|PP_TOOLGUN|Grant/Deny ability to use the tool gun on owned props
|PP_USE|Grant/Deny ability to pick up (with E) or use owned props
|PP_DAMAGE|Grant/Deny ability to damage self or owned props
|~~PP_NOCOLLIDE~~|Grant/Deny ability to collide with self or owned props<br>**(currently disabled due to high chance to cause issues; most likely will be removed)**
