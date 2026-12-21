[🌐 WebAtlas](../../../README.md) › [Updates](../..) › [1.4](..) › [Reports](.)

# 🧩 Relatório de Símbolos e Correções · WebAtlas 1.4

_De onde vem cada símbolo, o que foi corrigido na versão 1.4 e o que ainda falta fazer_

![WebAtlas 1.4](https://img.shields.io/badge/WebAtlas-1.4-0f766e?style=for-the-badge) ![Idioma: PT-BR](https://img.shields.io/badge/Idioma-PT--BR-2563eb?style=for-the-badge) ![Símbolos · Correções](https://img.shields.io/badge/S%C3%ADmbolos%20%C2%B7%20Corre%C3%A7%C3%B5es-111827?style=for-the-badge)

| Campo | Valor |
|---|---|
| Documento | Relatório de Símbolos e Correções · Português |
| Versão | WebAtlas 1.4 |
| Data | 21 de dezembro de 2026 |
| Também disponível em | 🇬🇧 [English](Symbols_and_Corrections_Report_v1.4_EN-GB.md) |

## Sumário

1. [Resumo](#1-resumo)
2. [Símbolos da Surface Web: método](#2-símbolos-da-surface-web-método)
3. [Símbolos da Surface Web: tabela](#3-símbolos-da-surface-web-tabela)
4. [Símbolos da Dark Web](#4-símbolos-da-dark-web)
5. [Imagem de referência: erros encontrados](#5-imagem-de-referência-erros-encontrados)
6. [Correções aplicadas na 1.4](#6-correções-aplicadas-na-14)
7. [Inconsistências registradas e não alteradas](#7-inconsistências-registradas-e-não-alteradas)
8. [Revisão da Dark Web](#8-revisão-da-dark-web)
9. [Privacidade: endereços visíveis nas evidências](#9-privacidade-endereços-visíveis-nas-evidências)

## 1. Resumo

- **81 símbolos oficiais** para a Surface Web: 43 vetoriais, de conjuntos de ícones de código aberto, e 38 recortados das evidências capturadas dos próprios sites. Todos estão em [`assets/logos/surface`](../../../assets/logos/surface), e o [`sources.json`](../../../assets/logos/surface/sources.json) registra a origem de cada um.
- **43 símbolos da Dark Web**, os símbolos ilustrativos do mapa da Dark Web 1.3, extraídos para [`assets/logos/dark`](../../../assets/logos/dark) para que fichas e documentos possam exibi-los.
- A imagem de referência fornecida para a versão 1.4 (o pôster "Surface Web Directory") foi usada como guia para os símbolos, mas **contém erros de numeração**; prevaleceram os dados do repositório (seção 5).
- **Correções:** três entradas do catálogo (WEB-055, WEB-063, WEB-070), um README de site (WEB-063, descrição em português) e duas pastas da Dark Web sem documentos próprios para o seu nível real (DARK-010, DARK-014).

## 2. Símbolos da Surface Web: método

1. **Vetor primeiro.** Quando a marca está disponível em um conjunto de ícones de código aberto, o SVG foi obtido dele e convertido em PNG. Conjuntos usados (pelas coleções do Iconify): **SVG Logos** (`logos`, CC0 1.0), **Simple Icons** (`simple-icons`, CC0 1.0), **Skill Icons** (`skill-icons`, MIT), **Devicon** (`devicon`, MIT). Os SVGs ficam em [`assets/logos/surface/svg`](../../../assets/logos/surface/svg).
2. **Evidência em segundo lugar.** Quando não havia vetor confiável, o símbolo foi recortado do `screenshots.pdf` da pasta do próprio site — ou seja, o logotipo exatamente como o site o exibia na data da captura. A área do recorte está registrada no `sources.json`.
3. **Marcas para tamanhos pequenos.** Para 14 sites cujo logotipo é um texto longo, também foi salva uma marca compacta (`WEB-XXX-mark.png`), usada nos mapas: `WEB-019`, `WEB-022`, `WEB-029`, `WEB-038`, `WEB-039`, `WEB-041`, `WEB-068`, `WEB-069`, `WEB-070`, `WEB-071`, `WEB-074`, `WEB-077`, `WEB-079`, `WEB-081`.
4. **Conferência.** Uma folha de contato com os 81 símbolos foi comparada, um a um, com os nomes dos sites e com a imagem de referência.

> [!IMPORTANT]
> Os símbolos são **marcas de seus respectivos titulares**. São usados apenas para identificar os sites em um catálogo educacional; o WebAtlas não tem vínculo com as marcas e os símbolos não implicam endosso. As licenças dos conjuntos de ícones cobrem os desenhos, não as marcas.

## 3. Símbolos da Surface Web: tabela

| Símbolo | ID | Site | Tipo | Fonte |
|:---:|---|---|---|---|
| <img src="../../../assets/logos/surface/WEB-001.png" alt="Facebook" height="20"> | [`WEB-001`](../../../Surface%20Web/Social-Networks/WEB-001-Facebook) | Facebook | Vetorial | SVG Logos · `logos:facebook` |
| <img src="../../../assets/logos/surface/WEB-002.png" alt="Instagram" height="20"> | [`WEB-002`](../../../Surface%20Web/Social-Networks/WEB-002-Instagram) | Instagram | Vetorial | Skill Icons · `skill-icons:instagram` |
| <img src="../../../assets/logos/surface/WEB-003.png" alt="X" height="20"> | [`WEB-003`](../../../Surface%20Web/Social-Networks/WEB-003-X) | X | Vetorial | Simple Icons · `simple-icons:x` |
| <img src="../../../assets/logos/surface/WEB-004.png" alt="LinkedIn" height="20"> | [`WEB-004`](../../../Surface%20Web/Social-Networks/WEB-004-Linkedin) | LinkedIn | Vetorial | SVG Logos · `logos:linkedin-icon` |
| <img src="../../../assets/logos/surface/WEB-005.png" alt="TikTok" height="20"> | [`WEB-005`](../../../Surface%20Web/Social-Networks/WEB-005-TikTok) | TikTok | Vetorial | SVG Logos · `logos:tiktok-icon` |
| <img src="../../../assets/logos/surface/WEB-006.png" alt="Pinterest" height="20"> | [`WEB-006`](../../../Surface%20Web/Social-Networks/WEB-006-Pinterest) | Pinterest | Vetorial | SVG Logos · `logos:pinterest` |
| <img src="../../../assets/logos/surface/WEB-007.png" alt="Snapchat" height="20"> | [`WEB-007`](../../../Surface%20Web/Social-Networks/WEB-007-Snapchat) | Snapchat | Vetorial | Simple Icons · `simple-icons:snapchat` — composto sobre o amarelo da marca |
| <img src="../../../assets/logos/surface/WEB-008.png" alt="Threads" height="20"> | [`WEB-008`](../../../Surface%20Web/Social-Networks/WEB-008-Threads) | Threads | Vetorial | SVG Logos · `logos:threads-icon` |
| <img src="../../../assets/logos/surface/WEB-009.png" alt="Mastodon" height="20"> | [`WEB-009`](../../../Surface%20Web/Social-Networks/WEB-009-Mastodon) | Mastodon | Vetorial | SVG Logos · `logos:mastodon-icon` |
| <img src="../../../assets/logos/surface/WEB-010.png" alt="Bluesky" height="20"> | [`WEB-010`](../../../Surface%20Web/Social-Networks/WEB-010-Bluesky) | Bluesky | Vetorial | SVG Logos · `logos:bluesky` |
| <img src="../../../assets/logos/surface/WEB-011.png" alt="Discord" height="20"> | [`WEB-011`](../../../Surface%20Web/Social-Networks/WEB-11-Discord) | Discord | Vetorial | SVG Logos · `logos:discord-icon` |
| <img src="../../../assets/logos/surface/WEB-012.png" alt="BBC News" height="20"> | [`WEB-012`](../../../Surface%20Web/News/WEB-012-BBC%20News) | BBC News | Vetorial | Simple Icons · `simple-icons:bbc` |
| <img src="../../../assets/logos/surface/WEB-013.png" alt="Folha de S.Paulo" height="20"> | [`WEB-013`](../../../Surface%20Web/News/WEB-013-Folha%20de%20S.Paulo) | Folha de S.Paulo | Evidência | [`screenshots.pdf`](../../../Surface%20Web/News/WEB-013-Folha%20de%20S.Paulo/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-014.png" alt="The New York Times" height="20"> | [`WEB-014`](../../../Surface%20Web/News/WEB-014-The%20New%20York%20Time) | The New York Times | Vetorial | Simple Icons · `simple-icons:newyorktimes` |
| <img src="../../../assets/logos/surface/WEB-015.png" alt="The Economist" height="20"> | [`WEB-015`](../../../Surface%20Web/News/WEB-015-The%20economist) | The Economist | Evidência | [`screenshots.pdf`](../../../Surface%20Web/News/WEB-015-The%20economist/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-016.png" alt="G1" height="20"> | [`WEB-016`](../../../Surface%20Web/News/WEB-016-G1) | G1 | Evidência | [`screenshots.pdf`](../../../Surface%20Web/News/WEB-016-G1/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-017.png" alt="UOL Notícias" height="20"> | [`WEB-017`](../../../Surface%20Web/News/WEB-017-UOL%20Noticias) | UOL Notícias | Evidência | [`screenshots.pdf`](../../../Surface%20Web/News/WEB-017-UOL%20Noticias/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-018.png" alt="CNN" height="20"> | [`WEB-018`](../../../Surface%20Web/News/WEB-018-CNN) | CNN | Vetorial | Simple Icons · `simple-icons:cnn` — branco sobre o vermelho da marca |
| <img src="../../../assets/logos/surface/WEB-019.png" alt="Reuters" height="20"> | [`WEB-019`](../../../Surface%20Web/News/WEB-019-Reuters) | Reuters | Evidência | [`screenshots.pdf`](../../../Surface%20Web/News/WEB-019-Reuters/screenshots.pdf) · marca para tamanhos pequenos |
| <img src="../../../assets/logos/surface/WEB-020.png" alt="Associated Press" height="20"> | [`WEB-020`](../../../Surface%20Web/News/WEB-020-Associated-Press) | Associated Press | Evidência | [`screenshots.pdf`](../../../Surface%20Web/News/WEB-020-Associated-Press/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-021.png" alt="Deutsche Welle" height="20"> | [`WEB-021`](../../../Surface%20Web/News/WEB-021-Deutsche%20welle) | Deutsche Welle | Vetorial | Simple Icons · `simple-icons:deutschewelle` |
| <img src="../../../assets/logos/surface/WEB-022.png" alt="Yahoo" height="20"> | [`WEB-022`](../../../Surface%20Web/Web-Portals/WEB-022-Yahoo) | Yahoo | Vetorial | SVG Logos · `logos:yahoo` |
| <img src="../../../assets/logos/surface/WEB-023.png" alt="ESPN" height="20"> | [`WEB-023`](../../../Surface%20Web/Sports/WEB-023-ESPN) | ESPN | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Sports/WEB-023-ESPN/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-024.png" alt="Olympics" height="20"> | [`WEB-024`](../../../Surface%20Web/Sports/WEB-024-Olympics) | Olympics | Desenhado | Anéis olímpicos desenhados nas cores oficiais |
| <img src="../../../assets/logos/surface/WEB-025.png" alt="UFC" height="20"> | [`WEB-025`](../../../Surface%20Web/Sports/WEB-025-UFC) | UFC | Vetorial | Simple Icons · `simple-icons:ufc` |
| <img src="../../../assets/logos/surface/WEB-026.png" alt="FIFA" height="20"> | [`WEB-026`](../../../Surface%20Web/Sports/WEB-026-FIFA) | FIFA | Vetorial | Simple Icons · `simple-icons:fifa` |
| <img src="../../../assets/logos/surface/WEB-027.png" alt="Formula 1" height="20"> | [`WEB-027`](../../../Surface%20Web/Sports/WEB-027-Formula%201) | Formula 1 | Vetorial | Simple Icons · `simple-icons:f1` |
| <img src="../../../assets/logos/surface/WEB-028.png" alt="NBA" height="20"> | [`WEB-028`](../../../Surface%20Web/Sports/WEB-028-NBA) | NBA | Vetorial | Simple Icons · `simple-icons:nba` |
| <img src="../../../assets/logos/surface/WEB-029.png" alt="IBJJF" height="20"> | [`WEB-029`](../../../Surface%20Web/Sports/WEB-029-IBJJF) | IBJJF | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Sports/WEB-029-IBJJF/screenshots.pdf) · marca para tamanhos pequenos |
| <img src="../../../assets/logos/surface/WEB-030.png" alt="IJF" height="20"> | [`WEB-030`](../../../Surface%20Web/Sports/WEB-030-IJF) | IJF | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Sports/WEB-030-IJF/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-031.png" alt="bet365" height="20"> | [`WEB-031`](../../../Surface%20Web/Betting/WEB-031-Bet365) | bet365 | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Betting/WEB-031-Bet365/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-032.png" alt="Betano" height="20"> | [`WEB-032`](../../../Surface%20Web/Betting/WEB-032-Betano) | Betano | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Betting/WEB-032-Betano/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-033.png" alt="Betfair" height="20"> | [`WEB-033`](../../../Surface%20Web/Betting/WEB-033-Betfair) | Betfair | Vetorial | Simple Icons · `simple-icons:betfair` |
| <img src="../../../assets/logos/surface/WEB-034.png" alt="Governo Federal do Brasil" height="20"> | [`WEB-034`](../../../Surface%20Web/Government/WEB-034-Gov-BR) | Governo Federal do Brasil | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Government/WEB-034-Gov-BR/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-035.png" alt="USA.gov" height="20"> | [`WEB-035`](../../../Surface%20Web/Government/WEB-035-USA-Gov) | USA.gov | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Government/WEB-035-USA-Gov/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-036.png" alt="GOV.UK" height="20"> | [`WEB-036`](../../../Surface%20Web/Government/WEB-036-Gov-UK) | GOV.UK | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Government/WEB-036-Gov-UK/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-037.png" alt="Portal da Transparência" height="20"> | [`WEB-037`](../../../Surface%20Web/Government/WEB-037-Portal%20da%20Transparencia) | Portal da Transparência | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Government/WEB-037-Portal%20da%20Transparencia/screenshots.pdf) — identidade gov.br retirada da evidência do WEB-034, porque a evidência do WEB-037 mostra outro site |
| <img src="../../../assets/logos/surface/WEB-038.png" alt="German Federal Government" height="20"> | [`WEB-038`](../../../Surface%20Web/Government/WEB-038-Germany-Gov) | German Federal Government | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Government/WEB-038-Germany-Gov/screenshots.pdf) · marca para tamanhos pequenos |
| <img src="../../../assets/logos/surface/WEB-039.png" alt="Finland Government Services" height="20"> | [`WEB-039`](../../../Surface%20Web/Government/WEB-039-Finland-Gov) | Finland Government Services | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Government/WEB-039-Finland-Gov/screenshots.pdf) · marca para tamanhos pequenos |
| <img src="../../../assets/logos/surface/WEB-040.png" alt="FBI" height="20"> | [`WEB-040`](../../../Surface%20Web/Intelligence-Investigation/WEB-040-FBI) | FBI | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Intelligence-Investigation/WEB-040-FBI/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-041.png" alt="CIA" height="20"> | [`WEB-041`](../../../Surface%20Web/Intelligence-Investigation/WEB-041-CIA) | CIA | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Intelligence-Investigation/WEB-041-CIA/screenshots.pdf) · marca para tamanhos pequenos |
| <img src="../../../assets/logos/surface/WEB-042.png" alt="FSB" height="20"> | [`WEB-042`](../../../Surface%20Web/Intelligence-Investigation/WEB-042-FSB) | FSB | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Intelligence-Investigation/WEB-042-FSB/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-043.png" alt="INTERPOL" height="20"> | [`WEB-043`](../../../Surface%20Web/Intelligence-Investigation/WEB-043-Interpol) | INTERPOL | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Intelligence-Investigation/WEB-043-Interpol/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-044.png" alt="NSA" height="20"> | [`WEB-044`](../../../Surface%20Web/Intelligence-Investigation/WEB-044-NSA) | NSA | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Intelligence-Investigation/WEB-044-NSA/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-045.png" alt="CISA" height="20"> | [`WEB-045`](../../../Surface%20Web/Intelligence-Investigation/WEB-045-CISA) | CISA | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Intelligence-Investigation/WEB-045-CISA/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-046.png" alt="Polícia Federal" height="20"> | [`WEB-046`](../../../Surface%20Web/Intelligence-Investigation/WEB-046-Policia-Federal) | Polícia Federal | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Intelligence-Investigation/WEB-046-Policia-Federal/screenshots.pdf) — o site da Polícia Federal é publicado no gov.br, cuja identidade encabeça a página |
| <img src="../../../assets/logos/surface/WEB-047.png" alt="Arch Linux" height="20"> | [`WEB-047`](../../../Surface%20Web/Operating-Systems/WEB-047-Arch%20Linux) | Arch Linux | Vetorial | Simple Icons · `simple-icons:archlinux` |
| <img src="../../../assets/logos/surface/WEB-048.png" alt="Debian" height="20"> | [`WEB-048`](../../../Surface%20Web/Operating-Systems/WEB-048-Debian) | Debian | Vetorial | SVG Logos · `logos:debian` |
| <img src="../../../assets/logos/surface/WEB-049.png" alt="Windows" height="20"> | [`WEB-049`](../../../Surface%20Web/Operating-Systems/WEB-049-Windows) | Windows | Vetorial | SVG Logos · `logos:microsoft-windows-icon` |
| <img src="../../../assets/logos/surface/WEB-050.png" alt="FreeBSD" height="20"> | [`WEB-050`](../../../Surface%20Web/Operating-Systems/WEB-050-FreeBSD) | FreeBSD | Vetorial | SVG Logos · `logos:freebsd` |
| <img src="../../../assets/logos/surface/WEB-051.png" alt="Kali Linux" height="20"> | [`WEB-051`](../../../Surface%20Web/Operating-Systems/WEB-051-Kali%20Linux) | Kali Linux | Vetorial | Devicon · `devicon:kalilinux` |
| <img src="../../../assets/logos/surface/WEB-052.png" alt="Ubuntu" height="20"> | [`WEB-052`](../../../Surface%20Web/Operating-Systems/WEB-052-Ubuntu) | Ubuntu | Vetorial | Simple Icons · `simple-icons:ubuntu` |
| <img src="../../../assets/logos/surface/WEB-053.png" alt="Fedora" height="20"> | [`WEB-053`](../../../Surface%20Web/Operating-Systems/WEB-053-Fedora) | Fedora | Vetorial | SVG Logos · `logos:fedora` |
| <img src="../../../assets/logos/surface/WEB-054.png" alt="Linux Mint" height="20"> | [`WEB-054`](../../../Surface%20Web/Operating-Systems/WEB-054-Linux%20Mint) | Linux Mint | Vetorial | SVG Logos · `logos:linux-mint` |
| <img src="../../../assets/logos/surface/WEB-055.png" alt="TempleOS" height="20"> | [`WEB-055`](../../../Surface%20Web/Operating-Systems/WEB-055-TempleOS) | TempleOS | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Operating-Systems/WEB-055-TempleOS/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-056.png" alt="Reddit" height="20"> | [`WEB-056`](../../../Surface%20Web/Communities/WEB-056-Reddit) | Reddit | Vetorial | SVG Logos · `logos:reddit-icon` |
| <img src="../../../assets/logos/surface/WEB-057.png" alt="Stack Overflow" height="20"> | [`WEB-057`](../../../Surface%20Web/Communities/WEB-057-Stack%20Overflow) | Stack Overflow | Vetorial | SVG Logos · `logos:stackoverflow-icon` |
| <img src="../../../assets/logos/surface/WEB-058.png" alt="GitHub" height="20"> | [`WEB-058`](../../../Surface%20Web/Development-Technology/WEB-058-Github) | GitHub | Vetorial | SVG Logos · `logos:github-icon` |
| <img src="../../../assets/logos/surface/WEB-059.png" alt="Cloudflare" height="20"> | [`WEB-059`](../../../Surface%20Web/Development-Technology/WEB-059-Cloudflare) | Cloudflare | Vetorial | SVG Logos · `logos:cloudflare-icon` |
| <img src="../../../assets/logos/surface/WEB-060.png" alt="OWASP" height="20"> | [`WEB-060`](../../../Surface%20Web/Development-Technology/WEB-060-OWASP) | OWASP | Vetorial | Simple Icons · `simple-icons:owasp` |
| <img src="../../../assets/logos/surface/WEB-061.png" alt="Mozilla" height="20"> | [`WEB-061`](../../../Surface%20Web/Development-Technology/WEB-61-Mozilla) | Mozilla | Vetorial | Simple Icons · `simple-icons:mozilla` |
| <img src="../../../assets/logos/surface/WEB-062.png" alt="GNU" height="20"> | [`WEB-062`](../../../Surface%20Web/Development-Technology/WEB-62-GNU) | GNU | Vetorial | SVG Logos · `logos:gnu` |
| <img src="../../../assets/logos/surface/WEB-063.png" alt="YouTube" height="20"> | [`WEB-063`](../../../Surface%20Web/Video-Plataforms/WEB-063-Youtube) | YouTube | Vetorial | SVG Logos · `logos:youtube-icon` |
| <img src="../../../assets/logos/surface/WEB-064.png" alt="Wikipedia" height="20"> | [`WEB-064`](../../../Surface%20Web/Knowledge/WEB-064-Wikipedia) | Wikipedia | Vetorial | Simple Icons · `simple-icons:wikipedia` |
| <img src="../../../assets/logos/surface/WEB-065.png" alt="Internet Archive" height="20"> | [`WEB-065`](../../../Surface%20Web/Knowledge/WEB-065-Internet%20archive) | Internet Archive | Vetorial | Simple Icons · `simple-icons:internetarchive` |
| <img src="../../../assets/logos/surface/WEB-066.png" alt="NASA" height="20"> | [`WEB-066`](../../../Surface%20Web/Knowledge/WEB-066-Nasa) | NASA | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Knowledge/WEB-066-Nasa/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-067.png" alt="Poki" height="20"> | [`WEB-067`](../../../Surface%20Web/Games/WEB-067-Poki) | Poki | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Games/WEB-067-Poki/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-068.png" alt="1001 Jogos" height="20"> | [`WEB-068`](../../../Surface%20Web/Games/WEB-068-1001Jogos) | 1001 Jogos | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Games/WEB-068-1001Jogos/screenshots.pdf) · marca para tamanhos pequenos |
| <img src="../../../assets/logos/surface/WEB-069.png" alt="Click Jogos" height="20"> | [`WEB-069`](../../../Surface%20Web/Games/WEB-069-Click%20Jogos) | Click Jogos | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Games/WEB-069-Click%20Jogos/screenshots.pdf) · marca para tamanhos pequenos |
| <img src="../../../assets/logos/surface/WEB-070.png" alt="Monou" height="20"> | [`WEB-070`](../../../Surface%20Web/Games/WEB-070-Monou) | Monou | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Games/WEB-070-Monou/screenshots.pdf) · marca para tamanhos pequenos |
| <img src="../../../assets/logos/surface/WEB-071.png" alt="Bank of America" height="20"> | [`WEB-071`](../../../Surface%20Web/Banks/WEB-071-Bank-Of-America) | Bank of America | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Banks/WEB-071-Bank-Of-America/screenshots.pdf) · marca para tamanhos pequenos |
| <img src="../../../assets/logos/surface/WEB-072.png" alt="Nubank" height="20"> | [`WEB-072`](../../../Surface%20Web/Banks/WEB-072-Nubank) | Nubank | Vetorial | Simple Icons · `simple-icons:nubank` |
| <img src="../../../assets/logos/surface/WEB-073.png" alt="Mercado Pago" height="20"> | [`WEB-073`](../../../Surface%20Web/Banks/WEB-073-Mercado-Pago) | Mercado Pago | Vetorial | Simple Icons · `simple-icons:mercadopago` |
| <img src="../../../assets/logos/surface/WEB-074.png" alt="ICBC" height="20"> | [`WEB-074`](../../../Surface%20Web/Banks/WEB-074-ICBC) | ICBC | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Banks/WEB-074-ICBC/screenshots.pdf) · marca para tamanhos pequenos |
| <img src="../../../assets/logos/surface/WEB-075.png" alt="JPMorgan Chase" height="20"> | [`WEB-075`](../../../Surface%20Web/Banks/WEB-075-JPMorgan-Chase) | JPMorgan Chase | Vetorial | Simple Icons · `simple-icons:chase` |
| <img src="../../../assets/logos/surface/WEB-076.png" alt="CAIXA" height="20"> | [`WEB-076`](../../../Surface%20Web/Banks/WEB-076-CAIXA) | CAIXA | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Banks/WEB-076-CAIXA/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-077.png" alt="BNP Paribas" height="20"> | [`WEB-077`](../../../Surface%20Web/Banks/WEB-077-BNP-Paribas) | BNP Paribas | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Banks/WEB-077-BNP-Paribas/screenshots.pdf) · marca para tamanhos pequenos |
| <img src="../../../assets/logos/surface/WEB-078.png" alt="Itaú" height="20"> | [`WEB-078`](../../../Surface%20Web/Banks/WEB-078-ITAU) | Itaú | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Banks/WEB-078-ITAU/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-079.png" alt="Standard Bank" height="20"> | [`WEB-079`](../../../Surface%20Web/Banks/WEB-079-Standard-Bank) | Standard Bank | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Banks/WEB-079-Standard-Bank/screenshots.pdf) · marca para tamanhos pequenos |
| <img src="../../../assets/logos/surface/WEB-080.png" alt="Commonwealth Bank" height="20"> | [`WEB-080`](../../../Surface%20Web/Banks/WEB-080-Commonwealth-Bank) | Commonwealth Bank | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Banks/WEB-080-Commonwealth-Bank/screenshots.pdf) |
| <img src="../../../assets/logos/surface/WEB-081.png" alt="Agricultural Bank of China (ABC)" height="20"> | [`WEB-081`](../../../Surface%20Web/Banks/WEB-081-ABC) | Agricultural Bank of China (ABC) | Evidência | [`screenshots.pdf`](../../../Surface%20Web/Banks/WEB-081-ABC/screenshots.pdf) · marca para tamanhos pequenos |

## 4. Símbolos da Dark Web

Os símbolos da Dark Web **não** foram substituídos: sites onion raramente têm identidade estável, e os sites de nível vermelho nunca foram acessados, então não há nada oficial a reproduzir. Os 43 símbolos do mapa da Dark Web 1.3 (monogramas na cor da categoria e alguns pictogramas) foram extraídos como PNG de 192 × 192 para [`assets/logos/dark`](../../../assets/logos/dark) e agora aparecem nas fichas, nos novos documentos e no mapa completo 1.4.

- São **ilustrações do WebAtlas, não logotipos** dos sites.
- OnionWallet (DARK-004) e VirginBitcoins (DARK-005) mantêm o marcador tracejado usado para sites sem avaliação.
- Nos mapas, o nível de risco aparece na barra sob cada símbolo, como na versão 1.3.

## 5. Imagem de referência: erros encontrados

A imagem enviada com o pedido da 1.4 ("WEBATLAS | SURFACE WEB DIRECTORY") foi usada para saber qual símbolo se espera para cada site. A numeração dela, porém, não corresponde ao repositório:

| Na imagem | No repositório | Decisão |
|---|---|---|
| TikTok numerado como `WEB-006` | TikTok é o `WEB-005`; o `WEB-006` é o Pinterest | Mantida a numeração do repositório |
| Standard Bank (`WEB-079`) ausente | Standard Bank é o `WEB-079` (Bancos) | Símbolo obtido da sua evidência |
| Mozilla repetido como `WEB-069` | Mozilla é o `WEB-061`; o `WEB-069` é o Click Jogos | Mantida a numeração do repositório |
| Alguns títulos de categoria deslocados em relação aos sites abaixo deles | Categorias como no catálogo | Mantidas as categorias do catálogo |

A imagem não foi adicionada ao repositório: serviu apenas de referência.

## 6. Correções aplicadas na 1.4

| Onde | Antes | Depois |
|---|---|---|
| [Catálogo](../../../Surface%20Web/README.md) · `WEB-055` TempleOS | "programmer; became a curiosity of computing culture." (início cortado) | "Created by a single programmer; became a curiosity of computing culture." |
| Catálogo · `WEB-063` YouTube | "entertainment, education, music and live streams." (início cortado) | "The largest video platform: entertainment, education, music and live streams." |
| Ficha · `WEB-063` YouTube (PT) | "…entretenimento, educação," (final cortado) | "A maior plataforma de vídeos: entretenimento, educação, música e transmissões ao vivo." |
| Catálogo · `WEB-070` Monou | Site `—` | `monou.gg` (endereço registrado na evidência) |
| [`DARK-010` Bipharma](../../../Dark%20Web/Illegal%20Markets/DARK-010-Bipharma) | Nível VERMELHO no catálogo, mas apenas avisos *Desconhecido* na pasta | Relatórios de risco de nível vermelho (EN e PT) escritos sem acessar o site; avisos mantidos para registro |
| [`DARK-014` USAcitizenship](../../../Dark%20Web/Illegal%20Markets/DARK-014-USAcitizenshie) | Mesma situação | Relatórios de risco de nível vermelho (EN e PT) escritos sem acessar o site |
| [`DARK-037` AirVPN](../../../Dark%20Web/Other%20Services/DARK-037-AirVPN) | Nenhum documento ("—" no catálogo) | Documentação própria (EN e PT) |
| 25 sites da Dark Web (verde, amarelo, desconhecido, sem classificação) | Apenas os avisos genéricos do nível | Documentação própria (EN e PT) para cada um |

## 7. Inconsistências registradas e não alteradas

Renomear pastas quebraria links e o histórico existentes, então estes pontos foram apenas registrados:

| Item | Observação |
|---|---|
| `Surface Web/Video-Plataforms` | Grafia: "Platforms" |
| `WEB-11-Discord`, `WEB-61-Mozilla`, `WEB-62-GNU` | Números com dois dígitos; as demais pastas usam três |
| `WEB-014-The New York Time` | Falta o "s" final de "Times" |
| `DARK-007-Choromic` | O site é DrChronic |
| `DARK-014-USAcitizenshie` | O site é USAcitizenship |
| `DARK-024-Cryptotosrm` | O site é Cryptostorm |
| `DARK-029-PsyChonautwiki` | O site é PsychonautWiki |
| `DARK-030-OnioiForum` | O site é OnionForum |
| `DARK-033-QubeOS` | O nome do projeto é Qubes OS |
| `WEB-069` Click Jogos | Endereço no catálogo `clickjogos.uol.com.br`; evidência em `clickjogos.com.br` |

## 8. Revisão da Dark Web

Escrever os documentos individuais exigiu reler cada captura em arquivo. Os níveis **não foram alterados** (isso é decisão do mantenedor), mas estas recomendações ficaram registradas nos documentos:

| Site | Nível (v1.3) | Recomendação |
|---|---|---|
| [`DARK-026` Cebulka](../../../Dark%20Web/Forums%20%26%20Communities/DARK-026-Cebulka) | 🟡 AMARELO | Reavaliar rumo ao vermelho: a evidência mostra ofertas promovidas de vendedores de drogas. Tratar como vermelho enquanto isso. |
| [`DARK-027` Breaking Bad](../../../Dark%20Web/Forums%20%26%20Communities/DARK-027-Breaking%20Bad) | 🟡 AMARELO | Reavaliar rumo ao vermelho: seção comercial de mercado de drogas e material sobre síntese. Tratar como vermelho enquanto isso. |
| [`DARK-028` Tenebris](../../../Dark%20Web/Forums%20%26%20Communities/DARK-028-Tenebris) | 🟡 AMARELO | Reavaliar rumo ao vermelho: ofertas de documentos de identidade, medicamentos sem receita e dados de cartões roubados. Tratar como vermelho enquanto isso. |
| [`DARK-005` VirginBitcoins](../../../Dark%20Web/Bitcoin%20%26%20Cryptocurrency/DARK-005-VirginBitcoins) | ⚪ DESCONHECIDO | Se uma avaliação confirmar a oferta de bitcoins "virgens" com desconto, o perfil indica golpe e risco maior. |
| [`DARK-018` Imperial Library](../../../Dark%20Web/Digital%20Libraries/DARK-018-Imperial%20Library) | 🟢 VERDE | Nível verde, mas os livros podem ser distribuídos sem autorização dos autores (direito autoral). |
| [`DARK-019` Comic Book Library](../../../Dark%20Web/Digital%20Libraries/DARK-019-Comic%20Book%20Library) | 🟢 VERDE | Mesma ressalva de direito autoral da Imperial Library. |
| [`DARK-036` Mullvad VPN](../../../Dark%20Web/Other%20Services/DARK-036-Mullvad-VPN) | 🟢 VERDE | A captura mostra uma página "500 – Internal Error"; capturar de novo. |
| [`DARK-037` AirVPN](../../../Dark%20Web/Other%20Services/DARK-037-AirVPN) | ⚫ SEM CLASSIFICAÇÃO | Parece atender aos critérios do nível verde; avaliar e criar seus avisos de risco. |

## 9. Privacidade: endereços visíveis nas evidências

Vários PDFs de evidência da Dark Web mostram o endereço `.onion` do site na barra de endereços, na barra de status ou no corpo da página (por exemplo DARK-002, DARK-019, DARK-022, DARK-026 e DARK-029). A política do WebAtlas é nunca registrar esses endereços: **nenhum foi transcrito** nos novos documentos, e todos eles informam isso.

> [!CAUTION]
> Recomendação para a próxima versão: ocultar (tarjar) os endereços nos PDFs de evidência da Dark Web antes de qualquer publicação aberta do repositório, guardando os originais fora do ar.

## Documentos relacionados

- [Relatório da Surface Web v1.4](Relatorio_Surface_Web_v1.4_PT-BR.md)
- [Pasta dos símbolos](../../../assets/logos)
- [Catálogo da Surface Web](../../../Surface%20Web/README.md) · [Catálogo da Dark Web](../../../Dark%20Web/README.md)
- [Mapas 1.4](../Map)

---

<sub>WebAtlas · versão 1.4 · Uso exclusivamente educacional e de pesquisa em cibersegurança · Nenhum endereço .onion é registrado.</sub>
