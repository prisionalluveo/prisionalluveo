GSTI PRISIONAL — AJUSTE DA PÁGINA ESCALA DE MANUTENÇÃO

O que foi alterado:
- escala.html: estrutura do formulário organizada em duas colunas para Unidade/Data;
  Técnico e Observação ocupam a largura completa.
- estilo.css: a página Escala passa a aproveitar a largura disponível da janela,
  com margem equilibrada após o menu lateral. O menu expandido não comprime o conteúdo.
- Em telas pequenas, os campos voltam a ficar em uma única coluna.

Como aplicar:
1. Faça backup dos arquivos atuais escala.html e estilo.css.
2. Substitua esses dois arquivos pelos desta pasta, mantendo os caminhos na raiz.
3. Faça commit e aguarde o deploy da Vercel.
4. Atualize a página com Ctrl+F5.

Importante:
- Nenhuma consulta, tabela, regra de autenticação ou operação do Supabase foi alterada.
- IDs dos campos e funções JavaScript foram preservados.
- O pacote contém o repositório completo recebido, com somente escala.html e estilo.css
  modificados, além deste README.
