# Tasks

## 1. Container e área segura

- [ ] 1.1 Adicionar o utilitário `.app-shell` no `<style>` com `height: calc(100dvh - env(safe-area-inset-top) - env(safe-area-inset-bottom))` e breakpoint `@media (min-width: 640px)` com `height: 820px`; verificar no DevTools que a regra é aplicada ao `<main>`
- [ ] 1.2 Trocar `h-[100dvh] sm:h-[820px]` do `<main>` por `app-shell`; verificar que o desktop mantém 820px e o mobile preenche a altura menos os insets

## 2. Verificação no iPhone

- [ ] 2.1 Abrir o app em um iPhone pela tela inicial e confirmar que o botão `ⓘ` fica abaixo da status bar/notch e acima do visor; confirmar que o rodapé/teclado não é cortado pelo home indicator
- [ ] 2.2 Testar em viewport mobile no navegador (`python3 -m http.server 8000`) e no desktop, confirmando que o layout e o painel "Sobre" continuam iguais e sem erros no console

## 3. Verificação final

- [ ] 3.1 Revisar contra `specs/app-info/spec.md` e confirmar que o cenário "Ícone visível no iPhone com status bar translúcida" está coberto

## Workflow follow-up

- Arquivar a mudança após a revisão do projeto.
