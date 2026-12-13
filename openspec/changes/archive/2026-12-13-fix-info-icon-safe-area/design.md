# Design

## Context

Ver `proposal.md` — Why. O app é uma página única (`index.html`) com HTML, CSS e JS inline. No iOS, quando aberto pela tela inicial com `apple-mobile-web-app-status-bar-style=black-translucent` e `viewport-fit=cover`, o conteúdo ocupa a tela inteira e a área segura vem via `env(safe-area-inset-*)`. O `body` já aplica esses insets como `padding-top`/`padding-bottom` e centraliza o conteúdo com `items-center`. O `<main>` usava `h-[100dvh] sm:h-[820px]`.

## Goals / Non-Goals

**Goals:**
- Manter o botão `ⓘ` e o topo do app abaixo da status bar/notch no iPhone.
- Preservar o layout e a altura fixa de `820px` no desktop.
- Não alterar cálculo, painel, foco ou metatags.

**Non-Goals:**
- Redesenhar a barra superior ou mover o ícone de lugar.
- Introduzir build, dependências ou JS de detecção de dispositivo.
- Alterar o comportamento em navegadores sem suporte a `dvh`/`env()` além do fallback natural.

## Decisions

**Causa raiz: `100dvh` estourando a área segura do `body`.**
O `body` tem `min-h-screen` + padding dos insets e `items-center`. O `<main>` com `height: 100dvh` fica maior que a área de conteúdo do `body` (que é `100dvh - insets`) e é centralizado, extrapolando igualmente para cima e para baixo. O topo do `<main>` sobe para `(insetTop - insetBottom) / 2`, ficando sob a status bar/notch — por isso o `ⓘ`, que é o primeiro elemento, some no iPhone mas aparece no desktop.

**Altura do container: `100dvh - insets` no mobile, `820px` no desktop.**
Criar o utilitário `.app-shell` no `<style>` com `height: calc(100dvh - env(safe-area-inset-top) - env(safe-area-inset-bottom))` e, em `@media (min-width: 640px)`, `height: 820px`. Trocar `h-[100dvh] sm:h-[820px]` do `<main>` por `app-shell`. Assim o `<main>` passa a ter exatamente a altura da área de conteúdo do `body`, deixando de ser reposicionado para cima. Com o topo em `insetTop`, o `ⓘ` (com `p-4`/`pt-1`) fica abaixo da status bar. Alternativas: remover o `padding` do `body` e mover os insets para o `<main>` (descartada por exigir mais mudanças e conflitar com as classes `p-4`/`p-6`), ou usar `items-start` no `body` (descartada porque o `100dvh` ainda estouraria o rodapé, cortando o teclado).

**Usar classe CSS dedicada em vez de `h-[calc(...)]` arbitrário do Tailwind.**
Uma classe nomeada evita problemas de parsing de `env()`/`calc()` nos valores arbitrários e deixa o breakpoint explícito, sem depender da ordem de geração dos utilitários do Tailwind via CDN.

## Risks / Trade-offs

- [Navegadores sem `env()` retornam `0` e o cálculo vira `100dvh`] → o comportamento é idêntico ao atual nesses casos; iOS 11.2+ e navegadores modernos suportam `env()`.
- [`100dvh` exige navegador recente] → iOS 15.4+; abaixo disso a regra `height` fica inválida e o `min-h-screen` do `body` mantém o app utilizável.
- [Duplicação da altura entre CSS e breakpoint] → valor único em `.app-shell`, com os dois pontos no mesmo bloco `<style>`.

## Migration Plan

- Alteração local em `index.html`, servida estática; sem migração de dados.
- Rollback: reverter o commit e voltar a classe do `<main>` para `h-[100dvh] sm:h-[820px]`.
