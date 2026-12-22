---
title: "Lição 8 - Criar e integrar o PR do recurso"
description: "Revise a filtragem, as instruções, a atualização da skill, o perfil de QA e os testes juntos, depois crie um PR e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

A implementação da filtragem, as atualizações de instruções, a atualização da skill, o perfil de garantia de qualidade (QA) e os testes estão salvos em uma única branch. É hora de revisá-los juntos e abrir um pull request. Você integrou o pull request (PR) de avaliação por estrelas manualmente; desta vez, permitirá que o **Agent Merge** gerencie o processo.

> [!NOTE]
> Normalmente, separaríamos o recurso, as atualizações de instruções, a skill e o agente de QA em vários PRs. Para simplificar o workshop, todo o fluxo de filtragem e qualidade foi mantido em uma conversa e uma branch, e todo esse trabalho será incluído neste PR.

Nesta lição, você vai:

- aprender o que é o Agent Merge e como ele automatiza o ciclo de vida do merge;
- examinar a alteração completa do recurso e as evidências de verificação;
- criar o PR da filtragem;
- habilitar o Agent Merge somente depois da revisão e confirmar que o PR foi integrado.

## Cenário

Ao longo do fluxo de filtragem, você usou o Copilot para planejar, implementar e verificar um recurso. A Tailspin Toys quer automatizar o trabalho restante do PR, mantendo a autorização do merge sob o controle da pessoa desenvolvedora.

## Apresentação do Agent Merge

O **Agent Merge** automatiza o trabalho necessário para integrar um pull request. Ao habilitá-lo, o Copilot resolve bloqueios no PR — corrigindo falhas de integração contínua (CI), respondendo a comentários de revisão e fazendo rebase quando necessário — e, em seguida, habilita o merge automático do GitHub quando o repositório permitir.

Até aqui, você selecionou **Merge pull request** manualmente. O Agent Merge pode assumir essa responsabilidade. Revise o trabalho e confirme que ele está pronto antes de habilitar o recurso.

## Usar o Agent Merge para gerenciar o PR

Com todo o código criado, vamos revisar o conjunto, criar o PR e permitir que o Agent Merge gerencie o processo.

1. Retorne ao codespace.
2. Abra o diálogo de agentes digitando `/agent`.
3. Selecione **Default** e pressione <kbd>Enter</kbd>.
4. Crie um novo PR com `/pr create`.
5. Ative o Agent Merge com `/pr agentmerge`.
6. O Copilot acompanhará o processo de integração contínua no PR. Depois que tudo estiver concluído, ele fará o merge.
7. Confirme que apareceu uma mensagem semelhante a: “PR #14 was squash-merged successfully.”

> [!IMPORTANT]
> O Agent Merge não contorna aprovações obrigatórias, proteções de branch, filas de merge, configurações do repositório ou permissões ausentes. Se houver bloqueio, leia a razão informada e conclua o merge manualmente, quando o repositório permitir.

## Resumo e próximos passos

Você automatizou várias partes do processo de desenvolvimento, incluindo a geração e a validação de código e, agora, o processo de pull request. Nesta lição, você:

- aprendeu o que é o Agent Merge e como ele automatiza o ciclo de vida do merge;
- examinou o conjunto completo do recurso e as evidências de verificação;
- criou o PR da filtragem;
- habilitou o Agent Merge somente após a revisão e confirmou que o PR foi integrado.

Em seguida, você [explorará outros comandos de barra úteis do Copilot CLI][next-lesson] para contexto, modelos, compartilhamento e delegação opcional à nuvem.

## Recursos

- [Gerenciar pull requests com o Copilot CLI][manage-prs]
- [Referência de comandos do Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
