# Tasks

## 1. Configuração e estrutura

- [x] 1.1 Adicionar `APP_VERSION = '1.0.0'` e `APP_DEVELOPER = 'Rafael Lossurdo'` junto ao objeto `state` e verificar no console que ambos são acessíveis sem erro

## 2. Interface do ícone e painel

- [x] 2.1 Inserir o botão `ⓘ` acima do visor, visível em mobile e desktop, com `aria-label` descrevendo a ação; verificar que aparece nas duas larguras e é focável por Tab
- [x] 2.2 Criar o markup do painel "Sobre" com `role="dialog"`, `aria-modal`, botão de fechar e espaços para desenvolvedor/versão; verificar que fica oculto no carregamento
- [x] 2.3 Implementar `handleOpenAbout()` e `handleCloseAbout()` preenchendo nome e versão via `textContent`; verificar que o painel mostra "Rafael Lossurdo" e "1.0.0"

## 3. Acessibilidade e interação

- [x] 3.1 Fechar o painel por botão, clique no backdrop e tecla Escape, com foco devolvido ao botão de informação; verificar cada forma de fechamento manualmente
- [x] 3.2 Confirmar que abrir e fechar o painel não altera visor, histórico ou operação em andamento; verificar iniciando um cálculo e reabrindo o painel

## 4. Verificação final

- [x] 4.1 Rodar `python3 -m http.server 8000`, testar em viewport mobile e desktop, e confirmar que nenhum erro aparece no console
- [x] 4.2 Revisar contra `specs/app-info/spec.md` e confirmar que todos os cenários estão cobertos

## Workflow follow-up

- Arquivar a mudança após a revisão do projeto.
