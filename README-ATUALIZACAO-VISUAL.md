# GSTI Prisional — atualização visual

Esta entrega moderniza a camada visual compartilhada do sistema:
- identidade visual escura em azul-marinho com acentos verde-água;
- navegação responsiva com destaque da página atual;
- cartões, indicadores, formulários, botões e tabelas redesenhados;
- melhor adaptação para celular e tablet;
- metatag viewport adicionada às páginas HTML.

As rotinas de autenticação, consultas, gravações, regras de acesso, tabelas Supabase,
scripts Python e workflows foram preservados. A alteração funcional em `supabaseClient.js`
apenas marca o link da página atual na navegação.

## Publicação
Substitua os arquivos do projeto pelos arquivos desta pasta e publique normalmente
pela integração GitHub/Vercel. Faça primeiro a publicação de homologação, teste login,
perfis técnico/admin e operações de cadastro/edição/exclusão antes de promover para produção.
