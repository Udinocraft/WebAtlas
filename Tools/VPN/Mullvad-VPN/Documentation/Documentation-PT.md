[🌐 WebAtlas](../../../../README.md) › [Tools](../../..) › [VPN](../..) › [Mullvad-VPN](..) › [Documentation](.)

# Mullvad VPN Documentação

_O que é, para que serve e por que foi escolhido neste repositório_

| Campo | Valor |
|---|---|
| Tipo de documento | Documentação técnica · Português · Novembro de 2026 |
| Também disponível em | 🇬🇧 [English](Documentation-ENG.md) |
| Formato | Markdown (convertido do PDF A4 original) |

---

## 1. Introdução

O Mullvad VPN é um serviço de rede privada virtual (VPN) conhecido pelo foco em privacidade. Esta documentação explica o que ele é, qual é a sua função, por que foi a escolha deste repositório e como contribui para a exploração da Surface Web e, de forma complementar, da dark web.

O texto descreve o papel da ferramenta dentro do projeto e não substitui o material oficial do fabricante. Preços, recursos e interfaces podem mudar; confirme os detalhes atuais no site oficial do Mullvad.

### Ferramentas do repositório

|Ferramenta|Papel neste repositório|
|---|---|
|Mullvad VPN|Camada de rede: privacidade e segurança da conexão ao explorar a Surface Web e, de forma complementar, a dark web|
|ChatGPT|Organização do repositório: estrutura de pastas, nomenclatura e categorização|
|Gemini|Escolha dos sites que compõem o repositório|
|Claude|Elaboração de documentações e relatórios|

## 2. O que é o Mullvad VPN

Uma VPN cria um túnel criptografado entre o seu dispositivo e um servidor operado pelo provedor da VPN. Daí em diante, os sites visitados enxergam o endereço IP do servidor, e não o da sua conexão, e o provedor de internet vê apenas que há tráfego criptografado indo para a VPN.

O Mullvad é operado por uma empresa sueca, em atividade desde 2009. Distingue-se de outras VPNs comerciais por adotar, em vez de cadastro com e-mail e senha, um sistema de conta anônima.

- **Conta anônima**: o cadastro gera um número de conta aleatório de 16 dígitos, sem e-mail, nome ou senha. Esse número é o único identificador; quem o perde não consegue recuperar a conta.
- **Política de não manter registros de atividade**: o serviço afirma não guardar logs de atividade e já passou por auditorias independentes.
- **Preço fixo e simples**: um único plano com valor fixo por período de 30 dias (cerca de 5 euros no momento da redação), sem pegadinhas promocionais.
- **Pagamento flexível**: aceita meios como cartão, criptomoedas e dinheiro enviado pelo correio, o que permite pagar sem associar o nome à conta.
- **Código aberto**: os aplicativos têm código aberto, o que facilita a verificação por terceiros.

## 3. Função e principais recursos

Documentação do Mullvad VPN

- **Ocultação do IP real**: sites e serviços veem o IP do servidor do Mullvad.
- **WireGuard**: protocolo moderno, rápido e de código enxuto, padrão no serviço, com túnel resistente a ataques de computação quântica.
- **Multihop**: encaminha a conexão por dois servidores em locais distintos, dificultando a correlação.
- **Kill switch e modo de bloqueio**: interrompem o tráfego se a VPN cair, evitando vazamento do IP real.
- **Ofuscação**: modos que disfarçam o tráfego da VPN para funcionar em redes que bloqueiam VPNs.
- **Servidores em memória (RAM)**: dados não ficam gravados em disco e somem ao reiniciar o servidor.
- **Bloqueio de anúncios e rastreadores por DNS**, divisão de túnel (split tunneling) e vários dispositivos simultâneos (até 5).
- **Mullvad Browser**: navegador gratuito, desenvolvido em parceria com o Tor Project, que reduz o rastreamento por impressão digital.

**Observação:** uma VPN desloca a confiança do provedor de internet para o provedor da VPN. Por isso, a reputação, a transparência e as auditorias do serviço pesam tanto na escolha.

## 4. Por que o Mullvad foi escolhido

A escolha é uma decisão de projeto e existem alternativas respeitáveis. Os motivos que levaram à seleção do Mullvad neste repositório foram:

- **Privacidade desde o cadastro**: não exige dados pessoais, o que combina com um projeto que pesquisa sites de diferentes naturezas sem vincular a atividade a uma identidade.
- **Transparência**: auditorias independentes, aplicativos de código aberto e comunicação clara sobre o funcionamento.
- **Simplicidade**: preço único, sem planos confusos, e aplicativos de fácil uso nas principais plataformas.
- **Recursos adequados à pesquisa**: multihop, modo de bloqueio, ofuscação e escolha detalhada de servidores por país.
- **Integração com o ecossistema de privacidade**: compatibilidade com o Mullvad Browser e boa convivência com o Tor Browser, documentado nesta série.

## 5. Contribuição para a exploração da Surface Web

O repositório reúne 68 sites da Surface Web em doze categorias, de redes sociais a órgãos de inteligência. Ao visitá-los, o Mullvad contribui de várias formas:

- **Proteção em redes inseguras**: criptografa a conexão em Wi-Fi públicos e redes desconhecidas.

Documentação do Mullvad VPN

- **IP não exposto aos sites**: dificulta a associação da visita ao endereço real do usuário.
- **Comparação regional**: escolhendo servidores em países diferentes, é possível ver como portais de notícias, serviços governamentais e plataformas se comportam em cada região, observando diferenças de idioma, conteúdo e disponibilidade.
- **Pesquisa com menos perfilamento por localização**: reduz o efeito do IP residencial sobre anúncios e resultados.

|A VPN faz|A VPN não faz|
|---|---|
|Criptografa o trajeto até o servidor da VPN|Não torna você anônimo por si só|
|Oculta seu IP real dos sites|Não impede rastreamento por cookies, contas logadas ou impressão digital do navegador|
|Esconde os destinos do provedor de internet|Não protege contra phishing, malware ou golpes|
|Permite escolher a localização aparente|Não elimina a necessidade de confiar no provedor da VPN|

## 6. Contribuição para a exploração da dark web

O acesso à dark web é feito pelo **Tor Browser**, e é o Tor, e não a VPN, que fornece o anonimato por camadas e acesso aos endereços .onion. O Mullvad atua como camada complementar:

- **Ocultar o uso do Tor da rede local e do provedor**: ao conectar a VPN antes de abrir o Tor, o provedor vê apenas tráfego para o Mullvad (configuração conhecida como Tor sobre VPN).
- **Proteção adicional em redes não confiáveis**, como Wi-Fi públicos.
- **Cadeia de ferramentas coerente**: o Mullvad Browser e o Tor Browser compartilham a mesma linhagem de proteção contra impressão digital.

**Atenção:** a VPN **não** dá acesso a serviços .onion, e combinar VPN e Tor não torna o Tor mais anônimo; apenas muda quem enxerga o quê. O Tor Project informa que a VPN não é necessária para usar o Tor e que a combinação exige cuidado. Para esconder o uso do Tor em redes que o bloqueiam, as bridges do próprio Tor Browser, como o Snowflake, são uma alternativa. Veja a documentação do Tor Browser desta série.

## 7. Como começar

1. Acesse o site oficial do Mullvad (mullvad.net) e gere um número de conta. Guarde-o em local seguro, como um gerenciador de senhas.
2. Adicione tempo à conta pelo meio de pagamento de sua preferência.
3. Baixe e instale o aplicativo oficial para o seu sistema.
4. Abra o aplicativo, entre com o número de conta e escolha um servidor.
5. Ative o kill switch ou o modo de bloqueio nas configurações.

Documentação do Mullvad VPN

## 8. Limitações e riscos

- **VPN não é anonimato total**: contas logadas, cookies e a impressão digital do navegador continuam identificando você.
- **Confiança no provedor**: as garantias dependem das políticas e das auditorias do Mullvad.
- **Perda do número de conta**: sem e-mail, não há recuperação.
- **Desempenho**: pode haver redução de velocidade e aumento de latência.
- **Bloqueios**: alguns serviços restringem acessos vindos de IPs de VPN.
- **Legislação**: o uso de VPN é legal na maioria dos países, mas há restrições em alguns; respeite a lei local e os termos de cada serviço.

## 9. Boas práticas

- Mantenha o aplicativo e o sistema operacional atualizados.
- Use o kill switch e confirme periodicamente a ausência de vazamentos de IP e DNS.
- Combine a VPN com um navegador voltado à privacidade, como o Mullvad Browser, e com boas práticas de senhas e verificação em duas etapas.
- Não se logue em contas pessoais se o objetivo é navegar sem identificação.
- Use o Tor Browser, e não apenas a VPN, para acessar serviços .onion.

## 10. Conclusão

Documentação do Mullvad VPN

---

<sub>Parte do projeto <a href="../../../../README.md">WebAtlas</a> · Uso exclusivamente educacional e de pesquisa em cibersegurança · Nenhum endereço .onion é registrado.</sub>
