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

## The bouquet present
The pink dotted present with the red ribbon, at the front of the tree, opens `bouquet/`: a rotating bouquet of lilies and roses drawn in coloured letters, with a blue morpho butterfly, and the recipient's name.

The animation is `bouquet.mp4`, rendered from `render/lily_bouquet.py` (based on the original script by halilcolak.dev):

```
cd render
pip install -r requirements.txt
python lily_bouquet.py --scale 1 --export web    # writes render/video/lily_bouquet.mp4
```

Copy the result over `bouquet.mp4` to change it.
