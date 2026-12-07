# Testing

Counts below are from runs on 2026-12-06 (America/New_York) against the product working tree labeled GOLD 0.1.0 (96). The product source is not in this repository. Tests that call X use a mock; they do not post to a live X account.

## Results

| Suite | How it was run | Result |
|---|---|---|
| iPhone unit tests | `xcodebuild test` on the iOS Simulator, ad hoc signing | **429 executed, 428 passed, 1 failed** |
| Desktop tests | one process per `desktop/test-*.js` file, 240 s cap per file; two files rerun in isolation | **101 files: 96 passed in the first batch; 98 passed after two isolated reruns; 3 did not pass in this environment** |
| Accounts Worker | `npm test` (`node --test`, in-process D1 substitute, no network) | **149 passed, 0 failed** |
| i18n contract | `node i18n/test/test-i18n-contract.js` | **7 passed, 0 failed**; generator check: `i18n OK: 672 keys x 7 languages` |

### iPhone failure
`DesktopVideoSyncE2ETests.testVideoRoundTripBothDirections` failed because a local desktop video harness was not started for that run. The test is written to fail closed when that harness is absent, not to skip. An earlier unsigned simulator run produced many Keychain errors (`-34018`) and is not the result to compare against; those errors went away with ad hoc signing.

### Desktop files that did not pass in the first batch
Five files did not pass in the 240 s batch. Two of them passed when rerun in isolation, which is why the headline count is 98 passed and 3 not passed in this environment.

- **Native language helper.** Failed in the batch because the built macOS helper was not in the test copy. Isolated rerun with the helper present: 5 passed, 0 failed. Counted as passed after rerun.
- **Four-video publish test.** Timed out at 240 s after already printing a passing mocked publish of four videos (that step took about 40 s). Isolated rerun with a 600 s cap: 5 passed, 0 failed. The first-batch timeout is treated as a cap that was too short for the engine restart after that publish, not as a product failure. Counted as passed after rerun.
- **Electron UI probe.** Crashed under plain Node (`setPath` is provided by Electron). Not rerun here as a packaged or Electron session. Still not passed in this environment.
- **Packaged-app test.** Requires a built `Draskan.app` (or an equivalent path). No packaged app was supplied to that run. Still not passed in this environment.
- **Upgrade-from-previous-version test.** Requires a stored 0.1.0 (74) baseline tree, which was not present on the machine. Still not passed in this environment.

### Website content test
`python3 web/test_site.py` builds a fresh site tree and checks prices, legal anchors, links and that the committed `web/dist` matches the build. On a documentation copy that did not include `web/dist`, the run reported **113 passed, 1 failed** (`committed web/dist equals a fresh build`). That failure is a gap in the copy used for the run, not a live fetch of [draskan.com](https://draskan.com). The live site was reviewed separately; see [findings for the site](#public-site-review) below.

### Grok bots and tools module
Run on 2026-12-07 (America/New_York) in a temporary copy of the same working tree, one process per `desktop/modules/mcp-posts/test/test-*.js` file, temporary home and data folders, X mocked, no network. **14 files: 13 passed, 1 not run.**

| Covered | Files |
|---|---|
| Grok Bot settings tools: each setting changes and shows in the app; strict validation; non-Grok, forged and cross-channel callers and Grok Bot when off are refused; publish, lock and token names absent from every tool | `test-b49-grok-all-settings`, `test-b49-grok-only-settings` |
| Fragile paths: socket closed without an answer, a setting that cannot be saved is rolled back, garbage input | `test-b49-hardening` |
| One-time code link, end to end and unit | `test-grok-link-e2e`, `test-grok-link-unit` |
| Grok Bot enqueues drafts but cannot publish or change the publish lock | `test-grok-enqueue-no-publish` |
| Channel tokens, isolation between channels, token self-healing | `test-connect-grok-isolation`, `test-connect-grok-token-heal`, `test-mcp-posts-isolation` |
| *Connect to Grok* switches and notice in the window | `test-connect-grok-toggle-ui`, `test-connect-grok-notice-ui` |
| Draft and media operations over the local socket, plugin packaging | `test-mcp-posts-e2e`, `test-mcp-posts-plugin` |

Not covered: the bots' save-keys and delete-keys operations are checked only for being present; no test saves or deletes keys through them. Not run: `test-connect-grok`, which installs the plugin with the real Grok command-line tool; it was left out so the run made no outside call. The iPhone Grok Bot settings and session tests are part of the iPhone unit run above.

Suites not run in this pass: the `direct-link` desktop module suite, shared parity tests, website end-to-end scripts that need a browser or a live accounts session, and any run with the real Grok Bot service.

## Known issues

- **Mixed photos and videos on an unpaired iPhone.** In the iPhone publisher, a post that contains both photos and videos is sent with the videos only; the photos are not attached. This was read in the product code and is not claimed as a live X result. It does not apply when a computer is paired, because the computer publishes. It should be fixed in the product; it is recorded here so this repository does not over-claim parity between the two publishers.
- **Stale in-app copy and inbox schema.** Some error strings on the iPhone and the inbox schema file still describe a smaller media limit than the implementation (the implementation allows up to 20 mixed photos and videos, with a GIF alone). The public website does not repeat that older cap.
- **Desktop four-video test (first batch).** Timed out at 240 s; passed on a 600 s isolated rerun, as described above.

## Public site review
The live site [draskan.com](https://draskan.com) was fetched on 2026-12-06 (America/New_York). Successful pages were compared with the product. HTTP failures were checked against a control site and confirmed from a second network path.

The home, about, features, pricing, contact, terms, privacy, account and `robots.txt` pages returned 200. The following paths returned **404** on both paths: `/faq`, `/faq/`, `/llms.txt`, `/sitemap.xml`, `/download`. `robots.txt` is `User-agent: *` / `Allow: /` and does not declare a sitemap. Those missing paths are **not present** in the product's built website tree either. This repository records that gap and does not change the live site.

Where the site and the product agree, these documents follow both. Where the product is more precise than the site (the 2–3 minute lock; the twenty-item media rule, which the site does not number), these documents follow the product and say so. The site's statement that the product is "only for verified X users" is a product rule on the website; the clients do not call X to check a subscription tier.
