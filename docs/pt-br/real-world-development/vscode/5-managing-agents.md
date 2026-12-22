---
title: "Exercício 5 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Agentes personalizados][previous-lesson] |
|:--|

No modo agente do GitHub Copilot, o agente trabalha de forma autônoma: explora o código, propõe alterações, edita arquivos e executa comandos. Como esse trabalho acontece na sua máquina em tempo real, o Copilot Chat no VS Code mostra cada chamada de ferramenta e cada edição de arquivo. Você pode revisar cada diff, aceitar ou rejeitar alterações individuais e orientar a conversa com prompts de acompanhamento.

Neste exercício, você vai:

- monitorar o trabalho do agente de acessibilidade em tempo real;
- revisar e aceitar as edições propostas;
- orientar o agente no meio da sessão para adicionar o modo claro junto ao modo de alto contraste.

## Cenário

O agente personalizado de acessibilidade usado no [Exercício 4][previous-lesson] está implementando o modo de alto contraste. Enquanto o trabalho está em andamento, a equipe de design pediu um modo claro para pessoas que consideram o tema padrão muito escuro. Em vez de iniciar uma conversa nova, você orientará a sessão existente para ampliar o trabalho.

## Monitorar o progresso do Copilot

O painel do Copilot Chat mostra cada etapa realizada pelo agente — arquivos explorados, comandos executados e edições propostas.

1. Retorne ao painel do Copilot Chat do Exercício 4.
2. Enquanto o agente trabalha, role o chat e acompanhe cada etapa: leituras de arquivos, edições e comandos de terminal solicitados.
3. Quando o agente propor uma edição, revise o diff:
   - selecione **Keep** para aceitar;
   - selecione **Undo** para reverter e pedir outra revisão.
4. Abra o indicador **Files changed** para ver todos os arquivos modificados nesta sessão.

> [!NOTE]
> Quando uma chamada de ferramenta pedir permissão, o agente será pausado e mostrará um prompt **Allow**. Aprove somente os comandos com os quais você se sinta confortável.

5. Aguarde o agente concluir o modo de alto contraste. Ele apresentará uma mensagem final resumindo as alterações.

## Orientar o agente a adicionar o modo claro

Agora que o modo de alto contraste está implementado, você pode continuar na mesma conversa para adicionar o modo claro.

1. No campo do Copilot Chat, envie o seguinte acompanhamento:

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. O agente continuará a partir do estado atual, explorará as alterações já feitas e proporá o modo claro.
3. Revise cada nova edição como fez no modo de alto contraste, usando **Keep** ou **Undo**.
4. Se o agente seguir uma direção indesejada, selecione **Stop** ao lado do campo de chat e envie uma mensagem esclarecendo o objetivo.

> [!TIP]
> Orientar uma sessão em andamento é mais rápido do que começar do zero. Use prompts de acompanhamento para pedir ajustes ("simplifique o CSS — use variáveis CSS em vez de duplicar seletores"), corrigir o rumo ("não adicione um terceiro alternador; integre o modo claro ao painel de configurações existente") ou ampliar o escopo ("adicione atalhos de teclado para os dois alternadores").

## Revisar os arquivos modificados

Antes de fazer o commit, examine tudo o que o agente alterou.

1. Abra a visualização **Source Control** no VS Code.
2. Revise a lista completa de arquivos alterados.
3. Abra alguns arquivos e examine os diffs. Confirme atributos ARIA, navegação pelo teclado, HTML semântico e persistência por meio do local storage.
4. Quando estiver satisfeito, prepare e faça o commit das alterações no painel **Source Control**. Você as publicará na [próxima lição][next-lesson].

## Resumo e próximos passos

Você usou o modo agente do Copilot Chat para monitorar e orientar uma sessão em andamento, revisando edições, aceitando ou rejeitando alterações e enviando prompts de acompanhamento sem perder o contexto.

Nesta lição, você explorou:

- monitoramento do trabalho de um agente em tempo real;
- aceitação e rejeição de edições individuais;
- orientação de uma sessão em andamento.

Na [próxima lição][next-lesson], você publicará o trabalho de acessibilidade como um pull request e revisará as alterações produzidas pelo agente personalizado.

## Recursos

- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Usar o modo agente][agent-mode]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar no trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
