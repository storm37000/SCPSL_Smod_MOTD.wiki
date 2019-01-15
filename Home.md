Welcome to the SCPSL_Smod_MOTD wiki!

### List of variables for `motd_messages`
| Variable |
|-----------------|
| $ServerName |
| $PlayerListTitle |
| $curPlayerCount |
| $roundDurSec |
| $roundDurSec |
#### You can also get any config value from the vanilla game or smod!  The format is `$<type>[config_name]`  See below list to see what you can replace `<type>` with.
##### Lists and dictionaries not supported yet but may in the future!
| Type |
|-----------------|
| `S`  String |
| `I`  Integer |
| `F`  Float (numbers with decimals) |
| `B`  Boolean (true or false) |
#### for example `$I[max_players]` will get the set max player count for your server!

### Config
Config Option | Value Type | Default Value | Description
-- | :--: | :--: | --
**`motd_messages`** | Dictionary | `Welcome to $PlayerListTitle !:5` | Format is message:seconds (time to show message on screen).  See above list for variables. supports the same format tags as server name.
**`motd_printplugins`** | Boolean | true | Enable printing a list of all enabled plugins after the above message(s)
**`motd_ignoredplugins`** | String List | empty | What plugins to hide from users. This goes by plugin attributes name.
**`motd_printpluginsformat`** | String | `<size=25%><color='yellow'>$name</color> $version by $author - '$description'</size>` | Allows you to customize format (color,size,order,ect) of the plugin list, supports the same format tags as server name.