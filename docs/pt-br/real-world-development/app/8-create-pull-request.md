---
title: "Lição 8 - Criar e integrar o PR do recurso"
description: "Revise a filtragem, as instruções, a atualização da skill, o perfil de QA e os testes juntos e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

A implementação da filtragem, as atualizações de instruções, a atualização da skill, o perfil de garantia de qualidade (QA) e os testes estão em uma única branch. É hora de revisá-los juntos e abrir um pull request. Você integrou manualmente o pull request (PR) das avaliações por estrelas; desta vez, permitirá que o **Agent Merge** gerencie o processo.

> [!NOTE]
> Normalmente, separaríamos o recurso, as atualizações de instruções, a atualização da skill e o agente de QA em alguns PRs distintos. Para simplificar o workshop, o fluxo completo de filtragem e qualidade permanece em uma única sessão e branch, e todo esse trabalho será incluído neste PR.

Nesta lição, você vai:

- aprender o que é o Agent Merge e como ele automatiza o ciclo de vida do merge;
- examinar o PR completo do recurso e as evidências de verificação;
- autorizar o Agent Merge somente depois da revisão e confirmar que o PR foi integrado.

## Cenário

Durante o fluxo de filtragem, você usou o Copilot para planejar, implementar e verificar um recurso. A Tailspin Toys quer automatizar o restante do trabalho do PR sem retirar da pessoa desenvolvedora a autorização do merge.

## Apresentação do Agent Merge

O **Agent Merge** automatiza o trabalho restante necessário para concluir um pull request no aplicativo GitHub Copilot. Ao habilitá-lo, a sessão do aplicativo lê o PR, resolve os bloqueios — corrigindo verificações de integração contínua (CI) com falha, respondendo a comentários de revisão e fazendo rebase quando necessário — e integra o PR assim que o GitHub permitir. O processo ocorre em segundo plano, continua após reinicializações do aplicativo e é encerrado quando o PR é integrado.

Até aqui, você selecionou **Merge pull request** manualmente. O Agent Merge pode assumir essa responsabilidade, mas a edição de código e o merge ainda exigem sua autorização explícita. Revise as ações permitidas e o trabalho antes de conceder autorização.

## Usar o Agent Merge para gerenciar o PR

Com todo o código criado e revisado, vamos permitir que o Agent Merge gerencie o processo do PR.

1. Use o seletor de agentes para selecionar **Default agent**.
2. Selecione o menu suspenso ao lado de **Create PR**.
3. Selecione **Agent Merge**. O botão mudará para **Agent Merge**.
4. Selecione o botão **Agent Merge** para iniciar o processo. Apenas abrir o menu suspenso não inicia o processo.

O Agent Merge começa a trabalhar. Ele irá:

- criar o pull request com título e descrição;
- incluir uma referência à issue relacionada na descrição, caso a sessão tenha sido iniciada por uma issue;
- fazer rebase ou resolver conflitos possíveis com a branch de destino;
- acompanhar o processo de CI e garantir que todas as verificações sejam concluídas;
- monitorar o PR em busca de comentários de outras pessoas desenvolvedoras ou da revisão de código do Copilot e atualizar o trabalho para resolver esses comentários;
- opcionalmente integrar o PR automaticamente depois que tudo tiver sido concluído.

Vamos permitir que o Agent Merge integre o PR depois que tudo passar.

5. Revise o diff do PR e as evidências de verificação antes de conceder autorização.
6. Selecione o menu suspenso ao lado de **Agent Merge**.
7. Confirme que há uma marca ao lado de **Merge pull request**.
8. Solicite explicitamente ao agente que faça o merge:

   ```plaintext
   Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
   ```

9. Acompanhe o progresso e resolva bloqueios informados. Confirme que o status do PR é **Merged** antes de continuar; habilitar a permissão não significa que o merge já foi concluído.

> [!IMPORTANT]
> O Agent Merge não contorna proteções do repositório ou permissões ausentes. Resolva esses bloqueios antes de continuar.

## Resumo e próximos passos

Você automatizou várias partes do processo de desenvolvimento, incluindo a geração, o teste e a validação do código e o processo de pull request. Nesta lição, você:

- aprendeu o que é o Agent Merge e como ele automatiza o ciclo de vida do merge;
- examinou o PR completo do recurso e as evidências de verificação;
- autorizou o Agent Merge somente depois da revisão e confirmou que o PR foi integrado.

Em seguida, você [usará um canvas existente e criará um canvas de triagem][next-lesson] para explorar uma forma mais completa de examinar, planejar e visualizar o trabalho com o agente.

## Recursos

- [Gerenciar issues e pull requests com o aplicativo GitHub Copilot][managing-issues-prs]
- [Sobre o aplicativo GitHub Copilot][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app