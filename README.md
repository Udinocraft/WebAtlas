<div align="center">

<img src="assets/banner.svg" alt="WebAtlas: Surface Web and Dark Web research, documentation and mapping" width="100%">

<br>

[![Project](https://img.shields.io/badge/Project-WebAtlas-2563eb?style=for-the-badge)](https://github.com/Udinocraft/WebAtlas)
[![Focus](https://img.shields.io/badge/Focus-Cybersecurity-111827?style=for-the-badge)](https://github.com/Udinocraft)
[![Version](https://img.shields.io/badge/Version-1.4-eab308?style=for-the-badge)](Updates/1.4)
[![Status](https://img.shields.io/badge/Status-Active%20Development-eab308?style=for-the-badge)](#10-desenvolvimento-do-projeto)

[![Surface Web](https://img.shields.io/badge/Surface%20Web-81%20sites%20%C2%B7%2014%20categories-1d4ed8?style=flat-square)](Surface%20Web/README.md)
[![Dark Web](https://img.shields.io/badge/Dark%20Web-43%20sites%20%C2%B7%206%20categories-5b21b6?style=flat-square)](Dark%20Web/README.md)
[![Countries](https://img.shields.io/badge/Countries-16-0f766e?style=flat-square)](Updates/1.2/Countries/Surface_Web_Countries_Report_v1.2_EN-GB.md)
[![Docs](https://img.shields.io/badge/Docs-Markdown-000000?style=flat-square&logo=markdown)](#5-documentação-em-markdown)
[![Languages](https://img.shields.io/badge/Languages-PT--BR%20%7C%20EN--GB-16a34a?style=flat-square)](#-english-uk)
[![No .onion](https://img.shields.io/badge/.onion%20addresses-never%20recorded-dc2626?style=flat-square)](#6-política-de-censura-e-proteção-de-informações)

**[🇧🇷 Português](#-português)** · **[🇬🇧 English (UK)](#-english-uk)** · **[🧅 Dark Web catalogue](Dark%20Web/README.md)** · **[🌍 Surface Web catalogue](Surface%20Web/README.md)** · **[🗺️ Maps](#8-mapas-e-visualização)**

</div>

---

**WebAtlas** is an independent cybersecurity research, documentation and mapping project focused on the **Surface Web** and the **Dark Web**. It identifies, organises, documents and analyses digital services, their purposes, categories, geographical associations and potential risks, through technical reports, visual maps, evidence and risk assessments, all preserved in a versioned history.

<table>
<tr>
<td align="center" width="14%"><h2>124</h2>sites documentados<br><sub>documented sites</sub></td>
<td align="center" width="14%"><h2>20</h2>categorias<br><sub>categories</sub></td>
<td align="center" width="14%"><h2>16</h2>países<br><sub>countries</sub></td>
<td align="center" width="14%"><h2>212</h2>documentações de sites<br><sub>site documentation files</sub></td>
<td align="center" width="14%"><h2>108</h2>avisos e relatórios de risco<br><sub>risk notices &amp; reports</sub></td>
<td align="center" width="14%"><h2>5</h2>versões<br><sub>versions (1.0 → 1.4)</sub></td>
<td align="center" width="14%"><h2>0</h2>endereços .onion<br><sub>.onion addresses</sub></td>
</tr>
</table>

---

# 🇧🇷 Português

<details open>
<summary><b>📚 Sumário</b></summary>

1. [Sobre o projeto](#1-sobre-o-projeto)
2. [Organização da pesquisa](#2-organização-da-pesquisa)
3. [Sistema de classificação de risco](#3-sistema-de-classificação-de-risco)
4. [Métodos de documentação](#4-métodos-de-documentação)
5. [Documentação em Markdown](#5-documentação-em-markdown)
6. [Política de censura e proteção de informações](#6-política-de-censura-e-proteção-de-informações)
7. [Ferramentas utilizadas](#7-ferramentas-utilizadas)
8. [Mapas e visualização](#8-mapas-e-visualização)
9. [Sistema de atualizações e versões](#9-sistema-de-atualizações-e-versões)
10. [Desenvolvimento do projeto](#10-desenvolvimento-do-projeto)
11. [Estrutura do repositório](#11-estrutura-do-repositório)
12. [Próximas atualizações](#12-próximas-atualizações)
13. [Ética e responsabilidade](#13-ética-e-responsabilidade)
14. [Aviso legal](#14-aviso-legal)

</details>

## 1. Sobre o projeto

O WebAtlas é um projeto independente de pesquisa em cibersegurança dedicado à documentação e ao mapeamento de serviços encontrados na Surface Web e na Dark Web.

A pesquisa procura compreender:

- A finalidade dos serviços digitais.
- Suas características e estruturas.
- As categorias às quais pertencem.
- Os possíveis riscos associados.
- Os países de origem ou associações institucionais.
- As relações identificáveis entre diferentes serviços.
- As diferenças entre os ambientes da Surface Web e da Dark Web.
- As mudanças identificadas durante revisões e atualizações.

O projeto combina pesquisa manual, documentação técnica, capturas de tela, relatórios, avaliações de risco e mapas visuais.

> [!NOTE]
> **Objetivo:** produzir uma documentação organizada e educativa sobre diferentes ambientes da internet, priorizando a segurança, a responsabilidade e a qualidade das evidências.

### 1.1 Fluxo da pesquisa

```mermaid
flowchart LR
    A["🔎 Seleção<br/>dos serviços"] --> B["🗂️ Organização<br/>por categoria"]
    B --> C["🆔 Identificador<br/>WEB-XXX / DARK-XXX"]
    C --> D{"🚦 Classificação<br/>de risco"}
    D -->|"🟢 / 🟡"| E["📸 Capturas de tela<br/>e HTML"]
    D -->|"🔴 / 🟠"| F["📰 Fontes externas<br/>sem acesso ao site"]
    D -->|"⚪"| G["🧾 Registro de<br/>indisponibilidade"]
    E --> H["📄 Avisos e relatórios<br/>em Markdown"]
    F --> H
    G --> H
    H --> I["🗺️ Mapas físicos<br/>e digitais"]
    I --> J["🔁 Reavaliação<br/>e nova versão"]
    J -.-> D
```

## 2. Organização da pesquisa

A pesquisa é dividida em dois ambientes principais:

| Ambiente | Acesso | Registros | Categorias | Catálogo |
|---|---|:---:|:---:|---|
| 🌍 **Surface Web** | Navegação convencional | **81** | **14** | [Surface Web/README.md](Surface%20Web/README.md) |
| 🧅 **Dark Web** | Redes de acesso especializado, como a rede Tor | **43** | **6** | [Dark Web/README.md](Dark%20Web/README.md) |

Cada serviço documentado recebe um identificador próprio, seguindo os padrões `WEB-XXX` ou `DARK-XXX`, com numeração global e única. Esses identificadores facilitam a organização dos registros e sua referência nos relatórios e mapas. **Cada pasta de registro possui agora um `README.md`** com a ficha do serviço, o nível de risco, os documentos e as evidências disponíveis. **A partir da versão 1.4**, todos os 81 sites da Surface Web e os 27 sites da Dark Web que ainda não tinham relatório individual também têm **documentação própria** (PT-BR e EN-GB) na sua pasta, e cada ficha exibe o **símbolo** do site.

### 2.1 Surface Web

A documentação da Surface Web está organizada em 14 categorias:

| Categoria | Descrição | Sites |
|---|---|:---:|
| [Social Networks](Surface%20Web/Social-Networks) | Redes sociais e plataformas de interação | 11 |
| [News](Surface%20Web/News) | Notícias, jornalismo e informação | 10 |
| [Web Portals](Surface%20Web/Web-Portals) | Portais e serviços digitais | 1 |
| [Sports](Surface%20Web/Sports) | Organizações e serviços esportivos | 8 |
| [Betting](Surface%20Web/Betting) | Plataformas de apostas | 3 |
| [Government](Surface%20Web/Government) | Instituições e portais governamentais | 6 |
| [Intelligence & Investigation](Surface%20Web/Intelligence-Investigation) | Instituições de inteligência e investigação | 7 |
| [Operating Systems](Surface%20Web/Operating-Systems) | Sistemas operacionais e projetos relacionados | 9 |
| [Communities](Surface%20Web/Communities) | Comunidades e fóruns | 2 |
| [Development & Technology](Surface%20Web/Development-Technology) | Desenvolvimento, tecnologia e segurança | 5 |
| [Video Platforms](Surface%20Web/Video-Plataforms) | Plataformas de vídeo | 1 |
| [Knowledge](Surface%20Web/Knowledge) | Conhecimento, educação e bibliotecas digitais | 3 |
| [Games](Surface%20Web/Games) | Plataformas e serviços de jogos | 4 |
| [Banks](Surface%20Web/Banks) | Instituições bancárias e serviços financeiros | 11 |
| | **Total** | **81** |

> [!NOTE]
> **Novo na 1.4:** cada site da Surface Web tem documentação própria (`Documentacao_<Site>_PT-BR.md` e `Documentation_<Site>_EN-GB.md`) e o seu **símbolo oficial** ([`assets/logos/surface`](assets/logos/surface)). Veja o [relatório da Surface Web v1.4](Updates/1.4/Reports/Relatorio_Surface_Web_v1.4_PT-BR.md).

```mermaid
pie showData
    title Surface Web · sites por categoria (v1.2)
    "Social Networks" : 11
    "Banks" : 11
    "News" : 10
    "Operating Systems" : 9
    "Sports" : 8
    "Intelligence & Investigation" : 7
    "Government" : 6
    "Development & Technology" : 5
    "Games" : 4
    "Betting" : 3
    "Knowledge" : 3
    "Communities" : 2
    "Web Portals" : 1
    "Video Platforms" : 1
```

### 2.2 Classificação geográfica

A partir da versão 1.2, a pesquisa da Surface Web passou a incluir uma dimensão geográfica, que procura identificar os países associados à origem institucional dos serviços documentados.

| País | Sites | Distribuição |
|---|:---:|---|
| 🇺🇸 Estados Unidos | 41 | `██████████████████████████████` 51% |
| 🇧🇷 Brasil | 10 | `███████` 12% |
| 🇬🇧 Reino Unido | 8 | `██████` 10% |
| 🇨🇳 China · 🇫🇷 França · 🇩🇪 Alemanha · 🇨🇭 Suíça | 3 cada | `██` 4% cada |
| 🇳🇱 Países Baixos | 2 | `█` 2% |
| 🇦🇷 🇦🇺 🇨🇦 🇫🇮 🇬🇷 🇲🇽 🇷🇺 🇿🇦 (8 países) | 1 cada | `█` 1% cada |

Seus objetivos são organizar os registros por país, identificar a distribuição geográfica das organizações, ampliar o contexto institucional da pesquisa e facilitar a visualização geográfica nos mapas. Detalhes no [relatório de países v1.2](Updates/1.2/Countries/Relatorio_Paises_Surface_Web_v1.2_PT-BR.md).

> [!IMPORTANT]
> A classificação geográfica **não** representa necessariamente a localização dos servidores, data centres, utilizadores ou infraestrutura técnica dos serviços.

### 2.3 Dark Web

A partir da versão 1.3, a documentação da Dark Web recebeu uma expansão dedicada, com organização por categorias e atualização dos materiais de pesquisa.

| Categoria | Descrição | Sites | 🟢 | 🟡 | 🔴 | ⚪ | Outros |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|
| [Bitcoin & Cryptocurrency](Dark%20Web/Bitcoin%20%26%20Cryptocurrency) | Serviços e conteúdos relacionados a criptomoedas | 6 | – | 4 | – | 2 | – |
| [Digital Libraries](Dark%20Web/Digital%20Libraries) | Bibliotecas digitais e repositórios de informação | 2 | 2 | – | – | – | – |
| [Forums & Communities](Dark%20Web/Forums%20%26%20Communities) | Fóruns, comunidades e plataformas de interação | 7 | 1 | 4 | 1 | 1 | – |
| [Illegal Markets](Dark%20Web/Illegal%20Markets) | Mercados associados a atividades ilegais | 16 | – | – | 15 | – | 🟠 1 |
| [News & Journalism](Dark%20Web/News%20%26%20Journalism) | Notícias, jornalismo e serviços de informação | 1 | – | 1 | – | – | – |
| [Other Services](Dark%20Web/Other%20Services) | Serviços que não se enquadram nas categorias anteriores | 11 | 8 | 1 | 1 | – | ⚫ 1 |
| | **Total** | **43** | **11** | **10** | **17** | **3** | **2** |

O catálogo completo, com nível de risco, descrição e links para os documentos de cada site, está em **[Dark Web/README.md](Dark%20Web/README.md)**.

Na versão 1.4, os **27 sites** que ainda não tinham relatório individual receberam documentação própria: 25 sites verdes, amarelos, desconhecidos ou sem classificação ganharam uma documentação do site, e **Bipharma** (DARK-010) e **USAcitizenship** (DARK-014), de nível vermelho, ganharam relatórios de risco elaborados sem acessar os sites.

> [!CAUTION]
> Os endereços `.onion` são **intencionalmente omitidos** do repositório. O objetivo é documentar e analisar os ambientes, não facilitar o acesso a serviços potencialmente perigosos ou atividades ilegais.

## 3. Sistema de classificação de risco

O WebAtlas utiliza um sistema visual de classificação para representar o nível de risco identificado durante a pesquisa. Mais do que uma nota, cada nível funciona como uma **regra de conduta**: define se o site pode ser acessado, com quais cuidados e com que frequência deve ser reavaliado.

| Nível | Classificação | Descrição | Conduta | Reavaliação | Sites |
|---|---|---|---|---|:---:|
| ![verde](https://img.shields.io/badge/-VERDE-16a34a?style=flat-square) | Baixo risco | Finalidade legítima identificável e baixo risco aparente durante o uso normal | Acesso permitido com Tor Browser atualizado, nível *Safer*, sem login pessoal | A cada 30 dias | 11 |
| ![amarelo](https://img.shields.io/badge/-AMARELO-eab308?style=flat-square) | Risco moderado | Exige cautela devido à confiabilidade incerta ou a possíveis ameaças | Cautela extra: nível *Safest*, sem downloads nem dados pessoais, ambiente isolado se possível | A cada 15 dias | 10 |
| ![vermelho](https://img.shields.io/badge/-VERMELHO-dc2626?style=flat-square) | Alto risco | Associado a atividades criminosas, fraudes, malware ou outros riscos graves | **NÃO ACESSAR**; endereço nunca registrado; relatório individual | Mantido até evidência clara em contrário | 17 |
| ![desconhecido](https://img.shields.io/badge/-DESCONHECIDO-6b7280?style=flat-square) | Desconhecido | Evidências insuficientes para uma avaliação confiável | "Sem informação, sem acesso"; coletar dados pela Surface Web | A cada 30 dias; inativo após 90 dias | 3 |
| ![em análise](https://img.shields.io/badge/-EM%20AN%C3%81LISE-ea580c?style=flat-square) | Provisório | Entre amarelo e vermelho (TorzonMarket) | Conduta do vermelho até a decisão final | Até a conclusão | 1 |
| ![sem classificação](https://img.shields.io/badge/-SEM%20CLASSIFICA%C3%87%C3%83O-9ca3af?style=flat-square) | Sem aviso | Ainda sem aviso de risco (AirVPN) | Mesmos cuidados do nível desconhecido | — | 1 |

```mermaid
%%{init: {"themeVariables": {"pie1": "#16a34a", "pie2": "#eab308", "pie3": "#dc2626", "pie4": "#6b7280", "pie5": "#ea580c", "pie6": "#9ca3af", "pieStrokeColor": "#ffffff", "pieOuterStrokeWidth": "0px"}}}%%
pie showData
    title Dark Web · níveis de risco (v1.3)
    "Verde" : 11
    "Amarelo" : 10
    "Vermelho" : 17
    "Desconhecido" : 3
    "Em análise" : 1
    "Sem classificação" : 1
```

A classificação considera a finalidade identificada do serviço e os riscos gerais associados à sua utilização.

> [!WARNING]
> **A classificação não representa uma garantia de segurança.** Mesmo serviços considerados de baixo risco podem apresentar vulnerabilidades, páginas falsas, golpes ou conteúdo malicioso.

### 3.1 Risco e confiança da avaliação

O WebAtlas diferencia dois conceitos:

- **Risco:** representa o nível de exposição ou perigo identificado.
- **Confiança:** representa a qualidade e a quantidade de evidências disponíveis para sustentar a avaliação.

Uma avaliação pode apresentar risco elevado e confiança baixa quando existem indicadores preocupantes, mas poucas evidências verificáveis. Essa separação evita que uma classificação seja interpretada como uma conclusão absoluta quando a documentação ainda é limitada.

### 3.2 Reavaliação dos níveis de risco

As classificações não são consideradas permanentes. As mudanças seguem uma assimetria deliberada: **rebaixar é rápido, promover é lento**. Um único sinal confiável de perigo basta para elevar o risco; reduzi-lo exige evidências verificáveis.

```mermaid
stateDiagram-v2
    direction LR
    Desconhecido --> Verde: operador identificado,<br/>endereço confirmado
    Desconhecido --> Amarelo: evidência parcial
    Desconhecido --> Vermelho: sinal claro de perigo
    Verde --> Amarelo: dúvida ou mudança
    Amarelo --> Verde: todos os critérios verdes
    Verde --> Vermelho: golpe, malware ou ilícito
    Amarelo --> Vermelho: golpe, malware ou ilícito
    Vermelho --> Amarelo: só com evidência clara,<br/>sem acessar o site
    Verde --> Desconhecido: fora do ar
    Amarelo --> Desconhecido: fora do ar
```

As reavaliações podem considerar alterações no funcionamento ou finalidade do serviço, novas evidências disponíveis, mudanças na confiabilidade das informações, alterações nas condições de acesso e exposição e correções de avaliações anteriores. Elas são documentadas em relatórios próprios, como o [registro de reavaliações da versão 1.1](Updates/1.1/Dark%20Web%20Reviews/Reviews-PT.md).

| Versão | Data | Alteração registrada |
|---|---|---|
| 1.0 | 2 nov 2026 | Classificação inicial de 30 sites: 11 🔴, 8 🟡, 7 🟢 e 4 ⚪ |
| 1.1 | 6 nov 2026 | Reavaliação nº 1: **Bipharma** passou de ⚪ desconhecido para 🔴 vermelho |
| 1.3 | 10 dez 2026 | 13 sites adicionados (DARK-031 a DARK-043); TorzonMarket 🟠 em análise; AirVPN ⚫ sem classificação |
| 1.4 | 21 dez 2026 | Nenhum nível alterado; recomendada a reavaliação de **Cebulka**, **Breaking Bad** e **Tenebris** rumo ao 🔴 vermelho (ver [relatório de símbolos e correções](Updates/1.4/Reports/Relatorio_Simbolos_e_Correcoes_v1.4_PT-BR.md)) |

> [!TIP]
> Uma alteração de classificação não significa necessariamente que o serviço tenha mudado. Ela também pode representar uma mudança na qualidade ou quantidade das evidências disponíveis. Os avisos emitidos em um nível anterior trazem agora uma **nota de atualização de status** indicando o nível atual.

### 3.3 Serviços desconhecidos ou indisponíveis

Um serviço indisponível não é automaticamente considerado perigoso. Quando não existem evidências suficientes para uma avaliação, a documentação pode incluir capturas de tela de erros ou indisponibilidade, data e horário da tentativa de verificação, origem do endereço, mensagens apresentadas pelo navegador, limitações encontradas durante a pesquisa e a justificativa para a classificação desconhecida.

## 4. Métodos de documentação

Os métodos utilizados dependem da classificação de risco e das condições de segurança da pesquisa.

| Nível | Capturas de tela | HTML | Documento | Acesso direto |
|---|:---:|:---:|---|:---:|
| 🟢 Baixo risco | ✅ | ✅ quando obtido com segurança | Aviso de risco verde | ✅ |
| 🟡 Risco moderado | ✅ quando apropriado | ⚠️ só se for seguro | Aviso de risco amarelo | ⚠️ com cautela |
| 🔴 Alto risco | ❌ | ❌ | Relatório individual com fontes externas e ilustração conceitual | ❌ **nunca** |
| ⚪ Desconhecido | Registros de erro, se houver | ❌ | Aviso de risco desconhecido e relatório de verificação | ❌ |

Serviços classificados como alto risco **não são acessados diretamente** para produzir documentação. As imagens dos relatórios vermelhos são ilustrações conceituais criadas para o relatório, não capturas de tela.

## 5. Documentação em Markdown

Todos os relatórios, avisos de risco, relatórios individuais e documentações de ferramentas foram **convertidos de PDF para Markdown (`.md`)**, o formato nativo do GitHub. Assim, os documentos podem ser lidos diretamente no navegador, pesquisados, comparados entre versões (`diff`) e vinculados entre si.

| Tipo de documento | Onde fica | Documentos |
|---|---|:---:|
| 🚦 Avisos de risco (verde, amarelo, desconhecido, vermelho) | `Dark Web/<categoria>/DARK-XXX-*/` | 72 |
| 🔴 Relatórios de risco individuais | `Dark Web/<categoria>/DARK-XXX-*/` | 36 |
| 📘 Documentação própria dos sites da Surface Web (v1.4) | `Surface Web/<categoria>/WEB-XXX-*/` | 162 |
| 📘 Documentação própria dos sites da Dark Web (v1.4) | `Dark Web/<categoria>/DARK-XXX-*/` | 50 |
| 📊 Relatórios consolidados e reavaliações | [`Reports/`](Reports) e [`Updates/`](Updates) | 24 |
| 🧰 Documentação das ferramentas | [`Tools/`](Tools) | 14 |

Cada documento convertido inclui:

- 🧭 **Navegação** (breadcrumb) até a raiz do repositório;
- 🏷️ **Selos** com o nível de risco e o identificador;
- 🗃️ **Ficha** com tipo de documento, site, categoria, nível atual e link para a versão no outro idioma;
- 🚨 **Alertas** do GitHub (`[!CAUTION]`, `[!WARNING]`, `[!TIP]`) destacando o nível de risco;
- 🖼️ **Figuras** extraídas dos PDFs originais (ilustrações conceituais, gráficos e mapas de risco);
- 📝 Nos avisos de risco, os campos do formulário foram **preenchidos** com os dados do repositório (código, nome, categoria, versão de registro e prazo de reavaliação).

As capturas de evidências (`html.pdf`, `screenshots.pdf`) e os mapas permanecem em PDF, por serem material visual.

### 5.1 Principais documentos

| Documento | 🇧🇷 Português | 🇬🇧 English |
|---|---|---|
| Relatório da Surface Web · v1.4 | [Relatorio_Surface_Web_v1.4_PT-BR.md](Updates/1.4/Reports/Relatorio_Surface_Web_v1.4_PT-BR.md) | [Surface_Web_Report_v1.4_EN-GB.md](Updates/1.4/Reports/Surface_Web_Report_v1.4_EN-GB.md) |
| Relatório de símbolos e correções · v1.4 | [Relatorio_Simbolos_e_Correcoes_v1.4_PT-BR.md](Updates/1.4/Reports/Relatorio_Simbolos_e_Correcoes_v1.4_PT-BR.md) | [Symbols_and_Corrections_Report_v1.4_EN-GB.md](Updates/1.4/Reports/Symbols_and_Corrections_Report_v1.4_EN-GB.md) |
| Relatório consolidado da Dark Web · v1.3 | [Relatorio_Dark_Web_v1.3_PT-BR.md](Updates/1.3/Dark%20Web%20Documentation/Relatorio_Dark_Web_v1.3_PT-BR.md) | [Dark_Web_Report_v1.3_EN-GB.md](Updates/1.3/Dark%20Web%20Documentation/Dark_Web_Report_v1.3_EN-GB.md) |
| Relatório da Surface Web · v1.2 | [Relatorio_Surface_Web_v1.2_PT-BR.md](Updates/1.2/Surface%20Web%20Documentation/Relatorio_Surface_Web_v1.2_PT-BR.md) | [Surface_Web_Report_v1.2_EN-GB.md](Updates/1.2/Surface%20Web%20Documentation/Surface_Web_Report_v1.2_EN-GB.md) |
| Relatório de países · v1.2 | [Relatorio_Paises_Surface_Web_v1.2_PT-BR.md](Updates/1.2/Countries/Relatorio_Paises_Surface_Web_v1.2_PT-BR.md) | [Surface_Web_Countries_Report_v1.2_EN-GB.md](Updates/1.2/Countries/Surface_Web_Countries_Report_v1.2_EN-GB.md) |
| Reavaliações de nível · v1.1 | [Reviews-PT.md](Updates/1.1/Dark%20Web%20Reviews/Reviews-PT.md) | [Reviews-ENG.md](Updates/1.1/Dark%20Web%20Reviews/Reviews-ENG.md) |
| Relatório da Dark Web · v1.1 | [Report-PT.md](Updates/1.1/Reports/Dark%20Web%20Report/Report-PT.md) | [Report-ENG.md](Updates/1.1/Reports/Dark%20Web%20Report/Report-ENG.md) |
| Relatório da Surface Web · v1.1 | [Report-PT.md](Updates/1.1/Reports/Surface%20Web%20Report/Report-PT.md) | [Report-ENG.md](Updates/1.1/Reports/Surface%20Web%20Report/Report-ENG.md) |
| Relatórios originais · v1.0 | [Dark Web](Reports/Dark%20Web%20Report/Report-PT.md) · [Surface Web](Reports/Surface%20Web%20Report/Report-PT.md) | [Dark Web](Reports/Dark%20Web%20Report/Report-ENG.md) · [Surface Web](Reports/Surface%20Web%20Report/Report-ENG.md) |

### 5.2 Modelos de avisos de risco

| Nível | Exemplo 🇧🇷 | Example 🇬🇧 |
|---|---|---|
| 🟢 Verde | [Tor Project · Aviso verde](Dark%20Web/Other%20Services/DARK-034-Tor-Project/Aviso_de_Risco_Verde_Dark_Web_PT-BR.md) | [Tor Project · Green notice](Dark%20Web/Other%20Services/DARK-034-Tor-Project/Risk_Notice_Green_Dark_Web_EN-GB.md) |
| 🟡 Amarelo | [Dark Net News · Aviso amarelo](Dark%20Web/News%20%26%20Journalism/DARK-020-DarkNet%20News/Aviso_de_Risco_Amarelo_Dark_Web_PT-BR.md) | [Dark Net News · Yellow notice](Dark%20Web/News%20%26%20Journalism/DARK-020-DarkNet%20News/Risk_Notice_Yellow_Dark_Web_EN-GB.md) |
| 🔴 Vermelho | [BriansClub · Relatório vermelho](Dark%20Web/Illegal%20Markets/DARK-040-BriansClub/Relatorio_Risco_Vermelho_BriansClub_PT-BR.md) | [BriansClub · Red report](Dark%20Web/Illegal%20Markets/DARK-040-BriansClub/Risk_Report_Red_BriansClub_EN-GB.md) |
| ⚪ Desconhecido | [OnionForum · Aviso desconhecido](Dark%20Web/Forums%20%26%20Communities/DARK-030-OnioiForum/Aviso_de_Risco_Desconhecido_Dark_Web_PT-BR.md) | [OnionForum · Unknown notice](Dark%20Web/Forums%20%26%20Communities/DARK-030-OnioiForum/Risk_Notice_Unknown_Dark_Web_EN-GB.md) |
| 🟠 Em análise | [TorzonMarket · Relatório em análise](Dark%20Web/Illegal%20Markets/DARK-038-Torzon-Market/Relatorio_Risco_TorzonMarket_EmAnalise_PT-BR.md) | [TorzonMarket · Under-review report](Dark%20Web/Illegal%20Markets/DARK-038-Torzon-Market/Risk_Report_TorzonMarket_UnderReview_EN-GB.md) |

<p align="center">
  <img src="Dark%20Web/Illegal%20Markets/DARK-040-BriansClub/assets/Risk_Report_Red_BriansClub_EN-GB-fig1.png" alt="Ilustração conceitual do relatório vermelho de BriansClub" width="48%">
  <img src="Dark%20Web/Illegal%20Markets/DARK-039-Deep-Market/assets/Risk_Report_Red_Deep_Market_EN-GB-fig1.png" alt="Ilustração conceitual do relatório vermelho de Deep Market" width="48%">
  <br>
  <sub><i>Ilustrações conceituais dos relatórios vermelhos. Não são capturas de tela: os sites não foram acessados.</i></sub>
</p>

## 6. Política de censura e proteção de informações

O WebAtlas utiliza uma política de censura para evitar a divulgação desnecessária de informações sensíveis ou detalhes que possam facilitar atividades ilegais.

| Elemento | Tratamento |
|---|---|
| Endereços `.onion` | ❌ Nunca registrados |
| Imagens explícitas de produtos ilegais | 🔲 Censuradas |
| Preços e informações de compra por unidade | 🔲 Censurados |
| Informações de negociação e pagamento | 🔲 Censuradas |
| Rostos e dados pessoais presentes em documentos | 🔲 Censurados |
| Identificadores de vendedores e indivíduos | 🔲 Censurados |
| Informações que facilitem a contratação de atividades criminosas | 🔲 Censuradas |
| Dados de vítimas ou informações pessoais expostas | 🔲 Censurados |
| Finalidade e estrutura dos serviços | ✅ Preservadas, desde que não exponham vítimas nem facilitem ilícitos |

## 7. Ferramentas utilizadas

As ferramentas utilizadas durante o desenvolvimento do projeto estão organizadas em três grupos. Cada uma possui documentação própria, agora em Markdown.

| Grupo | Ferramenta | Papel no projeto | Documentação |
|---|---|---|---|
| 🌐 Navegador | Google Chrome | Exploração da Surface Web | [PT](Tools/Browser/Chrome/Documentation/Documentation-PT.md) · [EN](Tools/Browser/Chrome/Documentation/Documentation-ENG.md) |
| 🧅 Navegador | Tor Browser | Acesso à rede Tor e a endereços `.onion` | [PT](Tools/Browser/Tor-Browser/Documentation/Documentation-PT.md) · [EN](Tools/Browser/Tor-Browser/Documentation/Documentation-ENG.md) |
| 🛡️ Privacidade e rede | Mullvad VPN | Camada de rede complementar | [PT](Tools/VPN/Mullvad-VPN/Documentation/Documentation-PT.md) · [EN](Tools/VPN/Mullvad-VPN/Documentation/Documentation-ENG.md) |
| 🤖 Pesquisa e assistência | ChatGPT | Organização do repositório: estrutura, nomes e categorias | [PT](Tools/AI/ChatGPT/Documentation/Documentation-PT.md) · [EN](Tools/AI/ChatGPT/Documentation/Documentation-ENG.md) |
| 🤖 Pesquisa e assistência | Google Gemini | Escolha dos sites que compõem o repositório | [PT](Tools/AI/Gemini/Documentation/Documentation-PT.md) · [EN](Tools/AI/Gemini/Documentation/Documentation-ENG.md) |
| 🤖 Pesquisa e assistência | Grok | Coordenação do projeto e prevenção de falhas graves | [PT](Tools/AI/Grok/Documentation-PT.md) · [EN](Tools/AI/Grok/Documentation-ENG.md) |
| 🤖 Pesquisa e assistência | Claude | Redação das documentações e relatórios | [PT](Tools/AI/Claude/Documentation/Documentation-PT.md) · [EN](Tools/AI/Claude/Documentation/Documentation-ENG.md) |

<p align="center">
  <img src="Tools/AI/Grok/assets/Documentation-PT-fig1.png" alt="Diagrama de coordenação entre as ferramentas do projeto" width="70%">
</p>

> [!WARNING]
> A utilização de Tor ou VPN **não** representa anonimato absoluto nem garante segurança.

## 8. Mapas e visualização

O mapeamento é um dos elementos centrais do WebAtlas. O projeto utiliza mapas físicos e digitais para representar os serviços identificados, suas categorias, os países associados e as relações documentadas entre eles.

```mermaid
flowchart LR
    P1["1 · Pesquisa"] --> P2["2 · Categorias"] --> P3["3 · Mapas físicos"] --> P4["4 · Digitalização"]
    P4 --> P5["5 · Mapa da Surface Web"] --> P7["7 · Mapa completo"]
    P4 --> P6["6 · Mapa da Dark Web"] --> P7
    P7 --> P8["8 · Revisão contínua"]
```

As relações entre serviços somente são representadas quando existem evidências que as sustentem. Uma simples menção ou referência não comprova propriedade ou conexão técnica.

### 8.1 Mapa completo · v1.4

<p align="center">
  <a href="Updates/1.4/Map/Complete%20Map/Mapa_Completo_Surface_Dark_v1.4_PT-BR_A4.pdf"><img src="assets/maps/complete-web-map-v1.4.png" alt="Mapa completo do WebAtlas v1.4: Surface Web (81 sites, com símbolos oficiais) e Dark Web (43 sites)" width="100%"></a>
</p>

📥 [Mapa completo Surface Web + Dark Web (PT-BR)](Updates/1.4/Map/Complete%20Map/Mapa_Completo_Surface_Dark_v1.4_PT-BR_A4.pdf) · [Complete Web Map (EN-GB)](Updates/1.4/Map/Complete%20Map/Complete_Web_Map_Surface_Dark_v1.4_EN-GB_A4.pdf) · Versão anterior: [v1.3](Updates/1.3/Map/Complete%20Map)

Na versão 1.4, os monogramas da Surface Web foram substituídos pelos **símbolos oficiais** de cada site; a Dark Web mantém os símbolos ilustrativos, com a barra de risco sob cada um.

### 8.2 Mapas por ambiente

<table>
<tr>
<th width="50%">🌍 Surface Web · v1.4</th>
<th width="50%">🧅 Dark Web · v1.3</th>
</tr>
<tr>
<td><a href="Updates/1.4/Map/Surface%20Map/Mapa_Surface_Web_v1.4_PT-BR_A4.pdf"><img src="assets/maps/surface-web-map-v1.4-overview.png" alt="Mapa da Surface Web v1.4, com os símbolos oficiais"></a></td>
<td><a href="Updates/1.3/Map/Dark%20Web%20Map/Dark_Web_Map_v1.3_EN-GB_A4.pdf"><img src="assets/maps/dark-web-map-v1.3-overview.png" alt="Mapa da Dark Web v1.3"></a></td>
</tr>
<tr>
<td align="center">📥 <a href="Updates/1.4/Map/Surface%20Map/Mapa_Surface_Web_v1.4_PT-BR_A4.pdf">PT-BR</a> · <a href="Updates/1.4/Map/Surface%20Map/Surface_Web_Map_v1.4_EN-GB_A4.pdf">EN-GB</a> · <a href="Updates/1.2/Maps/Surface%20Web%20Map">v1.2</a></td>
<td align="center">📥 <a href="Updates/1.3/Map/Dark%20Web%20Map/Mapa_Dark_Web_v1.3_PT-BR_A4.pdf">PT-BR</a> · <a href="Updates/1.3/Map/Dark%20Web%20Map/Dark_Web_Map_v1.3_EN-GB_A4.pdf">EN-GB</a></td>
</tr>
</table>

### 8.3 Mapa de risco da Dark Web

<p align="center">
  <img src="Updates/1.3/Dark%20Web%20Documentation/assets/Dark_Web_Report_v1.3_EN-GB-fig1.png" alt="Mapa de risco da Dark Web: todos os sites por categoria, coloridos pelo nível de risco" width="85%">
  <br><sub>🟢 baixo · 🟡 moderado · 🔴 extremo · 🟠 em análise · ⚪ desconhecido / sem classificação</sub>
</p>

### 8.4 Mapas físicos

Os primeiros mapas do projeto foram desenhados à mão e depois digitalizados.

<table>
<tr>
<th width="50%">Surface Web</th>
<th width="50%">Dark Web</th>
</tr>
<tr>
<td><a href="Map/Physical-Map/Surface%20Web%20Map/Map.pdf"><img src="assets/maps/physical-surface-web-map.jpg" alt="Mapa físico da Surface Web desenhado à mão"></a></td>
<td><a href="Map/Physical-Map/Dark%20Web%20Map/Map.pdf"><img src="assets/maps/physical-dark-web-map.jpg" alt="Mapa físico da Dark Web desenhado à mão"></a></td>
</tr>
</table>

Todos os mapas: [mapas digitais](Map/Digital-Map) · [mapas físicos](Map/Physical-Map) · [histórico de mapas por versão](Updates).

## 9. Sistema de atualizações e versões

O WebAtlas possui um sistema de versionamento para preservar o histórico da pesquisa e organizar a evolução do projeto. Cada atualização possui uma pasta própria dentro de `Updates/`, contendo os materiais correspondentes àquela versão.

```mermaid
timeline
    title Evolução do WebAtlas
    1.0 · 2 nov 2026 : Primeiros mapas e relatórios : 30 sites da Dark Web classificados
    1.1 · 6 nov 2026 : Reavaliação nº 1 : Bipharma ⚪ → 🔴 : Mapas e relatórios atualizados
    1.2 · 23 nov 2026 : Surface Web com 81 sites e 14 categorias : Classificação geográfica (16 países) : Categoria Banks
    1.3 · 10 dez 2026 : Dark Web com 43 sites : Relatório consolidado : Novos mapas completos
    1.4 · 21 dez 2026 : Documentação própria dos 81 sites da Surface Web : Símbolos oficiais : Documentação dos sites da Dark Web : Mapas 1.4
```

### 9.1 Histórico de versões

| Versão | Principais alterações | Materiais |
|---|---|---|
| [1.0](Updates/1.0) | Primeira organização dos mapas e relatórios | [Relatórios](Updates/1.0/Reports) · [Mapas](Updates/1.0/Maps) |
| [1.1](Updates/1.1) | Atualizações de mapas, relatórios e reavaliações da Dark Web | [Relatórios](Updates/1.1/Reports) · [Reavaliações](Updates/1.1/Dark%20Web%20Reviews/Reviews-PT.md) · [Mapas](Updates/1.1/Maps) |
| [1.2](Updates/1.2) | Expansão da Surface Web, classificação geográfica e novos mapas | [Relatório](Updates/1.2/Surface%20Web%20Documentation/Relatorio_Surface_Web_v1.2_PT-BR.md) · [Países](Updates/1.2/Countries/Relatorio_Paises_Surface_Web_v1.2_PT-BR.md) · [Mapas](Updates/1.2/Maps) |
| [1.3](Updates/1.3) | Expansão da documentação da Dark Web e atualização dos mapas completos | [Relatório](Updates/1.3/Dark%20Web%20Documentation/Relatorio_Dark_Web_v1.3_PT-BR.md) · [Mapas](Updates/1.3/Map) |
| [1.4](Updates/1.4) | Documentação própria de cada site, símbolos oficiais da Surface Web e novos mapas | [Relatórios](Updates/1.4/Reports) · [Mapa da Surface Web](Updates/1.4/Map/Surface%20Map) · [Mapa completo](Updates/1.4/Map/Complete%20Map) |

### 9.2 Objetivo do versionamento

O sistema de atualizações permite:

1. Preservar documentos de versões anteriores.
2. Comparar mapas e relatórios de diferentes períodos.
3. Registrar mudanças nas avaliações de risco.
4. Documentar novos serviços e categorias.
5. Manter um histórico organizado do desenvolvimento.
6. Consultar pesquisas anteriores sem substituir os materiais históricos.

Com os documentos em Markdown, o próprio histórico do Git passa a mostrar **linha a linha** o que mudou entre as versões de cada relatório.

## 10. Desenvolvimento do projeto

O WebAtlas é desenvolvido de maneira independente, por meio de pesquisa, organização manual, documentação, análise, reavaliação e mapeamento visual. O processo exige atenção à qualidade das evidências, à organização dos arquivos e à segurança da pesquisa.

| Informação | Estado |
|---|---|
| Ambientes pesquisados | Surface Web e Dark Web |
| Sites documentados | 124 (81 + 43) |
| Categorias da Surface Web | 14 |
| Categorias da Dark Web | 6 |
| Países associados (Surface Web) | 16 |
| Avisos de risco | 36 sites · 72 documentos (PT + EN) |
| Relatórios de risco individuais | 18 sites · 36 documentos (PT + EN) |
| Documentação própria dos sites | 106 sites · 212 documentos (PT + EN) |
| Símbolos | 81 oficiais (Surface Web) · 43 ilustrativos (Dark Web) |
| Versão atual | 1.4 |
| Histórico de versões | 1.0, 1.1, 1.2, 1.3 e 1.4 |
| Idiomas | PT-BR e EN-GB |
| Formato dos documentos | Markdown (GitHub) |
| Mapas | Físicos e digitais |

Os números representam a estrutura documentada e podem mudar conforme o projeto evoluir.

## 11. Estrutura do repositório

```text
WebAtlas/
│
├── assets/                         # Banner, prévias dos mapas e símbolos
│   ├── logos/
│   │   ├── surface/                # 81 símbolos oficiais (PNG + SVG) e sources.json
│   │   └── dark/                   # 43 símbolos ilustrativos (mapa 1.3)
│   └── maps/
│
├── Dark Web/
│   ├── README.md                   # Catálogo dos 43 sites com níveis de risco
│   ├── Bitcoin & Cryptocurrency/
│   │   └── DARK-001-Dark Mixer/
│   │       ├── README.md           # Ficha do site
│   │       ├── Documentation_Dark_Mixer_EN-GB.md   # Documentação própria (v1.4)
│   │       ├── Documentacao_Dark_Mixer_PT-BR.md
│   │       ├── Risk_Notice_Yellow_Dark_Web_EN-GB.md
│   │       ├── Aviso_de_Risco_Amarelo_Dark_Web_PT-BR.md
│   │       ├── html.pdf            # Evidência
│   │       └── screenshots.pdf     # Evidência
│   ├── Digital Libraries/
│   ├── Forums & Communities/
│   ├── Illegal Markets/            # Relatórios vermelhos + assets/ com ilustrações
│   ├── News & Journalism/
│   └── Other Services/
│
├── Surface Web/
│   ├── README.md                   # Catálogo dos 81 sites com país e descrição
│   ├── Banks/ · Betting/ · Communities/ · Development-Technology/
│   ├── Games/ · Government/ · Intelligence-Investigation/ · Knowledge/
│   ├── News/ · Operating-Systems/ · Social-Networks/ · Sports/
│   └── Video-Plataforms/ · Web-Portals/      # Cada WEB-XXX com README.md e documentação EN/PT
│
├── Map/
│   ├── Digital-Map/                # Mapas digitais (PDF)
│   └── Physical-Map/               # Mapas desenhados à mão (PDF)
│
├── Reports/                        # Relatórios v1.0 (Markdown)
│   ├── Dark Web Report/
│   └── Surface Web Report/
│
├── Tools/                          # Documentação das ferramentas (Markdown)
│   ├── AI/ · Browser/ · VPN/
│
├── Updates/                        # Histórico versionado
│   ├── 1.0/ · 1.1/ · 1.2/ · 1.3/
│   └── 1.4/
│       ├── Map/                    # Surface Map/ · Complete Map/
│       └── Reports/                # Relatórios da Surface Web v1.4
│
└── README.md
```

## 12. Próximas atualizações

O WebAtlas é um projeto em desenvolvimento contínuo. Possíveis etapas futuras incluem:

- [x] Documentação própria de cada site da Surface Web (v1.4).
- [x] Documentação própria dos sites da Dark Web sem relatório individual (v1.4).
- [x] Símbolos oficiais da Surface Web nos mapas e fichas (v1.4).
- [ ] Nova captura das evidências com divergências (WEB-027, WEB-032, WEB-037, WEB-039 e WEB-077).
- [ ] Reavaliação de Cebulka, Breaking Bad e Tenebris (indícios de nível vermelho).
- [ ] Ocultar os endereços `.onion` visíveis nos PDFs de evidência da Dark Web.
- [ ] Inclusão de novos serviços e categorias.
- [ ] Conclusão da análise do TorzonMarket e aviso de risco para o AirVPN.
- [ ] Novas reavaliações dos níveis de risco.
- [ ] Aperfeiçoamento do sistema de classificação.
- [ ] Desenvolvimento do mapa digital integrado.
- [ ] Aperfeiçoamento da documentação geográfica.
- [ ] Criação de ferramentas auxiliares para automatizar tarefas documentais.
- [x] Conversão dos relatórios e avisos de risco para Markdown.
- [x] Fichas `README.md` para cada registro e catálogos por ambiente.

As próximas versões serão organizadas seguindo o mesmo sistema de versionamento, preservando o histórico do projeto.

## 13. Ética e responsabilidade

O WebAtlas possui finalidade educacional e de pesquisa em cibersegurança. O projeto **não incentiva**:

- A compra ou venda de produtos ilegais.
- A contratação de atividades criminosas.
- O roubo ou a divulgação de informações pessoais.
- A exploração de vulnerabilidades sem autorização.
- A distribuição de malware ou ferramentas maliciosas.
- A exposição de vítimas ou dados sensíveis.

A pesquisa prioriza a segurança, a privacidade, a responsabilidade e o respeito às leis aplicáveis.

## 14. Aviso legal

> [!CAUTION]
> As informações documentadas no WebAtlas são disponibilizadas para fins educacionais e de pesquisa.
>
> A presença de um serviço no projeto não representa aprovação, recomendação ou garantia de legitimidade. As classificações são avaliações documentais baseadas nas evidências disponíveis durante a pesquisa e podem mudar conforme novas informações forem encontradas.
>
> As informações geográficas representam uma classificação institucional ou de origem atribuída aos serviços, não uma localização confirmada de servidores ou infraestrutura.
>
> O autor não incentiva nem assume responsabilidade por usos ilegais ou inadequados das informações disponibilizadas.

<p align="right"><a href="#">⬆️ Voltar ao topo</a></p>

---

# 🇬🇧 English (UK)

<details open>
<summary><b>📚 Contents</b></summary>

1. [About the Project](#1-about-the-project)
2. [Research Organisation](#2-research-organisation)
3. [Risk Classification System](#3-risk-classification-system)
4. [Documentation Methods](#4-documentation-methods)
5. [Markdown Documentation](#5-markdown-documentation)
6. [Redaction and Information Protection Policy](#6-redaction-and-information-protection-policy)
7. [Tools Used](#7-tools-used)
8. [Mapping and Visualisation](#8-mapping-and-visualisation)
9. [Versioned Update System](#9-versioned-update-system)
10. [Project Development](#10-project-development)
11. [Repository Structure](#11-repository-structure)
12. [Future Updates](#12-future-updates)
13. [Ethics and Responsibility](#13-ethics-and-responsibility)
14. [Legal Disclaimer](#14-legal-disclaimer)

</details>

## 1. About the Project

WebAtlas is an independent cybersecurity research, documentation and mapping project focused on the Surface Web and Dark Web.

The research seeks to understand:

- The purpose of digital services.
- Their characteristics and structures.
- The categories they belong to.
- The potential risks associated with them.
- Countries of origin or institutional associations.
- Identifiable relationships between services.
- The differences between Surface Web and Dark Web environments.
- Changes identified during reviews and updates.

The project combines manual research, technical documentation, screenshots, reports, risk assessments and visual maps.

> [!NOTE]
> **Objective:** to produce organised, educational documentation about different internet environments, prioritising safety, responsibility and evidence quality.

### 1.1 Research Workflow

```mermaid
flowchart LR
    A["🔎 Service<br/>selection"] --> B["🗂️ Category<br/>organisation"]
    B --> C["🆔 Identifier<br/>WEB-XXX / DARK-XXX"]
    C --> D{"🚦 Risk<br/>classification"}
    D -->|"🟢 / 🟡"| E["📸 Screenshots<br/>and HTML"]
    D -->|"🔴 / 🟠"| F["📰 External sources<br/>without access"]
    D -->|"⚪"| G["🧾 Unavailability<br/>record"]
    E --> H["📄 Notices and reports<br/>in Markdown"]
    F --> H
    G --> H
    H --> I["🗺️ Physical and<br/>digital maps"]
    I --> J["🔁 Reassessment<br/>and new version"]
    J -.-> D
```

## 2. Research Organisation

The research is divided into two main environments:

| Environment | Access | Records | Categories | Catalogue |
|---|---|:---:|:---:|---|
| 🌍 **Surface Web** | Conventional web browsing | **81** | **14** | [Surface Web/README.md](Surface%20Web/README.md) |
| 🧅 **Dark Web** | Specialised access networks, such as Tor | **43** | **6** | [Dark Web/README.md](Dark%20Web/README.md) |

Each documented service receives an individual identifier, following the `WEB-XXX` or `DARK-XXX` format, with single global numbering. **Every record folder now has its own `README.md`** with the service profile, risk level, documents and available evidence. **Since version 1.4**, all 81 Surface Web sites and the 27 Dark Web sites that had no individual report also have their **own documentation** (EN-GB and PT-BR) in their folder, and every profile shows the site's **symbol**.

### 2.1 Surface Web

Surface Web documentation is organised into 14 categories:

| Category | Description | Sites |
|---|---|:---:|
| [Social Networks](Surface%20Web/Social-Networks) | Social networks and interaction platforms | 11 |
| [News](Surface%20Web/News) | News, journalism and information | 10 |
| [Web Portals](Surface%20Web/Web-Portals) | Portals and digital services | 1 |
| [Sports](Surface%20Web/Sports) | Sports organisations and services | 8 |
| [Betting](Surface%20Web/Betting) | Betting platforms | 3 |
| [Government](Surface%20Web/Government) | Government institutions and portals | 6 |
| [Intelligence & Investigation](Surface%20Web/Intelligence-Investigation) | Intelligence and investigation institutions | 7 |
| [Operating Systems](Surface%20Web/Operating-Systems) | Operating systems and related projects | 9 |
| [Communities](Surface%20Web/Communities) | Online communities and forums | 2 |
| [Development & Technology](Surface%20Web/Development-Technology) | Development, technology and security | 5 |
| [Video Platforms](Surface%20Web/Video-Plataforms) | Video-sharing platforms | 1 |
| [Knowledge](Surface%20Web/Knowledge) | Knowledge, education and digital libraries | 3 |
| [Games](Surface%20Web/Games) | Gaming platforms and services | 4 |
| [Banks](Surface%20Web/Banks) | Banking institutions and financial services | 11 |
| | **Total** | **81** |

> [!NOTE]
> **New in 1.4:** every Surface Web site has its own documentation (`Documentation_<Site>_EN-GB.md` and `Documentacao_<Site>_PT-BR.md`) and its **official symbol** ([`assets/logos/surface`](assets/logos/surface)). See the [Surface Web report v1.4](Updates/1.4/Reports/Surface_Web_Report_v1.4_EN-GB.md).

### 2.2 Geographical Classification

From version 1.2 onwards, Surface Web research includes a geographical dimension, identifying the countries associated with the institutional origins of documented services.

| Country | Sites | Distribution |
|---|:---:|---|
| 🇺🇸 United States | 41 | `██████████████████████████████` 51% |
| 🇧🇷 Brazil | 10 | `███████` 12% |
| 🇬🇧 United Kingdom | 8 | `██████` 10% |
| 🇨🇳 China · 🇫🇷 France · 🇩🇪 Germany · 🇨🇭 Switzerland | 3 each | `██` 4% each |
| 🇳🇱 Netherlands | 2 | `█` 2% |
| 🇦🇷 🇦🇺 🇨🇦 🇫🇮 🇬🇷 🇲🇽 🇷🇺 🇿🇦 (8 countries) | 1 each | `█` 1% each |

See the [v1.2 countries report](Updates/1.2/Countries/Surface_Web_Countries_Report_v1.2_EN-GB.md) for regions and categories.

> [!IMPORTANT]
> Geographical classification does **not** necessarily represent the location of servers, data centres, users or technical infrastructure.

### 2.3 Dark Web

From version 1.3 onwards, Dark Web documentation has received a dedicated expansion, with improved category organisation and updated research materials.

| Category | Description | Sites | 🟢 | 🟡 | 🔴 | ⚪ | Other |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|
| [Bitcoin & Cryptocurrency](Dark%20Web/Bitcoin%20%26%20Cryptocurrency) | Cryptocurrency-related services and content | 6 | – | 4 | – | 2 | – |
| [Digital Libraries](Dark%20Web/Digital%20Libraries) | Digital libraries and information repositories | 2 | 2 | – | – | – | – |
| [Forums & Communities](Dark%20Web/Forums%20%26%20Communities) | Forums, communities and interaction platforms | 7 | 1 | 4 | 1 | 1 | – |
| [Illegal Markets](Dark%20Web/Illegal%20Markets) | Marketplaces associated with illegal activities | 16 | – | – | 15 | – | 🟠 1 |
| [News & Journalism](Dark%20Web/News%20%26%20Journalism) | News, journalism and information services | 1 | – | 1 | – | – | – |
| [Other Services](Dark%20Web/Other%20Services) | Services that do not fit into the previous categories | 11 | 8 | 1 | 1 | – | ⚫ 1 |
| | **Total** | **43** | **11** | **10** | **17** | **3** | **2** |

The full catalogue, with risk level, description and links to each site's documents, is in **[Dark Web/README.md](Dark%20Web/README.md)**.

In version 1.4 the **27 sites** that still had no individual report received their own documentation: 25 green, yellow, unknown or unrated sites gained a site documentation, and the red-level **Bipharma** (DARK-010) and **USAcitizenship** (DARK-014) gained risk reports prepared without accessing the sites.

> [!CAUTION]
> `.onion` addresses are **intentionally omitted** from the repository. The purpose is to document and analyse these environments, not to facilitate access to potentially dangerous services or illegal activities.

## 3. Risk Classification System

WebAtlas uses a colour-based classification system to represent the level of risk identified during research. More than a grade, each level works as a **rule of conduct**: it defines whether a site may be accessed, with what precautions and how often it should be reassessed.

| Level | Classification | Description | Conduct | Reassessment | Sites |
|---|---|---|---|---|:---:|
| ![green](https://img.shields.io/badge/-GREEN-16a34a?style=flat-square) | Low Risk | Identifiable legitimate purpose and apparently low risk during normal use | Access allowed with up-to-date Tor Browser, *Safer* level, no personal login | Every 30 days | 11 |
| ![yellow](https://img.shields.io/badge/-YELLOW-eab308?style=flat-square) | Moderate Risk | Requires caution due to uncertain reliability or potential threats | Extra caution: *Safest* level, no downloads or personal data, isolated environment if possible | Every 15 days | 10 |
| ![red](https://img.shields.io/badge/-RED-dc2626?style=flat-square) | High Risk | Associated with criminal activity, fraud, malware or other serious risks | **DO NOT ACCESS**; address never recorded; individual report | Kept until clear evidence to the contrary | 17 |
| ![unknown](https://img.shields.io/badge/-UNKNOWN-6b7280?style=flat-square) | Unknown | Insufficient evidence for a reliable assessment | "No information, no access"; gather data via the Surface Web | Every 30 days; inactive after 90 days | 3 |
| ![under review](https://img.shields.io/badge/-UNDER%20REVIEW-ea580c?style=flat-square) | Provisional | Between yellow and red (TorzonMarket) | Red-level conduct until the final decision | Until concluded | 1 |
| ![unrated](https://img.shields.io/badge/-UNRATED-9ca3af?style=flat-square) | No notice | No risk notice yet (AirVPN) | Same care as for unknown | — | 1 |

```mermaid
%%{init: {"themeVariables": {"pie1": "#16a34a", "pie2": "#eab308", "pie3": "#dc2626", "pie4": "#6b7280", "pie5": "#ea580c", "pie6": "#9ca3af", "pieStrokeColor": "#ffffff", "pieOuterStrokeWidth": "0px"}}}%%
pie showData
    title Dark Web · risk levels (v1.3)
    "Green" : 11
    "Yellow" : 10
    "Red" : 17
    "Unknown" : 3
    "Under review" : 1
    "Unrated" : 1
```

The classification considers the identified purpose of each service and the general risks associated with its use.

> [!WARNING]
> **This classification does not guarantee safety.** Even services considered low risk may contain vulnerabilities, fake pages, scams or malicious content.

### 3.1 Risk and Assessment Confidence

WebAtlas distinguishes between two concepts:

- **Risk:** represents the level of exposure or danger identified.
- **Confidence:** represents the quality and quantity of evidence supporting the assessment.

An assessment may indicate high risk with low confidence when concerning indicators exist but reliable evidence remains limited.

### 3.2 Risk-Level Reassessment

Classifications are not considered permanent. Level changes follow a deliberate asymmetry: **downgrading is quick, upgrading is slow**. One reliable sign of danger is enough to raise the risk level; lowering it requires verifiable evidence.

```mermaid
stateDiagram-v2
    direction LR
    Unknown --> Green: operator identified,<br/>address confirmed
    Unknown --> Yellow: partial evidence
    Unknown --> Red: clear sign of danger
    Green --> Yellow: doubt or change
    Yellow --> Green: all green criteria met
    Green --> Red: scam, malware or illegal content
    Yellow --> Red: scam, malware or illegal content
    Red --> Yellow: only with clear evidence,<br/>without accessing the site
    Green --> Unknown: offline
    Yellow --> Unknown: offline
```

Reassessments may consider changes in a service's operation or purpose, newly available evidence, changes in information reliability, changes in access and exposure conditions, and corrections to previous assessments. They are documented in dedicated reports, such as the [version 1.1 reassessment record](Updates/1.1/Dark%20Web%20Reviews/Reviews-ENG.md).

| Version | Date | Recorded change |
|---|---|---|
| 1.0 | 2 Nov 2026 | Initial classification of 30 sites: 11 🔴, 8 🟡, 7 🟢 and 4 ⚪ |
| 1.1 | 6 Nov 2026 | Reassessment no. 1: **Bipharma** moved from ⚪ unknown to 🔴 red |
| 1.3 | 10 Dec 2026 | 13 sites added (DARK-031 to DARK-043); TorzonMarket 🟠 under review; AirVPN ⚫ unrated |
| 1.4 | 21 Dec 2026 | No level changed; reassessment of **Cebulka**, **Breaking Bad** and **Tenebris** towards 🔴 red recommended (see the [symbols and corrections report](Updates/1.4/Reports/Symbols_and_Corrections_Report_v1.4_EN-GB.md)) |

> [!TIP]
> A classification change does not necessarily mean that the service itself has changed; it may also reflect the quality or quantity of available evidence. Notices issued at an earlier level now carry a **status update note** showing the current level.

### 3.3 Unknown or Unavailable Services

An unavailable service is not automatically considered dangerous. When there is insufficient evidence for an assessment, documentation may include screenshots of errors or unavailability, the date and time of verification attempts, the address origin, browser error messages, research limitations and the reasons for an unknown classification.

## 4. Documentation Methods

Documentation methods depend on the risk classification and the safety conditions of the research process.

| Level | Screenshots | HTML | Document | Direct access |
|---|:---:|:---:|---|:---:|
| 🟢 Low risk | ✅ | ✅ when safely obtained | Green risk notice | ✅ |
| 🟡 Moderate risk | ✅ where appropriate | ⚠️ only if safe | Yellow risk notice | ⚠️ with caution |
| 🔴 High risk | ❌ | ❌ | Individual report based on external sources, with a conceptual illustration | ❌ **never** |
| ⚪ Unknown | Error records, where available | ❌ | Unknown risk notice and verification report | ❌ |

High-risk services are **never directly accessed** for documentation purposes. The images in red reports are conceptual illustrations created for each report, not screenshots.

## 5. Markdown Documentation

All reports, risk notices, individual risk reports and tool documentation have been **converted from PDF to Markdown (`.md`)**, GitHub's native format. Documents can now be read directly in the browser, searched, compared between versions (`diff`) and linked to one another.

| Document type | Location | Documents |
|---|---|:---:|
| 🚦 Risk notices (green, yellow, unknown, red) | `Dark Web/<category>/DARK-XXX-*/` | 72 |
| 🔴 Individual risk reports | `Dark Web/<category>/DARK-XXX-*/` | 36 |
| 📘 Surface Web site documentation (v1.4) | `Surface Web/<category>/WEB-XXX-*/` | 162 |
| 📘 Dark Web site documentation (v1.4) | `Dark Web/<category>/DARK-XXX-*/` | 50 |
| 📊 Consolidated reports and reassessments | [`Reports/`](Reports) and [`Updates/`](Updates) | 24 |
| 🧰 Tool documentation | [`Tools/`](Tools) | 14 |

Each converted document includes breadcrumb navigation, risk and identifier badges, a profile table (document type, site, category, current level and a link to the other language), GitHub alerts highlighting the risk level, figures extracted from the original PDFs, and, in risk notices, form fields **filled in** from the repository's records. Evidence captures (`html.pdf`, `screenshots.pdf`) and maps remain as PDFs because they are visual material.

### 5.1 Key Documents

| Document | 🇬🇧 English | 🇧🇷 Português |
|---|---|---|
| Surface Web report · v1.4 | [Surface_Web_Report_v1.4_EN-GB.md](Updates/1.4/Reports/Surface_Web_Report_v1.4_EN-GB.md) | [Relatorio_Surface_Web_v1.4_PT-BR.md](Updates/1.4/Reports/Relatorio_Surface_Web_v1.4_PT-BR.md) |
| Symbols and corrections report · v1.4 | [Symbols_and_Corrections_Report_v1.4_EN-GB.md](Updates/1.4/Reports/Symbols_and_Corrections_Report_v1.4_EN-GB.md) | [Relatorio_Simbolos_e_Correcoes_v1.4_PT-BR.md](Updates/1.4/Reports/Relatorio_Simbolos_e_Correcoes_v1.4_PT-BR.md) |
| Consolidated Dark Web report · v1.3 | [Dark_Web_Report_v1.3_EN-GB.md](Updates/1.3/Dark%20Web%20Documentation/Dark_Web_Report_v1.3_EN-GB.md) | [Relatorio_Dark_Web_v1.3_PT-BR.md](Updates/1.3/Dark%20Web%20Documentation/Relatorio_Dark_Web_v1.3_PT-BR.md) |
| Surface Web report · v1.2 | [Surface_Web_Report_v1.2_EN-GB.md](Updates/1.2/Surface%20Web%20Documentation/Surface_Web_Report_v1.2_EN-GB.md) | [Relatorio_Surface_Web_v1.2_PT-BR.md](Updates/1.2/Surface%20Web%20Documentation/Relatorio_Surface_Web_v1.2_PT-BR.md) |
| Countries report · v1.2 | [Surface_Web_Countries_Report_v1.2_EN-GB.md](Updates/1.2/Countries/Surface_Web_Countries_Report_v1.2_EN-GB.md) | [Relatorio_Paises_Surface_Web_v1.2_PT-BR.md](Updates/1.2/Countries/Relatorio_Paises_Surface_Web_v1.2_PT-BR.md) |
| Level reassessments · v1.1 | [Reviews-ENG.md](Updates/1.1/Dark%20Web%20Reviews/Reviews-ENG.md) | [Reviews-PT.md](Updates/1.1/Dark%20Web%20Reviews/Reviews-PT.md) |
| Dark Web report · v1.1 | [Report-ENG.md](Updates/1.1/Reports/Dark%20Web%20Report/Report-ENG.md) | [Report-PT.md](Updates/1.1/Reports/Dark%20Web%20Report/Report-PT.md) |
| Surface Web report · v1.1 | [Report-ENG.md](Updates/1.1/Reports/Surface%20Web%20Report/Report-ENG.md) | [Report-PT.md](Updates/1.1/Reports/Surface%20Web%20Report/Report-PT.md) |
| Original reports · v1.0 | [Dark Web](Reports/Dark%20Web%20Report/Report-ENG.md) · [Surface Web](Reports/Surface%20Web%20Report/Report-ENG.md) | [Dark Web](Reports/Dark%20Web%20Report/Report-PT.md) · [Surface Web](Reports/Surface%20Web%20Report/Report-PT.md) |

## 6. Redaction and Information Protection Policy

WebAtlas applies a redaction policy to prevent unnecessary disclosure of sensitive information or details that could facilitate illegal activities.

| Element | Treatment |
|---|---|
| `.onion` addresses | ❌ Never recorded |
| Explicit imagery of illegal products | 🔲 Redacted |
| Prices and per-unit purchasing information | 🔲 Redacted |
| Negotiation and payment details | 🔲 Redacted |
| Faces and personal information in identity documents | 🔲 Redacted |
| Seller and individual identifiers | 🔲 Redacted |
| Information that could facilitate criminal activity | 🔲 Redacted |
| Victim data and exposed personal information | 🔲 Redacted |
| A service's purpose and structure | ✅ Retained, provided it does not expose victims or facilitate illegal activities |

## 7. Tools Used

Tools used during the project's development are organised into three groups, each with its own documentation, now in Markdown.

| Group | Tool | Role in the project | Documentation |
|---|---|---|---|
| 🌐 Browser | Google Chrome | Exploring the Surface Web | [EN](Tools/Browser/Chrome/Documentation/Documentation-ENG.md) · [PT](Tools/Browser/Chrome/Documentation/Documentation-PT.md) |
| 🧅 Browser | Tor Browser | Access to the Tor network and `.onion` addresses | [EN](Tools/Browser/Tor-Browser/Documentation/Documentation-ENG.md) · [PT](Tools/Browser/Tor-Browser/Documentation/Documentation-PT.md) |
| 🛡️ Privacy and networking | Mullvad VPN | Complementary network layer | [EN](Tools/VPN/Mullvad-VPN/Documentation/Documentation-ENG.md) · [PT](Tools/VPN/Mullvad-VPN/Documentation/Documentation-PT.md) |
| 🤖 Research and assistance | ChatGPT | Organising the repository: structure, naming and categories | [EN](Tools/AI/ChatGPT/Documentation/Documentation-ENG.md) · [PT](Tools/AI/ChatGPT/Documentation/Documentation-PT.md) |
| 🤖 Research and assistance | Google Gemini | Choosing the sites that make up the repository | [EN](Tools/AI/Gemini/Documentation/Documentation-ENG.md) · [PT](Tools/AI/Gemini/Documentation/Documentation-PT.md) |
| 🤖 Research and assistance | Grok | Project coordination and prevention of serious failures | [EN](Tools/AI/Grok/Documentation-ENG.md) · [PT](Tools/AI/Grok/Documentation-PT.md) |
| 🤖 Research and assistance | Claude | Writing documentation and reports | [EN](Tools/AI/Claude/Documentation/Documentation-ENG.md) · [PT](Tools/AI/Claude/Documentation/Documentation-PT.md) |

<p align="center">
  <img src="Tools/AI/Grok/assets/Documentation-ENG-fig1.png" alt="Coordination diagram between the project's tools" width="70%">
</p>

> [!WARNING]
> The use of Tor or VPN services does **not** guarantee complete anonymity or security.

## 8. Mapping and Visualisation

Mapping is one of the central elements of WebAtlas. The project uses physical and digital maps to represent identified services, their categories, associated countries and documented relationships.

```mermaid
flowchart LR
    P1["1 · Research"] --> P2["2 · Categories"] --> P3["3 · Physical maps"] --> P4["4 · Digitisation"]
    P4 --> P5["5 · Surface Web map"] --> P7["7 · Complete map"]
    P4 --> P6["6 · Dark Web map"] --> P7
    P7 --> P8["8 · Continuous review"]
```

Relationships between services are only represented when supported by evidence. A simple mention or reference does not prove ownership or a technical connection.

### 8.1 Complete Map · v1.4

<p align="center">
  <a href="Updates/1.4/Map/Complete%20Map/Complete_Web_Map_Surface_Dark_v1.4_EN-GB_A4.pdf"><img src="assets/maps/complete-web-map-v1.4.png" alt="WebAtlas v1.4 complete map: Surface Web (81 sites, with official symbols) and Dark Web (43 sites)" width="100%"></a>
</p>

📥 [Complete Surface Web + Dark Web Map (PT-BR)](Updates/1.4/Map/Complete%20Map/Mapa_Completo_Surface_Dark_v1.4_PT-BR_A4.pdf) · [Complete Web Map (EN-GB)](Updates/1.4/Map/Complete%20Map/Complete_Web_Map_Surface_Dark_v1.4_EN-GB_A4.pdf) · Previous version: [v1.3](Updates/1.3/Map/Complete%20Map)

In version 1.4 the Surface Web monograms were replaced by each site's **official symbol**; the Dark Web keeps its illustrative symbols, with the risk bar under each one.

### 8.2 Maps by Environment

| 🌍 Surface Web · v1.4 | 🧅 Dark Web · v1.3 |
|---|---|
| [Map (EN-GB)](Updates/1.4/Map/Surface%20Map/Surface_Web_Map_v1.4_EN-GB_A4.pdf) · [Mapa (PT-BR)](Updates/1.4/Map/Surface%20Map/Mapa_Surface_Web_v1.4_PT-BR_A4.pdf) · [v1.2](Updates/1.2/Maps/Surface%20Web%20Map) | [Map (EN-GB)](Updates/1.3/Map/Dark%20Web%20Map/Dark_Web_Map_v1.3_EN-GB_A4.pdf) · [Mapa (PT-BR)](Updates/1.3/Map/Dark%20Web%20Map/Mapa_Dark_Web_v1.3_PT-BR_A4.pdf) |

Previews of both maps, the Dark Web risk map and the hand-drawn physical maps are shown in [section 8 of the Portuguese version](#8-mapas-e-visualização). All maps: [digital maps](Map/Digital-Map) · [physical maps](Map/Physical-Map) · [map history by version](Updates).

## 9. Versioned Update System

WebAtlas includes a versioning system to preserve research history and organise the project's development. Each update has its own directory inside `Updates/`, containing the materials associated with that version.

```mermaid
timeline
    title WebAtlas development
    1.0 · 2 Nov 2026 : First maps and reports : 30 Dark Web sites classified
    1.1 · 6 Nov 2026 : Reassessment no. 1 : Bipharma ⚪ → 🔴 : Updated maps and reports
    1.2 · 23 Nov 2026 : Surface Web with 81 sites and 14 categories : Geographical classification (16 countries) : Banks category
    1.3 · 10 Dec 2026 : Dark Web with 43 sites : Consolidated report : New complete maps
    1.4 · 21 Dec 2026 : Own documentation for the 81 Surface Web sites : Official symbols : Dark Web site documentation : 1.4 maps
```

### 9.1 Version History

| Version | Main Changes | Materials |
|---|---|---|
| [1.0](Updates/1.0) | First organised collection of maps and reports | [Reports](Updates/1.0/Reports) · [Maps](Updates/1.0/Maps) |
| [1.1](Updates/1.1) | Updated maps, reports and Dark Web reassessments | [Reports](Updates/1.1/Reports) · [Reassessments](Updates/1.1/Dark%20Web%20Reviews/Reviews-ENG.md) · [Maps](Updates/1.1/Maps) |
| [1.2](Updates/1.2) | Surface Web expansion, geographical classification and new maps | [Report](Updates/1.2/Surface%20Web%20Documentation/Surface_Web_Report_v1.2_EN-GB.md) · [Countries](Updates/1.2/Countries/Surface_Web_Countries_Report_v1.2_EN-GB.md) · [Maps](Updates/1.2/Maps) |
| [1.3](Updates/1.3) | Expanded Dark Web documentation and updated complete maps | [Report](Updates/1.3/Dark%20Web%20Documentation/Dark_Web_Report_v1.3_EN-GB.md) · [Maps](Updates/1.3/Map) |
| [1.4](Updates/1.4) | Own documentation for every site, official Surface Web symbols and new maps | [Reports](Updates/1.4/Reports) · [Surface Web map](Updates/1.4/Map/Surface%20Map) · [Complete map](Updates/1.4/Map/Complete%20Map) |

### 9.2 Purpose of Version Control

The update system allows WebAtlas to:

1. Preserve documents from previous versions.
2. Compare maps and reports from different periods.
3. Record changes in risk assessments.
4. Document new services and categories.
5. Maintain an organised development history.
6. Consult previous research without replacing historical materials.

With documents in Markdown, Git history itself now shows **line by line** what changed between versions of each report.

## 10. Project Development

WebAtlas is independently developed through research, manual organisation, documentation, analysis, reassessment and visual mapping. The process requires attention to evidence quality, file organisation and research safety.

| Information | Status |
|---|---|
| Research environments | Surface Web and Dark Web |
| Documented sites | 124 (81 + 43) |
| Surface Web categories | 14 |
| Dark Web categories | 6 |
| Associated countries (Surface Web) | 16 |
| Risk notices | 36 sites · 72 documents (PT + EN) |
| Individual risk reports | 18 sites · 36 documents (PT + EN) |
| Site documentation | 106 sites · 212 documents (PT + EN) |
| Symbols | 81 official (Surface Web) · 43 illustrative (Dark Web) |
| Current version | 1.4 |
| Version history | 1.0, 1.1, 1.2, 1.3 and 1.4 |
| Languages | PT-BR and EN-GB |
| Document format | Markdown (GitHub) |
| Maps | Physical and digital |

These figures reflect the documented project structure and may change as the project develops.

## 11. Repository Structure

The repository is organised to support navigation, maintenance and future expansion. See the [annotated tree in the Portuguese version](#11-estrutura-do-repositório); in short:

| Folder | Contents |
|---|---|
| [`assets/`](assets) | Banner, map previews and symbols ([`logos/surface`](assets/logos/surface): 81 official · [`logos/dark`](assets/logos/dark): 43 illustrative) |
| [`Dark Web/`](Dark%20Web/README.md) | 6 categories · 43 `DARK-XXX` folders, each with `README.md`, risk notices/reports or site documentation (`.md`) and evidence (`.pdf`) |
| [`Surface Web/`](Surface%20Web/README.md) | 14 categories · 81 `WEB-XXX` folders, each with `README.md`, site documentation in EN and PT (`.md`) and evidence (`.pdf`) |
| [`Map/`](Map) | Digital and physical maps (PDF) |
| [`Reports/`](Reports) | Version 1.0 reports (Markdown) |
| [`Tools/`](Tools) | Tool documentation (Markdown) and screenshots |
| [`Updates/`](Updates) | Versioned history: 1.0, 1.1, 1.2, 1.3 and 1.4 ([maps](Updates/1.4/Map) · [reports](Updates/1.4/Reports)) |

## 12. Future Updates

WebAtlas is an ongoing project. Potential future developments include:

- [x] Own documentation for every Surface Web site (v1.4).
- [x] Own documentation for the Dark Web sites without an individual report (v1.4).
- [x] Official Surface Web symbols on the maps and profiles (v1.4).
- [ ] Recapturing the evidence with discrepancies (WEB-027, WEB-032, WEB-037, WEB-039 and WEB-077).
- [ ] Reassessing Cebulka, Breaking Bad and Tenebris (red-level indicators).
- [ ] Redacting the `.onion` addresses visible in the Dark Web evidence PDFs.
- [ ] Adding new services and categories.
- [ ] Concluding the TorzonMarket review and issuing a risk notice for AirVPN.
- [ ] Conducting further risk-level reassessments.
- [ ] Improving the classification system.
- [ ] Developing an integrated digital map.
- [ ] Improving geographical documentation.
- [ ] Creating supporting tools to automate documentation tasks.
- [x] Converting reports and risk notices to Markdown.
- [x] `README.md` profiles for every record and catalogues per environment.

Future versions will follow the same versioning system, preserving the project's historical records.

## 13. Ethics and Responsibility

WebAtlas is intended for educational and cybersecurity research purposes. The project **does not encourage**:

- The purchase or sale of illegal products.
- The hiring of criminal services.
- The theft or disclosure of personal information.
- Unauthorised vulnerability exploitation.
- The distribution of malware or malicious tools.
- The exposure of victims or sensitive data.

Research prioritises safety, privacy, responsibility and compliance with applicable laws.

## 14. Legal Disclaimer

> [!CAUTION]
> The information documented in WebAtlas is provided for educational and research purposes.
>
> The presence of a service in the project does not represent endorsement, recommendation or a guarantee of legitimacy. Classifications are documentary assessments based on the evidence available during research and may change as new information becomes available.
>
> Geographical information represents an institutional or origin-based classification assigned to services, not a confirmed location of servers or infrastructure.
>
> The author does not encourage or assume responsibility for illegal or inappropriate uses of the information provided.

<p align="right"><a href="#">⬆️ Back to top</a></p>

---

<div align="center">

| | |
|---|---|
| **Project** | WebAtlas |
| **Repository** | [github.com/Udinocraft/WebAtlas](https://github.com/Udinocraft/WebAtlas) |
| **Author** | Udinocraft |
| **Languages** | Brazilian Portuguese and British English |
| **Purpose** | Cybersecurity Research, Documentation and Mapping |
| **Current Version** | 1.4 |

<sub>Made for education and cybersecurity research · Feito para educação e pesquisa em cibersegurança</sub>

</div>
