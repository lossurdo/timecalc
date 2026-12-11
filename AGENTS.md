# AGENTS.md

## Visão geral
- Projeto de página única: todo o app está em `index.html` (HTML, CSS e JS inline).
- Não há `package.json`, build, lint ou testes. Não invente scripts nem dependências.
- Tailwind CSS e Google Fonts (Inter) são carregados via CDN; a página precisa de internet para renderizar corretamente.

## Subir localmente
```sh
python3 -m http.server 8000
```
Acesse em `http://localhost:8000`. Este projeto não usa Wrangler/npx localmente.

## Cloudflare
- Deploy: Cloudflare Workers com Static Assets, configurado em `wrangler.jsonc`.
- O diretório de assets é a raiz (`.`); `index.html` é servido em `/`.
- `.assetsignore` remove do upload arquivos que não são públicos (ex.: `AGENTS.md`, `LICENSE`, `wrangler.jsonc`). Ao adicionar arquivos de controle, inclua-os lá.
- A publicação é feita pelo Cloudflare Workers Builds (integração com o Git), sem execução local de Wrangler.
- Configuração no painel do Workers Builds: comando de build vazio e comando de deploy `npx wrangler deploy`.
- Não há `package.json`: o Wrangler é resolvido pelo ambiente de build da Cloudflare.

## Convenções
- Código e comentários em português do Brasil.
- Estilos usam classes Tailwind e utilitários customizados no `<style>`; cores via `theme.extend.colors.ios`.
- Lógica da calculadora em `state` + funções `handle*` no `<script>` final.
- Comportamento PWA: metatags para iOS/Android; as linhas do ícone da home screen estão comentadas em `index.html` aguardando o arquivo de ícone.
- Arquivos novos de ícone devem ficar na raiz e ser referenciados descomentando as linhas correspondentes em `index.html`.
