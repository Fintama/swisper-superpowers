---
name: making-explainers
description: Use when someone asks for an explainer, an overview, an architecture page, or a one-pager that explains how something works or what changes - "make an explainer about X", "explain this to the bank", "draw how it works", "write it up as a page". Not for slide decks (making-presentations) or product screens (creating-screen-mocks).
---

# Making explainers

**Announce at start:** "I'm using making-explainers: pictures first, in the house style."

An explainer makes one reader understand one thing. It is a single web page (or a small folder
of pages) in the Swisper brand that opens offline, with hand-drawn SVG pictures first and words
only for what a picture cannot say.

The look, the drawing classes and the writing rules live in the kit in the documents
repository, not here. This skill is the process; `kit/explainer/GUIDE.md` is the rulebook.

## Process

Make one todo per step.

1. **Find the documents clone.** Default `~/Projects/swisper-docs`; it has `kit/` and
   `tools/`. If it is not there, ask where it is. If the person has none, the Create page of the
   library at swisper.ai/employees/ says how to get it. Work from the clone's root.
2. **Read `kit/explainer/GUIDE.md` in full** before you write anything.
3. **Ask who reads it and what they must understand**, unless the request already says. One
   reader, one or two things to understand. Use the reader's words throughout.
4. **List the pictures before writing**: one line per picture, each with the claim it proves,
   2 to 6 per page. Tell the person the list and the reader you chose, then go on; they
   correct, they do not approve.
5. **Start the piece with the kit**, never by copying another explainer:

   ```bash
   python3 kit/new.py explainer --area <area> --slug <short-name> --title "<title>" --description "<one line>"
   ```

   `architecture` instead of `explainer` for a page about how a system is built. Add
   `--client "<name>"` when the piece is for one client. An unknown `--area` prints the list.
6. **Draw, then write**, as the guide says: each section starts with its figure; the caption
   starts with the claim in bold; at most about 450 words of running text per page; engineer
   detail in `<details class="dev">`.
7. **Take screenshots and look at them**, light and dark
   (`python3 kit/explainer/shots.py <folder>` and again with `--dark`). Open every picture.
   Fix overlaps, text outside its box, arrows through boxes, anything unreadable in dark.
   Repeat until each drawing says its claim without the text.
8. **Check**: `python3 kit/check.py <folder>` must print "ready to save". Fix what it names;
   never work around it.
9. **Show it** (open `<folder>/index.html` in the person's browser) and **save it**:
   `tools/docs-save -m "<what and why>" <folder>`. Saving a draft is fine. Never commit,
   branch or push in that clone by hand; `docs-save` is the only way in.
10. **When the person agrees**, set `<meta name="status" content="current">` and save again.
    Tell them it appears in the library at swisper.ai/employees/ within minutes.
11. **After it is sent to a client**: `tools/docs-sent --client "<name>" <folder>`, so the
    library shows what the client received.

## Red flags: stop and fix

- Mermaid, or any diagram library or generated diagram. Draw the SVG by hand.
- A font, stylesheet, script or picture from another site (a font service, a CDN). The piece
  carries its own copy of everything.
- A literal colour (`fill="#…"`, `style="…"`) in a drawing; it breaks the dark theme.
- Text before the first picture of a section, or three paragraphs in a row.
- A file in the piece's `assets/` edited by hand. Change the kit instead, as the guide says.
- "Done" without having opened the screenshots in both themes.
- File paths or class names in the running text, outside `<details class="dev">`.
