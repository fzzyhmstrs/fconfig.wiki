Fzzy Config provides an extensive suite of Annotations for spicing up a config. All Fzzy Config annotations are documented over at the official documentation as well as explained here:

[Annotation Documentation](https://fzzyhmstrs.github.io/fconfig/-fzzy%20-config/me.fzzyhmstrs.fzzy_config.annotations/index.html)

Annotations in Fzzy Config are split into two broad categories; Toml Annotations for flavoring and commenting the .toml files themselves, and Config Annotations for adding functionality to the configs themselves in various ways. The Toml Annotations won't be covered here, you can read their documentation at the link above, and the original documentation at the [TomlKt Docs](https://peanuuutz.github.io/tomlkt/)

## Config Annotations
Augment the functionality of your configs with these annotations. The currently available list of annotations is:
* `@ClientModifiable` - Fields marked with this will be editable by clients regardless of permission level
* `@WithPerms` - Defines the permission level needed for clients to edit server settings marked with this
* `@NonSync` - Defines a field as client-only. Editable regardless of perms, and won't sync to/from servers
* `@Version` - Sets the version of a config class, used for version-managed updates
* `@RequiresRestart` - Fields marked with this will prompt a user restart after syncing
* `@ConvertFrom` - Specifies an old config file from a previous lib to scrape and convert into a Fzzy Config toml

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