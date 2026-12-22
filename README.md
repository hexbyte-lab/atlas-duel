# Atlas Duel

A geography duel you play by link, with no accounts. Each round shows a country's shape, flag or capital, and every player drops it on the world map. The closest guess scores the most points, with bonus points for the right flag or capital and for speed.

**Play:** https://hexbyte-lab.github.io/atlas-duel/

## How to play

1. The host opens the site and presses **Create a room**. They get a 5-character room code, such as `K7QPM`.
2. Friends open the site, type the code and press **Join**. The host can instead send the link (**Copy link**, or **Share link** on phones), which opens straight into the room. Up to 8 can play; anyone else watches and joins the next match.
3. Everyone types a name. The host picks the settings and presses **Start the duel**.

A wrong code says the room isn't open; it never creates an empty room. If the host leaves, another player takes over as host after a few seconds and the match carries on. If the host only reloads, they keep the host role.

Each round: place the country (30 s), answer the bonus (12 s), then see the reveal. The next round starts when everyone is ready, or after 20 s.

On Easy, shape rounds let you aim with the shape at its real size, and the country is named once you've placed it. On Normal and Hard you drop a pin, so the size doesn't give it away.

If a player drops out (closed tab, locked phone, lost signal), the rest stop waiting for them after about 20 s, and a round never runs past 48 s. They rejoin the current round when they come back. The host can end a match early for everyone, and the final card keeps the scores so far; anyone else can leave.

## How it works

It's one static page, `index.html`, plus its data:

| File | What it holds |
|---|---|
| `world.json` | Country borders (TopoJSON) |
| `meta.json` | Names, capitals, regions and centroids |
| `flags/` | One SVG per flag, loaded a round ahead |
| `fonts/` | Barlow and Barlow Condensed (OFL) |
| `vendor/map.js` | The parts of D3 and topojson-client the map uses, bundled with esbuild |
| `vendor/peerjs.min.js` | PeerJS 1.5.4, loaded when someone creates or joins a room |

Multiplayer runs peer-to-peer over WebRTC through [PeerJS](https://peerjs.com/). The host's browser holds the room code as its PeerJS id, and the rest connect to that browser. Only a browser that created the room, or has already been in it, may take the id over; that is how hosting passes on. The free PeerJS cloud server only introduces the browsers to each other. Game moves go directly between players, or through PeerJS's relay when a network blocks direct connections.

## Run locally

Browsers block the data files over `file://`, so serve the folder:

```sh
npx serve .
```

To test multiplayer on one machine, create a room at `http://localhost:3000/`, then join it from a second origin: open `http://127.0.0.1:3000/` and type the code. Two tabs on one origin share a player id.
