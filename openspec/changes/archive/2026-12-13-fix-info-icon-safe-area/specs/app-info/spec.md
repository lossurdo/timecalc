# Spec Delta

## MODIFIED Requirements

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
