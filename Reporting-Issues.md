# Reporting issues and requests

Everything goes through **[GitHub Issues](https://github.com/odylle/odylle.github.io/issues/new/choose)**. You need a (free) GitHub account. Pick the form that fits:

| | Use it for |
|---|---|
| 🐞 **Bug report** | Something is wrong: a crash, a wrong number, a broken layout, a material or blueprint that doesn't match the game |
| 💡 **Feature request** | Something new: a stat you'd like to see, a journal event that isn't used yet, an improvement to the planner |

Before opening one, please [search existing issues](https://github.com/odylle/odylle.github.io/issues?q=is%3Aissue) first. If it's already there, add a 👍 reaction to the first post instead of a "+1" comment: open requests are prioritised partly [by reactions](https://github.com/odylle/odylle.github.io/issues?q=is%3Aissue+is%3Aopen+sort%3Areactions-%2B1-desc). Add a comment if you have something new to add, like another example.

---

## Reporting a bug

The bug form asks for the following. The more of it you include, the faster it gets fixed.

### 1. Version

Shown at the bottom of the page, e.g. `CMDR History v0.2.0`.

### 2. Browser and operating system

E.g. *Chrome 141 on Windows 11*.

### 3. What happened, and what you expected

> In the Engineering view, Heavy Duty G5 on my shield boosters shows "To G5" although they're already G5 at 100%.

### 4. Steps to reproduce

Which view and section, what you clicked.

### 5. Error messages from the browser console

If something breaks or stays empty:

1. Press **F12** (or **Ctrl+Shift+I**) and open the **Console** tab.
2. Reload the page and load your journals again.
3. Copy any **red** lines into the report.

### 6. The journal lines involved (optional, very useful)

Wrong numbers are usually caused by one specific journal event. If you can find it, paste just that line. Journals are plain text files: open the relevant `Journal.<date>.log` in a text editor and search for the event, e.g. `"event":"Loadout"` or `"event":"MaterialTrade"`.

> ⚠️ **Before pasting journal lines, check what's in them.** Journals contain your **commander name** and an account ID (`"FID":"F1234567"`). Lines like `Commander` and `LoadGame` include them; most other events don't. Replace them with something like `"FID":"F0000000"` if you prefer. Please **don't attach whole journal files** to a public issue: they also record your locations, friends and wingmates.

---

## Requesting a feature

Good requests describe **the problem first**, then your idea:

> **What I want to know:** how many credits I made per exobiology trip.
> **Idea:** group exobiology sales between two carrier jumps and show a table of trips.
> **Journal events involved (if you know):** `SellOrganicData`, `CarrierJump`.

Everything CMDR History shows comes from the journal files, so ideas that need data the journals don't contain (like other players' data or live market prices) aren't possible within the app's no-upload, no-server design.

### What happens next

Issues get a label and are answered on the issue itself:

| Label | Meaning |
|---|---|
| `bug` | Confirmed bug |
| `enhancement` | Accepted feature request |
| `question` | Needs more information from you |
| `wontfix` | Out of scope, explained in the issue |
| `duplicate` | Already tracked elsewhere, linked in the issue |

When a fix or feature ships, the issue is closed with a reference to the release, and it's listed in the [Changelog](https://github.com/odylle/odylle.github.io/blob/main/CHANGELOG.md).

This is a hobby project maintained in spare time, so there are no guaranteed response times, but every report is read.

---

## Security or privacy concerns

If you find something that could expose a user's data, please **don't** open a public issue. Use GitHub's [private vulnerability reporting](https://github.com/odylle/odylle.github.io/security/advisories/new) instead.

---

## Contributing code

Pull requests are welcome. For anything larger than a small fix, open an issue first so we can agree on the approach. See the [README](https://github.com/odylle/odylle.github.io#development) for the project structure and how to run it locally.
