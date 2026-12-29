# Refinamento de interface

[Voltar à coleção](../README.pt-BR.md) · [Skill instalável em inglês](../skills/ui-refinement/SKILL.md)

A skill instalável mantém o nome `ui-refinement`. Refine uma interface existente com melhorias pontuais de apresentação e interação. Use para aprimorar ou revisar telas renderizadas, formulários, navegação e controles, preservando o sistema de design e o fluxo de trabalho do produto.

Responda e produza conteúdo no idioma do projeto. Se o projeto não definir um idioma, use o da pessoa. Respeite pedidos explícitos de idioma. Preserve código, identificadores e convenções obrigatórias dos arquivos.

## Examine a experiência

Identifique o público, a tarefa principal, o sistema de design atual e as restrições. Examine a interface renderizada e os componentes pertinentes quando disponíveis. Use conteúdo representativo e observe onde a pessoa hesita, perde a orientação ou fica sem retorno. Se houver apenas código ou capturas de tela, indique essa limitação.

Escolha mudanças que resolvam dificuldades observadas. Preserve a identidade visual, a densidade de informação e os controles estabelecidos. Prefira componentes e tokens existentes. Um pedido de revisão resulta em achados e mudanças propostas. Implemente somente dentro do escopo solicitado e do ambiente autorizado.

## Refine com intenção

- Torne a hierarquia legível. Dê um lugar claro à ação principal, reúna informações relacionadas e use espaçamento, tipografia e contraste para distinguir níveis. Evite acrescentar contêineres ou decoração sem motivo funcional.
- Torne os estados de interação compreensíveis. Mostre resultados pendentes, confirmados e com falha perto da ação quando isso ajudar. Preserve os valores preenchidos e o foco em caso de erro. Evite envios duplicados quando pertinente. Ofereça desfazer apenas quando a ação puder ser revertida com segurança.
- Facilite o preenchimento. Aceite formatos equivalentes e inequívocos quando o contrato de dados permitir. Explique erros junto ao campo e preserve os valores que têm significado. Preserve as confirmações de ações de impacto e respeite os limites de permissão.
- Use movimento quando ele explicar continuidade ou estado. Mantenha os controles estáveis e ofereça uma experiência com movimento reduzido. Garanta o uso por teclado, toque e tecnologia assistiva, com foco visível.
- Confira o layout nas larguras suportadas com textos longos, conteúdo vazio e estados pertinentes. Mantenha ações importantes fáceis de encontrar sem depender da passagem do ponteiro.

## Verifique e relate

Use dados de teste em ambiente adequado. Evite compras, envios ou notificações reais durante os testes. Se a única maneira de confirmar a gravação criar um compromisso real, pare antes dessa etapa e indique o que ficou sem verificar.

Percorra a tarefa afetada na interface renderizada quando possível, incluindo um erro ou uma correção pertinente. Compare antes e depois nas larguras e nos estados afetados. Confira o resultado persistido quando a mudança envolver salvamento. Execute verificações focadas adequadas à mudança.

Relate as mudanças, as evidências observadas e os limites. Para decisões de design que afetem o uso, registre brevemente a abordagem escolhida, o motivo e qualquer incerteza restante. Evite criar um registro de decisões para alterações triviais. Uma imagem estática, por si só, não comprova a verificação da interação ou da acessibilidade.

## Exemplo

Uma biblioteca fictícia tem um formulário de devolução cujo erro apaga o código do livro lido. Preserve o código, associe a mensagem ao campo e devolva o foco a ele. Confira uma leitura malsucedida seguida de envio corrigido em tela estreita e com teclado. Mantenha a confirmação exigida para uma devolução contestada.
