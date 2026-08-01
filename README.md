# Solitaire
Klondike solitaire in the browser, click-to-move, no drag-and-drop
# Solitaire (Klondike)

A single-file browser implementation of standard Klondike solitaire: seven tableau columns, four foundations, a draw-one stock/waste cycle, and multi-card sequence moves.

## How to Play
- Click a card to select it (selecting a card partway up a face-up run selects it and everything stacked on top of it as a group), then click a destination pile.
- Double-click a waste or tableau top card to auto-send it to a foundation if a legal move exists.
- Click the stock pile to draw a card to the waste; click it again when empty to recycle the waste back into the stock.
- Build foundations up from Ace by suit; build tableau columns down in alternating colors. Only a King can go on an empty column.

## Tech
- Single `.html` file — vanilla JS, no external dependencies beyond a Google Fonts CDN link.
- Click-to-select-then-click-destination interaction (no drag-and-drop) — the same pattern used in the chess and checkers repos in this series.

## Testing
Verified with a Node + jsdom harness that runs the real page and drives it via simulated clicks, covering:
- Deal integrity: correct 1–7 card column sizes, exactly one face-up card per column at deal time, 52 unique cards total across tableau/stock/waste/foundations.
- Foundation rules: must start with an Ace, then ascend same-suit only.
- Tableau rules: descending rank with alternating color, and only a King may land on an empty column.
- Stock draw and recycle (waste correctly reverses back into a face-down stock when the stock runs out).
- Auto-flip: the newly exposed top card of a column turns face-up after the card above it is moved away.
- A full move round-trip via simulated clicks: single-card tableau-to-tableau move, and a 2-card sequence moving together as a unit with internal order preserved.
- An invalid move (wrong color/rank) correctly leaves both piles unchanged.
- Win detection at all four foundations holding 13 cards each, and correctly *not* triggering when one is short.
