---
title: "Exercício 1 - Instruções personalizadas (VS Code)"
description: "Adicione instruções personalizadas e observe como elas alteram o trabalho do Copilot no VS Code."
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O contexto é essencial ao trabalhar com IA generativa. Os [arquivos de instrução][instruction-files] ajudam a explicar como o código deve ser criado.

Nesta lição, você vai:

- explorar instruções do repositório e arquivos com escopo por caminho;
- gerar uma parte da funcionalidade de filtragem;
- adicionar um padrão ao `.github/copilot-instructions.md`;
- confirmar as alterações no `main`.

## Explorar os arquivos de instrução

1. Abra `.github/copilot-instructions.md`.
2. Observe a descrição do projeto e as seções **Code standards**, **Scripts** e **Repository Structure**.
3. Abra `.github/instructions/unit-tests.instructions.md` e revise o campo `applyTo`.
4. Abra os arquivos de instrução relacionados ao Astro, ao Drizzle e aos testes.

## Adicionar uma regra ao repositório

Adicione abaixo dos padrões existentes em `.github/copilot-instructions.md`:

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

Repita o prompt usado para gerar o primeiro trecho da funcionalidade e compare o resultado.

> [!CAUTION]
> A saída gerada pode variar. O objetivo é observar a mudança de tendência após atualizar as instruções, não reproduzir exatamente o mesmo código.

## Próximos passos

Continue para [Exercício 2 - Modo agente][next-lesson].

[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[next-lesson]: ../2-agent-mode/
