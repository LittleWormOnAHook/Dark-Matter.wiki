# About This Manual


This is the **running player manual** for *Dark Matter: Genesis*. It grows as the game grows. Version 1.0 covers **combat**: fighting, reading enemies, Momentum, finishers, the Sick Stick, weapons, elements, skills, upgrades, companions and the creatures and factions you will meet. Later versions will add exploration, building, crafting and the rest of Genesis.

> **Status:** The combat system in this manual is **in planning and not yet built**. Everything here describes the intended design. Every number (seconds, percentages, stun lengths) is a **starting value** and will be tuned as the game is balanced. All images are **concept art, not final**.

## Changelog

| Version | Date | Chapters | Notes |
|---|---|---|---|
| 1.0 | Sep 30, 2026 | Combat chapters | First edition. Combat basics, reading enemies, Momentum & Overdrive, finishers, Sick Stick, weapons, elements, body damage, environment & stealth, skill tree, weapon upgrades, companions, party & co-op, enemies & factions, tips, glossary, quick reference. |

## How to add to this manual

This manual is built from one Markdown file, so adding to it is quick:

1. Open `manual/DMG_Player_Manual.md` in any text editor.
2. Add a new chapter as a top-level heading (`# Chapter Name`). Each top-level heading starts on a new page in the Word/PDF manual and becomes its own wiki page.
3. Optionally add a line `<!-- page: Chapter-Name -->` directly under the heading to choose the wiki page name.
4. Use `##` and `###` for sections. Bullets, numbered lists, tables, bold/italic and quotes (`> **Tip:** ...`) are all supported.
5. Put new images in `manual/images/` and reference them as `![Caption](images/file.png)`, followed by an italic caption line.
6. Add a row to the changelog table above, bump `version:` at the top, and run `python3 manual/build_manual.py`.

The build regenerates the Word master, the PDF and the wiki pages in one step. You can also edit the Word file directly, since it uses real heading styles and an automatic table of contents (right-click the contents and choose **Update Field**). Markdown stays the recommended source, though, so the wiki stays in sync.

---

[Home](Home) · [Welcome to Genesis Combat →](Welcome)
