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

## 2. Put the project on GitHub

You only need to do this once. After that, step 2c is all you need.

### 2a. Create an empty repository on GitHub

1. Go to [github.com](https://github.com) and sign in.
2. Click the **+** in the top-right corner, then **New repository**.
3. Give it a name, for example `personal-website`.
4. Choose **Public** or **Private** (both work with Netlify).
5. **Do not** tick "Add a README", ".gitignore" or "license". The repository must start empty.
6. Click **Create repository**. Leave the page open: you'll need the URL it shows, which looks like
   `https://github.com/YOUR-USERNAME/personal-website.git`.

### 2b. Send your files to GitHub (first time)

Open the **Terminal** app (press ⌘ + Space, type *Terminal*, press Enter) and run these commands one at a time.

Go into the website folder:

```bash
cd ~/personal-website
```

Turn the folder into a git project and save a first snapshot:

```bash
git init -b main
```

```bash
git add .
```

```bash
git commit -m "First version of my website"
```

Connect it to your GitHub repository (replace the URL with **yours** from step 2a):

```bash
git remote add origin https://github.com/YOUR-USERNAME/personal-website.git
```

Upload:

```bash
git push -u origin main
```

If GitHub asks you to sign in, follow the prompt. Terminal does **not** accept your normal GitHub password: either use a [personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) as the password, or install [GitHub Desktop](https://desktop.github.com/) / the [GitHub CLI](https://cli.github.com/) (`gh auth login`), which handle sign-in for you.

Refresh your repository page on GitHub: your files should be there.

### 2c. Every time you make changes later

```bash
cd ~/personal-website
```

```bash
git add .
```

```bash
git commit -m "Describe what you changed"
```

```bash
git push
```

---

## 3. Put the site online with Netlify

Netlify is free for personal sites. Once connected, **every `git push` updates your live site automatically.**

1. Go to [app.netlify.com](https://app.netlify.com) and sign up / log in. Choosing **"Sign up with GitHub"** makes the next steps easiest.
2. Click **Add new project** → **Import an existing project**.
3. Choose **GitHub**. If asked, allow Netlify to access your GitHub account. You can limit it to just the `personal-website` repository.
4. Pick your `personal-website` repository from the list.
5. On the settings screen:
   - **Branch to deploy:** `main`
   - **Base directory:** leave **empty**
   - **Build command:** leave **empty**
   - **Publish directory:** leave **empty** (or type `.`). This means "the root of the project", where `index.html` is.
6. Click **Deploy**. After a few seconds you'll get an address like `https://random-name-123.netlify.app`.

**Optional:**
- Rename the address under **Project configuration → Change project name** (for example `your-name.netlify.app`).
- Use your own domain under **Domain management**.

### Update the sharing links once you have your address

Social sites (LinkedIn, Slack, iMessage…) need a **full** web address for the preview image. In `index.html`, near the top, replace every `https://your-site.netlify.app` with your real Netlify address (there are 4), then push again (step 2c).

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
