# AGENTS.md

## Visão geral
- Projeto de página única: todo o app está em `index.html` (HTML, CSS e JS inline).
- Não há `package.json`, build, lint ou testes. Não invente scripts nem dependências.
- Tailwind CSS e Google Fonts (Inter) são carregados via CDN; a página precisa de internet para renderizar corretamente.

## Subir localmente
```sh
python3 -m http.server 8000
```
Acesse em `http://localhost:8000`.

## Convenções
- Código e comentários em português do Brasil.
- Estilos usam classes Tailwind e utilitários customizados no `<style>`; cores via `theme.extend.colors.ios`.
- Lógica da calculadora em `state` + funções `handle*` no `<script>` final.
- Comportamento PWA: metatags para iOS/Android; as linhas do ícone da home screen estão comentadas em `index.html` aguardando o arquivo de ícone.
