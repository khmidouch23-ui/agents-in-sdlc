---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos exercícios anteriores, você pediu ao Copilot que executasse três tarefas separadas para melhorar a experiência do usuário e adicionar funcionalidades. Embora o agente de nuvem tenha sido criado para operar de forma assíncrona e autônoma, monitorar essas tarefas continua sendo importante.

Há várias ferramentas disponíveis para gerenciar tarefas atribuídas ao agente de nuvem, incluindo a [página de agentes][agents-page] no GitHub.com. Nesse mission control, você pode ver todas as tarefas de agentes com pull requests abertos. Também pode explorar as operações realizadas e orientar uma sessão em andamento.

Nesta lição, você vai:

- explorar a página de agentes para monitorar tarefas do agente de nuvem;
- orientar uma sessão em andamento para solicitar funcionalidade adicional.

## Cenário

Depois de atribuir ao agente a criação de um modo de alto contraste, a equipe decidiu que seria conveniente adicionar também um modo claro. Como o trabalho já envolvia atualizar estilos e adicionar alternância de modos, parecia lógico incluir essa funcionalidade. Você quer orientar o trabalho do agente para que ele adicione o modo claro junto com o modo de alto contraste.

## Revisar tarefas do agente de nuvem

Vamos verificar o status atual de todas as tarefas atribuídas ao agente de nuvem.

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe a lista de tarefas, no painel principal e no painel esquerdo. Você verá as tarefas atribuídas ao Copilot, incluindo:
   - Atualização da documentação do código.
   - Geração de APIs para modificar jogos.
   - Adição de um modo de alto contraste ao site.
3. Selecione uma das tarefas em execução e revise as operações realizadas pelo Copilot:
   - criação da cópia do repositório;
   - criação do ambiente;
   - configuração de servidores MCP;
   - execução das etapas necessárias para concluir a tarefa.

> [!NOTE]
> Os passos exatos variam conforme o estado do trabalho e a abordagem adotada pelo Copilot.

4. Observe também o painel de pull requests à direita. Ele permite acompanhar o PR e os arquivos alterados.

## Orientar o agente de nuvem

Agora que você viu as tarefas ativas, peça ao Copilot que inclua o modo claro enquanto trabalha no modo de alto contraste.

1. Selecione a sessão relacionada à adição do modo de alto contraste. O título pode variar conforme o nome usado pelo Copilot e o estado atual do trabalho.

   ![Sessão de acessibilidade no mission control](../../../_images/ex6-accessibility-session.png)

2. Acompanhe a sessão por alguns minutos, até ela indicar que concluiu a configuração e começou a trabalhar.
3. Na caixa de diálogo **Steer active session while Copilot is working**, adicione o seguinte prompt:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Captura de tela da tarefa do agente de nuvem com a caixa de diálogo de orientação destacada](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe como o Copilot reconhece o prompt e o incorpora ao fluxo.

## Deixar o Copilot concluir o trabalho

Assim como antes, o Copilot trabalhará na tarefa atualizada e incorporará a nova solicitação ao fluxo depois que concluir a etapa em execução.

A tarefa levará alguns minutos. Aproveite esse intervalo para refletir sobre o que aprendeu e explorou até aqui.

## Resumo e próximos passos

Esta lição apresentou a página de agentes do Copilot, seu central de monitoramento e orientação das tarefas do agente de nuvem. Nesse mission control, você pode acompanhar todas as tarefas ativas e concluídas, revisar o trabalho realizado e até redirecionar tarefas em andamento.

Você explorou:

- como usar o mission control e a página de agentes para monitorar tarefas;
- como redirecionar uma sessão em andamento para solicitar funcionalidade adicional.

Com o Copilot concluindo os recursos de acessibilidade, agora podemos [iterar nos pull requests criados pelo Copilot][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar no trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
