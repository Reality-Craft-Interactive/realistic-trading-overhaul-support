# Realistic Trading Overhaul

![Realistic Trading Overhaul emblem](assets/realistictradingoverhaul.png)

**Trade with villagers the easy way:** put everything you want in a cart, see what it costs, and
trade it all with one click. Admins get a trade editor to change what villagers offer, right in the
game.

Realistic Trading Overhaul is a mod for NeoForge and Fabric (Quilt runs the Fabric build) by Reality
Craft Interactive. Download it from [CurseForge](https://www.curseforge.com/minecraft/mc-mods/realistic-trading-overhaul) or [Modrinth](https://modrinth.com/mod/kLwCf21s). On
Fabric and Quilt it also needs Fabric API and Forge Config API Port. This
repository is where you get help, report problems and read the
[wiki](https://github.com/Reality-Craft-Interactive/realistic-trading-overhaul-support/wiki).

![The trading screen with a farmer: bread, pumpkin pie, apples and cookies to buy, with search, filter and view buttons above them, a cart that sells wheat and buys bread and apples, the farmer on the right and your inventory below](assets/trading-screen.png)

## Features

- **Shopping cart.** Add as many trades as you want and trade them all with one click.
- **Buy and Sell tabs.** One tab shows what the villager sells, the other what the villager buys from you.
- **Sell and buy in one go.** What you sell pays for what you buy. The cart shows what you give, what you get and how many emeralds you end up with.
- **Search and filter.** Type an item name, or hide offers that are sold out or that you can't afford. Show the offers as cards or as a compact list.
- **Meet the trader.** See who you are trading with, their job and level, and a bar that shows how close they are to the next level. The bar also shows how far your cart will take them.
- **Works with the keyboard and the Narrator.**
- **Villagers and wandering traders.** The screen opens for both, wherever the normal trading screen would open.
- **NeoForge, Fabric and Quilt.** One file for NeoForge, and one file that works on both Fabric and Quilt.
- **Trade editor for server admins.** Change what villagers and wandering traders offer, right in the game, special trades included: enchanted books and gear, potions, suspicious stew, explorer maps and dyed items.

Everything else stays like normal Minecraft. Prices, villager levels, your statistics and your
advancements all work just as if you had made every trade by hand.

## How to trade

Right-click a villager, pick the **Buy** or **Sell** tab, click offers to put them in the cart, and
press **Confirm**. Nothing is traded until you do. The
[Cart Trading guide](https://github.com/Reality-Craft-Interactive/realistic-trading-overhaul-support/wiki/Cart-Trading)
has every click and shortcut.

![The Sell tab: wheat, potatoes, carrots, beetroots, pumpkins and melons the farmer buys, with wheat and carrots in the cart for 5 emeralds](assets/sell-tab.png)

![An offer's tooltip: you give 4 emeralds, 1 of them because of demand, you get 18 cookies, and the trader gains 10 XP per trade](assets/offer-tooltip.png)

## For server admins

Type `/rto editor` to open the trade editor. Pick a job and a level, then change what each trade
costs and gives, or add, copy and remove trades. Changes start working after a server restart. The
[Trade Editor guide](https://github.com/Reality-Craft-Interactive/realistic-trading-overhaul-support/wiki/Trade-Editor)
explains every field.

![The trade editor with the farmer's Novice trades](assets/editor-pools.png)

## Current release status

The recommended build is **0.6.0**, for Minecraft 26.3. RTO now runs on Fabric, and on Quilt with
the same Fabric file, as well as on NeoForge 26.3.0.84 or later. On Fabric and Quilt it also needs
Fabric API and Forge Config API Port. Worlds and edited trades from 0.5.0 carry over; on NeoForge,
update the server and every player together. Download it from
[CurseForge](https://www.curseforge.com/minecraft/mc-mods/realistic-trading-overhaul) or
[Modrinth](https://modrinth.com/mod/kLwCf21s). See the
[release history](wiki/Release-History.md) for every published file.

## Get help

- **Read the wiki first:**
  [Installation](https://github.com/Reality-Craft-Interactive/realistic-trading-overhaul-support/wiki/Installation),
  [Troubleshooting](https://github.com/Reality-Craft-Interactive/realistic-trading-overhaul-support/wiki/Troubleshooting),
  [FAQ and known issues](https://github.com/Reality-Craft-Interactive/realistic-trading-overhaul-support/wiki/FAQ-and-Known-Issues),
  [Supported versions](https://github.com/Reality-Craft-Interactive/realistic-trading-overhaul-support/wiki/Supported-Versions)
  and [Release history](https://github.com/Reality-Craft-Interactive/realistic-trading-overhaul-support/wiki/Release-History).
- **Found a bug or a crash?**
  [Open an issue](https://github.com/Reality-Craft-Interactive/realistic-trading-overhaul-support/issues/new/choose)
  and pick the form that fits.
- **A question or an idea?** Ask in
  [Discussions](https://github.com/Reality-Craft-Interactive/realistic-trading-overhaul-support/discussions).
- **How reports are handled:** see [SUPPORT.md](SUPPORT.md).
- **A security problem?** Report it through
  [private vulnerability reporting](https://github.com/Reality-Craft-Interactive/realistic-trading-overhaul-support/security/advisories/new),
  not a public issue. See [SECURITY.md](SECURITY.md).

## Distribution

> This repository does **not** contain the mod's source code or downloadable JARs. Development is
> private. Official binaries are distributed only through CurseForge and Modrinth.

Realistic Trading Overhaul is All Rights Reserved under a custom license. Unmodified CurseForge and
Modrinth modpack inclusion is allowed when that platform supplies the file through its approved
dependency and distribution systems. See [LICENSE](LICENSE) and the [modpack policy](wiki/Modpack-Permission.md).

Pull requests containing mod code are not accepted here. Documentation corrections can be reported
as issues.
