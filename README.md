# Parcel Permit Scout

A free, read-only Chrome extension for builders, developers, land buyers and agents. It checks the building permits and inspections of every lot in your spreadsheet on the permit website of its county or town, tells you which lots have nothing on record (the call list), and helps you reach their owners.

**Current version: 2.0.5** (24 December 2026). See [What's new](https://lisle2002.github.io/Parcel-Permit-Scout/#whats-new).

- **Install:** [Chrome Web Store](https://chromewebstore.google.com/detail/imjobmedkffhnebdkklgjccndaiacgoi)
- **Demo video (70 seconds):** [Watch on YouTube](https://www.youtube.com/watch?v=x2QuopTnttM)
- **Website:** https://lisle2002.github.io/Parcel-Permit-Scout/
- **Report a problem or request your county or town:** [Issues](https://github.com/Lisle2002/Parcel-Permit-Scout/issues/new/choose)
- **Privacy policy:** https://lisle2002.github.io/Parcel-Permit-Scout/privacy.html

## What it does

- **Your spreadsheet in:** an Excel or CSV file with one row per lot and its parcel number. Nothing is uploaded.
- **Every lot checked:** each lot is searched on its county's or town's public permit website by parcel number and street address, and every permit and the public inspection list are read. Pause, resume or stop at any time.
- **A plain answer out:** no permit or inspection found (the call list), something found, or needs a person to look. Download the call list and a detailed research workbook.
- **Try it on real lots:** before you use your own lots, try any supported place on a few real lots of public, vacant or commercial land (never someone's home), straight from the Home page.
- **Owner contacts:** for the call list lots (or all loaded lots), the owners' phones and emails from BatchData, Tracerfy or any skip-trace service you choose, with your own account, downloaded as one spreadsheet with Do Not Call (DNC) and Do Not Call or Text (DNCOT) numbers marked; business owners (LLCs, corporations, trusts) from the state's business register; and in Eagle County, missing city, ZIP, owner name and mailing address from the county's public data. Every paid lookup asks first, and the tool never looks a person up by itself.

## Permit websites it reads

| Place | Permit software |
| --- | --- |
| Eagle County, Colorado | Tyler EnerGov Self Service |
| Pasco County, Florida | Accela Citizen Access |
| Sarasota County, Florida | Accela Citizen Access (you sign in yourself; permits only) |
| Mecklenburg County, North Carolina | County permit map (ArcGIS; permits only) |
| City of Shoreline, Washington | CentralSquare eTRAKiT |
| City of Thornton, Colorado | CityView Portal (you open each lot's page and the tool reads it; permits only) |
| Town of Vail, Colorado | OpenGov (you open each lot's page and the tool reads it; permits only) |

Another county or town on the same software can be added in the extension; it is tried with a short pilot in your browser first.

## Privacy

No account, no tracking, no developer server. Your spreadsheet and results stay in your browser. The optional lookups send only what the [privacy policy](https://lisle2002.github.io/Parcel-Permit-Scout/privacy.html) lists, and only when you press their button.

## What's in this repository

| In this public repository | Not in this repository |
| --- | --- |
| The website (`index.html`), the privacy policy (`privacy.html`), screenshots and example files (`assets/`) | The extension's source code. It is private and ships only through the Chrome Web Store. |
| The issue tracker and its templates (`.github/ISSUE_TEMPLATE/`) | Reference-parcel test data |

Because the source is private, the rules described under "How I build" on [the developer's site](https://lisle2002.github.io/#how-i-build) are documented here and in the privacy policy rather than open for code review. The two sections below say what is enforced, how it is checked, and what the checks found.

## Read-Only Guarantee

Parcel Permit Scout only reads permit websites. It never submits, applies, pays, schedules or changes a record.

- **How it decides: an allowlist.** When a run starts, the extension puts a guard into the portal page. Any request that is not a plain read (GET, HEAD or OPTIONS) is refused unless it is on that portal's explicit list of search and next-page requests. A refused request is reported and stops the run.
- **A second check on clicks:** before the reader clicks anything, the control's words are checked, and controls such as submit, pay, apply, schedule, save, delete or upload are refused.
- **Some readers make no requests at all:** on OpenGov and CityView portals, the reader makes no requests, clicks or page changes; it reads the page you open.
- **What it never does:** answer "Are you a robot?" checks, or sign in for you. On portals that need a sign-in, you sign in yourself.
- **Source:** private. The guard is described here instead of linked.

## Verification & Release Log

Releases are checked two ways: the unit and browser test suites, and live checks against reference parcels whose permit history is already known, mainly when a release changes how a portal is read. A reference parcel passes when the reader finds its known permits and inspections (for the Eagle County homes, the approved Building Final) and a second, separate reading agrees. Reference parcels are listed by place, not by address.

| Date | Release | Reference Parcels Checked | Pass/Fail | Notes |
| --- | --- | --- | --- | --- |
| 24 Dec 2026 | 2.0.5 | None (no live check) | — | Bug fixes from a second read of 2.0.4's code. Unit tests: 614 pass, 0 fail, 7 skipped. Browser tests: 78 pass, 0 fail, 1 skipped. |
| 5 Dec 2026 | 2.0.4 | None (no live check) | — | Changed the contact downloads and Excel layout. Unit tests: 597 pass, 0 fail, 7 skipped. Browser tests: 76 pass, 0 fail, 1 skipped. |
| 25 Nov 2026 | 1.4.4 | 2 (Eagle County, CO) | Pass | A real run in Chrome on 6 sample lots: all 6 completed, and the approved Building Final was found on both reference homes. |
| Nov 2026 | 1.1.0 | 1 (Pasco County, FL) | Pass | New Accela reader, read live and signed out: 4 of 4 records and 29 of 29 inspections, including the Building Final. |

---

Not affiliated with, endorsed by or connected to any county, city or software company.
