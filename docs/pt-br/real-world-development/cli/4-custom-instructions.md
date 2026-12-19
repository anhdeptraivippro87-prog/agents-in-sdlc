---
title: "Lição 4 - Instruções personalizadas"
description: "Adicione instruções do repositório e observe o Copilot aplicá-las ao trabalho."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

As instruções personalizadas oferecem contexto persistente sobre padrões de código, arquitetura e documentação.

Nesta lição, você vai explorar `.github/copilot-instructions.md` e os arquivos em `.github/instructions`, comparar o comportamento antes e depois de uma instrução e confirmar a atualização em `main`.

## Cenário

O projeto da equipe exige testes para a camada de dados e padrões específicos de código. Você pode registrar esses requisitos em arquivos de instrução para que o Copilot os considere nas novas alterações.

## Explorar as instruções

1. Abra `.github/copilot-instructions.md`.
2. Revise os padrões de código e a estrutura do repositório.
3. Abra os arquivos em `.github/instructions`.
4. Use uma solicitação antes e depois da atualização para comparar a saída.

## Adicionar uma instrução

Adicione abaixo da seção de padrões de formatação:

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
```

Confirme e mescle a alteração em `main`. Nas próximas lições, o agente aplicará essa instrução ao fluxo de qualidade.

## Próximos passos

Continue para [Lição 5 - Habilidades do agente][next-lesson].

[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
