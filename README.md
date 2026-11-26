# Jabin Turin Tikly — portfolio

## Upload to GitHub Pages

1. Create or open the public repository `jabinturintikly.github.io`.
2. Extract the ZIP. Upload the contents (not the ZIP or an enclosing folder) to the repository root. Keep the `images/` folder intact.
3. In Settings → Pages choose Deploy from a branch → main → / (root), then Save.
4. The expected site URL is https://jabinturintikly.github.io/ after successful deployment.

## Files

- `index.html` — website content and links
- `style.css` — design, layout, responsive styles and animations
- `script.js` — theme toggle, mobile navigation, scroll animations and optional online images
- `images/portrait.jpg` — real portrait extracted from your CV
- `images/uttara-university-logo.png` — placeholder
- `images/gazipur-city-college-logo.png` — placeholder
- `images/bof-school-logo.png` — placeholder
- `images/marsun-cadet-school-logo.png` — placeholder
- `images/journal-logo.png` — placeholder
- `images/youtube-thumbnail.jpg` — placeholder
- `.nojekyll` — disables Jekyll processing

## Image replacements

The external image downloads were unavailable during packaging. All six artwork/thumbnail placeholders are clearly labeled, not official logos or an actual video thumbnail. Uttara University, journal artwork and the YouTube thumbnail additionally retain the original online URLs in `data-remote` attributes. If those images load successfully in the visitor's browser, they replace the fallback on screen.

To permanently use your own local artwork, replace the corresponding file in `images/` using exactly the same filename and file format. For Uttara University, journal and video, also remove the corresponding `data-remote="..."` attribute in `index.html`. Update the image's alt text to remove the placeholder note.

The YouTube video remains linked at https://youtu.be/i0d0vQPs3Mk.

## Edit the content

Open `index.html` in a text editor to edit the Ongoing Work section (id `ongoing`), education, experience, publications or links. Use `style.css` to customize colors and layout. No build tools or external JavaScript libraries are required. Open `index.html` in your browser for a local preview.
