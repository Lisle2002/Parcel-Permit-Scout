# Parcel Permit Scout

A free, read-only Chrome extension for builders, developers, land buyers and agents. It checks the building permits and inspections of every lot in your spreadsheet on the permit website of its county or town, tells you which lots have nothing on record (the call list), and helps you reach their owners.

**Current version: 2.0.4** (5 December 2026). See [What's new](https://lisle2002.github.io/Parcel-Permit-Scout/#whats-new).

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

---

This repository holds the website and the issue tracker. The extension itself is distributed through the Chrome Web Store.

Not affiliated with, endorsed by or connected to any county, city or software company.
