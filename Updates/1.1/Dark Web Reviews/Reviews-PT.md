[🌐 WebAtlas](../../../README.md) › [Updates](../..) › [1.1](..) › [Dark Web Reviews](.)

# Documentação das Reavaliações de Níveis

_Dark Web · processo de reavaliação e registro da reavaliação nº 1 (versão 1.1)_

| Campo | Valor |
|---|---|
| Tipo de documento | Documentação técnica · Português · 6 de novembro de 2026 |
| Também disponível em | 🇬🇧 [English](Reviews-ENG.md) |
| Formato | Markdown (convertido do PDF A4 original) |

---

## 1. Introdução e objetivo

A classificação de risco de um site da dark web não é permanente: sites caem, mudam de dono, de endereço e de comportamento, e surgem novas informações. A **reavaliação** mantém os níveis (verde, amarelo, vermelho e desconhecido) atuais e a conduta de acesso adequada. Esta documentação define **quando e como reavaliar**, quais mudanças de nível são possíveis, quem faz o quê, e registra a **reavaliação nº 1**, que gerou a versão 1.1 do relatório da dark web.

**Aviso importante:** os sites de nível vermelho não devem ser acessados, e nenhuma reavaliação exige acessá-los. Este documento não traz endereços .onion e cita os sites somente pelo nome (o identificador aparece nas tabelas de registro).

## 2. Quando reavaliar

### Prazos periódicos

|Nível|Prazo de reavaliação|Observação|
|---|---|---|
|VERDE|A cada 30 dias|Reavaliar também diante de qualquer sinal suspeito|
|AMARELO|A cada 15 dias|Cautela redobrada; prazo mais curto|
|VERMELHO|Mantido até evidência clara em contrário|Qualquer rebaixamento exige revisão cuidadosa, sem acessar o site|
|DESCONHECIDO|A cada 30 dias|Inativo após 90 dias fora do ar (sugestão); manter o registro|

### Reavaliação por evento

Além dos prazos, reavalie o site imediatamente quando houver:

- mudança de endereço, de operador ou de conteúdo;
- relato confiável de golpe, malware, comprometimento ou conteúdo ilegal;
- nova informação sobre um site de risco desconhecido, ou site fora do ar que volta a funcionar;
- decisão do responsável do repositório ou observação de inconsistência entre documentos.

## 3. Princípio: segurança primeiro

As mudanças de nível seguem uma assimetria deliberada: **rebaixar é rápido, elevar é lento**. Um indício confiável de perigo basta para aumentar o nível de risco; para reduzi-lo, são necessárias evidências verificáveis. Em caso de dúvida, adota-se o nível mais cauteloso.

|Mudança|Condição e evidência necessária|
|---|---|
|Desconhecido→Verde|Operador identificado, endereço confirmado em fonte oficial e funcionamento estável (todos os critérios verdes)|
|Desconhecido→Amarelo|Evidências parciais, sem indício claro de perigo|
|Desconhecido→Vermelho|Indício claro de perigo: golpe, malware, conteúdo ou comércio ilegal|
|Verde→Amarelo|Mudança de endereço ou de operador, relato isolado ou dúvida: em caso de dúvida, rebaixar|
|Amarelo→Verde|Comprovação de todos os critérios do nível verde|
|Verde ou Amarelo→ Vermelho|Indícios de golpe, malware, conteúdo ou comércio ilegal|
|Vermelho→outro nível|Somente com evidência clara e verificável, após revisão cuidadosa, sem que ninguém precise acessar o site|
|Qualquer nível→ Desconhecido|Site fora do ar ou perda das informações concretas que sustentavam a classificação|

## 4. Procedimento de reavaliação

1. **Selecionar** os sites a reavaliar, por prazo ou por evento.
2. **Reunir informações sem acessar o site**, pela Surface Web: site oficial da organização, imprensa, pesquisadores de segurança e relatos de comunidades confiáveis. O acesso só é considerado para sites verdes ou amarelos, com as precauções do nível.
3. **Comparar** as evidências com os critérios do nível atual e dos demais níveis.
4. **Decidir** o nível. A decisão é do responsável do repositório.
5. **Registrar** a reavaliação na ficha, com a evidência, a fonte e a data.
6. **Atualizar** os documentos afetados: relatório da dark web, mapas, avisos de risco e, para sites vermelhos, o relatório individual.
7. **Definir** a data da próxima reavaliação.

### Ficha de registro de reavaliação

|Campo|Preenchimento||
|---|---|---|
|Site / identificador|___________________|___________|
|Data da reavaliação|____ / ____ / ________||
|Motivo da reavaliação|[  ] Prazo   [  ] Evento: __|____________|
|Nível anterior|[  ] Verde   [  ] Amarelo|[  ] Vermelho   [  ] Desconhecido|
|Nível novo|[  ] Verde   [  ] Amarelo|[  ] Vermelho   [  ] Desconhecido|
|Evidência e fonte|___________________|_________________________|
|Decidido por|___________________|___|
|Documentos atualizados|[  ] Relatório   [  ] Mapas|[  ] Aviso   [  ] Relatório individual|
|Próxima reavaliação|____ / ____ / ________||

## 5. Registro da reavaliação nº 1 · versão 1.1

**Data:** 6 de novembro de 2026. **Escopo:** os 30 sites da dark web. **Resultado:** 29 sites mantidos e 1 alterado.

![Níveis de risco: versão 1.0 vs versão 1.1](assets/Reviews-PT-fig1.png)

|Nível|Versão 1.0|Versão 1.1|Variação|
|---|---|---|---|
|**VERDE**|7|7|0|
|**AMARELO**|8|8|0|
|**VERMELHO**|11|12|**+1**|
|**DESCONHECIDO**|4|3|**-1**|
|**Total**|**30**|**30**|0|

### Alteração realizada

|Site|Identificador|Categoria|Anterior|Atual|
|---|---|---|---|---|
|**Bipharma**|**DARK-010-Bipharma**|Mercados Ilícitos|**DESCONHECIDO**|**VERMELHO**|

- **Bipharma** passou de **desconhecido para vermelho**, por decisão do responsável do repositório.
- **Motivo e evidência**: não foram informados a quem redigiu este documento. Segundo o aviso de nível desconhecido, a reclassificação para vermelho exige indício claro de perigo; recomenda-se registrar a evidência na ficha.
- **Descrição**: "possível comércio de produtos farmacêuticos" foi inferida pelo nome (†) e deve ser confirmada.

### Consequências para o Bipharma

- **Nunca acessar**; nenhuma ferramenta torna o acesso seguro ou legal.
- O **endereço nunca é registrado**.
- **Relatório individual pendente**: deve ser elaborado, sem acessar o site, como os demais 11 sites vermelhos.
- Relatório da dark web (v1.1) e mapas atualizados.

### Situação de todos os sites

|Identificador|Categoria|Antes|Depois|Situação|
|---|---|---|---|---|
|**DARK-001-DCdutchconnectionUK**|Mercados Ilícitos|**VERMELHO**|**VERMELHO**|Mantido|
|**DARK-002-DrChronic**|Mercados Ilícitos|**VERMELHO**|**VERMELHO**|Mantido|
|**DARK-003-TomAndJerry**|Mercados Ilícitos|**VERMELHO**|**VERMELHO**|Mantido|
|**DARK-004-420Prime**|Mercados Ilícitos|**VERMELHO**|**VERMELHO**|Mantido|
|**DARK-005-Dark-Web-Hackers**|Mercados Ilícitos|**VERMELHO**|**VERMELHO**|Mantido|
|**DARK-006-AccMarket**|Mercados Ilícitos|**VERMELHO**|**VERMELHO**|Mantido|
|**DARK-007-DarkMining**|Mercados Ilícitos|**VERMELHO**|**VERMELHO**|Mantido|
|**DARK-008-USFakeID**|Mercados Ilícitos|**VERMELHO**|**VERMELHO**|Mantido|
|**DARK-009-Guns-and-Ammo-Store**|Mercados Ilícitos|**VERMELHO**|**VERMELHO**|Mantido|
|**DARK-010-UKpassports**|Mercados Ilícitos|**VERMELHO**|**VERMELHO**|Mantido|
|**DARK-011-USAcitizenship**|Mercados Ilícitos|**VERMELHO**|**VERMELHO**|Mantido|
|**DARK-010-Bipharma**|Mercados Ilícitos|**DESCONHECIDO**|**VERMELHO**|**ALTERADO**|
|**DARK-013-Imperial-Library**|Bibliotecas Digitais|**VERDE**|**VERDE**|Mantido|
|**DARK-014-Comic-Book-Library**|Bibliotecas Digitais|**VERDE**|**VERDE**|Mantido|
|**DARK-015-Shadow-Wiki**|Fóruns e Comunidades|**AMARELO**|**AMARELO**|Mantido|
|**DARK-016-Cebulka**|Fóruns e Comunidades|**AMARELO**|**AMARELO**|Mantido|
|**DARK-017-Breaking-Bad**|Fóruns e Comunidades|**AMARELO**|**AMARELO**|Mantido|
|**DARK-018-Tenebris**|Fóruns e Comunidades|**AMARELO**|**AMARELO**|Mantido|
|**DARK-019-PsychonautWiki**|Fóruns e Comunidades|**VERDE**|**VERDE**|Mantido|
|**DARK-020-OnionForum**|Fóruns e Comunidades|**DESCONHECIDO**|**DESCONHECIDO**|Mantido|
|**DARK-021-Dark-Net-News**|Notícias e Jornalismo|**AMARELO**|**AMARELO**|Mantido|
|**DARK-022-Dark-Mixer**|Bitcoin e Criptomoedas|**AMARELO**|**AMARELO**|Mantido|
|**DARK-023-EasyCoin**|Bitcoin e Criptomoedas|**AMARELO**|**AMARELO**|Mantido|
|**DARK-024-MixaBit**|Bitcoin e Criptomoedas|**AMARELO**|**AMARELO**|Mantido|
|**DARK-025-OnionWallet**|Bitcoin e Criptomoedas|**DESCONHECIDO**|**DESCONHECIDO**|Mantido|
|**DARK-026-VirginBitcoin**|Bitcoin e Criptomoedas|**DESCONHECIDO**|**DESCONHECIDO**|Mantido|
|**DARK-027-Bible4u**|Outros Serviços|**VERDE**|**VERDE**|Mantido|
|**DARK-028-CIA**|Outros Serviços|**VERDE**|**VERDE**|Mantido|
|**DARK-029-Onion-Share**|Outros Serviços|**VERDE**|**VERDE**|Mantido|
|**DARK-030-Cryptostorm**|Outros Serviços|**VERDE**|**VERDE**|Mantido|

## 6. Responsabilidades

|Quem|Papel na reavaliação|
|---|---|
|Responsável do repositório|Decide o nível de cada site e a conduta de acesso|
|Grok|Coordena a reavaliação, confere a aplicação das regras e a consistência entre documentos|
|Claude|Documenta: ficha de registro, relatórios e avisos|
|ChatGPT|Mantém a organização: identificadores, estrutura e categorias|
|Gemini|Apoia a busca de informações e de novos candidatos|
|Tor Browser e Mullvad VPN|Ferramentas de acesso e de proteção, usadas apenas em sites verdes e amarelos|

## 7. Próximas reavaliações

Datas sugeridas, contadas a partir da reavaliação nº 1:

|Grupo|Sites|Próxima reavaliação|
|---|---|---|
|Amarelos|8|21 de novembro de 2026|
|Verdes|7|6 de dezembro de 2026|
|Desconhecidos|3|6 de dezembro de 2026|
|Vermelhos|12|Mantidos até evidência clara em contrário|

## 8. Limitações e aviso legal

- As classificações foram informadas pelo responsável do repositório e não foram verificadas de forma independente por quem redigiu este documento.
- Os prazos e as datas são sugestões e podem ser ajustados ao processo do repositório.
- Este documento não lista endereços, não recomenda o acesso a sites e não substitui orientação jurídica.

O uso do Tor é legal na maioria dos países, mas cada pessoa deve conhecer e cumprir a lei do local onde está. Atividades ilegais continuam sendo ilegais na rede Tor.

## 9. Documentos relacionados

- Relatório da Dark Web v1.1 e Mapas da Dark Web e completo (v1.1).
- Avisos de risco: verde, amarelo, vermelho e desconhecido.
- Relatórios individuais dos sites vermelhos.
- Documentações do Tor Browser, do Mullvad VPN e das ferramentas de IA.

---

<sub>Parte do projeto <a href="../../../README.md">WebAtlas</a> · Uso exclusivamente educacional e de pesquisa em cibersegurança · Nenhum endereço .onion é registrado.</sub>
