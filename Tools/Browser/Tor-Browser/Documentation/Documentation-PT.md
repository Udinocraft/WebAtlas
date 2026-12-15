[🌐 WebAtlas](../../../../README.md) › [Tools](../../..) › [Browser](../..) › [Tor-Browser](..) › [Documentation](.)

# Tor Browser Documentação

_Guia de uso do navegador para acessar a dark web com segurança_

| Campo | Valor |
|---|---|
| Tipo de documento | Documentação técnica · Português · Novembro de 2026 |
| Também disponível em | 🇬🇧 [English](Documentation-ENG.md) |
| Formato | Markdown (convertido do PDF A4 original) |

---

## 1. Introdução

O Tor Browser é um navegador gratuito e de código aberto, mantido pelo Tor Project, desenvolvido para proteger a privacidade e o anonimato de quem navega. Ele é baseado no Firefox ESR e envia o tráfego pela rede Tor, operada por voluntários no mundo todo. Esta documentação explica como o Tor Browser funciona, como instalá-lo e configurá-lo, como acessar serviços onion (a chamada dark web) e quais cuidados adotar.

O conteúdo é informativo e voltado ao uso legítimo da ferramenta: proteção de privacidade, contorno de censura e acesso seguro a serviços onion legítimos. Este documento não lista nem recomenda sites e não trata do acesso a conteúdo ilegal.

**Atualizações:** o Tor Browser acompanha o ciclo de versões do Firefox, que passou a ser mais curto em 2026. Os nomes de menus podem variar entre versões; em caso de dúvida, consulte o manual oficial, disponível no próprio navegador (Ajuda > Manual do Tor Browser) e no site do Tor Project.

## 2. O que é a dark web

A internet costuma ser dividida em camadas. A **Surface Web** é a parte indexada por buscadores. A **deep web** reúne tudo o que não é indexado, como e-mails, bancos, intranets e bases de dados, e é imensamente maior que a superfície. A **dark web** é uma pequena parte da deep web que só pode ser acessada por softwares específicos, como o Tor, e cujos endereços terminam em **.onion**.

- Deep web e dark web **não são sinônimos**: a maior parte da deep web é comum e legal, como a sua caixa de entrada de e-mail.
- A dark web abriga serviços legítimos (veículos de imprensa, plataformas de denúncia, serviços de e-mail e comunidades que precisam de proteção) e também atividades criminosas.
- O simples uso do Tor não torna uma pessoa suspeita, mas o que se faz nele continua sujeito à lei.

## 3. Como o Tor funciona

Em vez de conectar diretamente ao site, o Tor encaminha o tráfego por uma sequência de três servidores voluntários, chamados **relays**, formando um circuito. Os dados são criptografados em camadas, como as de uma cebola, e cada relay remove apenas uma camada.

|Etapa|Função|O que conhece|
|---|---|---|
|Relay de entrada (guard)|Recebe a conexão do usuário|Seu endereço IP, mas não o destino|
|Relay intermediário|Repassa o tráfego|Apenas o relay anterior e o seguinte|
|Relay de saída (exit)|Entrega o tráfego ao site de destino|O destino, mas não o IP do usuário|

Documentação do Tor Browser

diferentes.

### Serviços onion

Nos serviços onion, o tráfego não sai da rede Tor: usuário e servidor se encontram em um ponto de encontro dentro dela, e nenhum dos dois revela seu endereço IP ao outro. Os endereços atuais (versão 3) têm 56 caracteres seguidos de **.onion** e são gerados a partir de uma chave criptográfica, o que os torna longos e difíceis de memorizar.

**Observação:** como o tráfego de um serviço onion nunca passa por um relay de saída, ele fica protegido por criptografia durante todo o trajeto dentro da rede.

## 4. Usos legítimos

- **Jornalistas e fontes**: comunicação protegida e plataformas de denúncia, como o SecureDrop.
- **Ativistas e defensores de direitos humanos**: proteção contra vigilância e represálias.
- **Pessoas em países com censura**: acesso a sites e serviços bloqueados.
- **Usuários comuns**: redução do rastreamento por anunciantes, provedores e redes públicas.
- **Pesquisadores e profissionais de segurança**: estudo da rede e de ameaças, dentro da lei.
- **Serviços com versão onion**: alguns veículos de imprensa e serviços online mantêm endereços onion para oferecer acesso mais seguro.

## 5. Instalação

1. Acesse o site oficial do Tor Project (torproject.org) digitando o endereço diretamente no navegador.
2. Baixe o Tor Browser para o seu sistema: Windows, macOS, Linux ou Android. Não há versão oficial do Tor Project para iOS; o projeto recomenda o aplicativo Onion Browser para iPhone e iPad.
3. Opcional, mas recomendado: verifique a assinatura digital do arquivo baixado, conforme as instruções do site oficial.
4. Instale e abra o programa. Na primeira execução, clique em **Conectar**.
5. Aguarde o estabelecimento do circuito; ao concluir, o navegador abrirá a página inicial.

**Atenção:** baixe o Tor Browser somente do site oficial. Versões adulteradas, distribuídas por sites falsos, podem conter programas maliciosos que comprometem justamente o anonimato que se busca proteger.

## 6. Primeira conexão e bridges

Em alguns países, redes ou provedores, a conexão direta com a rede Tor é bloqueada. Nesses casos, usa-se uma **bridge**, um relay não listado publicamente, que dificulta o bloqueio.

- **Conectar**: opção padrão, usada quando não há bloqueio.

Documentação do Tor Browser

- **Snowflake**: tipo de bridge que usa conexões temporárias fornecidas por voluntários e é indicado para contornar bloqueios.
- **obfs4**: tipo de bridge que disfarça o tráfego Tor para que pareça comum.
- **Assistência de conexão**: recurso do navegador que ajuda a detectar bloqueios e sugerir bridges.

## 7. Interface e níveis de segurança

- **Ícone de cebola e informações do circuito**: mostram por quais países passa a conexão da aba atual e permitem pedir um novo circuito para o site.
- **Nova identidade**: fecha todas as abas, apaga o histórico e os cookies da sessão e usa novos circuitos, como se fosse uma sessão nova.
- **NoScript**: extensão integrada que controla a execução de scripts conforme o nível de segurança.
- **Janela em tamanho padrão**: o Tor Browser ajusta o conteúdo para tamanhos padronizados (letterboxing) a fim de dificultar a identificação pelo tamanho da tela.

### Níveis de segurança

Acessados pelo ícone de escudo ou em **Configurações > Privacidade e segurança**. Em linhas gerais:

|Nível|Comportamento|Indicado para|
|---|---|---|
|Padrão|Todos os recursos de sites habilitados|Uso geral em sites confiáveis|
|Mais seguro|Restringe recursos de maior risco, como scripts em sites sem HTTPS, e exige clique para reproduzir mídia|Uso cotidiano com maior cautela|
|O mais seguro|Desativa scripts na maioria dos sites e limita fontes, imagens e outros recursos; alguns sites podem quebrar|Situações de alto risco|

**Observação:** níveis mais altos reduzem a superfície de ataque, mas deixam muitos sites menos funcionais. Escolha de acordo com o risco real da sua situação.

## 8. Acessando serviços onion

1. Obtenha o endereço .onion de uma fonte confiável, de preferência no site oficial da organização na Surface Web.
2. Digite ou cole o endereço na barra do Tor Browser e confira cada caractere.
3. Alguns sites informam seu endereço onion por um cabeçalho especial, e o navegador exibe a opção **.onion disponível**.

Documentação do Tor Browser

**Cuidado com endereços falsos:** como os endereços onion são longos, golpistas criam sites com endereços muito parecidos para roubar contas e dinheiro. Nunca confie em listas anônimas de links e confirme o endereço em mais de uma fonte confiável.

## 9. Boas práticas de uso

- Mantenha o Tor Browser sempre atualizado.
- Não instale extensões adicionais, pois elas podem tornar seu navegador identificável.
- Evite maximizar a janela e não altere configurações que modifiquem sua impressão digital.
- Não use o Tor para baixar arquivos grandes por torrent: isso é lento, prejudica a rede e pode expor seu IP real.
- Não faça login em contas que identifiquem você se o objetivo for permanecer anônimo.
- Prefira sites com HTTPS: o Tor protege o trajeto, mas o relay de saída pode ver dados que não estejam criptografados.
- Não abra documentos baixados (como PDFs e arquivos de escritório) enquanto estiver conectado; podem fazer requisições fora do Tor.
- Use **Nova identidade** ao mudar de atividade.
- Não misture o uso do Tor com outras ferramentas de rede sem entender os efeitos.

## 10. Limitações e riscos

- **Não é invisibilidade total**: o Tor reduz o rastreamento, mas erros do usuário, malware ou vulnerabilidades ainda podem expor a identidade.
- **Velocidade menor**: o trajeto por vários relays torna a navegação mais lenta.
- **Bloqueios e CAPTCHAs**: vários sites restringem ou dificultam o acesso de usuários do Tor.
- **Golpes e phishing**: são comuns em serviços onion, onde não há identificação confiável dos operadores.
- **Conteúdo perturbador ou ilegal**: pode ser encontrado ao seguir links desconhecidos.
- **Malware**: arquivos baixados de fontes desconhecidas podem ser perigosos.

**Aviso legal:** o uso do Tor é legal na maioria dos países, mas algumas jurisdições o restringem. Atividades ilegais continuam ilegais na rede Tor, e as autoridades dispõem de meios de investigação que não dependem de quebrar o anonimato da rede. Cada pessoa é responsável por conhecer e cumprir a lei do país onde está.

## 11. Solução de problemas

|Problema|O que fazer|
|---|---|
|Não conecta à rede Tor|Confira a data e a hora do sistema, desative temporariamente proxies e firewalls restritivos e tente usar uma bridge, como o Snowflake.|

Documentação do Tor Browser

|Problema|O que fazer|
|---|---|
|Site não abre ou pede|Tente novo circuito; alguns sites bloqueiam o Tor, e pode ser preciso usar|
|CAPTCHA|a versão onion do serviço, quando existir.|
|Site quebrado ou sem imagens|O nível de segurança pode estar alto demais; reduza-o apenas se o site for confiável.|
|Aviso de endereço onion inválido|Revise cada caractere do endereço e confirme-o na fonte oficial.|

## 12. Conclusão

Documentação do Tor Browser

---

<sub>Parte do projeto <a href="../../../../README.md">WebAtlas</a> · Uso exclusivamente educacional e de pesquisa em cibersegurança · Nenhum endereço .onion é registrado.</sub>
