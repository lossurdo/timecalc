# Proposal

## Why

O app não expõe autoria nem versão em nenhum lugar da interface. Quem usa não consegue identificar quem desenvolveu nem qual versão está rodando, o que também dificulta relatar problemas e confirmar se uma correção já chegou.

## What Changes

- Adicionar um ícone de informação (`ⓘ`) na interface da calculadora, posicionado acima do visor e visível em mobile e desktop.
- Ao tocar/acionar o ícone, abrir um painel "Sobre" com o nome do desenvolvedor (Rafael Lossurdo) e a versão atual da calculadora.
- Definir a versão em uma única constante no JavaScript (`1.0.0` como versão inicial), exibida no painel.
- Garantir acessibilidade: o ícone é um botão real com rótulo acessível, operável por toque e teclado, e o painel pode ser fechado por botão de fechar, toque fora e tecla Escape.
- Não alterar o comportamento de cálculo existente.

## Capabilities

### New Capabilities

- `app-info`: superfície de informações do app que exibe desenvolvedor e versão a partir de um ponto único de configuração.

### Modified Capabilities

(nenhuma)

## Impact

- `index.html`: novo botão de informação, painel "Sobre" e constante de versão no script final.
- Sem novas dependências, sem mudanças de build, deploy ou PWA.
- `icons/` e metatags permanecem inalterados.
