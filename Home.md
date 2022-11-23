<br />
<p align="center">
  <h3 align="center">Gaming Table Player - Gaming Table module for FoundryVTT</h3>
  <p align="center">
    A module for FoundryVTT to allow for control of a utility-player logged in via a gaming table.
  </p>
</p>

# Gaming Table Player
The main purpose of this module is to aid GMs that are running their sessions on a gaming table. In order for the module to work properly, a new utility player must be created and configured in the module's settings. This utility player should be configured to have Owner permissions of all the PCs.

How the utility player's session is displayed on the gaming table is up to the GM. The main point is that the GM does not have to _directly_ interact with this browser window, but instead can pan the utility player's view of the active scene remotely from the actual GM session using a hotkey.

Based on the size of the gaming table, the Pan Scale setting value should be set to create a 1-inch grid when the map is panned. Because this scale value is dependent on the size of the gaming table screen as well as pixel density of the display, GMs should adjust the scale until they get a 1-inch grid on their gaming table.

# Module Settings
## Gaming Table's Player Name
This is simply a text field that should be filled with the utility player's name

## Pan Scale

## Pan Duration

## Keymap

## Select Tokens

## Refresh Duration



Forces a designated user's view to focus on a specific point, with a configurable zoom scale.

Press 'T' (or configurable hotkey) on the canvas and the designated user will be panned and zoomed to where your mouse is located.

Also, the designated user will always select all tokens on the board for which it has "owner" permission. This allows the gaming table to always show the combined vision for the player-characters. During combat, this behavior is changed to only show the vision for the player character who has the current turn. If it is the turn of a character not owned by the designated user, then the behavior goes back to showing the combined vision for all the player characters.

Can change the speed of the transition in settings.

# License

Gaming Table Player is a module for Foundry VTT by Skepickle and is licensed under a [Creative Commons Attribution 4.0 International License](http://creativecommons.org/licenses/by/4.0/).

This work is licensed under Foundry Virtual Tabletop [EULA - Limited License Agreement for module development from May 29, 2020](https://foundryvtt.com/article/license/).

[foundry-shield]: https://img.shields.io/badge/Foundry-v10-informational
[foundry-url]: https://foundryvtt.com/
[forks-shield]: https://img.shields.io/github/forks/skepickle/foundryvtt-gaming-table-player.svg?style=flat-square
[forks-url]: https://github.com/skepickle/foundryvtt-gaming-table-player/network/members
[stars-shield]: https://img.shields.io/github/stars/skepickle/foundryvtt-gaming-table-player.svg?style=flat-square
[stars-url]: https://github.com/skepickle/foundryvtt-gaming-table-player/stargazers
[issues-shield]: https://img.shields.io/github/issues/skepickle/foundryvtt-gaming-table-player.svg?style=flat-square
[issues-url]: https://github.com/skepickle/foundryvtt-gaming-table-player/issues
