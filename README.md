# Grand Line Rollers

A browser-based One Piece-inspired character rolling and idle-income game designed for GitHub Pages. No build step is required.

## Publish on GitHub Pages

1. Create a GitHub repository (for example, `grand-line-rollers`).
2. Upload `index.html`, `style.css`, `game.js`, and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. Wait for GitHub Pages to publish the site and open the URL shown in Settings → Pages.

## Included

- 10 rarity tiers, rarity-coloured character cards, power and income stats.
- Character rolling, new-character index rewards, pity counter, recent rolls.
- Equipped earners, income generation, selling, multi-sell, best-earner equip.
- Storage, income, luck and vault upgrades.
- Boss fights, five-minute cooldowns, reward cards and character enhancement cards.
- Vault-protected characters, rebirths and permanent luck.
- Periodic 2× / 5× luck events, auto-roll unlock, multi-roll unlock.
- Tutorial, main menu, return-to-game and local save/load.

## Important limitations / next steps

- **Expanded named-character catalogue:** at startup, the game loads the One Piece TV anime plus One Piece movies, OVAs and TV specials indexed by the Jikan API. It imports named character entries only, ignores blank/unnamed/group-only entries, avoids duplicates against the built-in roster, and saves the imported catalogue in browser storage so it is available immediately on later visits. Imported entries receive stable IDs, rarity, power and income values. The built-in starter roster remains playable if the catalogue service is offline.
- **Individual portraits:** imported character portrait URLs are taken directly from the catalogue response and cached locally. Built-in roster characters without a cached portrait use the existing individual Jikan character lookup. Portraits appear in roll reveals, collection cards, recent rolls and the index. An internet connection is required; when a portrait is unavailable, the rarity-themed initials fallback is shown. Artwork is supplied by a third-party catalogue and is not bundled in this ZIP.
- **Coverage note:** this is the broadest automated anime/movie catalogue the game can currently assemble from the connected public index, not a guarantee that every named on-screen cameo or every named background character has an indexed profile. The public directories themselves differ in scope: OPArchive describes its 1,565-entry set as canon-only, while ACDB lists the TV series and individual movie/special collections separately. A truly exhaustive list needs manual reconciliation across those sources and episode/film credits.
- **Save codes:** GitHub Pages is static and has no server-side database. The short `GLR-` code is a 24-character browser-local save key, so it works only in the same browser/device where the game was saved. Cross-device save codes require a backend/database service. The game also keeps its current save in browser local storage.
- **Crafting:** three matching duplicate cards can be combined into the next foil tier (base → gold → rainbow → prismatic). Matching includes applied upgrade signatures, so characters with different applied upgrades do not merge. This is a simple initial crafting system; it does not create a new character species or rarity tier.
- **Balancing:** rarity weights and reward percentages are starter balance values and can be tuned in `RARITIES`, `fightBoss()` and `generateRoll()` in `game.js`.
- **Art and names:** One Piece is a copyrighted franchise. Character artwork is loaded from a third-party catalogue at runtime; check that service and image-host terms before redistributing or monetizing the game.

## Local testing

Open `index.html` in a modern browser. For best results, use a local static server or GitHub Pages. Game progress is stored in the browser's local storage.
