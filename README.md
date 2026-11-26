# My personal website

A simple personal website made of plain files: no installs, no build step, no server.

```
personal-website/
├── index.html    ← all the text on the site lives here
├── styles.css    ← colours, fonts, layout
├── script.js     ← small extras (mobile menu, fade-in animations)
├── images/       ← your photo, project screenshots, social image
└── README.md     ← this guide
```

---

## 1. Open the site on your computer

1. Open **Finder** and go to the `personal-website` folder (it's in your home folder, next to `My project`).
2. **Double-click `index.html`.** It opens in your web browser.
3. After you change a file and save it, go back to the browser and **refresh** (⌘ + R on Mac, Ctrl + R on Windows) to see the change.

That's it. The site works fully offline.

> **Tip:** Edit the files with a free code editor such as [Visual Studio Code](https://code.visualstudio.com/). You can open the whole folder with *File → Open Folder…*.

---

## 2. Your project on GitHub

This folder is already connected to your GitHub repository:
**https://github.com/laura-mqt/personal-portfolio**

### Sending changes to GitHub (every time you edit)

Use the **GitHub Desktop** app:

1. Open GitHub Desktop. At the top-left, **Current Repository** should say `personal-portfolio`.
2. Your edited files are listed on the left under **Changes**.
3. In the **Summary** box at the bottom-left, write a few words about what you changed, for example `Update my bio`.
4. Click **Commit to main**. This saves a snapshot on your computer.
5. Click **Push origin** at the top. This uploads it to GitHub.

When the top bar says **Fetch origin** and the left side says **0 changed files**, everything is uploaded.

---

## 3. Your live website (GitHub Pages)

The site is hosted for free by **GitHub Pages**, straight from your repository. No other account is needed.

### Turn it on (one time only)

1. Open **https://github.com/laura-mqt/personal-portfolio** in your browser.
2. Click **Settings** (top of the repository page), then **Pages** in the left menu.
3. Under **Build and deployment** → **Source**, choose **Deploy from a branch**.
4. Under **Branch**, choose **`main`** and folder **`/ (root)`**, then click **Save**.
5. Wait 1–2 minutes and refresh the page. A box appears at the top saying **"Your site is live at https://laura-mqt.github.io/personal-portfolio/"**.

### After that

Every time you click **Push origin** in GitHub Desktop, GitHub updates the live site automatically within a minute or two. To watch it happen, open the **Actions** tab on your repository page.

> The repository must stay **Public** for GitHub Pages to be free.

> **Moving to Netlify later?** The site works there as-is: import the repository, leave the build command and publish directory empty. Then replace `https://laura-mqt.github.io/personal-portfolio/` with your new address in the 4 places near the top of `index.html`.

---

## 4. Make it yours: where to edit

Open `index.html`. Every place you should change is marked with a comment that says **`EDIT ME`** or **`🖼 SWAP IMAGE`**. Use your editor's search (⌘ + F) to jump between them.

| What | Where in `index.html` |
|---|---|
| Browser tab title, Google description, social sharing text | The `<head>` block at the very top |
| Your initials in the top-left | `<a class="logo" …>YN</a>` |
| Name and one-line tagline | The **HERO** section |
| Bio (2–3 sentences) | The **ABOUT** section, `about-bio` |
| Skills | The **ABOUT** section: one `<li>` per skill, add or delete lines |
| Projects | The **PROJECTS** section: one `<li class="card">` block per project. Copy a whole block to add one. Change the name, description, link (`href="…"`) and the little tags |
| Jobs / education | The **EXPERIENCE** section: one `<li class="timeline-item">` per entry, newest first |
| Email and profile links | The **CONTACT** section. Change the email in **both** places on that line (`mailto:…` and the visible text) |
| Name in the footer | The `<footer>` at the bottom |

> When editing, change only the words *between* the tags. For example in `<h1 id="hero-title">Your Name</h1>`, replace just `Your Name`.

### Swap in your own images

1. Copy your image into the `images` folder. Use simple file names with no spaces, such as `profile.jpg`.
2. In `index.html`, find the matching `<img src="images/…">` and change the file name.
3. Update the `alt="…"` text so it describes the picture (this is what screen readers read aloud).

| Image | Placeholder file | Recommended |
|---|---|---|
| Your photo (hero) | `images/profile.svg` | Square, at least 800 × 800 px, `.jpg` |
| Project screenshots | `images/project-1.svg`, `-2`, `-3` | 16:10 ratio, about 1200 × 750 px, `.jpg` or `.png` |
| Social preview image | `images/og-image.png` | Exactly 1200 × 630 px, `.png` or `.jpg`. Keep the name or update it in the `<head>` (2 places) |
| Browser tab icon | `images/favicon.svg` | Open it in a text editor and change `YN` to your initials |

Tip: shrink big photos before adding them (for example with [squoosh.app](https://squoosh.app)). Under 300 KB each keeps the site fast.

### Change colours or fonts

Open `styles.css`. At the top there are two short lists of colours: the first is **light mode**, the second is **dark mode** (used automatically when the visitor's device is in dark mode). Change the `#…` values there and everything updates. `--accent` is the main highlight colour for links and buttons. Check that text stays readable, for example with [WebAIM's contrast checker](https://webaim.org/resources/contrastchecker/).

The site uses fonts already installed on every device, so there are no font files to add. If you want a specific font later, download it as `.woff2`, put it in a new `fonts/` folder, and ask for help wiring it up with `@font-face`.
