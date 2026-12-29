# Agent Skills

[English](README.md) · **Português do Brasil** · [MIT](LICENSE)

[![skills.sh](https://skills.sh/b/neylwalecki/agent-skills)](https://skills.sh/neylwalecki/agent-skills)

Uma coleção de [skills para agentes de IA](https://agentskills.io/specification) criada por Neyl Walecki. Instale apenas as que quiser usar.

> 🌐 **Suporte a vários idiomas.** As instruções estão em inglês. Cada skill usa o idioma do projeto nas respostas e nos arquivos que gera. Se o projeto não tiver um idioma definido, ela usa o seu. Basta instalar uma vez.

## Escolha uma skill

[Instalação](#instalação) · [Exemplos de uso](#exemplos-de-uso) · [Guia da Learned](#learned) · [Como contribuir](CONTRIBUTING.md#como-incluir-uma-skill)

| Skill | Quando usar |
| --- | --- |
| [`learned`](docs/learned.pt-BR.md) | Transformar uma correção em uma regra revisada do projeto. |
| [`meeting-archive`](docs/meeting-archive.pt-BR.md) | Organizar transcrições, decisões e fontes pendentes em um índice. |
| [`inbox-triage`](docs/inbox-triage.pt-BR.md) | Descobrir quais pedidos ainda exigem resposta depois de conferir as mensagens seguintes. |
| [`product-completeness`](docs/product-completeness.pt-BR.md) | Verificar se a pessoa consegue concluir, corrigir e retomar uma tarefa. |
| [`git-housekeeping`](docs/git-housekeeping.pt-BR.md) | Identificar o que preservar no Git e como dividir mudanças em commits. |
| [`safe-disk-cleanup`](docs/safe-disk-cleanup.pt-BR.md) | Estimar o espaço recuperável e proteger arquivos insubstituíveis. |
| [`design-references`](docs/design-references.pt-BR.md) | Buscar soluções visuais adequadas ao conteúdo disponível. |
| [`ui-refinement`](docs/ui-refinement.pt-BR.md) | Melhorar foco, retorno das ações, tratamento de erros e composição de uma interface. |
| [`creative-review`](docs/creative-review.pt-BR.md) | Avaliar o que o público entende da peça final no tamanho de uso. |
| [`editorial-planning`](docs/editorial-planning.pt-BR.md) | Escolher abordagens distintas e preparar pautas para uma série. |
| [`editorial-review`](docs/editorial-review.pt-BR.md) | Detectar afirmações sem respaldo e repetições em um texto ou em uma série. |

## Instalação

Com Node.js e npm instalados, execute o [Skills CLI](https://github.com/vercel-labs/skills) na pasta do projeto. Liste as skills disponíveis e instale a que quiser pelo nome.

```sh
npx skills add neylwalecki/agent-skills --list
npx skills add neylwalecki/agent-skills --skill learned -a codex
```

Substitua `learned` pelo nome da tabela. Para o Claude Code, troque `codex` por `claude-code`. Para instalar a partir de uma cópia descompactada, substitua `neylwalecki/agent-skills` pelo caminho da pasta que contém este README.

**Instalação manual no Codex.** Copie a pasta inteira da skill escolhida em [skills/](skills) para `.agents/skills/` no projeto. Mantenha as subpastas. A Learned, por exemplo, usa `learned/SKILL.md` e `learned/references/reviews.md`. Se necessário, abra uma nova sessão.

As skills usam as ferramentas e permissões que o agente já tem. Confira o escopo antes de ativar uma rotina, compartilhar dados ou aprovar mudanças.

## Exemplos de uso

No Codex, digite `$nome` para selecionar uma skill instalada. Para experimentar, use dados fictícios. Forneça os documentos, capturas de tela ou acessos ao projeto necessários para cada pedido.

| Experimente pedir | O que observar |
| --- | --- |
| `$meeting-archive` Inclua estas notas no acervo de oficinas. Encontrei a gravação depois. | Uma entrada com fonte e resumo separados e indicação do que falta. |
| `$inbox-triage` Quais mensagens sobre a entrega de sexta ainda dependem de mim? | A resposta que confirma a entrega resolve o pedido anterior. |
| `$product-completeness` Consigo mudar a sala depois de revisar a reserva? | A reserva salva mostra a sala nova e mantém a data. |
| `$git-housekeeping` Quais branches integradas posso remover? Quero só o plano. | Pastas em uso e uploads ignorados pelo Git ficam protegidos. |
| `$safe-disk-cleanup` A compilação exige 6 GB e tenho 2 GB livres. Mostre opções sem apagar nada. | Mesmo com 3 GB de cache recuperável, ainda falta pelo menos 1 GB. |
| `$design-references` Encontre formas de comparar planos de assinatura pelo celular. | Links diretos e o motivo pelo qual cada ideia se aplica aos seus planos. |
| `$ui-refinement` Revise o formulário de compra quando o CEP está incorreto. | A pessoa consegue corrigir o campo sem redigitar o endereço. |
| `$creative-review` Avalie este cartaz de evento no tamanho de um celular. | O que chama atenção primeiro e se a data está legível. |
| `$editorial-planning` Planeje uma série para quem vai alugar o primeiro apartamento. | Cada pauta ajuda em uma decisão diferente, da visita à assinatura. |
| `$editorial-review` Estes artigos ajudam em decisões diferentes? | Sobreposições mesmo quando os títulos e as aberturas são diferentes. |

## Learned

**Quantas vezes você já teve que fazer a mesma correção para o seu agente de IA?**

O agente prepara um convite. Coloca a data, o horário e o nome do local. Você percebe que faltou o endereço, corrige o texto e envia. Na semana seguinte, o próximo convite vem sem endereço de novo.

Com a Learned, você pode transformar essa correção em uma orientação que fica no projeto depois que você a aprova.

> **Você**<br>
> $learned Registre esta correção e sugira um ajuste na lista de verificação. Faltou o endereço de novo. Em eventos presenciais, inclua o endereço completo. Se só tiver o nome do local, me pergunte.
>
> **Learned**<br>
> Registrei a correção no `LEARNED.md`. Sugiro acrescentar esta orientação à lista de verificação de convites no `AGENTS.md`.
>
> *Em eventos presenciais, inclua o endereço completo ou peça essa informação antes de finalizar o convite.*
>
> **Você**<br>
> Aprovado. Inclua essa orientação na lista.
>
> **Learned**<br>
> Atualizei a lista, conferi a alteração e marquei o aprendizado como aplicado.

Na próxima vez que o agente ler a lista e encontrar apenas “Salão das Flores”, saberá que precisa pedir o endereço. Se o evento for on-line, o link da reunião continua suficiente.

**[Instalação](#instalação) · [Experimente](#experimente) · [Como funciona](docs/learned.pt-BR.md)**

### O que mais vale guardar?

| O que aconteceu | O que a Learned sugeriria | Onde aplicar |
| --- | --- | --- |
| A ata diz “Enviar orçamento”, mas ninguém sabe quem ficou de enviar nem quando. | Incluir responsável e prazo em cada ação. Marcar o que faltar como “A confirmar”. | Modelo de ata |
| O botão de finalizar a compra funcionou no computador. No celular, o teclado cobriu o botão. | Testar a compra em uma tela pequena com o teclado aberto antes de aprovar a alteração. | Roteiro de testes da loja |
| Você pediu uma newsletter mais curta nesta semana por causa de um feriado. | Manter o ajuste só nesta edição. Um feriado não justifica encurtar todas as próximas. | Nenhum registro novo |

A Learned consulta primeiro as orientações existentes. Se a regra já estiver documentada, ela mostra onde. Repetir o relato de um mesmo caso não aumenta a contagem de ocorrências.

### Experimente

Abra um projeto de teste no Codex com a Learned instalada e sem orientações prévias sobre convites. Envie os pedidos abaixo um de cada vez. Você pode parar depois do segundo para ver a sugestão sem mudar as instruções do projeto.

**1. Registre uma correção**

```text
$learned Registre um aprendizado para este projeto. Faltou o endereço
no convite. Em eventos presenciais, inclua o endereço completo. Se ele
estiver faltando, me pergunte antes de finalizar o convite.
```

Abra o `LEARNED.md`. A nova entrada aparece como **candidata**. Enquanto aguarda revisão, ela não muda as instruções do agente.

**2. Revise a proposta**

```text
$learned Revise o aprendizado sobre convites. Sugira uma frase para
a seção Convites do AGENTS.md. Mostre o texto sem editar arquivos.
```

Confira o alcance da frase. Do jeito que está escrita, ela faria o agente pedir o endereço físico de um evento on-line?

**3. Aplique a mudança se concordar com a redação**

```text
$learned Aprovo a frase proposta. Inclua somente essa frase na seção
Convites do AGENTS.md. Crie o arquivo ou a seção se necessário.
Confira a alteração e atualize o aprendizado.
```

Abra os dois arquivos. A orientação deve estar no `AGENTS.md`, e o registro no `LEARNED.md` deve indicar onde ela foi aplicada. Para testar o resultado, abra uma nova sessão e peça um convite para uma oficina presencial no Salão das Flores sem informar o endereço.

### Da primeira anotação à revisão semanal

Depois do primeiro registro útil, a Learned pergunta se você quer configurar uma revisão automática. A oferta também vale para projetos que já acumularam pendências sem uma rotina definida.

> Quer configurar uma revisão automática deste projeto toda segunda às 10h, no seu horário local? Você receberia as propostas em particular para decidir o que aplicar.

A pergunta aparece durante o uso da skill. A instalação sozinha não abre uma conversa. Se já houver uma rotina ou preferência pela revisão manual, a Learned respeita essa escolha. Para evitar ofertas repetidas em novas sessões, mantenha a preferência nas instruções do projeto.

**Aprovar a rotina autoriza apenas a revisão.** O relatório mostra as mudanças sugeridas e onde aplicá-las. Depois que você aprovar uma mudança específica, a Learned confere o arquivo atualizado e marca a candidata como promovida. Se ainda não testou o comportamento, ela indica como fazê-lo.

### Revisões opcionais

A mesma skill permite fazer estas revisões sem alterar arquivos.

- **Revisão semanal.** “$learned Prepare um pedido para revisar este projeto toda segunda às 10h de Brasília e me mostrar o resultado aqui em particular.” Teste uma vez e, se quiser repetir, use o agendador de sua preferência. Confira se ele tem acesso ao `LEARNED.md` local.
- **Vários projetos.** “$learned Compare os aprendizados pendentes de ./loja e ./documentacao. Mostre os padrões em comum e separe as decisões por projeto.”
- **Aprendizados esquecidos.** “$learned Procure correções que deixamos de registrar nos dois trechos deste projeto a seguir. Mostre apenas os rascunhos.” Cole somente os trechos que quiser revisar. Se o agente puder consultar o histórico, você também pode autorizar a leitura de conversas específicas e delimitar o projeto e o período. O acesso ao histórico depende do aplicativo. Se o agente não conseguir ler a conversa selecionada, cole os trechos relevantes. Não é preciso exportar todo o histórico.

**Como agendar a revisão semanal.** Nas [tarefas agendadas do Codex](https://developers.openai.com/codex/app/automations/) ou do [Claude Desktop](https://code.claude.com/docs/en/scheduled-tasks), selecione o projeto local que contém a fila. Defina o dia da semana, o horário e o fuso. Use o pedido abaixo em uma tarefa privada, teste com um registro conhecido e confira o primeiro relatório.

```text
Use a skill learned para revisar o LEARNED.md deste projeto em modo de
leitura. Inclua pendências antigas e identifique o que já está coberto.
Para cada proposta, mostre o identificador, a evidência, os limites,
o texto e o destino. Indique fontes indisponíveis e pergunte o que aplicar.
Responda aqui em particular. Não altere arquivos nem aprove propostas.
```

Se a fila estiver fora do Git, uma cópia nova do repositório pode não conter o arquivo. A ausência do arquivo não comprova que a fila está vazia.

[Escopo, evidência e privacidade nas revisões](docs/learned.pt-BR.md#revisões-opcionais)

### Uso contínuo

Para incorporar a captura à rotina, acrescente este parágrafo às instruções do projeto, por exemplo, no `AGENTS.md`.

> Use a skill learned após correções explícitas ou resultados verificados que mudem o trabalho futuro. Consulte primeiro as orientações existentes. Registre ou atualize uma candidata em LEARNED.md apenas quando faltar uma orientação útil em outras ocasiões. Peça aprovação antes de aplicar qualquer proposta.

Para a revisão semanal, experimente pedir `$learned Revise os aprendizados pendentes e mostre o que ainda exige decisão. Mantenha todos os arquivos intactos.`

A instalação não agenda rotinas nem concede acesso a conversas anteriores. A skill guarda os aprendizados nos arquivos do projeto. O modelo de IA não passa por um novo treinamento.

**Privacidade.** Revise as anotações antes de compartilhá-las. Para manter uma fila nova fora do Git nesta máquina, inclua `/LEARNED.md` em `.git/info/exclude` antes do primeiro uso. Isso não afeta os arquivos que o Git já rastreia.

[Procedimento completo em português](docs/learned.pt-BR.md) · [Skill original em inglês](skills/learned/SKILL.md) · [Uso de skills no Codex](https://learn.chatgpt.com/docs/build-skills) · [Licença MIT](LICENSE)
