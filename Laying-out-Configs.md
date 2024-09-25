Proper layout of a config can make or break user and modder experience in and out of game. Determine the flow of your config settings, how they are or will be grouped into common themes, and create a layout matching expectations for navigation, maintenance, and use.

## 1. How Many Configs?
The first question to ask; how many config files will there be? For small mods, one config class will almost always be enough. For more complex mods, breaking configs into parts can be very beneficial.
* _This choice will also affect what the player sees when they open your 'root' config screen._

**NOTE: Config registration can be separated into synced and non-synced (client-side) configs. If you have client-only settings, consider splitting your config and putting all client settings together into their own config(s)**

### [Simple] One Config
For small mods or if you want to be quick about things, create one config class with all settings in one place. 
* _The screen will open to the config settings screen itself, with all options laid out in a list._
* _There will be one .toml file managing all stored data for your config._

Fzzy Config maintains the declaration order of settings when displaying them in-game. As such, best practice is to group similar setting together. This makes it easier for users to navigate the setting list in a sensible manner.
* _Don't worry about adding new setting 'in the middle' of a config class later. Fzzy Config will handle the new addition without a hiccup. Focus on keeping your settings organized as your config grows_

![SingleConfig](https://github.com/fzzyhmstrs/fconfig/assets/72876796/07e6dce3-4539-470e-b7b9-c56987197a41)

### [Beyond] Two+ Configs
Fzzy Config makes organizing and partitioning your config settings easy. Create multiple config classes with the same namespace and they will be automatically grouped together in-game.
* _The main screen will be a 'config selector', with buttons leading to each individual config screen._
* _One .toml file will be generated per config class._

Similar settings should be grouped into configs together. A common user expectation is that configs are grouped by in-game 'elements'.
* One config per registry type: Items config, Blocks config, Enchantments config, etc.
* One config per major gameplay element: Crafting config, Loot config, Client settings, etc.
* Take advantage of class-wide annotations for a particular config like [`@WithPerms`](https://github.com/fzzyhmstrs/fconfig/wiki/Annotations#withperms-)/[`@WithCustomPerms`](https://github.com/fzzyhmstrs/fconfig/wiki/Annotations#withcustomperms-) (in this case, lock some settings in a config that requires particular permissions)

Like single config layouts, items within a config class should be organized in a meaningful manner.

![TwoPlusConfig](https://github.com/fzzyhmstrs/fconfig/assets/72876796/77592618-735b-4078-acf3-de576126ac69)

## 2. Sub-Config Organization
Large configs benefit from being broken up into parts, if separate config classes aren't suitable. Fzzy Config supports sub-configs in two primary ways. Both methods involve the creation of separate classes that are instantiated inside and called from the parent config.

If you use a common subclass for creation of repeating sub-elements, either method may benefit from using the [`@Translation`](https://github.com/fzzyhmstrs/fconfig/wiki/Annotations#translation-) annotation, which will let you define common lang for all instances of the sub-config. 

### Sections
Subconfig classes can be extended from [`ConfigSection`](https://fzzyhmstrs.github.io/fconfig/-fzzy%20-config/me.fzzyhmstrs.fzzy_config.config/-config-section). Subconfigs made this way will open a new, separate config screen of their own on top of the parent config screen.
* _Sections are recommended for large sections of a parent config that belong together, where separating them into individual configs completely might be laborious._
* _For example, if you have an `ItemsConfig`, you may have a `Swords` section, an `Axes` section, and so on._

```kotlin
// kotlin
class ItemsConfig: Config(Identifier.of(MOD_ID, "items_config")) {

    //settings that apply to all items can go in the parent class

    var overallItemSetting = true
    var overallItemWeight = 10

    // category-specific settings can go into sections

    var axes = AxesSection() // axe settings are stored here
    class AxesSection: ConfigSection() { // a Config Section. Self-serializable, and will add a "layer" to the GUI.
        /* Axe-specific settings go here */
    }

    var swords = SwordsSection() // axe settings are stored here
    class SwordsSection: ConfigSection() { // a Config Section. Self-serializable, and will add a "layer" to the GUI.
        /* Sword-specific settings go here */
    }

    var tridents = TridentsSection() // axe settings are stored here
    class TridentsSection: ConfigSection() { // a Config Section. Self-serializable, and will add a "layer" to the GUI.
        /* Trident-specific settings go here */
    }
}
```

```java
// java
public class ItemsConfig extends Config {

    public ItemsConfig() {
        super(Identifier.of(MOD_ID, "items_config"));
    }

    //settings that apply to all items can go in the parent class

    public boolean overallItemSetting = true;
    public integer overallItemWeight = 10;

    // category-specific settings can go into sections

    public AxesSection axes = new AxesSection(); // axe settings are stored here
    public static class AxesSection extends ConfigSection { // a Config Section. Self-serializable, and will add a "layer" to the GUI.
        /* Axe-specific settings go here */
    }

    public SwordsSection swords = new SwordsSection(); // axe settings are stored here
    public static class SwordsSection extends ConfigSection { // a Config Section. Self-serializable, and will add a "layer" to the GUI.
        /* Sword-specific settings go here */
    }

    public TridentsSection tridents = new TridentsSection(); // axe settings are stored here
    public static class TridentsSection extends ConfigSection { // a Config Section. Self-serializable, and will add a "layer" to the GUI.
        /* Trident-specific settings go here */
    }
}
```

### Objects
[[Validation]] is its own topic, but for the sake of this article, FzzyConfig supports arbitrary Simple Objects (POJO/plain old java objects, POKO/plain old koktlin objects) with its validation engine. Validated Objects (called [`ValidatedAny`](https://fzzyhmstrs.github.io/fconfig/-fzzy%20-config/me.fzzyhmstrs.fzzy_config.validation.misc/-validated-any) internally) will open a 'popup' window where the user can make selections similarly to a config screen.
* _Objects are recommended where you need small, repeating blocks of particular settings that the user may want to copy and paste between settings_
* _For example, if you have an `EntityConfig, you may have an object per entity that defines common settings like health, damage, movement speed, and so on._

```kotlin
// kotlin
class BoisConfig: Config(Identifier.of(MOD_ID, "bois_config")) {

    // If there are common clusters of settings you want to use in many places, such as mob stats,
    // you can use ValidatedAny to implement arrangements of settings from one common source
    // the empty constructor is needed for serialization
    class BoiStats(hp: Double, dmg: Double, spd: Double): Walkable { //this doesn't *have* to implement Walkable, but it enables automatic validation

        constructor(): this(20.0, 5.0, 0.3) // empty constructor for serialization and validation

        var health = hp
        var damage = dmg
        var speed = spd
    }

    //settings built from your generic boi stats object

    var bigBoi = ValidatedAny(BoiStats(40.0,8.0,0.15))

    var littleBoi = ValidatedAny(BoiStats(10.0,1.0,0.4))

    var regularBoi = ValidatedAny(BoiStats())

    // you don't need to use ValidatedAny! FzzyConfig knows to wrap objects internally if they implement Walkable
    var plainBoi = BoiStats()
}
```

```java
// java
public class BoisConfig extends Config {

    public BoisConfig() {
        super(Identifier.of(MOD_ID, "bois_config"));
    }

    // If there are common clusters of settings you want to use in many places, such as mob stats,
    // you can use ValidatedAny to implement arrangements of settings from one common source
    // the empty constructor is needed for serialization
    public class BoiStats implements Walkable { //this doesn't have to implement Walkable, but it enables automatic validation

        public BoiStats() {
            this(20.0,5.0,0.3);
        }

        public BoiStats(double hp, double dmg, double spd) {
            this.health = hp;
            this.damage = dmg;
            this.speed = spd;
        }

        public double health;
        public double damage;
        public double speed;
    }

    //settings built from your generic boi stats object

    public ValidatedAny<BoiStats> bigBoi = new ValidatedAny(new BoiStats(40.0,8.0,0.15));

    public ValidatedAny<BoiStats> littleBoi = new ValidatedAny(new BoiStats(10.0,1.0,0.4));

    public ValidatedAny<BoiStats> regularBoi = new ValidatedAny(new BoiStats());

    // you don't need to use ValidatedAny! FzzyConfig knows to wrap objects with one internally if they implement Walkable
    public BoiStats plainBoi = new BoiStats();
}
```