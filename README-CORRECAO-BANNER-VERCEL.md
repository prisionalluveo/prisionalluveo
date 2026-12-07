# Correção do banner — GSTI Prisional

## O que foi corrigido
- O `index.html` apontava para `assets/gsti-prisional-hero.webp`, arquivo que não existia no repositório.
- A imagem existente foi copiada para `assets/banner-hospital-prisional.jpg`.
- O caminho da imagem no `index.html` foi atualizado para corresponder ao arquivo.

## Como aplicar sem substituir o projeto inteiro
No GitHub, envie/substitua somente:
1. `index.html` na raiz do repositório.
2. `assets/banner-hospital-prisional.jpg` (crie a pasta `assets` se necessário).

Não é necessário usar `GstiHeroBanner.vue`: o site atual é HTML/CSS/JavaScript puro. O componente Vue não é utilizado pelo `index.html`.

## Sobre o erro 404 da Vercel
A correção do caminho da imagem resolve o banner quebrado, mas não explica sozinha um 404 na raiz do domínio.
Se `https://gsti-prisional.vercel.app/` continuar exibindo 404 após o deploy, confira no projeto Vercel:
- Root Directory: `./` (raiz do repositório, onde está `index.html`).
- Framework Preset: `Other`.
- Build Command: vazio / sem comando de build.
- Output Directory: `.` (raiz do projeto), se a tela de configuração solicitar esse campo.
- Confirme que o domínio `gsti-prisional.vercel.app` está associado a este projeto e que o último deployment da branch `main` está como Production.

Não altere configurações do Supabase nem execute migrações de banco para resolver esse problema.
