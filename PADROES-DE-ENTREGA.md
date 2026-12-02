---
title: Padrões de entrega deste repositório
date: 2026-12-02
status: active
tags: [fit-cultural, padroes, git, pr]
---

# Padrões de entrega deste repositório

> [!tip] TL;DR
> Doc para **quem vai revisar** a Fase 1. Aqui estão os padrões usados no Git/PR e na montagem do `GUIA-DA-LIA.md` — inclusive o motivo da branch ser o nome de quem entrega: facilitar a identificação de quem revisar.

## Público

Este doc é para o **revisor** da Fase 1 do fit cultural. Ele explica como a entrega foi organizada, para que a leitura do PR e do guia seja direta.

## Por que esses padrões

- **Reduzir ruído na revisão** — o revisor abre o PR e sabe, sem perguntar, de quem é e o que mudou.
- **Identificação imediata** — branch, título e commits respondem "quem" e "o quê" sem contexto extra.
- **Histórico legível** — cada commit conta uma mudança; o diff do PR é fácil de seguir.

## Padrão da branch: o nome de quem entrega

| Regra | Exemplo |
|---|---|
| Branch = `firstname-lastname` em kebab-case | `cauan-lagrotta` |
| Uma branch por entrega / por PR | `cauan-lagrotta` → `main` |
| Entrega via PR, não push direto em `main` | PR #2 |

**Justificativa:** a branch leva o nome de quem entrega de propósito — **quero facilitar o lado de quem vai revisar, para que seja fácil a minha identificação**. Com o nome na branch, o revisor:

1. identifica na hora de quem é a entrega, sem abrir o PR;
2. separa entregas sem depender de histórico de commits;
3. rastreia a branch na lista e no fluxo de PRs.

> [!note]
> O nome na branch é **identificação de entrega**, não alteração de autoria. Os commits continuam com o autor real no Git.

## Padrão de commit

Formato convencional, imperativo, em inglês:

```text
<tipo>: <descrição no imperativo>
```

| Tipo | Quando usar |
|---|---|
| `docs` | documentação / respostas em Markdown |
| `feat` | conteúdo novo |
| `fix` | correção |
| `test` | testes |
| `chore` | manutenção sem efeito no conteúdo avaliado |

Exemplo real:

```text
docs: adiciona respostas do GUIA-DA-LIA
```

## Padrão de PR

| Campo | Padrão | Por quê |
|---|---|---|
| **Base** | `main` | entrega sempre contra a branch default do avaliador |
| **Head** | `nome`:branch | identificação imediata de quem abriu |
| **Título** | `<tipo>: <resumo>` | mesmo formato do commit; escaneável na lista |
| **Corpo** | o que mudou + estrutura | revisor não precisa adivinhar o escopo |
| **Escopo** | 1 entrega por PR | diff limpo; feedback direto no que importa |

## Padrões do `GUIA-DA-LIA.md`

O guia foi montado seguindo o `readme.md`, para o revisor conseguir navegar sem adivinhar:

| Padrão | Como está no arquivo |
|---|---|
| **5 situações, na ordem do readme** | Situação 1 (A chegada) até 5 (O time), separadas por `---` |
| **3 perguntas por situação** | 15 respostas no total (`1.1`…`5.3` na fonte de trabalho) |
| **Título da pergunta como `###`** | o revisor faz scan pelos títulos e cai na resposta certa |
| **Enunciado da situação acima da resposta** | contexto à vista; não é preciso voltar ao readme |
| **Resposta em 3–6 linhas** | limite pedido no readme, um bloco por pergunta |
| **Frase de abertura em itálico no topo** | diz o que é o arquivo em uma linha |
| **Semântica nos títulos** | pergunta → "Por que…" → conselho/experiência pessoal, na mesma ordem do readme |

Estrutura visual (uma situação):

```text
## Situação N: <nome>
<enunciado>

### 1. <pergunta do readme>
<resposta>

### 2. <pergunta do readme>
<resposta>

### 3. <pergunta do readme>
<resposta>
```

## Fluxo resumido

```text
main (default do avaliador)
  ↑ PR
branch firstname-lastname  →  commit <tipo>: <descrição>  →  PR com corpo claro
```

## Referências

- `readme.md` — regras do processo e das 5 situações da Lia
- `GUIA-DA-LIA.md` — entregável da Fase 1
