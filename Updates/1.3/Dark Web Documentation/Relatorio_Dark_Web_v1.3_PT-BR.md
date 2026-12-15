[🌐 WebAtlas](../../../README.md) › [Updates](../..) › [1.3](..) › [Dark Web Documentation](.)

# Relatório da Dark Web

_Versão 1.3 · Como foi feito, níveis de risco e classificação de 43 sites em 6 categorias_

| Campo | Valor |
|---|---|
| Tipo de documento | Relatório consolidado · Versão 1.3 · Português · 10 de dezembro de 2026 |
| Também disponível em | 🇬🇧 [English](Dark_Web_Report_v1.3_EN-GB.md) |
| Formato | Markdown (convertido do PDF A4 original) |

---

## 1. Introdução e aviso importante

A dark web é a parte da internet acessível apenas por software específico, como o Tor Browser, com endereços terminados em .onion. Não é o mesmo que a deep web, que reúne tudo o que não é indexado por buscadores, como e-mails e bancos online. Este relatório consolida a exploração da dark web feita no repositório WebAtlas: como o trabalho foi conduzido, quais são as categorias de risco, e como 43 sites, em 6 categorias, foram classificados.

**Aviso importante:** os sites de nível vermelho não devem ser acessados, e nenhum deles foi acessado para este trabalho. Este relatório é informativo e não traz endereços .onion. Nenhum site é totalmente isento de risco, e as classificações refletem as informações disponíveis na data do relatório.

## 2. Resumo

Foram classificados 43 sites em 6 categorias. A distribuição por nível de risco é a seguinte:

|Nível|Sites|Parte do total|
|---|---|---|
|**VERDE**|11|26%|
|**AMARELO**|10|23%|
|**VERMELHO**|17|40%|
|**DESCONHECIDO**|3|7%|
|**EM ANÁLISE**|1|2%|
|**SEM CLASSIF.**|1|2%|
|**Total**|**43**|100%|

- Os **17 sites vermelhos** (40%) estão em Mercados Ilícitos (15), Fóruns (1) e Outros Serviços (1); mais 1 mercado, o TorzonMarket, está em análise e é tratado como vermelho.
- **11 sites verdes** (26%), em quatro categorias, sobretudo em Outros Serviços.
- **10 sites amarelos** (23%), em fóruns, notícias, criptomoedas e IA.
- **3 sites de risco desconhecido** (7%), em fóruns e criptomoedas, e **1 sem classificação** (AirVPN).

### Versão e reavaliação

|Versão|Data|Alteração|
|---|---|---|
|1.0|2 de novembro de 2026|Classificação inicial de 30 sites: 11 vermelhos, 8 amarelos, 7 verdes e 4 desconhecidos.|
|1.1|6 de novembro de 2026|Reavaliação nº 1: Bipharma passou de desconhecido para vermelho. Resultado: 12 vermelhos, 8 amarelos, 7 verdes e 3 desconhecidos.|
|1.2|—|Preparação da pasta do repositório (sem relatório consolidado próprio).|
|1.3|10 de dezembro de 2026|Inclusão de 13 sites (DARK-031 a DARK-043), totalizando 43; TorzonMarket em análise; AirVPN sem classificação; numeração e ordem das pastas atualizadas conforme o repositório.|

## 3. Como foi feito

1. **Estrutura do repositório:** organização em ramos de rede, categorias e uma pasta por site, com a numeração e a convenção de nomes do WebAtlas.
2. **Seleção dos sites:** escolha dos 43 sites da dark web, distribuídos em 6 categorias, em continuidade à seleção feita para a Surface Web.
3. **Ferramentas de acesso e proteção:** Tor Browser para acessar a rede Tor e, de forma complementar, o Mullvad VPN como camada de rede.
4. **Classificação de risco:** cada site recebeu um nível (verde, amarelo, vermelho ou desconhecido), definido pelo responsável do repositório com base nos critérios dos avisos de risco. Dois casos especiais: "em análise" (TorzonMarket) e "sem classificação" (AirVPN).
5. **Relatórios individuais:** os sites vermelhos e o TorzonMarket têm relatório próprio, elaborado sem acessar os sites, com informações obtidas por meios externos.
6. **Documentação:** avisos de risco, documentação das ferramentas, mapas e este relatório consolidado.

### Ferramentas e papéis

|Ferramenta|Papel neste trabalho|
|---|---|
|Tor Browser|Acesso à rede Tor e aos endereços .onion|
|Mullvad VPN|Camada de rede complementar, para privacidade e segurança da conexão|
|ChatGPT|Organização do repositório: estrutura, nomenclatura e categorias|
|Gemini|Escolha dos sites que compõem o repositório|
|Grok|Coordenação do projeto, para evitar falhas graves, especialmente na dark web|
|Claude|Elaboração das documentações e dos relatórios, incluindo este|

### Princípios adotados

- Sites citados somente pelo nome; o identificador da pasta aparece apenas em catálogos, tabelas e na seção de organização.
- Nenhum endereço .onion é registrado neste relatório; para os sites vermelhos, o endereço nunca é registrado.
- A classificação foi informada pelo responsável do repositório. Este relatório a registra e a organiza, sem reavaliação independente, e os sites não foram verificados por quem o redigiu.
- As descrições são curtas. As marcadas com † foram inferidas pelo nome do site e pela categoria e não foram confirmadas.

## 4. Categorias de risco e suas funções

Cada site recebe um nível. Mais do que uma nota, o nível funciona como uma regra de conduta: define se o site pode ser acessado, com que cuidados e com que frequência deve ser reavaliado.

|Nível|Significado|Função no repositório|Reavaliação|
|---|---|---|---|
|**VERDE**|Baixo risco. Indica que o site é seguro para acesso e exploração|Acesso permitido com Tor Browser atualizado, nível de segurança "Mais seguro", sem login pessoal|A cada 30 dias|
|**AMARELO**|Risco moderado. Indica que o site é seguro, porém não 100%|Cautela redobrada: nível "O mais seguro", sem downloads nem dados pessoais, ambiente isolado se possível|A cada 15 dias|
|**VERMELHO**|Risco extremo. Bloqueia o acesso a sites extremamente perigosos|NÃO acessar; endereço nunca registrado; relatório individual|Mantido até evidência clara em contrário|
|**DESCONHECIDO**|Não determinado. Sinaliza falta de avaliação (fora do ar ou sem informações concretas)|"Sem informação, sem acesso"; reunir dados pela Surface Web|A cada 30 dias; inativo após 90 dias (sugestão)|

**Observação:** o nível desconhecido não é intermediário entre verde e vermelho: indica falta de avaliação e não significa que o site seja seguro. **Em análise** (TorzonMarket) é um estado provisório entre amarelo e vermelho, e a conduta é a do vermelho. **Sem classificação** (AirVPN) indica que ainda não há aviso de risco; aplica-se o mesmo cuidado do desconhecido. Vale a regra: rebaixar é rápido, elevar é lento.

## 5. Mapa de risco

O mapa mostra todos os sites por categoria, coloridos pelo nível de risco.

![Figura](assets/Relatorio_Dark_Web_v1.3_PT-BR-fig1.png)

_Verde: baixo risco. Amarelo: risco moderado. Vermelho: risco extremo, não acessar. Laranja/dividido: em análise. Cinza: desconhecido ou sem classificação._

## 6. Identificadores e estrutura de pastas

Assim como na Surface Web, em que cada site tem um identificador no padrão WEB-NNN, cada site da dark web recebe um identificador no repositório, no padrão DARK-NNN-Nome-do-Site: o prefixo DARK, um número de três dígitos e o nome do site.

- Numeração única e global, de 001 a 043, sem reiniciar em cada categoria.
- Cada site fica na pasta da sua categoria; por isso os números de uma categoria não são necessariamente contínuos (os sites 038 a 043 foram acrescentados depois).
- Em textos e relatórios, cada site é citado apenas pelo nome. O identificador serve para organizar as pastas, e esta seção é o lugar onde ele é listado.

### Pastas de categoria e faixas de identificadores

|Pasta de categoria|Identificadores|Sites|
|---|---|---|
|Illegal-Markets|DARK-006 a 017, DARK-038 a 041|16|
|Digital-Libraries|DARK-018 a 019|2|
|Forums-Communities|DARK-025 a 030, DARK-042|7|
|News-Journalism|DARK-020|1|
|Bitcoin-Cryptocurrency|DARK-001 a 005, DARK-035|6|
|Other-Services|DARK-021 a 024, DARK-031 a 034, DARK-036 a 037, DARK-043|11|
|**Total**|DARK-001 a 043|43|

### Identificadores de todos os sites

|Identificador da pasta|Nível|Identificador da pasta|Nível|
|---|---|---|---|
|DARK-001-Dark-Mixer|**AMARELO**|DARK-023-Onion-Share|**VERDE**|
|DARK-002-EasyCoin|**AMARELO**|DARK-024-Cryptostorm|**VERDE**|
|DARK-003-MixaBit|**AMARELO**|DARK-025-Shadow-Wiki|**AMARELO**|
|DARK-004-OnionWallet|**DESCONHECIDO**|DARK-026-Cebulka|**AMARELO**|
|DARK-005-VirginBitcoins|**DESCONHECIDO**|DARK-027-Breaking-Bad|**AMARELO**|
|DARK-006-DCdutchconnectionUK|**VERMELHO**|DARK-028-Tenebris|**AMARELO**|
|DARK-007-DrChronic|**VERMELHO**|DARK-029-PsychonautWiki|**VERDE**|
|DARK-008-TomAndJerry|**VERMELHO**|DARK-030-OnionForum|**DESCONHECIDO**|
|DARK-009-420Prime|**VERMELHO**|DARK-031-Dig-AI|**AMARELO**|
|DARK-010-Bipharma|**VERMELHO**|DARK-032-Whonix|**VERDE**|
|DARK-011-Dark-Web-Hackers|**VERMELHO**|DARK-033-QubeOS|**VERDE**|
|DARK-012-AccMarket|**VERMELHO**|DARK-034-Tor-Project|**VERDE**|
|DARK-013-DarkMining|**VERMELHO**|DARK-035-Infinity|**AMARELO**|
|DARK-014-USAcitizenship|**VERMELHO**|DARK-036-Mullvad-VPN|**VERDE**|
|DARK-015-USFakeID|**VERMELHO**|DARK-037-AirVPN|**SEM CLASSIF.**|
|DARK-016-UKpassports|**VERMELHO**|DARK-038-Torzon-Market|**EM ANÁLISE**|
|DARK-017-Guns-and-Ammo -Store|**VERMELHO**|DARK-039-Deep-Market|**VERMELHO**|
|DARK-018-Imperial-Library|**VERDE**|DARK-040-BriansClub|**VERMELHO**|
|DARK-019-Comic-Book-Library|**VERDE**|DARK-041-MediMart-Drugstore|**VERMELHO**|
|DARK-020-Dark-Net-News|**AMARELO**|DARK-042-Darknet-Army-Forum|**VERMELHO**|
|DARK-021-Bible4u|**VERDE**|DARK-043-DarkSearch|**VERMELHO**|
|DARK-022-CIA|**VERDE**|||

## 7. Categorias de sites

_† Descrição inferida pelo nome do site e pela categoria; não confirmada._

### 7.1 Illegal Markets (Mercados Ilícitos) · 16 sites

**Função:** plataformas de compra e venda de produtos e serviços ilegais, como drogas, armas, documentos falsos, contas e cartões roubados e serviços criminosos.

|Site|Nível|Descrição|Ação|
|---|---|---|---|
|DCdutchconnectionUK|**VERMELHO**|Tráfico de drogas entre o Reino Unido e a Holanda|NÃO ACESSAR · relatório individual|
|DrChronic|**VERMELHO**|Venda de maconha|NÃO ACESSAR · relatório individual|
|TomAndJerry|**VERMELHO**|Venda de cocaína|NÃO ACESSAR · relatório individual|
|420Prime|**VERMELHO**|Venda de cannabis|NÃO ACESSAR · relatório individual|
|Bipharma|**VERMELHO**|A maior farmácia de drogas da Europa|NÃO ACESSAR · relatório individual|
|Dark Web Hackers|**VERMELHO**|Contratação de hackers criminosos|NÃO ACESSAR · relatório individual|
|AccMarket|**VERMELHO**|Venda de contas premium PayPal, eBay e bancárias|NÃO ACESSAR · relatório individual|
|DarkMining|**VERMELHO**|Mineração de bitcoin com eletricidade roubada|NÃO ACESSAR · relatório individual|
|USAcitizenship|**VERMELHO**|Oferta de cidadania americana|NÃO ACESSAR · relatório individual|
|USFakeID|**VERMELHO**|Loja de documentos de identidade falsos dos EUA|NÃO ACESSAR · relatório individual|
|UKpassports|**VERMELHO**|Passaporte britânico falso|NÃO ACESSAR · relatório individual|
|Guns and Ammo Store|**VERMELHO**|Venda de armas|NÃO ACESSAR · relatório individual|
|Torzon Market|**EM ANÁLISE**|Mercado ilícito, em análise: conduta de nível vermelho|NÃO ACESSAR · em análise, tratar como vermelho|
|Deep Market|**VERMELHO**|Mercado ilícito (site desativado)|NÃO ACESSAR · relatório individual|
|BriansClub|**VERMELHO**|Mercado ilícito de cartões †|NÃO ACESSAR · relatório individual|
|MediMart Drugstore|**VERMELHO**|Farmácia ilícita de medicamentos †|NÃO ACESSAR · relatório individual|

- Dos 16 sites, 15 são vermelhos e 1 (TorzonMarket) está em análise, com conduta de nível vermelho: deve ser tratado como vermelho. O risco extremo decorre da natureza ilegal do que oferecem, dos golpes e das armadilhas comuns nesse ambiente e da responsabilização criminal.
- Nenhum foi acessado. Cada um tem relatório individual, com a descrição, a imagem ilustrativa, os motivos do nível e orientações de prevenção. O Deep Market foi descrito como desativado.
- Nenhuma ferramenta, incluindo Tor Browser e VPN, torna o acesso seguro ou legal.

### 7.2 Digital Libraries (Bibliotecas Digitais) · 2 sites

**Função:** acervos digitais de livros e quadrinhos, disponíveis para leitura e download.

|Site|Nível|Descrição|Ação|
|---|---|---|---|
|Imperial Library|**VERDE**|Biblioteca digital de livros †|Acesso permitido, com boas práticas|
|Comic Book Library|**VERDE**|Biblioteca digital de quadrinhos †|Acesso permitido, com boas práticas|

- Os dois sites são verdes: considerados seguros para acesso e exploração do ponto de vista técnico.
- Atenção: obras podem estar protegidas por direitos autorais, e baixá-las pode ser ilegal conforme a lei do local. Conheça a legislação local.
- Se for baixar algum arquivo, confira a origem e abra-o fora do Tor, com antivírus atualizado.

### 7.3 Forums & Communities (Fóruns e Comunidades) · 7 sites

**Função:** espaços de discussão e de conhecimento coletivo, com conteúdo criado pelos próprios usuários.

|Site|Nível|Descrição|Ação|
|---|---|---|---|
|Shadow Wiki|**AMARELO**|Wiki e comunidade †|Cautela redobrada, sem downloads|
|Cebulka|**AMARELO**|Maior comunidade polonesa da rede Tor|Cautela redobrada, sem downloads|
|Breaking Bad|**AMARELO**|Maior comunidade de química|Cautela redobrada, sem downloads|
|Tenebris|**AMARELO**|O "Reddit da dark web"|Cautela redobrada, sem downloads|
|PsychonautWiki|**VERDE**|Wiki na rede Tor|Acesso permitido, com boas práticas|
|OnionForum|**DESCONHECIDO**|Fórum †|Sem informação, sem acesso|
|Darknet Army Forum|**VERMELHO**|Fórum de hacking e clonagem de cartões|NÃO ACESSAR · relatório individual|

- 4 amarelos (Shadow Wiki, Cebulka, Breaking Bad e Tenebris): o conteúdo gerado por usuários e a moderação variável impedem a classificação verde.
- Darknet Army Forum é vermelho: fórum de hacking e clonagem de cartões, com dados vazados e "vendedores verificados". Não deve ser acessado.
- PsychonautWiki é verde, e OnionForum tem risco desconhecido: vale a regra "sem informação, sem acesso".
- Comunidades de química, como Breaking Bad, podem tratar de substâncias controladas: não siga nem compartilhe instruções para atividades ilegais.

### 7.4 News & Journalism (Notícias e Jornalismo) · 1 site

**Função:** informação e cobertura de assuntos relacionados à dark web.

|Site|Nível|Descrição|Ação|
|---|---|---|---|
|Dark Net News|**AMARELO**|Notícias sobre a dark web|Cautela redobrada, sem|
||||downloads|

- Dark Net News é amarelo: notícias da dark web podem trazer links para sites de risco maior, e o conteúdo deve ser conferido em outras fontes.

### 7.5 Bitcoin & Cryptocurrency (Bitcoin e Criptomoedas) · 6 sites

**Função:** serviços financeiros com criptomoedas, como carteiras, câmbio e serviços de mistura (mixers).

|Site|Nível|Descrição|Ação|
|---|---|---|---|
|Dark Mixer|**AMARELO**|Serviço de mistura (mixer) de bitcoin †|Cautela redobrada, sem downloads|
|EasyCoin|**AMARELO**|Serviço de bitcoin †|Cautela redobrada, sem downloads|
|MixaBit|**AMARELO**|Serviço de mistura (mixer) de bitcoin †|Cautela redobrada, sem downloads|
|OnionWallet|**DESCONHECIDO**|Carteira de criptomoedas †|Sem informação, sem acesso|
|VirginBitcoins|**DESCONHECIDO**|Serviço de bitcoin †|Sem informação, sem acesso|
|Infinity|**AMARELO**|Serviço de bitcoin †|Cautela redobrada, sem downloads|

- 4 amarelos (Dark Mixer, EasyCoin, MixaBit e Infinity) e 2 desconhecidos (OnionWallet e VirginBitcoins). Para os desconhecidos, vale a regra "sem informação, sem acesso".
- É a categoria em que o risco é mais financeiro: serviços que recebem fundos podem ser golpes, e transações em criptomoedas são irreversíveis.
- Serviços de mistura podem ser regulados ou proibidos em algumas jurisdições e podem levantar suspeita de lavagem de dinheiro. Mesmo no amarelo, exigem atenção jurídica.

### 7.6 Other Services (Outros Serviços) · 11 sites

**Função:** serviços diversos, de caráter institucional, religioso, de privacidade, de sistemas operacionais, de inteligência artificial, de buscas e de compartilhamento de arquivos.

|Site|Nível|Descrição|Ação|
|---|---|---|---|
|Bible4u|**VERDE**|Site bíblico|Acesso permitido, com boas práticas|
|CIA|**VERDE**|Site oficial da CIA na rede Tor|Acesso permitido, com boas práticas|
|Onion Share|**VERDE**|Compartilhamento de arquivos pela rede Tor †|Acesso permitido, com boas práticas|
|Cryptostorm|**VERDE**|Serviço de privacidade (VPN) †|Acesso permitido, com boas práticas|
|Dig-AI|**AMARELO**|Serviço de inteligência artificial †|Cautela redobrada, sem downloads|
|Whonix|**VERDE**|Sistema operacional de privacidade com Tor †|Acesso permitido, com boas práticas|
|QubeOS|**VERDE**|Sistema operacional focado em segurança †|Acesso permitido, com boas práticas|
|Tor Project|**VERDE**|Site do Projeto Tor †|Acesso permitido, com boas práticas|
|Mullvad VPN|**VERDE**|Serviço de VPN †|Acesso permitido, com boas práticas|
|AirVPN|**SEM CLASSIF.**|Serviço de VPN † (sem classificação de risco)|Sem classificação: sem acesso até ser avaliado|
|DarkSearch|**VERMELHO**|Buscador da darknet com IA (DarkBERT)|NÃO ACESSAR · relatório individual|

- 8 verdes (Bible4u, CIA, Onion Share, Cryptostorm, Whonix, QubeOS, Tor Project e Mullvad VPN), 1 amarelo (Dig-AI), 1 vermelho (DarkSearch) e 1 sem classificação (AirVPN).
- DarkSearch é vermelho porque um buscador de ponta da darknet pode levar mais facilmente aos piores lugares da dark web. O site não vende necessariamente algo ilegal; o risco está em facilitar o acesso. Não deve ser acessado nem usado para procurar sites.
- AirVPN ainda não tem aviso de risco na pasta: até ser avaliado, não deve ser tratado como verde.
- Confirme sempre o endereço .onion em fonte oficial, especialmente para instituições como a CIA, alvo comum de imitações.

## 8. Análise geral

|Categoria|Verde|Amarelo|Vermelho|Em análise|Desconh.|S/ class.|Total|
|---|---|---|---|---|---|---|---|
|Illegal Markets|0|0|15|0|1|0|16|
|Digital Libraries|2|0|0|0|0|0|2|
|Forums & Communities|1|4|1|1|0|0|7|
|News & Journalism|0|1|0|0|0|0|1|
|Bitcoin & Cryptocurrency|0|4|0|2|0|0|6|
|Other Services|8|1|1|0|0|1|11|
|**Total**|**11**|**10**|**17**|**3**|**1**|**1**|**43**|

- O risco extremo se concentra em Mercados Ilícitos (15 vermelhos mais o TorzonMarket em análise), com um vermelho em Fóruns (Darknet Army Forum) e um em Outros Serviços (DarkSearch).
- Categorias com conteúdo gerado por usuários (fóruns e notícias) ficam majoritariamente em amarelo.
- Serviços institucionais, de privacidade e de sistemas ficam em verde.
- A categoria de criptomoedas reúne amarelos e desconhecidos e é a de maior risco financeiro entre as não ilícitas.
- Os 3 sites desconhecidos e o site sem classificação dependem de mais informação para serem reclassificados.

### Recomendações

- Reavaliar os sites verdes e desconhecidos a cada 30 dias e os amarelos a cada 15 dias, como sugerido nos avisos de risco.
- Definir o nível do AirVPN e concluir a análise do TorzonMarket (amarelo ou vermelho).
- Reunir informações sobre OnionForum, OnionWallet e VirginBitcoins pela Surface Web, sem acessá-los, para reclassificá-los.
- Registrar a evidência que motivou a reclassificação do Bipharma para vermelho.
- Manter os sites vermelhos sem acesso e sem registro de endereço.
- Complementar as descrições marcadas com †, com base em fontes confiáveis.

## 9. Limitações

- A classificação vale para a data do relatório e pode mudar: sites caem, mudam de dono e de comportamento.
- As informações foram fornecidas pelo responsável do repositório e não foram verificadas de forma independente.
- As descrições curtas, em especial as marcadas com †, não substituem uma avaliação detalhada.
- Este documento não lista endereços, não recomenda o acesso a sites e não substitui orientação jurídica.

## 10. Documentos relacionados

- Documentação do Tor Browser e do Mullvad VPN.
- Documentações do ChatGPT, do Gemini, do Claude e do Grok.
- Avisos de risco: verde, amarelo, vermelho e desconhecido.
- Relatórios individuais dos sites vermelhos e do TorzonMarket.
- Documentação das reavaliações de níveis da dark web.
- Mapa da Dark Web v1.3 e Mapa completo da Web v1.3.

O uso do Tor é legal na maioria dos países, mas cada pessoa deve conhecer e cumprir a lei do local onde está. Atividades ilegais continuam sendo ilegais na rede Tor.

---

<sub>Parte do projeto <a href="../../../README.md">WebAtlas</a> · Uso exclusivamente educacional e de pesquisa em cibersegurança · Nenhum endereço .onion é registrado.</sub>
