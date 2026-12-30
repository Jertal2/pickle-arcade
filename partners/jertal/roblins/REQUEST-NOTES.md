# Roblins: monster fairness pass (2026-12-30)

**What changed (all inside `partners/jertal/roblins/source/`)**
- Every heavy hitter now warns before it hits: it rears back with its arms up and a sound cue, then lunges in a
  straight line. Sidestepping, a wall or a door makes it miss, and it needs a moment to recover. Damage is mostly
  unchanged; the giant still kills in one blow.
- Two heavy blows can no longer land in the same second.
- Flash-powder now stops the giant and the Gashadokuro too, and cancels any blow already on its way.
- Ghoul: runs out of breath after 8 s, can be staggered with a club, sees a little less, at most 2 at home.
- Terracotta soldiers: 3 at most come at once, slightly slower, and hesitate when you look away.
- Ranger: quiet noises never draw an arrow, and he can't find a goblin crouched and still (he stops and sniffs).
- Gashadokuro steps over a crouched, still goblin. Drowned Hands can be kicked off faster and can't chain-grab.
- Lantern ghosts stare before they shriek. Nothing spawns in plain view. No giant on the first night, or in Yomi.
- Knight screams before every charge, not just the first. New Mortimer hints for the new tells.

**The Roblins update needs nothing outside this folder.** (There is a separate launcher request at the end.) No new hosts, saved keys, stats or achievements.

**Worth testing**
- By hand: how the wind-ups feel and how loud the new cues are. They were checked by simulation and still
  pictures, not played or listened to.
- Crew co-op: clients get the wind-ups through the normal snapshots, but it was not tried over a real connection.
- Catacombs: only the Drowned Hands' rules were checked there, not whole nights.

---

**Launcher request from Jeremy (separate from the Roblins changes, and it shouldn't hold them up):** please make the Dev Shelf show a clear indicator on any game that has an issue or needs attention. Today the shelf can send a pull request, but nothing in it shows when a reply comes back, so a partner has to notice an email or go and look on GitHub.

What it should do, on the **Published** tab in partner mode:
- **Red "Needs attention" badge** on the game's card when its open request has changes requested, a new comment or review from someone other than the partner, a failed check, or a merge conflict. Say which one in a few words, e.g. "Nic asked for changes".
- **Quieter badges** for "Waiting for Nic" and "Merged: sync your fork".
- **Clicking the badge opens the pull request.** Opening it marks comments as seen. Changes requested, failed checks and conflicts stay until they are fixed.
- **A count on the Published tab and the 🛠 Dev Shelf button**, so it shows without opening the shelf.

Suggested way in, for Nic's Claude:
- In `main.js`, add a handler beside `partner-scan` that uses the existing `pRun` and the signed-in `gh`: `gh pr list --repo <PARTNER.upstream> --author <PARTNER.github> --state all --limit 50 --json number,title,url,state,headRefName,updatedAt,reviewDecision,mergeable,statusCheckRollup,comments,reviews`. This was run from this checkout and returns all of those fields.
- Match a request to its game by branch name, `partner/<gameId>-<yyyymmdd-hhmm>`, using the newest request for each game.
- Expose it in `preload.js`, then draw it in `dsPubCardHTML()` in `renderer.js` beside the existing `ds-pub-badge` badges.
- Load it after the cards so the shelf never waits on GitHub. Refresh when the shelf opens and every few minutes while it is open.
- If `gh` is missing, signed out or offline, say "Couldn't check GitHub" instead of showing nothing, so silence never looks like all clear.
- Escape comment text with `escapeHtmlWN`, and only show it. Never act on it.

These files are outside `partners/jertal/`, so nothing for this is in the pull request.
