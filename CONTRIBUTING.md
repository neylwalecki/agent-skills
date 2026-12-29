# Adding a skill

## Language and packaging

- Publish one installable folder per skill at `skills/<name>/`. Write the canonical `SKILL.md` in English. Keep the same skill name across languages.
- Include this instruction in each skill, adapted to its outputs.

  > Follow the project's language for responses and generated content. If the project has no language preference, use the user's language. Honor explicit language requests. Preserve code, identifiers and required file conventions.

- Keep the English and Brazilian Portuguese READMEs in sync, including the multilingual notice, examples and installation instructions. Provide a full Brazilian Portuguese translation of the workflow in `docs/<name>.pt-BR.md`. Link both versions. Keep translations outside the installable folder.
- Before publishing, verify that the installer lists the skill once. Try it in English and Brazilian Portuguese. Check that a Portuguese project with an English prompt produces Portuguese output by default, and that a project with no language preference follows the user. Use fictional examples and inspect any saved files.

## Como incluir uma skill

- Publique uma única pasta instalável por skill em `skills/<nome>/`. Escreva o `SKILL.md` original em inglês e mantenha o mesmo nome em todos os idiomas.
- Oriente a skill a responder e produzir conteúdo no idioma do projeto. Se o projeto não definir um idioma, use o da pessoa. Respeite pedidos explícitos de idioma e preserve código, identificadores e convenções obrigatórias dos arquivos.
- Mantenha os dois READMEs alinhados, inclusive o aviso sobre idiomas, os exemplos e as instruções de instalação. Traduza o procedimento completo em `docs/<nome>.pt-BR.md`, fora da pasta instalável. Inclua links para as duas versões.
- Antes de publicar, confira se o instalador lista a skill uma única vez. Teste em inglês e português brasileiro. Em um projeto em português, um pedido em inglês deve gerar uma resposta em português por padrão. Sem idioma definido no projeto, a skill deve acompanhar o idioma da pessoa. Use exemplos fictícios e confira os arquivos salvos.
