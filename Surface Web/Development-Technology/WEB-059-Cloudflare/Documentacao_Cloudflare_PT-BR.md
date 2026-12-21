[🌐 WebAtlas](../../../README.md) › [Surface Web](../../README.md) › [Development & Technology](..) › [WEB-059-Cloudflare](README.md) › Documentação

<p align="center"><img src="../../../assets/logos/surface/WEB-059.png" alt="Cloudflare" height="96"></p>

# Cloudflare · Documentação do site

![WEB-059](https://img.shields.io/badge/ID-WEB--059-1d4ed8?style=for-the-badge) ![Surface Web](https://img.shields.io/badge/Surface%20Web-Development%20%26%20Technology-2563eb?style=for-the-badge) ![v1.4](https://img.shields.io/badge/WebAtlas-1.4-0f766e?style=for-the-badge) ![PT-BR](https://img.shields.io/badge/Idioma-PT--BR-64748b?style=for-the-badge)

| Campo | Valor |
|---|---|
| **Documento** | Documentação do site · Português do Brasil |
| **Identificador** | `WEB-059` |
| **Categoria** | Desenvolvimento e Tecnologia |
| **Site** | `cloudflare.com` |
| **País** | 🇺🇸 Estados Unidos |
| **Versão** | WebAtlas 1.4 · 21 de dezembro de 2026 |
| **Também disponível em** | [English (UK)](Documentation_Cloudflare_EN-GB.md) |

> [!NOTE]
> Os sites da Surface Web não recebem nível de risco no WebAtlas: são serviços públicos, indexados e legais. Este documento descreve o site, seu contexto e os cuidados que um usuário comum deve ter.

## Sumário

1. [Visão geral](#1-visão-geral)
2. [Perfil](#2-perfil)
3. [História e marcos](#3-história-e-marcos)
4. [Principais serviços e recursos](#4-principais-serviços-e-recursos)
5. [Lugar no WebAtlas e relações](#5-lugar-no-webatlas-e-relações)
6. [Segurança e privacidade](#6-segurança-e-privacidade)
7. [Perfil rápido de segurança](#7-perfil-rápido-de-segurança)
8. [Evidências em arquivo](#8-evidências-em-arquivo)
9. [Símbolo](#9-símbolo)
10. [Metodologia e limitações](#10-metodologia-e-limitações)
11. [Documentos relacionados](#11-documentos-relacionados)

## 1. Visão geral

A Cloudflare é uma empresa de infraestrutura e segurança da internet que opera uma das maiores redes do mundo. Oferece entrega de conteúdo (CDN), proteção contra ataques DDoS, firewall de aplicações web, o resolvedor DNS público 1.1.1.1, serviços Zero Trust e uma plataforma para rodar código na borda (Workers). Uma grande parte dos sites passa por sua rede.

> **Descrição no catálogo:** CDN, proteção contra ataques e serviços de DNS.

## 2. Perfil

| Campo | Detalhe |
|---|---|
| **Nome** | Cloudflare |
| **Tipo** | Serviços de infraestrutura e segurança da internet |
| **Operador** | Cloudflare, Inc. (listada na Bolsa de Nova York desde 2019) |
| **Fundação** | 2009; lançamento público em setembro de 2010 |
| **Fundadores** | Matthew Prince, Lee Holloway e Michelle Zatlyn |
| **Sede** | São Francisco, Califórnia, Estados Unidos |
| **Modelo de negócio** | Plano gratuito e planos pagos para empresas e desenvolvedores |
| **Site** | `cloudflare.com` |
| **País (WebAtlas)** | 🇺🇸 Estados Unidos |

## 3. História e marcos

- 2010: lançamento na conferência TechCrunch Disrupt.
- 2017: o bug "Cloudbleed" vazou dados de memória de sites clientes.
- 2018: lançamento do resolvedor DNS 1.1.1.1.
- 2022: lançamento do Turnstile, alternativa aos CAPTCHAs tradicionais.
- 18 de novembro de 2025: uma falha de configuração causou uma queda global que derrubou muitos grandes sites por várias horas.

## 4. Principais serviços e recursos

- CDN e DNS para sites.
- Proteção contra DDoS, WAF e gestão de bots.
- Resolvedor 1.1.1.1 e aplicativo WARP.
- Zero Trust (Access, Gateway) e plataforma para desenvolvedores (Workers, Pages, R2).

## 5. Lugar no WebAtlas e relações

No WebAtlas, **Cloudflare** está catalogado como `WEB-059` na categoria **Desenvolvimento e Tecnologia** da Surface Web.

- Protege muitos sites deste catálogo; sua marca é imitada em golpes "ClickFix" que pedem para executar comandos no **Windows** (WEB-049). Alertas da **CISA** (WEB-045) tratam de ataques como DDoS em grande escala.
- Outros sites da mesma categoria: [`WEB-058` GitHub](../WEB-058-Github) · [`WEB-060` OWASP](../WEB-060-OWASP) · [`WEB-061` Mozilla](../WEB-61-Mozilla) · [`WEB-062` GNU](../WEB-62-GNU).

## 6. Segurança e privacidade

- Páginas falsas de "Verifique se você é humano" com o visual da Cloudflare pedem para apertar Win+R e colar um comando: isso é malware (ClickFix). Um CAPTCHA verdadeiro nunca pede isso.
- A queda de 2025 mostra o risco de concentrar a infraestrutura em poucos provedores.
- Proteja a conta Cloudflare com autenticação em dois fatores: ela controla o DNS dos sites.

## 7. Perfil rápido de segurança

| Aspecto | Avaliação |
|---|---|
| Conta de usuário | Opcional (o conteúdo pode ser visto sem conta) |
| Envolve pagamentos | Sim — o serviço envolve pagamentos, assinaturas ou compras |
| Dados pessoais tratados | Médio — dados de conta e de uso |
| Marca imitada em phishing e golpes | Médio |
| Verificação em duas etapas | Disponível — ative |
| Endereço oficial a conferir | `cloudflare.com` |

> [!TIP]
> Digite o endereço ou use um favorito salvo; não siga links recebidos por SMS, e-mail ou aplicativos de mensagem, e desconfie de resultados patrocinados na busca.

## 8. Evidências em arquivo

| Arquivo | Conteúdo | Data da captura |
|---|---|---|
| [html.pdf](html.pdf) | Página HTML salva (PDF) | 2 de novembro de 2026 |
| [screenshots.pdf](screenshots.pdf) | Capturas de tela (PDF) | 2 de novembro de 2026 |

- **Endereço capturado:** `cloudflare.com`
- **Observações:** Foi capturada a página inicial (cloudflare.com).

Os arquivos de evidência são capturas do próprio mantenedor; endereços, datas e observações acima foram lidos diretamente deles.

## 9. Símbolo

<img src="../../../assets/logos/surface/WEB-059.png" alt="Cloudflare" height="64">

- Logotipo vetorial da coleção aberta de ícones SVG Logos (conjunto `logos` do Iconify, CC0), ícone `cloudflare-icon`.
- Fonte vetorial: [`svg/WEB-059.svg`](../../../assets/logos/surface/svg/WEB-059.svg) · imagem: [`WEB-059.png`](../../../assets/logos/surface/WEB-059.png).
- O nome e o logotipo Cloudflare são marcas de seus respectivos titulares. São reproduzidos aqui apenas para identificar o site, em um projeto educativo e não comercial; seu uso não implica endosso nem vínculo.

## 10. Metodologia e limitações

Este documento foi escrito para o WebAtlas 1.4 a partir de dois tipos de fonte: os arquivos de evidência guardados nesta pasta e informações públicas e gerais sobre a organização (site oficial e páginas institucionais, referências enciclopédicas e notícias amplamente divulgadas). Datas, números, proprietários e dirigentes são os conhecidos quando o documento foi escrito e podem mudar; quando algo não pôde ser confirmado pela evidência, o texto diz isso. O documento é educativo: não é aconselhamento jurídico ou financeiro e não endossa o serviço.

## 11. Documentos relacionados

- [Ficha do site (README)](README.md)
- [Catálogo da Surface Web](../../README.md)
- [Relatório da Surface Web v1.4](../../../Updates/1.4/Reports/Relatorio_Surface_Web_v1.4_PT-BR.md)
- [Relatório de Símbolos e Correções v1.4](../../../Updates/1.4/Reports/Relatorio_Simbolos_e_Correcoes_v1.4_PT-BR.md)
- [Mapa da Surface Web v1.4](../../../Updates/1.4/Map/Surface%20Map)
- [Mapa Completo da Web v1.4](../../../Updates/1.4/Map/Complete%20Map)

---

<sub>Parte do projeto <a href="../../../README.md">WebAtlas</a> · Documentação de site da Surface Web v1.4 · Uso educativo · Os logotipos são marcas de seus titulares e aparecem apenas para identificação.</sub>
