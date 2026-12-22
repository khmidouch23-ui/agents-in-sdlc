---
title: "Lição 5 - Personalizar e usar uma skill quality-checks"
description: "Explore a skill quality-checks existente, personalize o formato do relatório e use-a para validar a filtragem."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Escrever código é mais do que apenas escrever código. Já conseguimos validar manualmente o funcionamento e usamos arquivos de instruções para garantir que o projeto siga nossos padrões. Mas e os testes, o lint e as demais etapas da integração contínua (CI)?

Para esse tipo de tarefa, **skills de agentes** são a opção mais adequada. Elas ajudam o Copilot a saber como executar operações repetíveis.

Nesta lição, você vai:

- explorar a skill existente `quality-checks`;
- personalizar o formato dos resultados;
- recarregar e executar a skill.

## Cenário

A Tailspin Toys usa a skill `quality-checks` para testes de unidade, lint e verificações de tipos. A equipe quer melhorar o relatório para facilitar a leitura dos resultados.

## Instruções, scripts e recursos

As skills de agentes agrupam instruções reutilizáveis, scripts executáveis e recursos de apoio que o agente carrega sob demanda. No centro, elas são uma pasta chamada com o nome da skill e contêm um arquivo Markdown `SKILL.md`. Esse arquivo tem frontmatter com nome e descrição, uma visão geral do que faz e orientação sobre quando deve ser chamado. A pasta também pode conter subpastas com scripts e outros recursos.

> [!NOTE]
> Pastas e arquivos adicionais não são obrigatórios. A skill `quality-checks` da Tailspin Toys contém apenas `SKILL.md`, pois usa os comandos já existentes no projeto.

As skills podem ficar em `.github/skills` para serem compartilhadas pelo projeto ou em `~/.copilot/skills`.

## Explorar a skill

Vamos explorar a skill criada pela Tailspin Toys para executar testes de unidade, lint e verificações de tipos.

1. Retorne ao codespace e abra `.github/skills/quality-checks/SKILL.md` no editor do Codespaces.
2. Leia os campos `name` e `description` no início. A descrição ajuda o Copilot a reconhecer quando deve chamar a skill.
3. Leia as instruções e observe como elas orientam o processo de testes e lint.
4. Observe que a skill ainda não contém uma seção **Results output formatting**.

## Executar a skill antes de fazer alterações

As skills podem ser chamadas diretamente pelo Copilot CLI ou por linguagem natural. Vamos pedir ao Copilot que execute as três verificações.

1. Retorne à conversa de filtragem no modo Interactive.
2. Use o prompt:

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. Observe o relatório final.

## Personalizar o relatório

Queremos um relatório melhor que indique o que foi executado, se passou ou não e o que as ferramentas realmente informaram.

1. Retorne a `.github/skills/quality-checks/SKILL.md`.
2. Adicione a seguinte seção ao final do arquivo:

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. O arquivo será salvo automaticamente.

## Executar a skill atualizada

Com a alteração feita, vamos ver a skill em ação. O Copilot CLI pode recarregar skills editadas sem reiniciar a conversa.

1. Digite:

   ```plaintext
   /skills reload
   ```

2. Use exatamente o mesmo prompt de antes:

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. Observe o relatório final e compare-o com o primeiro relatório.

## Resumo e próximos passos

Você personalizou e usou uma skill de agente existente. Nesta lição, você:

- explorou a skill `quality-checks` para testes de unidade, lint e verificações de tipos;
- personalizou o formato dos resultados;
- recarregou e executou a skill.

Essa alteração acompanhará a filtragem no PR do recurso. Em seguida, você permitirá que o Copilot interaja diretamente com o site [por meio do servidor MCP do Playwright][next-lesson].

## Mais exemplos de skills

Esses exemplos da comunidade são referências, não tarefas adicionais:

- [Especificação de Agent Skills][skill-spec]
- [Fluxo de contribuição: `make-repo-contribution`][contribution-example]
- [Documentos de requisitos: `prd`][prd-example]
- [Diagramas e script de exportação: `drawio`][drawio-example]
- [Testes no navegador: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
