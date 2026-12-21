[🌐 WebAtlas](../../../README.md) › [Updates](../..) › [1.4](..) › [Reports](.)

# 🧩 Symbols and Corrections Report · WebAtlas 1.4

_Where each symbol comes from, what was corrected in version 1.4 and what remains to be done_

![WebAtlas 1.4](https://img.shields.io/badge/WebAtlas-1.4-0f766e?style=for-the-badge) ![Language: EN-GB](https://img.shields.io/badge/Language-EN--GB-2563eb?style=for-the-badge) ![Symbols · Corrections](https://img.shields.io/badge/Symbols%20%C2%B7%20Corrections-111827?style=for-the-badge)

| Field | Value |
|---|---|
| Document | Symbols and Corrections Report · British English |
| Version | WebAtlas 1.4 |
| Date | 21 December 2026 |
| Also available in | 🇧🇷 [Português](Relatorio_Simbolos_e_Correcoes_v1.4_PT-BR.md) |

## Contents

1. [Summary](#1-summary)
2. [Surface Web symbols: method](#2-surface-web-symbols-method)
3. [Surface Web symbols: table](#3-surface-web-symbols-table)
4. [Dark Web symbols](#4-dark-web-symbols)
5. [Reference image: errors found](#5-reference-image-errors-found)
6. [Corrections applied in 1.4](#6-corrections-applied-in-14)
7. [Inconsistencies recorded but not changed](#7-inconsistencies-recorded-but-not-changed)
8. [Dark Web review](#8-dark-web-review)
9. [Privacy: addresses visible in the evidence](#9-privacy-addresses-visible-in-the-evidence)

## 1. Summary

- **81 official symbols** for the Surface Web: 43 vector symbols from open-source icon sets and 38 cropped from the evidence captured from the sites themselves. All are in [`assets/logos/surface`](../../../assets/logos/surface), with [`sources.json`](../../../assets/logos/surface/sources.json) recording the origin of each one.
- **43 Dark Web symbols**, the illustrative symbols of the 1.3 Dark Web map, extracted to [`assets/logos/dark`](../../../assets/logos/dark) so that site cards and documents can show them.
- The reference image supplied for version 1.4 (the "Surface Web Directory" poster) was used as a guide to the symbols, but it **contains numbering errors**; the repository data prevailed (section 5).
- **Corrections:** three catalogue entries (WEB-055, WEB-063, WEB-070), one site README (WEB-063, Portuguese description) and two Dark Web folders without individual documents for their real level (DARK-010, DARK-014).

## 2. Surface Web symbols: method

1. **Vector first.** When the brand is available in an open-source icon set, the SVG was taken from it and rendered to PNG. Sets used (via the Iconify collections): **SVG Logos** (`logos`, CC0 1.0), **Simple Icons** (`simple-icons`, CC0 1.0), **Skill Icons** (`skill-icons`, MIT), **Devicon** (`devicon`, MIT). The SVGs are kept in [`assets/logos/surface/svg`](../../../assets/logos/surface/svg).
2. **Evidence second.** When there was no reliable vector, the symbol was cropped from `screenshots.pdf` in the site's own folder — that is, the logo exactly as the site showed it on the capture date. The crop box is recorded in `sources.json`.
3. **Marks for small sizes.** For 14 sites whose logo is a long wordmark, a compact mark was also saved (`WEB-XXX-mark.png`) and is used in the maps: `WEB-019`, `WEB-022`, `WEB-029`, `WEB-038`, `WEB-039`, `WEB-041`, `WEB-068`, `WEB-069`, `WEB-070`, `WEB-071`, `WEB-074`, `WEB-077`, `WEB-079`, `WEB-081`.
4. **Checks.** A contact sheet with the 81 symbols was compared, one by one, with the site names and with the reference image.

> [!IMPORTANT]
> The symbols are **trademarks of their respective owners**. They are used only to identify the sites in an educational catalogue; WebAtlas has no connection with the brands and the symbols do not imply endorsement. Licences of the icon sets cover the drawings, not the trademarks.

## 3. Surface Web symbols: table

| Symbol | ID | Site | Type | Source |
|:---:|---|---|---|---|
| <img src="../../../assets/logos/surface/WEB-001.png" alt="Facebook" height="20"> | [`WEB-001`](../../../Surface%20Web/Social-Networks/WEB-001-Facebook) | Facebook | Vector | SVG Logos · `logos:facebook` |
| <img src="../../../assets/logos/surface/WEB-002.png" alt="Instagram" height="20"> | [`WEB-002`](../../../Surface%20Web/Social-Networks/WEB-002-Instagram) | Instagram | Vector | Skill Icons · `skill-icons:instagram` |
| <img src="../../../assets/logos/surface/WEB-003.png" alt="X" height="20"> | [`WEB-003`](../../../Surface%20Web/Social-Networks/WEB-003-X) | X | Vector | Simple Icons · `simple-icons:x` |
| <img src="../../../assets/logos/surface/WEB-004.png" alt="LinkedIn" height="20"> | [`WEB-004`](../../../Surface%20Web/Social-Networks/WEB-004-Linkedin) | LinkedIn | Vector | SVG Logos · `logos:linkedin-icon` |
| <img src="../../../assets/logos/surface/WEB-005.png" alt="TikTok" height="20"> | [`WEB-005`](../../../Surface%20Web/Social-Networks/WEB-005-TikTok) | TikTok | Vector | SVG Logos · `logos:tiktok-icon` |
| <img src="../../../assets/logos/surface/WEB-006.png" alt="Pinterest" height="20"> | [`WEB-006`](../../../Surface%20Web/Social-Networks/WEB-006-Pinterest) | Pinterest | Vector | SVG Logos · `logos:pinterest` |
| <img src="../../../assets/logos/surface/WEB-007.png" alt="Snapchat" height="20"> | [`WEB-007`](../../../Surface%20Web/Social-Networks/WEB-007-Snapchat) | Snapchat | Vector | Simple Icons · `simple-icons:snapchat` — composed on brand yellow |
| <img src="../../../assets/logos/surface/WEB-008.png" alt="Threads" height="20"> | [`WEB-008`](../../../Surface%20Web/Social-Networks/WEB-008-Threads) | Threads | Vector | SVG Logos · `logos:threads-icon` |
| <img src="../../../assets/logos/surface/WEB-009.png" alt="Mastodon" height="20"> | [`WEB-009`](../../../Surface%20Web/Social-Networks/WEB-009-Mastodon) | Mastodon | Vector | SVG Logos · `logos:mastodon-icon` |
| <img src="../../../assets/logos/surface/WEB-010.png" alt="Bluesky" height="20"> | [`WEB-010`](../../../Surface%20Web/Social-Networks/WEB-010-Bluesky) | Bluesky | Vector | SVG Logos · `logos:bluesky` |
| <img src="../../../assets/logos/surface/WEB-011.png" alt="Discord" height="20"> | [`WEB-011`](../../../Surface%20Web/Social-Networks/WEB-11-Discord) | Discord | Vector | SVG Logos · `logos:discord-icon` |
| <img src="../../../assets/logos/surface/WEB-012.png" alt="BBC News" height="20"> | [`WEB-012`](../../../Surface%20Web/News/WEB-012-BBC%20News) | BBC News | Vector | Simple Icons · `simple-icons:bbc` |
| <img src="../../../assets/logos/surface/WEB-013.png" alt="Folha de S.Paulo" height="20"> | [`WEB-013`](../../../Surface%20Web/News/WEB-013-Folha%20de%20S.Paulo) | Folha de S.Paulo | Evidence | [`screenshots.pdf`](../../../Surface%20Web/News/WEB-013-Folha%20de%20S.Paulo/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-014.png" alt="The New York Times" height="20"> | [`WEB-014`](../../../Surface%20Web/News/WEB-014-The%20New%20York%20Time) | The New York Times | Vector | Simple Icons · `simple-icons:newyorktimes` |
| <img src="../../../assets/logos/surface/WEB-015.png" alt="The Economist" height="20"> | [`WEB-015`](../../../Surface%20Web/News/WEB-015-The%20economist) | The Economist | Evidence | [`screenshots.pdf`](../../../Surface%20Web/News/WEB-015-The%20economist/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-016.png" alt="G1" height="20"> | [`WEB-016`](../../../Surface%20Web/News/WEB-016-G1) | G1 | Evidence | [`screenshots.pdf`](../../../Surface%20Web/News/WEB-016-G1/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-017.png" alt="UOL Notícias" height="20"> | [`WEB-017`](../../../Surface%20Web/News/WEB-017-UOL%20Noticias) | UOL Notícias | Evidence | [`screenshots.pdf`](../../../Surface%20Web/News/WEB-017-UOL%20Noticias/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-018.png" alt="CNN" height="20"> | [`WEB-018`](../../../Surface%20Web/News/WEB-018-CNN) | CNN | Vector | Simple Icons · `simple-icons:cnn` — white on brand red |
| <img src="../../../assets/logos/surface/WEB-019.png" alt="Reuters" height="20"> | [`WEB-019`](../../../Surface%20Web/News/WEB-019-Reuters) | Reuters | Evidence | [`screenshots.pdf`](../../../Surface%20Web/News/WEB-019-Reuters/screenshots.pdf) · mark for small sizes |
| <img src="../../../assets/logos/surface/WEB-020.png" alt="Associated Press" height="20"> | [`WEB-020`](../../../Surface%20Web/News/WEB-020-Associated-Press) | Associated Press | Evidence | [`screenshots.pdf`](../../../Surface%20Web/News/WEB-020-Associated-Press/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-021.png" alt="Deutsche Welle" height="20"> | [`WEB-021`](../../../Surface%20Web/News/WEB-021-Deutsche%20welle) | Deutsche Welle | Vector | Simple Icons · `simple-icons:deutschewelle` |
| <img src="../../../assets/logos/surface/WEB-022.png" alt="Yahoo" height="20"> | [`WEB-022`](../../../Surface%20Web/Web-Portals/WEB-022-Yahoo) | Yahoo | Vector | SVG Logos · `logos:yahoo` |
| <img src="../../../assets/logos/surface/WEB-023.png" alt="ESPN" height="20"> | [`WEB-023`](../../../Surface%20Web/Sports/WEB-023-ESPN) | ESPN | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Sports/WEB-023-ESPN/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-024.png" alt="Olympics" height="20"> | [`WEB-024`](../../../Surface%20Web/Sports/WEB-024-Olympics) | Olympics | Drawn | Olympic rings drawn in the official colours |
| <img src="../../../assets/logos/surface/WEB-025.png" alt="UFC" height="20"> | [`WEB-025`](../../../Surface%20Web/Sports/WEB-025-UFC) | UFC | Vector | Simple Icons · `simple-icons:ufc` |
| <img src="../../../assets/logos/surface/WEB-026.png" alt="FIFA" height="20"> | [`WEB-026`](../../../Surface%20Web/Sports/WEB-026-FIFA) | FIFA | Vector | Simple Icons · `simple-icons:fifa` |
| <img src="../../../assets/logos/surface/WEB-027.png" alt="Formula 1" height="20"> | [`WEB-027`](../../../Surface%20Web/Sports/WEB-027-Formula%201) | Formula 1 | Vector | Simple Icons · `simple-icons:f1` |
| <img src="../../../assets/logos/surface/WEB-028.png" alt="NBA" height="20"> | [`WEB-028`](../../../Surface%20Web/Sports/WEB-028-NBA) | NBA | Vector | Simple Icons · `simple-icons:nba` |
| <img src="../../../assets/logos/surface/WEB-029.png" alt="IBJJF" height="20"> | [`WEB-029`](../../../Surface%20Web/Sports/WEB-029-IBJJF) | IBJJF | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Sports/WEB-029-IBJJF/screenshots.pdf) · mark for small sizes |
| <img src="../../../assets/logos/surface/WEB-030.png" alt="IJF" height="20"> | [`WEB-030`](../../../Surface%20Web/Sports/WEB-030-IJF) | IJF | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Sports/WEB-030-IJF/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-031.png" alt="bet365" height="20"> | [`WEB-031`](../../../Surface%20Web/Betting/WEB-031-Bet365) | bet365 | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Betting/WEB-031-Bet365/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-032.png" alt="Betano" height="20"> | [`WEB-032`](../../../Surface%20Web/Betting/WEB-032-Betano) | Betano | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Betting/WEB-032-Betano/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-033.png" alt="Betfair" height="20"> | [`WEB-033`](../../../Surface%20Web/Betting/WEB-033-Betfair) | Betfair | Vector | Simple Icons · `simple-icons:betfair` |
| <img src="../../../assets/logos/surface/WEB-034.png" alt="Governo Federal do Brasil" height="20"> | [`WEB-034`](../../../Surface%20Web/Government/WEB-034-Gov-BR) | Governo Federal do Brasil | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Government/WEB-034-Gov-BR/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-035.png" alt="USA.gov" height="20"> | [`WEB-035`](../../../Surface%20Web/Government/WEB-035-USA-Gov) | USA.gov | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Government/WEB-035-USA-Gov/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-036.png" alt="GOV.UK" height="20"> | [`WEB-036`](../../../Surface%20Web/Government/WEB-036-Gov-UK) | GOV.UK | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Government/WEB-036-Gov-UK/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-037.png" alt="Portal da Transparência" height="20"> | [`WEB-037`](../../../Surface%20Web/Government/WEB-037-Portal%20da%20Transparencia) | Portal da Transparência | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Government/WEB-037-Portal%20da%20Transparencia/screenshots.pdf) — gov.br identity taken from the WEB-034 evidence, because the WEB-037 evidence shows another site |
| <img src="../../../assets/logos/surface/WEB-038.png" alt="German Federal Government" height="20"> | [`WEB-038`](../../../Surface%20Web/Government/WEB-038-Germany-Gov) | German Federal Government | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Government/WEB-038-Germany-Gov/screenshots.pdf) · mark for small sizes |
| <img src="../../../assets/logos/surface/WEB-039.png" alt="Finland Government Services" height="20"> | [`WEB-039`](../../../Surface%20Web/Government/WEB-039-Finland-Gov) | Finland Government Services | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Government/WEB-039-Finland-Gov/screenshots.pdf) · mark for small sizes |
| <img src="../../../assets/logos/surface/WEB-040.png" alt="FBI" height="20"> | [`WEB-040`](../../../Surface%20Web/Intelligence-Investigation/WEB-040-FBI) | FBI | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Intelligence-Investigation/WEB-040-FBI/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-041.png" alt="CIA" height="20"> | [`WEB-041`](../../../Surface%20Web/Intelligence-Investigation/WEB-041-CIA) | CIA | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Intelligence-Investigation/WEB-041-CIA/screenshots.pdf) · mark for small sizes |
| <img src="../../../assets/logos/surface/WEB-042.png" alt="FSB" height="20"> | [`WEB-042`](../../../Surface%20Web/Intelligence-Investigation/WEB-042-FSB) | FSB | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Intelligence-Investigation/WEB-042-FSB/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-043.png" alt="INTERPOL" height="20"> | [`WEB-043`](../../../Surface%20Web/Intelligence-Investigation/WEB-043-Interpol) | INTERPOL | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Intelligence-Investigation/WEB-043-Interpol/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-044.png" alt="NSA" height="20"> | [`WEB-044`](../../../Surface%20Web/Intelligence-Investigation/WEB-044-NSA) | NSA | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Intelligence-Investigation/WEB-044-NSA/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-045.png" alt="CISA" height="20"> | [`WEB-045`](../../../Surface%20Web/Intelligence-Investigation/WEB-045-CISA) | CISA | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Intelligence-Investigation/WEB-045-CISA/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-046.png" alt="Polícia Federal" height="20"> | [`WEB-046`](../../../Surface%20Web/Intelligence-Investigation/WEB-046-Policia-Federal) | Polícia Federal | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Intelligence-Investigation/WEB-046-Policia-Federal/screenshots.pdf) — the Federal Police site is published under gov.br, whose identity heads the page |
| <img src="../../../assets/logos/surface/WEB-047.png" alt="Arch Linux" height="20"> | [`WEB-047`](../../../Surface%20Web/Operating-Systems/WEB-047-Arch%20Linux) | Arch Linux | Vector | Simple Icons · `simple-icons:archlinux` |
| <img src="../../../assets/logos/surface/WEB-048.png" alt="Debian" height="20"> | [`WEB-048`](../../../Surface%20Web/Operating-Systems/WEB-048-Debian) | Debian | Vector | SVG Logos · `logos:debian` |
| <img src="../../../assets/logos/surface/WEB-049.png" alt="Windows" height="20"> | [`WEB-049`](../../../Surface%20Web/Operating-Systems/WEB-049-Windows) | Windows | Vector | SVG Logos · `logos:microsoft-windows-icon` |
| <img src="../../../assets/logos/surface/WEB-050.png" alt="FreeBSD" height="20"> | [`WEB-050`](../../../Surface%20Web/Operating-Systems/WEB-050-FreeBSD) | FreeBSD | Vector | SVG Logos · `logos:freebsd` |
| <img src="../../../assets/logos/surface/WEB-051.png" alt="Kali Linux" height="20"> | [`WEB-051`](../../../Surface%20Web/Operating-Systems/WEB-051-Kali%20Linux) | Kali Linux | Vector | Devicon · `devicon:kalilinux` |
| <img src="../../../assets/logos/surface/WEB-052.png" alt="Ubuntu" height="20"> | [`WEB-052`](../../../Surface%20Web/Operating-Systems/WEB-052-Ubuntu) | Ubuntu | Vector | Simple Icons · `simple-icons:ubuntu` |
| <img src="../../../assets/logos/surface/WEB-053.png" alt="Fedora" height="20"> | [`WEB-053`](../../../Surface%20Web/Operating-Systems/WEB-053-Fedora) | Fedora | Vector | SVG Logos · `logos:fedora` |
| <img src="../../../assets/logos/surface/WEB-054.png" alt="Linux Mint" height="20"> | [`WEB-054`](../../../Surface%20Web/Operating-Systems/WEB-054-Linux%20Mint) | Linux Mint | Vector | SVG Logos · `logos:linux-mint` |
| <img src="../../../assets/logos/surface/WEB-055.png" alt="TempleOS" height="20"> | [`WEB-055`](../../../Surface%20Web/Operating-Systems/WEB-055-TempleOS) | TempleOS | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Operating-Systems/WEB-055-TempleOS/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-056.png" alt="Reddit" height="20"> | [`WEB-056`](../../../Surface%20Web/Communities/WEB-056-Reddit) | Reddit | Vector | SVG Logos · `logos:reddit-icon` |
| <img src="../../../assets/logos/surface/WEB-057.png" alt="Stack Overflow" height="20"> | [`WEB-057`](../../../Surface%20Web/Communities/WEB-057-Stack%20Overflow) | Stack Overflow | Vector | SVG Logos · `logos:stackoverflow-icon` |
| <img src="../../../assets/logos/surface/WEB-058.png" alt="GitHub" height="20"> | [`WEB-058`](../../../Surface%20Web/Development-Technology/WEB-058-Github) | GitHub | Vector | SVG Logos · `logos:github-icon` |
| <img src="../../../assets/logos/surface/WEB-059.png" alt="Cloudflare" height="20"> | [`WEB-059`](../../../Surface%20Web/Development-Technology/WEB-059-Cloudflare) | Cloudflare | Vector | SVG Logos · `logos:cloudflare-icon` |
| <img src="../../../assets/logos/surface/WEB-060.png" alt="OWASP" height="20"> | [`WEB-060`](../../../Surface%20Web/Development-Technology/WEB-060-OWASP) | OWASP | Vector | Simple Icons · `simple-icons:owasp` |
| <img src="../../../assets/logos/surface/WEB-061.png" alt="Mozilla" height="20"> | [`WEB-061`](../../../Surface%20Web/Development-Technology/WEB-61-Mozilla) | Mozilla | Vector | Simple Icons · `simple-icons:mozilla` |
| <img src="../../../assets/logos/surface/WEB-062.png" alt="GNU" height="20"> | [`WEB-062`](../../../Surface%20Web/Development-Technology/WEB-62-GNU) | GNU | Vector | SVG Logos · `logos:gnu` |
| <img src="../../../assets/logos/surface/WEB-063.png" alt="YouTube" height="20"> | [`WEB-063`](../../../Surface%20Web/Video-Plataforms/WEB-063-Youtube) | YouTube | Vector | SVG Logos · `logos:youtube-icon` |
| <img src="../../../assets/logos/surface/WEB-064.png" alt="Wikipedia" height="20"> | [`WEB-064`](../../../Surface%20Web/Knowledge/WEB-064-Wikipedia) | Wikipedia | Vector | Simple Icons · `simple-icons:wikipedia` |
| <img src="../../../assets/logos/surface/WEB-065.png" alt="Internet Archive" height="20"> | [`WEB-065`](../../../Surface%20Web/Knowledge/WEB-065-Internet%20archive) | Internet Archive | Vector | Simple Icons · `simple-icons:internetarchive` |
| <img src="../../../assets/logos/surface/WEB-066.png" alt="NASA" height="20"> | [`WEB-066`](../../../Surface%20Web/Knowledge/WEB-066-Nasa) | NASA | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Knowledge/WEB-066-Nasa/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-067.png" alt="Poki" height="20"> | [`WEB-067`](../../../Surface%20Web/Games/WEB-067-Poki) | Poki | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Games/WEB-067-Poki/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-068.png" alt="1001 Jogos" height="20"> | [`WEB-068`](../../../Surface%20Web/Games/WEB-068-1001Jogos) | 1001 Jogos | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Games/WEB-068-1001Jogos/screenshots.pdf) · mark for small sizes |
| <img src="../../../assets/logos/surface/WEB-069.png" alt="Click Jogos" height="20"> | [`WEB-069`](../../../Surface%20Web/Games/WEB-069-Click%20Jogos) | Click Jogos | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Games/WEB-069-Click%20Jogos/screenshots.pdf) · mark for small sizes |
| <img src="../../../assets/logos/surface/WEB-070.png" alt="Monou" height="20"> | [`WEB-070`](../../../Surface%20Web/Games/WEB-070-Monou) | Monou | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Games/WEB-070-Monou/screenshots.pdf) · mark for small sizes |
| <img src="../../../assets/logos/surface/WEB-071.png" alt="Bank of America" height="20"> | [`WEB-071`](../../../Surface%20Web/Banks/WEB-071-Bank-Of-America) | Bank of America | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Banks/WEB-071-Bank-Of-America/screenshots.pdf) · mark for small sizes |
| <img src="../../../assets/logos/surface/WEB-072.png" alt="Nubank" height="20"> | [`WEB-072`](../../../Surface%20Web/Banks/WEB-072-Nubank) | Nubank | Vector | Simple Icons · `simple-icons:nubank` |
| <img src="../../../assets/logos/surface/WEB-073.png" alt="Mercado Pago" height="20"> | [`WEB-073`](../../../Surface%20Web/Banks/WEB-073-Mercado-Pago) | Mercado Pago | Vector | Simple Icons · `simple-icons:mercadopago` |
| <img src="../../../assets/logos/surface/WEB-074.png" alt="ICBC" height="20"> | [`WEB-074`](../../../Surface%20Web/Banks/WEB-074-ICBC) | ICBC | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Banks/WEB-074-ICBC/screenshots.pdf) · mark for small sizes |
| <img src="../../../assets/logos/surface/WEB-075.png" alt="JPMorgan Chase" height="20"> | [`WEB-075`](../../../Surface%20Web/Banks/WEB-075-JPMorgan-Chase) | JPMorgan Chase | Vector | Simple Icons · `simple-icons:chase` |
| <img src="../../../assets/logos/surface/WEB-076.png" alt="CAIXA" height="20"> | [`WEB-076`](../../../Surface%20Web/Banks/WEB-076-CAIXA) | CAIXA | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Banks/WEB-076-CAIXA/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-077.png" alt="BNP Paribas" height="20"> | [`WEB-077`](../../../Surface%20Web/Banks/WEB-077-BNP-Paribas) | BNP Paribas | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Banks/WEB-077-BNP-Paribas/screenshots.pdf) · mark for small sizes |
| <img src="../../../assets/logos/surface/WEB-078.png" alt="Itaú" height="20"> | [`WEB-078`](../../../Surface%20Web/Banks/WEB-078-ITAU) | Itaú | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Banks/WEB-078-ITAU/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-079.png" alt="Standard Bank" height="20"> | [`WEB-079`](../../../Surface%20Web/Banks/WEB-079-Standard-Bank) | Standard Bank | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Banks/WEB-079-Standard-Bank/screenshots.pdf) · mark for small sizes |
| <img src="../../../assets/logos/surface/WEB-080.png" alt="Commonwealth Bank" height="20"> | [`WEB-080`](../../../Surface%20Web/Banks/WEB-080-Commonwealth-Bank) | Commonwealth Bank | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Banks/WEB-080-Commonwealth-Bank/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-081.png" alt="Agricultural Bank of China (ABC)" height="20"> | [`WEB-081`](../../../Surface%20Web/Banks/WEB-081-ABC) | Agricultural Bank of China (ABC) | Evidence | [`screenshots.pdf`](../../../Surface%20Web/Banks/WEB-081-ABC/screenshots.pdf) · mark for small sizes |

## 4. Dark Web symbols

The Dark Web symbols were **not** replaced: onion sites rarely have a stable identity, and red-level sites were never accessed, so there is nothing official to reproduce. The 43 symbols of the 1.3 Dark Web map (monograms in the category colour, and a few pictograms) were extracted as 192 × 192 PNG files to [`assets/logos/dark`](../../../assets/logos/dark) and now appear on the site cards, in the new documents and in the 1.4 complete map.

- They are **WebAtlas illustrations, not logos** of the sites.
- OnionWallet (DARK-004) and VirginBitcoins (DARK-005) keep the dashed placeholder used for sites without assessment.
- In the maps the risk level is shown by the bar under each symbol, as in version 1.3.

## 5. Reference image: errors found

The image supplied with the 1.4 request ("WEBATLAS | SURFACE WEB DIRECTORY") was used to know which symbol is expected for each site. Its numbering, however, does not match the repository:

| In the image | In the repository | Decision |
|---|---|---|
| TikTok numbered `WEB-006` | TikTok is `WEB-005`; `WEB-006` is Pinterest | Repository numbering kept |
| Standard Bank (`WEB-079`) missing | Standard Bank is `WEB-079` (Banks) | Symbol obtained from its evidence |
| Mozilla repeated as `WEB-069` | Mozilla is `WEB-061`; `WEB-069` is Click Jogos | Repository numbering kept |
| Some category headings shifted in relation to the sites below them | Categories as in the catalogue | Catalogue categories kept |

The image itself was not added to the repository: it served only as a reference.

## 6. Corrections applied in 1.4

| Where | Before | After |
|---|---|---|
| [Catalogue](../../../Surface%20Web/README.md) · `WEB-055` TempleOS | "programmer; became a curiosity of computing culture." (start cut off) | "Created by a single programmer; became a curiosity of computing culture." |
| Catalogue · `WEB-063` YouTube | "entertainment, education, music and live streams." (start cut off) | "The largest video platform: entertainment, education, music and live streams." |
| Site card · `WEB-063` YouTube (PT) | "…entretenimento, educação," (end cut off) | "A maior plataforma de vídeos: entretenimento, educação, música e transmissões ao vivo." |
| Catalogue · `WEB-070` Monou | Website `—` | `monou.gg` (address recorded in the evidence) |
| [`DARK-010` Bipharma](../../../Dark%20Web/Illegal%20Markets/DARK-010-Bipharma) | Level RED in the catalogue, but only *Unknown* notices in the folder | Red-level risk reports (EN and PT) written without accessing the site; notices kept for the record |
| [`DARK-014` USAcitizenship](../../../Dark%20Web/Illegal%20Markets/DARK-014-USAcitizenshie) | Same situation | Red-level risk reports (EN and PT) written without accessing the site |
| [`DARK-037` AirVPN](../../../Dark%20Web/Other%20Services/DARK-037-AirVPN) | No document ("—" in the catalogue) | Individual documentation (EN and PT) |
| 25 Dark Web sites (green, yellow, unknown, unrated) | Only the generic level notices | Individual documentation (EN and PT) for each one |

## 7. Inconsistencies recorded but not changed

Renaming folders would break existing links and history, so these points were only recorded:

| Item | Observation |
|---|---|
| `Surface Web/Video-Plataforms` | Spelling: "Platforms" |
| `WEB-11-Discord`, `WEB-61-Mozilla`, `WEB-62-GNU` | Two-digit numbers; all other folders use three digits |
| `WEB-014-The New York Time` | Missing the final "s" of "Times" |
| `DARK-007-Choromic` | The site is DrChronic |
| `DARK-014-USAcitizenshie` | The site is USAcitizenship |
| `DARK-024-Cryptotosrm` | The site is Cryptostorm |
| `DARK-029-PsyChonautwiki` | The site is PsychonautWiki |
| `DARK-030-OnioiForum` | The site is OnionForum |
| `DARK-033-QubeOS` | The project's name is Qubes OS |
| `WEB-069` Click Jogos | Catalogue address `clickjogos.uol.com.br`; evidence at `clickjogos.com.br` |

## 8. Dark Web review

Writing the individual documents meant re-reading every capture on file. The levels were **not changed** (that is the maintainer's decision), but these recommendations were recorded in the documents:

| Site | Level (v1.3) | Recommendation |
|---|---|---|
| [`DARK-026` Cebulka](../../../Dark%20Web/Forums%20%26%20Communities/DARK-026-Cebulka) | 🟡 YELLOW | Reassess toward red: the evidence shows promoted offers from drug vendors. Treat as red meanwhile. |
| [`DARK-027` Breaking Bad](../../../Dark%20Web/Forums%20%26%20Communities/DARK-027-Breaking%20Bad) | 🟡 YELLOW | Reassess toward red: a commercial drug-market section and material on synthesis. Treat as red meanwhile. |
| [`DARK-028` Tenebris](../../../Dark%20Web/Forums%20%26%20Communities/DARK-028-Tenebris) | 🟡 YELLOW | Reassess toward red: offers of identity documents, medicines without prescription and stolen card data. Treat as red meanwhile. |
| [`DARK-005` VirginBitcoins](../../../Dark%20Web/Bitcoin%20%26%20Cryptocurrency/DARK-005-VirginBitcoins) | ⚪ UNKNOWN | If an assessment confirms the offer of discounted "virgin" bitcoins, the profile points to a scam and a higher risk. |
| [`DARK-018` Imperial Library](../../../Dark%20Web/Digital%20Libraries/DARK-018-Imperial%20Library) | 🟢 GREEN | Green level, but books may be distributed without the authors' permission (copyright). |
| [`DARK-019` Comic Book Library](../../../Dark%20Web/Digital%20Libraries/DARK-019-Comic%20Book%20Library) | 🟢 GREEN | Same copyright caveat as the Imperial Library. |
| [`DARK-036` Mullvad VPN](../../../Dark%20Web/Other%20Services/DARK-036-Mullvad-VPN) | 🟢 GREEN | The capture shows a "500 – Internal Error" page; recapture. |
| [`DARK-037` AirVPN](../../../Dark%20Web/Other%20Services/DARK-037-AirVPN) | ⚫ UNRATED | Appears to meet the green-level criteria; assess it and create its risk notices. |

## 9. Privacy: addresses visible in the evidence

Several Dark Web evidence PDFs show the site's `.onion` address in the browser's address bar, status bar or page body (for example DARK-002, DARK-019, DARK-022, DARK-026 and DARK-029). WebAtlas policy is never to record these addresses: **none was transcribed** into the new documents, and every document says so.

> [!CAUTION]
> Recommendation for the next version: redact (black out) the addresses in the Dark Web evidence PDFs before any public release of the repository, keeping the originals offline.

## Related documents

- [Surface Web report v1.4](Surface_Web_Report_v1.4_EN-GB.md)
- [Symbols folder](../../../assets/logos)
- [Surface Web catalogue](../../../Surface%20Web/README.md) · [Dark Web catalogue](../../../Dark%20Web/README.md)
- [Maps 1.4](../Map)

---

<sub>WebAtlas · version 1.4 · Educational and cybersecurity research use only · No .onion addresses are recorded.</sub>
