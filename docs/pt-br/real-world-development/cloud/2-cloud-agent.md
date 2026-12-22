---
title: "Exercício 2 - Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

Provavelmente, poucas organizações — ou nenhuma — não enfrentam dívidas técnicas. Isso pode incluir problemas de segurança não resolvidos, código legado que precisa ser atualizado ou solicitações de recursos deixadas no backlog por falta de tempo. O agente de nuvem do GitHub Copilot foi criado para realizar tarefas como atualizar código e adicionar funcionalidades de forma autônoma. Depois que o agente conclui o trabalho, ele gera um PR em rascunho pronto para revisão de uma pessoa desenvolvedora. Assim, é possível delegar tarefas tediosas e acelerar o desenvolvimento, deixando o foco em itens de maior impacto.

Neste exercício, você explorará o agente de nuvem do Copilot para:

- personalizar o ambiente usado para gerar código;
- garantir que as operações sejam realizadas com segurança;
- entender a importância de issues com escopo claro;
- atribuir issues ao Copilot.

## Cenários

A Tailspin Toys quer resolver parte da dívida técnica acumulada. Os contratados que criaram a primeira versão do site deixaram a documentação em péssimo estado — e, na prática, ela quase não existe. Como primeiro passo, a empresa quer que comentários TSDoc sejam adicionados a todas as funções exportadas do aplicativo.

Além disso, a equipe de design quer melhorar a descoberta de jogos. Ela deseja que a página de detalhes de cada jogo mostre jogos relacionados — títulos da mesma categoria — para que as pessoas possam continuar navegando. Não precisa de uma implementação totalmente acabada ainda; basta uma versão utilizável para testes de aceitação da experiência. Esse recurso é um bloqueio atual, mas há outros issues com prioridade maior no momento.

São exemplos de tarefas que podem ser adiadas, mas que são adequadas para o agente de nuvem do Copilot. Ele poderá trabalhar nelas de forma assíncrona, permitindo que a pessoa desenvolvedora foque em outras atividades e, depois, revise o trabalho do Copilot para garantir que tudo esteja correto.

## Apresentação do agente de nuvem do GitHub Copilot

O [agente de nuvem do GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formally-copilot-coding-agent) pode executar tarefas em segundo plano, de modo semelhante ao trabalho de uma pessoa desenvolvedora. Assim como em uma parceria humana, isso pode ser feito de várias formas, inclusive [atribuindo uma issue do GitHub ao Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Depois da atribuição, o Copilot cria um pull request em rascunho para acompanhar o progresso, configura um ambiente e começa a trabalhar. Você pode acompanhar a sessão enquanto ela está em andamento ou depois que ela terminar. Quando estiver pronto para revisar a solução proposta, o agente o mencionará no pull request.

## A importância de instruções bem definidas

Não existe mágica no GitHub Copilot — você não pode deixar de pensar antes de delegar. Até operações aparentemente simples podem ganhar complexidade quando o trabalho avança. Por isso, [defina bem o escopo das tarefas enviadas ao agente de nuvem][cloud-agent-best-practices]. Trate-o como uma pessoa programadora parceira: trabalhe por etapas, aprenda, experimente e adapte-se conforme necessário. Os fundamentos do desenvolvimento de software não mudam com a chegada da IA generativa.

## Instruções personalizadas neste repositório

Os exercícios anteriores apresentaram as instruções personalizadas e mostraram como elas orientam o Copilot. Se você já trabalhou com instruções personalizadas, viu o arquivo `.github/copilot-instructions.md` em ação; caso contrário, este é um bom momento para analisá-lo rapidamente. Antes de atribuir trabalho ao agente de nuvem, faça uma leitura dos arquivos de instruções já incluídos neste repositório para observar os efeitos deles depois.

Abra os arquivos a seguir na interface web do GitHub do repositório ou em um codespace já iniciado:

- `.github/copilot-instructions.md` — revise a seção **Code standards**, especialmente as convenções de TypeScript e os comentários TSDoc.
- `.github/instructions/unit-tests.instructions.md` — observe o frontmatter `applyTo`, que define o escopo das instruções em `**/*.test.ts`.

Ao atribuir a issue `Code lacks documentation` ao agente de nuvem na próxima seção, observe no pull request os comentários TSDoc, as convenções de TypeScript e os cabeçalhos de comentário — eles vêm desses arquivos de instruções. O conteúdo será revisado em uma lição posterior.

## Configurar o ambiente de desenvolvimento do agente de nuvem

Criar código, independentemente de quem esteja envolvido, geralmente exige um ambiente específico e scripts de configuração. Isso também vale ao atribuir tarefas ao Copilot, que executará o trabalho em um ambiente semelhante ao de uma pessoa engenheira de software.

O agente de nuvem usa [GitHub Actions][github-actions] como ambiente de trabalho. É possível personalizar esse ambiente criando um [fluxo de configuração especial][setup-workflow] em `.github/workflows/copilot-setup-steps.yml`, que será executado antes o agente começar. Isso dá a ele acesso às ferramentas e dependências necessárias. O ambiente já foi preparado para simplificar o laboratório:

```yaml
name: "Copilot Setup Steps"

# Permite testar o fluxo pela aba Actions do repositório
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Defina as permissões mínimas necessárias para cada etapa
    permissions:
      # Para clonar o repositório no fluxo de configuração, use a permissão contents: read
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Frontend / configuração do aplicativo — todo o aplicativo agora usa Astro + Drizzle/libSQL
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migra e adiciona dados ao banco SQLite local para que builds e testes tenham dados
      - name: Set up the database
        run: npm run db:setup
```

O fluxo parece um workflow comum do GitHub, mas tem alguns pontos importantes:

- Ele contém um único job chamado `copilot-setup-steps`.
- Esse job é executado no GitHub Actions antes o Copilot iniciar o trabalho no pull request.
- O gatilho `workflow_dispatch` permite executar o fluxo manualmente pela aba **Actions**, o que é útil para testar a configuração.

## Adicionar documentação

Embora todos reconheçam a importância da documentação, muitos projetos têm informações desatualizadas ou não têm documentação. Esse é o tipo de dívida técnica que fica sem solução e prejudica a produtividade. Felizmente, o Copilot é útil para criar documentação, e esta é uma issue adequada para o agente de nuvem. Ele trabalhará em segundo plano para gerar a documentação necessária.

1. Acesse seu repositório no github.com em uma nova aba.
2. Selecione a aba **Issues**.
3. Selecione **New issue**.
4. Selecione **Blank issue**.
5. Defina o **Title** como `Code lacks documentation`.
6. Defina o **Description** como:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. Selecione **Create**.
8. Na lateral direita, selecione **Assign to Copilot**.
9. Selecione **Assign**.
10. Selecione a aba **Pull Requests**.
11. Abra o novo pull request. Ele terá um título semelhante a `[WIP]: Code lacks documentation`. Se o PR não aparecer imediatamente, aguarde alguns minutos e atualize a página.
12. Depois de alguns minutos, o Copilot deve criar uma lista de tarefas no pull request.

> [!NOTE]
> A lista de tarefas pode levar alguns minutos para aparecer. Nesse intervalo, o Copilot cria o ambiente, executa o fluxo mencionado anteriormente, analisa o projeto e define a melhor abordagem.

13. Revise a lista e as tarefas que serão executadas.
14. Role a linha do tempo do pull request até ver uma atualização indicando que o Copilot começou a trabalhar.
15. Selecione **View session**.

   ![Visualização da sessão do Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Talvez seja necessário atualizar a janela para ver o indicador de sessão atualizado.

16. Percorra a sessão ao vivo para acompanhar como o Copilot resolveu o problema: explorou o código, analisou o estado, fez pausas para planejar e criou o código.

Esse processo pode levar alguns minutos. Um dos principais objetivos do agente de nuvem é executar tarefas de forma assíncrona, permitindo que você se concentre em outras atividades. Agora, aproveite esse recurso atribuindo outra tarefa ao agente e voltando ao código do aplicativo.

## Adicionar uma seção de jogos relacionados à página de detalhes

Uma das vantagens do agente de nuvem é permitir que você trabalhe em uma tarefa enquanto ele executa outra. Embora adicionar uma seção de jogos relacionados não seja necessariamente demorado, esse tempo pode ser usado em outras atividades.

1. Retorne ao repositório no github.com.
2. Selecione **Issues** e depois **New issue**.
3. Selecione **Blank issue**.
4. Defina o **Title** como `Show related games on the game details page`.
5. Defina o **Description** como:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

6. Selecione **Create**.
7. Selecione **Assign to Copilot** e atribua a issue.
8. Selecione **Assign**.

Logo depois, você verá um conjunto de 👀 no primeiro comentário da issue, indicando que o Copilot está trabalhando nela.

![O Copilot usa o emoji dos olhos para indicar que está trabalhando na issue](../../../_images/ex4-issue-eyes-emoji.png)

O agente de nuvem está trabalhando na segunda solicitação. Ele funciona de forma semelhante a uma pessoa engenheira de software, então não é necessário acompanhá-lo continuamente; basta revisar o trabalho quando estiver concluído.

## Resumo e próximos passos

Esta lição apresentou o agente de nuvem do GitHub Copilot. Com ele, você pode atribuir issues para que o Copilot execute tarefas de forma assíncrona, resolva dívidas técnicas, crie novos recursos ou migre código.

Agora, você pode voltar sua atenção à criação e ao uso de agentes personalizados. [O agente de nuvem também pode usar servidores MCP][cloud-agent-mcp] e conta com as instruções personalizadas exploradas nos exercícios anteriores.

## Recursos

- [Sobre o agente de nuvem do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Melhores práticas para configurar o ambiente do agente de nuvem][cloud-agent-best-practices]

| [Próxima lição: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
