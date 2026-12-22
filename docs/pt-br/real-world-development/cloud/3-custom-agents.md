---
title: "Exercício 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

[Os agentes personalizados][custom-agents-concept] do GitHub Copilot permitem criar assistentes de IA especializados para tarefas ou áreas específicas do fluxo de desenvolvimento. Ao definir agentes por meio de arquivos Markdown na pasta `.github/agents` do repositório, você pode fornecer ao Copilot instruções, práticas recomendadas, padrões de código e conhecimentos específicos que orientam o trabalho em determinadas áreas. As equipes podem registrar sua experiência em agentes reutilizáveis — como um agente de acessibilidade que aplica [WCAG][wcag], um agente de segurança que segue práticas de programação segura ou um agente de testes que mantém padrões consistentes.

Os agentes personalizados são definidos por arquivos Markdown na pasta `.github/agents` do projeto ou globalmente em `~/.copilot/agents`. Cada arquivo tem frontmatter YAML com pelo menos os campos `name` e `description`, seguido de um prompt Markdown que define o comportamento, a experiência e as instruções do agente.

### Agentes personalizados comparados com skills de agentes

Há certa sobreposição lógica entre agentes personalizados e [skills de agentes][agent-skills-concept]. Ambos são definidos principalmente por arquivos Markdown e indicam à IA como executar operações. A separação mais clara é: um **agente personalizado** é a pessoa que executa o trabalho, e **skills** são ferramentas.

Os agentes personalizados têm sua própria janela de contexto e podem orquestrar skills — e até outros agentes — ao executar o trabalho. Neste laboratório, o agente personalizado de acessibilidade revisa e atualiza o site segundo as diretrizes de acessibilidade; nessa tarefa, ele pode chamar skills como um fluxo de pull request ou uma skill que execute e gerencie testes.

> [!NOTE]
> Não existe uma única forma correta de criar um agente personalizado. Como em todos os recursos de IA, teste e faça iterações para encontrar o que funciona em seu ambiente e cenário.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

Neste exercício, você vai explorar:

- como os agentes personalizados são definidos;
- como atribuir uma tarefa a um agente personalizado.

## Cenário

A Tailspin Toys está comprometida em garantir que sua plataforma de financiamento coletivo seja acessível a todas as pessoas, independentemente de visão ou preferências. Comentários recentes de usuários indicaram que algumas pessoas consideram o tema escuro atual difícil de ler por causa do contraste insuficiente entre texto e fundo. Para resolver essa questão de acessibilidade, a equipe de design pediu a implementação de um modo de alto contraste que possa ser ativado e desativado.

Como a acessibilidade é essencial, você quer garantir que a implementação seja feita o mais rápido possível. Para isso, usará um agente personalizado para gerar a funcionalidade.

## Revisar o agente personalizado de acessibilidade

Um agente personalizado de acessibilidade já foi criado para você. Vamos revisar o conteúdo para entender como ele orientará o Copilot.

Retorne ao codespace e revise o arquivo do agente personalizado:

1. Abra `.github/agents/accessibility.md`.
2. Observe o frontmatter YAML com os campos `name` e `description`.

> [!CAUTION]
> Os campos `name` e `description` no frontmatter são obrigatórios para agentes personalizados.

3. Examine as próximas seções, que destacam:
   - Responsabilidades principais ao gerar código para um site acessível.
   - Práticas recomendadas de acessibilidade.
   - Exemplos de código em HTML, CSS e JavaScript.
   - Uma lista de armadilhas e erros comuns.

## Criar e atribuir uma issue

O mission control é o local central para trabalhar com todos os agentes do seu ambiente. Você pode atribuir tarefas ao agente de nuvem do Copilot, acompanhar tarefas e até redirecioná-las ou fornecer orientação adicional. Vamos começar atribuindo uma tarefa para criar o modo de alto contraste.

1. Acesse seu repositório.
2. Selecione a aba **Issues**.
3. Selecione **New issue**.
4. Selecione **Blank issue**.
5. Defina o **Title** como `Add high contrast mode to website`.
6. Defina o **Description** como:

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

7. Selecione **Create**.
8. Na lateral direita, selecione **Assign to Copilot**.
9. Selecione **Accessibility agent** na lista de agentes personalizados.

   ![Captura de tela da atribuição no agente de nuvem, com agente personalizado e acessibilidade destacados](../../../_images/ex5-select-custom-agent.png)

10. Selecione **Assign**.
11. O Copilot começará a executar a tarefa em segundo plano.

## Resumo e próximos passos

Esta lição apresentou os [agentes personalizados][custom-agents] do GitHub Copilot, assistentes especializados adaptados a tarefas e áreas específicas. Com agentes personalizados, você pode registrar a experiência e os padrões da equipe em agentes reutilizáveis que orientam o Copilot.

Você explorou:

- como os agentes personalizados são definidos;
- como atribuir uma tarefa a um agente personalizado.

Com o Copilot implementando o modo de alto contraste, você pode agora aprender a [monitorar e orientar a sessão do agente][next-lesson] no mission control.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Preparar o uso de agentes personalizados na sua organização][org-custom-agents]
- [Preparar o uso de agentes personalizados na sua empresa][enterprise-custom-agents]

---

| [← Lição anterior: Agente de nuvem do GitHub Copilot][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
