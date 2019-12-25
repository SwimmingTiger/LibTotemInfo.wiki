### How to run

Run this script in WowLua.

Download Wowlua from https://www.curseforge.com/wow/addons/wowlua

Paste your generated `TotemSpells` table here.

```lua
local TotemSpells = {
	[10595] = {
	   ["rank"] = 1,
	   ["duration"] = 120,
	   ["name"] = "Nature Resistance Totem I",
	   ["element"] = 4,
	},
	[5394] = {
	   ["rank"] = 1,
	   ["duration"] = 60,
	   ["name"] = "Healing Stream Totem I",
	   ["element"] = 3,
	},
	[10600] = {
	   ["rank"] = 2,
	   ["duration"] = 120,
	   ["name"] = "Nature Resistance Totem II",
	   ["element"] = 4,
	},
	[8190] = {
	   ["rank"] = 1,
	   ["duration"] = 20,
	   ["name"] = "Magma Totem I",
	   ["element"] = 1,
	},
	[16190] = {
	   ["rank"] = 1,
	   ["duration"] = 12,
	   ["name"] = "Mana Tide Totem I",
	   ["element"] = 3,
	},
	[10478] = {
	   ["rank"] = 2,
	   ["duration"] = 120,
	   ["name"] = "Frost Resistance Totem II",
	   ["element"] = 1,
	},
	[10479] = {
	   ["rank"] = 3,
	   ["duration"] = 120,
	   ["name"] = "Frost Resistance Totem III",
	   ["element"] = 1,
	},
	[16387] = {
	   ["rank"] = 4,
	   ["duration"] = 120,
	   ["name"] = "Flametongue Totem IV",
	   ["element"] = 1,
	},
	[10613] = {
	   ["rank"] = 2,
	   ["duration"] = 120,
	   ["name"] = "Windfury Totem II",
	   ["element"] = 4,
	},
	[10614] = {
	   ["rank"] = 3,
	   ["duration"] = 120,
	   ["name"] = "Windfury Totem III",
	   ["element"] = 4,
	},
	[8071] = {
	   ["rank"] = 1,
	   ["duration"] = 120,
	   ["name"] = "Stoneskin Totem I",
	   ["element"] = 2,
	},
	[10495] = {
	   ["rank"] = 2,
	   ["duration"] = 60,
	   ["name"] = "Mana Spring Totem II",
	   ["element"] = 3,
	},
	[10496] = {
	   ["rank"] = 3,
	   ["duration"] = 60,
	   ["name"] = "Mana Spring Totem III",
	   ["element"] = 3,
	},
	[10497] = {
	   ["rank"] = 4,
	   ["duration"] = 60,
	   ["name"] = "Mana Spring Totem IV",
	   ["element"] = 3,
	},
	[8075] = {
	   ["rank"] = 1,
	   ["duration"] = 120,
	   ["name"] = "Strength of Earth Totem I",
	   ["element"] = 2,
	},
	[10627] = {
	   ["rank"] = 2,
	   ["duration"] = 120,
	   ["name"] = "Grace of Air Totem II",
	   ["element"] = 4,
	},
	[6363] = {
	   ["rank"] = 2,
	   ["duration"] = 35,
	   ["name"] = "Searing Totem II",
	   ["element"] = 1,
	},
	[6364] = {
	   ["rank"] = 3,
	   ["duration"] = 40,
	   ["name"] = "Searing Totem III",
	   ["element"] = 1,
	},
	[6365] = {
	   ["rank"] = 4,
	   ["duration"] = 45,
	   ["name"] = "Searing Totem IV",
	   ["element"] = 1,
	},
	[8227] = {
	   ["rank"] = 1,
	   ["duration"] = 120,
	   ["name"] = "Flametongue Totem I",
	   ["element"] = 1,
	},
	[22047] = {
	   ["rank"] = 1,
	   ["duration"] = 30,
	   ["name"] = "Testing Totem I",
	   ["element"] = 1,
	},
	[17354] = {
	   ["rank"] = 2,
	   ["duration"] = 12,
	   ["name"] = "Mana Tide Totem II",
	   ["element"] = 3,
	},
	[25359] = {
	   ["rank"] = 3,
	   ["duration"] = 120,
	   ["name"] = "Grace of Air Totem III",
	   ["element"] = 4,
	},
	[25361] = {
	   ["rank"] = 5,
	   ["duration"] = 120,
	   ["name"] = "Strength of Earth Totem V",
	   ["element"] = 2,
	},
	[5675] = {
	   ["rank"] = 1,
	   ["duration"] = 60,
	   ["name"] = "Mana Spring Totem I",
	   ["element"] = 3,
	},
	[10526] = {
	   ["rank"] = 3,
	   ["duration"] = 120,
	   ["name"] = "Flametongue Totem III",
	   ["element"] = 1,
	},
	[6375] = {
	   ["rank"] = 2,
	   ["duration"] = 60,
	   ["name"] = "Healing Stream Totem II",
	   ["element"] = 3,
	},
	[8154] = {
	   ["rank"] = 2,
	   ["duration"] = 120,
	   ["name"] = "Stoneskin Totem II",
	   ["element"] = 2,
	},
	[8498] = {
	   ["rank"] = 2,
	   ["duration"] = 5,
	   ["name"] = "Fire Nova Totem II",
	   ["element"] = 1,
	},
	[6377] = {
	   ["rank"] = 3,
	   ["duration"] = 60,
	   ["name"] = "Healing Stream Totem III",
	   ["element"] = 3,
	},
	[10406] = {
	   ["rank"] = 4,
	   ["duration"] = 120,
	   ["name"] = "Stoneskin Totem IV",
	   ["element"] = 2,
	},
	[10407] = {
	   ["rank"] = 5,
	   ["duration"] = 120,
	   ["name"] = "Stoneskin Totem V",
	   ["element"] = 2,
	},
	[10408] = {
	   ["rank"] = 6,
	   ["duration"] = 120,
	   ["name"] = "Stoneskin Totem VI",
	   ["element"] = 2,
	},
	[10537] = {
	   ["rank"] = 2,
	   ["duration"] = 120,
	   ["name"] = "Fire Resistance Totem II",
	   ["element"] = 3,
	},
	[10538] = {
	   ["rank"] = 3,
	   ["duration"] = 120,
	   ["name"] = "Fire Resistance Totem III",
	   ["element"] = 3,
	},
	[15111] = {
	   ["rank"] = 2,
	   ["duration"] = 120,
	   ["name"] = "Windwall Totem II",
	   ["element"] = 4,
	},
	[15112] = {
	   ["rank"] = 3,
	   ["duration"] = 120,
	   ["name"] = "Windwall Totem III",
	   ["element"] = 4,
	},
	[8160] = {
	   ["rank"] = 2,
	   ["duration"] = 120,
	   ["name"] = "Strength of Earth Totem II",
	   ["element"] = 2,
	},
	[8161] = {
	   ["rank"] = 3,
	   ["duration"] = 120,
	   ["name"] = "Strength of Earth Totem III",
	   ["element"] = 2,
	},
	[8512] = {
	   ["rank"] = 1,
	   ["duration"] = 120,
	   ["name"] = "Windfury Totem I",
	   ["element"] = 4,
	},
	[8262] = {
	   ["rank"] = 1,
	   ["duration"] = 30,
	   ["name"] = "Elemental Protection Totem I",
	   ["element"] = 3,
	},
	[8264] = {
	   ["rank"] = 1,
	   ["duration"] = 20,
	   ["name"] = "Lava Spout Totem I",
	   ["element"] = 1,
	},
	[11314] = {
	   ["rank"] = 4,
	   ["duration"] = 5,
	   ["name"] = "Fire Nova Totem IV",
	   ["element"] = 1,
	},
	[8166] = {
	   ["duration"] = 120,
	   ["name"] = "Poison Cleansing Totem",
	   ["element"] = 3,
	},
	[10427] = {
	   ["rank"] = 5,
	   ["duration"] = 15,
	   ["name"] = "Stoneclaw Totem V",
	   ["element"] = 2,
	},
	[10428] = {
	   ["rank"] = 6,
	   ["duration"] = 15,
	   ["name"] = "Stoneclaw Totem VI",
	   ["element"] = 2,
	},
	[6390] = {
	   ["rank"] = 2,
	   ["duration"] = 15,
	   ["name"] = "Stoneclaw Totem II",
	   ["element"] = 2,
	},
	[6391] = {
	   ["rank"] = 3,
	   ["duration"] = 15,
	   ["name"] = "Stoneclaw Totem III",
	   ["element"] = 2,
	},
	[6392] = {
	   ["rank"] = 4,
	   ["duration"] = 15,
	   ["name"] = "Stoneclaw Totem IV",
	   ["element"] = 2,
	},
	[1535] = {
	   ["rank"] = 1,
	   ["duration"] = 5,
	   ["name"] = "Fire Nova Totem I",
	   ["element"] = 1,
	},
	[10438] = {
	   ["rank"] = 6,
	   ["duration"] = 55,
	   ["name"] = "Searing Totem VI",
	   ["element"] = 1,
	},
	[10442] = {
	   ["rank"] = 4,
	   ["duration"] = 120,
	   ["name"] = "Strength of Earth Totem IV",
	   ["element"] = 2,
	},
	[2484] = {
	   ["duration"] = 45,
	   ["name"] = "Earthbind Totem",
	   ["element"] = 2,
	},
	[25908] = {
	   ["duration"] = 120,
	   ["name"] = "Tranquil Air Totem",
	   ["element"] = 4,
	},
	[17359] = {
	   ["rank"] = 3,
	   ["duration"] = 12,
	   ["name"] = "Mana Tide Totem III",
	   ["element"] = 3,
	},
	[8184] = {
	   ["rank"] = 1,
	   ["duration"] = 120,
	   ["name"] = "Fire Resistance Totem I",
	   ["element"] = 3,
	},
	[10437] = {
	   ["rank"] = 5,
	   ["duration"] = 50,
	   ["name"] = "Searing Totem V",
	   ["element"] = 1,
	},
	[8177] = {
	   ["duration"] = 45,
	   ["name"] = "Grounding Totem",
	   ["element"] = 4,
	},
	[15107] = {
	   ["rank"] = 1,
	   ["duration"] = 120,
	   ["name"] = "Windwall Totem I",
	   ["element"] = 4,
	},
	[11315] = {
	   ["rank"] = 5,
	   ["duration"] = 5,
	   ["name"] = "Fire Nova Totem V",
	   ["element"] = 1,
	},
	[6495] = {
	   ["duration"] = 300,
	   ["name"] = "Sentry Totem",
	   ["element"] = 4,
	},
	[15786] = {
	   ["duration"] = 45,
	   ["name"] = "Earthbind Totem",
	   ["element"] = 2,
	},
	[15787] = {
	   ["duration"] = 5,
	   ["name"] = "Moonflare Totem",
	   ["element"] = 1,
	},
	[8835] = {
	   ["rank"] = 1,
	   ["duration"] = 120,
	   ["name"] = "Grace of Air Totem I",
	   ["element"] = 4,
	},
	[10601] = {
	   ["rank"] = 3,
	   ["duration"] = 120,
	   ["name"] = "Nature Resistance Totem III",
	   ["element"] = 4,
	},
	[8181] = {
	   ["rank"] = 1,
	   ["duration"] = 120,
	   ["name"] = "Frost Resistance Totem I",
	   ["element"] = 1,
	},
	[8170] = {
	   ["duration"] = 120,
	   ["name"] = "Disease Cleansing Totem",
	   ["element"] = 3,
	},
	[3599] = {
	   ["rank"] = 1,
	   ["duration"] = 30,
	   ["name"] = "Searing Totem I",
	   ["element"] = 1,
	},
	[10586] = {
	   ["rank"] = 3,
	   ["duration"] = 20,
	   ["name"] = "Magma Totem III",
	   ["element"] = 1,
	},
	[10587] = {
	   ["rank"] = 4,
	   ["duration"] = 20,
	   ["name"] = "Magma Totem IV",
	   ["element"] = 1,
	},
	[10585] = {
	   ["rank"] = 2,
	   ["duration"] = 20,
	   ["name"] = "Magma Totem II",
	   ["element"] = 1,
	},
	[10462] = {
	   ["rank"] = 4,
	   ["duration"] = 60,
	   ["name"] = "Healing Stream Totem IV",
	   ["element"] = 3,
	},
	[10463] = {
	   ["rank"] = 5,
	   ["duration"] = 60,
	   ["name"] = "Healing Stream Totem V",
	   ["element"] = 3,
	},
	[8155] = {
	   ["rank"] = 3,
	   ["duration"] = 120,
	   ["name"] = "Stoneskin Totem III",
	   ["element"] = 2,
	},
	[5730] = {
	   ["rank"] = 1,
	   ["duration"] = 15,
	   ["name"] = "Stoneclaw Totem I",
	   ["element"] = 2,
	},
	[8499] = {
	   ["rank"] = 3,
	   ["duration"] = 5,
	   ["name"] = "Fire Nova Totem III",
	   ["element"] = 1,
	},
	[8249] = {
	   ["rank"] = 2,
	   ["duration"] = 120,
	   ["name"] = "Flametongue Totem II",
	   ["element"] = 1,
	},
	[8143] = {
	   ["duration"] = 120,
	   ["name"] = "Tremor Totem",
	   ["element"] = 2,
	},
 }
 
 local LogTotemInfo = {
	{
	   ["time"] = "[19:42:26]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-836-0001FA6500", -- [2]
		  836, -- [3]
	   },
	   ["spellInfo"] = {
		  "LOGINEFFECT", -- [1]
		  nil, -- [2]
		  136235, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  836, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 836,
	}, -- [1]
	{
	   ["time"] = "[19:43:42]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-2484-0001FA654E", -- [2]
		  2484, -- [3]
	   },
	   ["spellInfo"] = {
		  "Earthbind Totem", -- [1]
		  nil, -- [2]
		  136102, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  2484, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 2484,
	}, -- [2]
	{
	   ["time"] = "[19:43:42]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 2484,
	}, -- [3]
	{
	   ["time"] = "[19:43:43]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 2484,
	}, -- [4]
	{
	   ["time"] = "[19:44:28]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 2484,
	}, -- [5]
	{
	   ["time"] = "[19:44:30]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-1535-0000FA657E", -- [2]
		  1535, -- [3]
	   },
	   ["spellInfo"] = {
		  "Fire Nova Totem", -- [1]
		  nil, -- [2]
		  135824, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  1535, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 1535,
	}, -- [6]
	{
	   ["time"] = "[19:44:30]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 1535,
	}, -- [7]
	{
	   ["time"] = "[19:44:37]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 1535,
	}, -- [8]
	{
	   ["time"] = "[19:44:46]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-8498-00067A658E", -- [2]
		  8498, -- [3]
	   },
	   ["spellInfo"] = {
		  "Fire Nova Totem", -- [1]
		  nil, -- [2]
		  135824, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  8498, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 8498,
	}, -- [9]
	{
	   ["time"] = "[19:44:46]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8498,
	}, -- [10]
	{
	   ["time"] = "[19:44:46]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8498,
	}, -- [11]
	{
	   ["time"] = "[19:44:53]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8498,
	}, -- [12]
	{
	   ["time"] = "[19:45:02]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-8499-00017A659E", -- [2]
		  8499, -- [3]
	   },
	   ["spellInfo"] = {
		  "Fire Nova Totem", -- [1]
		  nil, -- [2]
		  135824, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  8499, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 8499,
	}, -- [13]
	{
	   ["time"] = "[19:45:02]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8499,
	}, -- [14]
	{
	   ["time"] = "[19:45:02]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8499,
	}, -- [15]
	{
	   ["time"] = "[19:45:09]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8499,
	}, -- [16]
	{
	   ["time"] = "[19:45:17]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-11314-00007A65AE", -- [2]
		  11314, -- [3]
	   },
	   ["spellInfo"] = {
		  "Fire Nova Totem", -- [1]
		  nil, -- [2]
		  135824, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  11314, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 11314,
	}, -- [17]
	{
	   ["time"] = "[19:45:18]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 11314,
	}, -- [18]
	{
	   ["time"] = "[19:45:24]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 11314,
	}, -- [19]
	{
	   ["time"] = "[19:45:34]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-11315-00017A65BE", -- [2]
		  11315, -- [3]
	   },
	   ["spellInfo"] = {
		  "Fire Nova Totem", -- [1]
		  nil, -- [2]
		  135824, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  11315, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 11315,
	}, -- [20]
	{
	   ["time"] = "[19:45:34]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 11315,
	}, -- [21]
	{
	   ["time"] = "[19:45:40]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 11315,
	}, -- [22]
	{
	   ["time"] = "[19:45:50]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-8190-0001FA65CE", -- [2]
		  8190, -- [3]
	   },
	   ["spellInfo"] = {
		  "Magma Totem", -- [1]
		  nil, -- [2]
		  135826, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  8190, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 8190,
	}, -- [23]
	{
	   ["time"] = "[19:45:50]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8190,
	}, -- [24]
	{
	   ["time"] = "[19:45:50]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8190,
	}, -- [25]
	{
	   ["time"] = "[19:46:11]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8190,
	}, -- [26]
	{
	   ["time"] = "[19:46:11]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-10585-0003FA65E3", -- [2]
		  10585, -- [3]
	   },
	   ["spellInfo"] = {
		  "Magma Totem", -- [1]
		  nil, -- [2]
		  135826, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  10585, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 10585,
	}, -- [27]
	{
	   ["time"] = "[19:46:12]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10585,
	}, -- [28]
	{
	   ["time"] = "[19:46:32]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-10586-00037A65F8", -- [2]
		  10586, -- [3]
	   },
	   ["spellInfo"] = {
		  "Magma Totem", -- [1]
		  nil, -- [2]
		  135826, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  10586, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 10586,
	}, -- [29]
	{
	   ["time"] = "[19:46:32]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10586,
	}, -- [30]
	{
	   ["time"] = "[19:46:53]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-10587-00017A660D", -- [2]
		  10587, -- [3]
	   },
	   ["spellInfo"] = {
		  "Magma Totem", -- [1]
		  nil, -- [2]
		  135826, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  10587, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 10587,
	}, -- [31]
	{
	   ["time"] = "[19:46:53]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10587,
	}, -- [32]
	{
	   ["time"] = "[19:46:53]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10587,
	}, -- [33]
	{
	   ["time"] = "[19:47:13]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-3599-0000FA6622", -- [2]
		  3599, -- [3]
	   },
	   ["spellInfo"] = {
		  "Searing Totem", -- [1]
		  nil, -- [2]
		  135825, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  3599, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 3599,
	}, -- [34]
	{
	   ["time"] = "[19:47:14]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 3599,
	}, -- [35]
	{
	   ["time"] = "[19:47:14]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 3599,
	}, -- [36]
	{
	   ["time"] = "[19:47:45]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 3599,
	}, -- [37]
	{
	   ["time"] = "[19:47:50]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-6363-0001FA6646", -- [2]
		  6363, -- [3]
	   },
	   ["spellInfo"] = {
		  "Searing Totem", -- [1]
		  nil, -- [2]
		  135825, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  6363, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 6363,
	}, -- [38]
	{
	   ["time"] = "[19:47:50]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 6363,
	}, -- [39]
	{
	   ["time"] = "[19:48:26]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 6363,
	}, -- [40]
	{
	   ["time"] = "[19:48:28]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-6364-00007A666D", -- [2]
		  6364, -- [3]
	   },
	   ["spellInfo"] = {
		  "Searing Totem", -- [1]
		  nil, -- [2]
		  135825, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  6364, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 6364,
	}, -- [41]
	{
	   ["time"] = "[19:48:29]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 6364,
	}, -- [42]
	{
	   ["time"] = "[19:48:29]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 6364,
	}, -- [43]
	{
	   ["time"] = "[19:49:10]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 6364,
	}, -- [44]
	{
	   ["time"] = "[19:49:12]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-6365-0000FA6698", -- [2]
		  6365, -- [3]
	   },
	   ["spellInfo"] = {
		  "Searing Totem", -- [1]
		  nil, -- [2]
		  135825, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  6365, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 6365,
	}, -- [45]
	{
	   ["time"] = "[19:49:12]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 6365,
	}, -- [46]
	{
	   ["time"] = "[19:49:12]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 6365,
	}, -- [47]
	{
	   ["time"] = "[19:49:58]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 6365,
	}, -- [48]
	{
	   ["time"] = "[19:50:06]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-10437-00017A66CE", -- [2]
		  10437, -- [3]
	   },
	   ["spellInfo"] = {
		  "Searing Totem", -- [1]
		  nil, -- [2]
		  135825, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  10437, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 10437,
	}, -- [49]
	{
	   ["time"] = "[19:50:06]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10437,
	}, -- [50]
	{
	   ["time"] = "[19:50:06]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10437,
	}, -- [51]
	{
	   ["time"] = "[19:50:29]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-23247-00037A66E2", -- [2]
		  23247, -- [3]
	   },
	   ["spellInfo"] = {
		  "Great White Kodo", -- [1]
		  nil, -- [2]
		  132243, -- [3]
		  3000, -- [4]
		  0, -- [5]
		  0, -- [6]
		  23247, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 23247,
	}, -- [52]
	{
	   ["time"] = "[19:50:37]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 23247,
	}, -- [53]
	{
	   ["time"] = "[19:51:17]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-10437-0002FA6715", -- [2]
		  10437, -- [3]
	   },
	   ["spellInfo"] = {
		  "Searing Totem", -- [1]
		  nil, -- [2]
		  135825, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  10437, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 10437,
	}, -- [54]
	{
	   ["time"] = "[19:51:17]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10437,
	}, -- [55]
	{
	   ["time"] = "[19:52:09]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10437,
	}, -- [56]
	{
	   ["time"] = "[19:52:13]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-10438-00017A674D", -- [2]
		  10438, -- [3]
	   },
	   ["spellInfo"] = {
		  "Searing Totem", -- [1]
		  nil, -- [2]
		  135825, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  10438, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 10438,
	}, -- [57]
	{
	   ["time"] = "[19:52:13]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10438,
	}, -- [58]
	{
	   ["time"] = "[19:52:13]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10438,
	}, -- [59]
	{
	   ["time"] = "[19:53:10]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10438,
	}, -- [60]
	{
	   ["time"] = "[19:53:11]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-5730-0001FA6787", -- [2]
		  5730, -- [3]
	   },
	   ["spellInfo"] = {
		  "Stoneclaw Totem", -- [1]
		  nil, -- [2]
		  136097, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  5730, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 5730,
	}, -- [61]
	{
	   ["time"] = "[19:53:11]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 5730,
	}, -- [62]
	{
	   ["time"] = "[19:53:11]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 5730,
	}, -- [63]
	{
	   ["time"] = "[19:53:27]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 5730,
	}, -- [64]
	{
	   ["time"] = "[19:53:42]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-6390-0000FA67A6", -- [2]
		  6390, -- [3]
	   },
	   ["spellInfo"] = {
		  "Stoneclaw Totem", -- [1]
		  nil, -- [2]
		  136097, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  6390, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 6390,
	}, -- [65]
	{
	   ["time"] = "[19:53:42]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 6390,
	}, -- [66]
	{
	   ["time"] = "[19:53:42]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 6390,
	}, -- [67]
	{
	   ["time"] = "[19:53:59]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 6390,
	}, -- [68]
	{
	   ["time"] = "[19:54:13]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-6391-00017A67C5", -- [2]
		  6391, -- [3]
	   },
	   ["spellInfo"] = {
		  "Stoneclaw Totem", -- [1]
		  nil, -- [2]
		  136097, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  6391, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 6391,
	}, -- [69]
	{
	   ["time"] = "[19:54:13]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 6391,
	}, -- [70]
	{
	   ["time"] = "[19:54:13]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 6391,
	}, -- [71]
	{
	   ["time"] = "[19:54:29]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 6391,
	}, -- [72]
	{
	   ["time"] = "[19:54:45]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-6392-00007A67E5", -- [2]
		  6392, -- [3]
	   },
	   ["spellInfo"] = {
		  "Stoneclaw Totem", -- [1]
		  nil, -- [2]
		  136097, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  6392, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 6392,
	}, -- [73]
	{
	   ["time"] = "[19:54:45]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 6392,
	}, -- [74]
	{
	   ["time"] = "[19:54:45]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 6392,
	}, -- [75]
	{
	   ["time"] = "[19:55:01]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 6392,
	}, -- [76]
	{
	   ["time"] = "[19:55:16]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-10427-00007A6804", -- [2]
		  10427, -- [3]
	   },
	   ["spellInfo"] = {
		  "Stoneclaw Totem", -- [1]
		  nil, -- [2]
		  136097, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  10427, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 10427,
	}, -- [77]
	{
	   ["time"] = "[19:55:16]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10427,
	}, -- [78]
	{
	   ["time"] = "[19:55:16]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10427,
	}, -- [79]
	{
	   ["time"] = "[19:55:32]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10427,
	}, -- [80]
	{
	   ["time"] = "[19:55:46]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-10428-0003FA6822", -- [2]
		  10428, -- [3]
	   },
	   ["spellInfo"] = {
		  "Stoneclaw Totem", -- [1]
		  nil, -- [2]
		  136097, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  10428, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 10428,
	}, -- [81]
	{
	   ["time"] = "[19:55:46]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10428,
	}, -- [82]
	{
	   ["time"] = "[19:55:46]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10428,
	}, -- [83]
	{
	   ["time"] = "[19:56:02]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10428,
	}, -- [84]
	{
	   ["time"] = "[19:56:19]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-8184-00017A6843", -- [2]
		  8184, -- [3]
	   },
	   ["spellInfo"] = {
		  "Fire Resistance Totem", -- [1]
		  nil, -- [2]
		  135832, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  8184, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 8184,
	}, -- [85]
	{
	   ["time"] = "[19:56:19]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8184,
	}, -- [86]
	{
	   ["time"] = "[19:56:19]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8184,
	}, -- [87]
	{
	   ["time"] = "[19:56:34]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-10537-0001FA6852", -- [2]
		  10537, -- [3]
	   },
	   ["spellInfo"] = {
		  "Fire Resistance Totem", -- [1]
		  nil, -- [2]
		  135832, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  10537, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 10537,
	}, -- [88]
	{
	   ["time"] = "[19:56:34]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10537,
	}, -- [89]
	{
	   ["time"] = "[19:56:34]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10537,
	}, -- [90]
	{
	   ["time"] = "[19:56:45]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-10538-0000FA685D", -- [2]
		  10538, -- [3]
	   },
	   ["spellInfo"] = {
		  "Fire Resistance Totem", -- [1]
		  nil, -- [2]
		  135832, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  10538, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 10538,
	}, -- [91]
	{
	   ["time"] = "[19:56:45]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10538,
	}, -- [92]
	{
	   ["time"] = "[19:56:45]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10538,
	}, -- [93]
	{
	   ["time"] = "[19:56:56]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-8181-0000FA6868", -- [2]
		  8181, -- [3]
	   },
	   ["spellInfo"] = {
		  "Frost Resistance Totem", -- [1]
		  nil, -- [2]
		  135866, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  8181, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 8181,
	}, -- [94]
	{
	   ["time"] = "[19:56:56]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8181,
	}, -- [95]
	{
	   ["time"] = "[19:56:56]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8181,
	}, -- [96]
	{
	   ["time"] = "[19:57:03]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-10478-00027A686F", -- [2]
		  10478, -- [3]
	   },
	   ["spellInfo"] = {
		  "Frost Resistance Totem", -- [1]
		  nil, -- [2]
		  135866, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  10478, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 10478,
	}, -- [97]
	{
	   ["time"] = "[19:57:03]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10478,
	}, -- [98]
	{
	   ["time"] = "[19:57:03]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10478,
	}, -- [99]
	{
	   ["time"] = "[19:57:12]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-10479-0000FA6878", -- [2]
		  10479, -- [3]
	   },
	   ["spellInfo"] = {
		  "Frost Resistance Totem", -- [1]
		  nil, -- [2]
		  135866, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  10479, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 10479,
	}, -- [100]
	{
	   ["time"] = "[19:57:12]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10479,
	}, -- [101]
	{
	   ["time"] = "[19:57:12]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10479,
	}, -- [102]
	{
	   ["time"] = "[19:57:25]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-8835-0003FA6885", -- [2]
		  8835, -- [3]
	   },
	   ["spellInfo"] = {
		  "Grace of Air Totem", -- [1]
		  nil, -- [2]
		  136046, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  8835, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 8835,
	}, -- [103]
	{
	   ["time"] = "[19:57:25]",
	   ["args"] = {
		  4, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8835,
	}, -- [104]
	{
	   ["time"] = "[19:57:26]",
	   ["args"] = {
		  4, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8835,
	}, -- [105]
	{
	   ["time"] = "[19:57:38]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-10627-0002FA6892", -- [2]
		  10627, -- [3]
	   },
	   ["spellInfo"] = {
		  "Grace of Air Totem", -- [1]
		  nil, -- [2]
		  136046, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  10627, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 10627,
	}, -- [106]
	{
	   ["time"] = "[19:57:38]",
	   ["args"] = {
		  4, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10627,
	}, -- [107]
	{
	   ["time"] = "[19:57:39]",
	   ["args"] = {
		  4, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10627,
	}, -- [108]
	{
	   ["time"] = "[19:57:51]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-8177-00007A689F", -- [2]
		  8177, -- [3]
	   },
	   ["spellInfo"] = {
		  "Grounding Totem", -- [1]
		  nil, -- [2]
		  136039, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  8177, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 8177,
	}, -- [109]
	{
	   ["time"] = "[19:57:51]",
	   ["args"] = {
		  4, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8177,
	}, -- [110]
	{
	   ["time"] = "[19:57:51]",
	   ["args"] = {
		  4, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8177,
	}, -- [111]
	{
	   ["time"] = "[19:58:37]",
	   ["args"] = {
		  4, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8177,
	}, -- [112]
	{
	   ["time"] = "[19:58:38]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-10595-0002FA68CE", -- [2]
		  10595, -- [3]
	   },
	   ["spellInfo"] = {
		  "Nature Resistance Totem", -- [1]
		  nil, -- [2]
		  136061, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  10595, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 10595,
	}, -- [113]
	{
	   ["time"] = "[19:58:38]",
	   ["args"] = {
		  4, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10595,
	}, -- [114]
	{
	   ["time"] = "[19:58:38]",
	   ["args"] = {
		  4, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10595,
	}, -- [115]
	{
	   ["time"] = "[19:58:46]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10595,
	}, -- [116]
	{
	   ["time"] = "[19:58:46]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-10600-0002FA68D6", -- [2]
		  10600, -- [3]
	   },
	   ["spellInfo"] = {
		  "Nature Resistance Totem", -- [1]
		  nil, -- [2]
		  136061, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  10600, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 10600,
	}, -- [117]
	{
	   ["time"] = "[19:58:46]",
	   ["args"] = {
		  4, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10600,
	}, -- [118]
	{
	   ["time"] = "[19:58:46]",
	   ["args"] = {
		  4, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10600,
	}, -- [119]
	{
	   ["time"] = "[19:58:53]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-10601-0002FA68DD", -- [2]
		  10601, -- [3]
	   },
	   ["spellInfo"] = {
		  "Nature Resistance Totem", -- [1]
		  nil, -- [2]
		  136061, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  10601, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 10601,
	}, -- [120]
	{
	   ["time"] = "[19:58:54]",
	   ["args"] = {
		  4, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10601,
	}, -- [121]
	{
	   ["time"] = "[19:58:54]",
	   ["args"] = {
		  4, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10601,
	}, -- [122]
	{
	   ["time"] = "[19:59:01]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-6495-0004FA68E5", -- [2]
		  6495, -- [3]
	   },
	   ["spellInfo"] = {
		  "Sentry Totem", -- [1]
		  nil, -- [2]
		  136082, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  6495, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 6495,
	}, -- [123]
	{
	   ["time"] = "[19:59:01]",
	   ["args"] = {
		  4, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 6495,
	}, -- [124]
	{
	   ["time"] = "[19:59:01]",
	   ["args"] = {
		  4, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 6495,
	}, -- [125]
	{
	   ["time"] = "[19:59:14]",
	   ["args"] = {
		  1, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 6495,
	}, -- [126]
	{
	   ["time"] = "[19:59:17]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-8071-0003FA68F5", -- [2]
		  8071, -- [3]
	   },
	   ["spellInfo"] = {
		  "Stoneskin Totem", -- [1]
		  nil, -- [2]
		  136098, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  8071, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 8071,
	}, -- [127]
	{
	   ["time"] = "[19:59:17]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8071,
	}, -- [128]
	{
	   ["time"] = "[19:59:18]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8071,
	}, -- [129]
	{
	   ["time"] = "[19:59:27]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-8154-00017A6900", -- [2]
		  8154, -- [3]
	   },
	   ["spellInfo"] = {
		  "Stoneskin Totem", -- [1]
		  nil, -- [2]
		  136098, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  8154, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 8154,
	}, -- [130]
	{
	   ["time"] = "[19:59:27]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8154,
	}, -- [131]
	{
	   ["time"] = "[19:59:28]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8154,
	}, -- [132]
	{
	   ["time"] = "[19:59:36]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-8155-0000FA6908", -- [2]
		  8155, -- [3]
	   },
	   ["spellInfo"] = {
		  "Stoneskin Totem", -- [1]
		  nil, -- [2]
		  136098, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  8155, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 8155,
	}, -- [133]
	{
	   ["time"] = "[19:59:36]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8155,
	}, -- [134]
	{
	   ["time"] = "[19:59:36]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8155,
	}, -- [135]
	{
	   ["time"] = "[19:59:44]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-10406-0001FA6911", -- [2]
		  10406, -- [3]
	   },
	   ["spellInfo"] = {
		  "Stoneskin Totem", -- [1]
		  nil, -- [2]
		  136098, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  10406, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 10406,
	}, -- [136]
	{
	   ["time"] = "[19:59:45]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10406,
	}, -- [137]
	{
	   ["time"] = "[19:59:53]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-10407-0000FA6919", -- [2]
		  10407, -- [3]
	   },
	   ["spellInfo"] = {
		  "Stoneskin Totem", -- [1]
		  nil, -- [2]
		  136098, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  10407, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 10407,
	}, -- [138]
	{
	   ["time"] = "[19:59:53]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10407,
	}, -- [139]
	{
	   ["time"] = "[19:59:53]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10407,
	}, -- [140]
	{
	   ["time"] = "[20:00:00]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-10408-0000FA6920", -- [2]
		  10408, -- [3]
	   },
	   ["spellInfo"] = {
		  "Stoneskin Totem", -- [1]
		  nil, -- [2]
		  136098, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  10408, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 10408,
	}, -- [141]
	{
	   ["time"] = "[20:00:00]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10408,
	}, -- [142]
	{
	   ["time"] = "[20:00:00]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10408,
	}, -- [143]
	{
	   ["time"] = "[20:00:06]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-8075-00007A6927", -- [2]
		  8075, -- [3]
	   },
	   ["spellInfo"] = {
		  "Strength of Earth Totem", -- [1]
		  nil, -- [2]
		  136023, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  8075, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 8075,
	}, -- [144]
	{
	   ["time"] = "[20:00:07]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8075,
	}, -- [145]
	{
	   ["time"] = "[20:00:07]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8075,
	}, -- [146]
	{
	   ["time"] = "[20:00:12]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-8160-00037A692C", -- [2]
		  8160, -- [3]
	   },
	   ["spellInfo"] = {
		  "Strength of Earth Totem", -- [1]
		  nil, -- [2]
		  136023, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  8160, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 8160,
	}, -- [147]
	{
	   ["time"] = "[20:00:12]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8160,
	}, -- [148]
	{
	   ["time"] = "[20:00:13]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8160,
	}, -- [149]
	{
	   ["time"] = "[20:00:18]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-8161-0001FA6932", -- [2]
		  8161, -- [3]
	   },
	   ["spellInfo"] = {
		  "Strength of Earth Totem", -- [1]
		  nil, -- [2]
		  136023, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  8161, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 8161,
	}, -- [150]
	{
	   ["time"] = "[20:00:18]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8161,
	}, -- [151]
	{
	   ["time"] = "[20:00:19]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8161,
	}, -- [152]
	{
	   ["time"] = "[20:00:22]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-10442-00027A6936", -- [2]
		  10442, -- [3]
	   },
	   ["spellInfo"] = {
		  "Strength of Earth Totem", -- [1]
		  nil, -- [2]
		  136023, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  10442, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 10442,
	}, -- [153]
	{
	   ["time"] = "[20:00:22]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10442,
	}, -- [154]
	{
	   ["time"] = "[20:00:30]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-8512-00007A693F", -- [2]
		  8512, -- [3]
	   },
	   ["spellInfo"] = {
		  "Windfury Totem", -- [1]
		  nil, -- [2]
		  136114, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  8512, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 8512,
	}, -- [155]
	{
	   ["time"] = "[20:00:31]",
	   ["args"] = {
		  4, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8512,
	}, -- [156]
	{
	   ["time"] = "[20:00:36]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-10613-00027A6944", -- [2]
		  10613, -- [3]
	   },
	   ["spellInfo"] = {
		  "Windfury Totem", -- [1]
		  nil, -- [2]
		  136114, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  10613, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 10613,
	}, -- [157]
	{
	   ["time"] = "[20:00:36]",
	   ["args"] = {
		  4, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10613,
	}, -- [158]
	{
	   ["time"] = "[20:00:36]",
	   ["args"] = {
		  4, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10613,
	}, -- [159]
	{
	   ["time"] = "[20:00:43]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-10614-00027A694B", -- [2]
		  10614, -- [3]
	   },
	   ["spellInfo"] = {
		  "Windfury Totem", -- [1]
		  nil, -- [2]
		  136114, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  10614, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 10614,
	}, -- [160]
	{
	   ["time"] = "[20:00:43]",
	   ["args"] = {
		  4, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10614,
	}, -- [161]
	{
	   ["time"] = "[20:00:51]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-15107-00027A6953", -- [2]
		  15107, -- [3]
	   },
	   ["spellInfo"] = {
		  "Windwall Totem", -- [1]
		  nil, -- [2]
		  136022, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  15107, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 15107,
	}, -- [162]
	{
	   ["time"] = "[20:00:51]",
	   ["args"] = {
		  4, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 15107,
	}, -- [163]
	{
	   ["time"] = "[20:00:51]",
	   ["args"] = {
		  4, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 15107,
	}, -- [164]
	{
	   ["time"] = "[20:00:57]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-15111-0000FA695A", -- [2]
		  15111, -- [3]
	   },
	   ["spellInfo"] = {
		  "Windwall Totem", -- [1]
		  nil, -- [2]
		  136022, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  15111, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 15111,
	}, -- [165]
	{
	   ["time"] = "[20:00:58]",
	   ["args"] = {
		  4, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 15111,
	}, -- [166]
	{
	   ["time"] = "[20:00:58]",
	   ["args"] = {
		  4, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 15111,
	}, -- [167]
	{
	   ["time"] = "[20:01:04]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-15112-0001FA6960", -- [2]
		  15112, -- [3]
	   },
	   ["spellInfo"] = {
		  "Windwall Totem", -- [1]
		  nil, -- [2]
		  136022, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  15112, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 15112,
	}, -- [168]
	{
	   ["time"] = "[20:01:04]",
	   ["args"] = {
		  4, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 15112,
	}, -- [169]
	{
	   ["time"] = "[20:01:04]",
	   ["args"] = {
		  4, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 15112,
	}, -- [170]
	{
	   ["time"] = "[20:01:13]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-8170-00027A6969", -- [2]
		  8170, -- [3]
	   },
	   ["spellInfo"] = {
		  "Disease Cleansing Totem", -- [1]
		  nil, -- [2]
		  136019, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  8170, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 8170,
	}, -- [171]
	{
	   ["time"] = "[20:01:13]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8170,
	}, -- [172]
	{
	   ["time"] = "[20:01:13]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8170,
	}, -- [173]
	{
	   ["time"] = "[20:01:30]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-5394-0000FA697A", -- [2]
		  5394, -- [3]
	   },
	   ["spellInfo"] = {
		  "Healing Stream Totem", -- [1]
		  nil, -- [2]
		  135127, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  5394, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 5394,
	}, -- [174]
	{
	   ["time"] = "[20:01:30]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 5394,
	}, -- [175]
	{
	   ["time"] = "[20:01:30]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 5394,
	}, -- [176]
	{
	   ["time"] = "[20:01:36]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-6375-0002FA6980", -- [2]
		  6375, -- [3]
	   },
	   ["spellInfo"] = {
		  "Healing Stream Totem", -- [1]
		  nil, -- [2]
		  135127, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  6375, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 6375,
	}, -- [177]
	{
	   ["time"] = "[20:01:36]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 6375,
	}, -- [178]
	{
	   ["time"] = "[20:01:36]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 6375,
	}, -- [179]
	{
	   ["time"] = "[20:01:41]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-6377-0000FA6985", -- [2]
		  6377, -- [3]
	   },
	   ["spellInfo"] = {
		  "Healing Stream Totem", -- [1]
		  nil, -- [2]
		  135127, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  6377, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 6377,
	}, -- [180]
	{
	   ["time"] = "[20:01:41]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 6377,
	}, -- [181]
	{
	   ["time"] = "[20:01:41]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 6377,
	}, -- [182]
	{
	   ["time"] = "[20:01:49]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-10462-0001FA698D", -- [2]
		  10462, -- [3]
	   },
	   ["spellInfo"] = {
		  "Healing Stream Totem", -- [1]
		  nil, -- [2]
		  135127, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  10462, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 10462,
	}, -- [183]
	{
	   ["time"] = "[20:01:49]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10462,
	}, -- [184]
	{
	   ["time"] = "[20:01:49]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10462,
	}, -- [185]
	{
	   ["time"] = "[20:01:56]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-10463-00007A6994", -- [2]
		  10463, -- [3]
	   },
	   ["spellInfo"] = {
		  "Healing Stream Totem", -- [1]
		  nil, -- [2]
		  135127, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  10463, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 10463,
	}, -- [186]
	{
	   ["time"] = "[20:01:56]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10463,
	}, -- [187]
	{
	   ["time"] = "[20:02:02]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-5675-00017A699A", -- [2]
		  5675, -- [3]
	   },
	   ["spellInfo"] = {
		  "Mana Spring Totem", -- [1]
		  nil, -- [2]
		  136053, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  5675, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 5675,
	}, -- [188]
	{
	   ["time"] = "[20:02:02]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 5675,
	}, -- [189]
	{
	   ["time"] = "[20:02:08]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-10495-00057A69A0", -- [2]
		  10495, -- [3]
	   },
	   ["spellInfo"] = {
		  "Mana Spring Totem", -- [1]
		  nil, -- [2]
		  136053, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  10495, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 10495,
	}, -- [190]
	{
	   ["time"] = "[20:02:08]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10495,
	}, -- [191]
	{
	   ["time"] = "[20:02:09]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10495,
	}, -- [192]
	{
	   ["time"] = "[20:02:15]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-10496-00007A69A7", -- [2]
		  10496, -- [3]
	   },
	   ["spellInfo"] = {
		  "Mana Spring Totem", -- [1]
		  nil, -- [2]
		  136053, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  10496, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 10496,
	}, -- [193]
	{
	   ["time"] = "[20:02:15]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10496,
	}, -- [194]
	{
	   ["time"] = "[20:02:15]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10496,
	}, -- [195]
	{
	   ["time"] = "[20:02:21]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-10497-00037A69AD", -- [2]
		  10497, -- [3]
	   },
	   ["spellInfo"] = {
		  "Mana Spring Totem", -- [1]
		  nil, -- [2]
		  136053, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  10497, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 10497,
	}, -- [196]
	{
	   ["time"] = "[20:02:21]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10497,
	}, -- [197]
	{
	   ["time"] = "[20:02:21]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10497,
	}, -- [198]
	{
	   ["time"] = "[20:02:23]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 10497,
	}, -- [199]
	{
	   ["time"] = "[20:02:29]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-8166-0003FA69B5", -- [2]
		  8166, -- [3]
	   },
	   ["spellInfo"] = {
		  "Poison Cleansing Totem", -- [1]
		  nil, -- [2]
		  136070, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  8166, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 8166,
	}, -- [200]
	{
	   ["time"] = "[20:02:29]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8166,
	}, -- [201]
	{
	   ["time"] = "[20:02:29]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8166,
	}, -- [202]
	{
	   ["time"] = "[20:02:36]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-25908-0001FA69BC", -- [2]
		  25908, -- [3]
	   },
	   ["spellInfo"] = {
		  "Tranquil Air Totem", -- [1]
		  nil, -- [2]
		  136013, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  25908, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 25908,
	}, -- [203]
	{
	   ["time"] = "[20:02:36]",
	   ["args"] = {
		  4, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 25908,
	}, -- [204]
	{
	   ["time"] = "[20:02:37]",
	   ["args"] = {
		  4, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 25908,
	}, -- [205]
	{
	   ["time"] = "[20:02:44]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-8143-00027A69C4", -- [2]
		  8143, -- [3]
	   },
	   ["spellInfo"] = {
		  "Tremor Totem", -- [1]
		  nil, -- [2]
		  136108, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  8143, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 8143,
	}, -- [206]
	{
	   ["time"] = "[20:02:44]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8143,
	}, -- [207]
	{
	   ["time"] = "[20:02:44]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 8143,
	}, -- [208]
	{
	   ["time"] = "[20:02:47]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-16190-00017A69C7", -- [2]
		  16190, -- [3]
	   },
	   ["spellInfo"] = {
		  "Mana Tide Totem", -- [1]
		  nil, -- [2]
		  135861, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  16190, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 16190,
	}, -- [209]
	{
	   ["time"] = "[20:02:47]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 16190,
	}, -- [210]
	{
	   ["time"] = "[20:02:47]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 16190,
	}, -- [211]
	{
	   ["time"] = "[20:03:01]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 16190,
	}, -- [212]
	{
	   ["time"] = "[20:04:38]",
	   ["args"] = {
		  4, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 16190,
	}, -- [213]
	{
	   ["time"] = "[20:04:45]",
	   ["args"] = {
		  2, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 16190,
	}, -- [214]
	{
	   ["time"] = "[20:07:50]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-17354-00007A6AF6", -- [2]
		  17354, -- [3]
	   },
	   ["spellInfo"] = {
		  "Mana Tide Totem", -- [1]
		  nil, -- [2]
		  135861, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  17354, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 17354,
	}, -- [215]
	{
	   ["time"] = "[20:07:50]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 17354,
	}, -- [216]
	{
	   ["time"] = "[20:07:50]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 17354,
	}, -- [217]
	{
	   ["time"] = "[20:08:03]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 17354,
	}, -- [218]
	{
	   ["time"] = "[20:12:51]",
	   ["args"] = {
		  "player", -- [1]
		  "Cast-3-4447-1-34-17359-00007A6C23", -- [2]
		  17359, -- [3]
	   },
	   ["spellInfo"] = {
		  "Mana Tide Totem", -- [1]
		  nil, -- [2]
		  135861, -- [3]
		  0, -- [4]
		  0, -- [5]
		  0, -- [6]
		  17359, -- [7]
	   },
	   ["event"] = "UNIT_SPELLCAST_SUCCEEDED",
	   ["spellID"] = 17359,
	}, -- [219]
	{
	   ["time"] = "[20:12:51]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 17359,
	}, -- [220]
	{
	   ["time"] = "[20:12:51]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 17359,
	}, -- [221]
	{
	   ["time"] = "[20:13:05]",
	   ["args"] = {
		  3, -- [1]
	   },
	   ["event"] = "PLAYER_TOTEM_UPDATE",
	   ["spellID"] = 17359,
	}, -- [222]
 }
 
 local FixTotemModSpells = {
	Tremor = {
	   element = EARTH_TOTEM_SLOT,
	   spellids = { 8143, },
	   duration = 120,
	},
	Stoneskin = {
	   element = EARTH_TOTEM_SLOT,
	   spellids = { 8071, 8154, 8155, 10406, 10407, 10408, },
	   duration = 120,
	},
	Stoneclaw = {
	   element = EARTH_TOTEM_SLOT,
	   spellids = { 5730, 6390, 6391, 6392, 10427, 10428 },
	   duration = 15,
	},
	StrengthOfEarth = {
	   element = EARTH_TOTEM_SLOT,
	   spellids = { 8075, 8160, 8161, 10442, },
	   duration = 120,
	},
	EarthBind = {
	   element = EARTH_TOTEM_SLOT,
	   spellids = { 2484, },
	   duration = 45,
	},
	
	Searing = {
	   element = FIRE_TOTEM_SLOT,
	   spellids = { 3599, 6363, 6364, 6365, 10437, 10438, },
	   duration = { 30, 35, 40, 45, 50, 55, },
	},
	FireNova = {
	   element = FIRE_TOTEM_SLOT,
	   spellids = { 1535, 8498, 8499, 11314, 11315 },
	   duration = 4,
	},
	Magma = {
	   element = FIRE_TOTEM_SLOT,
	   spellids = { 8190, 10585, 10586, 10587 },
	   duration = 20,
	},
	FrostResistance = {
	   element = FIRE_TOTEM_SLOT,
	   spellids = { 8181, 10478, 10479, },
	   duration = 120,
	},
	Flametongue = {
	   element = FIRE_TOTEM_SLOT,
	   spellids = { 8227, 8249, 10526, 16387, },
	   duration = 120,
	},
	
	HealingStream = {
	   element = WATER_TOTEM_SLOT,
	   spellids = { 5394, 6375, 6377, 10462, 10463, },
	   duration = 60,
	},
	ManaTide = {
	   element = WATER_TOTEM_SLOT,
	   spellids = { 16190, 17354, 17359, },
	   duration = 12,
	},
	PoisonCleansing = {
	   element = WATER_TOTEM_SLOT,
	   spellids = { 8166, },
	   duration = 120,
	},
	DiseaseCleansing = {
	   element = WATER_TOTEM_SLOT,
	   spellids = { 8170, },
	   duration = 120,
	},
	ManaSpring = {
	   element = WATER_TOTEM_SLOT,
	   spellids = { 5675, 10495, 10496, 10497, },
	   duration = 60,
	},
	FireResistance = {
	   element = WATER_TOTEM_SLOT,
	   spellids = { 8184, 10537, 10538, },
	   duration = 120,
	},
	
	Grounding = {
	   element = AIR_TOTEM_SLOT,
	   spellids = { 8177, },
	   duration = 45,
	},
	NatureResistance = {
	   element = AIR_TOTEM_SLOT,
	   spellids = { 10595, 10600, 10601, },
	   duration = 120,
	},
	Windfury = {
	   element = AIR_TOTEM_SLOT,
	   spellids = { 8512, 10613, 10614, },
	   duration = 120,
	},
	Sentry = {
	   element = AIR_TOTEM_SLOT,
	   spellids = { 6495, },
	   duration = 300,
	},
	Windwall = {
	   element = AIR_TOTEM_SLOT,
	   spellids = { 15107, 15111, 15112, },
	   duration = 120,
	},
	GraceOfAir = {
	   element = AIR_TOTEM_SLOT,
	   spellids = { 8835, 10627, },
	   duration = 120,
	},
	TranquilAir = {
	   element = AIR_TOTEM_SLOT,
	   spellids = { 25908, },
	   duration = 120,
	},
 }
 
 WowLuaFrameOutput:Clear()
 WowLuaFrameOutput:SetTextCopyable(true)
 
 for i, v in ipairs(LogTotemInfo) do
	if v.spellInfo then
	   local id = v.spellID
	   if not TotemSpells[id] then
		  print('not found', id, v.spellInfo[1])
	   else
		  --print('found', id, v.spellInfo[1], TotemSpells[id].name)
	   end
	end
 end
 
 for n, v in pairs(FixTotemModSpells) do
	for i, id in ipairs(v.spellids) do
	   if not TotemSpells[id] then
		  print('not found', id, n)
	   else
		  --print('found', id, n, TotemSpells[id].name)
	   end
	end
 end
```