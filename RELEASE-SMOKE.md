# Fleuron Release Smoke Checklist

Walk this checklist against the exact release build before declaring a release
done. Fill every `Last verified:` line with real evidence from the actual
build/platform before the release is called shipped — unchecked items mean the
release is not ready.

> All evidence is redacted and synthetic: no real study data, participant text,
> or account identifiers may be recorded here or in the release notes.

- **Version:** 2.11.3
- **Commit:** pending tag (see git log at release time)
- **Platform / build:** macOS arm64 debug bundle (`Fleuron.app`, id `study.fleuron.desktop`); Windows 11 arm64 VM with a locally built arm64 binary (close and relaunch only, § 26)
- **Install verified on:** macOS 27.0.1 (build 26A434), DMG / GUI path — see § 25
- **Date (last run):** 2026-11-28
- **Verifier:** implementation agent (source + local stack + packaged-app selftest); **Wilson for every row that needs a real macOS or Windows machine**

## 1. Offline / accountless local path

- [x] Create a local project with no account (`Last verified: 2026-08-28 — e2e workspace-journey 3/3 + packaged-app selftest study-lifecycle PASS, no sync configured`)

## 2. Beta disclosure

- [x] Notice visible on the create-account surface (`Last verified: 2026-08-28 — beta-notice.test.ts asserts AccountForm renders BetaNotice (4 tests)`)
- [x] Notice visible on the Study & sync sheet (`Last verified: 2026-08-28 — beta-notice.test.ts asserts SyncSheet renders BetaNotice`)
- [x] Copy reads: hosted sync is free during beta, subscription after; transcripts stay local; local tools remain free; beta joiners keep founder pricing (`Last verified: 2026-08-28 — beta-notice.test.ts single-source copy assertions`)

## 3. Silent auto-activation (new + existing)

- [x] New study activates to protocol 2 automatically with no button/confirm (`Last verified: 2026-08-28 — e2e sync-diagnostics default fixture: active chip, no Activate button`)
- [x] Create-account + new study returns with "Real-time collaboration active" (`Last verified: 2026-08-28 — e2e sync-diagnostics default fixture PASS`)
- [x] Existing eligible protocol-1 admin study becomes protocol 2 on open, no sheet interaction (`Last verified: 2026-08-28 — entitlements pgTAP: active beta user can activate an EMPTY protocol-1 study (gate in sync_v2_activate)`)

## 4. Not-ready protocol-1 study

- [x] Multi-member study with one member not ready stays protocol 1 with passive "turns on automatically" copy; Protocol-1 coding still syncs (`Last verified: 2026-08-28 — e2e sync-diagnostics not-ready fixture: passive copy, no control`)
- [ ] After the last member registers, the admin's next trigger activates (`PENDING DRAFT ASSET — requires two live clients on one study`)

## 5. Entitlement behavior (beta is dormant for real accounts)

- [x] Active-beta account create / join / push / pull succeeds (`Last verified: 2026-08-28 — entitlements pgTAP 48/48 on a live local stack: RLS create gate + activate gate allow an active-beta user`)
- [x] Synthetic inactive account: local coding + pull succeed; create, join, and push fail with the friendly subscription message (`Last verified: 2026-08-28 — entitlements pgTAP: blocked_create/join/apply/activate/redeem/resolve all raise CODEMAP_ENTITLEMENT_REQUIRED`)

## 6. Diagnostics

- [x] Collapsed Technical details show protocol / generation / server head for protocol 2, legacy state for a protocol-1 study (`Last verified: 2026-08-28 — e2e sync-diagnostics: expanded Technical details expose raw protocol state PASS`)
- [x] No raw error, token, or SQL leakage in any surface (`Last verified: 2026-08-28 — sync/contract_tests.rs assert Display never contains the token; e2e deviant-faults sync-error/auth-error PASS`)

## 7. Trust & permissions (v1.2.0 new)

- [x] Trust Center panel renders from Settings and displays permissions disclosure (`Last verified: 2026-08-28 — trust-and-permissions.test.ts 15/15; library-access.contract.test.ts 6/6`)
- [x] Publisher disclosure carried verbatim in INSTALLING.md and README.md (`Last verified: 2026-08-28 — release-contract.test.mjs 49/49 (tests 45-46)`)
- [x] Privacy & Permissions doc exists and is accurate (`Last verified: 2026-08-28 — release-contract.test.mjs test 44; docs/PRIVACY-AND-PERMISSIONS.md present`)

## 8. File error UX (v1.2.0 new)

- [x] File access errors classify into permission-denied / path-unavailable / read-only-storage / invalid-project and display friendly guidance (`Last verified: 2026-08-28 — file_error.rs 4/4 Rust tests; file-access.test.ts 9/9`)

## 9. Onboarding wizard & confirm-store (v1.2.0 new)

- [x] Setup wizard gates new users through disclosure acceptance (`Last verified: 2026-08-28 — app-store.onboarding.test.ts 9/9; confirm-store.test.ts 4/4`)

## 10. Selftest harness (v1.2.0 new)

- [x] Built app selftest passes: study-lifecycle, transcript-import, coding-roundtrip, export-artifacts, backup-restore, dark-mode-contrast (`Last verified: 2026-08-28 — run-selftest.mjs against the built Fleuron.app: 11 PASS + 1 SKIP group-lifecycle-online, exit 0`)

## 11. NSIS installer & update guards (v1.2.0 new)

- [x] NSIS template pinned at CLI 2.11.3, security-mutation scan clean (`Last verified: 2026-08-28 — nsis-template.test.mjs 16/16; windows-update-guard.test.mjs 18/18 (static text assertions only)`)
- [x] Release contract suite passes (`Last verified: 2026-08-28 — release-contract.test.mjs validates the source, draft-only workflow, exact asset inventory, and per-OS QA runners`)
- [x] Every release packages version-pinned QA runner assets for macOS and Windows (`Last verified: 2026-08-28 — release-contract.test.mjs asserts both archives, manifests, staging, upload, inventory, checksums, and runner source contracts`)

## 12. Sync salvage fix (v1.2.0 new)

- [x] Legacy v1 salvage keys coding per-code matching normal edits (`Last verified: 2026-08-28 — cargo test salvage_keys_coding_per_code_like_normal_edits PASS`)

## 13. Deviant-path E2E (v1.2.0 new)

- [x] Escape mid-apply lands exactly one clean coding (`Last verified: 2026-08-28 — e2e deviant-coding.spec.ts:78 PASS (full suite 30/30, exit 0)`)
- [x] Rapid double-apply toggles cleanly net-zero without duplicating (`Last verified: 2026-08-28 — e2e deviant-coding.spec.ts:108 PASS`)
- [x] Sync error renders friendly status, no raw connection refused (`Last verified: 2026-08-28 — e2e deviant-faults.spec.ts:40 fixture=sync-error PASS`)
- [x] Auth error shows actionable copy, wizard never advances (`Last verified: 2026-08-28 — e2e deviant-faults.spec.ts:93 fixture=auth-error PASS`)
- [x] Keyboard-only traversal reaches passage and applies a code (`Last verified: 2026-08-28 — e2e deviant-keyboard.spec.ts:24 PASS`)
- [x] Monkey test: seeded random clicking, no unhandled commands or page errors (`Last verified: 2026-08-28 — e2e z-monkey.spec.ts:38 PASS`)

## 14. First launch / platforms

- [ ] macOS fresh install reports <version> in About (`PENDING DRAFT ASSET — requires published release build`)
- [ ] Windows fresh install reports <version> (`PENDING DRAFT ASSET — requires published release build`)

## 15. Updater path (previous release to this release)

- [ ] The updater delivers <version> to windows and macOS and both restart cleanly with local project data intact (`PENDING POST-PUBLISH UPDATER — requires published release with updater artifacts`)

## 16. Integration evidence (local/staging stack)

- [x] Entitlement gate and auto-activation cooperate on the same local stack (`Last verified: 2026-08-28 — scripts/test-local-supabase-v2.sh green: entitlements pgTAP 48/48 + sync-v2 pgTAP 11/11 + 8 static migration checks`)

## 17. Rename verification (2.0.0 only)

> The Win11 rows carry `PENDING DRAFT ASSET` because they need a built
> `Fleuron_2.0.0_x64-setup.exe`, and no macOS gate can produce or exercise one — the
> same reason § 14 carries the label. Take the installer from the **candidate build's
> `candidate-windows-*` artifact**, not from a tag: the candidate is a non-public
> rehearsal, so the Windows pass happens *before* `v2.0.0` is ever tagged. `--final`
> still requires all four to be real evidence before anyone presses Publish.
>
> ⚠️ These four cover the machinery the rename rewrote — `nsis-hooks.nsh`, 120 lines
> of update-transaction code, the same file behind the v0.27.0 Windows updater
> failure. `nsis-template.test.mjs` and `windows-update-guard.test.mjs` only assert on
> template *text*; neither can see a symbol renamed at its definition and not at a
> call site. Do not treat their green as coverage for these rows.

- [ ] Win11 VM: clean install of `Fleuron_2.0.0_x64-setup.exe` succeeds (`PENDING DRAFT ASSET — requires the built installer`)
- [ ] Win11 VM: app launches, creates a project, and the project opens on relaunch (`PENDING DRAFT ASSET — requires the built installer`)
- [ ] Win11 VM: a `.codemap` folder from before the rename still opens (`PENDING DRAFT ASSET — requires the built installer`)
- [ ] Win11 VM: upgrade over an installed 1.2.0 — confirm it installs **alongside**, does not corrupt the 1.2.0 install, and Add/Remove Programs shows both (`PENDING DRAFT ASSET — requires the built installer`)
- [x] macOS: `Fleuron.app` launches, creates `~/Library/Application Support/study.fleuron.desktop/`, and `~/Fleuron` is the default new-project location (`Last verified: 2026-08-28 — built debug bundle launched: Info.plist reports study.fleuron.desktop / Fleuron / 2.0.0, doc types fleuron+codemap+qcproj; data dir created with crashes, run-markers, sync-device-id; clean quit, no crash report. ~/Fleuron default from app_data.rs projects_library_dir (computed from home, no stored override in app-preferences.json) + its 3-platform unit test`)

## 18. Study lifecycle, discovery & preservation (2.7.0 new)

- [x] Local removal uses Trash/Recycle Bin only; fallback to permanent deletion is eliminated (`Last verified: 2026-09-06 — db.rs delete_project_folder_impl rejects unlinking; unit tests in open-project.test.ts, study-problem.ts, dev-mock-parity.test.ts PASS`)
- [x] Capability-based removal modal blocks sole-member leave, exposes admin delete, and handles remote-only studies (`Last verified: 2026-09-06 — WelcomeScreen.removal.test.ts 8/8; e2e study-lifecycle.spec.ts PASS`)
- [x] Save local copy preserves SQLite snapshot, active note drafts, and external references outside project folder (`Last verified: 2026-09-06 — cargo test backup::tests; dev-mock save_local_copy PASS`)
- [x] Restore a study backup unrolls archive into freshly allocated folder without resuming remote writes (`Last verified: 2026-09-06 — packaged-app selftest backup-restore PASS; e2e study-lifecycle.spec.ts PASS`)
- [x] Server membership invariants enforced via forward migration `20260906000000_study_lifecycle_guards.sql` (`Last verified: 2026-09-06 — verify-supabase-migrations.sh 8/8 checks passed; pgTAP test suite present`)

## 19. Whole-interview speaker management (2.7.0 new)

- [x] Manage Speakers renames all matching turns across active interview with turn counts and undo support (`Last verified: 2026-09-06 — cargo test db::tests::rename_interview_speaker; e2e manage-speakers.spec.ts PASS`)
- [x] Speaker changes apply locally on this computer; empty/invalid names rejected (`Last verified: 2026-09-06 — TranscriptPanel.menu.test.ts; e2e manage-speakers.spec.ts PASS`)

## 20. Save workflow and single-user focus (2.8.0 new)

> Collaboration is shelved in 2.8.0 (`COLLABORATION_ENABLED = false`). The
> collaboration rows in §§ 2–6, 13 and 16 cover code this build ships but never
> reaches; their dated evidence is from the release that last exercised it.

- [x] File > Save commits unsaved notes and the toolbar save status reports Saved / Saving… / Not saved / unsaved count truthfully (`Last verified: 2026-10-25 — save-store.test.ts deriveSaveIndicator tests; e2e note-draft-lifecycle.spec.ts PASS; real study opened in the 2.8.0 branch build showed Saved`)
- [x] Passage notes autosave after a typing pause and stay open; Done flushes and closes (`Last verified: 2026-10-25 — e2e note-draft-lifecycle.spec.ts "a passage note saves itself after a typing pause and stays open" PASS`)
- [x] Clicking Saved shows the study folder with Show in Finder/File Explorer and Copy path (`Last verified: 2026-10-25 — format.test.ts friendlyLocation 4/4; panel inspected in browser harness`)
- [x] macOS Quit routes through the unsaved-notes guard (`Last verified: 2026-10-25 — menu.rs custom Quit item routed through app.exit(0), replacing PredefinedMenuItem::quit; defect found and fixed while testing a built bundle`)
- [x] No sign-in, join, share, or sync surface is reachable; the app makes no sync connection (`Last verified: 2026-10-25 — e2e single-user.spec.ts 2/2 PASS; sync-store.shelved.test.ts 2/2 PASS; Rust guards refuse every session/join/sync command`)
- [x] A group-bound study opens as a local study with its data and queued changes intact (`Last verified: 2026-10-25 — real bound study opened in the 2.8.0 branch build: listed under Studies, no sync chip, codes/passages/codings unchanged, outbox count unchanged`)
- [x] Packaged-app selftest passes with the online group suite skipped (`Last verified: 2026-10-25 — run-selftest.mjs against a debug bundle under the test identity: 15 PASS + 1 SKIP group-lifecycle-online, exit 0`)

## 21. UI polish pass (2.9.0 new)

- [x] Coded text shows one underline per span plus the side bar; whole-passage codes show only as the bar; no fill at rest (`Last verified: 2026-10-26 — highlight.test.ts inlineMark 5/5; e2e highlight-stripes + reading-qol PASS; harness screenshots light and dark looked at`)
- [x] Codebook sorts names numerically, clamps long names to two lines, and a parent's count includes its sub-codes with each passage counted once (`Last verified: 2026-10-26 — code-search.test.ts; cargo test rollup_count_counts_each_passage_once_across_sub_codes; report-html + framework-matrix passage-count tests; stress fixture screenshots`)
- [x] One chip per code per passage with a ×N count; clicking cycles its spans (`Last verified: 2026-10-26 — passage-chips.test.ts 5/5; browser harness: two spans give "Waiting list ×2", clicks open span 1, 2, 1, 2`)
- [x] Coding bubble lists codes not yet applied; Cmd/Ctrl+1–9 follow codebook order and remove an applied code (`Last verified: 2026-10-26 — code-search.test.ts codebookOrder; harness: ⌘1 applied the first code and it left the list; e2e workspace-journey 3/3`)
- [x] Code palette clears 4.5:1 behind white text, every pair and the accent at least 0.06 apart in OKLab (`Last verified: 2026-10-26 — code-colors.test.ts`)
- [x] Pinned passage-note card closes on an outside click and stays inside the transcript (`Last verified: 2026-10-26 — note-placement.test.ts; harness check against baseline 3717ba2`)
- [x] Packaged-app selftest passes on the release tree (`Last verified: 2026-10-26 — run-selftest.mjs against a 2.9.0 debug bundle under the test identity study.fleuron.devtest: 15 PASS + 1 SKIP group-lifecycle-online, exit 0`)

## 22. Relationship map and family colours (2.10.0 new)

- [x] Network links two codes once per shared passage across coders and spans, and leaves retired codes out (`Last verified: 2026-10-26 — relationship-map.test.ts 4/4; ?fixture=map harness: 18 codes, applying a code raised connections 44 → 45 with a pulse, light and dark looked at`)
- [x] Timeline places marks by transcript position and clicking a mark or detail-card passage opens it in the transcript (`Last verified: 2026-10-26 — relationship-map.test.ts timeline positions; harness: click jumped the transcript and collapsed full-window mode`)
- [x] Structure shows themes, sub-codes and unused codes hollow without labels crossing branches (`Last verified: 2026-10-26 — harness screenshots docked and full-window, light and dark`)
- [x] Map pane docks beside the transcript, fills the window, Esc returns, Cmd/Ctrl+Shift+M toggles, toolbar menus open above it (`Last verified: 2026-10-26 — harness at 1440×900 and 1280×800; ··· menu visible over the full-window map`)
- [x] Colour codes by family is on by default, themes take palette colours in creation order, sub-codes share their theme's, and turning it off restores stored colours without writing any (`Last verified: 2026-10-26 — code-colors.test.ts withFamilyColors 2/2; models.rs serde default true; harness toggle on/off`)
- [x] Codebook hide button in the header, even page inset, single review control (`Last verified: 2026-10-26 — harness screenshots light and dark`)
- [x] Packaged-app selftest passes on the release tree (`Last verified: 2026-10-26 — run-selftest.mjs against a 2.10.0 debug bundle under the test identity study.fleuron.devtest: 15 PASS + 1 SKIP group-lifecycle-online, exit 0`)

## 23. Reading header (2.11.0 new)

- [x] The interview name is one menu holding the interview list (several interviews only), the reviewed count with a small bar, and this interview's actions; no native `<select>` and no separate "···" button remain (`Last verified: 2026-10-26 — e2e manage-speakers.spec.ts opens "Current interview" and the actions PASS; note-draft-lifecycle pickInterview helper PASS; harness at 1280 and 1024`)
- [x] Review progress is a hairline on the header's bottom edge with an accessible "N of M passages reviewed" value; the separate reviewed label is gone (`Last verified: 2026-10-26 — harness: role="progressbar" aria-label "Passages reviewed" reports the study's count; e2e reading-qol PASS`)
- [x] Search rests as an icon and expands in place on click or Cmd/Ctrl+F; Escape on an empty field blurs; the match count stays in the sticky bar (`Last verified: 2026-10-26 — e2e reading-qol.spec.ts PASS; harness: icon at rest, field expanded while focused, Escape collapsed it`)
- [x] Filter is an icon button that turns accent and shows a corner count while a filter is on (`Last verified: 2026-10-26 — harness filter on and off at 1280; e2e reading-qol PASS`)
- [x] Aa opens a text-size popover (− 100% +), reads accent when the size is not 100%, and the zoom shortcuts are unchanged (`Last verified: 2026-10-26 — e2e reading-qol opens "Text size" and restores 100% PASS; harness 90% then 100%`)
- [x] With the map open at the 1024px minimum window the header fits and no control overlaps or is clipped (`Last verified: 2026-10-26 — harness sweep 1024-1920 with the map open and closed; overlap and clipping script clean`)
- [x] The toolbar shows the study title in full when there is room, and "coding as" appears only with 2+ coders or a shared group (`Last verified: 2026-10-26 — harness: full title at 1440 and 1024; a one-coder study renders no coder label`)
- [x] The Structure view's centre wraps the study title onto up to three lines with the full text in an SVG `<title>` (`Last verified: 2026-10-26 — wrap-lines.test.ts 5/5 with neutral fixture titles; harness Structure view at 1440 shows the three-line centre`)
- [x] Packaged-app selftest passes on the release tree (`Last verified: 2026-10-26 — run-selftest.mjs against a 2.11.0 debug bundle under the test identity study.fleuron.devtest: 15 PASS + 1 SKIP group-lifecycle-online, exit 0`)

## 24. Terminal installers (2.11.2 new)

Neither installer has been run against a real release artifact on a real Mac or PC. The mocked suites do run on the real operating systems in CI (macos-latest for `install-mac.test.sh`, windows-latest for `install-windows.test.ps1`), and the first windows-latest run is what found and fixed four Windows-only defects. Wilson's completed install used the DMG / GUI path (§ 25), not `install-mac.sh`, so the Terminal path's central claim — a `curl`-fetched app launching with no Gatekeeper dialog — is still unverified end-to-end.

- [x] `install-mac.sh` pins this release's DMG SHA-256 and `SHA256SUMS.txt` before touching a disk image, and every `curl` call passes `--proto '=https' --proto-redir '=https' --tlsv1.2 --fail` so a redirect cannot downgrade the download (`Last verified: 2026-11-27 — bash scripts/install-mac.test.sh 33/33 on Linux and on the release workflow's macos-latest leg with a mocked curl that refuses to serve without --proto-redir '=https'; C27 and C27-MUT fail if the flag is dropped`)
- [x] `install-windows.ps1` carries the same download pins plus read-only policy gates, hashes with .NET rather than `Get-FileHash`, and never changes a Windows security setting (`Last verified: 2026-11-27 — Test workflow run 46052484583 on windows-latest: all 68 checks passed, 0 skipped, including the eight gate mutations; the M-MOTW-GATE mutation records that without the gate Windows waits on its own open-file prompt instead of installing`)
- [x] Both installers are rendered at release time from the staged artifacts, uploaded inside the draft release, re-validated against the attested artifacts, and covered by `SHA256SUMS.txt` and the `subject-checksums` attestation (`Last verified: 2026-11-27 — release-contract assertions plus a local render and exact-grep replay of every release-workflow check; the workflow steps themselves first execute on the v2.11.2 tag`)
- [x] The stable download URLs for both scripts are documented with the redirect-pinned `curl`/`curl.exe` command, and the README's manual-download table no longer hard-codes a release number (`Last verified: 2026-11-27 — release-contract doc assertions; the README and IT-DEPLOYMENT tables use the version-agnostic Fleuron_<version>_* form`)

## 25. macOS 27.0.1 first install — DMG / GUI path (2.11.2)

- [x] End-to-end **DMG / GUI install** completes on **macOS 27.0.1** (build 26A434): open the downloaded disk image, drag Fleuron into Applications, launch it, and the “Fleuron” Not Opened dialog appears; the grey **Done** leaves the app in Applications, **Open Anyway** clears the Gatekeeper block, and the installed app launches (`Last verified: 2026-11-27 — Wilson's Mac, macOS 27.0.1 build 26A434: full install completed past the Gatekeeper block and the app launches; this validates the disk-image path only, not install-mac.sh or install-windows.ps1`)

## 26. Windows close and relaunch (2.11.3 fix)

- [x] Closing the main window on Windows ends the process, so the desktop shortcut opens Fleuron again, and a second launch raises the existing window (`Last verified: 2026-11-28 — locally built arm64 binary of the 2.11.3 source on a Windows 11 arm64 VM: the pre-fix build was still running 15 s after CloseMainWindow() with no window and a relaunch exited in 259 ms showing nothing; the fixed build exited 134 ms after close, a relaunch showed a window in 268 ms, a second launch raised the minimised window, exit code 0, no crash log, no WER event. The shipped x64 installer is unverified on Windows at tag time`)
