# Peer-fumers

**From one perfume maker to another. Free for everyone, supported by its users.**

Peer-fumers is a perfume maker's notebook for the home bench: a library of aroma materials, formulas and accords in grams with dilutions and solvents, designs you can turn into a vial, an analysis with a hypothetical dry-down, IFRA Standards screening, stock and guided weighing, batches with labels, a notebook, and Learn pages that explain the why. It runs entirely on your own computer.

> *I make perfume as a hobby. By day I'm a researcher and I teach engineering at a university, so I built the tool I wanted at my own bench: exact numbers, a source for every value, and pages that explain the why. I hope it helps at yours.*
> — Giò

## Download

**Windows 10 and 11, 64-bit:** download `Peer-fumers-Setup-<version>.exe` from the [latest release](https://github.com/peerfumers/peer-fumers/releases/latest) and run it.

- It installs for your user only: no administrator rights, no Python, no account.
- The installer is not signed (a code-signing certificate is paid and would print a person's name), so Windows may show **Windows protected your PC** or say the publisher is unknown. That warning is about the missing signature, not about the program: choose **More info**, then **Run anyway**.
- Peer-fumers appears in the Start menu (and, if you keep the box ticked, on the desktop).
- To look around first, open **Settings > Data & backup > Open the demo**: a separate Peer-fumers with sample formulas and materials, clearly marked, that never touches your own archive.
- To upgrade, run the new installer over the old one. Your data stay where they are.

## Your data stay with you

- Everything is kept in your own folder, `%LOCALAPPDATA%\Peer-fumers`. Upgrading or uninstalling the program never touches it.
- While Peer-fumers runs, it makes a daily backup of your archive. In **Settings > Data & backup** you can choose the folder: another disk or a synchronised folder (OneDrive, Dropbox) also protects you from a broken disk.
- The program works offline and answers only to your own computer. It goes online only when you ask it to look up a material in open sources such as PubChem, Wikidata and ChEBI: it then sends the material's name or CAS number, nothing about you.
- Once a day at start-up it also asks this page whether a newer version exists, sending only the program's name and version. A new version shows a notice with a link here; nothing is downloaded or installed by itself. **Settings > Preferences > Updates** switches the check off.

## Using it

- Peer-fumers opens in a window of its own (Microsoft Edge or Google Chrome, without tabs or address bar). Close the window, or use **Quit** (the power icon), to stop it; a last backup is made first. **Settings > Preferences > Window** can choose a normal browser tab instead.
- To start your own archive, add materials one by one (**Find material** looks them up in open sources; **Find several materials** takes a whole list), or add the **Starter set** (offered on the Guide while the archive is empty, and in **Settings > Data & backup**): ten common aroma materials with working dilutions and a test formula.
- Peer-fumers opens on the **Guide**, which lists every function, what it is for and where to find it.
- **Share…** on a formula, accord, design or drop sketch makes a picture and a text for a post, or a file for another Peer-fumers. You decide how much: only the notes, the materials without amounts, or everything. The program sends nothing by itself.
- Many pages have a **?** that leads to the Learn page explaining the topic.

## Why "Peer"

A *peer* is an equal: Peer-fumers is made by one perfume maker for the others.

- **Free for everyone.** No paid version, no locked features, no account. Hobby and business use are both welcome, making and selling perfumes included.
- **Supported by its users.** Voluntary tips become new material cards (a material bought, smelled, measured and described, then given to everyone), new functions and new Learn pages.
- **A starter set that grows.** Every material bought or repaid with tips is smelled, measured and described, then added to the starter set that everyone receives with the next update.

If Peer-fumers helps you, you can leave a tip on [Ko-fi](https://ko-fi.com/peerfumers). Nothing is ever asked in exchange. Missing something? Write to [peerfumers@gmail.com](mailto:peerfumers@gmail.com), tip or no tip: every idea is read, and the useful ones for everyone come first.

## Licence

Peer-fumers is free of charge for everyone, businesses included, but it is not open source: see [LICENSE.txt](LICENSE.txt) (PolyForm Strict License 1.0.0 with an additional permission for any use). It may not be modified or redistributed. Your archive and everything you create with it are yours.

IFRA screening, typical use levels and analyses are aids, not a regulatory assessment, a certificate of compliance or a safety assessment.

Peer-fumers started from Perfumers Vault 14.1 (MIT) and has since been developed independently. Licences, origin and data attributions are on the in-app **Credits** page and in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Changes

See [CHANGELOG.md](CHANGELOG.md).
