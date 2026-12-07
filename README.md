# Ramagiri Vivekananda Chary — Portfolio

A responsive, futuristic purple-gradient portfolio website built with plain HTML, CSS and JavaScript.

## Files

- `index.html` — page content and sections
- `style.css` — responsive layout, gradients and styling
- `script.js` — mobile navigation, profile photo preview and reveal effects

## Preview locally

1. Download or extract this folder.
2. Open `index.html` in a browser.
3. To add your photograph, use **Upload your photo** in the profile card. The preview is local to that browser session; it is not automatically saved into the website files.

## Add your photo permanently

For a photo that appears to every visitor:

1. Put your chosen image in this folder and name it `profile.jpg`.
2. In `index.html`, find the profile image element:
   `<img id="profilePhoto" alt="Ramagiri Vivekananda Chary" hidden>`
3. Replace it with:
   `<img id="profilePhoto" src="profile.jpg" alt="Ramagiri Vivekananda Chary">`
4. Remove the `hidden` attribute from that image and add `hidden` to the `div` with `id="avatar"`.
5. Upload `profile.jpg` along with the other files to GitHub.

Choose a clear, professional photo. Avoid uploading sensitive documents or personal information.

## Publish using GitHub Pages

1. Create a GitHub repository named `vivekanandachary.github.io` (or use an existing portfolio repository).
2. Upload `index.html`, `style.css`, `script.js`, and your optional `profile.jpg` to the repository's root.
3. Open the repository on GitHub in a browser.
4. Go to **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then save.
7. Wait for GitHub Pages to publish and open the URL shown in the Pages settings.

## Before publishing

- Add the individual repository URLs for PricePulse and Fraud Detection in `index.html` when you have them.
- Confirm the college's full official name if you want to expand “GIOE”.
- Add verified course/certificate names and dates if available.
- The current project summaries are intentionally concise and based on the information supplied; edit them to match the exact features in your repositories.
- The contact email and social links are included as supplied.

## Customization

Search in `style.css` for purple color values such as `#a855f7`, `#8b5cf6` and `#6d28d9` to adjust the accent palette.
