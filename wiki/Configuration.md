# Configuration

RTO has two configuration files, both in the game's `config` folder:

| File | Where it matters | What it holds |
| --- | --- | --- |
| `realistictradingoverhaul-client.toml` | Each player's game | What the trading screen opens with |
| `realistictradingoverhaul-local.toml` | The server (in single player, your own game) | Who can use the trade editor |

Trade changes are not configuration. They are made with the [trade editor](Trade-Editor) and saved
as a datapack.

## In-game settings

Open **Mods**, pick **Realistic Trading Overhaul** and press **Config**. The screen shows the
trading screen settings below, and each one can be changed or reset to its default there. The
editor permission level is not on this screen; change it in the file.

## Trading screen settings

`config/realistictradingoverhaul-client.toml`, one file for the whole game installation, shared by
every account and used with every trader, world and server. The trading screen saves these values
itself whenever you change them on the screen, so you rarely need to edit them. Nothing in this
file is sent to the server, and the search text is never saved.

```toml
[tradingScreen]
tab = "BUY"
usesLeft = false
affordable = false
noDemand = false
view = "GRID"
```

| Entry | In-game name | Meaning | Values | Default |
| --- | --- | --- | --- | --- |
| `tab` | Opening tab | The tab the trading screen opens on | `BUY`, `SELL` | `BUY` |
| `usesLeft` | Filter: uses left | Show only offers that have uses left | `true`, `false` | `false` |
| `affordable` | Filter: affordable | Show only offers you can pay for one more unit of, counting what is already in the cart | `true`, `false` | `false` |
| `noDemand` | Filter: no demand | Show only offers whose price is not raised by demand | `true`, `false` | `false` |
| `view` | Offer view | Show the offers as a grid of cards or as a list | `GRID`, `LIST` | `GRID` |

A value that cannot be read is put back to its default when the game starts, with a warning in the
log.

## Editor permission level

`config/realistictradingoverhaul-local.toml` on the server (in single player, in your own game's
`config` folder):

```toml
# 2 gamemasters (default), 3 admins, 4 owners
permissionLevel = 2
```

| Entry | Meaning | Values | Default |
| --- | --- | --- | --- |
| `permissionLevel` | The operator permission level needed for the [trade editor](Trade-Editor) | `2` gamemasters, `3` admins, `4` owners | `2` |

- Values outside 2 to 4 are moved to the nearest of them, with a warning in the log. Ordinary
  players can never use the editor.
- A change applies to editor requests at once, and to the `/rto editor` command after the next start
  or `/reload`.
- This setting is never shown in game.
