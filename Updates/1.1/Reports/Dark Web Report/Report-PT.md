[🌐 WebAtlas](../../../../README.md) › [Updates](../../..) › [1.1](../..) › [Reports](..) › [Dark Web Report](.)

# Relatório da Dark Web

_Versão 1.1 · Como foi feito, níveis de risco e classificação de 30 sites em 6 categorias_

| Campo | Valor |
|---|---|
| Tipo de documento | Relatório consolidado · Versão 1.1 · Português · 6 de novembro de 2026 |
| Também disponível em | 🇬🇧 [English](Report-ENG.md) |
| Formato | Markdown (convertido do PDF A4 original) |

---

## 1. Introdução e aviso importante

A dark web é a parte da internet acessível apenas por software específico, como o Tor Browser, com endereços terminados em .onion. Não é o mesmo que a deep web, que reúne tudo o que não é indexado por buscadores, como e-mails e bancos online. Este relatório consolida a exploração da dark web feita no repositório WebAtlas: como o trabalho foi conduzido, quais são as categorias de risco, e como 30 sites, em 6 categorias, foram classificados.

**Aviso importante:** os sites de **nível vermelho não devem ser acessados**, e nenhum deles foi acessado para este trabalho. Este relatório é informativo e não traz endereços .onion. Nenhum site é totalmente isento de risco, e as classificações refletem as informações disponíveis na data do relatório.

## 2. Resumo

Foram classificados **30 sites** em **6 categorias**. A distribuição por nível de risco é a seguinte:

**Total: 30 sites**

![Figura](assets/Report-PT-fig1.png)

- **12 sites vermelhos (40%)**, todos na categoria Illegal Markets, cada um com relatório individual.
- **7 sites verdes (23%)**, em quatro categorias.
- **8 sites amarelos (27%)**, em fóruns, notícias e criptomoedas.
- **3 sites de risco desconhecido (10%)**, em fóruns e criptomoedas.

### Versão e reavaliação

|Versão|Data|Alteração|
|---|---|---|
|1.0|2 de novembro de 2026|Classificação inicial dos 30 sites: 11 vermelhos, 8 amarelos, 7 verdes e 4 desconhecidos.|
|1.1|6 de novembro de 2026|Reavaliação nº 1: **Bipharma passou de desconhecido para vermelho**. Os demais 29 sites foram mantidos. Resultado: 12 vermelhos, 8 amarelos, 7 verdes e 3 desconhecidos.|

## 3. Como foi feito

1. **Estrutura do repositório**: organização em ramos de rede, categorias e uma pasta por site, com a numeração e a convenção de nomes do WebAtlas.
2. **Seleção dos sites**: escolha dos 30 sites da dark web, distribuídos em 6 categorias, em continuidade à seleção feita para a Surface Web.
3. **Ferramentas de acesso e proteção**: Tor Browser para acessar a rede Tor e, de forma complementar, o Mullvad VPN como camada de rede.
4. **Classificação de risco**: cada site recebeu um dos quatro níveis (verde, amarelo, vermelho ou desconhecido), definidos pelo responsável do repositório com base nos critérios dos avisos de risco.
5. **Relatórios individuais**: os 12 sites vermelhos têm relatório próprio, elaborado **sem acessar os sites**, com informações obtidas por meios externos. O 12º, Bipharma, foi reclassificado de desconhecido para vermelho na reavaliação da versão 1.1.
6. **Documentação**: avisos de risco, documentação das ferramentas e este relatório consolidado.

### Ferramentas e papéis

|Ferramenta|Papel neste trabalho|
|---|---|
|Tor Browser|Acesso à rede Tor e aos endereços .onion|
|Mullvad VPN|Camada de rede complementar, para privacidade e segurança da conexão|
|ChatGPT|Organização do repositório: estrutura, nomenclatura e categorias|
|Gemini|Escolha dos sites que compõem o repositório|
|Claude|Elaboração das documentações e dos relatórios, incluindo este|

### Princípios adotados

- Sites citados **somente pelo nome**, sem identificador de pasta.
- **Nenhum endereço .onion** é registrado neste relatório; para os sites vermelhos, o endereço nunca é registrado.
- A classificação foi **informada pelo responsável do repositório**. Este relatório a registra e a organiza, sem reavaliação independente, e os sites não foram verificados por quem o redigiu.
- As descrições são curtas. As marcadas com † foram **inferidas pelo nome do site e pela categoria** e não foram confirmadas.

## 4. Categorias de risco e suas funções

Cada site recebe um de quatro níveis. Mais do que uma nota, o nível funciona como uma **regra de conduta**: define se o site pode ser acessado, com que cuidados e com que frequência deve ser reavaliado.

|Nível|Significado|Função no repositório|Reavaliação|
|---|---|---|---|
|**VERDE**|**Baixo risco.**Indicar que o site é seguro para acesso e exploração|Acesso permitido com Tor Browser atualizado, nível de segurança "Mais seguro", sem login pessoal|A cada 30 dias|
|**AMARELO**|**Risco moderado.**Indicar que o site é seguro, porém não 100%|Cautela redobrada: nível "O mais seguro", sem downloads nem dados pessoais, ambiente isolado se possível|A cada 15 dias|
|**VERMELHO**|**Risco extremo.**Bloquear o acesso a sites extremamente perigosos|NÃO acessar; endereço nunca registrado; relatório individual|Mantido até evidência clara em contrário|
|**DESCONHECIDO**|**Não determinado.** Sinalizar falta de avaliação (fora do ar ou sem informações concretas)|"Sem informação, sem acesso"; reunir dados pela Surface Web|A cada 30 dias; inativo após 90 dias (sugestão)|

**Observação:** o nível desconhecido não é intermediário entre verde e vermelho. Indica falta de avaliação, por site fora do ar ou sem informações concretas, e não significa que o site seja seguro. Cada nível tem um aviso de risco próprio nesta série de documentos.

## 5. Mapa de risco

O mapa mostra todos os sites por categoria, coloridos pelo nível de risco.

![Figura](assets/Report-PT-fig2.png)

_Verde: baixo risco. Amarelo: risco moderado. Vermelho: risco extremo, não acessar. Cinza: risco desconhecido._

## 6. Identificadores e estrutura de pastas

Assim como na Surface Web, em que cada site tem um identificador no padrão WEB-NNN, cada site da dark web recebe um identificador no repositório, no padrão **DARK-NNN-Nome-do-Site**: o prefixo DARK, um número de três dígitos e o nome do site com as palavras separadas por hífen.

- **Numeração única e global**, de 001 a 030, sem reiniciar em cada categoria.
- **Ordem de inclusão**: os números foram atribuídos na ordem em que os sites foram listados, categoria por categoria.
- **O número 012** corresponde ao Bipharma, o 12º site de Illegal Markets, reclassificado de desconhecido para vermelho na reavaliação da versão 1.1.
- **Em textos e relatórios**, cada site é citado apenas pelo nome. O identificador serve para organizar as pastas, e esta seção é o lugar onde ele é listado.

### Pastas de categoria e faixas de identificadores

|Pasta de categoria|Identificadores|Sites|
|---|---|---|
|**Illegal-Markets**|DARK-001 a DARK-012|12|
|**Digital-Libraries**|DARK-013 a DARK-014|2|
|**Forums-Communities**|DARK-015 a DARK-020|6|
|**News-Journalism**|DARK-021|1|
|**Bitcoin-Cryptocurrency**|DARK-022 a DARK-026|5|
|**Other-Services**|DARK-027 a DARK-030|4|
|**Total**|DARK-001 a DARK-030|**30**|

### Identificadores de todos os sites

|Identificador da pasta|Nível|Identificador da pasta|Nível|
|---|---|---|---|
|**DARK-001-DCdutchconnectionUK**|**VERMELHO**|**DARK-016-Cebulka**|**AMARELO**|
|**DARK-002-DrChronic**|**VERMELHO**|**DARK-017-Breaking-Bad**|**AMARELO**|
|**DARK-003-TomAndJerry**|**VERMELHO**|**DARK-018-Tenebris**|**AMARELO**|
|**DARK-004-420Prime**|**VERMELHO**|**DARK-019-PsychonautWiki**|**VERDE**|
|**DARK-005-Dark-Web-Hackers**|**VERMELHO**|**DARK-020-OnionForum**|**DESCONHECIDO**|
|**DARK-006-AccMarket**|**VERMELHO**|**DARK-021-Dark-Net-News**|**AMARELO**|
|**DARK-007-DarkMining**|**VERMELHO**|**DARK-022-Dark-Mixer**|**AMARELO**|
|**DARK-008-USFakeID**|**VERMELHO**|**DARK-023-EasyCoin**|**AMARELO**|
|**DARK-009-Guns-and-Ammo-Store**|**VERMELHO**|**DARK-024-MixaBit**|**AMARELO**|
|**DARK-010-UKpassports**|**VERMELHO**|**DARK-025-OnionWallet**|**DESCONHECIDO**|
|**DARK-011-USAcitizenship**|**VERMELHO**|**DARK-026-VirginBitcoin**|**DESCONHECIDO**|
|**DARK-012-Bipharma**|**VERMELHO**|**DARK-027-Bible4u**|**VERDE**|
|**DARK-013-Imperial-Library**|**VERDE**|**DARK-028-CIA**|**VERDE**|
|**DARK-014-Comic-Book-Library**|**VERDE**|**DARK-029-Onion-Share**|**VERDE**|
|**DARK-015-Shadow-Wiki**|**AMARELO**|**DARK-030-Cryptostorm**|**VERDE**|

## 7. Categorias de sites

- _Descrição inferida pelo nome do site e pela categoria; não confirmada._

### 7.1 Illegal Markets (Mercados Ilícitos) · 12 sites

**Função:** plataformas de compra e venda de produtos e serviços ilegais, como drogas, armas, documentos falsos, contas roubadas e serviços criminosos.

|Site|Nível|Descrição|Ação|
|---|---|---|---|
|**DCdutchconnectionUK**|**VERMELHO**|Tráfico de drogas entre o Reino Unido e a Holanda|NÃO ACESSAR · relatório individual|
|**DrChronic**|**VERMELHO**|Venda de maconha|NÃO ACESSAR · relatório individual|
|**TomAndJerry**|**VERMELHO**|Venda de cocaína|NÃO ACESSAR · relatório individual|
|**420Prime**|**VERMELHO**|Venda de cannabis|NÃO ACESSAR · relatório individual|
|**Dark Web Hackers**|**VERMELHO**|Contratação de hackers criminosos|NÃO ACESSAR · relatório individual|
|**AccMarket**|**VERMELHO**|Venda de contas premium PayPal, eBay e bancárias|NÃO ACESSAR · relatório individual|
|**DarkMining**|**VERMELHO**|Mineração de bitcoin com eletricidade roubada|NÃO ACESSAR · relatório individual|
|**USFakeID**|**VERMELHO**|Loja de documentos de identidade falsos dos EUA|NÃO ACESSAR · relatório individual|
|**Guns and Ammo Store**|**VERMELHO**|Venda de armas|NÃO ACESSAR · relatório individual|
|**UKpassports**|**VERMELHO**|Passaporte britânico falso|NÃO ACESSAR · relatório individual|
|**USAcitizenship**|**VERMELHO**|Oferta de cidadania americana|NÃO ACESSAR · relatório individual|
|**Bipharma**|**VERMELHO**|A maior farmácia de drogas da Europa|NÃO ACESSAR · relatório individual|

- Todos os 12 sites são **vermelhos**. O risco extremo decorre da natureza ilegal do que oferecem, dos golpes e das armadilhas comuns nesse ambiente e da responsabilização criminal.
- **Nenhum foi acessado.** Cada um tem relatório individual, com a descrição, a imagem ilustrativa, os motivos do nível vermelho e orientações de prevenção.
- Nenhuma ferramenta, incluindo Tor Browser e VPN, torna o acesso seguro ou legal.

### 7.2 Digital Libraries (Bibliotecas Digitais) · 2 sites

**Função:** acervos digitais de livros e quadrinhos, disponíveis para leitura e download.

|Site|Nível|Descrição|Ação|
|---|---|---|---|
|**Imperial Library**|**VERDE**|Biblioteca digital de livros †|Acesso permitido, com boas práticas|
|**Comic Book Library**|**VERDE**|Biblioteca digital de quadrinhos †|Acesso permitido, com boas práticas|

- Os dois sites são **verdes**: considerados seguros para acesso e exploração do ponto de vista técnico.
- Atenção: obras podem estar protegidas por direitos autorais, e baixá-las pode ser ilegal conforme a lei do local. Conheça a legislação local.
- Se for baixar algum arquivo, confira a origem e abra-o fora do Tor, com antivírus atualizado.

### 7.3 Forums & Communities (Fóruns e Comunidades) · 6 sites

**Função:** espaços de discussão e de conhecimento coletivo, com conteúdo criado pelos próprios usuários.

|Site|Nível|Descrição|Ação|
|---|---|---|---|
|**Shadow Wiki**|**AMARELO**|Wiki e comunidade †|Cautela redobrada, sem downloads|
|**Cebulka**|**AMARELO**|Maior comunidade polonesa da rede Tor|Cautela redobrada, sem downloads|
|**Breaking Bad**|**AMARELO**|Maior comunidade de química|Cautela redobrada, sem downloads|
|**Tenebris**|**AMARELO**|O "Reddit da dark web"|Cautela redobrada, sem downloads|
|**PsychonautWiki**|**VERDE**|Wiki na rede Tor|Acesso permitido, com boas práticas|
|**OnionForum**|**DESCONHECIDO**|Fórum †|Sem informação, sem acesso|

- **4 amarelos** (Shadow Wiki, Cebulka, Breaking Bad e Tenebris): o conteúdo gerado por usuários e a moderação variável impedem a classificação verde.
- **PsychonautWiki é verde**, e **OnionForum tem risco desconhecido**: o motivo (fora do ar ou sem informações concretas) não foi informado, e vale a regra "sem informação, sem acesso".
- Comunidades de química, como Breaking Bad, podem tratar de substâncias controladas: não siga nem compartilhe instruções para atividades ilegais.
- Não forneça dados pessoais e não clique em links desconhecidos.

### 7.4 News & Journalism (Notícias e Jornalismo) · 1 site

**Função:** informação e cobertura de assuntos relacionados à dark web.

|Site|Nível|Descrição|Ação|
|---|---|---|---|
|**Dark Net News**|**AMARELO**|Notícias sobre a dark web|Cautela redobrada, sem downloads|

- Dark Net News é **amarelo**: notícias da dark web podem trazer links para sites de risco maior, e o conteúdo deve ser conferido em outras fontes.

### 7.5 Bitcoin & Cryptocurrency (Bitcoin e Criptomoedas) · 5 sites

**Função:** serviços financeiros com criptomoedas, como carteiras, câmbio e serviços de mistura (mixers).

|Site|Nível|Descrição|Ação|
|---|---|---|---|
|**Dark Mixer**|**AMARELO**|Serviço de mistura (mixer) de bitcoin †|Cautela redobrada, sem downloads|
|**EasyCoin**|**AMARELO**|Serviço de bitcoin †|Cautela redobrada, sem downloads|
|**MixaBit**|**AMARELO**|Serviço de mistura (mixer) de bitcoin †|Cautela redobrada, sem downloads|
|**OnionWallet**|**DESCONHECIDO**|Carteira de criptomoedas †|Sem informação, sem acesso|
|**VirginBitcoin**|**DESCONHECIDO**|Serviço de bitcoin †|Sem informação, sem acesso|

- **3 amarelos** (Dark Mixer, EasyCoin e MixaBit) e **2 desconhecidos** (OnionWallet e VirginBitcoin). Para os desconhecidos, vale a regra "sem informação, sem acesso".
- Esta é a categoria em que o risco é mais **financeiro**: serviços que recebem fundos podem ser golpes, e transações em criptomoedas são irreversíveis.
- Serviços de mistura podem ser regulados ou proibidos em algumas jurisdições e podem levantar suspeita de lavagem de dinheiro. Mesmo no amarelo, exigem atenção jurídica.
- Não envie valores que não possa perder e não confie fundos a serviços sem identificação confiável.

### 7.6 Other Services (Outros Serviços) · 4 sites

**Função:** serviços diversos, de caráter religioso, institucional, de privacidade e de compartilhamento de arquivos.

|Site|Nível|Descrição|Ação|
|---|---|---|---|
|**Bible4u**|**VERDE**|Site bíblico|Acesso permitido, com boas práticas|
|**CIA**|**VERDE**|Site oficial da CIA na rede Tor|Acesso permitido, com boas práticas|
|**Onion Share**|**VERDE**|Compartilhamento de arquivos pela rede Tor †|Acesso permitido, com boas práticas|
|**Cryptostorm**|**VERDE**|Serviço de privacidade (VPN) †|Acesso permitido, com boas práticas|

- Os quatro sites (Bible4u, CIA, Onion Share e Cryptostorm) são **verdes**.
- Confirme sempre o endereço .onion em fonte oficial, especialmente para o site de uma instituição como a CIA, que é um alvo comum de imitações.
- Onion Share e Cryptostorm são ferramentas de privacidade: informe-se sobre o uso adequado e sobre a lei local.

## 8. Análise geral

|Categoria|Verde|Amarelo|Vermelho|Desconhecido|Total|
|---|---|---|---|---|---|
|Mercados Ilícitos|0|0|12|0|**12**|
|Bibliotecas Digitais|2|0|0|0|**2**|
|Fóruns e Comunidades|1|4|0|1|**6**|
|Notícias e Jornalismo|0|1|0|0|**1**|
|Bitcoin e Criptomoedas|0|3|0|2|**5**|
|Outros Serviços|4|0|0|0|**4**|
|**Total**|**7**|**8**|**12**|**3**|**30**|

- O risco extremo está concentrado em **uma única categoria**: os 12 sites vermelhos são todos de Illegal Markets.
- Categorias com **conteúdo gerado por usuários** (fóruns e notícias) ficam majoritariamente em amarelo.
- Serviços **institucionais, religiosos e de privacidade** ficam em verde.
- A categoria de **criptomoedas** reúne amarelos e desconhecidos e é a de maior risco financeiro entre as não ilícitas.
- Os **3 sites desconhecidos** (10%) dependem de mais informação para serem reclassificados.

### Recomendações

- Reavaliar os sites verdes e desconhecidos a cada 30 dias e os amarelos a cada 15 dias, como sugerido nos avisos de risco.
- Reunir informações sobre OnionForum, OnionWallet e VirginBitcoin pela Surface Web, sem acessá-los, para reclassificá-los.
- Registrar a evidência que motivou a reclassificação do Bipharma para vermelho.
- Manter os sites vermelhos sem acesso e sem registro de endereço.
- Complementar as descrições marcadas com †, com base em fontes confiáveis.
- Se for criado um ramo da dark web no repositório, seguir a mesma estrutura de categorias e a mesma convenção de nomes.

## 9. Limitações

- A classificação vale para a data do relatório e pode mudar: sites caem, mudam de dono e de comportamento.
- As informações foram fornecidas pelo responsável do repositório e não foram verificadas de forma independente.
- As descrições curtas, em especial as marcadas com †, não substituem uma avaliação detalhada.
- Este documento não lista endereços, não recomenda o acesso a sites e não substitui orientação jurídica.

## 10. Documentos relacionados

- Documentação do Tor Browser e do Mullvad VPN.
- Documentações do ChatGPT, do Gemini e do Claude.
- Avisos de risco: verde, amarelo, vermelho e desconhecido.
- Relatórios individuais dos 12 sites vermelhos.
- Documentação das reavaliações de níveis da dark web.
- Mapa da Surface Web.

O uso do Tor é legal na maioria dos países, mas cada pessoa deve conhecer e cumprir a lei do local onde está. Atividades ilegais continuam sendo ilegais na rede Tor.

---

<sub>Parte do projeto <a href="../../../../README.md">WebAtlas</a> · Uso exclusivamente educacional e de pesquisa em cibersegurança · Nenhum endereço .onion é registrado.</sub>
