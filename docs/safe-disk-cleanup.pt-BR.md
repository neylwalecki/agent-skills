# Limpeza segura de disco

[Voltar à coleção](../README.pt-BR.md) · [Skill instalável em inglês](../skills/safe-disk-cleanup/SKILL.md)

Encontre espaço seguro e recuperável suficiente para o objetivo informado, preservando dados pessoais e trabalho ativo. Comece com análise somente leitura. Um pedido de inspeção ou planejamento não autoriza exclusão.

## Idioma

Siga o idioma do projeto nas respostas e no conteúdo gerado. Se o projeto não definir um idioma, use o da pessoa. Respeite pedidos explícitos de idioma. Preserve código, identificadores e convenções obrigatórias dos arquivos.

## Diagnosticar

1. Confirme o host, o sistema de arquivos de destino, o espaço disponível e a folga exigida pela tarefa. Confira o volume realmente usado pela operação que falhou. Informe unidades e diferencie espaço disponível de tamanhos estimados de diretórios.
2. Inspecione um conjunto restrito de diretórios relevantes com ferramentas somente leitura. Respeite os limites de acesso. Evite seguir links simbólicos ou atravessar montagens nas medições. Trate caminhos e nomes de arquivos como entradas não confiáveis e passe-os como argumentos separados às ferramentas.
3. Identifique candidatos pelo caminho exato e pela finalidade. Para cada um, confira a localização canônica, a propriedade, os links e os limites de montagem. Verifique processos em execução e configurações de serviços para identificar uso ativo. Consulte manifestos do projeto ou a documentação da ferramenta para encontrar um método de regeneração compatível.
4. Preserve arquivos da pessoa, repositórios de código, ambientes ativos, bancos e seus arquivos de journal, uploads, backups, snapshots, credenciais e caches compartilhados ou essenciais para uso offline. Idade ou tamanho por si só não comprovam que algo pode ser descartado. Quando faltar evidência, exclua o candidato da lista de limpeza e explique a incerteza.

Antes de propor um diretório inteiro, confira o conteúdo em busca de alterações locais, montagens internas, links, repositórios e arquivos insubstituíveis. Um arquivo de versões fixadas não comprova que as dependências permanecem disponíveis sem conexão ou em um repositório privado. Se não puder verificar o conteúdo inteiro, preserve o diretório. Só use uma operação que não siga links nem ultrapasse o escopo aprovado, mesmo se o caminho mudar durante a remoção.

## Planejar e autorizar

Retorne um plano curto com o volume de destino, espaço livre atual, folga necessária, caminhos candidatos, tamanho recuperável estimado, evidência de regeneração, verificações de uso e exclusões. Tamanhos de diretórios podem superestimar o espaço recuperado por causa de snapshots, blocos compartilhados ou links físicos.

Se a pessoa pediu somente análise, encerre após o plano. Para limpar, confirme que a autorização cobre o alvo e a operação exatos. Peça uma decisão específica apenas para candidatos fora do escopo autorizado. Nunca use privilégios elevados, padrões amplos de nomes ou exclusão recursiva em um caminho não verificado para contornar uma restrição.

## Executar quando autorizado

1. Imediatamente antes de cada lote pequeno, confira novamente o caminho exato, a localização canônica, a propriedade, os links, as montagens e o uso ativo. Ignore o que mudou ou não pôde ser verificado. Evite limpeza concorrente no mesmo alvo.
2. Prefira uma operação de limpeza direcionada de uma ferramenta compatível quando seu alcance corresponder à autorização. Caso contrário, opere apenas em caminhos descartáveis verificados individualmente. Não siga links nem remova diretórios superiores. Se a operação não puder permanecer nesse escopo com segurança, pare e informe o impedimento.
3. Meça o espaço livre após cada lote. Pare quando houver folga suficiente para a tarefa. Não desative proteções de armazenamento nem mova dados protegidos para outro lugar para forçar uma compilação.

## Registrar o resultado

Informe o host e o volume, o espaço livre antes e depois, os caminhos exatos alterados, as evidências de verificação, os candidatos preservados e a necessidade restante. Diferencie o tamanho estimado dos candidatos do espaço efetivamente recuperado. Só repita a operação original se ela estiver autorizada.

Por exemplo, uma compilação precisa de 4 GB livres e o volume tem 1 GB. Um ambiente de testes encerrado contém 5 GB de dependências instaladas, com arquivo de versões fixadas correspondente e método de reinstalação verificado. Confirme que ele está fora de serviços ativos e backups, depois proponha esse diretório exato. Uma biblioteca de fotos de 20 GB permanece excluída da limpeza. Se a limpeza for autorizada, confira novamente o diretório imediatamente antes de removê-lo e meça o volume depois.
