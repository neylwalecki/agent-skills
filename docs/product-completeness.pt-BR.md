# Completude de produto

[Voltar à coleção](../README.pt-BR.md) · [Skill instalável em inglês](../skills/product-completeness/SKILL.md)

A skill instalável mantém o nome `product-completeness`. Avalie se uma funcionalidade ou jornada operacional entrega as capacidades prometidas, incluindo correção e retomada. Use em planos de funcionalidades, revisões de aceite e avaliações de conclusão. Para acabamento visual isolado, faça uma revisão focada na interface.

Responda e produza conteúdo no idioma do projeto. Se o projeto não definir um idioma, use o da pessoa. Respeite pedidos explícitos de idioma. Preserve código, identificadores e convenções obrigatórias dos arquivos.

## Defina a entrega prometida

Leia o pedido, as decisões pertinentes de produto e a implementação ou o plano existente. Descreva a pessoa, o ponto de partida, o resultado esperado e os limites com o vocabulário de quem executa o trabalho. Separe compromissos explícitos de suposições. Pergunte apenas quando uma escolha pendente alterar materialmente a entrega prometida.

## Percorra o trabalho

1. Escolha um caso representativo e reconhecível e indique o registro ou resultado final esperado. Identifique a entrada habitual e o ponto em que uma escolha passa a ter consequências.
2. Acompanhe as ações necessárias entre telas, serviços e papéis. Quando pertinente, mude uma decisão no meio do caminho, volte da revisão ou retome após uma interrupção. Confira se as escolhas válidas são preservadas e se o resultado final reflete a correção.
3. Confira as capacidades exigidas pela entrega prometida. Criar e editar, por exemplo, requer validação e persistência, enquanto ações sobre o ciclo de vida podem exigir permissões, confirmação e registro de auditoria. Verifique estados vazio, de carregamento, falha e acesso negado quando afetarem a tarefa. Inclua uso por teclado e em tela estreita quando aplicável.
4. Compare o resultado com a entrega prometida. Registre ações ausentes, perda de contexto, compromissos prematuros e lacunas na recuperação. Distinga capacidades completas, parciais, somente de leitura, adiadas, fora do escopo e desconhecidas. Um adiamento precisa de motivo, indicação do que continua utilizável e local de acompanhamento.

## Evidência e entrega

Use um relato curto da jornada para um único fluxo. Para várias capacidades independentes, use uma tabela compacta com entrega prometida, ação, evidência, situação e próximo passo. Identifique a evidência como inspeção de código, teste automatizado, percurso na interface renderizada ou observação de uma pessoa do público-alvo usando o produto. Indique o que não foi possível verificar. Um percurso feito por um agente não demonstra como uma pessoa do público-alvo executa a tarefa.

No planejamento, transforme lacunas em critérios de aceite. Na revisão, relate os achados e seus impactos. Implemente correções apenas quando solicitadas e dentro do ambiente autorizado. Use dados de teste e evite compromissos reais. Declare a conclusão apenas para o escopo sustentado pelas evidências.

## Exemplo

Uma central fictícia de equipamentos permite reservar um projetor. A pessoa escolhe a sala, altera a data na revisão e salva. Se a reserva salva mantiver a primeira data, relate a falha na correção e confira a mesma reserva após a mudança. Uma lista de reservas funcional, por si só, não comprova que a edição funciona.
