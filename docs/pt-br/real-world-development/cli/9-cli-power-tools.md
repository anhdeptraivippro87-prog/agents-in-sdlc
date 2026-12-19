---
title: "Lição 9 - Comandos de barra no GitHub Copilot CLI"
description: "Explore comandos de barra para gerenciar contexto, selecionar modelos, compartilhar sessões e delegar opcionalmente ao agente de nuvem."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como uma boa ferramenta de CLI, o GitHub Copilot CLI inclui comandos de barra para interação avançada. Você já usou comandos como `/diff`, `/mcp`, `/skills`, `/agent` e `/pr`. Nesta lição, você explorará outros comandos úteis.

Nesta lição, você vai:

- usar `/context` e `/compact` para entender como o Copilot gerencia o contexto.
- usar `/model` para explorar os modelos disponíveis.
- aprender como `/share` pode exportar ou compartilhar uma sessão.
- explorar opcionalmente `/fleet`, worktrees e delegação ao agente de nuvem.

## Gerenciar o contexto

1. Retorne ao Codespace e execute `/context`.
2. Observe o modelo, o uso de tokens e a divisão do contexto.
3. Execute `/compact` para compactar a conversa.
4. Execute `/context` novamente e compare o resultado.

> [!NOTE]
> O Copilot CLI compacta o contexto automaticamente conforme o limite da janela aumenta. Use `/compact` para escolher o momento. Use `/clear` ou `/new` ao mudar para uma tarefa não relacionada.

## Escolher o modelo

Execute `/model`, explore os modelos disponíveis e mantenha o modelo atual ou selecione outro.

## Compartilhar uma sessão

O comando `/share` pode exportar uma sessão para Markdown ou HTML, criar um link compartilhável ou publicar um gist no GitHub.

1. Execute `/help` e revise as opções de `/share` disponíveis na sua versão.
2. Se quiser compartilhar, escolha `/share file` para uma exportação local.
3. Revise o conteúdo exportado antes de enviá-lo.

Não publique conteúdo do repositório ou da conversa que sua equipe não pretenda compartilhar.

## Opcional: escalar ou delegar

- `/fleet` divide subtarefas independentes entre subagentes.
- `/worktree` cria uma worktree isolada.
- `/delegate` envia uma tarefa ao agente de nuvem do Copilot.

Esses comandos podem criar trabalho adicional ou trabalho remoto. Use uma tarefa nova e bem delimitada e revise o resultado pelo fluxo normal.

## Resumo e próximos passos

Os comandos de barra permitem configurar o Copilot CLI, compartilhar sessões e verificar o que ocorre nos bastidores. Continue na [revisão final][next-lesson].

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
