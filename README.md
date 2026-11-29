# Where Did I Park?

A [Scriptable](https://scriptable.app/) widget that remembers your parking spot number — and shows it as a Pokémon trading card.

Your spot number **is** a Pokédex number: spot 25 shows Pikachu (#0025), spot 151 shows Mew (#0151). Spot numbers above 1025 wrap around the Pokédex.

## How it works

- **Tap the widget** (or run the script in Scriptable): it asks for your spot number and saves it.
- The widget shows your spot's Pokémon card: name, Pokédex number, official artwork, and one type bubble per type — each in its own type color — on a background tinted with the primary type's color.
- No location, no maps, no location permission. The spot number is all it needs.

Pokémon names and types come from [PokeAPI](https://pokeapi.co/), and the artwork is the official art from PokeAPI's sprite repo. No API key needed. Names, types, and artwork are cached on-device, so the widget works offline once a spot is saved.

## Setup

1. Copy `where-did-i-park.js` into a Scriptable script (replace the old version). Keep the script's name the same as the one your widget points to.
2. Add a Scriptable widget (small, medium, or large) and pick this script. Set **"When Interacting"** to **"Run Script"** — or leave it as is, the widget's tap link runs the script either way.
3. Tap the widget, enter your spot number, done.

One tweak, at the top of the script: `SMALL_PADDING` (default `13`) is the space between the 2×2 widget's edge and the text, in widget points. Raise it if the text feels close to the rounded corners.

## Versions

- **v3.3** — Pokémon with two types show both type bubbles, each in its own color. The background is a tint of the primary type.
- **v3.2** — The whole widget is the light type-colored tint that used to sit behind the artwork.
- **v3.1** — No red frame. The card fills the whole widget, and iOS rounds its corners.
- **v3.0** — No more location. Tap the widget and it asks for your spot number, then the card updates. No maps, no location permission.
- **v2.2.5** — 2×2 card has a thicker, even red frame and the art is centered between the header and the footer.
- **v2.2.4** — The 2×2 card fits iOS's rounded widget corners.
- **v2.2.3** — The card renders at 3× so it's sharp on the phone's display.
- **v2.2** — Trading-card design: red frame, cream card, name + number header, type bubble + spot footer.
- **v2.0** — Pokémon: the spot number is a Pokédex number, artwork from PokeAPI.
- **v1.x** — The original: a Taylor Swift album cover per garage floor, tap to open Google Maps.
