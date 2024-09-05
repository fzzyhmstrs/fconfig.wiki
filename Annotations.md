Fzzy Config provides an extensive suite of Annotations for spicing up a config. All Fzzy Config annotations are documented over at the official documentation as well as explained here:

[Annotation Documentation](https://fzzyhmstrs.github.io/fconfig/-fzzy%20-config/me.fzzyhmstrs.fzzy_config.annotations/index.html)

Annotations in Fzzy Config are split into two broad categories; Toml Annotations for flavoring and commenting the .toml files themselves, and Config Annotations for adding functionality to the configs themselves in various ways. The Toml Annotations won't be covered here, you can read their documentation at the link above, and the original documentation at the [TomlKt Docs](https://peanuuutz.github.io/tomlkt/)

## Config Annotations
Augment the functionality of your configs with these annotations. The currently available list of annotations is:
* `@ClientModifiable` - Fields marked with this will be editable by clients regardless of permission level
* `@WithPerms` - Defines the permission level needed for clients to edit server settings marked with this
* `@NonSync` - Defines a field as client-only. Editable regardless of perms, and won't sync to/from servers
* `@Version` - Sets the version of a config class, used for version-managed updates
* `@RequiresRestart` - (Deprecated as of 0.4.0) Fields or classes marked with this will prompt a user restart after syncing
* `@RequiresAction` - (As of 0.4.0) This will note that the user will need to take a particular action if they change the affected setting. Applies to fields and classes.
* `@ConvertFrom` - Specifies an old config file from a previous lib to scrape and convert into a Fzzy Config toml
* `@IgnoreVisibility` - Classes marked with this annotation can have fields/properties with lower visibility than public

## ClientModifiable
`@ClientModifiable` is for use on **synced** settings. It marks that any user, regardless of permission or operator status, can edit the setting and push updates to the server and other clients. **Use this annotation with caution!**
``` kotlin
// kotlin
@ClientModifiable
var myUnImportantSetting = false
```
``` java
// java
@ClientModifiable
public boolean myUnImportantSetting = false
```

## WithPerms
`@WithPerms` sets a special permission requirement for a setting. All configs have a overall required permission level, this individually modifies the perms of one setting. The overall perms can also be changed for a config. By default they are permission level 2 (gamemaster).
``` kotlin
// kotlin
// changing the permission levels of an entire config
class MyConfig: Config(Identifier("my_id")){
    ...
    override fun defaultPermLevel(): Int{
        return 4 // default is 2, this sets the default perm level to 4 (owner)
    }

    @WithPerms(2) // this field is ok to be perm level 2 still, specially set it
    var mySpecialField = 2
    ...
}
```
``` java
// java
// changing the permission levels of an entire config
public class MyConfig extends Config{
    //constructor goes here
    ...
    @Override
    public int defaultPermLevel() {
        return 4; // default is 2, this sets the default perm level to 4 (owner)
    }

    @WithPerms(opLevel = 2) // this field is ok to be perm level 2 still, specially set it
    public int mySpecialField = 2;
    ...
}
```

## NonSync
`@NonSync` excludes a field from server-client synchronization, and by extension removes and permission requirements (as the setting can't affect the server anyways). This is primarily useful for client-only settings. Before using this annotation, consider if you can have an entire client-sided config separate from any synced configs. See [New Configs - Config Registration](https://github.com/fzzyhmstrs/fconfig/wiki/New-Configs#3-config-registration) for details.
``` kotlin
// java
@NonSync
var myNonSyncedField = 5
```
``` java
// java
@NonSync
public int myNonSyncedField = 5
```

## Version
`@Version` marks a config class with a version integer. This can be used for simple record-keeping, of course, or used to handle potentially breaking updates in a meaningful manner. The version is marked at the top of the .toml file (0 by default) and the serialized version is compared against an annotated version integer, if any. If a mismatch is detected, the configs `update()` method is called for mismatch handling.
``` kotlin
// kotlin
@Version(1)
class MyConfig: Config(Identifier("my_id")){
    ...
    override fun update(deserializedVersion: Int){
        if (deserializedVersion < 1) {
            //do stuff to fix potential issues.
        }
    }
    ...
}
```
``` java
// java
@Version(version = 1)
public class MyConfig extends Config{
    //constructor goes here
    ...
    @Override
    public void update(int deserializedVersion){
        if (deserializedVersion < 1) {
            //do stuff to fix potential issues.
        }
    }
    ...
}
```

## ~~RequiresRestart~~
Deprecated as of 0.4.0. Use `@RequiresAction` instead (see below)

`@RequiresRestart` indicates that a marked field (or every field within a marked class) will need the client and/or server restarted in order for changes to take effect. If the user makes a change that requires a restart, they will be prompted in the chat menu, and a server log message will be printed. If a client joins to a server and the client finds that there are `@RequiresRestart` fields that don't match to the servers incoming config synchronization, they will be disconnected and prompted to either restart or go back to the main menu.
``` kotlin
// kotlin
@RequiresRestart
var myItemDurability = 250 // something like item durability would require a restart, as durabilities are immutable once an item is instantiated.
```
``` java
// java
@RequiresRestart
public int myItemDurability = 250; // something like item durability would require a restart, as durabilities are immutable once an item is instantiated.
```
The screen show to clients if they joined with un-synced configs with differences that require a restart. Configs have been synced by this time, so when they restart and rejoin, the screen will not appear again.

![image](https://github.com/fzzyhmstrs/fconfig/assets/72876796/e3c43b81-b78b-440a-bb88-a682a19d27ea)

## RequiresAction
`@RequiresAction` indicates that the user will need to take a certain action if a marked field (or any field in a marked class) is changed, in order for the change to take full effect. The actions available are prioritized based on their Enum ordinal, so you can annotate a class with a certain action, but upgrade particular settings with a separate annotation of higher priority.

The available actions, from highest to lowest priority
1. `RESTART`: Same action as `@RequiresRestart`. Will prompt the user after a change that a restart is needed, and will stop clients joining a server with a RESTART change, prompting that they restart their client after the sync to apply the changes.
2. `RELOG`: Prompts the user that they need to disconnect and reconnect to their current world or server for changes to take effect.
3. `RELOAD_BOTH`: Prompts the user that both datapacks and assets need to be reloaded.
4. `RELOAD_DATA`: Prompts the user that datapacks need to be reloaded.
5. `RELOAD_RESOURCES`: Prompts the user that resource packs need to be reloaded.

``` kotlin
// kotlin
@RequiresAction(Action.RESTART)
var myItemDurability = 250 // something like item durability would require a restart, as durabilities are immutable once an item is instantiated.
```
``` java
// java
@RequiresRestart
public int myItemDurability = 250; // something like item durability would require a restart, as durabilities are immutable once an item is instantiated.
```
The screen show to clients if they joined with un-synced configs with differences that require a restart. Configs have been synced by this time, so when they restart and rejoin, the screen will not appear again.

## ConvertFrom
`@ConvertFrom` provides the deserializer with the path and file name to a pre-existing config file from an old config library. The deserializer will do its best to scrape still-relevant data from the old file, and then discard it.

Supported file types:
* `.toml`
* `.json`
* `.json5`
* `.jsonc`

The below examples will read an old file `./minecraft/config/example/config.json` and attempt to scrape as much relevant data from it as possible by converting it to TOML first and then using that converted file as input to the deserializer.
``` kotlin
// kotlin
@ConvertFrom("config.json","example")
class ConfigImpl: Config(Identifier("example","config")) {
    //config stuff go here
}
```
``` java
// java
@ConvertFrom(fileName = "config.json", folder = "example")
public class ConfigImpl extends Config {
    public ConfigImpl {
        super(new Identifier("example","config"));
    }
    //config stuff go here
}
```

## IgnoreVisibility
`@IgnoreVisiblity` tells the serializer that it should not ignore non-public fields. It will attempt to access widen private, protected, etc. fields and properties while performing de/serialization. This is useful if you want to make a config in a typical Java style, with private fields that have getters and setters as needed.

NOTE: this can also be used on a `ConfigSection`, or a class wrapped by a `ValidatedAny`, to enable the class type to be less-than-public.
``` kotlin
// kotlin
@IgnoreVisibility
class ConfigImpl: Config(Identifier("example","config")) {
    
    private val myPrivateProperty = 0

    @IgnoreVisibility
    private class SecretBit {...}

    // this ValidatedAny will work, thanks to the IgnoreVisibility on the SecretBit class. Otherwise the class would have to be public.
    // note that the IgnoreVisiblity of the SecretBit is not responsible for the mySecretBit visibiltity; that is handled by the ConfigImpl annotation
    private val mySecretBit = ValidatedAny(SecretBit())
}
```
``` java
// java
@IgnoreVisibility
public class ConfigImpl extends Config {
    public ConfigImpl {
        super(new Identifier("example","config"));
    }

    private int myPrivateField = 0;

    @IgnoreVisibility
    private static class SecretBit {...}

    // this ValidatedAny will work, thanks to the IgnoreVisibility on the SecretBit class. Otherwise the class would have to be public.
    // note that the IgnoreVisiblity of the SecretBit is not responsible for the mySecretBit visibiltity; that is handled by the ConfigImpl annotation
    private ValidatedAny<SecretBit> mySecretBit = new ValidatedAny(new SecretBit());
}
```