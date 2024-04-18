Proper layout of a config can make or break user and modder experience in and out of game. Determine the flow of your config settings, how they are or will be grouped into common themes, and create a layout matching player and your expectations for navigation, maintenance, and use.

## 1. How Many Configs?
The first question to ask; how many config files will there be? For small mods, one config class will almost always be enough. For more complex mods, breaking configs into parts can be very beneficial.
* _This choice will also affect what the player sees when they open your 'root' config screen._

**NOTE: Config registration can be separated into synced and non-synced (client-side) configs. If you have client-only settings, consider taking the two+ config route and putting all client settings into their own config(s)**

### [Simple] One Config
For small mods or if you want to be simple and quick about things, create one config class with all settings in one place. 
* _The screen will open to the config settings screen itself, with all options laid out in a list._
* _There will be one .toml file managing all stored data for your config._

Fzzy Config maintains the declaration order of settings when displaying them in-game. As such, best practice is to group similar setting together. This makes it easier for users to navigate the setting list in a sensible manner.
* _Don't worry about adding new setting 'in the middle' of a config class later. Fzzy Config will handle the new addition without a hiccup. Focus on keeping your settings organized as your config grows_

### [Beyond] Two+ Configs
Fzzy Config makes organizing and partitioning your config settings very easy. Simply create multiple config classes with the same namespace and they will be automatically grouped together in-game.
* _The main screen will be a 'config selector', with buttons leading to each individual config screen._
* _One .toml file will be generated per config class._

Similar settings should be grouped into configs together. A common user expectation is that configs are grouped by in-game 'elements'.
* One config per registry type: Items config, Blocks config, Enchantments config, etc.
* One config per major gameplay element: Crafting config, Loot config, Client settings, etc.

Like single config layouts, items within a config class should be organized in a meaningful manner.

## 2. Sub-Config Organization
Large configs benefit from being broken up into sub-configs, if separate config classes aren't suitable. Fzzy Config supports sub-configs in two primary ways. Both methods involve the creation of subconfig classes that are instantiated inside and called from the parent config.

### Sections
Subconfig classes can be extended from [`ConfigSection`](https://fzzyhmstrs.github.io/fconfig/-fzzy%20-config/me.fzzyhmstrs.fzzy_config.config/-config-section). Subconfigs made this way will open a new, separate config screen of their own on top of the parent config screen.
* _Sections are recommended for large sections of a parent config that belong together, where separating them into individual configs completely might be laborious._
* _For example, if you have an `ItemsConfig`, you may have a `Swords` section, an `Axes` section, and so on._

### Objects
[[Validation]] is its own topic, but for the sake of this article, FzzyConfig supports arbitrary Simple Objects (POJO/plain old java objects, POKO/plain old koktlin objects) with its validation engine. Validated Objects (called [`ValidatedAny`](https://fzzyhmstrs.github.io/fconfig/-fzzy%20-config/me.fzzyhmstrs.fzzy_config.validation.misc/-validated-any) internally) will open a 'popup' window where the user can make selections similarly to a config screen.
* _Objects are recommended where you need small, repeating blocks of particular settings that the user may want to copy and paste between settings_
* _For example, if you have an `EntityConfig, you may have an object per entity that defines common settings like health, damage, movement speed, and so on.