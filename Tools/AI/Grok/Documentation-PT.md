[🌐 WebAtlas](../../../README.md) › [Tools](../..) › [AI](..) › [Grok](.)

# Grok Documentação

_Coordenação do projeto e prevenção de falhas graves, principalmente na dark web_

| Campo | Valor |
|---|---|
| Tipo de documento | Documentação técnica · Português · 6 de novembro de 2026 |
| Também disponível em | 🇬🇧 [English](Documentation-ENG.md) |
| Formato | Markdown (convertido do PDF A4 original) |

---

## 1. Introdução

O Grok é o assistente de inteligência artificial da xAI. Neste repositório, ele assumiu um papel específico: a **coordenação do projeto**, com a responsabilidade de manter o trabalho no caminho certo e de **evitar falhas graves, principalmente na dark web**, onde um erro pode expor o dispositivo, os dados, o dinheiro e a situação legal de quem participa. Esta documentação descreve a ferramenta, esse papel, os controles adotados e a situação atual do projeto.

O texto descreve a função atribuída ao Grok no projeto. Recursos, versões e planos da ferramenta mudam com frequência (a linha Grok recebeu várias versões ao longo de 2026); consulte o material oficial da xAI para detalhes atuais.

### Ferramentas do repositório

|Ferramenta|Papel neste repositório|
|---|---|
|Mullvad VPN|Camada de rede: privacidade e segurança da conexão|
|ChatGPT|Organização do repositório: estrutura, nomenclatura e categorias|
|Gemini|Escolha dos sites que compõem o repositório|
|Claude|Elaboração de documentações e relatórios|
|**Grok**|**Coordenação do projeto e prevenção de falhas graves, principalmente na dark web**|

## 2. O que é o Grok

O Grok foi apresentado pela xAI em novembro de 2023 e é integrado à plataforma X, além de estar disponível em aplicativo, na web e por API. Segundo notícias de 2026, a xAI passou a fazer parte do grupo SpaceX. Dependendo da versão e do plano, o Grok pode:

- conversar, raciocinar e explicar assuntos complexos;
- pesquisar informações atuais na web e em publicações da X;
- escrever e revisar textos e código;
- trabalhar com imagens e arquivos;
- executar tarefas em várias etapas, com recursos de agentes.

## 3. Papel no repositório: coordenação e segurança

Em um projeto com várias ferramentas, é preciso que alguém olhe o conjunto: garantir que cada peça cumpra o seu papel, que as regras de risco sejam seguidas e que os documentos concordem entre si. Esse é o papel do Grok no WebAtlas.

![Figura](assets/Documentation-PT-fig1.png)

- **Erros têm custo alto**: acessar um site perigoso pode levar a malware, golpes, extorsão ou responsabilização criminal.
- **Muitas peças se tocam**: seleção, classificação, acesso, VPN e documentação precisam seguir as mesmas regras.
- **Nem tudo é verificável**: parte das informações vem de fontes externas e das descrições do responsável, o que exige cautela.
- **A pressão por avançar** pode levar a atalhos, como acessar um site "só para conferir".

### Responsabilidades do Grok

|Área|O que o Grok coordena|Documento relacionado|
|---|---|---|
|Governança de risco|Aplicação dos quatro níveis (verde, amarelo, vermelho e desconhecido) e das regras de conduta de cada um|Avisos de risco|
|Controle de acesso|Decisão de seguir ou não seguir (go/no-go) antes de qualquer acesso a um site da dark web|Relatório da Dark Web|
|Consistência|Conferência de contagens, nomes, identificadores e classificações entre relatórios e mapas|Relatórios e mapas|
|Integração das ferramentas|Verificar se cada ferramenta cumpre o seu papel e se as passagens entre elas estão corretas|Documentações das ferramentas|
|Segurança operacional|Uso adequado do Tor Browser e do Mullvad VPN, boas práticas e prevenção de vazamentos|Documentações do Tor Browser e do Mullvad VPN|
|Resposta a incidentes|Orientar os passos a seguir se alguém acessar um site por engano|Avisos de risco e relatórios vermelhos|
|Limites legais e éticos|Não registrar endereços de sites vermelhos, não incentivar atividades ilegais e respeitar a lei local|Relatórios individuais|

**Responsabilidade final:** a coordenação feita por uma IA apoia a decisão, mas não a substitui. A decisão final sobre acessar ou não um site, e sobre cada classificação, continua com o

responsável humano do repositório.

## 4. Falhas graves a evitar

|Falha|Consequência possível|Controle adotado|
|---|---|---|
|Acessar um site vermelho|Malware, fraude, extorsão, responsabilização criminal|Regra "não acessar"; informações obtidas só por fontes externas|
|Registrar ou divulgar o endereço de um site vermelho|Facilitar o acesso de terceiros|Registrar apenas o nível de risco|
|Tratar "desconhecido" como "seguro"|Falsa sensação de segurança|Regra "sem informação, sem acesso"|
|Classificar sem evidência|Classificação errada e conduta inadequada|Registrar a origem da informação e marcar descrições inferidas com †|
|Entrar com contas pessoais na dark web|Identificação do usuário|Navegar sem login pessoal|
|Baixar e abrir arquivos sem cuidado|Infecção por malware|Evitar downloads; abrir fora do Tor, com antivírus|
|Confiar demais na VPN|Falsa ideia de anonimato total|VPN é camada complementar; o anonimato vem do Tor e dos hábitos|
|Enviar dados sensíveis a ferramentas de IA|Exposição de informações|Não incluir dados confidenciais em pedidos|
|Números ou nomes duplicados|Confusão nas pastas e nos relatórios|Numeração única e conferência periódica dos identificadores|
|Ignorar a lei local|Responsabilização legal|Aviso legal em todos os documentos|

## 5. Decisão de acesso por nível

|Nível|Decisão|Condições|
|---|---|---|
|VERDE|Pode acessar|Tor Browser atualizado, nível de segurança "Mais seguro", endereço confirmado em fonte oficial, sem login pessoal|
|AMARELO|Pode acessar com cautela|Nível "O mais seguro", sem downloads nem dados pessoais, ambiente isolado se possível|
|DESCONHECIDO|Não acessar sem avaliação|Reunir informações pela Surface Web; reclassificar antes de qualquer acesso|
|VERMELHO|Nunca acessar|Sem exceções; nenhuma ferramenta torna o acesso seguro ou legal|

### Lista de verificação antes de acessar

1. O site tem nível definido e atual (verde ou amarelo)?
2. O endereço .onion foi confirmado em fonte oficial?
3. O Tor Browser está atualizado e no nível de segurança adequado?
4. Há necessidade real de acessar, ou as informações podem ser obtidas pela Surface Web?
5. Está claro o que fazer se algo der errado?
6. Se alguma resposta for "não", o acesso deve ser adiado.

## 6. Situação atual do projeto

Os 30 sites da dark web estão classificados da seguinte forma:

|Nível|Sites|Observação|
|---|---|---|
|VERMELHO|11|Todos em Illegal Markets, com relatório individual; nenhum foi acessado|
|AMARELO|8|Fóruns, notícias e criptomoedas; cautela redobrada|
|VERDE|7|Bibliotecas, PsychonautWiki e serviços diversos|
|DESCONHECIDO|4|Bipharma, OnionForum, OnionWallet e VirginBitcoin|

### Pontos de atenção acompanhados

- **4 sites desconhecidos**: reunir informações pela Surface Web, sem acessá-los, para reclassificá-los.
- **Descrições inferidas (†)**: confirmar com fontes confiáveis.
- **Serviços de mistura de bitcoin**: mesmo no amarelo, trazem risco financeiro e jurídico.
- **Bibliotecas digitais**: seguras tecnicamente, mas obras podem ter direitos autorais.
- **Reavaliações periódicas**: a cada 30 dias (verde e desconhecido) e a cada 15 dias (amarelo).

## 7. Fluxo de coordenação

1. **Receber** as classificações e informações do responsável do repositório.
2. **Conferir** a consistência: contagens, nomes, identificadores e níveis em todos os documentos.
3. **Aplicar** as regras do nível de cada site e decidir se o acesso é permitido.
4. **Sinalizar** pontos de risco, como descrições inferidas, sites desconhecidos e mudanças de comportamento.
5. **Encaminhar** a documentação para o Claude, a organização para o ChatGPT e as buscas de novos sites para o Gemini.
6. **Registrar** as decisões e reavaliar nos prazos definidos.

## 8. Pontos fortes e limitações

### Pontos fortes

- Acesso a informações atuais da web e da X, útil para acompanhar mudanças.
- Capacidade de raciocinar sobre várias etapas e de cruzar documentos.
- Visão do conjunto, o que ajuda a identificar inconsistências.

### Limitações

- Como qualquer IA, o Grok pode errar; conclusões importantes precisam de revisão humana.
- Informações de redes sociais podem ser falsas ou desatualizadas e devem ser confirmadas em fontes primárias.
- Não substitui a verificação independente dos sites nem a orientação jurídica.
- Versões, planos e recursos mudam com frequência.

## 9. Boas práticas

- Em caso de dúvida, a decisão mais segura é **não acessar**.
- Registrar a origem de cada informação e a data da verificação.
- Não enviar dados sensíveis ou endereços de sites vermelhos a nenhuma ferramenta.
- Pedir justificativa para cada recomendação de acesso e conferi-la.
- Manter os avisos de risco e as documentações das ferramentas como referência única de conduta.

## 10. Conclusão

No WebAtlas, o Grok funciona como o ponto de coordenação que mantém o projeto alinhado às suas regras de segurança. Ele não elimina o risco da dark web, mas reduz a chance de falhas graves ao conferir classificações, aplicar regras de acesso e manter a consistência entre as ferramentas. A decisão final continua humana, e o princípio que orienta todo o trabalho permanece o mesmo: sem informação, sem acesso, e nunca acessar o que foi classificado como vermelho.

O uso do Tor é legal na maioria dos países, mas cada pessoa deve conhecer e cumprir a lei do local onde está. Este documento é informativo e não lista nem recomenda sites específicos.

---

<sub>Parte do projeto <a href="../../../README.md">WebAtlas</a> · Uso exclusivamente educacional e de pesquisa em cibersegurança · Nenhum endereço .onion é registrado.</sub>
