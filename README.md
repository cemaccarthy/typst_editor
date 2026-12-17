# typst editor

A [Typst](https://typst.app) writing app for iPad, styled like a terminal. It's a single `index.html` file that you can add to your home screen.

It's a sibling of **mdnotes**: the same look, themes, sounds, sidebar, GitHub syncing and shortcuts, but every note is a Typst document (`.typ`). Write mode has Typst syntax highlighting, and Read view and PDF export are typeset by the real Typst compiler, running in the browser.

Your documents live in **a GitHub repository you own**. Every folder in the repository is a folder in the app, and every `.typ` file is a note. The app keeps a working copy so it opens quickly and works offline. Changes are committed back to GitHub automatically.

---

## Setting up

### 1. Create a repository for your documents
On github.com, create a new **private** repository, for example `my-typst`. It can be empty, or it can already contain `.typ` files and folders.

> Use a separate private repository for your documents. The repository that hosts the app on GitHub Pages is public.

### 2. Create an access key
1. Go to **Settings → Developer settings → Personal access tokens → Fine-grained tokens**, then select **Generate new token**.
2. Under **Repository access**, choose **Only select repositories** and pick your documents repository.
3. Under **Permissions → Repository permissions**, set **Contents** to **Read and write**. Nothing else is needed.
4. Generate the key and copy it. It starts with `github_pat_`.

### 3. Link it in the app
1. Open typst editor and tap **link github repository**. This opens **Settings → GitHub**.
2. Paste the **access key**, then enter the **repository** as `owner/name`. Suggestions appear once the key is pasted.
3. Optional: **Branch** sets which branch to use. Leave it empty for the default branch.
4. Optional: **Folder in repository** sets which folder acts as the master folder. Leave it empty to use the whole repository.
5. Tap **Link repository**.

If the repository is empty, the app offers to add the **guide notes** (a welcome note and a *Typst field guide*). You can also add them later from Settings → GitHub.

### More than one repository
- Up to **three** repositories can be linked at once, for example *work*, *personal* and *school*.
- When you add one, give it a **name**. Change it later with **Rename** in Settings → GitHub.
- Leave the access key empty when adding another, and the saved key is used. One fine-grained key can cover several repositories.
- **Switching** (Settings → GitHub → **Open**) saves the repository you're leaving first. Each repository keeps its own offline copy and remembered places.
- **Remove** forgets a repository on this device. Its documents stay on GitHub.

typst editor keeps its data under its own names, so it can be hosted on the same `github.io` site as mdnotes without either app touching the other's notes or settings.

---

## How documents map to the repository

| In the app | In the repository |
|---|---|
| A folder or subfolder | A folder. An empty one gets a hidden `.gitkeep` file. |
| A note | A `.typ` file. New notes ask for a file name first. |
| Rename / move / delete a note | The file is renamed, moved or removed (recoverable from history). |
| An image you add | A file in `assets/`, inserted as `#image("/assets/…", alt: "…")`. |
| Pins, manual order, created/edited dates | `.typst-editor.json` at the top of the master folder. |

The **repository root is the Typst project root**, so absolute paths work the same as on a computer: `#include "/chapters/intro.typ"`, `#image("/assets/figure.png")`, `#read("/data.csv")`. Other files in the repository (`.bib`, `.csv`, images, other `.typ` files) are available to the compiler. Folders whose names start with `.`, and `assets/`, are hidden from the sidebar.

---

## Saving and syncing

- **Automatic (default):** changes are committed a few seconds after you stop typing, or when you leave the app. **Settings → GitHub → After a pause of** sets the delay, from 2 to 30 seconds.
- **Manual:** turn off **Save to GitHub automatically**, then press **⌘S** or tap **Save to GitHub now**.
- **Pulling changes:** edits made elsewhere are picked up when the app opens, when you return to it, every two minutes while it's open, and whenever you save.
- **Offline:** keep writing. The status bar shows `offline · N waiting`.
- **Conflicts:** if a note was changed in the app and elsewhere before syncing, both versions are kept; yours is saved alongside as `Name (conflict).typ`.

---

## Reading and PDFs

- **Read view** (⌘E) compiles the note with Typst and shows the result.
  - By default it's a single flowing page that fits the pane and uses the current theme's colours. Your own `#set page(…)` and `#set text(…)` rules still apply.
  - **Settings → Editor → Show as pages** shows real pages instead, exactly as they'll print, using the PDF settings.
  - Errors and warnings are listed at the top with their line numbers. Tap one to jump to it in Write mode.
  - **Zoom:** pinch on a trackpad (including the iPad's Magic Keyboard or any iPad trackpad) or touch screen, or hold **Shift** and scroll up (in) or down (out) with two fingers on the trackpad or with a mouse wheel. The document stays sharp from 50% to 500%, zooms around your fingers or pointer, and scrolls sideways when it's wider than the pane. A badge in the top corner shows the zoom; tap it to go back to 100%. Each note keeps its own zoom until the app is reloaded, and PDFs aren't affected.
- **PDF export** (⌘⇧P, or the PDF button) typesets one or several notes with Typst. Settings → PDF sets paper, margins, fonts, size, colours, code style, a rule under headings and a footer. Your document's own `#set` rules take precedence.
- Typst (the compiler, about 10 MB, plus its fonts) is downloaded from jsDelivr the **first time** you open Read view or export a PDF, then kept on the device, so later use works offline.
- Built-in fonts: Libertinus Serif, New Computer Modern, Inria Serif, DejaVu Sans Mono and the maths fonts Typst ships with.
- **Google Fonts:** name any [Google Font](https://fonts.google.com) and it's used, e.g. `#set text(font: "Roboto")` or `#set text(font: ("EB Garamond", "Libertinus Serif"))`. The first time a family is used, its files are downloaded (from Fontsource via jsDelivr) and kept on the device, so it works offline afterwards. To keep downloads small, the app fetches regular and bold, plus any weight the note names (`weight: "medium"`, `weight: 300`), each upright and italic, with Latin characters, plus Greek, Cyrillic or Vietnamese when the text uses them. A name that isn't a Google Font shows a warning at the top of Read view. Fonts named only inside a package aren't fetched; name the font in your note.
- **Packages** from [Typst Universe](https://typst.app/universe) work the same as on a computer: `#import "@preview/syntree:0.2.1": syntree`. A package is downloaded the first time a note uses it (from packages.typst.org, or from the `typst/packages` repository on GitHub if that can't be reached), along with any packages it uses, and kept on the device, so it works offline afterwards. If a download fails, the reason shows at the top of Read view; it's tried again when you're back online.
- The app runs **Typst 0.15.1** (typst.ts 0.8.0-rc4). Packages have to work with that version; one written only for an older or newer Typst may stop with an error from inside the package.
- Drawings that need the page's height, such as movement arrows over a syntax tree with `larrow`, work in Read view too: such a note is typeset on a tall sheet that is then trimmed to the content. On dark themes, anything a package draws in plain black (CeTZ's default) is shown in the theme's text colour; PDFs keep the real colours.

---

## Writing

See the **Typst field guide** note and **ⓘ** in the top bar. Highlights:

- Write mode highlights Typst markup, code (`#let`, `#set`, `#show`, function calls, strings, numbers with units), maths (`$…$`), labels, references, comments and raw blocks; every line of a ```` ``` ```` block is tinted.
- `*`, `_`, `` ` ``, `$`, brackets and quotes close themselves, and ```` ``` ```` creates a raw block.
- In a list (`-`, `+`, `1.`, or `/ term:`), Return starts the next item; Return on an empty item ends the list. **Tab** / **Shift-Tab** indent and outdent.
- **⌘B** wraps in `*strong*`, **⌘I** in `_emphasis_`, **⌘U** in `#underline[…]`, **⌘⇧X** in `#strike[…]`.
- The bar above the editor has **Photo** (insert an image) and **Link** (insert `#link("…")[…]`).
- ⋯ menu: **Copy Typst source**, **Export as .typ**.

## Shortcuts
`⌘K` search · `⌘E` write ⇄ read · `⌘⇧F` full screen · `⌘S` save to GitHub · `⌘B` strong · `⌘I` emphasis · `⌘U` underline · `⌘⇧X` strikethrough · `⌘⇧P` PDF

## Privacy and security
- The access key is stored only on your device. It can only reach the repositories you chose, and you can revoke it on GitHub at any time.
- The app talks directly to `api.github.com`; Typst itself runs on your device. The only other downloads are the Typst compiler and fonts (jsDelivr) and any `@preview` packages you import.

## If it won't open
The app shows **Loading typst editor…** from the very first moment. After 5 seconds a **Reload** link appears; after 8 seconds a screen explains what went wrong with **Reload** and **Start fresh** buttons. Your documents are in GitHub, so starting fresh only loses the offline copy and unsynced changes.
