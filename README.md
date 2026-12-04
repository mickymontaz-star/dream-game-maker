# Dream Game Maker

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

Describe the game you dream of and get a playable game you can share.

Type an idea, pick a style, and a Pollinations text model writes a complete single-file browser game. Play it in the page, restart it, go full screen, download it as one HTML file, or copy a share link that opens the same game for anyone.

## How it works

1. You sign in with Pollinations (the official Connect button). The app gets a key limited to your own balance, with a spending cap you set. You can revoke it any time.
2. One `POST /v1/chat/completions` call asks `openai/gpt-5.4-nano` for a single HTML document with a canvas game.
3. The reply is cleaned, and if the model ran out of room it is closed automatically.
4. Each game is run once in a hidden sandboxed frame first. If it throws an error or draws nothing, the app asks for a new version, up to three tries.
5. The game you play runs in a sandboxed iframe, so generated code cannot touch the page or your key.

## Run it

It is one static file. Open `index.html`, or host it anywhere.

## Quest

Built for the Pollinations quest "Describe a game, get a playable game" (#20021).

## Licence

MIT
