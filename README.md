# Portfolio v4 — single-file deploy

Everything is inlined into `index.html`. No build step.

## Vercel
1. `npx vercel login` (first time only)
2. From inside this folder: `npx vercel --prod`
3. Prompts: link to existing project → **N** · directory → Enter · modify settings → **N**

## Netlify
Drag this folder onto https://app.netlify.com/drop

## GitHub Pages
Commit `index.html` to the repo root, then Settings → Pages → deploy from branch.

Needs internet at runtime only for the live GitHub contributions graph. Fonts, images and all scripts are inlined.

## Editing
- Projects, the tool list and the GitHub username are at the top of the last `<script>` block in `index.html` (`PROJECTS`, `STACK`, `GH_USER`).
- Colours and type are CSS variables under `:root` at the top of the `<style>` block. The pixel-art sky palettes (dawn, midday, dusk, night) are the `PAL` object at the top of the script.
- The command menu (Ctrl/⌘ K) builds itself from `PROJECTS`, so new projects appear there automatically.
- **Mongolian text:** every translated element carries its Mongolian version in a `data-mn="…"` attribute right next to the English. Project text is `descMn` / `hiMn` in `PROJECTS`. Text built in JavaScript uses `tr('English', 'Монгол')`.
- **CV:** replace `cv.pdf` to update the download.
- **Link preview:** `og.png` is the image shown when the site is shared. The address `https://deploy-v4-wine.vercel.app/` is written into the `<head>`; change it there if the domain changes.

## Files to deploy
`index.html`, `cv.pdf` and `og.png` must all be in the deployed folder.

## Local preview
`npx serve -l 3000 .` then open http://localhost:3000 (there is no `npm run dev`).
