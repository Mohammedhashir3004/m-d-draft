# Reg M-D draft board

Read-only draft league board for Pokémon Champions Regulation M-D.
367 draftable Pokémon with points 1-20, sprites, types, abilities, base stats and moves.
Players can search by name or ability, filter by type or points, and search by move.
Nobody can change prices from the site. To change a price, edit `data.json` (the `p` field) and push.

## Deploy on GitHub Pages
1. Create a new repository on GitHub (for example `reg-md-draft-board`).
2. Upload all files in this folder (`index.html`, `data.json`, `sprites.png`, `.nojekyll`, `README.md`) to the repository root.
3. Open Settings > Pages. Under Build and deployment choose "Deploy from a branch", branch `main`, folder `/ (root)`, then Save.
4. After a minute the board is live at `https://YOUR-USERNAME.github.io/reg-md-draft-board/`.

Sprites come from the PokeAPI sprites repository. Move lists come from the PokeAPI data for the Champions version group.


## Teams (admin)
The **Teams** tab shows 12 teams x 10 slots. To edit: type `admin` in the name search box and press Enter.
On GitHub Pages edits stay in your browser; press **Download teams.json** and commit it to the repo to publish the teams for everyone.
