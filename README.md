# SkyDrive.game
🌆 SkyDrive — Experience the thrill of driving a supercar through a stunning Silicon Valley cityscape. Race through bustling streets, soar above skyscrapers, and explore a detailed 3D world with dynamic traffic, cinematic lighting, and seamless flight. Play directly in your browser — no installation required.


# SkyDrive

Drive a yellow Ferrari through a fictional Silicon Valley city. Follow the boulevard, pass moving traffic, or press **F** to lift off and explore the rooftops. The game runs in a browser and supports keyboard and touch controls.

## Play

**On GitHub Pages**, open the website link shown under the repository’s **Deployments** or **About** section if the owner has added it. On desktop, hold **W** to accelerate and press **F** to fly. On a phone, hold **↑** and tap **Fly**. Landscape orientation gives you more room to steer.

**On your computer**, open [index.html](./index.html) in the repository, use **Download raw file**, and open the saved file in Chrome, Edge or Firefox. GitHub’s file viewer displays the code. Opening the downloaded HTML runs the game. All required assets are inside the file, so it also works offline.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Accelerate | W or ↑ | Hold ↑ |
| Brake, then reverse | S or ↓ | Hold ↓ |
| Turn | A / D or ← / → | Hold ‹ or › |
| Boost | Hold Shift | Hold Boost |
| Take off or land | F | Fly or Land |
| Gain or lose altitude | E / Q | Rise / Down |
| Change camera | C | Camera icon |
| Toggle sound | M | Speaker icon |
| Pause and change graphics | Escape or P | Pause icon |
| Return to the starting street | R | Pause, then Reset car |

Release Boost to let it recharge. In flight, release the altitude controls to hover. Choose a clear stretch of road before landing. Traffic follows the signals and is decorative. Other cars do not block you.

## Publish your copy on GitHub Pages

1. Create a repository named `skydrive`. With GitHub Free, choose **Public** if you want anyone to play. Public repositories expose the files to everyone.
2. Upload **index.html** and **README.md** to the top level of the `main` branch. If you downloaded a ZIP, extract it first. The file name must be lowercase `index.html`.
3. Commit the files. Open **Settings → Pages** in the repository.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**. Select **main** and **/ (root)**, then click **Save**.
5. Wait for the Pages deployment to finish. Click **Visit site** in **Settings → Pages**. Share that website address with players. A typical project URL is `https://YOUR-USERNAME.github.io/skydrive/`.
6. Optionally paste the published URL into the repository’s **About → Website** field so visitors can find the game.

No installation, build command, login, or API key is required to play. To update the game, replace `index.html` and commit the change. [GitHub Pages setup guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Performance and troubleshooting

- **Slow graphics** — Pause and select **Graphics → Performance**. This restarts the drive. It reduces geometry, draw distance, resolution and shadow costs. Automatic mode chooses a starting profile based on your device. Resolution adapts as you drive.
- **Blank screen** — Use a current browser with WebGL 2 and hardware acceleration. On mobile, open the Pages URL in a full browser instead of a file preview.
- **404 page** — Check that `index.html` is at the root of the selected branch and the Pages deployment succeeded. Use the exact URL from **Settings → Pages**.
- **Keyboard does nothing** — Click the game, close the pause menu and try the arrow keys.

## Credits

[The Ferrari 458 Italia model](https://sketchfab.com/models/57bf6cc56931426e87494f554df1dab6) by vicent091036 is used under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changes include paint, lighting, animated wheels, a license plate and simplified geometry in Performance mode. The contact shadow comes from the Three.js car example. [Kloppenheim 06](https://polyhaven.com/a/kloppenheim_06_puresky) and [Asphalt 02](https://polyhaven.com/a/asphalt_02) come from Poly Haven under CC0. SkyDrive uses Three.js, Draco, Barlow and Exo 2. Keep the embedded license notices in the HTML when redistributing the game.

