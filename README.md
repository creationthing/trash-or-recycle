# Trash or Recycle

A yes/no game for practicing what actually belongs in the Southington, CT curbside
recycling bin. 78 items, one card at a time. Wrong answers go back into the deck and
come around again.

Static, self-contained, no build step, no dependencies, no analytics, no cookies,
no third-party requests. Progress is kept in the player's own browser (`localStorage`).

---

## What's in here

```
index.html                 the entire game — markup, styles, script, 78 illustrations
fonts/                     Big Shoulders Display + Public Sans, self-hosted (OFL 1.1)
favicon.svg                browser tab icon
apple-touch-icon.png       180×180, used for iOS "Add to Home Screen"
og-image.png               1200×630 link preview, for when you text her the URL
CNAME                      tells GitHub Pages the custom domain is kylegreen.art
.nojekyll                  skip Jekyll processing — faster, and never mangles anything
README.md                  this file
```

---

## 1. Put it in a repo

**Without the terminal:** go to <https://github.com/new>, name it `trash-or-recycle`,
set it Public, and create it. On the empty repo page click **uploading an existing
file**, then drag in everything from this folder.

> Two of the files start with a dot or have no extension — `.nojekyll` and `CNAME` —
> and Finder hides dotfiles by default. Press **⌘⇧.** in the Finder window to reveal
> them before you drag, or the custom domain won't stick.

**With the terminal:**

```bash
cd trash-or-recycle
git init -b main
git add -A
git commit -m "Trash or Recycle"
git remote add origin git@github.com:YOURNAME/trash-or-recycle.git
git push -u origin main
```

## 2. Turn on Pages

Repo → **Settings** → **Pages** → Source: **Deploy from a branch** → Branch `main`,
folder `/ (root)` → **Save**. First build takes about a minute. You'll get a
`yourname.github.io/trash-or-recycle` URL — check the game works there before you
touch DNS, so you're only debugging one thing at a time.

## 3. Point kylegreen.art at it

`kylegreen.art` is an apex domain, so it needs A records rather than a CNAME. At your
registrar's DNS panel, **delete any existing A, ALIAS, or CNAME record on `@` first** —
a leftover parking record is the single most common reason the site never comes up.
Then add:

| Type | Name | Value             |
|------|------|-------------------|
| A    | @    | 185.199.108.153   |
| A    | @    | 185.199.109.153   |
| A    | @    | 185.199.110.153   |
| A    | @    | 185.199.111.153   |

And these, so it also resolves over IPv6 (optional but free):

| Type | Name | Value                  |
|------|------|------------------------|
| AAAA | @    | 2606:50c0:8000::153    |
| AAAA | @    | 2606:50c0:8001::153    |
| AAAA | @    | 2606:50c0:8002::153    |
| AAAA | @    | 2606:50c0:8003::153    |

If you want `www.kylegreen.art` to work too, add one more:

| Type  | Name | Value                 |
|-------|------|-----------------------|
| CNAME | www  | `YOURNAME.github.io.` |

Back in **Settings → Pages → Custom domain**, enter `kylegreen.art` and Save. The
`CNAME` file in this repo already says that, so GitHub should pick it up on its own —
if the field is already filled in, you're done.

Wait for the green **DNS check successful**, then tick **Enforce HTTPS**. The
certificate is issued automatically and can take up to an hour; until it lands you may
see a warning page. That's normal, not a mistake on your end.

To confirm from the terminal:

```bash
dig kylegreen.art +noall +answer     # should return the four 185.199.x.153 addresses
```

**One thing to know:** a domain can only be attached to one GitHub Pages repo at a
time. `kylegreendesign.com` on your portfolio repo is untouched by any of this — these
are two separate domains on two separate project sites, which GitHub supports fine.

## 4. Send it to her

Text her <https://kylegreen.art>. The link preview will show the card artwork.

On iPhone, **Share → Add to Home Screen** puts a proper icon on her home screen. It
still opens in Safari — this is a normal web page, not an installed app — but she gets
a one-tap shortcut instead of hunting for a bookmark.

---

## Updating it later

Edit `index.html`, commit, push. Live in about a minute.

Her browser may hang onto the old copy for a while. A pull-to-refresh usually does it;
otherwise it sorts itself out the next day. If you make a change you need her to see
*right now*, rename the file reference — or just tell her to close the tab and reopen
the link.

### Where things live in `index.html`

- **The deck** — one `ITEMS` array near the top of the `<script>`. Each entry is
  `{name, note, recyclable, why, art}`. Adding an item means adding one object; nothing
  else needs to change, though the two places that say "78" in the intro copy are
  hardcoded and worth updating.
- **Colors** — CSS custom properties in three blocks at the top: `:root` (light), a
  `prefers-color-scheme: dark` block, and a `[data-theme="dark"]` block. Change a token
  once and it propagates.
- **The illustrations** — inline SVG strings on each item's `art` key, all drawn on a
  `0 0 120 120` viewBox against the constant pale "specimen plate" background, which is
  why they don't need light/dark variants.

### If you'd rather use Google Fonts than self-host

Delete `fonts/` and the `@font-face` block in `<head>`, and put this back in its place:

```html
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Big+Shoulders+Display:wght@700;800&family=Public+Sans:ital,wght@0,400;0,600;0,800;1,400&display=swap">
```

---

## Where the rules come from

- [Town of Southington / Tunxis Recycling curbside guide](https://www.southington.org/Highway,%20Parks%20Department/Recycling/Recycling_Guide.pdf) — the accepted and keep-out lists
- [Southington Land Trust: Can I Recycle It?](https://www.southingtonlandtrust.org/post/can-i-recycle-it-a-simple-guide-for-southington-residents)
- [RecycleCT Wizard](https://www.recyclect.com) — the town's own suggested tiebreaker for anything not on the list

Beverage cartons, clean aluminum foil, and paper egg cartons are deliberately **not**
in the deck: Southington's published guide doesn't name them either way, and guessing
would teach the wrong thing. Worth a call to the Highway Department if you want them
added.
