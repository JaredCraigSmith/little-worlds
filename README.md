# Little Worlds

A small, static drawing and top down adventure site for kids. Make a paper sprite sheet, bring it into the studio, and explore an island with the new character.

## Publish on GitHub Pages

This project has no build step, backend, or paid service. To publish it:

1. Create a GitHub repository and add these files to its root.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select your main branch and the `/ (root)` folder, then save.
4. Open the Pages address GitHub shows after deployment.

On GitHub Free, the publishing repository needs to be public, and the published site is available on the internet. Keep private information out of the repository.

The site uses relative file paths, so it also works when GitHub Pages publishes it under a repository subpath.

## Use the drawing grid

- Choose **Print a drawing grid** to open the printable sheet (`assets/MyHeroPrintable.pdf`) and print it at 100% scale. It contains a 4 × 4 grid of drawing boxes labeled Up / Away, Right, Down / Towards, and Dash / Attack.
- Need inspiration? Open the **Example hero** tab in **Sprite studio** (or view `assets/MyHeroSimpleExample.png`) to see how all four rows look.
- Want to share the site? Print `assets/LittleWorldsShareCards.pdf` (or edit `assets/LittleWorldsShareCardsDoc.docx`) and cut along the dashed lines for 8 pocket-sized cards with a QR code.
- Fill the rows: up, right, down, then dash. Draw four moments in each row. The game makes the left-facing row by flipping the right-facing drawings.
- Photograph the page from above in bright light. Choose the photo in **Sprite studio** whenever you are ready; you can upload an existing sheet without printing first. Drag the crop box to match the outside edge of the 4 × 4 grid.
- The app estimates paper color from the corners of each box. For unusual paper, use **Pick background** and click a clear patch. Connected flood fill spreads from the box edges and stops at colors that differ from the paper. Adjust tolerance for shadows or texture; lower it if light parts of the drawing disappear.
- In the first step, drag the crop box to match the outside edge of the 4 × 4 grid and adjust **Color tolerance** (plus **Pick background** if needed) for the whole sheet. Click **Next: Trim frames** to move to the per-frame buffer screen, where you can step through each drawing one at a time and give every frame its own **Top**, **Left**, **Right**, and **Bottom** trim (or apply one frame's trim to all 16). Click **Edit alignment** while playing to jump right back and tweak crop, tolerance, or individual frame buffers anytime. Click **Erase / Zoom** (or double-click a frame) to open the eraser editor, which mirrors touch-ups between right- and left-facing poses.
- Start on the **Home** page to see the five biomes and their guardians. Choose **Play** to explore with WASD, arrow keys, or the on-screen arrow pad. Follow the painted water slide near the island center and walk onto its start to ride down into the middle pond. Explore west into the forest to find the soccer field, or east into the desert to find the colorful dance floor. At soccer, get close to the ball, face left or right toward a goal, and press **F** or **Kick** to shoot. The larger goals are easier to hit, and the ball resets after each score. Find the dolphin farther offshore on the east side and press **E** or **Ride** nearby for a fast 10-second ride. A shark fin patrols the deep west ocean. Get too close and it bursts from the water, chasing you back to shore without hurting you. Enemies can take hearts, which regenerate after a short delay; losing all three returns you to the meadow. The dance-party melody plays when sound is enabled.
- Find the glowing idol hidden in each biome and walk up to collect it. The idol wakes that biome's guardian and its minions: Petalcoil the flower snake, Bramblewing the leafy dragon, Frostwing the glacier dragon, Suncurl the sand serpent, or Coralback the tidepool kraken. Press Space/Shift or tap **Dash** to bop the minions and befriend each guardian.
- Guardian progress is saved on that device, along with the drawn character.

Uploaded photos and the saved character stay in the browser on that device. The cropper adjusts a rectangular frame; it does not straighten perspective, so a photo taken straight above the sheet gives the cleanest result.

## Files

- `index.html` — the app and printable sheet
- `styles.css` — responsive screen layout and print layout
- `app.js` — sprite import, local saving, and island game
- `.nojekyll` — asks GitHub Pages to serve the static files as-is
