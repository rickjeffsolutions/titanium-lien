# CHANGELOG

All notable changes to TitaniumLien will be documented here.

---

## [2.4.1] - 2026-03-30

- Hotfix for Nevada prelim notice deadline calculator incorrectly adding a day when the 31st falls on a weekend — this was causing some users to file a day late and I'm honestly embarrassed it made it through (#1337)
- Fixed waiver classification bug where unconditional final waivers were occasionally being tagged as conditional progress waivers in the job costing export
- Minor fixes

---

## [2.4.0] - 2026-02-11

- Added support for Texas constitutional lien vs. statutory lien workflow split — the two paths are now fully separate in the document generator so your attorney doesn't have to clean it up after you (#892)
- Jurisdiction deadline tracker now covers Washington and Oregon's new 2025 notice requirement changes; also quietly updated about eight other states that had small threshold adjustments nobody announced loudly
- Overhauled the conditional/unconditional lien waiver diff view so you can actually see what changed between versions before you send it to the GC — this was the most requested thing in the last survey by a wide margin
- Performance improvements

---

## [2.3.2] - 2025-11-04

- Preliminary notice PDF output now includes the correct statutory warning language for California Civil Code §8202 after a user pointed out the footer text was pulled from an old template (#441)
- Job costing integration no longer drops retention amounts when syncing from CSV exports — retention was just silently zeroing out and I only caught it because someone sent me a screenshot
- Minor fixes

---

## [2.2.0] - 2025-07-19

- Launched the deadline dashboard — shows your active jobs sorted by how close they are to blowing a prelim window, color coded, with state-specific rules surfaced inline instead of buried in the settings pane
- Added batch document generation for shops running more than 15 active lien-eligible jobs; previously you had to kick off each one manually which was absurd
- Waiver monitoring now flags when a GC sends back a modified waiver form that substitutes their own language for the statutory form — catches the most common sleight-of-hand move before you sign something unenforceable
- Arizona and Florida got full lien agent requirement support; these two states have quirks that made them annoying to implement and I kept pushing it back (#788)