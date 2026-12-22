---
title: "Exercício 2 - Adicionar novas funcionalidades com o modo agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Até as menores atualizações de uma aplicação normalmente exigem alterações em vários arquivos e operações como a execução de testes. Como pessoa desenvolvedora, seu fluxo costuma envolver localizar todos os arquivos necessários, fazer as alterações, executar os testes, depurar, descobrir qual arquivo ficou faltando, fazer outra atualização, e assim por diante.

É nesse ponto que o modo agente do Copilot entra em ação.

O modo agente foi criado para agir de forma mais autônoma no IDE. Ele se comporta de modo semelhante ao trabalho de uma pessoa desenvolvedora: começa explorando a estrutura do projeto, faz as alterações necessárias, executa tarefas como testes e corrige automaticamente erros encontrados. Vamos usar o modo agente para adicionar uma nova funcionalidade ao site.

> [!NOTE]
> Apesar da nomenclatura semelhante, o modo agente e o agente de nuvem foram criados para experiências diferentes. O modo agente executa tarefas no seu IDE, permitindo ciclos rápidos de feedback e interação. O agente de nuvem funciona como uma pessoa programadora parceira, trabalhando de forma assíncrona como membro da equipe e interagindo por issues e pull requests.

Neste exercício, você aprenderá:

- como o modo agente do Copilot explora o projeto, identifica arquivos relevantes e coordena alterações;
- como o modo agente implementa novos recursos na interface e na camada de dados;
- como revisar alterações e testes gerados pelo modo agente antes do merge.

## Cenário

À medida que a lista de jogos cresce, você quer permitir que as pessoas filtrem por categoria e editora. Você já criou um helper de editoras no exercício anterior e agora concluirá o restante da camada de dados, da interface e dos testes com o modo agente.

## Executar o site da Tailspin Toys

Antes de fazer alterações, vamos explorar o site da Tailspin Toys para entender a funcionalidade atual.

O site é uma plataforma de financiamento coletivo para jogos de tabuleiro com temática de tecnologia. Ele permite listar jogos e mostrar detalhes sobre eles. O site é um único aplicativo Astro que renderiza páginas como HTML estático no momento do build. As páginas consultam diretamente um banco SQLite no frontmatter por meio do Drizzle ORM — não há uma API backend separada nem framework de interface no lado do cliente. Helpers reutilizáveis de acesso a dados ficam em `src/lib/`, e qualquer interatividade é adicionada por meio de um `<script>` Astro pequeno e localizado que usa APIs padrão do DOM.

### Iniciar o site

Para facilitar a execução, foi criada uma tarefa `npm run dev`, que inicia o único servidor de desenvolvimento Astro.

1. Retorne ao codespace. Você deve estar em `main` depois do exercício anterior.
2. Abra um novo terminal no codespace pressionando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crie e selecione uma nova branch para o trabalho de filtragem:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Execute:

   ```bash
   npm run dev
   ```

   Quando o servidor de desenvolvimento Astro estiver pronto, uma mensagem mostrará o endereço, semelhante a:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Se aparecer um diálogo perguntando se você quer abrir `http://localhost:4321`, feche-o selecionando o **x**.

5. Abra o site mantendo <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux) pressionado e selecione o endereço do Astro no terminal.

> [!NOTE]
> Ao usar um codespace, selecionar o link `localhost` no terminal redirecionará automaticamente para `https://<nome-do-codespace>-4321.app.github.dev/`, um túnel privado para o codespace que hospeda o servidor.

### Explorar o site

Com o site em execução, você pode explorar suas funcionalidades. Os principais recursos incluem:

- **Página inicial**: mostra uma lista de jogos de tabuleiro com título, imagens e descrição.
- **Página de detalhes do jogo**: ao selecionar um jogo, você abre uma página com título, descrição, editora e categoria.

## Explorar o backlog com o Copilot

> [!TIP]
> **Abra o Copilot Chat**
>
> Antes de iniciar os próximos passos, retorne ao codespace, abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa.

A implementação inicial já funciona, mas queremos adicionar novos recursos. Vamos começar revisando o backlog. Ao configurar o projeto a partir do template, um backlog de issues foi criado automaticamente — peça ao GitHub Copilot que liste os itens.

1. Selecione **Agent** no seletor de agentes do painel de chat. Esse agente planeja e implementa alterações em vários arquivos, executa comandos no terminal e usa ferramentas.

   ![Captura de tela do seletor de modo no painel de chat](../../../_images/shared-chat-mode-selector.png)

2. Selecione **Claude Sonnet 4.5** na lista de modelos.

> [!CAUTION]
> Os autores deste workshop não indicam preferência por um modelo específico. O workshop foi criado com Claude Sonnet 4.5 e esse modelo foi incluído nas instruções para ajudar a manter uma experiência consistente. Como LLMs são probabilísticos, as sugestões podem variar. Isso é normal.

> [!NOTE]
> Por causa da natureza probabilística dos LLMs, o Copilot pode usar um comando MCP diferente, mas ainda deverá concluir a tarefa.

3. Peça ao Copilot que liste o backlog:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecione **Continue** para executar o comando que lista as issues.
5. Revise a lista gerada.

Observe como o Copilot também pode priorizar os itens com base no que considera mais útil para a pessoa usuária.

## Revisar os arquivos de instruções

Antes de iniciar o agente para gerar código, revise o arquivo de instruções que fornecerá contexto ao Copilot.

1. No codespace, acesse `.github/instructions/ui.instructions.md`.
2. Observe as orientações gerais para adicionar funcionalidades, incluindo:
   - visão geral da arquitetura;
   - princípios de design de componentes, testabilidade e acessibilidade;
   - links para instruções específicas de Astro, Tailwind CSS e Drizzle.

> [!TIP]
> Os arquivos de instruções podem referenciar outros arquivos de instruções e arquivos do projeto. Os caminhos são relativos à localização do arquivo de instruções, o que permite reutilização e divisão de conjuntos grandes em partes menores.

## Implementar a funcionalidade de filtragem

Concluir a filtragem exigirá pelo menos três atualizações:

- adicionar ou refinarmos a lógica de filtragem na camada de dados;
- adicionar ou atualizar testes;
- atualizar a página de jogos para incluir a interface de filtragem.

Os testes precisam ser executados e passar antes do merge. O modo agente do Copilot pode realizar essas tarefas.

1. Continue na conversa atual ou selecione **New Chat**.
2. Selecione **Add Context**, depois **Instructions** e o arquivo `ui`.

   ![Captura de tela mostrando a seleção do arquivo de instruções da interface](../../../_images/ex3-select-instructions-file.png)

3. Confirme que **Agent** continua selecionado no painel de chat.

   ![Captura de tela do seletor de modo no painel de chat](../../../_images/shared-chat-mode-selector.png)

4. Confirme que **Claude Sonnet 4.5** continua selecionado.
5. Peça ao Copilot que implemente a funcionalidade com base na issue relacionada:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Acompanhe o Copilot enquanto ele explora o projeto, localiza os helpers da camada de dados e da interface e executa os testes.

   ![Captura de tela mostrando o Copilot explorando arquivos do projeto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> O Copilot pode explorar arquivos, modificar código e executar testes por vários minutos. Durante o processo, podem aparecer botões **Keep** e **Undo**. Ao terminar, você poderá revisar todas as alterações.

7. Quando solicitado, selecione **Continue** para executar os testes.

   ![Captura de tela da confirmação para executar testes](../../../_images/ex3-agent-mode-run-tests.png)

8. Pode haver pausas ou falhas temporárias de testes. Isso é normal; o Copilot alterna entre geração de código e testes até concluir o trabalho sem erros.

   ![Captura de tela de uma sessão completa no modo agente](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Examine o código gerado em busca de possíveis problemas.

> [!CAUTION]
> É sempre importante revisar o código gerado pelo Copilot ou por qualquer ferramenta de IA.

10. Retorne ao navegador com o site em execução e explore a nova funcionalidade.
11. Depois de confirmar que tudo funciona e revisar o código, selecione **Keep** no Copilot Chat.

## Resumo e próximos passos

Parabéns! Neste exercício, você usou o modo agente do GitHub Copilot para adicionar recursos ao site da Tailspin Toys. Você viu como:

- o modo agente implementa recursos na interface e na camada de dados;
- o modo agente explora o projeto e coordena alterações em vários arquivos;
- revisar alterações e testes antes do merge.

Agora [teste o recurso com o servidor MCP do Playwright][next-lesson] e abra um pull request.

### Exercício opcional — implementar paginação

À medida que a lista de jogos cresce, será necessário adicionar paginação. Use o que aprendeu neste exercício e peça ao Copilot que implemente a paginação. Considere:

- seguir as práticas existentes e os arquivos de instruções;
- decidir se a pessoa usuária poderá escolher o tamanho da página ou se ele será fixo;
- fornecer orientação clara no prompt;
- iterar com o Copilot até obter a implementação desejada.

## Recursos

- [Modos ask, edit e agent do Copilot: o que fazem e quando usá-los][choose-mode]
- [Modo agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
