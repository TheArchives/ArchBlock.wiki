Quick links: [[Home]] | [[Configuration >>|Configuration]]

Right now, ArchBlock requires a few other plugins to work correctly. If there is a demand for it, I will make these dependencies optional, but for now they are all required.

* [WorldEdit](http://dev.bukkit.org/bukkit-plugins/worldedit/) 6.x or later
* [WorldGuard](http://dev.bukkit.org/bukkit-plugins/worldguard/) 6.x or later
* [WGCustomFlags](http://dev.bukkit.org/bukkit-plugins/worldguard-custom-flags/) - You'll need the [latest dev build](http://ci.mewin.de/job/WGCustomFlags/)

There is, additionally, one optional dependency.

* [WatchBlock Refired](http://dev.bukkit.org/bukkit-plugins/watchblock-refired/) - This is only needed if you want to import your data from WatchBlock

Once you have installed all the dependencies you need, please do the following.

1. **Stop your server.** No, really, stop it.
2. Install the latest ArchBlock release.
3. Start your server, and **stop it again**. Don't leave it running, and [don't try to use /reload](https://bukkit.org/threads/petition-to-remove-the-reload-command.43212/).
4. Fill out the [[Configuration|configuration]].
5. Finally, start your server again.
    * If you're doing a WatchBlock migration, you will want to remove the WatchBlock plugin when it's finished. Don't forget to also disable migration in your ArchBlock configuration!

Quick links: [[Home]] | [[Configuration >>|Configuration]]