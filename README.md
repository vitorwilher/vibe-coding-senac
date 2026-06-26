# Vibe Coding para Instrutores — Senac RJ

Material da **cápsula de 2 horas "Vibe Coding para Instrutores"**, derivada da curadoria do Senac RJ no **Web Summit Rio 2026**. A cápsula ensina o instrutor não a *usar* a IA, mas a **dirigir** a IA — especificar, avaliar e governar o que a máquina constrói.

**Página publicada:** https://vitorwilher.github.io/vibe-coding-senac/

## O que tem aqui

| Arquivo | O que é |
|---|---|
| [`index.html`](index.html) | **Termômetro de Feedback** — o projeto construído ao vivo na cápsula: um classificador de sentimento das avaliações de alunos. É a página inicial do site. |
| [`slides.html`](slides.html) | Os **slides** da cápsula (reveal.js): setup básico + projeto ao vivo seguindo a metodologia CRISP-DM. |
| `images/` | Logo combinada Senac + Web Summit. |

## O projeto: Termômetro de Feedback

Cole avaliações de alunos (uma por linha) e o app classifica cada uma como **Positivo**, **Neutro** ou **Negativo**, com um resumo visual. Ele tem dois modos:

- **Modo demo (léxico)** — roda 100% offline, com uma lista de palavras simples. Não precisa de nada. Serve de propósito didático: mostra **onde as regras fixas falham** (ironia, gíria, negação) e por que se recorre a uma IA.
- **Modo IA (Claude)** — classifica com o modelo `claude-opus-4-8`, chamando a API da Anthropic **direto do navegador**.

### Como o modo IA funciona (e a questão da chave)

Como o site é estático (GitHub Pages), não há servidor para guardar uma chave de API. O app chama a API da Anthropic direto do navegador, usando o cabeçalho `anthropic-dangerous-direct-browser-access: true`. Por isso:

- **Você cola a sua própria chave** da API do Claude (pegue em [console.anthropic.com](https://console.anthropic.com/)).
- A chave fica **apenas no seu navegador** (`localStorage`) — nunca é enviada a lugar nenhum além da própria API da Anthropic, e **não está no código** deste repositório.
- Como a chave fica exposta no lado do cliente, **use uma chave de teste**, com limite baixo — não a chave de produção.

> A separação dev × produção, a gestão de chaves e a avaliação do resultado são, justamente, o conteúdo da cápsula: *"a pergunta não é mais se conseguimos construir; é se podemos confiar no que foi construído."*

## CRISP-DM: o método por trás do app

O projeto foi construído ao vivo seguindo as seis fases do **CRISP-DM**:

1. **Entendimento do negócio** — ler o humor da turma cedo para agir antes da evasão.
2. **Entendimento dos dados** — avaliações em texto livre, uma por linha.
3. **Preparação dos dados** — limpar e remover dados sensíveis antes de classificar.
4. **Modelagem** — o *vibe coding*: pedir o app à IA e classificar com ela.
5. **Avaliação** — testar com ironia e gíria; comparar o modo léxico com o modo IA para ver onde cada um erra.
6. **Implantação** — publicar no ar (esta página).

## Rodar localmente

É um site estático, sem build. Basta abrir o `index.html` no navegador (ou servir a pasta):

```bash
python -m http.server 8000
# abra http://localhost:8000
```

## Créditos

Projeto da **Cápsula Vibe Coding para Instrutores** — Vitor Wilher, a partir da curadoria do Senac RJ no Web Summit Rio 2026. Identidade visual derivada do e-book institucional do evento.
