# Interface Floot no Netlify — 10/11/2026

O responsável escolheu levar ao Netlify a versão simples do seu projeto Floot `Sala de Avaliação | Panobianco` (121890e9-ec9b-4ed5-a77f-4cc4cceab272, versão consultada 1794342904114), preservando sua aparência e organização. O projeto Floot original foi somente consultado e permanece inalterado.

Interface portada: cores e composição de base.css e pages/_index.module.css, DM Sans e Barlow Condensed, barra lateral escura, fundo claro, indicadores, navegação semanal, lista de horários, reservas e vendas. Logomarcas originais da unidade continuam presentes. Login agora é um cartão simples; após autenticar, a tela inicial é Agenda da sala. No celular, navegação inferior funcional e menu Mais mantêm todos os módulos acessíveis. Recursos adicionais (escalas, permutas, visão geral, auditoria e conta) ficam em Mais opções, respeitando o perfil.

A agenda original do Floot é um protótipo visual com dados em memória; os cadastros nesta versão continuam usando a API Netlify/Supabase persistente existente. Não foram copiados os horários, nomes demonstrativos ou a data fixa do protótipo. A semana começa na data atual, respeita o mês vigente e mostra os dados da unidade e sala selecionadas. Horários sem reserva não prometem elegibilidade: consultar e confirmar revalida regras no servidor. Sobreposições e bloqueios já registrados ficam sinalizados. Os indicadores usam dados reais da demonstração, sem gerar reservas novas.

Vendas mantém o preço e a duração configurados no banco, conciliação Pix e devoluções manuais, com alteração de políticas somente para administrador e exportação somente para admin/gerência. As permissões e o backend não foram afrouxados para reproduzir o protótipo visual.

As fontes são hospedadas localmente, obtidas do Google Fonts com licenças SIL OFL em web/assets/fonts. Os PNG originais não foram alterados. A fotografia de academia e o layout promocional anterior deixam de ser utilizados.

Validação: TypeScript estrito e sintaxe JS; testes do gateway; teste Chromium/Playwright da navegação desktop e celular, filtros de data, horário pré-preenchido no formulário, consulta real de disponibilidade no servidor, agendamentos, profissionais, vendas e logout. A recusa de Platinum fora da sexta-feira foi confirmada. Nenhuma cobrança ou transferência real foi executada. As limitações funcionais anteriores em STATUS.md permanecem vigentes.
