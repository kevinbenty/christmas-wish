# 🎄 Christmas Wish

A realistic 3D animated Christmas card you can send as a link. The recipient taps a gift box at the foot of a Christmas tree. The lid flies off in a burst of golden light, the tree's lights switch on, the star ignites, and the camera pulls back over a snowy village of log cabins with smoking chimneys under the northern lights. Santa's sleigh and reindeer fly past the moon, a snowman stands by the path, and the viewer can drag to look around. Their name and your message appear, a music-box "Silent Night" plays, and tapping the sky launches fireworks.

Built with three.js (loaded from a CDN) with bloom lighting, real-time shadows and GPU snowfall. Works on phones and desktops.

## Personalise a link

Add these to the end of the URL:

| Parameter | Meaning | Example |
|-----------|---------|---------|
| `to` | Recipient's name | `?to=Amal` |
| `from` | Your name | `&from=Kevin` |
| `msg` | Custom message (optional, max 280 chars) | `&msg=Have%20a%20lovely%20Christmas!` |

Example: `https://<your-username>.github.io/christmas-wish/?to=Amal&from=Kevin`

Or open the page, tap **Send your own wish**, fill in the names and copy or WhatsApp the link.

## Host it on GitHub Pages

1. Create a public repo named `christmas-wish` and push this folder.
2. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, folder `/ (root)`, **Save**.
3. After a minute the site is live at `https://<your-username>.github.io/christmas-wish/`.

Single file (`index.html`), no build step, no dependencies.

## The garden present
One present under the tree is pink and glows. Tapping it opens `garden/`, a 3D flower garden where fireflies write the recipient's name at night.

The garden is based on [Her Garden](https://github.com/Argupta99/creative-code-reels/tree/main/her-garden) by Arpita Tech AI ([@arpita_techai](https://instagram.com/arpita_techai)), adapted to play once, take the names from the link and link back to the card.

## The ice flower present
The white present with blue stars and an ivory ribbon, at the front of the tree, opens into a frosted frame over the scene: a crystal falls onto a frozen lake and blooms into an ice flower, a field of flowers grows, the northern lights come out, and it loops. A card with the recipient's name sits under it.

The film is `iceflower.mp4`, rendered from [ice-flower](https://github.com/koinoxlovesentropy/ice-flower) by koinoxlovesentropy (MIT licence), unchanged:

```
pip install -r requirements.txt
python ice_flower.py --video ice_flower_full.mp4
ffmpeg -i ice_flower_full.mp4 -vf "fps=30,scale=720:1280:flags=lanczos" -c:v libx264 -preset slow -crf 24 -pix_fmt yuv420p -movflags +faststart -an iceflower.mp4
```

## The wish present
The green present with gold dots opens a box asking what the recipient would like for Christmas. "Send" emails the wish through [Web3Forms](https://web3forms.com) (`WISH_KEY` in `index.html`). If that fails, a WhatsApp button appears (`WISH_NUMBER`). It only appears on cards from Kevin (or with no sender name).
