---
title: "Exercício 5: Iterar no trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revisar o trabalho

Neste laboratório, você trabalhou com o GitHub Copilot em várias tarefas voltadas a melhorar a experiência do usuário e adicionar funcionalidades. Pediu ao Copilot que adicionasse documentação ao código, criasse o recurso de jogos relacionados para a equipe de design e implementasse recursos de acessibilidade, incluindo modos de alto contraste e claro. Vamos explorar as alterações de código e, se necessário, fornecer feedback ao Copilot para aprimorar o trabalho.

### Cenário

Como foi destacado várias vezes, os fundamentos do desenvolvimento de software e de DevOps não mudam com a IA generativa. Sempre devemos revisar o código gerado e seguir nosso processo normal de DevOps. Com isso em mente, revise as sugestões do GitHub Copilot para criar a documentação, o recurso de jogos relacionados e os recursos de acessibilidade antes de ativar a revisão para o restante da equipe.

## Segurança e agente de nuvem do GitHub Copilot

Como o agente de nuvem executa tarefas de forma assíncrona e sem supervisão direta, foram aplicadas restrições de segurança para manter o ambiente seguro. Elas incluem:

- O Copilot tem acesso somente de leitura ao repositório e acesso de escrita apenas à branch usada para o código.
- O agente de nuvem é executado no GitHub Actions em um ambiente separado e temporário.
- Os workflows do GitHub Actions precisam da aprovação de uma pessoa antes da execução.
- [O acesso a recursos externos é limitado por padrão][agent-firewall], incluindo servidores MCP.

## Revisar a documentação gerada

Vamos começar examinando o primeiro pull request criado pelo agente de nuvem — aquele que adiciona documentação ao código.

> [!NOTE]
> Ao explorar o PR, talvez veja um aviso indicando que o GitHub Copilot foi bloqueado por um firewall. Isso é esperado, pois o Copilot tem acesso limitado a recursos externos por padrão. Se quiser, [personalize ou desative o firewall do agente de nuvem][agent-firewall].

1. Acesse seu repositório no github.com.
2. Selecione **Pull Requests**.
3. Abra o pull request com um título semelhante a **Add missing documentation**.
4. Se o pull request estiver marcado como **[WIP]**, aguarde o Copilot concluir o trabalho e atualize a página.
5. Quando estiver pronto, selecione a aba **Files changed** e revise as alterações.

   ![Aba Files changed](../../../_images/shared-pr-files-changed.png)

6. Examine o código atualizado, que inclui os novos comentários TSDoc e outras documentações. As alterações exatas podem variar.
7. Procure comentários TSDoc, convenções de TypeScript e cabeçalhos de comentário. Eles vêm dos arquivos de instruções revisados no início do Exercício 2.
8. Depois de revisar as alterações, retorne à aba **Conversation**.
9. Se alguns workflows estiverem aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)

10. Aguarde as verificações terminarem. Os resultados esperados são que o projeto passe em todas as verificações do aplicativo Astro único.

## Solicitar alterações ao GitHub Copilot

O trabalho em um pull request não é necessariamente unilateral. Você pode mencionar o Copilot em comentários ou comentários em linhas específicas do código. O Copilot verá esses comentários e iniciará outra sessão para responder.

Algumas solicitações possíveis:

- Adicionar cabeçalhos de comentário no início de cada arquivo de código.
- Adicionar comentários TSDoc aos arquivos TypeScript e Astro.
- Criar um README descrevendo a estrutura do aplicativo Astro.

1. Adicione um comentário solicitando uma alteração e mencione **@copilot**, como faria com qualquer pessoa usuária. Use uma das ideias acima ou sugira outra melhoria de documentação.
2. Selecione **View session** para acompanhar o trabalho do Copilot. Observe que ele inicia uma nova sessão para aplicar as alterações.
3. Selecione **Back to pull request** para retornar ao PR.

   ![Voltar ao pull request](../../../_images/ex7-back-to-pr.png)

4. Depois que o Copilot concluir as alterações, um novo commit aparecerá no pull request.
5. Selecione **Files changed** para revisar as alterações.

Continue iterando até ficar satisfeito. Quando estiver pronto, converta o PR de rascunho para pronto e integre-o à branch `main`.

![Converter o PR para pronto](../../../_images/ex7-ready-for-review.png)

## Revisar o recurso de jogos relacionados

Retorne ao PR criado pelo Copilot para resolver a issue de jogos relacionados:

1. Acesse seu repositório no GitHub.
2. Selecione **Pull Requests**.
3. Abra o PR cujo título seja semelhante a **Show related games on the game details page**.
4. Revise os arquivos alterados.
5. Aprove os workflows aguardando autorização, se houver.
6. Opcionalmente, mude para a branch no codespace e execute os seguintes comandos:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   Depois de buscar a branch, você pode executar o aplicativo e testar manualmente o recurso de jogos relacionados.

O Copilot criou o recurso de jogos relacionados. Assim como nas demais tarefas, você pode iterar solicitando alterações por meio de comentários no PR. Por exemplo, peça ao Copilot que ajuste quantos jogos relacionados são exibidos ou que adicione cabeçalhos de comentário e comentários TSDoc. Como essa issue foi atribuída antes da atualização das instruções personalizadas, essas melhorias podem precisar ser solicitadas.

## Revisar os recursos de acessibilidade

Por fim, revise os recursos de acessibilidade implementados pelo agente personalizado de acessibilidade. O PR deve incluir o modo de alto contraste solicitado no Exercício 3 e o modo claro solicitado no Exercício 4.

1. Acesse seu repositório no GitHub.
2. Selecione **Pull Requests**.
3. Abra o PR cujo título seja semelhante a **Add high contrast mode to website**.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando, o pull request mostrará o indicador **[WIP]**. Aguarde a conclusão da tarefa.

4. Selecione **Files changed** e revise a implementação.
5. Preste atenção especial a:
   - componentes de interface para alternar modos;
   - uso do local storage para salvar preferências;
   - alterações de CSS para os modos claro e de alto contraste;
   - atributos de acessibilidade, como rótulos ARIA e navegação pelo teclado;
   - código JavaScript/TypeScript que gerencia a troca de modos.
6. Depois da revisão, aprove workflows pendentes e aguarde as verificações.
7. Opcionalmente, troque para a branch no codespace e teste os modos no navegador:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   Depois, inicie o aplicativo e teste os alternadores de alto contraste e modo claro no navegador para confirmar que funcionam como esperado e persistem depois de atualizar a página.

Observe como o agente personalizado de acessibilidade orientou o Copilot a implementar esses recursos seguindo as práticas recomendadas de acessibilidade. Se encontrar alguma preocupação ou oportunidade de melhoria, mencione **@copilot** em um comentário para solicitar alterações, assim como fez nos PRs anteriores.

## Exercício opcional — continue delegando

O agente de nuvem funciona melhor quando você delega itens reais do backlog. Crie algumas issues adicionais e atribua-as ao Copilot. Ideias:

- criar um formulário de interesse de apoiadores na página de detalhes do jogo;
- implementar paginação na lista de jogos;
- adicionar validação de entrada e tratamento de erros aos helpers de acesso a dados.

## Resumo

Você concluiu o percurso do agente de nuvem. Ao longo destas lições, você:

- inspecionou os arquivos de instruções personalizados fornecidos pelo repositório;
- atribuiu issues ao agente de nuvem e acompanhou sua configuração, planejamento e execução assíncrona;
- criou e usou um agente personalizado para acessibilidade;
- usou a página de agentes como mission control;
- revisou e iterou nos pull requests do agente de nuvem.

## Revisão e próximos passos

Você concluiu o percurso do agente de nuvem. Outros percursos complementam o que você praticou aqui:

- 🖥️ **[Percurso do VS Code](../../vscode/)** — explore o modo agente do Copilot Chat e a integração MCP diretamente no IDE.
- 💻 **[Percurso da CLI](../../cli/)** — entregue duas alterações revisadas pelo terminal com modos Plan e Autopilot, skills de agente, um agente de QA personalizado, Playwright MCP, Agent Merge e uma ponte opcional para o agente de nuvem.

No seu próprio repositório, experimente estes próximos passos:

- atribua uma issue de refatoração ou cobertura de testes ao agente de nuvem;
- crie um agente personalizado para outra área;
- configure o fluxo `copilot-setup-steps.yml` para outra pilha.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Melhores práticas para o fluxo de configuração do agente de nuvem][cloud-agent-best-practices]
- [Configurar o firewall do agente de nuvem][agent-firewall]

---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|--:|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
