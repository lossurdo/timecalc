# Design

## Context

Ver `proposal.md` — Why. O app é uma única página (`index.html`) com HTML, CSS e JS inline. A barra superior atual (`index.html:109`) é decorativa e só aparece no desktop, então não serve como ponto de entrada compartilhado entre mobile e desktop. Não há `package.json`, build ou fonte de versão existente. O desenvolvimento é feito em português do Brasil.

## Goals / Non-Goals

**Goals:**
- Ponto de entrada único e visível em mobile e desktop.
- Nome do desenvolvedor e versão em um único lugar do código.
- Painel acessível e não intrusivo, sem alterar o cálculo.

**Non-Goals:**
- Adicionar links externos, e-mail ou redes sociais no painel.
- Introduzir build, dependências ou automação de versão a partir do Git.
- Alterar metatags, PWA ou ícones.

## Decisions

**Entrada: botão próprio entre a barra decorativa e o visor.**
Colocar o botão `ⓘ` em uma linha própria, alinhada à direita, logo acima da área do visor (`index.html:122`). Alternativas: usar a barra superior decorativa (descartada por ser `hidden sm:flex`), colocar no rodapé junto ao home indicator (descartado por disputar espaço com o teclado em telas pequenas) e usar apenas `title` no logo (descartado por não funcionar por toque).

**Painel: modal fixo com backdrop, fora do fluxo da calculadora.**
Inserir o markup do painel como filho de `<main>`, oculto via classe e controlado por funções `handleOpenAbout()` / `handleCloseAbout()`. Alternativa: navegação para outra tela (descartada por complexidade desnecessária em página única).

**Versão: constante `APP_VERSION` no script final.**
Definir `const APP_VERSION = '1.0.0'` e `const APP_DEVELOPER = 'Rafael Lossurdo'` junto ao `state`, e preencher o painel via `textContent` na inicialização. Alternativa: duplicar o texto no HTML (descartada por permitir divergência). Como não há build, subir a versão é uma edição manual nessa constante.

**Acessibilidade: `role="dialog"` com `aria-modal`, rótulo e foco gerenciado.**
Focar o botão de fechar ao abrir e devolver o foco ao botão de informação ao fechar. Fechar por botão, clique no backdrop e Escape. Alternativa: atributo `hidden` simples sem gestão de foco (descartada por pior experiência com teclado e leitor de tela).

## Risks / Trade-offs

- [A linha do ícone consome altura vertical em telas pequenas] → usar botão compacto e integrá-lo à linha superior existente do visor, reduzindo padding quando necessário.
- [Versão manual pode divergir do código] → manter a constante única e incluir a atualização da versão na checklist de release em `tasks.md`.
- [Backdrop sobre o teclado pode capturar toques acidentais] → o painel cobre a tela apenas enquanto aberto e o fechamento por toque fora é explícito.
