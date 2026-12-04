# 🎄 Christmas Wish

An animated Christmas card you can send as a link. The recipient taps a gift box, it bursts open, a tree grows and lights up, Santa's sleigh flies across the moon, fireworks go off, and "Jingle Bells" plays (synthesised in the browser).

## Personalise a link

Add these to the end of the URL:

| Parameter | Meaning | Example |
|-----------|---------|---------|
| `to` | Recipient's name | `?to=Anna` |
| `from` | Your name | `&from=Kevin` |
| `msg` | Custom message (optional, max 280 chars) | `&msg=Have%20a%20lovely%20Christmas!` |

Example: `https://<your-username>.github.io/christmas-wish/?to=Anna&from=Kevin`

Or open the page, tap **Send your own wish**, fill in the names and copy or WhatsApp the link.

## Host it on GitHub Pages

1. Create a public repo named `christmas-wish` and push this folder.
2. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, folder `/ (root)`, **Save**.
3. After a minute the site is live at `https://<your-username>.github.io/christmas-wish/`.

Single file (`index.html`), no build step, no dependencies.
