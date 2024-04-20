Creating a brand new config system based on Fzzy Config? Lets get started! This guide will walk through the basic steps needed to get a powerful, expressive config up and running.

## Steps
1. Development of Config layout
2. Config class(es) creation
3. Config Registration
4. Polish
5. Integration into the Mod

## 1. Development of a Config Layout
Before you get into the nitty gritty of your Config implementation, determine a layout first. This layout will play a critical role in how the configs are laid out visually, the user experience of navigating your settings, and how you interact with the config internally.
* _This step is so important to all future use of the config that I hesitate to say that there is a "quick and dirty" way to do it. Nevertheless, some mods only have need of a very simplistic config, so little thought needs to go into it._

[[Laying out Configs]]

## 2. Config Creation
With your layout in mind, create some config classes and fill them with the settings you need. Configs extend the base class `config`.
1. Extend [`Config`](https://fzzyhmstrs.github.io/fconfig/-fzzy%20-config/me.fzzyhmstrs.fzzy_config.config/-config/index), provide an Identifier, and any custom folder(s) as needed.
2. Fill in your empty class with settings. Settings have the following considerations:
    1. fields/properties need to be **non-final**, **non-static**, and **public**
    2. check out [[Validation]] for more powerful setting configuration and choice-restriction options.

``` kotlin
// kotlin
internal class MyConfig: Config(Identifier(MOD_ID,"my_config")) {

    var bareDouble = 5.0 // A double without validation. It will still have basic type-validation backing it internally.

    var booleanThing = false // most primitive types and a wide array of other types are supported by background validation. See Validation for details.

    var validatedDouble = ValidatedDouble(5.0, 10.0, 0.0) //this field has defined validation, error correction, and will restrict user inputs to doubles between 0 and 10.

    var mySection = MySection() // a section of the config with its own validated fields and other sections as applicable. This will appear in-game as a separate screen "layer" with a breadcrumb leading back to the parent screen.

    internal class MySection: ConfigSection(){ // a Config Section. Self-serializable. Of course it doesn't have to be defined inside of it's parent class, but it may be convenient

        var sectionBoolean = ValidatedBoolean(true) //booleans can have defined validation, but it's not really necessary

        var sectionMap = ValidatedIdentifierMap( //validation exists for common collections too, maps, lists, sets, and so on
            mapOf(), //empty default map
            ValidatedIdentifier.ofTag(Registries.ITEM.getId(Items.IRON_AXE),ItemTags.AXES), // the keys in this map can only be from the AXES tag
            ValidatedDouble(1.0,1.0,0.0) //map values are double restricted between 0.0 and 1.0
        )
    }
}
```

**NOTE: For Kotlin users, configs cannot be `object`, as they need to be instanced. You can have a separate Config object used internally throughout the mod that references a `val` instance of the config class implementation**

``` java
// java
public class MyConfig extends Config {

    public MyConfig(){
        super(new Identifier(MOD_ID,"my_config"));
    }

    public double bareDouble = 5.0; // A double without validation. It will still have basic type-validation backing it internally.

    public boolean booleanThing = false; // most primitive types and a wide array of other types are supported by background validation. See Validation for details.

    public ValidatedDouble validatedDouble = new ValidatedDouble(5.0, 10.0, 0.0); //this field has defined validation, error correction, and will restrict user inputs to doubles between 0 and 10.

    public MySection mySection = new MySection(); // a section of the config with its own validated fields and other sections as applicable. This will appear in-game as a separate screen "layer" with a breadcrumb leading back to the parent screen.

    public static class MySection extends ConfigSection { // a Config Section. Self-serializable. Of course it doesn't have to be defined inside of it's parent class, but it may be convenient
        public MySection(){
            super()
        }

        public ValidatedBoolean sectionBoolean = ValidatedBoolean(true); //booleans can have defined validation, but it's not really necessary

        public ValidatedIdentifierMap<Double> sectionMap = ValidatedIdentifierMap( //validation exists for common collections too, maps, lists, sets, and so on
            new LinkedHashMap(), //empty default map
            ValidatedIdentifier.ofTag(Registries.ITEM.getId(Items.IRON_AXE),ItemTags.AXES), // the keys in this map can only be from the AXES tag
            new ValidatedDouble(1.0,1.0,0.0) //map values are double restricted between 0.0 and 1.0
        );
    }
}
```

## 3. Config Registration
Configs are accessed via an `INSTANCE` pattern. Access in this manner, with the API calls for registration and loading described below, prevents "too-early" access to a config that hasn't been populated with live data.
1. [`registerAndLoadConfig`](https://fzzyhmstrs.github.io/fconfig/-fzzy%20-config/me.fzzyhmstrs.fzzy_config.api/-config-api/index.html#195300946%2FFunctions%2F769193423). The API call for registering and loading a config from file, as the name implies. It will also automatically create the file if none exists. Select your [`RegisterType`](https://fzzyhmstrs.github.io/fconfig/-fzzy%20-config/me.fzzyhmstrs.fzzy_config.api/-register-type/index) based on the user needs for the config settings
    1. `BOTH` - Default, will have a GUI client side, and will also auto-sync between servers and clients.
    2. `CLIENT` - Will only have GUI functionality, no syncing to/from servers.
    3. `SERVER` - No GUI, only auto-syncing between servers and clients (Not Recommended, the only way to edit these configs is directly the .toml).

## 4. Polish
Your basic config is complete! But the features are only just beginning. Read on to take your config to the next level! Or don't. Fzzy Config will work for you either way :).

#### Validation
Already mentioned in step 2, Fzzy Config comes with a powerful suite of validation tools. Among many other features, these tools:
* Validate inputs (surprising, I know)
* Correct improper inputs
* Provide input restrictions
* Suggest inputs to users
