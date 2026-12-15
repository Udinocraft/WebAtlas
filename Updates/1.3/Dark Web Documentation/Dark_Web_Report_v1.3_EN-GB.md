[🌐 WebAtlas](../../../README.md) › [Updates](../..) › [1.3](..) › [Dark Web Documentation](.)

# Dark Web Report

_Version 1.3 · How it was done, risk levels and classification of 43 sites in 6 categories_

| Field | Value |
|---|---|
| Document type | Consolidated report · Version 1.3 · British English · 10 December 2026 |
| Also available in | 🇧🇷 [Português](Relatorio_Dark_Web_v1.3_PT-BR.md) |
| Format | Markdown (converted from the original A4 PDF) |

---

## 1. Introduction and important notice

The dark web is the part of the internet reachable only with specific software, such as Tor Browser, using addresses ending in .onion. It is not the same as the deep web, which covers everything not indexed by search engines, such as e-mail and online banking. This report consolidates the dark web exploration carried out in the WebAtlas repository: how the work was done, what the risk categories are, and how 43 sites in 6 categories were classified.

**Important notice:** red-level sites must not be accessed, and none of them was accessed for this work. This report is informative and contains no .onion addresses. No site is entirely free of risk, and the classifications reflect the information available at the date of the report.

## 2. Summary

43 sites were classified in 6 categories. The distribution by risk level is as follows:

|Level|Sites|Share of total|
|---|---|---|
|**GREEN**|11|26%|
|**YELLOW**|10|23%|
|**RED**|17|40%|
|**UNKNOWN**|3|7%|
|**UNDER REVIEW**|1|2%|
|**UNRATED**|1|2%|
|**Total**|**43**|100%|

- The **17 red sites** (40%) are in Illegal Markets (15), Forums (1) and Other Services (1); one more market, TorzonMarket, is under review and treated as red.
- **11 green sites** (26%), in four categories, mostly in Other Services.
- **10 yellow sites** (23%), in forums, news, cryptocurrency and AI.
- **3 sites of unknown risk** (7%), in forums and cryptocurrency, and **1 not rated** (AirVPN).

### Version and reassessment

|Version|Date|Change|
|---|---|---|
|1.0|2 November 2026|Initial classification of 30 sites: 11 red, 8 yellow, 7 green and 4 unknown.|
|1.1|6 November 2026|Reassessment no. 1: Bipharma moved from unknown to red. Result: 12 red, 8 yellow, 7 green and 3 unknown.|
|1.2|—|Preparation of the repository folder (no consolidated report of its own).|
|1.3|10 December 2026|13 sites added (DARK-031 to DARK-043), making 43; TorzonMarket under review; AirVPN not rated; folder numbering and order updated to match the repository.|

## 3. How it was done

1. **Repository structure:** organisation into network branches, categories and one folder per site, with the WebAtlas numbering and naming convention.
2. **Site selection:** choice of the 43 dark web sites, spread over 6 categories, continuing the selection made for the Surface Web.
3. **Access and protection tools:** Tor Browser to reach the Tor network and, as a complement, Mullvad VPN as a network layer.
4. **Risk classification:** each site received a level (green, yellow, red or unknown), set by the repository's maintainer on the basis of the risk notices' criteria. Two special cases: "under review" (TorzonMarket) and "not rated" (AirVPN).
5. **Individual reports:** the red sites and TorzonMarket have their own report, written without accessing the sites, with information obtained by external means.
6. **Documentation:** risk notices, tool documentation, maps and this consolidated report.

### Tools and roles

|Tool|Role in this work|
|---|---|
|Tor Browser|Access to the Tor network and .onion addresses|
|Mullvad VPN|Complementary network layer, for connection privacy and security|
|ChatGPT|Organising the repository: structure, naming and categories|
|Gemini|Choosing the sites that make up the repository|
|Grok|Coordinating the project to avoid serious failures, especially on the dark web|
|Claude|Writing the documentation and reports, including this one|

### Principles adopted

- Sites are cited by name only; the folder identifier appears only in catalogues, tables and the organisation section.
- No .onion address is recorded in this report; for red sites, the address is never recorded.
- The classification was supplied by the repository's maintainer. This report records and organises it, without independent reassessment, and the sites were not verified by the author.
- Descriptions are short. Those marked † were inferred from the site's name and category and have not been confirmed.

## 4. Risk categories and their roles

Each site receives a level. More than a grade, the level works as a rule of conduct: it defines whether the site may be accessed, with what precautions and how often it should be reassessed.

|Level|Meaning|Role in the repository|Reassessment|
|---|---|---|---|
|**GREEN**|Low risk. Indicates the site is safe to access and explore|Access allowed with an up-to-date Tor Browser, "Safer" security level, no personal login|Every 30 days|
|**YELLOW**|Moderate risk. Indicates the site is safe, but not 100%|Extra caution: "Safest" level, no downloads or personal data, isolated environment if possible|Every 15 days|
|**RED**|Extreme risk. Blocks access to extremely dangerous sites|Do NOT access; address never recorded; individual report|Kept until clear evidence to the contrary|
|**UNKNOWN**|Not determined. Flags a lack of assessment (offline or without concrete information)|"No information, no access"; gather data via the Surface Web|Every 30 days; inactive after 90 days (suggestion)|

**Note:** the unknown level is not midway between green and red: it indicates a lack of assessment and does not mean the site is safe. **Under review** (TorzonMarket) is a provisional state between yellow and red, and the conduct is that of red. **Not rated** (AirVPN) means there is no risk notice yet; the same care as for unknown applies. The rule is: downgrading is quick, upgrading is slow.

## 5. Risk map

The map shows all sites by category, coloured by risk level.

![Figure](assets/Dark_Web_Report_v1.3_EN-GB-fig1.png)

_Green: low risk. Yellow: moderate risk. Red: extreme risk, do not access. Orange/split: under review. Grey: unknown or not rated._

## 6. Identifiers and folder structure

As on the Surface Web, where each site has an identifier in the WEB-NNN pattern, each dark web site receives an identifier in the repository, in the DARK-NNN-Site-Name pattern: the DARK prefix, a three-digit number and the site's name.

- A single global numbering, from 001 to 043, not restarting in each category.
- Each site sits in its category's folder, so the numbers within a category are not necessarily continuous (sites 038 to 043 were added later).
- In texts and reports each site is cited by name only. The identifier serves to organise folders, and this section is where it is listed.

### Category folders and identifier ranges

|Category folder|Identifiers|Sites|
|---|---|---|
|Illegal-Markets|DARK-006 to 017, DARK-038 to 041|16|
|Digital-Libraries|DARK-018 to 019|2|
|Forums-Communities|DARK-025 to 030, DARK-042|7|
|News-Journalism|DARK-020|1|
|Bitcoin-Cryptocurrency|DARK-001 to 005, DARK-035|6|
|Other-Services|DARK-021 to 024, DARK-031 to 034, DARK-036 to 037, DARK-043|11|
|**Total**|DARK-001 to 043|43|

### Identifiers of all sites

|Folder identifier|Level|Folder identifier|Level|
|---|---|---|---|
|DARK-001-Dark-Mixer|**YELLOW**|DARK-023-Onion-Share|**GREEN**|
|DARK-002-EasyCoin|**YELLOW**|DARK-024-Cryptostorm|**GREEN**|
|DARK-003-MixaBit|**YELLOW**|DARK-025-Shadow-Wiki|**YELLOW**|
|DARK-004-OnionWallet|**UNKNOWN**|DARK-026-Cebulka|**YELLOW**|
|DARK-005-VirginBitcoins|**UNKNOWN**|DARK-027-Breaking-Bad|**YELLOW**|
|DARK-006-DCdutchconnectionUK|**RED**|DARK-028-Tenebris|**YELLOW**|
|DARK-007-DrChronic|**RED**|DARK-029-PsychonautWiki|**GREEN**|
|DARK-008-TomAndJerry|**RED**|DARK-030-OnionForum|**UNKNOWN**|
|DARK-009-420Prime|**RED**|DARK-031-Dig-AI|**YELLOW**|
|DARK-010-Bipharma|**RED**|DARK-032-Whonix|**GREEN**|
|DARK-011-Dark-Web-Hackers|**RED**|DARK-033-QubeOS|**GREEN**|
|DARK-012-AccMarket|**RED**|DARK-034-Tor-Project|**GREEN**|
|DARK-013-DarkMining|**RED**|DARK-035-Infinity|**YELLOW**|
|DARK-014-USAcitizenship|**RED**|DARK-036-Mullvad-VPN|**GREEN**|
|DARK-015-USFakeID|**RED**|DARK-037-AirVPN|**UNRATED**|
|DARK-016-UKpassports|**RED**|DARK-038-Torzon-Market|**UNDER REVIEW**|
|DARK-017-Guns-and-Ammo -Store|**RED**|DARK-039-Deep-Market|**RED**|
|DARK-018-Imperial-Library|**GREEN**|DARK-040-BriansClub|**RED**|
|DARK-019-Comic-Book-Library|**GREEN**|DARK-041-MediMart-Drugstore|**RED**|
|DARK-020-Dark-Net-News|**YELLOW**|DARK-042-Darknet-Army-Forum|**RED**|
|DARK-021-Bible4u|**GREEN**|DARK-043-DarkSearch|**RED**|
|DARK-022-CIA|**GREEN**|||

## 7. Site categories

_† Description inferred from the site's name and category; not confirmed._

### 7.1 Illegal Markets · 16 sites

**Function:** platforms for buying and selling illegal products and services, such as drugs, weapons, fake documents, stolen accounts and cards, and criminal services.

|Site|Level|Description|Action|
|---|---|---|---|
|DCdutchconnectionUK|**RED**|Drug trafficking between the UK and the Netherlands|DO NOT ACCESS · individual report|
|DrChronic|**RED**|Sale of marijuana|DO NOT ACCESS · individual report|
|TomAndJerry|**RED**|Sale of cocaine|DO NOT ACCESS · individual report|
|420Prime|**RED**|Sale of cannabis|DO NOT ACCESS · individual report|
|Bipharma|**RED**|The largest drug pharmacy in Europe|DO NOT ACCESS · individual report|
|Dark Web Hackers|**RED**|Hiring criminal hackers|DO NOT ACCESS · individual report|
|AccMarket|**RED**|Sale of premium PayPal, eBay and bank accounts|DO NOT ACCESS · individual report|
|DarkMining|**RED**|Bitcoin mining with stolen electricity|DO NOT ACCESS · individual report|
|USAcitizenship|**RED**|Offer of American citizenship|DO NOT ACCESS · individual report|
|USFakeID|**RED**|Shop selling fake US identity documents|DO NOT ACCESS · individual report|
|UKpassports|**RED**|Fake British passports|DO NOT ACCESS · individual report|
|Guns and Ammo Store|**RED**|Sale of weapons|DO NOT ACCESS · individual report|
|Torzon Market|**UNDER REVIEW**|Illicit market, under review: red-level conduct|DO NOT ACCESS · under review, treat as red|
|Deep Market|**RED**|Illicit market (site deactivated)|DO NOT ACCESS · individual report|
|BriansClub|**RED**|Illicit card market †|DO NOT ACCESS · individual report|
|MediMart Drugstore|**RED**|Illicit drug pharmacy †|DO NOT ACCESS · individual report|

- Of the 16 sites, 15 are red and 1 (TorzonMarket) is under review with red-level conduct: it must be treated as red. The extreme risk comes from the illegal nature of what they offer, the scams and traps common in this environment, and criminal liability.
- None was accessed. Each has an individual report with the description, an illustrative image, the reasons for the level and prevention guidance. Deep Market was described as deactivated.
- No tool, including Tor Browser and a VPN, makes access safe or legal.

### 7.2 Digital Libraries · 2 sites

**Function:** digital collections of books and comics, available to read and download.

|Site|Level|Description|Action|
|---|---|---|---|
|Imperial Library|**GREEN**|Digital library of books †|Access allowed, with good practice|
|Comic Book Library|**GREEN**|Digital library of comics †|Access allowed, with good practice|

- Both sites are green: considered safe to access and explore from a technical point of view.
- Note: works may be protected by copyright, and downloading them may be illegal under local law. Know your local legislation.
- If you download a file, check its origin and open it outside Tor, with up-to-date antivirus software.

### 7.3 Forums & Communities · 7 sites

**Function:** spaces for discussion and collective knowledge, with content created by the users themselves.

|Site|Level|Description|Action|
|---|---|---|---|
|Shadow Wiki|**YELLOW**|Wiki and community †|Extra caution, no downloads|
|Cebulka|**YELLOW**|Largest Polish community on the Tor network|Extra caution, no downloads|
|Breaking Bad|**YELLOW**|Largest chemistry community|Extra caution, no downloads|
|Tenebris|**YELLOW**|The "Reddit of the dark web"|Extra caution, no downloads|
|PsychonautWiki|**GREEN**|A wiki on the Tor network|Access allowed, with good practice|
|OnionForum|**UNKNOWN**|Forum †|No information, no access|
|Darknet Army Forum|**RED**|Hacking and card-cloning forum|DO NOT ACCESS · individual report|

- 4 yellow (Shadow Wiki, Cebulka, Breaking Bad and Tenebris): user-generated content and variable moderation prevent a green rating.
- Darknet Army Forum is red: a hacking and card-cloning forum, with leaked data and "verified vendors". It must not be accessed.
- PsychonautWiki is green, and OnionForum has unknown risk: the rule "no information, no access" applies.
- Chemistry communities, such as Breaking Bad, may discuss controlled substances: do not follow or share instructions for illegal activities.

### 7.4 News & Journalism · 1 site

**Function:** information and coverage of matters related to the dark web.

|Site|Level|Description|Action|
|---|---|---|---|
|Dark Net News|**YELLOW**|News about the dark web|Extra caution, no|
||||downloads|

- Dark Net News is yellow: dark web news may link to higher-risk sites, and the content should be checked against other sources.

### 7.5 Bitcoin & Cryptocurrency · 6 sites

**Function:** financial services using cryptocurrency, such as wallets, exchange and mixing services (mixers).

|Site|Level|Description|Action|
|---|---|---|---|
|Dark Mixer|**YELLOW**|Bitcoin mixing service †|Extra caution, no downloads|
|EasyCoin|**YELLOW**|Bitcoin service †|Extra caution, no downloads|
|MixaBit|**YELLOW**|Bitcoin mixing service †|Extra caution, no downloads|
|OnionWallet|**UNKNOWN**|Cryptocurrency wallet †|No information, no access|
|VirginBitcoins|**UNKNOWN**|Bitcoin service †|No information, no access|
|Infinity|**YELLOW**|Bitcoin service †|Extra caution, no downloads|

- 4 yellow (Dark Mixer, EasyCoin, MixaBit and Infinity) and 2 unknown (OnionWallet and VirginBitcoins). For the unknown ones, the rule "no information, no access" applies.
- This is the category with the most financial risk: services that receive funds may be scams, and cryptocurrency transactions are irreversible.
- Mixing services may be regulated or banned in some jurisdictions and may raise suspicion of money laundering. Even at yellow, they need legal attention.

### 7.6 Other Services · 11 sites

**Function:** assorted services: institutional, religious, privacy, operating systems, artificial intelligence, search and file sharing.

|Site|Level|Description|Action|
|---|---|---|---|
|Bible4u|**GREEN**|Biblical site|Access allowed, with good practice|
|CIA|**GREEN**|Official CIA site on the Tor network|Access allowed, with good practice|
|Onion Share|**GREEN**|File sharing over the Tor network †|Access allowed, with good practice|
|Cryptostorm|**GREEN**|Privacy (VPN) service †|Access allowed, with good practice|
|Dig-AI|**YELLOW**|Artificial intelligence service †|Extra caution, no downloads|
|Whonix|**GREEN**|Privacy-focused operating system built on Tor †|Access allowed, with good practice|
|QubeOS|**GREEN**|Security-focused operating system †|Access allowed, with good practice|
|Tor Project|**GREEN**|Tor Project site †|Access allowed, with good practice|
|Mullvad VPN|**GREEN**|VPN service †|Access allowed, with good practice|
|AirVPN|**UNRATED**|VPN service † (no risk rating yet)|Not rated: no access until assessed|
|DarkSearch|**RED**|Darknet search engine with AI (DarkBERT)|DO NOT ACCESS · individual report|

- 8 green (Bible4u, CIA, Onion Share, Cryptostorm, Whonix, QubeOS, Tor Project and Mullvad VPN), 1 yellow (Dig-AI), 1 red (DarkSearch) and 1 not rated (AirVPN).
- DarkSearch is red because a cutting-edge darknet search engine can make it much easier to reach the worst places on the dark web. The site does not necessarily sell anything illegal; the risk lies in facilitating access. It must not be accessed or used to look for sites.
- AirVPN has no risk notice in the folder yet: until assessed, it should not be treated as green.
- Always confirm the .onion address from an official source, especially for institutions such as the CIA, a common target for imitations.

## 8. Overall analysis

|Category|Green|Yellow|Red|Under review|Unknown|Not rated|Total|
|---|---|---|---|---|---|---|---|
|Illegal Markets|0|0|15|0|1|0|16|
|Digital Libraries|2|0|0|0|0|0|2|
|Forums & Communities|1|4|1|1|0|0|7|
|News & Journalism|0|1|0|0|0|0|1|
|Bitcoin & Cryptocurrency|0|4|0|2|0|0|6|
|Other Services|8|1|1|0|0|1|11|
|**Total**|**11**|**10**|**17**|**3**|**1**|**1**|**43**|

- Extreme risk is concentrated in Illegal Markets (15 red plus TorzonMarket under review), with one red in Forums (Darknet Army Forum) and one in Other Services (DarkSearch).
- Categories with user-generated content (forums and news) are mostly yellow.
- Institutional, privacy and system services are green.
- The cryptocurrency category combines yellow and unknown and carries the most financial risk among the non-illicit ones.
- The 3 unknown sites and the not-rated site need more information before they can be reclassified.

### Recommendations

- Reassess green and unknown sites every 30 days and yellow ones every 15 days, as suggested in the risk notices.
- Set a level for AirVPN and complete the review of TorzonMarket (yellow or red).
- Gather information on OnionForum, OnionWallet and VirginBitcoins via the Surface Web, without accessing them, in order to reclassify them.
- Record the evidence that led to Bipharma's reclassification to red.
- Keep red sites unaccessed and with no address recorded.
- Complete the descriptions marked † using reliable sources.

## 9. Limitations

- The classification holds for the date of the report and may change: sites go down and change owners and behaviour.
- The information was supplied by the repository's maintainer and has not been independently verified.
- Short descriptions, especially those marked †, do not replace a detailed assessment.
- This document lists no addresses, does not recommend accessing any site and does not replace legal advice.

## 10. Related documents

- Tor Browser and Mullvad VPN documentation.
- ChatGPT, Gemini, Claude and Grok documentation.
- Risk notices: green, yellow, red and unknown.
- Individual reports for the red sites and TorzonMarket.
- Documentation of dark web level reassessments.
- Dark Web Map v1.3 and Complete Web Map v1.3.

Using Tor is legal in most countries, but everyone must know and comply with the law where they are. Illegal activities remain illegal on the Tor network.

---

<sub>Part of the <a href="../../../README.md">WebAtlas</a> project · Educational and cybersecurity research use only · No .onion addresses are recorded.</sub>
