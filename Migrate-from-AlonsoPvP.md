## Why AlonsoFFA over AlonsoPvP?
### 💡 More information about this can be found on: [AlonsoPvP vs AlonsoFFA](https://github.com/AlonsoAliaga/AlonsoFFA/wiki/AlonsoPvP-vs-AlonsoFFA).

## Migrating from AlonsoPvP
AlonsoPvP and AlonsoFFA have some kind of compatibility, however some changes are necessary.

In order to migrate from AlonsoPvP to AlonsoFFA without issues follow the next\
steps without skipping any step.

> ⚠️ **Reminder: Keep the server off when following this guide.**

## 1️⃣ Backup AlonsoPvP folder
Just in case something goes wrong, make a backup of your current AlonsoPvP folder.\
It's located in `/plugins/AlonsoPvP/`, just make a copy of the whole folder.
## 2️⃣ Rename one to AlonsoFFA
Rename the original or the copy folder to `AlonsoFFA`
## 3️⃣ Using [AlonsoLeaderboards](https://alonsoaliaga.com/AlonsoLeaderboards)?
Our plugin AlonsoLeaderboards is compatible with AlonsoFFA too, however, some changes\
must be done in order to recognize the new leaderboards provided by the new plugin.

Open `/plugins/AlonsoLeaderboards/` folder and do the following:
+ If a file starts like `apvp-xyz`, rename it to `affa-xyz`
+ Search inside those files too and rename them too.
+ **💡 There shoudn't be files as AlonsoPvP/AlonsoFFA have native support.**

Open `plugin/AlonsoLeaderboards/customize/` folder if exists:
+ If a file starts like `apvp-xyz`, rename it to `affa-xyz`
+ Search inside those files too and rename them too.

> ⚠️ **If it is `alonsopvp-xyz`, rename it to `alonsoffa-xyz`.**
## 4️⃣ Open config.yml
It's not necessary to update config.yml content but it's highly recommended,\
so your players and you, don't get confused by `AlonsoPvP` and `alonsopvp` in game.

Some changes that are suggested are:
+ In `Messages` section replace `alonsopvp` with `alonsopvp` in help commands.
+ Some messages have usage like `/alonsopvp`, replace them with `/alonsoffa`.
+ In `Permissions` section replace `alonsopvp` for each permission.
+ In `Scoreboard` section, replace the titles from `AlonsoPvP` to `AlonsoFFA`.
+ In `Stats` section, replace placeholders `%alonsopvp_xyz%` for `%alonsoffa_kills%`.
+ In `Updates` section, replace `[AlonsoPvP]` for `[AlonsoFFA]`. (Optional)
+ **This step is optional, if you do, you'll LOSE DATA from previous plugin.**
  + Updating `Database` section is OPTIONAL, you can keep it as it is.
  + You can keep the table/database/file the same name.
  + Changing them from `alonsopvp` to `alonsoffa` will lead to data loss.

> ⚠️ **If you update Permissions, you need to add them back to players/groups.**
## 5️⃣ Delete AlonsoPvP.jar
You can safely delete AlonsoPvP jar file from `/plugins/` folder.
## 6️⃣ Install AlonsoFFA.jar
Download [AlonsoFFA](https://alonsoaliaga.com/AlonsoFFA) and copy it to `/plugins/` folder.
## 7️⃣ Start the server.
If you followed the all steps above, plugin should load correctly.\
It will create missing files and add new options to existing configurations.
## 8️⃣ Configure new options.
Yes, the new plugin comes with many new configurations!\
Turn off the server (recommended) and edit the new options.

There are new options, many new messages and new files to be configured.
> 💡 **Check the [comparison chart](https://github.com/AlonsoAliaga/AlonsoFFA/wiki/AlonsoPvP-vs-AlonsoFFA) to give you and idea of the changes.**
## 9️⃣ Start the server and enjoy! 🎉

### ⚔️ Thanks for reading our guide! Don't forget to check our [other projects](https://alonsoaliaga.com/projects)!