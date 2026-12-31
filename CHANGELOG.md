# Changes

## 0.24.0

- **Share… decides with you how much to show.** For a formula, an accord, a design or a drop sketch choose *Notes* (only the pyramid), *Materials* (no amounts) or *Everything*. It opens on Notes and remembers your choice for each recipe.
- **A picture and a text for your post:** portrait or landscape, light or dark, and for the notes a style (Stained glass, Glow, Bands or Ink), to save or copy, with a short text (it counts characters the way X does), a long one, one for forums and an image description. You can edit all of them.
- **Send a recipe to another Peer-fumers** as a text to paste in any message or as a file. Designs and drop sketches can now be shared too. *Import shared* reads the pasted message or the file and shows what will change first.
- **Your signature:** an optional name in Settings › Preferences. A recipe you receive says who made it (*by Anna*); once you change it, it says *Based on Garden by Anna*, and the credit follows it into copies, designs and vials.
- **Share a material card,** value by value: what you wrote yourself is ticked, what comes from other sources is not and travels with its source. Prices, stock and suppliers never leave. On arrival you choose which values to take, with Undo.
- **Dilutions count in your stock:** a vial counts for the neat material it holds (20 g at 10% are 2 g) in the list, on the card, in *To reorder* and in the Dashboard.
- **Stock count by material:** bottles and vials together, with the neat material in each and in all. *Add a dilution* records a vial you find on the shelf, taking nothing from stock.
- **A stronger vial when you need it:** when a formula or a batch needs a dilution you do not have, and there is not enough material, it is taken from a stronger vial in the same solvent and completed with solvent. The batch tells you how much to weigh.
- **Make a dilution, from the calculator to the shelf:** choose the material and the bottle to fill, write what you really weighed and the solvent follows. One click records the vial, takes what you used from stock and remembers the empty bottle. It can start from a stronger vial too.
- **All your materials in one file:** *Export all materials* saves every card with its sources, and stock and prices if you want, without any formula. *Import materials* brings them into another Peer-fumers: you see what is new, what fills a gap and what is different, choose what to keep, and can undo it.
- **Live analysis in formulas and accords,** as in Designs: the pyramid, the families, the dry-down, the missing data and IFRA beside the table, following every saved change. On wide windows it is there from the start; on narrow ones the *Live analysis* button opens it. Hide it and it stays hidden.
- **One colour for each stage of the pyramid** everywhere: formulas, analysis, designs, material cards and Learn. Green is always Top.
- **Pictures in the Notebook:** add, drop or paste them in a page. They are made smaller, and hidden data such as the place and the camera are removed. A click shows them large.
- **The Notebook knows your designs:** a page can belong to a design and remembers which version it is about; [[name]] links designs too, and a design lists its pages and those of its vials.
- **Backups with pictures:** the automatic backup copies each picture once, in a `pictures` folder beside the daily files. Export archive gives a .zip when pages have pictures, and Restore reads both kinds. Settings › Data & backup says if a picture is missing and helps to find it.
- **A new Guide page:** what is new in each version, the path of the work in five steps, larger text, and what the tips are used for. With an empty archive it shows the first steps.
- **Thanks to:** the Credits page opens with the names of the people who help Peer-fumers, only with their permission. It is one click away, from the top bar, the Guide and the Dashboard.
- **Fixed:** "Include the formula's notes" had no effect when sharing. Material cards created from a shared formula recorded their data as entered by hand; now they name who sent them. Material cards exported as JSON by some earlier versions were refused. The vials on a material card are listed from the strongest to the weakest, not as text.
- Your archive is upgraded at the first start (schema 31), after the usual safety copy. Version 0.23.0 cannot open an upgraded archive.

## 0.23.0

- **Design history:** every Save of a design is kept. The new History tab lists each version with its date, what changed from the one before and the vials made from it; give a version a name ("more amber") to find it again.
- **Look at an old version** with its live analysis, read only; **compare** any two versions material by material, with what they have in common; **restore** one as the newest version (nothing is lost) or **duplicate** it as a new design.
- Versions a vial was made from are recovered from the vials when you update, and cannot be deleted. Saving a design that did not change no longer makes a new version.
- **Estimated pyramid:** when the pyramid suggested from tenacity or vapor pressure differs from the card, a Use button sets it, marked as estimated, with Undo.
- **The old research engine is gone.** Find material, Find several materials and Find data replace it. Research saved by earlier versions can still be reviewed and applied; the Keller, Arctander and EPA data and the source directory are no longer part of the program. Importing your own source observations (CSV/JSON) stays in Settings › Data sources.
- **Materials grid:** a filter in every column header (tick values with their counts, empty or not, a range of numbers, text that contains), shown as labels above the grid. A View menu with ready views (Olfactory, Physical, Stock and prices, Use in formulas, Everything) and your own views, saved in the archive with their columns, sort and filters. Show all / Hide all in Columns; pyramid, families, tags and flags look as on the material card; Export view downloads what you see as CSV; the instructions are behind Keys.
- **From the analysis to the grid:** every analysis now ends with *Data behind this analysis*: which data the cards are missing, how much of the formula that is, and *Complete in the grid* to open the grid with only those materials and their columns first. A ready view *Analysis data* shows the columns the analysis uses.
- **Look up online:** the missing vapor pressures can be looked up in PubChem and Wikidata by exact CAS. You see each value with its source and a warning when it is estimated or far from room temperature; nothing is written until you apply, and Undo puts everything back.
- **Peer-fumers opens on the Guide**, the welcome page, and so do the logo and the name in the top bar; the Dashboard is one click away. With an empty archive the starter set is offered there too. In the Formulas menu, *Compose* is now *Compose, view, or edit*.
- **Material sources is hidden** for now: Find material, Find several materials and Find data on the card do its job. Nothing is deleted, and observations already recorded on a card can still be read there.
- **Two new Learn pages.** *Where to find data*: what to look for and where (vapor pressure, tenacity, odour, density, CAS, IFRA limits), with links to producer compendia, supplier pages, olfactory references, chemistry databases and research datasets, each one checked. *Scent vocabulary*: the Osmo families, descriptors, textures and sensations. Settings no longer has a Data sources tab: Find material and Find several materials are in Aroma materials › More.
- **Fixed:** Make it real with an amount that is not a whole number (for example 1.2 g) gave a server error.

## 0.22.0

- **Designs:** a design is now a thought experiment of its own (Formulas › Compose › Designs): the neat formula in parts, the form to weigh each material from (the usual one, a vial you own, or a dilution to make), a live analysis beside the table, IFRA screening, Inspire, Rescale, rows you can leave out, Duplicate design.
- **Make it real:** a design becomes a vial. Peer-fumers tells you what to weigh row by row and recalculates the plan after every weighing, even after a mistake; solvents come last.
- **Correct the vial** adds to a vial already made, and **Compare with** shows how far it is from the design it follows. **Copy as design** turns any formula into a what-if design; the formula is never changed.
- **Stock is deducted row by row** as you weigh (a switch turns it off). **Merge rows** joins repeated rows of a material.
- **Make batch** uses the same engine: each material weighed once, solvents last, the form to weigh from can be changed before you start, with a warning when the bottle is nearly full.
- **Find several materials:** paste a list of names or CAS numbers, for example a supplier's order, and create the cards you tick, each value with its source.
- **Guide:** a new page in the top bar lists every function, what it is for and where to find it. The logo leads to the Dashboard, which now shows your designs.
- **Clearer names and menus:** Materials › Aroma materials and Solvents; one New window for formulas, accords, designs and sketches; Delete is always the last item, in red, of the More menu.
- **A fuller start:** 17 new material families (62 in all, such as Honey, Vanilla, Roasted, Resinous, Coniferous, Urinous), 114 ready odor tags you can rename or delete, and tag suggestions as you type on a material card. Existing archives only gain what they lack.
- **Complete starter cards:** the ten starter materials now have their physical state, strength, impact, logP and, where open sources publish them, boiling point, flash point, density and vapour pressure, each with its source.
- **A clear IFRA notice:** Peer-fumers does not include the IFRA Standards; the Dashboard and the formula IFRA tab say how to download the official 51st Amendment with one click.
- Fixed: vapour pressures written as "8.68×10-2 mmHg" or "0.159 mm Hg" are read correctly.
- Your archive is upgraded at the first start (schema 29), after the usual safety copy.

## 0.21.1

- **Find material is simpler:** one box for a name or CAS number; what the open sources found appears as a card, each value with its source, and **Create material** makes the card. If you already have the material, it says so.
- **Learn in colour:** each section has its colour and each structure the colour of its family, in the index and on its page.
- **New versions are announced.** Once a day at start-up Peer-fumers asks this page whether a newer version exists, sending only its name and version. A new version shows a notice under the top bar, with a link to what is new and to the installer; nothing is downloaded by itself. **Settings > Preferences > Updates** switches the check off.
- **Status flags in English:** the flags Peer-fumers sets by itself are now *To complete*, *Estimated stock*, *To check* and *Home-made*. At the update your archive's flags get the new names, after the usual safety copy; the Italian names still work.
- **The demo is clearly marked** and opens from **Settings > Data & backup > Open the demo**, no longer from the Start menu.
- Formulas, accords and drop sketches are listed newest first.
- A heart in the top bar leads to the Ko-fi page, for those who want to support Peer-fumers.
- The top bar stays on one line on laptop screens.
- Fixed: the "Ingredients" link above a material's name led to a missing page.

## 0.21.0 — first public release

The first version published for everyone.

- **Materials:** an ingredient library with a source for every value, working dilutions in vials, solvents and carriers, odor tags, typical use levels, and **Find data**, which looks up identity and physical data in open sources.
- **Formulas and accords** in grams, with dilutions and solvents, revisions, comparison, and an analysis with a hypothetical dry-down on a blotter.
- **IFRA Standards screening** of a formula for the chosen product category (an aid, not a certificate of compliance).
- **Making a batch:** guided weighing, stock deducted from the right vial, batch codes, labels and weighing sheets.
- **Learn:** short illustrated pages on structures, the pyramid, dilutions, weighing, solvents, IFRA and the families, with verified sources.
- **Notebook** pages with links to materials and formulas, and **Drop sketches** for quick ideas.
- **Exchange:** a formula or an accord can be sent to another Peer-fumers user as a file.
- **Your data:** kept in your own folder, with automatic daily backups to a folder you choose.
- **Windows installer** for the current user, opening in a window of its own.
