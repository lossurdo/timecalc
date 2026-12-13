# Proposal

## Why

No iPhone, ao abrir o app pela tela inicial (PWA standalone com status bar translúcida), o botão de informação (`ⓘ`) fica parcial ou totalmente escondido atrás da status bar/notch. O container principal ocupa `100dvh` dentro de um `body` que já aplica a área segura como padding e centraliza o conteúdo, então o topo do app sobe para baixo da status bar. Na web/desktop o ícone aparece bem, mas o requisito de "ícone visível" não se sustenta no dispositivo real.

## What Changes

- Corrigir a altura do container principal para preencher exatamente a área segura: `100dvh` menos `env(safe-area-inset-top)` e `env(safe-area-inset-bottom)` no mobile.
- Manter a altura fixa de `820px` no desktop (a partir de `640px`), sem alterar o visual atual.
- Garantir que o botão `ⓘ` (e o restante da interface) comece abaixo da status bar/notch no iPhone.
- Não alterar cálculo, painel "Sobre", acessibilidade, PWA ou ícones.

## Capabilities

### New Capabilities

(nenhuma)

### Modified Capabilities

- `app-info`: o requisito do ícone de informação passa a exigir que ele permaneça visível dentro da área segura, fora da status bar/notch em dispositivos iOS.

## Impact

- `index.html`: novo utilitário `.app-shell` no `<style>` e troca de `h-[100dvh] sm:h-[820px]` por `app-shell` no `<main>`.
- Sem novas dependências, sem mudanças de build, deploy, PWA ou `icons/`.
