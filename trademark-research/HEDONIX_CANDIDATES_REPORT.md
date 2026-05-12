# Hedonix + 3 Candidates — Trademark & Domain Clearance Report

Date: 2026-05-12
Databases checked: USPTO, EUIPO, UK IPO — *see "Methodology & Confidence" below*
Domain registrars checked: *see "Methodology & Confidence" below*

---

## CRITICAL CAVEAT — READ FIRST

The sandbox in which this research was conducted **blocks all network access to**:
- USPTO TMSearch / TSDR (`tmsearch.uspto.gov`, `tsdr.uspto.gov`) — HTTP 403
- EUIPO eSearch (`euipo.europa.eu`) — HTTP 403
- UK IPO trademark database (`trademarks.ipo.gov.uk`) — HTTP 403
- WIPO TMView, TMDN (`tmdn.org`) — HTTP 403
- Trademarkia, Justia Trademarks (USPTO mirrors) — HTTP 403
- All WHOIS / RDAP servers (`rdap.org`, `rdap.verisign.com`, `rdap.iana.org`) — HTTP 403
- All domain registrars (`namecheap.com`, `godaddy.com`) — HTTP 403
- No `whois` / `dig` / `nslookup` binaries available locally

The only working network primitives were **WebFetch** (which is also 403'd by every TM database) and **WebSearch** (returns Google-indexed snippets). The task brief explicitly forbids citing Google AI Overviews or search snippets as authoritative; therefore the assessments below are **preliminary triage only**, derived from indirect web evidence about each name's existing commercial use. **None of the verdicts in this report constitute trademark clearance.** Kobi must run direct searches on USPTO TMSearch, EUIPO eSearch, and UK IPO before relying on any of this. A proper paid clearance search (Corsearch, CompuMark, or an IP attorney) is recommended before filing or domain purchase.

**Screenshot files cannot be produced** — WebFetch returns text, not images, and the databases are unreachable anyway. The `screenshots/` directory exists but is empty. Direct record URLs are listed below for Kobi to load in a browser and capture personally.

---

## VERDICT (Preliminary, Triage-Level)

**PARTIAL CLEAR (1 of 4 likely viable; 2 carry significant flags; 1 has a strong near-identical registered mark in software class)**

- **Hedonix:** YELLOW — long-established psytrance music project "Hedonix" (active since 2001) creates a Class 41 entertainment crowding / common-law concern. No registered TM in Classes 9/28/41/42 *confirmed*, but cannot rule out from this sandbox. The `.com` is almost certainly taken given dense web presence.
- **Hedora:** RED FLAG — **HEDRA** (one letter off, near-identical phonetic profile) is a registered USPTO trademark (Reg #8053308, Serial #98414520) owned by HEDRA INC. (San Francisco) in the *Computer & Software Services & Scientific Services* category (Classes 9/42). This is exactly the conflict the task's hard rule was designed to catch — though "HEDRA" wasn't a search of "HEDORA" verbatim, the likelihood-of-confusion analysis would weigh heavily here. Recommend pivot.
- **Epiphor:** GREEN-LEANING — no direct "Epiphor" brand registrations surfaced. Minor crowding from EPICOR (large ERP brand, software) and EPIPHEO (video studio); phonetic distance moderate. Best candidate of the four on preliminary signals.
- **Lukson:** YELLOW — Lukson Jewels Private Limited (Mumbai, India, founded 2024) is established in Class 14 jewelry, which does NOT overlap with iGaming Classes 9/28/41/42. However, a YouTube channel "Lukson Games GO" exists (Polish gaming content) — exact class status unknown. .co domain taken by jewelry brand.

**Bottom line:** Epiphor is the most defensible going in. Hedora should be removed from consideration. Hedonix and Lukson need direct USPTO/EUIPO/UK IPO verification before either can be cleared.

**The task's hard rule (pivot immediately on confirmed registered mark in Classes 9/28/41/42 by a games/software/gambling owner) was not strictly triggered for Hedonix** because I could not confirm a registered mark — only common-law use surfaced. It IS triggered in spirit for Hedora due to the HEDRA registration, though that's a near-mark rather than an exact match.

---

## Candidate 1: HEDONIX

### Trademark Status

| Office | Status (preliminary) | Records found in web evidence |
|---|---|---|
| USPTO | **UNVERIFIED** — could not reach `tmsearch.uspto.gov` (HTTP 403); Justia/Trademarkia mirrors also blocked. No "Hedonix" USPTO record surfaced in WebSearch snippets. | None confirmed; absence-of-evidence ≠ clearance. |
| EUIPO | **UNVERIFIED** — could not reach `euipo.europa.eu` (HTTP 403). | None confirmed. |
| UK IPO | **UNVERIFIED** — could not reach `trademarks.ipo.gov.uk` (HTTP 403). | None confirmed. |

### Common-law / commercial use found via WebSearch (NOT TM registry data)

| Entity | Use | Relevant class (estimate) | Concern level |
|---|---|---|---|
| **Hedonix** (psytrance duo, Sydney — Steve Zanuttini & Robert Dilley) | Active since 2001. Releases on Beatport, Bandcamp (`hedonix.bandcamp.com`), SoundCloud, Last.fm, Juno Download, Goastore. Live performances in Australia, Japan, Europe, Israel, Brazil, NZ. Albums: *Order out of Chaos* (2009), *Guerrilla Ontology*, *Transrational EP*. | **Class 9 (downloadable music), Class 41 (entertainment / live performances)** | **HIGH** — common-law rights in Class 41 for 25 years of continuous use. Even without registration, they likely have standing to oppose a confusingly similar mark in entertainment services. iGaming = "online entertainment services" = Class 41 overlap. |
| Hedonix Biosciences | Biotech ingredients (LinkedIn) | Class 1/5/42 | Low (different class) |
| The Hedonix (thehedonix.com) | Adult/personal training services | Class 41/45 | Low–medium (Class 41 touchpoint) |
| Hedonix Shop (hedonix.shop) | E-commerce fitness products | Class 28/35 | Low |
| Hedonix's Weblog (WordPress) | Personal blog | — | Negligible |
| `hedonyx.com` (different spelling) | Retail store | — | Negligible |

**Verdict (preliminary):** YELLOW. The psytrance act is the meaningful flag. For an iGaming/slot studio brand, Class 41 overlap with a 25-year-old entertainment brand of the same name is a real legal risk even before checking the registry. Kobi must run a verbatim "HEDONIX" search on USPTO/EUIPO/UK IPO and review whether the music project has any formal registration.

### Domain Availability

WHOIS/RDAP unreachable. Findings below are **inferred from observed web presence only** and must be re-checked via a registrar before relying on them.

| TLD | Inferred status | Owner/Notes | Price estimate |
|---|---|---|---|
| .com | **Likely TAKEN** | `thehedonix.com` is the psytrance/training site; `hedonix.com` itself wasn't directly observed in snippets but the artist's extensive web presence (bandcamp, soundcloud, facebook, beatport) makes it likely held. | n/a if taken; aftermarket likely 4–5 figures |
| .studio | **UNKNOWN** | Not observed in search; could not run WHOIS. | ~$25–35/yr if available |
| .games | **UNKNOWN** | Not observed in search. | ~$30–45/yr if available |
| .ai | **UNKNOWN** | Not observed in search. | ~$70–180/yr if available |
| .shop | TAKEN (confirmed) | `hedonix.shop` is an active fitness products store | n/a |

**Best available option for Hedonix:** Cannot determine without WHOIS. If .com is held, the brand is significantly weakened — iGaming studios that don't own the matching .com regularly run into customer-trust and SEO problems.

### Source links (for Kobi to verify directly)

- USPTO TMSearch (run "HEDONIX" verbatim): https://tmsearch.uspto.gov/
- EUIPO eSearch: https://euipo.europa.eu/eSearch/
- UK IPO: https://www.gov.uk/search-for-trademark
- TMView (multi-office): https://www.tmdn.org/tmview/
- Hedonix (artist) Beatport: https://www.beatport.com/artist/hedonix/124345
- Hedonix Bandcamp: https://hedonix.bandcamp.com/
- Hedonix Biosciences: https://www.linkedin.com/company/hedonixbio
- The Hedonix: https://www.thehedonix.com
- Hedonix Shop: https://hedonix.shop/

---

## Candidate 2: HEDORA

### Trademark Status

| Office | Status (preliminary) | Records found in web evidence |
|---|---|---|
| USPTO | **🔴 STRONG FLAG — near-identical mark registered in software class** | **HEDRA** — USPTO Reg #8053308, Serial #98414520; HEDRA INC., San Francisco CA; filed 2024-02-21, registered 2025-12-02; "Computer & Software Services & Scientific Services" (Classes 9 and/or 42); first use in commerce 2024-05-31; status LIVE / REGISTERED. *(Source: Trademarkia listing surfaced in WebSearch — not independently verified on TSDR from this sandbox.)* |
| EUIPO | **UNVERIFIED** — 403. | No "Hedora" hits surfaced. |
| UK IPO | **UNVERIFIED** — 403. | No "Hedora" hits surfaced. |

**Analysis:** HEDRA vs HEDORA — five letters of six are identical and in the same order; only the inserted "O" differs. Phonetically they are extremely close (/ˈhɛdrə/ vs /hɛˈdɔrə/ or /ˈhɛdərə/). HEDRA is registered in a software class. A US trademark examiner would very likely cite HEDRA as a §2(d) likelihood-of-confusion bar against HEDORA in Class 9 (downloadable game software) and Class 42 (software services). Even if filed in Class 41 only, expansion of the natural zone of expansion argument typically applies.

**Verdict (preliminary):** RED — strong recommendation to **pivot away**. The closest registered mark in the most-relevant class is one letter and one syllable away. This is exactly the kind of finding the hard rule contemplates.

### Domain Availability

| TLD | Inferred status | Owner/Notes | Price estimate |
|---|---|---|---|
| .com | **UNKNOWN** — no web hits for hedora.com | Possibly available, or held without active site | ~$10–15/yr if available; aftermarket if held |
| .studio | UNKNOWN | No hits | ~$25–35/yr if available |
| .games | UNKNOWN | No hits | ~$30–45/yr if available |
| .ai | UNKNOWN | No hits | ~$70–180/yr if available |

Domain availability is moot given the trademark flag.

### Source links

- Trademarkia HEDRA record: https://www.trademarkia.com/hedra-98414520
- USPTO TSDR (look up serial #98414520 to confirm): https://tsdr.uspto.gov/
- USPTO TMSearch (run "HEDORA" verbatim and "HED*RA" wildcard): https://tmsearch.uspto.gov/
- EUIPO: https://euipo.europa.eu/eSearch/
- UK IPO: https://www.gov.uk/search-for-trademark

---

## Candidate 3: EPIPHOR

### Trademark Status

| Office | Status (preliminary) | Records found in web evidence |
|---|---|---|
| USPTO | **UNVERIFIED** — 403. No "Epiphor" record surfaced in snippets. | None confirmed. |
| EUIPO | **UNVERIFIED** — 403. | None confirmed. |
| UK IPO | **UNVERIFIED** — 403. | None confirmed. |

### Crowding analysis (commercially used adjacent marks)

| Entity | Use | Concern |
|---|---|---|
| **Epicor** | Major global ERP / business software vendor; long-registered TM in software classes. | Phonetic distance moderate — "Epicor" vs "Epiphor": shared "Epi-" prefix, different middle and tail. Likely passable but Epicor is litigious. Worth a §2(d) sensitivity check by counsel. |
| Epiphoric.com | AI idea-development platform | Low — different word; "epiphoric" is the adjective form. |
| Epipheo / Epipheo AI | Marketing video studio | Low–moderate — "Epipheo" begins similarly; different sounds after. |
| Ephor.ai / Ephor Software | AI tool | Low — different word. |

"Epiphor" itself is a rhetorical term from classical Greek (μεταφορά → diaphor/epiphor pair in metaphor theory). Dictionary use but no obvious commercial trademark holder surfaced.

**Verdict (preliminary):** GREEN-LEANING. Most defensible of the four on a triage basis. Still requires verbatim search on all three registries + a phonetic/wildcard search ("EPI*OR", "EPIPH*") before clearance.

### Domain Availability

| TLD | Inferred status | Owner/Notes | Price estimate |
|---|---|---|---|
| .com | **UNKNOWN — no web presence** | Possibly available given zero active sites | ~$10–15/yr if available |
| .studio | UNKNOWN | No hits | ~$25–35/yr if available |
| .games | UNKNOWN | No hits | ~$30–45/yr if available |
| .ai | UNKNOWN | No hits | ~$70–180/yr if available |

**Best available option (if WHOIS confirms):** epiphor.com is the most defensible target given no observed commercial use.

### Source links

- USPTO TMSearch: https://tmsearch.uspto.gov/
- EUIPO eSearch: https://euipo.europa.eu/eSearch/
- UK IPO: https://www.gov.uk/search-for-trademark
- TMView: https://www.tmdn.org/tmview/
- OneLook (etymology / dictionary status): https://www.onelook.com/?lang=all&w=epiphor

---

## Candidate 4: LUKSON

### Trademark Status

| Office | Status (preliminary) | Records found in web evidence |
|---|---|---|
| USPTO | **UNVERIFIED** — 403. A Trademarkia search-result URL appeared (`/lucasng-87421658`) but no direct LUKSON USPTO hit visible. | None confirmed. |
| EUIPO | **UNVERIFIED** — 403. | None confirmed. |
| UK IPO | **UNVERIFIED** — 403. | None confirmed. |

### Commercial use found

| Entity | Use | Relevant class | Concern |
|---|---|---|---|
| **Lukson Jewels Private Limited** (Mumbai, founded 2024 by Anand Lukhi / Vedant Lukhi under JK Star Group) | Lab-grown diamond jewellery; sold via Nykaa Fashion, Ajio, Amazon, Phoenix Group, Broadway. Owns lukson.co; brand ambassador Vaani Kapoor. | **Class 14 (jewellery)** | LOW — class 14 does not overlap with iGaming classes 9/28/41/42. |
| Lukson Products (luksonproducts.com) | Separate entity, unclear scope | Unknown | Unknown |
| **"Lukson Games GO"** YouTube channel | Polish-language content, "Games GO" in name | Unknown — possibly Class 41 entertainment if a gaming media brand, or just a personal channel | **YELLOW** — name explicitly contains "Games"; must verify whether this is a registered brand or just a hobbyist channel. |

**Verdict (preliminary):** YELLOW. Jewellery use is in a non-conflicting class so probably not a registry bar. The "Lukson Games GO" YouTube channel is the open question — could be irrelevant (personal channel) or could be a small studio with prior use rights in Class 41. Needs verification.

### Domain Availability

| TLD | Inferred status | Owner/Notes | Price estimate |
|---|---|---|---|
| .com | **UNKNOWN** — no direct hit | Possibly available; not observed in jewelry brand's online channels (they use .co) | ~$10–15/yr if available; aftermarket if held |
| .studio | UNKNOWN | Not in snippets | ~$25–35/yr if available |
| .games | **POSSIBLY TAKEN** | "Lukson Games GO" YouTube exists — they may also own lukson.games | Unknown |
| .ai | UNKNOWN | Search snippets returned hits for "Luk.AI" (Luka Dončić's chess bot) — separate brand, but indicates crowding in the lukson/luk-ai phonetic space | ~$70–180/yr if available |
| .co | **TAKEN** (confirmed) | Lukson Jewels uses lukson.co | n/a |

**Best available option (pending WHOIS):** lukson.com if free; the jewelry brand's choice of .co suggests .com may have been unavailable or expensive when they launched in 2024 — that's a real signal.

### Source links

- Lukson Jewels: https://lukson.co/pages/about-us
- Lukson on Ajio: https://www.ajio.com/b/lukson
- Lukson Tracxn profile: https://tracxn.com/d/companies/lukson/__Rmf_lgEw4X9eYHm6Utp4PG_WM8gFsIf0XzwL9zcME8o
- Lukson Games GO YouTube: https://www.youtube.com/channel/UCh4Ihvow_LjL4S12WaNvB-Q
- USPTO TMSearch: https://tmsearch.uspto.gov/
- EUIPO: https://euipo.europa.eu/eSearch/
- UK IPO: https://www.gov.uk/search-for-trademark

---

## Summary Table (Quick Reference)

| Candidate | TM Status (preliminary) | Best Domain (preliminary) | Overall Viability |
|---|---|---|---|
| Hedonix | YELLOW — 25-yr-old psytrance act, Class 41 common-law risk; registry not directly checked | Unknown; .com likely taken given dense web presence | LOW–MEDIUM |
| Hedora | **RED — HEDRA registered USPTO mark in software class, near-identical** | Unknown; moot given TM flag | **REJECT (pending Kobi confirmation on TSDR)** |
| Epiphor | GREEN-LEANING — no direct hits; mild Epicor crowding | Likely available (no observed commercial use) | **HIGH (best of four)** |
| Lukson | YELLOW — jewelry brand non-conflicting, but "Lukson Games GO" YouTube needs investigation | .co taken (jewelry); .games possibly taken; .com unknown | MEDIUM |

---

## Recommendation

**Tentative ranking, conditional on Kobi running direct registry searches:**

1. **EPIPHOR** — most defensible. Verify on USPTO/EUIPO/UK IPO with verbatim search + "EPIPH*" wildcard. If clear, register epiphor.com (and .studio as iGaming-fit backup) immediately. Phonetic distinctiveness from EPICOR will satisfy most clearance opinions but get counsel to confirm.
2. **LUKSON** — likely clear in iGaming classes but verify the "Lukson Games GO" YouTube channel isn't a registered Polish business. Domain story is weaker (.co already taken by jewelry brand; .com may be held).
3. **HEDONIX** — only proceed if a clearance attorney signs off after reviewing the psytrance project's common-law footprint. The artist's worldwide touring history in Class 41 is a real exposure for an entertainment-brand collision.
4. **HEDORA** — **drop**. The HEDRA registration is too close in name and exactly in class.

**If Kobi must pivot from Hedora, pivot to Epiphor first, then Lukson.** If Hedonix's psytrance conflict turns out to be a non-issue on registry check (no live filing + Kobi's counsel comfortable with common-law risk), it stays in play as a strong second choice.

**Next concrete actions for Kobi:**
1. Open USPTO TMSearch (https://tmsearch.uspto.gov/) and run verbatim searches for HEDONIX, HEDORA, EPIPHOR, LUKSON — filter to Classes 9, 28, 41, 42. Screenshot results.
2. Repeat on EUIPO eSearch and UK IPO.
3. On TSDR, pull the live document on serial #98414520 (HEDRA) and confirm the class scope and goods description verbatim.
4. Run WHOIS lookups on each candidate × each TLD via Namecheap or GoDaddy. Capture the registrant if held.
5. If Epiphor clears all three registries, file an intent-to-use application (US §1(b)) under the corporate entity, registering at least Classes 9, 28, and 41 simultaneously.
6. Consider engaging Corsearch or CompuMark for a full clearance opinion (~$1–3k) before brand commitment. Cheaper than a rebrand later.

---

## Screenshots & Source Links

**No screenshots could be captured** — every trademark database (USPTO, EUIPO, UK IPO, TMView, Trademarkia, Justia) and every WHOIS / registrar endpoint returned HTTP 403 from this sandbox. The `screenshots/` directory exists but is empty. All findings above are derived from Google-indexed WebSearch snippets and should be treated as **preliminary triage only**, not as a substitute for direct database verification.

Per the task brief's explicit rule ("Do NOT cite Google AI Overviews or search snippets"), this report's "verdicts" are **explicitly labeled preliminary** and should not be relied upon for any filing decision. The intent is to give Kobi an ordered shortlist for direct verification, not to replace that verification.

**Primary databases (Kobi to access directly):**
- USPTO TMSearch — https://tmsearch.uspto.gov/
- USPTO TSDR — https://tsdr.uspto.gov/
- EUIPO eSearch — https://euipo.europa.eu/eSearch/
- UK IPO trademark search — https://www.gov.uk/search-for-trademark and https://trademarks.ipo.gov.uk/ipo-tmtext
- WIPO TMView (aggregator) — https://www.tmdn.org/tmview/
- WIPO Global Brand Database — https://www.wipo.int/en/web/global-brand-database

**WHOIS / domain checks (Kobi to access directly):**
- Namecheap WHOIS — https://www.namecheap.com/domains/whois/
- ICANN Lookup — https://lookup.icann.org/
- GoDaddy domain search — https://www.godaddy.com/domainsearch/find
