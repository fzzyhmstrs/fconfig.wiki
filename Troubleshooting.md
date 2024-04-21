Common solutions to common problems are described here.

## Config not in ModMenu
ModMenu asks for its config screen on mod initialization. If your mod doesn't register your config until then, load order might mean your config hasn't had a chance to initialize before ModMenu has asked for config screens. To fix this, add your mod id (or the ids you used in the config identifiers) into the `custom` block of the `fabric.mod.json` inside an array called "fzzy_config"
```
"custom": {
  "fzzy_config": [
    "mod_id"
  ]
}
```