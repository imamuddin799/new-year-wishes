# 🎆 New Year Wishes

An interactive New Year greeting you can send to the people you love. The receiver opens a gift box, lights a sparkler, watches fireworks, breaks a wax seal and reads a personal letter. You can also design a letter-style card and save or share it as an image.

**Live demo:** https://imamuddin799.github.io/new-year-wishes/

## Features
- Animated multi-stage greeting: gift box, sparkler, fireworks, sealed envelope, letter
- Five themes: Gold, Neon, Romance, Festive, Midnight
- Preset messages or a custom message (up to 180 characters)
- Share by link, with no backend and no sign-up
- Card studio: design a card, then save it as a PNG or share it
- Mobile-friendly, single file, no dependencies

## How links work
Everything is stored in the URL query string:

| Param | Meaning |
|-------|---------|
| `v`    | Version (`1`) |
| `from` | Sender name |
| `to`   | Receiver name |
| `t`    | Theme: `gold`, `neon`, `romance`, `festive`, `midnight` |
| `y`    | Year |
| `m`    | Preset message id (101–105) |
| `c`    | Custom message, base64url encoded (max 180 chars) |

Example:

```
https://imamuddin799.github.io/new-year-wishes/?v=1&from=Ali&to=Sara&t=gold&y=2026&m=101
```

## Run locally
Open `index.html` in a browser. There is no build step.

## Deploy
Hosted with GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / root**.

## License
MIT
