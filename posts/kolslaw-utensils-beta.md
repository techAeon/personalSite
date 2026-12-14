---
title: "Kolslaw Utensils: Free Prosecution Tools That Live in Word"
date: 2026-12-09
excerpt: I've been building small, free tools for the parts of patent prosecution that eat time without needing judgment. They now have a home at utensils.kolslaw.com, and they're open for beta testing.
---

Every patent practitioner has a list of tasks that take twenty minutes and zero judgment. Turning tracked changes into 37 CFR 1.121 markup. Checking that every claim is listed once, in order, with a status identifier that actually matches its markup. Writing "Claims 1–3 and 7 are amended" for the fortieth time this month. Hunting down the current version of the boilerplate paragraph everyone in the group is supposed to be using.

None of that is lawyering, but all of it has to be right — and none of it is where a practitioner's time should go.

For the past while I've been building tools for exactly that list. They're called **Kolslaw Utensils**, they're free, and as of today they have a proper home on the Kolslaw site at [utensils.kolslaw.com](https://utensils.kolslaw.com/).

## What's in the drawer

**TC Converter.** Converts Word tracked changes into USPTO amendment markup (underlining and strikethrough, or double brackets for short deletions) and back again. Check Statuses confirms that every claim appears once, in order, with a status label that matches its markup. From there you can push a clean or allowed claim set into a new document, and the Claim Status button writes the status paragraph for your remarks. Drop a `{{ClaimStatus}}` placeholder into your response template, and it fills that spot; run it again after the claims change and it updates the paragraph.

**Snippet Inserter.** Inserts your standard paragraphs from your own Word files or from a shared team library, with formatting kept and placeholders filled in. The library is just a folder of `.docx` files on any web server; the people who maintain it edit Word documents, nothing else. When a paragraph changes — because the law did — the pane flags it as updated, so nobody keeps pasting last year's version.

**USPTO Form Status Checker.** A small plugin for Acrobat and PDF-XChange that flags an outdated PTO/SB or PTO/AIA form when you open it, before it goes out the door.

**Claim Inspector** is next: an issues-only pane for antecedent basis, claim structure and wording. After that come drafting and filing helpers (EP-to-US claim conversion, claim counts and excess claim fees).

## Why build these at all?

The established claim tools are good at what they do. But most of them are paid, and most of them are Windows desktop installs. That's a real limitation in a profession where more and more of us draft on a Mac, or in Word on the web, or on whatever machine the firm handed us.

Utensils are Office add-ins, so the Word tools are built for Word on Windows, Mac and the web. Three design rules follow from where I sit as a practitioner:

**Your documents stay in Word.** The tools work on the document in front of you. There's no upload, no account and no server holding your claims. If you report a bug, the report carries diagnostics, not document text, unless you choose to paste an example yourself.

**Deterministic, not generative.** These tools follow rules you can read. The same input gives the same output every time, which is what you want for anything that ends up in a filing.

**Free, with no upsell.** No subscription, no login, no "pro" tier. The code is public on [GitHub](https://github.com/techAeon/kolslawUtensils).

## Honest notes on maturity

This is a beta, and I mean that literally. The logic has automated tests behind it, but the tools haven't yet had the miles of real prosecution work that shake out the edge cases. They're drafting aids: they can miss a problem or flag wording that's perfectly fine, and every result needs the same review you'd give a junior associate's first draft.

That's also why I'm putting them out now. If you try one and something breaks, looks wrong, or just annoys you, there's a feedback link in each pane. Small, specific reports — "the converter mangled a deletion inside a parenthetical" — are the most useful thing you can send me.

## Where this fits

Utensils lives under [Kolslaw](https://kolslaw.com/), my Pennsylvania firm, which these days is mostly a workshop for building legal tools. Utensils is what I build for the friction I see every day in prosecution.

It sits alongside two other things I'm building. [Pulverhorn](/posts/why-pulverhorn-keeps-three-drafts/) is a third-party preissuance submission service that helps practitioners and their clients get relevant art in front of the examiner within the USPTO's tight deadlines. Kollogue is a private forum for lawyers that surfaces trending lawyer stories for a wider audience. The common thread: let the software handle the parts that don't need judgment, so practitioners can spend their time on the parts that do.

[Install the tools](https://utensils.kolslaw.com/install/), try them on a document you know well, and tell me what you find.
