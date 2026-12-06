# Testing

Counts below are from runs on 2026-12-06 (America/New_York) against the product working tree labeled GOLD 0.1.0 (96). The product source is not in this repository. Tests that call X use a mock; they do not post to a live X account.

## Results

| Suite | How it was run | Result |
|---|---|---|
| iPhone unit tests | `xcodebuild test` on the iOS Simulator, ad hoc signing | **429 executed, 428 passed, 1 failed** |
| Desktop tests | one process per `desktop/test-*.js` file, 240 s cap per file; one file rerun with a 600 s cap | **101 files: 97 passed after that rerun; 4 did not pass in this environment** |
| Accounts Worker | `npm test` (`node --test`, in-process D1 substitute, no network) | **149 passed, 0 failed** |
| i18n contract | `node i18n/test/test-i18n-contract.js` | **7 passed, 0 failed**; generator check: `i18n OK: 672 keys x 7 languages` |

### iPhone failure
`DesktopVideoSyncE2ETests.testVideoRoundTripBothDirections` failed because a local desktop video harness was not started for that run. The test is written to fail closed when that harness is absent, not to skip. An earlier unsigned simulator run produced many Keychain errors (`-34018`) and is not the result to compare against; those errors went away with ad hoc signing.

### Desktop files that did not pass in the first batch
- **Native language helper.** One file failed in the batch because the built macOS helper was not in the test copy. Rerun with the helper present: 5 passed, 0 failed.
- **Electron UI probe.** One file crashed under plain Node (`setPath` is provided by Electron). Not rerun here as a packaged or Electron session.
- **Packaged-app test.** One file requires a built `Draskan.app` (or an equivalent path). No packaged app was supplied to that run.
- **Upgrade-from-previous-version test.** One file requires a stored 0.1.0 (74) baseline tree, which was not present on the machine.
- **Four-video publish test.** The file timed out at 240 s in the first batch after already printing a passing mocked publish of four videos (that step took about 40 s). An isolated rerun with a 600 s cap **passed: 5 checks, 0 failed**. The first-batch timeout is treated as a cap that was too short for the engine restart after that publish, not as a product failure.

### Website content test
`python3 web/test_site.py` builds a fresh site tree and checks prices, legal anchors, links and that the committed `web/dist` matches the build. On a documentation copy that did not include `web/dist`, the run reported **113 passed, 1 failed** (`committed web/dist equals a fresh build`). That failure is a gap in the copy used for the run, not a live fetch of [draskan.com](https://draskan.com). The live site was reviewed separately; see [findings for the site](#public-site-review) below.

Suites not run in this pass: desktop module suites (`direct-link`, `mcp-posts`), shared parity tests, and website end-to-end scripts that need a browser or a live accounts session.

## Known issues

- **Mixed photos and videos on an unpaired iPhone.** In the iPhone publisher, a post that contains both photos and videos is sent with the videos only; the photos are not attached. This was read in the product code and is not claimed as a live X result. It does not apply when a computer is paired, because the computer publishes. It should be fixed in the product; it is recorded here so this repository does not over-claim parity between the two publishers.
- **Stale in-app copy and inbox schema.** Some error strings on the iPhone and the inbox schema file still describe a smaller media limit than the implementation (the implementation allows up to 20 mixed photos and videos, with a GIF alone). The public website does not repeat that older cap.
- **Desktop four-video test (first batch).** Timed out at 240 s; passed on a 600 s isolated rerun, as described above.

## Public site review
The live site [draskan.com](https://draskan.com) was fetched on 2026-12-06 (America/New_York). Successful pages were compared with the product. HTTP failures were checked against a control site and confirmed from a second network path.

The home, about, features, pricing, contact, terms, privacy, account and `robots.txt` pages returned 200. The following paths returned **404** on both paths: `/faq`, `/faq/`, `/llms.txt`, `/sitemap.xml`, `/download`. `robots.txt` is `User-agent: *` / `Allow: /` and does not declare a sitemap. Those missing paths are **not present** in the product's built website tree either. They are listed here for the owner; this repository does not change the live site.

Where the site and the product agree, these documents follow both. Where the product is more precise than the site (the 2–3 minute lock; the twenty-item media rule, which the site does not number), these documents follow the product and say so. The site's statement that the product is "only for verified X users" is a product rule on the website; the clients do not call X to check a subscription tier.
