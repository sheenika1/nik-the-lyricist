# Nik the Lyricist — website

Live site: **https://nikthelyricist.com** (GitHub Pages, custom domain set in `CNAME`)

## Domain setup
- Domain registrar / DNS: **GoDaddy**
- `nikthelyricist.com` points to GitHub Pages (A records to GitHub's Pages IPs, `www` CNAME to `sheenika1.github.io`)
- `jingleswithnik.com` forwards to `nikthelyricist.com` (GoDaddy forwarding)
- Planned: `jingles.nikthelyricist.com` → the custom song order page

## Pages
| Page | Address | What it is |
|---|---|---|
| Home | `/` (`index.html`) | Music, custom songs & jingles, wedding songs |
| Song order page | `/songs.html` | Pick occasion + length → Stripe checkout |
| Song order form | `/song-order-k7q4.html` | Hidden page buyers land on after paying (Stripe redirect). Sends answers to collab@nikthelyricist.com via FormSubmit |
| My Forever | `/MYFOREVERLANDING.html` | Wedding song packages (myforeverwedding.com forwards here) |
| Offers | `/offers.html` | Work with me / custom music inquiries |
| Journal to Song | `/landing.html` | Journal-to-Song offer |
| Thanksgiving | `/Thanksgiving landing.html`, `/thanksgiving.html` | Seasonal (Thanksgiving) pages |
| Terms | `/terms.html` | Terms & license |

## Payments
Custom song checkout links live in the **Nik The Lyricist** Stripe account (16 songs: brand, birthday, anniversary, personal × 15s / 30s / 60s / full song, plus add-ons). Stripe Tax is on.

Contact: collab@nikthelyricist.com
