# ⚠️ please keep in mind
The 'Auto Updater' does NOT perform updates on its own. It does not listen to any connections or changes in the file system. It has to get triggered via the `/update` command, either in the server console or by a player with the `update` permission.

# Requirements
- standardized plugin names of the new versions ([jump](#file-naming-convention))
- standardized plugin version format ([jump](#version-format))
- standardized storing of new versions of the plugin([jump](#where-to-put-new-versions))

# File Naming Convention
`int x, y, z` are placeholders for major, minor and patch. The name should be `tumine-x.y.z.jar`. `tumine` can actually be changed to something else, which cannot contain `-`.


# Version Format
The only difference to [semver](https://semver.org): 

Additional flags are not supported, maybe in the future. Feel free to change that, versioning and comparison of those is handled in `ga.tumgaming.tumine.autoupdater.Version`.

So only use `MAJOR.MINOR.PATCH` for now.

# Where to put new versions
In the data folder of the TUMine plugin, basically:

```
- test-server
  - server.jar
  - plugins
    - TUMine.jar
    - TUMine
      - tumine-1.2.3.jar
```
