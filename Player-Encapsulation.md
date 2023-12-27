One of the main purposes of an API is to provide easy and accessible utility classes to developers so they do not need to interact with the base code of whatever the API is for. LC API does this by wrapping commonly used behaviours and classes and provides useful properties and methods to the developer, and it handles the networking of the required properties for you so you don't need to write any networking yourself.

# Static getters
The `Player` class provides 2 main useful static getters:
- `Player.LocalPlayer` to get the local player and
- `Player.HostPlayer` to get the host player.

However, you can use `Player.ActiveList` to get the list of all active (dead or alive) players, or `Player.List` to get all players, even ones that no one will control.

# Properties

## Get only
Some properties just exist to provide helpful information without having to go into the player controller, these properties cannot be set:

| Property | Type | Description |
| --- | --- | --- |
| `ClientId` | `ulong` | The player's network client id. |
| `SteamId` | `ulong` | The player's steam id. |
| `IsHost` | `bool` | Whether or not the player is the host. |
| `IsLocalPlayer` | `bool` | Whether or not the player is the local player. |
| `IsActive` | `bool` | Whether or not the player has a connected player, dead or alive. |
| `IsControlled` | `bool` | Whether or not the player is alive and being actively controlled. |
| `IsDead` | `bool` | Whether or not the player is dead **AND** has a player that would be controlling it otherwise |

-- WIP!