# Player Town Permissions

The defaults for citizens can be found by simply looking at `/t` in the `Perm:` section. To change these, you have a few commands to deviate from the defaults:

   `/town set perm`

This base command will display all the defaults you need for your basic citizens. It gives 4 options for Levels: 

   `resident, nation, ally, outsider.`

1. Resident: A basic town member with no extra ranks or permissions.
2. Nation: Residents in your nation (including any towns in your nation that are not in your town!).
3. Ally: Your allies (`/n ally`).
4. Outsiders: Anyone not in your town or in the above mentioned groups.

**Here's what you can customize,** it will give you 4 more options for Type:

   `build, destroy, switch, itemuse.`

1. Build: Allowed to build.
2. Destroy: Allowed to destroy.
3. Switch: Allowed to use switches (buttons, switches, pressure plates, chests, etc).
4. Itemuse: allowed to use items (bonemeal, enderpearls, lighters, etc).

_**Example:**_ If I wanted to remove all permissions for outsiders, and only grant build permissions for residents:

   `/town perm set outsider off` (will turn all perms off for outsider)
   
   `/town perm set resident off` (will turn all perms off for resident)
  
   `/town perm set resident build on` (turns on only the build perm for residents only)

With this system, you can gift your citizens any rights you desire to give them. For example, only giving residents switch and itemuse permissions doesn't allow them to break or build, but does allow them use chests or work in a factory with switches or furnaces. 

**With this explained, you can now start issuing out personal plots for residents that don't have build perms.** 

For example, if you'd only like residents to build on their own land, you'd give them/sell them a specific plot of land that will only be theirs, protecting the town from unruly citizens while giving everyone a place to build. Plots are explained below.


# Plots

Land is sold by Mayors to Residents that are a part of their town, we do this with plots. Plots are managed on a chunk system. By pressing `F3+G` on your keyboard, Minecraft will display chunk separation, allowing you to see which chunk you're standing in.

To set the price for plots, be a mayor or assistant and do `/town set plotprice {$}`. If the {$} is not set, it will default to $0. 

To sell a plot, be a mayor or assistant, stand in the plot you'd like to sell and do `/plot forsale {optional cost}`. The resident is now able to claim or buy the plot by using `/plot claim.`

## Plot Types

Plots can be set to a certain type using `/plot set [type]`.

Certain plot types can only be set by mayors and assistants:
* Arena: PVP is on all the time in arena plots as well as friendly-fire damage. Town health regen is also disabled in arena plots.
* Embassy: An embassy plot can be bought by any player, whether they are in a town or not. Can also be taxed with `/town set embassytax {$$}`.
* Jail: Sets a jail.
* Bank: Sets where the town bank is (no real use yet).

**These types can be used by any resident that owns the plot:**
* Shop: Designates the plot to a shop. Can be taxed by assistants or mayors by using `/town set shoptax {$$}`. You might want to limit residents from selling things unless they're doing it in a shop plot, so you may collect taxes. This is totally optional, though.
* Inn: Allows anyone to use a bed to set their '/res spawn' and spawn on death. The Inn plot will still deny a player who is in a nation declared as an enemy by your nation.
* Farm: A Farm plot players to only build/destroy farm blocks (LONG_GRASS, DOUBLE_PLANT, YELLOW_FLOWER, RED_ROSE, PUMPKIN_STEM, MELON_STEM, BEETROOT_BLOCK, CARROT, POTATO, CROPS, MELON_BLOCK, PUMPKIN). Farm plots also allow player to kill animals in the plot.

_Note: Permissions for farm plot breakage can be set with `/plot perm` for mayors and assistants._

[Here's some more documentation](https://github.com/TownyAdvanced/Towny/wiki/How-Towny-Works#plot-types) on what types of plots you and your assistant can set for your town members.