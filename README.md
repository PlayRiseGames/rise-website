# Rise Website

A responsive, multi-page static website for Rise. Built with HTML, CSS and vanilla JavaScript so it can be hosted free with GitHub Pages.

## Files
- `index.html` — homepage
- `games.html` — Rise games
- `updates.html` — announcements and development updates
- `about.html` — about Rise
- `support.html` — support form page
- `styles.css` — shared styling and responsive layouts
- `script.js` — mobile navigation, reveal animations, current year
- `assets/` — supplied Rise logo and Tapping Simulator artwork

## Support form
The Support page embeds the Google Form link supplied for Rise. It also includes a fallback link to open the form in a new tab. If Google Forms blocks embedding for this form, use the fallback link or replace the iframe `src` with the embed URL from Google Forms (**Send → <> Embed HTML**).

## Add the Roblox game link when it is ready
The game is currently in development, so the Games page intentionally shows "Coming soon" instead of a broken link. When the public Roblox experience URL is available, replace the `.coming-soon` text and disabled button in `games.html` with a link:
```html
<a class="button button-primary" href="YOUR_ROBLOX_GAME_URL" target="_blank" rel="noopener">Play on Roblox <span>↗</span></a>
```

## Add a game update
In `updates.html`, replace the "First update coming soon" placeholder with an article like:
```html
<article class="update-card">
  <div class="game-label">TAPPING SIMULATOR [REMASTERED] · DEVELOPMENT</div>
  <h3>Your update headline</h3>
  <p>Write a short summary of what changed or what you're working on.</p>
  <small>MONTH DD, YYYY</small>
</article>
```
You can add multiple articles in newest-first order. If you want, we can later move updates into a simple data file to make publishing them easier.

## Publish with GitHub Pages
1. Sign in to GitHub as `PlayRiseGames`.
2. Create a new **public** repository named `rise-website` (or another name you prefer).
3. Upload the contents of this folder into the repository root. Make sure `index.html` is at the top level, not inside another nested folder.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then save.
7. Wait for the Pages deployment to finish. GitHub will show the published website address in Settings → Pages.

## Notes
- The website uses Google Fonts over the internet; it falls back to system fonts if they cannot load.
- No backend or secrets are needed. The support form is hosted by Google Forms.
- The site is mobile responsive and respects reduced-motion accessibility settings.
