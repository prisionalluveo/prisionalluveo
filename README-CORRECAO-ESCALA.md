GSTI PRISIONAL — CORREÇÃO DA PÁGINA ESCALA DE MANUTENÇÃO

Este pacote parte do ZIP original enviado e altera somente:
- prisionalluveo-main/escala.html

O que foi feito:
- conteúdo ocupa a área disponível à direita do menu lateral;
- margem e largura recalculam quando o menu lateral expande;
- formulário organizado em duas colunas (Unidade/Data) e campos largos para Técnico/Observação;
- tabela ocupa a largura do painel e recebe rolagem horizontal em telas estreitas;
- em celular, formulário volta para uma coluna.

O CSS foi incluído dentro de escala.html e escopado em .escala-page.
O arquivo estilo.css global não foi alterado. Nenhum outro HTML, script, consulta,
ID de campo, regra de autenticação ou integração Supabase foi alterado.

Aplicação: faça backup e substitua apenas escala.html na raiz publicada do projeto.
Não substitua estilo.css nem os demais arquivos. Faça commit e valide /escala.html.
