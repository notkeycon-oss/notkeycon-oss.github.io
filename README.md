# Notkeycon Arcade

The homepage for all the games: https://notkeycon-oss.github.io/

- **Games:** Riptide Run, Go Fast Rally and Tracer Golf, each with a Play button.
- **Chat:** live chat for everyone on the arcade.
- **Game ideas:** friends post ideas for the next game.
- **Who's online:** shows who is playing which game right now.

Old game links (for example `/riptide-run/`) send visitors here first. The Play buttons add `?play=1`, which lets the game open. Links with other parameters, like lobby or invite links, still open the game directly.

## Adding a new game

1. Put the game in its own repo with GitHub Pages turned on.
2. In `index.html`, add an entry to the `GAMES` list near the top of the script: `id`, `path` (the repo name), `title`, `kind`, `img`, `blurb` and `tags`.
3. Add a 16:9 screenshot to `img/` (about 800×450).
4. Optional: paste the one-line redirect script from the top of `riptide-run/index.html` into the new game's `<head>` so its plain link goes through the homepage too.

## Chat and accounts

Chat and ideas use the same Firebase project as Riptide Run and Go Fast Rally. Players sign in with the same racer name and 4-digit PIN.

- Messages are stored at `chat/hub` (chat) and `chat/ideas` (ideas), using the existing `chat` rules: signed-in players only, one message every 2 seconds, 120 characters max, and bans and mutes apply.
- Presence uses the existing `online` path with `m: "hub"`.
- The admin account sees a × on each message to delete it. Mute or ban players from the Riptide Run admin panel as usual.

No rule changes are needed.
