# CTI OSINT Dashboard
 
A single-page threat intelligence tool for tracking threat actors across open sources. It builds Google dorks from actor names and aliases, builds dorks for individual CVEs, and keeps a log of CrowdStrike and OSINT reporting.
 
The whole tool is one HTML file (`cti-dashboard.html`). It has no backend, no accounts and no external dependencies.
 
## Features
 
### Hunt tab
 
- Actor list with a filter box that matches names and aliases.
- Tap an actor to see its origin, motive and aliases.
- Tap an alias chip to include or exclude it from the generated queries.
- Time window selector (7, 30, 90, 365 days or any time), applied as Google's `after:` operator.
- Optional extra keyword (for example `Okta` or `VMware`) added to every dork.
- Nine dorks per actor, each with a Search button (opens Google in a new tab) and a Copy button:
  - CrowdStrike publications
  - Peer vendor reporting
  - Government advisories
  - IOC and detection content
  - Technical PDFs
  - Legal and attribution
  - MITRE ATT&CK mapping
  - Exploited CVEs
  - CISA KEV tie-ins
- Link to the actor's CrowdStrike adversary profile.
 
### Recent CVEs tab
 
- Seeded list of CISA KEV additions from Nov 27 and Dec 9, 2026, with links to NVD, the CISA KEV catalog and a one-click dork per CVE.
- Link any CVE to an actor with the dropdown on its row. Linked counts show on each actor's page in the Hunt tab.
- Filter the list by actor or by Unattributed.
- Add your own CVEs with date, product, source URL and notes. Your entries can be deleted; the seeded ones cannot.
- **CVE dork builder:** type a CVE number (format `CVE-YYYY-NNNN`) and it generates eight dorks as you type:
  - Exploitation status
  - Threat actor attribution
  - CrowdStrike coverage
  - Peer vendor analysis
  - Government advisories
  - PoC and exploit code
  - Detection content (YARA, Sigma, Snort)
  - Vendor advisory and patch
- Pick an actor in the builder to add a ninth dork pairing the CVE with that actor's name and all its aliases.
- The **Build** button on any CVE row loads that CVE into the builder.
 
### Reporting log tab
 
- Log CrowdStrike and OSINT items by actor, source type, date, confidence, URL and notes.
- Counters for total items, CrowdStrike items and open OSINT items.
- Coverage bar chart showing how many items you have per actor.
- Delete entries with the ✕ button.
 
## Using it
 
1. Open the dashboard.
2. On the Hunt tab, pick an actor, adjust aliases, window and keyword, then tap Search on a dork.
3. When you find something useful, record it in the Reporting log.
4. On the Recent CVEs tab, link CVEs to actors as attribution is confirmed, and use the builder for any CVE you want to research.
 
## Data and privacy
 
- Everything you add (log entries, added CVEs, CVE-to-actor links) is stored in your browser's `localStorage` on the device you used. It does not sync across devices or browsers, and clearing site data erases it.
- The tool sends nothing anywhere. Search and link buttons only open Google, NVD, CISA or CrowdStrike in a new tab with the query in the URL.
- Because Google searches go through your own browser, Google sees the queries you run. Avoid putting sensitive internal details in the keyword field.
 
## Customizing
 
Actors live in the `ACTORS` array near the top of the script. Each entry looks like this:
 
```js
{n:"PUNK SPIDER", o:"eCrime", m:"Big game hunting ransomware", a:["Akira"], s:"punk-spider", v:"Optional note shown on the actor page"}
```
 
| Field | Meaning |
|-------|---------|
| `n` | CrowdStrike adversary name |
| `o` | Origin or nexus |
| `m` | Motive |
| `a` | Aliases and related terms used in dorks |
| `s` | Slug for the CrowdStrike profile URL (`crowdstrike.com/adversaries/<slug>/`) |
| `v` | Optional note, such as a caveat about unverified data |
 
Actors are listed in array order, so put the ones you care about first. To change the seeded CVEs, edit the `SEED` array.
 
## Limitations
 
- **Not live.** The CVE list is a snapshot. It does not pull from CISA, NVD or CrowdStrike. Add new CVEs by hand.
- **No pre-loaded CrowdStrike reports.** Report titles are entered by you. For authoritative reporting, use your Falcon Intelligence portal.
- **Aliases and mappings need verification.** They were compiled from public sources and general knowledge and may be out of date or differ by vendor. Confirm important mappings in Falcon or another trusted source.
- **SENTRY BEAR is unverified.** No public CrowdStrike reporting was found under that name, so its origin, motive and aliases are placeholders.
- **TITAN PANDA has no aliases recorded.** Add any you confirm.
- **CVE attribution is blank by default.** The source reports did not name threat actors.
- **CVE IDs were copied as reported.** Some have unusually long numbers, so check them against NVD before relying on them.
- **Google limits.** Heavy dorking can trigger CAPTCHAs, and operators such as `after:` and `site:` can behave differently depending on region and results.
 
## Troubleshooting
 
| Problem | Fix |
|---------|-----|
| Copy button says "Select text" | The browser blocked clipboard access. Select the query text and copy it manually. |
| My log or CVEs disappeared | Browser site data was cleared, or you are in a private window or on a different device. |
| Builder says to use the CVE format | Use `CVE-YYYY-NNNN` with at least four digits at the end. |
| A dork returns nothing | Widen the time window to "Any time", remove the keyword, or toggle off some aliases. |
 
