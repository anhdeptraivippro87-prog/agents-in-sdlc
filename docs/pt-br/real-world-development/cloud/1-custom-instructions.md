---
title: "Exercício 1 - Instruções personalizadas (agente de nuvem)"
description: "Configure instruções personalizadas para orientar o agente de nuvem do GitHub Copilot."
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O contexto é essencial ao trabalhar com IA generativa. Os arquivos de instrução permitem informar ao Copilot não apenas o que você deseja, mas também como deseja que o trabalho seja feito.

Nesta lição, você vai:

- explorar instruções personalizadas em nível de repositório e arquivos com escopo por caminho.
- adicionar uma nova regra ao `.github/copilot-instructions.md`.

> [!NOTE]
> Ao contrário dos workshops do VS Code e da CLI, o agente de nuvem trabalha de forma assíncrona no GitHub. Você verá o efeito das instruções ao revisar os pull requests produzidos pelo agente.

## Arquivos de instrução

O arquivo `.github/copilot-instructions.md` fornece contexto do projeto a todas as solicitações. Os arquivos `.github/instructions/*.instructions.md` fornecem instruções específicas por linguagem, tipo de arquivo ou tarefa.

1. Abra `.github/copilot-instructions.md`.
2. Revise as seções **Code standards**, **Scripts** e **Repository Structure**.
3. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`.
4. Revise os arquivos de instrução disponíveis no projeto.

## Adicionar um padrão do repositório

Adicione ao `.github/copilot-instructions.md`, abaixo dos padrões de formatação existentes:

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

Salve o arquivo, confirme a alteração e mescle-a em `main`. O agente de nuvem usará as instruções da branch indicada pela issue.

## Resumo e próximos passos

Você adicionou um padrão do repositório que deve ser aplicado pelo agente de nuvem. Continue para [Exercício 2 - Agente de nuvem do GitHub Copilot][next-lesson].

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
