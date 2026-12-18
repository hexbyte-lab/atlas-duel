# Atlas Duel

A geography duel you play by link, with no accounts. Each round shows a country's shape, flag or capital, and every player drops it on the world map. The closest guess scores the most points, with bonus points for the right flag or capital and for speed.

**Play:** https://hexbyte-lab.github.io/atlas-duel/

## How to play

1. Open the site. The address bar gets a room code (`?room=xxxxxx`).
2. Press **Copy link** and send it to your friends. Up to 8 can play; anyone else watches and joins the next match.
3. Everyone types a name, and anyone presses **Start the duel**.

Each round: place the country (30 s), answer the bonus (12 s), then see the reveal. The next round starts when everyone is ready, or after 20 s.

## How it works

It's one static page, `index.html`, plus its data:

| File | What it holds |
|---|---|
| `world.json` | Country borders (TopoJSON) |
| `meta.json` | Names, capitals, regions and centroids |
| `flags.json` | Flag SVGs |

Multiplayer runs peer-to-peer over WebRTC through [PeerJS](https://peerjs.com/). The first browser to open a room hosts it, and the rest connect to that browser. The free PeerJS cloud server only introduces the browsers to each other. Game moves go directly between players, or through PeerJS's relay when a network blocks direct connections.

## Run locally

Browsers block the data files over `file://`, so serve the folder:

```sh
npx serve .
```

To test multiplayer on one machine, open the same room in two different origins, for example `http://localhost:3000/?room=test` and `http://127.0.0.1:3000/?room=test`. Two tabs on one origin share a player id.
