---
name: making-presentations
description: Use when someone asks for a deck, slides, a pitch, a presentation or a one-pager - for a client, a prospect, investors or a partner, often "with their logo beside ours" - or wants an existing deck changed, checked or exported to PDF. Not for screen mocks of a product (creating-screen-mocks) or for documents explaining how a system works (making-explainers).
---

# Making presentations

**Announce at start:** "I'm using making-presentations — I'll agree the slide messages with you before I draw anything."

A deck exists to get one decision from one audience. Each slide carries one message, which is
its title, and one picture that proves it. The house style, the template, the client logos and
the check live in the kit of the company's documents repository; this skill is the process
around them, and the kit's `kit/presentation/GUIDE.md` holds the rules of the look.

## 1 · Find the documents repository

The default clone is `~/Projects/swisper-docs`; you know it by `kit/new.py` and
`tools/docs-save`. If it is not there, ask where it is. Never write the deck anywhere else: the
library lists only what is saved in that repository. Read its `README.md` (how saving works) and
`kit/presentation/GUIDE.md` before the first slide.

## 2 · Ask before any slide

Ask in one message:

- **Who is in the room**: their role and what they already know.
- **The one decision** the deck should get from them.
- **The client** (or partner) whose logo goes beside ours, or none; and the meeting date if
  there is one.

If the user cannot name the decision, help them find it; a deck without one becomes a
brochure.

## 3 · Agree the slide list as messages

Write the deck as its titles first, each a full sentence the audience could repeat, with one
line on the picture that proves it:

```
1  Cover: <the deck's promise in one sentence>
2  <the problem, as a sentence>               picture: where the time goes today
3  <how it works, as a sentence>              picture: the flow in four steps
4  Up to <relative figure> <the benefit>      picture: before and after, to scale
5  <the next step> decides <the decision>     picture: the timeline and the ask
```

Show it and wait for agreement; it is the cheapest place to change the deck. A title that names
a topic ("Benefits", "Architecture") is not a message yet: rewrite it before drawing.

## 4 · Start the deck from the kit

```bash
cd ~/Projects/swisper-docs
python3 kit/new.py presentation --topic <topic-slug> --title "<cover title>" \
    --description "<one line for the library>" --client "<client name>"
```

Leave out `--client` when there is none. If `kit/new.py` says the kit has no logo for the
client, get the client's own SVG and add it as `kit/clients/README.md` says, or ask the user for
the file. Never draw, trace or recolour a client's logo.

## 5 · Draw

- One file per slide, copied from the closest example slide; list it in `slides.js`. Rewrite or
  delete every example slide.
- The picture first, drawn by hand as SVG with the kit's classes. No Mermaid, no screenshot of a
  diagram tool, and nothing loaded from another site: the deck must open offline.
- Numbers: a benefit is a relative "up to" figure and the source line says it is our estimate.
  An absolute figure (hours, money, clients, banks) needs a named source the audience could be
  shown, such as a published report or the client's own data; someone's word on a call is not
  one. Never invent a figure to complete a picture, and never turn an unsourced absolute figure
  into a relative one: that is the same claim without its source. Leave it out, say so, and ask
  the user for the source.
- Leave `assets/` alone; a style one slide needs goes in that slide's `<style>`.

## 6 · Look at every slide

Take a 1920×1080 picture of every slide with the GUIDE's headless Chrome command, open each
picture and look at it, fix what is wrong, and take them again. A page that loads is not a
slide that works: look for titles over two lines, overlaps, cut edges, a missing logo, a figure
without its source line, and leftovers of the template. Then show the user the deck itself
(open `index.html` in their browser) or the pictures.

## 7 · Check and save

```bash
python3 kit/check.py presentations/<topic>/deck        # exit 0 before saving
tools/docs-save -m "presentations: <what changed>" presentations/<topic>/deck
```

The status in `index.html` stays `draft` until the user agrees the deck; then set it to
`current` and save again. Save only with `tools/docs-save`; never commit, branch or push in the
documents repository by hand. A saved deck appears in the library at `swisper.ai/employees/`.

## 8 · When it is sent

```bash
tools/docs-sent --client "<client name>" presentations/<topic>/deck
```

This records which saved version the client received. When the client needs a file, make the
PDF with the GUIDE's print command and page through it before sending.

A one-pager follows the same steps with a single page; the GUIDE's "A one-pager" section says how
it becomes one self-contained file.

## Red flags

These thoughts mean stop and go back a step:

- "The user is in a hurry, I'll skip agreeing the slide list." Drawing the wrong deck costs more.
- "A round number will do until they give me the real one." It will be presented as real.
- "Our CEO said 12 hours, so I'll show it as 'up to a quarter of the week'." A relative figure
  made from an unsourced one is still unsourced.
- "The client's logo is on their website, I'll link to it." The deck then breaks offline and
  fails the check; copy it into the kit.
- "It renders, so it's done." You have not looked until you opened every picture.
- "I'll reuse the deck we made for another client." Then search every slide for the old
  client's name and logo before anyone sees it.

This skill's repository is public: client names, logos, decks and internal examples go in the
documents repository's kit, never in a skill or its examples.
