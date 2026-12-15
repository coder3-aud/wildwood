# Wildwood

Wildwood is a browser-based canvas game. Open [`js/index.html`](./js/index.html)
directly in your browser to play; no terminal or server is required. Keep the
`js` and `assets` folders together. Save slots require browser storage; saves
created from a local file are separate from saves created through a web server.
Some browsers save references to built-in editor art rather than copies when
playing from a local file, so changing those image files can affect saved worlds.

Entity models are in [`js/entities/`](./js/entities/), while `game.js` owns the
game loop, canvas rendering, and browser UI.
