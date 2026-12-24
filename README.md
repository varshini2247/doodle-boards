# Doodle Boards

**A cosy planning whiteboard that looks the way you want it to.**

Doodle Boards is one big open page for planning anything: sticky notes, flowchart steps you tick off, wobbly arrows, checklists, pictures, stickers and freehand drawing. You pick your own colours and your own vibe (cute, scrapbook, classy, editorial, bookish, technical, or clean and minimal), and the whole app changes to match.

It's a single HTML file. There's nothing to install and no account to make. It works offline, and everything you make stays private in your own browser.

> Think of it as a mini Milanote or Canva whiteboard that's just for you, with a built-in "what do I do next?" button.

---

## What it's for

- **Planning projects without overwhelm.** Break a big thing into small numbered steps. The **Next** button at the top always shows the first step you haven't ticked yet, so you never have to work out where you were.
- **Thinking out loud.** Brainstorm boards, mind maps, messy notes, arrows everywhere. Tidy up later, or never.
- **Catching ideas.** The **Idea bank** on the home page holds every half-baked thought. Turn one into a full board when you're ready.
- **Planning content.** A video template lays out the making process, the script part by part (hook, body, re-hook, payoff, call to action), and picture cards for visuals.
- **Planning your week.** A checklist for each day, plus a top three.

It was first made by a content creator to plan videos and doodle animations, then opened up so anyone can make it their own.

---

## Get started in one minute

### Option 1: Use it online
Open the live version (link in the repo's **About** box, on the right of this page). The first time, it asks for your colours and your vibe. Then you're in. You can install nothing and still keep using it in that browser.

### Option 2: Download it and keep it on your computer
1. Click **[index.html](index.html)** above, then the **Download raw file** button (the arrow pointing down, top right of the file).
2. Double-click the downloaded file. It opens in your browser.
3. Pick your colours and vibe. Done.

Tip: in the app, **Backup → Download my copy** saves a version with your colours already baked in. Put it on your desktop and open it like an app.

### Option 3: Clone it (for coders)
```bash
git clone https://github.com/YOUR-USERNAME/doodle-boards.git
cd doodle-boards
open index.html          # macOS. On Windows: start index.html
```
No build step, no dependencies. Edit `index.html` and refresh.

---

## Make it yours

The first time you open Doodle Boards it asks three small things:

1. **Your name** (optional), so the home page says "Riya's Doodle Boards".
2. **Your colours.** Pick a ready-made palette, or paste your own hex codes, like `#FFF6E7 #BFB871 #B26575 #8E3D3C #FFCD8B`.
   - The first colour is the **paper** (the background). The other four are for notes, steps and arrows.
   - Paste fewer than five and it makes the rest to match. Paste a list in any format; it finds the hex codes.
   - A dark first colour gives you a dark mode.
3. **Your vibe.** This changes fonts, shapes, shadows and the paper pattern:

| Vibe | Feels like |
|---|---|
| **Cute** | Bubbly handwriting, washi tape, wobbly shapes, dotted paper |
| **Scrapbook** | Marker titles, cut-and-stick, doodled arrows |
| **Classy** | Elegant serif, soft shadows, calm and polished |
| **Editorial** | Magazine headlines, sharp edges, bold black lines |
| **Bookish** | Ruled notebook paper, index-card notes, old-library serif |
| **Technical** | Graph paper, monospace notes, crisp straight arrows |
| **Clean & minimal** | Breathing room, quiet lines, nothing extra |

Change any of it later with **Make it yours** at the top of the home page. Nothing on your boards is lost when you switch.

---

## The basics

| To do this | Do this |
|---|---|
| Add a sticky note | Double-click empty space, or tap **Note** |
| Type in something | Tap it once to pick it, tap again to type |
| Connect two things | Pick one, then drag one of its little dots onto the other |
| Make the next step quickly | Drag a dot onto empty space: a new step appears, already connected |
| Resize | Drag the small square in the corner |
| Move around | Drag empty space (or hold <kbd>Space</kbd> and drag) |
| Zoom | Pinch, or <kbd>Ctrl</kbd>/<kbd>⌘</kbd> + scroll, or the + / − buttons |
| Pick lots of things | <kbd>Shift</kbd> + drag on empty space |
| Undo / redo | <kbd>⌘Z</kbd> / <kbd>⌘⇧Z</kbd> (<kbd>Ctrl</kbd> on Windows) |

The full guide, with every tool and lots of ways to use it, is in **[docs/GUIDE.md](docs/GUIDE.md)**.

---

## Your data is yours

- Everything is saved **in your browser, on your device** (using IndexedDB). Nothing is uploaded anywhere. There's no server, no tracking, no account.
- Because of that, clearing your browser's site data will clear your boards too. Use **Backup → Save a backup** now and then. It saves one `.json` file with all your boards, ideas and pictures. **Bring back a backup** restores it on any computer.
- Boards don't sync between devices by themselves. Move them with a backup file.
- The only thing loaded from the internet is the fonts (from Google Fonts). Offline, it falls back to fonts already on your computer.

---

## Works in

Recent versions of Chrome, Edge, Safari and Firefox, on computers, tablets and phones. Touch, mouse and Apple Pencil all work. Private or incognito windows don't keep your boards after you close them.

---

## FAQ

**Can I use it on my phone?** Yes. It works best on a tablet or computer because the page is big, but phones are fine for quick notes and ticking steps.

**I opened it in a different browser and my boards are gone!** They're still in the first browser. Each browser keeps its own boards. Save a backup in the first one and bring it back in the second.

**Can my friend use it too?** Yes. Send them this page, or use **Backup → Download a fresh copy** and send them the file. It will ask them for their own colours.

**Can I change the templates?** Yes, if you're comfortable with a little code. Templates live in the `TPL` object inside `index.html`. See [docs/GUIDE.md](docs/GUIDE.md#for-tinkerers).

---

## Contributing

Ideas and fixes are welcome. Open an issue to suggest something, or a pull request if you've built it. Please keep it one friendly file with no build step.

## Licence

[MIT](LICENSE). Use it, change it, share it.
