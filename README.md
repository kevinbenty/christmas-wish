# 🎄 Christmas Wish

A realistic 3D animated Christmas card you can send as a link. The recipient taps a gift box at the foot of a Christmas tree. The lid flies off in a burst of golden light, the tree's lights switch on, the star ignites, and the camera pulls back over a snowy village of log cabins with smoking chimneys under the northern lights. Santa's sleigh and reindeer fly past the moon, a snowman stands by the path, and the viewer can drag to look around. Their name and your message appear, a music-box "Silent Night" plays, and tapping the sky launches fireworks.

Built with three.js (loaded from a CDN) with bloom lighting, real-time shadows and GPU snowfall. Works on phones and desktops.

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
