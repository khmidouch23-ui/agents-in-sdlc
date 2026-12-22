---
title: "Exercício 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

[Os agentes personalizados][custom-agents-concept] do GitHub Copilot permitem criar assistentes de IA especializados para tarefas ou áreas específicas do fluxo de desenvolvimento. Ao definir agentes por meio de arquivos Markdown na pasta `.github/agents` do repositório, você pode fornecer ao Copilot instruções focadas, práticas recomendadas, padrões de código e conhecimentos específicos. As equipes podem registrar sua experiência em agentes reutilizáveis — como um agente de acessibilidade que aplica [WCAG][wcag], um agente de segurança ou um agente de testes.

Os agentes personalizados são definidos por arquivos Markdown em `.github/agents` ou globalmente em `~/.copilot/agents`. Cada arquivo tem frontmatter YAML com pelo menos `name` e `description`, seguido de um prompt Markdown que define o comportamento e as instruções do agente.

### Agentes personalizados comparados com skills de agentes

Há sobreposição entre agentes personalizados e [skills de agentes][agent-skills-concept]. Ambos são definidos principalmente por arquivos Markdown e indicam à IA como realizar operações. Um **agente personalizado** é a pessoa que executa o trabalho, e **skills** são ferramentas.

Os agentes personalizados têm sua própria janela de contexto e podem orquestrar skills — e outros agentes — ao realizar o trabalho. Neste laboratório, o agente personalizado de acessibilidade revisa e atualiza o site segundo diretrizes de acessibilidade; durante esse trabalho, ele pode usar skills como o fluxo de pull requests ou uma skill que execute e gerencie testes.

> [!NOTE]
> Não existe uma única forma correta de criar um agente personalizado. Teste e faça iterações para encontrar o que funciona em seus ambientes e cenários.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## Cenário

A Tailspin Toys quer garantir que sua plataforma de financiamento coletivo seja acessível a todas as pessoas, independentemente de visão ou preferências. Comentários recentes indicaram que algumas pessoas consideram o tema escuro difícil de ler por causa do contraste insuficiente. A equipe de design pediu um modo de alto contraste que possa ser ativado e desativado.

Como a acessibilidade é essencial, você quer garantir que essa melhoria seja implementada o mais rápido possível. Neste exercício, usará um agente personalizado para gerar a funcionalidade.

Neste exercício, você vai:

- revisar um agente personalizado de acessibilidade existente;
- usar o agente de acessibilidade no Copilot Chat para implementar o modo de alto contraste.

## Revisar o agente personalizado de acessibilidade

Um agente personalizado de acessibilidade já foi criado para você. Vamos revisar o conteúdo para entender como ele orientará o Copilot.

Retorne ao codespace, abra um terminal e selecione uma branch nova a partir de `main`:

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. Abra `.github/agents/accessibility.md`.
2. Observe o frontmatter YAML com os campos `name` e `description`.

> [!CAUTION]
> Os campos `name` e `description` no frontmatter são obrigatórios para agentes personalizados.

3. Examine as próximas seções, que destacam:
   - responsabilidades principais ao gerar código acessível;
   - práticas recomendadas de acessibilidade;
   - exemplos de HTML, CSS e JavaScript;
   - armadilhas e erros comuns.

## Usar o agente personalizado no Copilot Chat

O VS Code mostra todos os agentes personalizados definidos em `.github/agents` no seletor de agentes na parte inferior do Copilot Chat. Selecione um agente para limitar a conversa às instruções e ferramentas dele.

> [!TIP]
> **Abra o Copilot Chat**
>
> Antes de iniciar os próximos passos, retorne ao codespace, abra o painel do Copilot Chat e selecione **New Chat**.

1. Selecione **Agent** no seletor de agentes, caso ainda não esteja selecionado.

   ![Captura de tela do seletor de modo no painel de chat](../../../_images/shared-chat-mode-selector.png)

2. Abra o seletor de agentes na parte inferior do chat.
3. Selecione **Accessibility agent**.
4. Envie o seguinte prompt:

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. O Copilot Chat explorará o projeto, proporá alterações e aplicará edições aos arquivos.
6. À medida que as alterações forem feitas, o indicador **Files changed** será atualizado.

> [!NOTE]
> O processo pode levar alguns minutos. O Copilot editará componentes Astro, CSS e testes relacionados.

Você revisará e orientará este trabalho na próxima lição.

## Resumo e próximos passos

Esta lição apresentou os [agentes personalizados][custom-agents] do GitHub Copilot, assistentes especializados adaptados a tarefas específicas. Com agentes personalizados, você pode registrar a experiência e os padrões da equipe em agentes reutilizáveis.

Você explorou:

- como os agentes personalizados são definidos;
- como usar um agente personalizado no modo agente do Copilot Chat.

Em seguida, você [monitorará e orientará o trabalho do agente][next-lesson], revisando as alterações e adicionando o modo claro à mesma sessão.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Criar agentes personalizados no IDE][creating-custom-agents-ide]
- [Agentes personalizados no VS Code][custom-agents-vscode]
- [Configuração de agentes personalizados][custom-agents-config]
- [Agentes personalizados no awesome-copilot][awesome-copilot-agents]

---

| [← Lição anterior: Testar o recurso com o servidor MCP do Playwright][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
