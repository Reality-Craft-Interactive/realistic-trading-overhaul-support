# Cart trading

Use (right-click) a villager or wandering trader as in vanilla. Whenever vanilla would open its
trading screen, the cart screen opens instead. A merchant that vanilla would not trade with still
does not trade.

## The screen

| Part | What it shows |
| --- | --- |
| Tabs (top) | **Buy** shows what the merchant sells, **Sell** what the merchant buys from you. Ctrl+1 and Ctrl+2, or Ctrl+Tab, switch between them. **Services** is not available yet |
| Toolbar | The search field, the filter button and the grid and list view buttons |
| Offers (left) | Every offer of the current tab, as cards or as a list. A red cross means out of stock; the badge in the corner is how many units are in your cart |
| Cart (middle) | One line per offer: what you give, what you get, and `−` / `+` buttons. Buy and Sell lines share one cart |
| Net | How many emeralds you end up paying (red) or getting (green), and the items you hand over |
| Clear and Confirm | Empty the cart, or trade everything in it |
| Inventory | Your inventory and hotbar, which work as in a chest |
| Trader (right) | The merchant's name, job and level, with an XP bar for villagers (wandering traders have none) |

On a small window or at a high GUI scale the screen switches to a compact layout: the toolbar takes
two rows and the trader becomes a slim column at the side.

## Finding offers

### Search

Type in the search field to show only offers whose items match the text. Enter jumps to the first
match. When nothing matches, the offers area shows *No offers match*.

### Filters

Press the filter button (the funnel) to open the filter menu, and tick the filters you want:

| Filter | Shows only offers that… |
| --- | --- |
| *In stock* | the merchant can still trade |
| *Affordable* | you can pay for one more unit of, counting what is already in your cart |
| *No demand* | have no demand badge, so their price is not raised by demand |

- Filters that are on all apply at once, together with the search text.
- The filter button is marked while any filter is on.
- The offers update as you fill the cart, as your inventory changes and as the merchant restocks.
  With *Affordable* on, an offer you can no longer pay for disappears, and comes back when you
  remove something from the cart.
- Filters only hide offers. They never change the cart.
- A click outside the menu, or Escape, closes it without closing the screen.

### Grid and list view

The two view buttons next to the filter button switch the offers between the **grid** of cards and
the **list**, with one row per offer. A row shows what you give and what you get, like vanilla's
trade buttons, with the same badges and uses left as a card; hover over it for the item names. In
the compact layout, uses left show as a column of dots. Rows work exactly like cards: click them,
focus them with the keyboard and read them with the narrator.

### Remembered settings

The screen remembers the tab, the filters and the view you used last, and opens with them for every
merchant, in every world and on every server. They are saved in your game's configuration and can
be changed or reset under **Mods**, **Realistic Trading Overhaul**, **Config**; see
[Configuration](Configuration). The search text is not remembered.

## Filling the cart

| Action | Mouse | Keyboard (offer focused) |
| --- | --- | --- |
| Add one unit | Left-click the offer | Enter |
| Add every remaining unit | Shift + left-click | Shift + Enter |
| Remove one unit | Right-click, or `−` on the cart line | Delete |
| Remove the whole line | Shift + right-click | Shift + Delete |

- A count never exceeds the offer's remaining stock, and a cart holds up to 128 lines. A click
  that would go past either does nothing, and the narrator says *No more in stock* or *The cart is
  full*.
- Hover over an offer for its tooltip: what you give and get, uses left and the XP the trader
  gains. When demand or a discount changes the price, the tooltip shows by how much, for example
  *+1 demand* or *−1 discount*.

## Confirm

*Net* adds up what you give and what you get for every unit in the cart, so what you sell pays for
what you buy. Confirm is active only when the server would accept the cart. Otherwise hover over it
for the reason, for example:

- *Add offers to the cart first*
- *A price changed. Accept it or remove the marked line*
- *Only 3 left of Bread* or *Bread is sold out*
- *You cannot pay for this cart*, followed by what is missing
- *Put back the item you are carrying* (items on the cursor do not pay)

Confirm trades everything at once. The server checks the cart again and trades each unit in order,
exactly as vanilla would. The result is read out by the narrator:

| Result | Cart afterwards |
| --- | --- |
| *Trade complete* | Emptied, and the empty cart shows *Trade complete* for a few seconds. The items are in your inventory, or at your feet if it is full |
| *Prices changed. Check the marked lines* | Kept; changed lines are marked |
| *The merchant has run out of something in your cart* | Kept |
| *You cannot pay for this cart* | Kept; hover over Confirm to see what is missing |
| *The cart was not accepted* | Kept |
| *The merchant is no longer trading with you* | The screen closes |

After any failure nothing is traded and the cart is kept. Clear, or closing the screen, discards the
cart and you keep all your items.

## Changed prices

Prices can change while the screen is open. Each line remembers the price at which you added it and
is never changed silently: a changed line shows a `!` button, and its tooltip gives the new price.
Press it to accept the new price, or remove the line. A line whose offer is gone can only be
removed. Confirm stays inactive until every marked line is handled.

## Accessibility

Everything works with the keyboard: Tab moves between the tabs, the search field, the filter and view buttons, the offers, the cart and the buttons, and the
arrow keys move within the grid. The narrator reads offers, cart lines and totals.
