# Square Mile: from Londinium to Lord Mayor

![Square Mile](assets/logo-800.jpg)

An original board game about the City of London, for 1 to 4 players on one device (any of them can be played by the computer).
Win the City’s wards, rise through the chain of office, reach Guildhall as Sheriff, then gather wisdom on the road to Mansion House.

**Play:** https://aibenar.dev/Square-Mile/

An educational game, not a visitor guide: museum displays and opening details change, so check before a visit.

## Features
- **Two rule sets:** *Classic* (one die) and *Londinium* (two dice: choose which to use; doubles use both, ring the bells and bring a bonus).
- **3D dice** that tumble and land on the result. **Tap the dice tray to roll, or shake your phone** (iPhones ask permission first).
- **Sound** made in the browser (no audio files), with a mute button, and a buzz on phones for doubles and wins.
- **A Londinium look:** a faint mosaic floor, a Roman key border, Pompeian red and ochre, carved-inscription titles.
- **40 original questions** about the City, each with a short “did you know”, at three levels of difficulty.
- **London Museum mode:** 23 questions on the new London Museum in Smithfield, which opened on 28 November 2026, and its galleries (Our Time, Past Time and the Goldsmiths’ Gallery). Play with City questions, museum questions, or both.
- **Museum trail:** a checklist of 12 objects to find on a visit, ticked on your phone and kept on the device.
- **Discover the City:** pages on the Roman wall and its seven gates, Charterhouse, Smithfield, Barts, the Barbican, Temple Bar, the boundary dragons, Guildhall and the London Museum.
- **Installable and offline:** add it to a phone’s home screen; after the first visit it works without a connection.
- **Accessible:** keyboard play, screen-reader labels, light and dark modes, and still pieces for anyone who prefers reduced motion.

## Files
| File | What it is |
| --- | --- |
| `index.html` | The whole game: styles, logic, questions and fact pages |
| `assets/` | The logo’s roundel (`roundel-96.webp`, `roundel-360.webp`), the mosaic banner (`banner-1600.webp`) and the full logo (`logo-800.jpg`) |
| `fonts/` | Cinzel, a typeface modelled on Roman inscriptions, under the SIL Open Font License (`OFL-cinzel.txt`) |
| `og-image.jpg` | The picture shown when the game is shared (1200×630) |
| `manifest.webmanifest`, `icon-180.png`, `icon-192.png`, `icon-512.png` | Lets phones install it, with its icon |
| `sw.js` | Keeps a copy on the device so it plays offline |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Publishing on aibenar.dev
Create a repository named `Square-Mile`, add these files, and turn on **GitHub Pages** (Settings → Pages → main branch, root).
It will appear at https://aibenar.dev/Square-Mile/. Then add it to the home site’s tools list and site maps.

## A note on originality
Square Mile is an original game inspired by the City of London’s civic traditions, which are public history. Its name, rules,
artwork, questions and fact pages are original. It is not affiliated with the City of London Corporation, the Lord Mayor’s Show,
the London Museum, or any other game, and it does not use the City’s coat of arms.

## Artwork
The mosaic logo and banner were made for the game with Google Gemini, from the prompt below. The London Museum questions draw on the museum’s announcements and press coverage of its opening week; they describe the galleries as reported then, and may change as displays change.

## Cover image prompt (for Google Gemini or another image generator)
> A wide cover illustration for a board game called “Square Mile”, in the style of a Roman mosaic made of small square tesserae.
> In the centre, a stylised bird’s-eye view of the City of London inside its curved Roman wall, with the River Thames as a band of
> blue-grey tiles along the bottom. Recognisable landmarks rendered simply in mosaic: the dome of St Paul’s Cathedral, the Monument
> column with a gold flame, Guildhall’s Gothic front, and a few modern towers as tall slender shapes. Around the edge, a border of
> Greek key (meander) pattern in ochre on Pompeian red. Seven small arched gateways set into the wall. Colour palette: Pompeian red
> (#8f2a1e), ochre (#b4781d), warm gold (#e4b649), stone white, verdigris green and lapis blue. Warm, celebratory, slightly
> hand-made, with visible tile grout lines. Leave clear space at the top for the title. No text, no coats of arms, no real logos,
> no people’s faces.

Suggested sizes: 1200×630 (link previews), 1400×560 (wide banner), 1080×1080 (square, for social media).

## Credits

- **Cinzel typeface** — The Cinzel Project Authors, under the SIL Open Font License 1.1 (see `fonts/OFL-cinzel.txt`).
- **Mosaic artwork** — the logo and banner were made with Google Gemini; see "Artwork" above for the prompt.
- **London Museum questions** — drawn from the museum's announcements and press coverage of its opening week.

## Licence

MIT — see [LICENSE](LICENSE).
