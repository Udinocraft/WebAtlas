# 🌐 WebAtlas

**Surface Web & Dark Web Research, Documentation and Mapping**

[![Project](https://img.shields.io/badge/Project-WebAtlas-2563eb?style=for-the-badge)](https://github.com/Udinocraft/WebAtlas)
[![Focus](https://img.shields.io/badge/Focus-Cybersecurity-111827?style=for-the-badge)](https://github.com/Udinocraft)
[![Languages](https://img.shields.io/badge/Languages-PT--BR%20%7C%20EN--GB-16a34a?style=for-the-badge)](#-languages)
[![Version](https://img.shields.io/badge/Version-1.3-eab308?style=for-the-badge)](https://github.com/Udinocraft/WebAtlas/tree/main/Updates/1.3)
[![Status](https://img.shields.io/badge/Status-Active%20Development-eab308?style=for-the-badge)](#-project-development)

**WebAtlas** is an independent cybersecurity research, documentation and mapping project focused on the Surface Web and Dark Web.

The project aims to identify, organise, document and analyse digital services, their purposes, characteristics, categories, geographical associations and potential risks.

Through technical reports, visual maps, evidence documentation and risk assessments, WebAtlas provides an organised overview of different web environments.

The project follows a versioned update system, preserving previous research and documenting its evolution over time.

---

# 🇧🇷 Português

## 1. Sobre o projeto

O WebAtlas é um projeto independente de pesquisa em cibersegurança dedicado à documentação e ao mapeamento de serviços encontrados na Surface Web e na Dark Web.

A pesquisa procura compreender:

- A finalidade dos serviços digitais.
- Suas características e estruturas.
- As categorias às quais pertencem.
- Os possíveis riscos associados.
- Os países de origem ou associações institucionais.
- As relações identificáveis entre diferentes serviços.
- As diferenças entre os ambientes da Surface Web e Dark Web.
- As mudanças identificadas durante revisões e atualizações.

O projeto combina pesquisa manual, documentação técnica, capturas de tela, relatórios, avaliações de risco e mapas visuais.

**Objetivo:** produzir uma documentação organizada e educativa sobre diferentes ambientes da internet, priorizando a segurança, a responsabilidade e a qualidade das evidências.

## 2. Organização da pesquisa

A pesquisa é dividida em dois ambientes principais:

- **Surface Web:** serviços acessíveis por meio da navegação convencional.
- **Dark Web:** serviços associados a redes de acesso especializado, como a rede Tor.

Cada serviço documentado recebe um identificador próprio, seguindo os padrões `WEB-XXX` ou `DARK-XXX`.

Esses identificadores facilitam a organização dos registros e sua referência nos relatórios e mapas.

### 2.1 Surface Web

A documentação da Surface Web está organizada em 14 categorias:

| Categoria | Descrição |
|---|---|
| Social Networks | Redes sociais e plataformas de interação |
| News | Notícias, jornalismo e informação |
| Web Portals | Portais e serviços digitais |
| Sports | Organizações e serviços esportivos |
| Betting | Plataformas de apostas |
| Government | Instituições e portais governamentais |
| Intelligence & Investigation | Instituições de inteligência e investigação |
| Operating Systems | Sistemas operacionais e projetos relacionados |
| Communities | Comunidades e fóruns |
| Development & Technology | Desenvolvimento, tecnologia e segurança |
| Video Platforms | Plataformas de vídeo |
| Knowledge | Conhecimento, educação e bibliotecas digitais |
| Games | Plataformas e serviços de jogos |
| Banks | Instituições bancárias e serviços financeiros |

O catálogo documentado na versão 1.2 possui 81 registros distribuídos entre essas categorias. A organização individual dos serviços pode ser consultada na pasta [Surface Web](https://github.com/Udinocraft/WebAtlas/tree/main/Surface%20Web).

### 2.2 Classificação geográfica

A partir da versão 1.2, a pesquisa da Surface Web passou a incluir uma dimensão geográfica.

Essa classificação procura identificar os países associados à origem institucional dos serviços documentados.

Seus objetivos são:

- Organizar os registros por país.
- Identificar a distribuição geográfica das organizações.
- Ampliar o contexto institucional da pesquisa.
- Facilitar a visualização geográfica nos mapas.

**Importante:** a classificação geográfica não representa necessariamente a localização dos servidores, data centres, utilizadores ou infraestrutura técnica dos serviços.

### 2.3 Dark Web

A partir da versão 1.3, a documentação da Dark Web recebeu uma expansão dedicada, com organização por categorias e atualização dos materiais de pesquisa.

As categorias atualmente utilizadas são:

| Categoria | Descrição |
|---|---|
| Bitcoin & Cryptocurrency | Serviços e conteúdos relacionados a criptomoedas |
| Digital Libraries | Bibliotecas digitais e repositórios de informação |
| Forums & Communities | Fóruns, comunidades e plataformas de interação |
| Illegal Markets | Mercados associados a atividades ilegais |
| News & Journalism | Notícias, jornalismo e serviços de informação |
| Other Services | Serviços que não se enquadram nas categorias anteriores |

Os registros estão organizados na pasta [Dark Web](https://github.com/Udinocraft/WebAtlas/tree/main/Dark%20Web).

Os endereços `.onion` são intencionalmente omitidos do repositório. O objetivo é documentar e analisar os ambientes, não facilitar o acesso a serviços potencialmente perigosos ou atividades ilegais.

## 3. Sistema de classificação de risco

O WebAtlas utiliza um sistema visual de classificação para representar o nível de risco identificado durante a pesquisa.

| Cor | Classificação | Descrição |
|---|---|---|
| 🟢 Verde | Baixo risco | Finalidade legítima identificável e baixo risco aparente durante o uso normal |
| 🟡 Amarelo | Risco moderado | Exige cautela devido à confiabilidade incerta ou a possíveis ameaças |
| 🔴 Vermelho | Alto risco | Associado a atividades criminosas, fraudes, malware ou outros riscos graves |
| ⚪ Cinza | Desconhecido | Evidências insuficientes para uma avaliação confiável |

A classificação considera a finalidade identificada do serviço e os riscos gerais associados à sua utilização.

**A classificação não representa uma garantia de segurança.** Mesmo serviços considerados de baixo risco podem apresentar vulnerabilidades, páginas falsas, golpes ou conteúdo malicioso.

### 3.1 Risco e confiança da avaliação

O WebAtlas diferencia dois conceitos:

- **Risco:** representa o nível de exposição ou perigo identificado.
- **Confiança:** representa a qualidade e a quantidade de evidências disponíveis para sustentar a avaliação.

Uma avaliação pode apresentar risco elevado e confiança baixa quando existem indicadores preocupantes, mas poucas evidências verificáveis.

Essa separação evita que uma classificação seja interpretada como uma conclusão absoluta quando a documentação ainda é limitada.

### 3.2 Reavaliação dos níveis de risco

As classificações não são consideradas permanentes.

Novas evidências podem justificar a revisão de uma avaliação anterior. As reavaliações podem considerar:

- Alterações identificadas no funcionamento ou finalidade do serviço.
- Novas evidências disponíveis.
- Mudanças na confiabilidade das informações.
- Alterações nas condições de acesso e exposição.
- Correções de avaliações anteriores.

As mudanças são documentadas em relatórios próprios, permitindo acompanhar a evolução das avaliações entre diferentes versões.

Uma alteração de classificação não significa necessariamente que o serviço tenha mudado. Ela também pode representar uma mudança na qualidade ou quantidade das evidências disponíveis.

### 3.3 Serviços desconhecidos ou indisponíveis

Um serviço indisponível não é automaticamente considerado perigoso.

Quando não existem evidências suficientes para uma avaliação, a documentação pode incluir:

- Capturas de tela de erros ou indisponibilidade.
- Data e horário da tentativa de verificação.
- Origem do endereço.
- Mensagens apresentadas pelo navegador.
- Limitações encontradas durante a pesquisa.
- Justificativa para a classificação desconhecida.

## 4. Métodos de documentação

Os métodos utilizados dependem da classificação de risco e das condições de segurança da pesquisa.

**Serviços de baixo risco:**
- Capturas de tela.
- Documentação individual.
- Arquivos HTML, quando obtidos de maneira segura.

**Serviços de risco moderado:**
- Capturas de tela, quando apropriadas.
- Relatórios individuais.
- Arquivos HTML somente quando sua obtenção e análise forem consideradas seguras.

**Serviços de alto risco:**
- Relatórios baseados em fontes externas.
- Referências e evidências públicas.
- Análise da finalidade e dos riscos identificados.

Serviços classificados como alto risco não são acessados diretamente para produzir documentação.

**Serviços desconhecidos ou indisponíveis:**
- Registros de erros, quando disponíveis.
- Informações sobre a origem do endereço.
- Relatórios de verificação.
- Documentação das limitações encontradas.

## 5. Política de censura e proteção de informações

O WebAtlas utiliza uma política de censura para evitar a divulgação desnecessária de informações sensíveis ou detalhes que possam facilitar atividades ilegais.

Entre os elementos que podem ser censurados estão:

- Imagens explícitas de produtos ilegais.
- Preços e informações de compra por unidade.
- Informações de negociação e pagamento.
- Rostos e dados pessoais presentes em documentos.
- Identificadores de vendedores e indivíduos.
- Informações que facilitem a contratação de atividades criminosas.
- Dados de vítimas ou informações pessoais expostas.

As informações necessárias para compreender a finalidade e a estrutura dos serviços podem ser preservadas, desde que isso não exponha vítimas nem facilite atividades ilegais.

## 6. Ferramentas utilizadas

As ferramentas utilizadas durante o desenvolvimento do projeto estão organizadas em três grupos.

**Navegadores:**
- Google Chrome.
- Tor Browser.

**Privacidade e rede:**
- Mullvad VPN.

**Pesquisa e assistência:**
- ChatGPT.
- Claude.
- Google Gemini.
- Grok.

Essas ferramentas auxiliam na pesquisa, organização, documentação e análise das informações.

A utilização de Tor ou VPN não representa anonimato absoluto nem garante segurança.

## 7. Mapas e visualização

O mapeamento é um dos elementos centrais do WebAtlas.

O projeto utiliza mapas físicos e digitais para representar os serviços identificados, suas categorias, os países associados e as relações documentadas entre eles.

O processo de mapeamento envolve:

1. Pesquisa e identificação dos serviços.
2. Organização dos registros em categorias.
3. Criação de mapas físicos.
4. Digitalização e organização dos mapas.
5. Desenvolvimento do mapa da Surface Web.
6. Desenvolvimento do mapa da Dark Web.
7. Integração dos ambientes em um mapa completo.
8. Revisão e atualização conforme novas informações são documentadas.

As relações entre serviços somente são representadas quando existem evidências que as sustentem. Uma simples menção ou referência não comprova propriedade ou conexão técnica.

### 7.1 Mapas do projeto

Os mapas físicos e digitais podem ser consultados diretamente no repositório:

- [Mapas digitais](https://github.com/Udinocraft/WebAtlas/tree/main/Map/Digital-Map)
- [Mapas físicos](https://github.com/Udinocraft/WebAtlas/tree/main/Map/Physical-Map)

### 7.2 Mapas da versão 1.3

A versão 1.3 disponibiliza mapas atualizados em português brasileiro e inglês britânico.

**Mapa completo:**
- [Mapa completo Surface Web + Dark Web (PT-BR)](https://github.com/Udinocraft/WebAtlas/blob/main/Updates/1.3/Map/Complete%20Map/Mapa_Completo_Surface_Dark_v1.3_PT-BR_A4.pdf)
- [Complete Web Map (EN-GB)](https://github.com/Udinocraft/WebAtlas/blob/main/Updates/1.3/Map/Complete%20Map/Complete_Web_Map_Surface_Dark_v1.3_EN-GB_A4.pdf)

**Mapa da Dark Web:**
- [Mapa Dark Web (PT-BR)](https://github.com/Udinocraft/WebAtlas/blob/main/Updates/1.3/Map/Dark%20Web%20Map/Mapa_Dark_Web_v1.3_PT-BR_A4.pdf)
- [Dark Web Map (EN-GB)](https://github.com/Udinocraft/WebAtlas/blob/main/Updates/1.3/Map/Dark%20Web%20Map/Dark_Web_Map_v1.3_EN-GB_A4.pdf)

## 8. Sistema de atualizações e versões

O WebAtlas possui um sistema de versionamento para preservar o histórico da pesquisa e organizar a evolução do projeto.

Cada atualização possui uma pasta própria dentro de `Updates/`, contendo os materiais correspondentes àquela versão.

### 8.1 Histórico de versões

| Versão | Principais alterações |
|---|---|
| [1.0](https://github.com/Udinocraft/WebAtlas/tree/main/Updates/1.0) | Primeira organização dos mapas e relatórios |
| [1.1](https://github.com/Udinocraft/WebAtlas/tree/main/Updates/1.1) | Atualizações de mapas, relatórios e reavaliações da Dark Web |
| [1.2](https://github.com/Udinocraft/WebAtlas/tree/main/Updates/1.2) | Expansão da Surface Web, classificação geográfica e novos mapas |
| [1.3](https://github.com/Udinocraft/WebAtlas/tree/main/Updates/1.3) | Expansão da documentação da Dark Web e atualização dos mapas completos |

### 8.2 Versão 1.3: Dark Web

A versão 1.3 tem como foco principal a documentação da Dark Web.

Os materiais estão organizados em duas áreas:

**Documentação:**
- [Relatório Dark Web v1.3 (PT-BR)](https://github.com/Udinocraft/WebAtlas/blob/main/Updates/1.3/Dark%20Web%20Documentation/Relatorio_Dark_Web_v1.3_PT-BR_A4.pdf)
- [Dark Web Report v1.3 (EN-GB)](https://github.com/Udinocraft/WebAtlas/blob/main/Updates/1.3/Dark%20Web%20Documentation/Dark_Web_Report_v1.3_EN-GB_A4.pdf)

**Mapas:**
- [Mapa completo Surface + Dark Web](https://github.com/Udinocraft/WebAtlas/tree/main/Updates/1.3/Map/Complete%20Map)
- [Mapa específico da Dark Web](https://github.com/Udinocraft/WebAtlas/tree/main/Updates/1.3/Map/Dark%20Web%20Map)

A versão mantém a proposta documental do projeto e amplia a organização dos serviços da Dark Web por meio de categorias, relatórios e representação visual.

### 8.3 Objetivo do versionamento

O sistema de atualizações permite:

1. Preservar documentos de versões anteriores.
2. Comparar mapas e relatórios de diferentes períodos.
3. Registrar mudanças nas avaliações de risco.
4. Documentar novos serviços e categorias.
5. Manter um histórico organizado do desenvolvimento.
6. Consultar pesquisas anteriores sem substituir os materiais históricos.

## 9. Estrutura do repositório

O repositório está organizado para facilitar a navegação, manutenção e expansão do projeto.

```text
WebAtlas/
│
├── Dark Web/
│   ├── Bitcoin & Cryptocurrency/
│   ├── Digital Libraries/
│   ├── Forums & Communities/
│   ├── Illegal Markets/
│   ├── News & Journalism/
│   └── Other Services/
│
├── Surface Web/
│   ├── Banks/
│   ├── Betting/
│   ├── Communities/
│   ├── Development-Technology/
│   ├── Games/
│   ├── Government/
│   ├── Intelligence-Investigation/
│   ├── Knowledge/
│   ├── News/
│   ├── Operating-Systems/
│   ├── Social-Networks/
│   ├── Sports/
│   ├── Video-Plataforms/
│   └── Web-Portals/
│
├── Map/
│   ├── Digital-Map/
│   └── Physical-Map/
│
├── Reports/
│   ├── Dark Web Report/
│   └── Surface Web Report/
│
├── Updates/
│   ├── 1.0/
│   ├── 1.1/
│   ├── 1.2/
│   └── 1.3/
│
└── README.md
```

Cada categoria contém os registros e materiais correspondentes. A pasta `Updates/` preserva os arquivos históricos de cada versão.

## 10. Desenvolvimento do projeto

O WebAtlas é desenvolvido de maneira independente, por meio de pesquisa, organização manual, documentação, análise, reavaliação e mapeamento visual.

O processo exige atenção à qualidade das evidências, à organização dos arquivos e à segurança da pesquisa.

### Informações gerais

| Informação | Estado |
|---|---|
| Ambientes pesquisados | Surface Web e Dark Web |
| Categorias da Surface Web | 14 |
| Registros da Surface Web documentados na versão 1.2 | 81 |
| Categorias da Dark Web | 6 |
| Versão atual | 1.3 |
| Histórico de versões | 1.0, 1.1, 1.2 e 1.3 |
| Idiomas | PT-BR e EN-GB |
| Mapas | Físicos e digitais |
| Relatórios | Documentação individual e por versão |

Os números representam a estrutura documentada e podem mudar conforme o projeto evoluir.

## 11. Próximas atualizações

O WebAtlas é um projeto em desenvolvimento contínuo.

Possíveis etapas futuras incluem:

- Expansão da documentação da Surface Web.
- Expansão da documentação da Dark Web.
- Inclusão de novos serviços e categorias.
- Atualização dos relatórios individuais.
- Novas reavaliações dos níveis de risco.
- Aperfeiçoamento do sistema de classificação.
- Desenvolvimento do mapa digital integrado.
- Melhoria da organização e visualização das evidências.
- Aperfeiçoamento da documentação geográfica.
- Criação de ferramentas auxiliares para automatizar tarefas documentais.

As próximas versões serão organizadas seguindo o mesmo sistema de versionamento, preservando o histórico do projeto.

## 12. Ética e responsabilidade

O WebAtlas possui finalidade educacional e de pesquisa em cibersegurança.

O projeto não incentiva:

- A compra ou venda de produtos ilegais.
- A contratação de atividades criminosas.
- O roubo ou a divulgação de informações pessoais.
- A exploração de vulnerabilidades sem autorização.
- A distribuição de malware ou ferramentas maliciosas.
- A exposição de vítimas ou dados sensíveis.

A pesquisa prioriza a segurança, a privacidade, a responsabilidade e o respeito às leis aplicáveis.

## 13. Aviso legal

As informações documentadas no WebAtlas são disponibilizadas para fins educacionais e de pesquisa.

A presença de um serviço no projeto não representa aprovação, recomendação ou garantia de legitimidade.

As classificações são avaliações documentais baseadas nas evidências disponíveis durante a pesquisa e podem mudar conforme novas informações forem encontradas.

As informações geográficas representam uma classificação institucional ou de origem atribuída aos serviços, não uma localização confirmada de servidores ou infraestrutura.

O autor não incentiva nem assume responsabilidade por usos ilegais ou inadequados das informações disponibilizadas.

---

# 🇬🇧 English (UK)

## 1. About the Project

WebAtlas is an independent cybersecurity research, documentation and mapping project focused on the Surface Web and Dark Web.

The project aims to identify, organise, document and analyse digital services, their purposes, characteristics, categories, geographical associations and potential risks.

Through technical reports, visual maps, evidence documentation and risk assessments, WebAtlas provides an organised overview of different web environments.

The project follows a versioned update system, preserving previous research and documenting its development over time.

## 2. Research Organisation

The research is divided into two main environments:

- **Surface Web:** services accessible through conventional web browsing.
- **Dark Web:** services associated with specialised access networks, such as Tor.

Each documented service receives an individual identifier, following the `WEB-XXX` or `DARK-XXX` format.

### 2.1 Surface Web

Surface Web documentation is organised into 14 categories:

| Category | Description |
|---|---|
| Social Networks | Social networks and interaction platforms |
| News | News, journalism and information |
| Web Portals | Portals and digital services |
| Sports | Sports organisations and services |
| Betting | Betting platforms |
| Government | Government institutions and portals |
| Intelligence & Investigation | Intelligence and investigation institutions |
| Operating Systems | Operating systems and related projects |
| Communities | Online communities and forums |
| Development & Technology | Development, technology and security |
| Video Platforms | Video-sharing platforms |
| Knowledge | Knowledge, education and digital libraries |
| Games | Gaming platforms and services |
| Banks | Banking institutions and financial services |

The catalogue documented in version 1.2 contains 81 records across these categories. Individual service documentation is available in the [Surface Web directory](https://github.com/Udinocraft/WebAtlas/tree/main/Surface%20Web).

### 2.2 Geographical Classification

From version 1.2 onwards, Surface Web research includes a geographical dimension.

This classification identifies the countries associated with the institutional origins of documented services.

Its objectives include:

- Organising records by country.
- Identifying the geographical distribution of organisations.
- Providing additional institutional context.
- Supporting geographical visualisation in project maps.

**Important:** geographical classification does not necessarily represent the location of servers, data centres, users or technical infrastructure.

### 2.3 Dark Web

From version 1.3 onwards, Dark Web documentation has received a dedicated expansion, with improved category organisation and updated research materials.

The current categories are:

| Category | Description |
|---|---|
| Bitcoin & Cryptocurrency | Cryptocurrency-related services and content |
| Digital Libraries | Digital libraries and information repositories |
| Forums & Communities | Forums, communities and interaction platforms |
| Illegal Markets | Marketplaces associated with illegal activities |
| News & Journalism | News, journalism and information services |
| Other Services | Services that do not fit into the previous categories |

Records are organised in the [Dark Web directory](https://github.com/Udinocraft/WebAtlas/tree/main/Dark%20Web).

`.onion` addresses are intentionally omitted from the repository. The purpose is to document and analyse these environments, not to facilitate access to potentially dangerous services or illegal activities.

## 3. Risk Classification System

WebAtlas uses a colour-based classification system to represent the level of risk identified during research.

| Colour | Classification | Description |
|---|---|---|
| 🟢 Green | Low Risk | Identifiable legitimate purpose and apparently low risk during normal use |
| 🟡 Yellow | Moderate Risk | Requires caution due to uncertain reliability or potential threats |
| 🔴 Red | High Risk | Associated with criminal activity, fraud, malware or other serious risks |
| ⚪ Grey | Unknown | Insufficient evidence for a reliable assessment |

The classification considers the identified purpose of each service and the general risks associated with its use.

**This classification does not guarantee safety.** Even services considered low risk may contain vulnerabilities, fake pages, scams or malicious content.

### 3.1 Risk and Assessment Confidence

WebAtlas distinguishes between two concepts:

- **Risk:** represents the level of exposure or danger identified.
- **Confidence:** represents the quality and quantity of evidence supporting the assessment.

An assessment may indicate high risk with low confidence when concerning indicators exist but reliable evidence remains limited.

### 3.2 Risk-Level Reassessment

Classifications are not considered permanent.

New evidence may justify reviewing a previous assessment. Reassessments may consider:

- Identified changes in a service's operation or purpose.
- Newly available evidence.
- Changes in information reliability.
- Changes in access and exposure conditions.
- Corrections to previous assessments.

Changes are documented in dedicated reports, allowing assessments to be tracked across different versions.

A classification change does not necessarily mean that the service itself has changed. It may also reflect changes in the quality or quantity of available evidence.

### 3.3 Unknown or Unavailable Services

An unavailable service is not automatically considered dangerous.

When there is insufficient evidence for an assessment, documentation may include:

- Screenshots of errors or unavailability.
- Date and time of verification attempts.
- Address origin.
- Browser error messages.
- Research limitations.
- Reasons for an unknown classification.

## 4. Documentation Methods

Documentation methods depend on the risk classification and the safety conditions of the research process.

**Low-risk services:**
- Screenshots.
- Individual documentation.
- HTML files, when safely obtained.

**Moderate-risk services:**
- Screenshots, where appropriate.
- Individual reports.
- HTML files only when obtaining and analysing them is considered safe.

**High-risk services:**
- Reports based on external sources.
- Public references and supporting evidence.
- Analysis of the service's purpose and identified risks.

High-risk services are not directly accessed for documentation purposes.

**Unknown or unavailable services:**
- Error records, where available.
- Address-origin information.
- Verification reports.
- Documented research limitations.

## 5. Redaction and Information Protection Policy

WebAtlas applies a redaction policy to prevent unnecessary disclosure of sensitive information or details that could facilitate illegal activities.

Information that may be redacted includes:

- Explicit imagery of illegal products.
- Prices and per-unit purchasing information.
- Negotiation and payment details.
- Faces and personal information in identity documents.
- Seller and individual identifiers.
- Information that could facilitate criminal activity.
- Victim data and exposed personal information.

Information required to understand a service's purpose and structure may be retained, provided that it does not expose victims or facilitate illegal activities.

## 6. Tools Used

Tools used during the project's development are organised into three groups.

**Browsers:**
- Google Chrome.
- Tor Browser.

**Privacy and networking:**
- Mullvad VPN.

**Research and assistance:**
- ChatGPT.
- Claude.
- Google Gemini.
- Grok.

These tools support research, organisation, documentation and information analysis.

The use of Tor or VPN services does not guarantee complete anonymity or security.

## 7. Mapping and Visualisation

Mapping is one of the central elements of WebAtlas.

The project uses physical and digital maps to represent identified services, their categories, associated countries and documented relationships.

The mapping process includes:

1. Researching and identifying services.
2. Organising records into categories.
3. Creating physical maps.
4. Digitising and organising maps.
5. Developing the Surface Web map.
6. Developing the Dark Web map.
7. Integrating both environments into a complete map.
8. Reviewing and updating maps as new information is documented.

Relationships between services are only represented when supported by evidence. A simple mention or reference does not prove ownership or a technical connection.

### 7.1 Project Maps

Physical and digital maps are available in the repository:

- [Digital Maps](https://github.com/Udinocraft/WebAtlas/tree/main/Map/Digital-Map)
- [Physical Maps](https://github.com/Udinocraft/WebAtlas/tree/main/Map/Physical-Map)

### 7.2 Version 1.3 Maps

Version 1.3 provides updated maps in Brazilian Portuguese and British English.

**Complete Map:**
- [Complete Surface Web + Dark Web Map (PT-BR)](https://github.com/Udinocraft/WebAtlas/blob/main/Updates/1.3/Map/Complete%20Map/Mapa_Completo_Surface_Dark_v1.3_PT-BR_A4.pdf)
- [Complete Web Map (EN-GB)](https://github.com/Udinocraft/WebAtlas/blob/main/Updates/1.3/Map/Complete%20Map/Complete_Web_Map_Surface_Dark_v1.3_EN-GB_A4.pdf)

**Dark Web Map:**
- [Dark Web Map (PT-BR)](https://github.com/Udinocraft/WebAtlas/blob/main/Updates/1.3/Map/Dark%20Web%20Map/Mapa_Dark_Web_v1.3_PT-BR_A4.pdf)
- [Dark Web Map (EN-GB)](https://github.com/Udinocraft/WebAtlas/blob/main/Updates/1.3/Map/Dark%20Web%20Map/Dark_Web_Map_v1.3_EN-GB_A4.pdf)

## 8. Versioned Update System

WebAtlas includes a versioning system to preserve research history and organise the project's development.

Each update has its own directory inside `Updates/`, containing the materials associated with that version.

### 8.1 Version History

| Version | Main Changes |
|---|---|
| [1.0](https://github.com/Udinocraft/WebAtlas/tree/main/Updates/1.0) | First organised collection of maps and reports |
| [1.1](https://github.com/Udinocraft/WebAtlas/tree/main/Updates/1.1) | Updated maps, reports and Dark Web reassessments |
| [1.2](https://github.com/Udinocraft/WebAtlas/tree/main/Updates/1.2) | Surface Web expansion, geographical classification and new maps |
| [1.3](https://github.com/Udinocraft/WebAtlas/tree/main/Updates/1.3) | Expanded Dark Web documentation and updated complete maps |

### 8.2 Version 1.3: Dark Web

Version 1.3 primarily focuses on Dark Web documentation.

Its materials are organised into two areas:

**Documentation:**
- [Dark Web Report v1.3 (PT-BR)](https://github.com/Udinocraft/WebAtlas/blob/main/Updates/1.3/Dark%20Web%20Documentation/Relatorio_Dark_Web_v1.3_PT-BR_A4.pdf)
- [Dark Web Report v1.3 (EN-GB)](https://github.com/Udinocraft/WebAtlas/blob/main/Updates/1.3/Dark%20Web%20Documentation/Dark_Web_Report_v1.3_EN-GB_A4.pdf)

**Maps:**
- [Complete Surface + Dark Web Map](https://github.com/Udinocraft/WebAtlas/tree/main/Updates/1.3/Map/Complete%20Map)
- [Dedicated Dark Web Map](https://github.com/Udinocraft/WebAtlas/tree/main/Updates/1.3/Map/Dark%20Web%20Map)

This version maintains the project's documentary purpose while expanding the organisation of Dark Web services through categories, reports and visual representation.

### 8.3 Purpose of Version Control

The update system allows WebAtlas to:

1. Preserve documents from previous versions.
2. Compare maps and reports from different periods.
3. Record changes in risk assessments.
4. Document new services and categories.
5. Maintain an organised development history.
6. Consult previous research without replacing historical materials.

## 9. Repository Structure

The repository is organised to support navigation, maintenance and future expansion.

```text
WebAtlas/
│
├── Dark Web/
│   ├── Bitcoin & Cryptocurrency/
│   ├── Digital Libraries/
│   ├── Forums & Communities/
│   ├── Illegal Markets/
│   ├── News & Journalism/
│   └── Other Services/
│
├── Surface Web/
│   ├── Banks/
│   ├── Betting/
│   ├── Communities/
│   ├── Development-Technology/
│   ├── Games/
│   ├── Government/
│   ├── Intelligence-Investigation/
│   ├── Knowledge/
│   ├── News/
│   ├── Operating-Systems/
│   ├── Social-Networks/
│   ├── Sports/
│   ├── Video-Plataforms/
│   └── Web-Portals/
│
├── Map/
│   ├── Digital-Map/
│   └── Physical-Map/
│
├── Reports/
│   ├── Dark Web Report/
│   └── Surface Web Report/
│
├── Updates/
│   ├── 1.0/
│   ├── 1.1/
│   ├── 1.2/
│   └── 1.3/
│
└── README.md
```

Each category contains its corresponding records and materials. The `Updates/` directory preserves historical files for each version.

## 10. Project Development

WebAtlas is independently developed through research, manual organisation, documentation, analysis, reassessment and visual mapping.

The process requires attention to evidence quality, file organisation and research safety.

### General Information

| Information | Status |
|---|---|
| Research environments | Surface Web and Dark Web |
| Surface Web categories | 14 |
| Surface Web records documented in version 1.2 | 81 |
| Dark Web categories | 6 |
| Current version | 1.3 |
| Version history | 1.0, 1.1, 1.2 and 1.3 |
| Languages | PT-BR and EN-GB |
| Maps | Physical and digital |
| Reports | Individual and version-based documentation |

These figures reflect the documented project structure and may change as the project develops.

## 11. Future Updates

WebAtlas is an ongoing project.

Potential future developments include:

- Expanding Surface Web documentation.
- Expanding Dark Web documentation.
- Adding new services and categories.
- Updating individual reports.
- Conducting further risk-level reassessments.
- Improving the classification system.
- Developing an integrated digital map.
- Improving evidence organisation and visualisation.
- Improving geographical documentation.
- Creating supporting tools to automate documentation tasks.

Future versions will follow the same versioning system, preserving the project's historical records.

## 12. Ethics and Responsibility

WebAtlas is intended for educational and cybersecurity research purposes.

The project does not encourage:

- The purchase or sale of illegal products.
- The hiring of criminal services.
- The theft or disclosure of personal information.
- Unauthorised vulnerability exploitation.
- The distribution of malware or malicious tools.
- The exposure of victims or sensitive data.

Research prioritises safety, privacy, responsibility and compliance with applicable laws.

## 13. Legal Disclaimer

The information documented in WebAtlas is provided for educational and research purposes.

The presence of a service in the project does not represent endorsement, recommendation or a guarantee of legitimacy.

Classifications are documentary assessments based on the evidence available during research and may change as new information becomes available.

Geographical information represents an institutional or origin-based classification assigned to services, not a confirmed location of servers or infrastructure.

The author does not encourage or assume responsibility for illegal or inappropriate uses of the information provided.

---

**Project:** WebAtlas  
**Repository:** [github.com/Udinocraft/WebAtlas](https://github.com/Udinocraft/WebAtlas)  
**Author:** Udinocraft  
**Languages:** Brazilian Portuguese and British English  
**Purpose:** Cybersecurity Research, Documentation and Mapping  
**Current Version:** 1.3
