---
title: "Exercício 3 - Testar o recurso com o servidor MCP do Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Modo agente][previous-lesson] · [Próxima lição: Agentes personalizados →][next-lesson]

Você acabou de criar o recurso de filtragem no modo agente. Antes de abrir um pull request, confirme que ele realmente funciona no navegador. Em vez de navegar pelo aplicativo manualmente, você conectará o **servidor MCP do Playwright** e permitirá que o Copilot controle um navegador real para testar o recurso — e depois publique a branch e abra o PR.

Neste exercício, você vai:

- aprender o que é o Model Context Protocol (MCP) e como servidores MCP ampliam o Copilot com novas ferramentas;
- adicionar o servidor MCP do Playwright ao workspace;
- pedir ao Copilot que use o servidor para testar manualmente o recurso de filtragem;
- publicar a branch e abrir um pull request.

## O que é o Model Context Protocol (MCP)?

O modo agente fica muito mais poderoso quando pode acessar recursos além do editor. O MCP é a forma usada pelo Copilot para isso — um padrão que permite ao agente conversar com ferramentas e serviços externos.

![Diagrama mostrando o funcionamento interno do modo agente e sua interação com contexto, LLM e ferramentas, incluindo ferramentas de servidores MCP e extensões do VS Code](../../../_images/ex1-mcp-diagram.png)

O [Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) oferece aos agentes de IA uma forma de se comunicar com ferramentas e serviços externos. Com o MCP, eles podem acessar informações atualizadas e executar ações em seu nome por meio de ferramentas.

Essas ferramentas são acessadas por um servidor MCP, que atua como ponte entre o agente e os serviços externos. Cada servidor MCP representa um conjunto diferente de ferramentas e recursos.

Servidores MCP conhecidos incluem:

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: oferece APIs para gerenciar repositórios do GitHub, issues e pull requests.
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: oferece automação de navegador com o Playwright.

O GitHub mantém um [registro de MCP](https://github.com/mcp) para facilitar a descoberta e a contribuição.

> [!CAUTION]
> Trate servidores MCP como qualquer outra dependência do projeto. Antes de usar um deles, revise o código-fonte, verifique o publicador e considere as implicações de segurança.

## Revisar a configuração do MCP

O arquivo `.vscode/mcp.json` configura os servidores MCP disponíveis neste workspace do VS Code.

1. Abra `.vscode/mcp.json` no codespace.
2. Você verá um servidor `github` já configurado:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

Essa entrada vem com o template do projeto e permite que o Copilot leia o backlog de issues. Ela usa o [servidor MCP remoto do GitHub][remote-github-mcp-server], portanto não há nada para instalar localmente — o VS Code se conecta a ele por HTTP e a autenticação com o GitHub ocorre na primeira vez que o Copilot usa uma de suas ferramentas.

## Adicionar o servidor MCP do Playwright

Agora você adicionará um segundo servidor. O [servidor MCP do Playwright][playwright-mcp-server] fornece ao Copilot um navegador que ele pode controlar.

1. Em `.vscode/mcp.json`, adicione uma entrada `playwright` ao lado de `github`:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. Salve o arquivo.

Ao contrário do servidor remoto `github`, o `playwright` é um servidor local: o VS Code o inicia executando `npx @playwright/mcp@latest`. A opção `--headless` faz o Playwright executar o navegador sem uma janela visível, o que é necessário em um codespace no qual não há área de trabalho para exibi-lo.

> [!NOTE]
> O projeto Tailspin Toys já usa Playwright nos testes ponta a ponta. Se o Copilot informar que o navegador está ausente, peça que ele execute `npx playwright install chromium`.

## Iniciar e autorizar o servidor

O VS Code inicia servidores MCP sob demanda — na primeira vez que o Copilot precisa das ferramentas de um servidor, ele inicia o processo e solicita confirmação.

1. Em `.vscode/mcp.json`, selecione a ação **Start** acima da entrada `playwright`.
2. Se o VS Code pedir confirmação de confiança, revise a configuração e confirme.

## Testar o recurso de filtragem

Com o servidor conectado e o aplicativo em execução, peça ao Copilot que exercite o recurso:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

O Copilot abrirá o navegador pelo servidor MCP do Playwright, seguirá os passos e apresentará o resultado. Compare o relatório com os critérios de aceitação da issue.

> [!NOTE]
> O aplicativo precisa estar disponível em `http://localhost:4321`. Se você interrompeu o servidor de desenvolvimento, inicie-o novamente antes de enviar o prompt. Na primeira utilização do Playwright MCP, o Copilot pode precisar baixar um navegador; nesse caso, peça que ele execute `npx playwright install chromium` e tente novamente.

## Publicar a branch e criar um pull request

Depois de confirmar que o recurso funciona, publique a branch `filtering-vscode` e abra um pull request.

1. Abra o painel **Source Control** no codespace e revise as alterações.
2. Prepare as alterações selecionando o ícone **+**.
3. Gere uma mensagem de commit usando o botão **Sparkle**.

   ![Captura de tela do painel Source Control](../../../_images/ex3-source-control-changes.png)

4. Selecione **Publish** para enviar a branch.

## Criar o pull request

Há várias maneiras de criar um PR. Como você já está usando o GitHub Copilot, vamos pedir que ele faça isso.

1. Abra o painel do Copilot Chat e selecione **New Chat**.
2. Confirme que **Agent** está selecionado.
3. Peça ao Copilot que crie o PR:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Se solicitado, permita que o Copilot execute as operações necessárias e autentique-se no GitHub.
5. Selecione o link gerado pelo Copilot para revisar o pull request, mas não integre o PR ainda.

## Resumo e próximos passos

Neste exercício, você:

- aprendeu o que é MCP e como servidores MCP ampliam o Copilot;
- adicionou o servidor MCP do Playwright ao workspace;
- testou manualmente a filtragem em um navegador;
- publicou a branch e abriu um pull request.

O MCP pode testar recursos — mas é apenas uma das maneiras de ampliar o Copilot. Em seguida, [crie um agente personalizado][next-lesson] para tarefas específicas, como revisões de acessibilidade.

## Recursos

- [O que é MCP e por que todos falam sobre ele?][mcp-blog-post]
- [Servidor MCP do Microsoft Playwright][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [Registro de MCP do GitHub][mcp-registry]
- [Servidores MCP no VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
