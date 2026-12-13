# app-info Specification

## Purpose

Permite que qualquer pessoa identifique o desenvolvedor e a versão da calculadora a partir da própria interface, sem depender de arquivos do repositório.

## Requirements

### Requirement: Ícone de informação acessível
A interface SHALL exibir um botão de informação visível em mobile e desktop, posicionado acima do visor, que identifica a ação de abrir as informações do app. Em dispositivos iOS, o botão SHALL permanecer dentro da área segura, sem ficar coberto pela status bar, notch ou ilha dinâmica.

#### Scenario: Ícone visível nas duas larguras
- **WHEN** a página é carregada em tela mobile ou desktop
- **THEN** o botão de informação é exibido acima do visor

#### Scenario: Ícone visível no iPhone com status bar translúcida
- **WHEN** o app é aberto em um iPhone a partir da tela inicial, com status bar translúcida e recorte de tela
- **THEN** o botão de informação é exibido abaixo da status bar/notch, sem sobreposição
- **AND** o rodapé da calculadora permanece dentro da área segura, acima do indicador de home

#### Scenario: Acionamento por toque ou teclado
- **WHEN** a pessoa toca no botão de informação ou o aciona pelo teclado
- **THEN** o painel de informações do app é aberto

#### Scenario: Rótulo acessível
- **WHEN** um leitor de tela foca o botão de informação
- **THEN** ele anuncia um nome acessível que descreve a ação, sem depender apenas de um símbolo visual

### Requirement: Painel com desenvolvedor e versão
Ao abrir, o app SHALL exibir um painel de informações contendo o nome do desenvolvedor e a versão atual da calculadora, com valores legíveis e sem truncamento.

#### Scenario: Conteúdo do painel
- **WHEN** o painel de informações é aberto
- **THEN** ele mostra o nome do desenvolvedor e a versão da calculadora

#### Scenario: Versão consistente
- **WHEN** a versão da calculadora é atualizada no app
- **THEN** o painel passa a exibir a nova versão sem exigir edição em mais de um lugar

### Requirement: Fechamento do painel
O painel SHALL poder ser fechado pela pessoa usuária, devolvendo o foco à calculadora sem alterar o estado do cálculo.

#### Scenario: Fechamento por botão ou fundo
- **WHEN** o painel está aberto e a pessoa aciona o botão de fechar ou toca fora dele
- **THEN** o painel é fechado

#### Scenario: Fechamento por teclado
- **WHEN** o painel está aberto e a pessoa pressiona Escape
- **THEN** o painel é fechado

#### Scenario: Cálculo preservado
- **WHEN** o painel é aberto e fechado durante um cálculo em andamento
- **THEN** o visor e o estado da operação permanecem inalterados
