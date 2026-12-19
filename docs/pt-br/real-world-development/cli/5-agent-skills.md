---
title: "Lição 5 - Habilidades de agente"
description: "Personalize uma habilidade reutilizável para executar verificações de qualidade."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

As habilidades são arquivos reutilizáveis que descrevem como executar uma tarefa especializada.

Nesta lição, você vai revisar a habilidade `quality-checks`, personalizar seu formato de relatório e executar as verificações do projeto.

## Personalizar a habilidade

1. Localize a habilidade `quality-checks` em `.github/skills`.
2. Revise os comandos de teste, lint e verificação de tipos.
3. Ajuste o relatório para que indique claramente o status de cada verificação.
4. Execute a habilidade no Copilot CLI.

## Revisar os resultados

Confirme que os resultados incluem:

- testes unitários;
- lint;
- verificação de tipos;
- falhas específicas e próximos passos.

Não considere o resumo do agente suficiente: revise a saída real e corrija eventuais problemas.

## Próximos passos

Continue para [Lição 6 - MCP com Playwright][next-lesson].

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
