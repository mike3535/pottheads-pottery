[README.md](https://github.com/user-attachments/files/35583988/README.md)
# PottHeads Pottery website

Live site: https://pottheads-pottery.netlify.app

Every change you save here on GitHub goes live by itself in about a minute.
**Don't upload zip files to Netlify anymore** — GitHub is now the one place to make changes.

## What's in here

| File / folder | What it is |
|---|---|
| `pots.js` | The list of pots in the shop. **This is the only file you normally edit.** |
| `photos/` | The pot photos |
| `index.html` | The page itself (layout, text, contact form). Leave alone unless changing the wording. |
| `logo.webp` | The PottHeads logo |

---

## Add a pot

**1. Upload the photo**
1. Click the **photos** folder.
2. Click **Add file → Upload files**.
3. Drag in the photo. Give it a simple name with no spaces, like `pot6.jpg`.
4. Click **Commit changes**.

Photo tips:
- Use **JPG or PNG**. iPhone HEIC photos may not show in browsers. On iPhone, Settings → Camera → Formats → "Most Compatible" saves JPGs.
- Portrait (taller than wide) photos look best. The shop shows them in a 4:5 frame.

**2. Add it to the list**
1. Go back to the main page and click **pots.js**.
2. Click the **pencil icon** (top right of the file) to edit.
3. Copy one of the existing pot lines, for example:
   ```
    {name:"Olive Speckle Mug", type:"mug", size:"", price:10, desc:"Speckled olive glaze over a raw clay foot, with a comfy handle.", photo:"photos/pot1.jpg", sold:false},
   ```
4. Paste it on a new line **just above** the final `];`
5. Change the details:
   - `name:` the pot's name, inside the quotes
   - `size:` e.g. `"4 in tall"`, or leave as `""` to show "Handmade"
   - `price:` just the number, no `$` or quotes
   - `desc:` one short sentence, inside the quotes
   - `photo:` `"photos/"` + the photo's exact file name, e.g. `"photos/pot6.jpg"`
6. Click **Commit changes**.

## Mark a pot sold

In `pots.js`, find the pot's line and change `sold:false` to `sold:true`. Commit.

It stays on the site greyed out with a "Sold" label (nice for showing past work), and it's removed from the contact form's pot list.

## Remove a pot completely

In `pots.js`, delete that pot's whole line — from `{name:` to the `},` at the end. Commit.

Optional: delete its photo from the **photos** folder (open the photo → **⋯** menu → **Delete file**).

## Change a price or description

In `pots.js`, edit the text on that pot's line and commit.

---

## Rules that keep the site from breaking

- Every pot line starts with `{` and ends with `},` — keep the comma.
- Text goes inside straight quotes `"like this"`. If a description needs a quote mark inside it, use `'` instead.
- `price` is a plain number: `price:10`, not `price:"$10"`.
- `sold` is `true` or `false`, no quotes.
- The list must end with `];` on its own line.
- The photo name in `pots.js` must match the file name exactly, including capitals (`Pot6.JPG` ≠ `pot6.jpg`).

**If the shop goes blank after a change**, there's a typo in `pots.js` (usually a missing comma or quote).
Open `pots.js` → **History** (top right) → open the last working version → copy its text back in, or just fix the line you changed.

## Contact form

Messages from the "Send message" form go to Netlify (Forms section of the dashboard) and are emailed to Rizza.nicholas7@gmail.com. To change that email, edit `CONTACT_EMAIL` in `index.html` and update the notification email in Netlify's Forms settings.
