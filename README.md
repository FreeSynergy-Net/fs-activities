# FreeSynergy Activities – data package

fs-activities is a **description-only program**: it holds no program code. What you did, and what others did in your objects, is already kept by the object host: its activity log and the versions of every object (the feed of one container by cursor, with the before-image of each change, in `fs-core-objects-host`). This program only describes how that history is shown: a timeline, newest first, filters, and the versions of one record.

## State

Earlier versions (up to 0.2.0) were a Rust program with an own index, a digest, a forget function and a window. All of that code is deleted: the rule is that a program repo holds descriptions, a manifest, texts, icon names, sample data and packaging only. Nothing was moved and nothing is kept usable; the last state with code is the commit `108028d6121e2eb8f5d44c2d7ff52670c4934f8e` of this repo. The old packages are obsolete.

**The description is not written yet.** The forms of the timeline need the module that serves the feed word of the host to a window (open card in [CHECKLIST.md](CHECKLIST.md)). Until then this repo is the place holder of the name and of the decisions below.

## Decisions kept from the old design

1. Local to the person: no sharing and no group view in this program.
2. Relationships and survey answers are never shown in a history (role privacy); sensitive objects never arrive.
3. Forgetting is real for the past only and a record keeps salted hashes of what was forgotten, never the readable text. This is a function of the object host (card), not of this program.
4. Who did it is empty until the person releases it.

## Licence and rules

Dual licensed `MIT OR Apache-2.0` (`LICENSE-MIT`, `LICENSE-APACHE`). `.fs-rules.toml` sets the coding rules the CI gate reads.

Written with the help of Claude (Anthropic).
