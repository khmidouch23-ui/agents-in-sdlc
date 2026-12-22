---
title: "Lição 9 - Comandos de barra no GitHub Copilot CLI"
description: "Explore comandos de barra para gerenciar contexto, selecionar modelos, compartilhar sessões e delegar opcionalmente à nuvem."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como toda boa ferramenta de linha de comando, o GitHub Copilot CLI inclui vários comandos de barra para interação. Eles permitem acessar funcionalidades avançadas, informações internas e opções de configuração. Você já usou comandos como `/diff`, `/mcp`, `/skills`, `/agent` e `/pr`. Vamos explorar outros úteis.

Nesta lição, você vai:

- usar `/context` e `/compact` para entender como o Copilot gerencia o contexto da conversa;
- usar `/model` para explorar os modelos disponíveis;
- aprender como `/share` exporta ou compartilha uma sessão;
- explorar comandos opcionais para trabalho paralelo, worktrees e delegação ao agente de nuvem.

## Cenário

O fluxo principal da CLI está concluído. Agora vamos analisar mais algumas capacidades: gerenciar contexto, trocar modelos, compartilhar sessões e, opcionalmente, delegar trabalho ao [agente de nuvem do Copilot][about-cloud-agent].

## Explorar o contexto do Copilot CLI

Em tarefas maiores ou mais complexas, você pode atingir o limite da janela de contexto do modelo. O Copilot CLI compacta a conversa automaticamente quando necessário e permite inspecionar ou compactar o contexto com comandos de barra.

1. Retorne ao codespace e inicie o Copilot CLI a partir da raiz do repositório, caso ainda não esteja aberto.
2. Digite:

   ```plaintext
   /context
   ```

3. Observe o modelo, o uso atual de tokens e como o contexto é dividido entre instruções de sistema, ferramentas, mensagens e espaço livre.
4. Compacte a conversa:

   ```plaintext
   /compact
   ```

5. Digite `/context` novamente e compare o resultado. Pode haver pouca diferença se a conversa já for pequena.

> [!NOTE]
> O Copilot CLI compacta o contexto automaticamente quando a janela se aproxima do limite. Use `/compact` para escolher o momento. Use `/clear` ou `/new` ao mudar para uma tarefa não relacionada e começar uma conversa nova.

## Escolher seu modelo

Modelos diferentes têm pontos fortes diferentes e cada pessoa desenvolvedora pode preferir um modelo distinto. O Copilot CLI permite listar e selecionar o modelo a ser usado.

1. Digite:

   ```plaintext
   /model
   ```

2. Explore os modelos disponíveis e as informações de uso.
3. Mantenha o modelo atual, selecione outro ou pressione <kbd>Esc</kbd> para fechar a lista.

## Compartilhar uma sessão

Trabalhar em equipe e compartilhar aprendizados ajuda todos a melhorar o uso de ferramentas de IA. O comando `/share` pode exportar uma sessão para um arquivo Markdown ou HTML, criar um link compartilhável ou publicar um gist do GitHub.

1. Digite `/help` e revise as opções de `/share` disponíveis na versão instalada.
2. Se quiser compartilhar esta sessão, escolha o destino adequado, como `/share file` para exportar um Markdown local.
3. Revise o conteúdo exportado antes de enviá-lo ou publicá-lo. Exportações de sessão podem incluir prompts, respostas e detalhes do projeto.

A publicação de um link ou gist é opcional. Não publique conteúdo do repositório ou da conversa que sua equipe não pretenda compartilhar.

## Opcional: expandir ou delegar

O workshop principal está concluído. O Copilot CLI também oferece comandos para tarefas maiores:

- `/fleet` pode dividir subtarefas independentes entre subagentes e executá-las em paralelo.
- `/worktree` pode criar um worktree Git isolado para uma tarefa separada.
- `/delegate` pode enviar uma tarefa ao agente de nuvem do Copilot, que trabalha de forma assíncrona e pode abrir um pull request.

Esses comandos são opcionais porque podem criar worktrees ou trabalho remoto adicionais. Antes de experimentá-los, inicie uma tarefa nova e bem definida e revise o resultado pelo fluxo normal. Para aprofundar o uso de agentes assíncronos, continue no [workshop do agente de nuvem][cloud-workshop].

## Resumo e próximos passos

Os comandos de barra permitem configurar o Copilot CLI, compartilhar sessões e visualizar o que acontece nos bastidores. Nesta lição, você:

- usou `/context` e `/compact` para entender a gestão de contexto;
- usou `/model` para explorar os modelos disponíveis;
- aprendeu como `/share` exporta ou compartilha uma sessão;
- explorou opções para trabalho paralelo, worktrees e delegação ao agente de nuvem.

Há mais comandos de barra disponíveis para você explorar com o Copilot CLI. Vamos concluir a jornada [revisando o que aprendemos][next-lesson] e indicando próximos passos.

## Recursos

- [Referência de comandos do Copilot CLI][cli-reference]
- [Gerenciamento de contexto no Copilot CLI][context-management]
- [Sobre o agente de nuvem do GitHub Copilot][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
