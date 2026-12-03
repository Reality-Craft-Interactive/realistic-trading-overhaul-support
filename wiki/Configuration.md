# Configuration

RTO has two configuration files, both in the game's `config` folder. Trade changes are not
configuration: they are made with the [trade editor](Trade-Editor) and saved as a datapack.

| File | Where it matters | What it holds |
| --- | --- | --- |
| `realistictradingoverhaul-client.toml` | Each player's game | What the trading screen opens with (from 0.4.0) |
| `realistictradingoverhaul-local.toml` | The server; in single player, the player's own game | The trade editor's permission level |

## Trading screen settings

From 0.4.0 the trading screen remembers the tab, the filters and the view you last left it with,
and opens with them next time, for every trader, server and world. They are stored on your own
computer only, one set per game installation, and never sent to a server. The search text is not
remembered.

You can see, change and reset them in game: on the title screen choose **Mods**, select
**Realistic Trading Overhaul** and press **Config**, then open **Trading screen**. Press **Done** to
save. The trading screen uses the new values the next time it opens.

They live in `config/realistictradingoverhaul-client.toml`:

```toml
[tradingScreen]
	tab = "BUY"
	usesLeft = false
	affordable = false
	noDemand = false
	view = "GRID"
```

| Entry | In the Config screen | Values | Default | Meaning |
| --- | --- | --- | --- | --- |
| `tab` | Opening tab | `BUY`, `SELL` | `BUY` | The tab the trading screen opens on |
| `usesLeft` | Filter: uses left | `true`, `false` | `false` | Show only offers with uses left |
| `affordable` | Filter: affordable | `true`, `false` | `false` | Show only offers you can pay for one more unit of |
| `noDemand` | Filter: no demand | `true`, `false` | `false` | Show only offers whose price is not raised by demand |
| `view` | Offer view | `GRID`, `LIST` | `GRID` | Show the offers as a grid of cards or as a list |

The screen updates these values itself as you switch tabs, filters and views. A wrong value in the
file is replaced by its default when the game starts, with a warning in the log.

## Editor permission level

The local file holds one setting. It is not in the Config screen; change it in the file. On a
dedicated server, edit the server's file; in single player and on a LAN world you host, edit the
file in your own game's `config` folder.

```toml
# 2 gamemasters (default), 3 admins, 4 owners
permissionLevel = 2
```

- It sets the operator permission level needed for the [trade editor](Trade-Editor).
- Values outside 2 to 4 are moved to the nearest of them, with a warning in the log. Ordinary
  players can never use the editor.
- A change applies to editor requests at once, and to the `/rto editor` command after the next start
  or `/reload`.
