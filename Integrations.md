[<< Usage](Usage) | [[Home]]

There are two types of integrations.

* Plugins directly supported by ArchBlock
* Plugins that use ArchBlock's API

If you would like a plugin to be supported by ArchBlock, or have written a plugin that uses ArchBlock's API, please [raise a ticket](https://github.com/TheArchives/ArchBlock/issues) and I'll include it here.

### Plugins supported by ArchBlock

* [WorldEdit](http://dev.bukkit.org/bukkit-plugins/worldedit/)
    * WorldEdit cuboid selections are supported for the **/setowner** command
* [WorldGuard](http://dev.bukkit.org/bukkit-plugins/worldguard/)
    * Along with [WGCustomFlags](http://dev.bukkit.org/bukkit-plugins/worldguard-custom-flags/), this allows you to define WorldGuard regions where block protection is ignored
        * Simply set the `bypass-protection` flag to `true` on any region that should ignore ArchBlock's protections
        * If you want to disable protection for an entire world, simply set the `bypass-protection` flag in the `__global__` region for that world to `true`
* [WatchBlock Refired](http://dev.bukkit.org/bukkit-plugins/watchblock-refired/)
    * ArchBlock supports data migration from WatchBlock
        * We require the plugin to be loaded as the migration steps pull information directly from it

### Plugins that use ArchBlock's API

* [Painter](http://dev.bukkit.org/bukkit-plugins/painter/), a plugin that allows you to paint blocks by breaking them with other blocks
    * This plugin uses ArchBlock's API to determine whether a player has permission to paint a block or not

[<< Usage](Usage) | [[Home]]