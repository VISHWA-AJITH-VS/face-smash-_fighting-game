# Knuckle Night 🥊

A mobile-friendly 2D fighting game that runs in the browser. One HTML file, no build step, no dependencies.

## Features
- Upload a face photo for each fighter (your own and the opponent's) and set names
- Male / Female fighters, any matchup (M vs M, F vs F, M vs F, F vs M)
- Punch, kick, special blast, block, jump
- Weapon wheel: sword, axe, hammer
- CPU difficulty: Easy, Medium, Hard, Insane
- Modes: Quick Fight, Best of 3, Survival
- Cartoon finishers: rip head, rip arm, slice in two, lava dip, face smash
- Music and sound effects (generated in the browser), opponent screams and pleas
- Touch controls (analog stick + PlayStation-style buttons) and keyboard controls

## Controls
| Action | Touch | Keyboard |
|---|---|---|
| Move / jump / block | Analog stick (left / up / down) | A / D / W / S |
| Punch | ○ | J |
| Kick | ✕ | K |
| Special (when meter is full) | □ | L |
| Weapon wheel | △ | I (then 1-3) |
| Finisher | tap a button | 1-5 |
| Start / rematch | FIGHT button | Enter |
| Mute | SOUND button | M |

## Run locally
Open `index.html` in a browser. That's it.

## Publish on GitHub Pages
1. Create a new GitHub repository and upload these files (`index.html`, `README.md`, `.nojekyll`).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then **Save**.
4. After a minute your game is live at `https://<your-username>.github.io/<repo-name>/`.
5. On a phone, open the link and use **Add to Home Screen** to get an app-style icon.

## Notes
- Uploaded face photos stay on the device; they are never sent anywhere.
- The title font loads from Google Fonts (falls back to Impact if offline).
- Contains cartoon violence and crude language. Not for young children.

## License
Add a license of your choice (e.g. MIT) before publishing.
