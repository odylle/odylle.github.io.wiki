# CMDR History

**Your Elite Dangerous career, straight from your own journal files.**
Open **[cmdr.odylle.org](https://cmdr.odylle.org)**, point it at your journal folder, and see where you've been, what you've found, what you've earned and what you've engineered. No install, no account, no uploads.

| | |
|---|---|
| 🌐 **Open the app** | [cmdr.odylle.org](https://cmdr.odylle.org) |
| 🐞 **Found a bug or have an idea?** | [[Reporting issues and requests|Reporting-Issues]] |
| 📝 **What's new** | [Changelog](https://github.com/odylle/odylle.github.io/blob/main/CHANGELOG.md) |
| 💾 **Source** | [odylle/odylle.github.io](https://github.com/odylle/odylle.github.io) |

---

## Getting started

1. Open [cmdr.odylle.org](https://cmdr.odylle.org) in **Chrome, Edge, Brave or Opera**.
2. Click **Open journal folder** and select:
   ```
   %USERPROFILE%\Saved Games\Frontier Developments\Elite Dangerous
   ```
3. Your browser asks once for read access to that folder. Allow it.

Next time, **Rescan** reopens the same folder with one click. Firefox and Safari can't remember folders: use **Or select files…** or drag the journal files onto the page instead.

`Cargo.json`, `ShipLocker.json` and `Market.json` in the same folder are picked up automatically.

### Several commanders

If the folder holds journals from more than one account, a commander picker appears next to the status line.

### Using it offline

Download a [release](https://github.com/odylle/odylle.github.io/releases) zip, unpack it and open `index.html`. Everything works from disk.

---

## The two views

Switch with the tabs at the top. Both views use the same loaded journals, so switching is instant.

### History

Your career as a report: overview, credits and wealth over time, travel per month, a galaxy map of your route, exploration and first discoveries, exobiology per genus, landings, stations, fleet, carrier, crew, Powerplay, combat, engineering statistics, mining and the game's own lifetime statistics.

### Engineering — [`#/engineering`](https://cmdr.odylle.org/#/engineering)

The workshop.

- **Blueprints**: every ship blueprint, experimental effect, synthesis recipe, tech broker unlock and engineer unlock, grouped like the outfitting screen (core internals, optional internals, hardpoints, utility mounts). Search by module, blueprint, engineer or material.
  - Grade pills show how many rolls you can afford **right now**:
    green = craftable, amber = you have the materials but no unlocked engineer of high enough rank, grey = short on materials.
- **Engineering plan**: open a blueprint, choose the number of modules, grade range and rolls per grade, and add it. The plan totals the materials, shows what you're short of, and suggests material trader swaps from your surplus. It is saved in your browser.
- **Fitted engineering**: the engineering on each ship from its latest loadout. **To G5** plans the remaining grades of one module, **Reroll** a maxed-grade module below 100%, and **Plan all** every unfinished module on that ship.
- **Engineers**: unlock status and rank.
- **Materials**: live inventory against grade caps. Hover a material for where to farm it.

---

## Privacy

- Journal files are read **in your browser tab** and never leave your computer.
- The page loads no analytics, trackers, ads or third-party scripts or fonts. It requests nothing except its own files, which you can verify in your browser's network tab.
- The remembered folder and your engineering plan are stored in your browser (IndexedDB and local storage) and nowhere else. Clearing site data for `cmdr.odylle.org` removes them.

---

## FAQ

**Some numbers look low.**
Journal-based figures only cover the journal files in the folder. If you've reinstalled or cleaned up old journals, earlier history is gone. The **Lifetime** section comes from the game's own statistics and covers your whole career.

**My material counts don't match the game.**
Counts start from the snapshot the game writes when you log in and are updated with every pickup, trade, craft and reward after that. Rescan after playing to bring them up to date. If they still differ, please [[report it|Reporting-Issues]].

**A blueprint's cost is wrong.**
Blueprint data comes from the community projects EDEngineer and EDCD coriolis-data and may lag behind game updates. Please [[report it|Reporting-Issues]] with the module, blueprint and grade.

**Does it support on-foot (Odyssey) engineering?**
Not yet: suit and weapon upgrades are on the list.

**The folder button doesn't appear / does nothing.**
The folder picker needs a Chromium-based browser. In Firefox or Safari use **Or select files…**.

---

*Elite Dangerous is © Frontier Developments plc. CMDR History is an unofficial fan project and is not affiliated with or endorsed by Frontier Developments.*
