Atlas Duel - play by link, no accounts

Put these 4 files on any free static website host (they must be served over https):
  index.html, world.json, meta.json, flags.json

Easiest (GitHub Pages):
  1. Create a new public repository on github.com, e.g. "atlas-duel".
  2. Add file > Upload files > drop the 4 files > Commit.
  3. Settings > Pages > Source: "Deploy from a branch" > Branch: main, folder: / (root) > Save.
  4. After a minute your game is at https://<your-username>.github.io/atlas-duel/

To play:
  - Open the site. Your address bar gets a room code (?room=xxxxxx).
  - Press "Copy link" and send it to your friend. When she opens it, you both appear under "Players here".
  - Type your names and press "Start the duel".

Notes:
  - Double-clicking index.html on your computer won't work; browsers block the data files from file://. Use a host.
  - The free PeerJS matchmaking server only introduces your two browsers; game moves then go directly
    between you (or through PeerJS's free relay if your networks block a direct connection).
