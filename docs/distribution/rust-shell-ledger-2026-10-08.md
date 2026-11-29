# Rust shell dependency ledger (CAM-14 slice 1)

- Scope: the Rust crates in `src-tauri/` only.
- Date: 2026-10-08
- Repo head: `f0bf2b6d78a0cb93c76120b32e1d00b6f73fb8e9` (origin/main at branch point)
- Targets: `aarch64-apple-darwin`, `x86_64-apple-darwin`, `x86_64-pc-windows-msvc`. These are the
  `tauri build --target` values in `.github/workflows/release-alpha.yml`, and they match the sidecar
  targets in `docs/architecture.md`.
- Tools: cargo/rustc 1.94.1, cargo-deny 0.20.2, cargo-about 0.9.2, cargo-cyclonedx 0.5.9.
  RustSec advisory-db at `550efd3d587a29b2e2c2b21b17a440da4fede999` (2026-10-08).
- Out of scope: the Brysbaert resource's redistribution permission is a data-resource question, not a
  crate. The Node sidecar and frontend payload are also out of scope here.
- Status: the tables below are the 2026-10-08 findings. The owner's rulings from the same day are
  at the end, with the resulting status of each item. Distribution remains M0 NO-GO until the
  app license and the reqwest upgrade land.

## Commands run

All commands were run from `src-tauri/`. `Cargo.lock` was not changed.

```sh
cargo deny --locked --color never check licenses advisories bans sources   # exit 5 (advisories and licenses fail); rerun to see the raw output
cargo deny --locked --format json check advisories licenses                 # same findings, structured
cargo about generate --locked about.hbs -o ../docs/distribution/THIRD-PARTY-NOTICES-rust.md
SOURCE_DATE_EPOCH=<head commit time> cargo cyclonedx --format json --spec-version 1.5 \
  --no-build-deps --target <T> --override-filename sbom-<T>                  # then moved to docs/distribution/
# The local absolute path in the root bom-ref was rewritten to `path+file:src-tauri`.
cargo tree --locked --offline --target <T> -e normal,no-proc-macro --prefix none -f '{p}'   # shipped set per target
cargo tree --locked --offline --target <T> -e normal,build --prefix none -f '{p}'           # compile-time reach
cargo tree --locked --offline --target all -e normal,build,dev --prefix none -f '{p}'       # any platform
cargo metadata --locked --format-version 1                                  # license fields
cargo search --limit 1 <crate>                                              # newest published version
```

Latest stable versions and yanked status for all 749 registry entries came from the crates.io sparse
index (`https://index.crates.io/`). `cargo search` reports prereleases, such as tauri 3.0.0-alpha,
so the "latest stable" column uses the index.

The first cargo-deny run did not report the yanked `core2`, because the local index cache was stale.
After the cache refreshed, a rerun reported `warning[yanked]` for core2 and nothing else changed.
The findings below are from that rerun. The sparse-index check also finds core2 0.4.0 as the only
yanked entry in the lockfile.

## Direct crates

The direct crates are the 14 entries in `[dependencies]` plus one build dependency. None of them
ships an Apache-2.0 `NOTICE` file. No crate in the shipped set ships a `NOTICE` file. `rand` and
11 other shipped crates include an informational `COPYRIGHT` file. Advisories listed here are on the
crate itself. Advisories in a crate's dependencies are listed in the next section.

| Crate | Resolved | License | Notice obligation | Advisories | Maintenance (latest stable) | Verdict | Reason |
| --- | --- | --- | --- | --- | --- | --- | --- |
| serde_json | 1.0.149 | MIT OR Apache-2.0 | license text only | none | current line (1.0.151) | ok | |
| serde | 1.0.228 | MIT OR Apache-2.0 | license text only | none | current line (1.0.229) | ok | |
| log | 0.4.29 | MIT OR Apache-2.0 | license text only | none | current line (0.4.34) | ok | |
| tauri | 2.10.3 | Apache-2.0 OR MIT | license text only | none | 2.12.1 | ok | Clean license. It brings in quick-xml, unic-\*, option-ext and webview2-com-sys (see next section). |
| tauri-plugin-log | 2.8.0 | Apache-2.0 OR MIT | license text only | none | 2.10.0 | ok | |
| tauri-plugin-stronghold | 2.3.1 | Apache-2.0 OR MIT | license text only | none | 2.4.0 | waiver candidate | It depends on iota_stronghold 2.1.0, which has had no release since 2024-05-13. iota_stronghold brings in bincode (unmaintained) and libsodium (notice gap). |
| tauri-plugin-shell | 2.3.5 | Apache-2.0 OR MIT | license text only | none | 2.4.1 | ok | |
| tauri-plugin-updater | 2.12.0 | Apache-2.0 OR MIT | license text only | none | 2.13.2 | ok | It brings in reqwest 0.13.2, rustls and ring. The ring license texts are rendered through cargo-about's `ring` workaround. |
| tauri-plugin-dialog | 2.7.3 | Apache-2.0 OR MIT | license text only | none | 2.8.1 | ok | |
| keyring | 2.3.3 | MIT OR Apache-2.0 | license text only | none | 4.2.0 | waiver candidate | It is two major versions behind (2.3.3 is the last 2.x release), but it has no advisory. |
| reqwest | 0.11.27 | MIT OR Apache-2.0 | license text only | none on crate | 0.13.5 (0.11.27 is the last 0.11) | unresolved | This old major line is the only path to h2 0.3.27 (a vulnerability with no 0.3.x fix) and rustls-pemfile 1.0.4 (unmaintained). It also duplicates the updater's reqwest 0.13.2 and hyper/http 1.x. |
| rand | 0.8.5 | MIT OR Apache-2.0 | license text only | RUSTSEC-2026-0097 (unsound) | 0.10.3; 0.8.8 is in-line | unresolved | 0.8.6 and later is patched. A lockfile-only update clears it (see the trial below). |
| base64 | 0.22.1 | MIT OR Apache-2.0 | license text only | none | 0.23.1 | ok | |
| sha2 | 0.10.9 | MIT OR Apache-2.0 | license text only | none | 0.11.0 | ok | |
| tauri-build (build-dep) | 2.5.6 | Apache-2.0 OR MIT | none, not shipped | none | 2.7.1 | ok | It runs only at build time and ships nothing. Through tauri-utils/kuchikiki it brings in the MPL-2.0 css crates and fxhash, all at compile time only. |

## Flagged transitive crates

The "flagged by" column records the source of each row. `deny` means the row came from
`cargo deny check`. `about` means it came from cargo-about. `manual` means it came from
inspecting the packaged crate contents. A crate in the "compile-time only" bucket does not end up in
any shipped binary.

| Crate | Resolved | Bucket / targets | License | Notice obligation | Advisories | Maintenance (latest stable) | Flagged by | Verdict | Reason |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| h2 | 0.3.27 | shipped, all 3 | MIT | license text | RUSTSEC-2026-0258 (vuln, low) | 0.4.20; no 0.3.x fix | deny | unresolved | Via hyper 0.14 ← reqwest 0.11. Moving reqwest to 0.12 or later removes it. |
| quick-xml | 0.38.4 | shipped, macOS only | MIT | license text | RUSTSEC-2026-0194, RUSTSEC-2026-0195 (vuln, DoS) | 0.42.0 | deny | unresolved | Via plist 1.8.0 ← tauri (macOS). plist 1.10.0 and later needs quick-xml ^0.41, which is patched. tauri requires `plist ^1`, so a lockfile-only update clears this. |
| rand | 0.8.5 | shipped, all 3 | MIT OR Apache-2.0 | license text | RUSTSEC-2026-0097 (unsound) | 0.8.8 in-line | deny | unresolved | It is both a direct crate and a dependency of the Stronghold crates. See the direct table. |
| webview2-com-sys | 0.38.2 | shipped, Windows only | MIT (crate field) | Microsoft WebView2 loader terms not captured | none | 0.39.1 | manual | unresolved | The crate vendors `WebView2LoaderStatic.lib`, `WebView2Loader.dll` and `.dll.lib` from Microsoft, and its build script links them. The crate contains no license file covering those binaries, so the notices list only MIT. |
| libsodium-sys-stable | 1.23.2 | shipped, all 3 | MIT OR Apache-2.0 (crate field) | libsodium ISC notice not captured | none | 1.24.0 | manual | unresolved | It compiles the vendored `LATEST.tar.gz` (libsodium, ISC, © Frank Denis) and links it statically. The ISC text from inside that tarball is not in the generated notices. |
| option-ext | 0.2.0 | shipped, all 3 | MPL-2.0 | MPL-2.0 text and a pointer to the source | none | current (0.2.0) | deny (rejected) | waiver candidate | Via dirs-sys 0.5 ← dirs 6 ← tauri, wry. This is weak (file-level) copyleft on an unmodified crate. It is not in the deny allow list. |
| bincode | 1.3.3 | shipped, all 3 | MIT | license text | RUSTSEC-2025-0141 (unmaintained) | 3.0.0 | deny | waiver candidate | Via iota_stronghold 2.1.0, which is the latest iota_stronghold release. The advisory says upstream considers 1.3.3 complete, and no upgrade is possible inside Stronghold. |
| iota_stronghold | 2.1.0 | shipped, all 3 | Apache-2.0 | license text | none | 2.1.0; last release 2024-05-13 | manual | waiver candidate | Dormant upstream that carries bincode. The repo's keychain → Stronghold → DEK chain depends on it. |
| rustls-pemfile | 1.0.4 | shipped, all 3 | Apache-2.0 OR ISC OR MIT | license text | RUSTSEC-2025-0134 (unmaintained) | 2.2.0 | deny | waiver candidate | Via reqwest 0.11 only. It goes away when reqwest is upgraded. |
| unic-char-property | 0.9.0 | shipped, all 3 | MIT/Apache-2.0 | license text (no packaged license file) | RUSTSEC-2025-0081 (unmaintained) | 0.9.0 | deny | waiver candidate | Via urlpattern 0.3 ← tauri-utils 2.8.3. tauri-utils 2.10 and later uses urlpattern 0.6, which drops all unic-\* crates (lockfile-only, see the trial below). |
| unic-char-range | 0.9.0 | shipped, all 3 | MIT/Apache-2.0 | same | RUSTSEC-2025-0075 (unmaintained) | 0.9.0 | deny | waiver candidate | Same as unic-char-property. |
| unic-common | 0.9.0 | shipped, all 3 | MIT/Apache-2.0 | same | RUSTSEC-2025-0080 (unmaintained) | 0.9.0 | deny | waiver candidate | Same as unic-char-property. |
| unic-ucd-ident | 0.9.0 | shipped, all 3 | MIT/Apache-2.0 | same | RUSTSEC-2025-0100 (unmaintained) | 0.9.0 | deny | waiver candidate | Same as unic-char-property. |
| unic-ucd-version | 0.9.0 | shipped, all 3 | MIT/Apache-2.0 | same | RUSTSEC-2025-0098 (unmaintained) | 0.9.0 | deny | waiver candidate | Same as unic-char-property. |
| ring | 0.17.14 | shipped, all 3 | Apache-2.0 AND ISC | BoringSSL/OpenSSL-derived texts | none | current | manual | ok | It contains C and assembly code. cargo-about's `ring` workaround renders its license files into the notices. |
| cssparser | 0.29.6 | compile-time only | MPL-2.0 | none (not distributed) | none | — | deny (rejected), about | ok | Via kuchikiki ← tauri-utils, on the tauri-build/tauri-codegen path only. |
| cssparser-macros | 0.6.1 | compile-time only | MPL-2.0 | none | none | — | deny (rejected), about | ok | Same path as cssparser. |
| dtoa-short | 0.3.5 | compile-time only | MPL-2.0 | none | none | — | deny (rejected), about | ok | Same path as cssparser. |
| selectors | 0.24.0 | compile-time only | MPL-2.0 | none | none | — | deny (rejected), about | ok | Same path as cssparser. |
| fxhash | 0.2.1 | compile-time only | Apache-2.0/MIT | none | RUSTSEC-2025-0057 (unmaintained) | — | deny | ok | Via selectors, at compile time. |
| paste | 1.0.15 | compile-time only (proc-macro) | MIT OR Apache-2.0 | none | RUSTSEC-2024-0436 (unmaintained) | — | deny | ok | A proc-macro of stronghold_engine. |
| core2 | 0.4.0 | compile-time only | Apache-2.0 OR MIT | none | RUSTSEC-2026-0105 (unmaintained); yanked | all versions yanked | deny | ok | Via libflate, a build-dep of libsodium-sys-stable. The lockfile still builds, but a fresh resolve would fail. |
| 43 crates with more than one version | — | mixed | — | — | — | — | deny (bans, warn) | ok | Notable: reqwest 0.11.27 + 0.13.2, hyper 0.14 + 1.9, http 0.2 + 1.4 and h2/http-body/sync_wrapper pairs, all from keeping reqwest 0.11 next to the updater's 0.13. Also rand 0.7/0.8, getrandom ×4 and windows-sys ×5. These are size and audit cost, not a license issue. |
| apodictic-tauri (workspace) | 0.1.0 | workspace crate | `license = ""` | — | — | — | deny (unlicensed), about (warn), cyclonedx (warn) | unresolved | The app's own license is empty, and the public repo has no LICENSE file. |

Notes on the notices and the SBOM:

- `THIRD-PARTY-NOTICES-rust.md` lists 431 crates. That covers all 354 shipped crates, plus 75
  compile-time-only crates and 2 other-platform-only crates (objc2-core-graphics, objc2-quartz-core).
  The extras appear because cargo-about uses `cargo metadata`, which unifies features and includes
  proc-macros. Listing extra crates is harmless. It has the two gaps flagged above (libsodium ISC and
  the WebView2 loader).
- 28 shipped crates have no license file in the published package. Examples are the unic-\*, objc2-\*
  and stronghold crates, iota-crypto, webview2-com and webview2-com-sys. For these, cargo-about used
  fallback text, so copyright lines may be generic. It reported no failures.
- There is one SBOM per target: `sbom-rust-shell-<target>.cdx.json` (CycloneDX 1.5) for each of the
  three targets. Because cargo-cyclonedx also uses unified features, the component counts are
  427/428/421, compared with 315/315/307 shipped. No shipped crate is missing from them.

## Conservation fold

Each `Cargo.lock` entry is counted once, keyed by name and version, and placed in the first bucket
it matches, in this order.

1. **Workspace crate.** apodictic-tauri 0.1.0.
2. **Shipped.** The union over the three targets of `cargo tree --target T -e normal,no-proc-macro`.
   These are normal edges only, with proc-macros and their subtrees removed, using cargo's feature
   resolver.
3. **Compile-time only.** The union over the three targets of `cargo tree --target T -e normal,build`,
   minus the shipped set. This covers build-deps, proc-macros and their dependencies.
4. **Other-platform only.** Crates in `cargo tree --target all -e normal,build,dev` that are not in
   buckets 1–3. This covers Linux/GTK, Android, iOS and similar.
5. **Lockfile only.** Crates in `Cargo.lock` (and in `cargo metadata`'s resolve) that cargo's feature
   resolver activates on no platform. Examples are chrono, rkyv, schemars and tray-icon.

| Bucket | Count |
| --- | ---: |
| Shipped on at least one target | 354 |
| — ok | 337 |
| — waiver candidate | 11 (keyring, tauri-plugin-stronghold, iota_stronghold, option-ext, bincode, rustls-pemfile, 5 × unic-\*) |
| — unresolved | 6 (reqwest 0.11.27, rand 0.8.5, h2, quick-xml, webview2-com-sys, libsodium-sys-stable) |
| Excluded: compile-time only | 117 |
| Excluded: other-platform only | 230 |
| Excluded: lockfile only (never activated) | 48 |
| Excluded: workspace crate | 1 |
| **Total `[[package]]` entries in Cargo.lock** | **750** |

The total closes: 354 + 117 + 230 + 48 + 1 = 750, and 337 + 11 + 6 = 354. Of the 354 shipped crates,
the per-target counts are 315 (aarch64-apple-darwin), 315 (x86_64-apple-darwin) and 307 (Windows).
268 crates ship on all three targets, 47 on macOS only and 39 on Windows only (268 + 47 + 39 = 354).
The two macOS targets ship identical sets. No entry is unaccounted for. The workspace crate is
excluded from the count, but its empty license is still an open item below.

**Lockfile-only trial (scratch copy, not committed).** On a copy of `src-tauri/`, running
`cargo update -p rand@0.8.5 -p plist -p tauri-utils` moved rand to 0.8.8, plist to 1.10.0 and
quick-xml to 0.41.0. It also moved tauri-utils to 2.10.1 and urlpattern to 0.6.0, and removed all
five unic-\* crates. After that update, cargo-deny no longer reports RUSTSEC-2026-0097, -0194, -0195,
-0081, -0075, -0080, -0100 or -0098. h2, rustls-pemfile and bincode remain, along with the
compile-time-only fxhash, paste and core2. The trial was not built or tested.

## Owner decisions needed

1. **App license.** `src-tauri/Cargo.toml` has `license = ""`, and the public repo has no LICENSE
   file. What license does the APODICTIC desktop shell ship under?
2. **Lockfile refresh.** Do you approve a custody grant to apply the lockfile-only update above (rand,
   plist, tauri-utils)? It clears 8 advisories on shipped crates. It still needs a build and test
   pass.
3. **reqwest 0.11.** Should the direct dependency move to reqwest 0.12 or 0.13 (Cargo.toml plus code)?
   That removes h2 0.3.27 (RUSTSEC-2026-0258, low) and rustls-pemfile (unmaintained). The other option
   is to waive h2 for the alpha.
4. **option-ext (MPL-2.0, all targets).** Do you accept MPL-2.0 for this unmodified crate, with its
   license text and a source pointer in the notices? If yes, it can be added to `deny.toml` as an
   exception for option-ext only.
5. **Stronghold.** iota_stronghold has had no release since 2024-05 and carries bincode 1.3.3
   (unmaintained). Do you waive both for now, or open a replacement question for the keychain →
   Stronghold → DEK chain?
6. **keyring 2.3.3.** The latest release is 4.2.0, and 2.3.3 has no advisory. Do you waive this as an
   old major version, or schedule the upgrade?
7. **libsodium notice.** libsodium is statically linked through libsodium-sys-stable. How should its
   ISC notice be carried: a cargo-about `clarify` entry, or a hand-maintained addendum?
8. **WebView2 loader (Windows).** webview2-com-sys links Microsoft's vendored WebView2 loader. Will
   you obtain the Microsoft WebView2 SDK terms and decide how the Windows notice handles them?

## Owner rulings (2026-10-08)

| # | Item | Ruling | Status |
| --- | --- | --- | --- |
| 1 | App license | Proprietary, all rights reserved (confirmed) | The LICENSE file and `Cargo.toml` change (`license-file`, `publish = false`) are on their own branch, `feat/cam14-license-20261008` (Fleet #461). `deny.toml` here ignores unpublished crates, so the app crate is no longer flagged once that branch lands. |
| 2 | Lockfile refresh | Approved | Draft apodictic-tauri #32. RUSTSEC-2026-0097, -0194, -0195, -0081, -0075, -0080, -0100 and -0098 no longer appear. Not built locally; needs the train's build and test. |
| 3 | reqwest 0.11 | Upgrade to 0.13 | Unblocked: Fleet #230 was released on the owner's instruction, with its keychain work preserved on `fix/keychain-noentry-20261004`. The upgrade is its own item. Until it lands, h2 and rustls-pemfile stay unresolved. |
| 4 | option-ext (MPL-2.0) | Accepted | `deny.toml` exception for option-ext only. The four compile-time-only MPL-2.0 css crates also get exceptions, matching their "ok, not distributed" verdict above. |
| 5 | Stronghold and bincode | Waived for the alpha | Waived. |
| 6 | keyring 2.3.3 | Waived for the alpha | Waived. |
| 7 | libsodium ISC notice | Regenerated notice | A cargo-about `clarify` entry cannot carry this text, because cargo-about only reads files in the crate or its own repository, and the ISC text exists only inside the bundled `LATEST.tar.gz`. It is carried verbatim in `about.hbs` instead, so it is regenerated with the notices. |
| 8 | WebView2 loader terms | Claude researched | The Microsoft.Web.WebView2 SDK 1.0.3650.58 NuGet license is BSD-3-Clause style (© Microsoft Corporation). Binary redistribution requires its notice, which is now carried verbatim in `about.hbs`. With the default Windows bundle setting, the installer downloads Microsoft's runtime bootstrapper at install time, so the WebView2 runtime itself is not redistributed. For owner review. |

With these rulings and the license branch applied, `cargo deny check licenses` passes.


## Refresh, 2026-10-29

- Repo head: `866c141` (origin/main). Same tools and commands as above, with RustSec advisory-db at
  `ee1a49a2769a24a596afc1c20cb33748d2769586` (2026-10-29).
- **Rulings 1 to 3 have landed.** The LICENSE file is in place, with `license-file` and
  `publish = false` in `Cargo.toml`. The lockfile refresh landed as #32, and the reqwest 0.13 upgrade
  as #38. h2 0.3.27, rustls-pemfile and the five unic-\* crates are gone from every target.
- **The notices and SBOMs had been stale since 10-11.** They predated #32 and #38, and they are
  regenerated here. SBOM component totals fall from 427 to 415 (aarch64-apple-darwin), from 428 to
  416 (x86_64-apple-darwin) and from 421 to 414 (x86_64-pc-windows-msvc).
- `cargo deny check`: licenses ok, bans ok, sources ok, advisories failed (17 diagnostics before this
  change's lockfile update, 12 after, each count including the core2 yank warning).

### Cleared here (lockfile only)

rustls goes from 0.23.45 to 0.23.46 and rustls-webpki from 0.103.15 to 0.103.16. Only those two
entries' version and checksum lines change; every other dependency edge is kept as on main.
`cargo update -p` would also have repointed several crates' windows-sys and getrandom
selections. That clears RUSTSEC-2026-0346, -0347, -0348 and -0349 (rustls) and
RUSTSEC-2026-0382 (webpki), all in the shipped TLS stack on all three targets. `cargo test`,
`cargo clippy --all-targets -- -D warnings` and `cargo build`, all with `--locked`, pass on
aarch64-apple-darwin. Windows was not built locally.

### Still open (new since 10-08, for the owner)

| Crate | Version | Reach | Advisory | Fix path | Proposed verdict |
| --- | --- | --- | --- | --- | --- |
| zip | 4.6.1 | shipped, x86_64-pc-windows-msvc only (tauri-plugin-updater 2.12.0) | RUSTSEC-2026-0367, -0368, -0369 (extraction: SUID bits, symlink targets, permissions through symlinks) | tauri-plugin-updater 2.14.1 uses zip ^9 but needs tauri ^2.12. A lockfile dry run pulls a large tauri, wry, webview2 and windows-crate upgrade, so it is its own item, with a Windows build | waiver candidate until that upgrade. In updater 2.12.0, `download()` checks the minisign signature against the pinned public key before `install`, and zip is only compiled into, and only unpacks on, Windows (`extract_zip`). A hostile archive therefore needs the signing key, and the SUID and symlink issues are mostly Unix ones. |
| crypto-bigint | 0.5.5 | shipped, all 3 (k256 ← iota-crypto ← iota_stronghold 2.1.0) | RUSTSEC-2026-0387 (timing variability in operations meant to be constant-time) | needs >= 0.7.6. There is no path inside Stronghold, the same dormant upstream as bincode. | waiver candidate under ruling 5 (Stronghold waived for the alpha). It needs a local timing attacker. |
| zip | 7.2.0 | compile-time only (libsodium-sys-stable build script) | RUSTSEC-2026-0367, -0368, -0369 | none needed for shipping | ok, not distributed. Its build script unpacks a prebuilt MSVC libsodium zip on Windows builds, after checking that zip's minisign signature (`retrieve_and_verify_archive`). It runs at build time only, like core2. |

The unmaintained items are unchanged from 10-08: bincode is waived under ruling 5, and core2, fxhash
and paste are compile-time only.

### Owner rulings (2026-10-29)

| # | Item | Ruling | Status |
| --- | --- | --- | --- |
| 9 | zip 4.6.1 (RUSTSEC-2026-0367, -0368, -0369; Windows updater) | Waived for the alpha (owner, 2026-10-29 8:34 PM ET) | Waived. The updater verifies the update's minisign signature before it unzips, and only on Windows. The tauri 2.12 and updater 2.14.1 upgrade that would remove it stays an idea card (AP-2). Its Mac trial was clean; Windows is untested. |
| 10 | crypto-bigint 0.5.5 (RUSTSEC-2026-0387; via iota_stronghold) | Waived for the alpha (owner, 2026-10-29 8:34 PM ET), alongside ruling 5 | Waived. There is no upgrade path inside Stronghold. |

Two more advisories reach the shipped graph. cargo-deny's default reporting omits informational "unsound" notices, so `cargo deny check` did not surface them; Codex review of this PR found them. Both are fixed upstream, and this PR clears both with a lockfile bump, not a waiver:

| Crate | Was | Now | Advisory | Reach | Patched |
| --- | --- | --- | --- | --- | --- |
| tokio | 1.51.0 | 1.51.6 | RUSTSEC-2026-0386 (informational, unsound: `AsyncFd::new` I/O safety) | shipped, through tauri and reqwest | >= 1.51.6, < 1.52.0, or >= 1.53.3 (1.52.x and 1.53.0 to 1.53.2 stay affected) |
| anyhow | 1.0.102 | 1.0.103 | RUSTSEC-2026-0190 (informational, unsound: `Error::downcast_mut`) | shipped, through tauri and Stronghold | >= 1.0.103 |

As with rustls above, only those two entries' version and checksum lines change. `cargo update -p` would also have repointed the socket2 and uds_windows windows-sys edges from 0.60.2 to 0.61.2. The notices and the three SBOMs are regenerated; they change only for these two crates and the SBOM timestamp. `cargo test`, `cargo clippy --all-targets -- -D warnings` and `cargo build`, all with `--locked`, pass on aarch64-apple-darwin, with the v0.4.2 payload synced. Windows was not built locally. `cargo check --locked --target x86_64-pc-windows-msvc -p tokio -p anyhow -p socket2@0.6.3` passes on the Mac, so the bumped crates and the kept windows-sys edges type-check for Windows; a whole-app Windows check stops at ring's C build, which needs the MSVC toolchain. The `cargo deny check advisories` findings are the same before and after the bump.

Rerunning `cargo deny check advisories` with `unsound = "all"` in a scratch copy of `deny.toml` turns up one more advisory and nothing else new: RUSTSEC-2026-0097 (informational, unsound: `rand` `ThreadRng` reseeding from inside a custom logger). It hits rand 0.7.3, which arrives only through phf_codegen, a build dependency of selectors (under tauri-utils/kuchikiki), so it runs at build time, like fxhash. The shipped graph on all three targets uses rand 0.8.8, which is inside the patched range (>= 0.8.6, < 0.9.0). The checked-in `deny.toml` is unchanged.

Every open shipped advisory is now waived or cleared. The remaining unmaintained and unsound items are compile-time only (core2, fxhash, paste, rand 0.7.3) or waived under ruling 5. Licenses, bans and sources pass.

### AP-2 bump (2026-11-21)

tauri goes from 2.10.3 to 2.12.7 and tauri-plugin-updater from 2.12.0 to 2.14.1, which moves the shipped Windows zip from 4.6.1 to 9.0.5. zip 9.0.0 is the first release outside RUSTSEC-2026-0367, -0368, -0369, -0429, -0545, -0546 and -0547; 9.0.5 is the first outside RUSTSEC-2026-0548. Once this lands, ruling 9's waiver is no longer needed. Rerunning `cargo deny check advisories` with `unsound = "all"` shows zip 4.6.1, fxhash and rand 0.7.3 gone and nothing new. The build-only zip 7.2.0 (libsodium-sys-stable) remains, now also matching the later zip advisories, with the same build-time reach as before. Windows build and the updater round trip were not run here. The notices and all three SBOMs are regenerated from this lockfile with the commands above. webview2-com-sys moves from 0.38.2 to 0.39.1, whose vendored WebView2 loader reports version 1.0.3800.47 (was 1.0.3650.58); the notice's loader version is updated to match, and its license text is still the one taken from the 1.0.3650.58 NuGet package.

### Stronghold retired (2026-11-22)

The owner retired the unused Stronghold bridge on 2026-11-22. `tauri-plugin-stronghold` and `sha2` leave `Cargo.toml`, and the lock drops 88 entries (730 to 642) with no version change to any remaining crate. iota_stronghold, bincode, crypto-bigint, libsodium-sys-stable, paste, core2 and the build-only zip 7.2.0 are gone from every target. Rulings 5 and 10 (the Stronghold, bincode and crypto-bigint waivers) and ruling 7 (the libsodium notice) are no longer needed; the libsodium text is removed from `about.hbs`. Rerunning `cargo deny check advisories` with `unsound = "all"` no longer reports RUSTSEC-2025-0141, RUSTSEC-2026-0387, RUSTSEC-2024-0436, RUSTSEC-2026-0105 (and its yank warning) or the zip 7.2.0 findings, and reports nothing new. The notices and all three SBOMs are regenerated from this lockfile with the commands above. SBOM component totals fall from 415 to 342 (aarch64-apple-darwin), 416 to 342 (x86_64-apple-darwin) and 414 to 338 (x86_64-pc-windows-msvc). Licenses, bans and sources pass.

### AP-2 train (2026-11-29)

The two sections above landed together. The train takes the AP-2 bump's lockfile and lets cargo drop the packages the Stronghold retirement no longer reaches, with no version change to any remaining crate: the lock goes from 718 entries to 630 (the same 88 entries the retirement drops on its own). The notices and all three SBOMs are regenerated once from that lockfile with the commands above (cargo-about 0.9.2, cargo-cyclonedx 0.5.9). SBOM component totals, from the AP-2 bump to the train: 403 to 322 (aarch64-apple-darwin), 404 to 322 (x86_64-apple-darwin) and 399 to 316 (x86_64-pc-windows-msvc). The 2026-11-22 totals above were measured against tauri 2.10.3 and are superseded by these. The Windows build and the updater round trip are still to be run.
