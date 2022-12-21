# Plugin Info
Main Page for Plugin Information.

Last Updated: 12/20/22

## Permissions
Plugin Permission Information, for use in commands and other features.

<details>
  <summary>Click to Expand</summary>

### Default Permissions
Permissions enabled to all command executors (i.e. players, console) by default.

`starcosmetics.user.settings`: Permission used in the command `/starsettings` and its aliases.
`starcosmetics.user.cosmetics`: Permission used in various cosmetic-related commands, such as `/starcosmetics` and its aliases.

### Administrator Permissions
Permissions given to server operators by default.

`starcosmetics.admin.reloadconfig`: Permission used in the command `/starreload` and its aliases.
`starcosmetics.admin.bypasscheck`: Permission used to bypass cosmetic requirements in any that require them.

</details>

## Commands
Command Information.

<details>
   <summary>Click to Expand</summary>

`(P)`: Player-Only (Must be executed by a Player).

`(S)`: Server-Only (Must be executed by the console).

### User Commands
Most user commands have their permission as `starcosmetics.user.*` or have no permission at all.

### `/starhelp`

**Permission**: _None_
**Aliases**: `/shelp`

Main Help Command for StarCosmetics.
Prints all commands that **sender** has access to, along with their usages and descriptions.
Will add command permissions if the sender has operator access.

### `/starsettings (P)`

**Permission**: `starcosmetics.user.settings`

**Aliases**: `/ssettings`, `/settings`, `ss`

Manage Own Player Settings.

### `/starabout (P)`

**Permission**: _None_

**Aliases**: `/sabout`, `/sa`, `/stara`

Displays information about the StarCosmetics plugin, including statistics, links to donations, source code, social media, and other platforms.

### `/starcosmetics (P)`

**Permission**: `starcosmetics.user.cosmetics`

**Aliases**: `/scosmetics`, `/sc`, `/cosmetics`, `/cs`

Opens the cosmetic menu, navigation through the primary function of the plugin.

#### Arguments
`/starcosmetics [structure|structures] [<structure>]` - Opens the Structure Menu, or spawns a structure inputted in argument 2.

`/starcosmetics [sounds|customsounds] [add]` - Opens the Custom Sound Event Menu, or can open the adding menu through the command.

`/starcosmetics [pet|pets] [remove]` - Opens the Pets menu, or removes an active pet.

`/starcosmetics [shapes|particleshapes|particles]` - Opens the custom particle shapes menu.

`/starcosmetics [trails]` - Opens the custom projectile, ground, and sound trails menu.

### `/starpets (P)`

**Permission**: `starcosmetics.user.cosmetics`

**Aliases**: `/starp`, `/sp`, `/pets`, `/spets`

Opens the StarCosmetics pets menu, and manages pets.

#### Arguments
`/starpets remove` - Removes an active pet.

### `/starstructures (P)`

**Permission**: `starcosmetics.user.cosmetics`

**Aliases**: `/sstructures`, `/sstr`

Opens the StarCosmetics structure menu, or spawns in a loaded structure.

#### Arguments

`/starstructures [<structure>]` - Spawns in a loaded structure as you would normally via the GUI, inputting the name.

### Admin Commands
Administrator commands to manage plugin data & other sensitive areas.

### `/starreload`
**Permission**: `starcosmetics.admin.reloadconfig`

**Aliases**: `/sreload`, `/sr`

Reloads Plugin Configuration files, such as the main `config.yml` file and player configuration files.
**This does not reload the JAR, a server reload/restart is required to update JAR information.**

</details>