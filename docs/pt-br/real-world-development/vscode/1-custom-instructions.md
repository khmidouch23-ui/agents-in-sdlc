---
title: "Exercício 1 - Instruções personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Modo agente →][next-lesson]

O contexto é fundamental ao trabalhar com IA generativa. Se uma tarefa precisar ser realizada de uma forma específica — ou houver informações gerais que o Copilot deva conhecer — esse contexto precisa estar acessível. Existem várias maneiras de compartilhar contexto específico com o Copilot. A principal é usar [arquivos de instruções][instruction-files], que permitem fornecer orientações sobre a geração de código.

Neste exercício, você vai:

- explorar como o contexto específico do projeto, as diretrizes de código e os padrões de documentação chegam ao Copilot por meio de instruções personalizadas do repositório e arquivos de instruções com escopo de caminho;
- gerar a primeira fatia de dados para a filtragem (um helper de editoras) com as instruções atuais;
- adicionar um novo padrão global ao `.github/copilot-instructions.md`;
- executar novamente o mesmo prompt e observar o novo padrão no código gerado;
- fazer commit da atualização das instruções e da fatia de filtragem em `main`.

> [!CAUTION]
> O código gerado pode divergir de alguns padrões definidos. O Copilot não é determinístico. O objetivo deste exercício é observar a mudança de tendência depois da atualização das instruções, não reproduzir a saída caractere por caractere.

## Arquivos de instruções

### Cenário

Como toda boa equipe de desenvolvimento, a Tailspin Toys tem um conjunto de diretrizes e requisitos para suas práticas de desenvolvimento. Eles incluem:

- A camada de dados sempre deve ter testes de unidade.
- A interface deve usar modo escuro e um visual moderno.
- A documentação deve ser incluída no código na forma de comentários TSDoc.
- Um bloco de comentários deve ser adicionado no início de cada arquivo, descrevendo sua finalidade.

Ao usar arquivos de instruções, você garante que o Copilot tenha as informações certas para executar as tarefas de acordo com essas práticas.

### Instruções personalizadas

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot, para que ele entenda melhor seu estilo de código e seus requisitos. Esse recurso ajuda a orientar o Copilot para obter sugestões e trechos de código mais relevantes. É possível definir convenções preferidas, bibliotecas e até os tipos de comentários que deseja usar. As instruções podem ser criadas para todo o repositório ou para tipos específicos de arquivo.

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md`, um único arquivo enviado ao Copilot em **cada** solicitação do repositório. Ele contém informações do projeto relevantes para a maioria das solicitações enviadas ao chat ou à CLI.
- `.github/instructions/*.instructions.md`, arquivos criados para tarefas ou tipos de arquivo específicos. Eles podem fornecer diretrizes para linguagens, como TypeScript ou Astro, ou para tarefas como criar uma interface ou um conjunto de testes.

> [!NOTE]
> No IDE, os arquivos de instruções são usados para geração de código no Copilot Chat — não para preenchimento automático ou sugestões de próxima edição.
>
> O Copilot Chat, o Copilot CLI e o agente de nuvem usam os arquivos do repositório e os arquivos `*.instructions.md` com `applyTo` no frontmatter.
>
> Por fim, o Copilot [também oferece suporte a outros padrões][custom-instructions-support], incluindo arquivos `AGENTS.md` e `CLAUDE.md`.

### Práticas recomendadas para gerenciar arquivos de instruções

Uma conversa completa sobre criação de arquivos de instruções está além do escopo deste workshop. Os exemplos do projeto de amostra mostram uma abordagem representativa:

- Mantenha as instruções em `copilot-instructions.md` voltadas ao projeto, à estrutura dele e aos padrões globais.
- Use arquivos `*.instructions.md` para tipos de arquivo ou tarefas específicas.
- Use linguagem natural e forneça exemplos claros do código esperado.

Não existe uma única forma correta de criar arquivos de instruções. O que funciona melhor será determinado pela experimentação.

> [!TIP]
> Todo projeto que usa GitHub Copilot deve ter uma coleção robusta de arquivos de instruções. Ao explorar os arquivos deste projeto, talvez veja instruções para [UI][ui-instructions] e [Astro][astro-instructions].
>
> O Copilot também pode ajudar a gerar arquivos de instruções. Cada superfície oferece essa opção de forma diferente — por exemplo, **Configure Chat → Generate Agent Instructions** no VS Code ou `/init` no Copilot CLI — a lição da superfície em uso indicará a opção relevante.
>
> Para encontrar templates ou um ponto de partida, explore o [awesome-copilot][awesome-copilot].

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explorar os arquivos de instruções deste projeto

Reserve um momento para ler os arquivos fornecidos pelo repositório.

1. Abra `.github/copilot-instructions.md`.
2. Explore o arquivo e observe a breve descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**.
3. Abra `.github/instructions` e navegue pelos arquivos. Observe as instruções para arquivos Astro, a camada de dados Drizzle, testes e muito mais.
4. Abra `.github/instructions/unit-tests.instructions.md`. Observe o campo `applyTo` no início do arquivo — ele define quais arquivos serão alcançados pelas instruções.
5. Leia as instruções específicas para a criação de testes de unidade.
6. Por fim, abra `.github/instructions/drizzle.instructions.md` e role até o final. Observe os links para outros arquivos de instruções e arquivos existentes no projeto, como `unit-tests.instructions.md`. Isso permite dividir conjuntos maiores de instruções em arquivos menores e reutilizáveis e apontar o Copilot para exemplos.

> [!NOTE]
> A seção **Code formatting requirements** em `copilot-instructions.md` documenta os padrões de código do projeto, mas ainda não exige documentação no código. Nas próximas etapas, você adicionará regras para comentários TSDoc e cabeçalhos de arquivo.

## Criar uma branch para as alterações

Vamos seguir as práticas recomendadas e criar uma branch.

1. Retorne ao codespace do exercício anterior.
2. Abra um novo terminal pressionando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crie e selecione uma nova branch:

   ```bash
   git checkout -b custom-instructions
   ```

## Usar o Copilot Chat antes de atualizar as instruções

> [!TIP]
> **Abra o Copilot Chat**
>
> Antes de iniciar os próximos passos, retorne ao codespace, abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa.

Para observar o impacto das instruções personalizadas, envie um prompt com o arquivo atual. Depois, atualize o arquivo e envie o mesmo prompt novamente.

1. Feche as abas abertas no editor para limitar o contexto.
2. Abra `src/lib/publishers.ts` para indicar onde o helper deve ficar.
3. Selecione **Agent** no seletor de agentes do painel de chat.

   ![Captura de tela do seletor de modo no painel de chat](../../../_images/shared-chat-mode-selector.png)

4. Envie o seguinte prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. O Copilot explorará o projeto e aplicará as atualizações, geralmente no arquivo do helper e em seus testes.
6. Observe que o helper proposto é uma função tipada que recebe um cliente `db` como primeiro argumento e retorna uma matriz tipada de editoras — isso vem das convenções da camada de dados em `.github/instructions/drizzle.instructions.md`.
7. Observe que o código proposto não contém comentários TSDoc nem cabeçalho no nível do arquivo.

> [!CAUTION]
> Como o Copilot é probabilístico, existe a chance de ele adicionar comentários mesmo sem instrução. Nesse caso, tudo bem — o objetivo é observar a melhoria de consistência após a atualização das instruções.

## Adicionar um novo padrão ao repositório

Como destacado anteriormente, `.github/copilot-instructions.md` foi criado para fornecer informações do projeto ao Copilot. Vamos documentar os padrões de código do repositório.

1. Abra novamente `.github/copilot-instructions.md`.
2. Localize a seção **Code formatting requirements**, próxima à linha 27.
3. Adicione estas linhas em Markdown logo abaixo dos padrões existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve `copilot-instructions.md`.

> [!TIP]
> Os arquivos de instruções podem ser criados no nível do repositório para orientação global ou com escopo de tipo de arquivo. O arquivo principal é o local correto para padrões globais.

## Executar novamente o prompt e observar a alteração

1. Retorne ao Copilot Chat e selecione **New Chat**.
2. Abra novamente `src/lib/publishers.ts`.
3. Envie o mesmo prompt usado antes:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Observe que o arquivo agora começa com um bloco de comentário semelhante a:

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. Observe que a função agora contém um comentário TSDoc semelhante a:

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Você orientou o Copilot a seguir um novo padrão e aplicá-lo ao código usado no próximo exercício.

## Fazer commit das instruções e enviar a branch

Os arquivos de instruções são ativos do repositório e seguem o mesmo fluxo de controle de versão.

1. Abra um novo terminal com <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
2. Confirme as alterações executando:

   ```bash
   git status
   ```

3. Prepare e faça commit das instruções e de todos os arquivos alterados pelo Copilot:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # Se o git status mostrar atualizações adicionais de suporte (por exemplo testes), adicione esses arquivos também.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. Envie a branch:

   ```bash
   git push -u origin custom-instructions
   ```

## Criar e integrar um pull request

Com a branch enviada, crie um pull request associado à issue de atualização das instruções no backlog.

1. Abra o Copilot Chat no codespace.
2. Pressione <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) e selecione **Agent**.
3. Peça ao Copilot que encontre a issue relacionada ao arquivo de instruções e crie um PR a partir da branch atual:

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. O Copilot encontrará a issue e criará o PR.
5. Quando solicitado a **Allow** que o Copilot execute ações no GitHub, revise o comando e conceda permissão.
6. Depois que o PR estiver criado, peça ao Copilot que o integre e retorne sua branch local para `main`:

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Quando solicitado a **Allow** que o Copilot execute ações no GitHub e comandos no terminal em seu nome, revise o comando e conceda permissão.

Agora você criou e integrou um pull request com a ajuda do GitHub Copilot.

## Resumo e próximos passos

Neste exercício, você explorou como o Copilot obtém contexto dos arquivos de instruções e usou o Copilot Chat no VS Code para:

- enviar um prompt de geração de código e observar o resultado com as instruções existentes;
- adicionar um novo padrão global ao `.github/copilot-instructions.md`;
- executar novamente o mesmo prompt e observar a adoção do novo padrão no código proposto;
- fazer commit da atualização das instruções e da base do helper em `main`, para que o próximo exercício possa se basear nelas.

Em seguida, você colocará essas instruções em prática no [modo agente][next-lesson] enquanto o Copilot adiciona um novo recurso ao código.

## Recursos

- [Arquivos de instruções para personalizar o GitHub Copilot][instruction-files]
- [Práticas recomendadas para criar instruções personalizadas][instructions-best-practices]
- [5 dicas para escrever melhores instruções personalizadas para o Copilot][copilot-instructions-five-tips]
- [Instruções personalizadas para o GitHub Copilot][personal-instructions]
- [Awesome Copilot — uma coleção de arquivos de instruções e outros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
