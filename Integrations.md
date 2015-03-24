[<< Usage](Usage) | [[Home]]

There are two types of integrations.

* Plugins directly supported by ArchBlock
* Plugins that use ArchBlock's API

### Plugins supported by ArchBlock

* WorldEdit
    * WorldEdit cuboid selections are supported for the */setowner command*
* WorldGuard
    * Along with WGCustomFlags, this allows you to define WorldGuard regions where block protection is ignored
        * Simply set the `bypass-protection` flag to `true` on any region that should ignore ArchBlock's protections
* WatchBlock Refired
    * ArchBlock supports data migration from WatchBlock
        * We require the plugin to be loaded as the migration steps pull information directly from it

### Plugins that use ArchBlock's API

* [Painter](http://dev.bukkit.org/bukkit-plugins/painter/), a plugin that allows you to paint blocks by breaking them with other blocks
    * This plugin uses ArchBlock's API to determine whether a player has permission to paint a block or not

[<< Usage](Usage) | [[Home]]