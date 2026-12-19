---
title: "Exercício 3 - Agentes personalizados"
description: "Defina um agente especializado e atribua uma tarefa a ele."
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Os [agentes personalizados][custom-agents] permitem criar assistentes especializados para tarefas específicas. Eles são definidos por arquivos Markdown em `.github/agents` ou em `~/.copilot/agents`.

Cada arquivo contém frontmatter YAML com `name` e `description`, seguido de instruções que orientam o comportamento do agente.

## Cenário

A equipe do Tailspin Toys quer melhorar a acessibilidade do site e implementar um modo de alto contraste. Um agente personalizado de acessibilidade pode aplicar diretrizes, testar alternativas e manter padrões consistentes.

## Revisar o agente de acessibilidade

1. Abra o arquivo do agente em `.github/agents`.
2. Revise o nome, a descrição e as instruções.
3. Observe quais ferramentas e habilidades o agente pode usar.

## Atribuir o trabalho

Crie uma issue ou atribua uma issue existente ao agente personalizado de acessibilidade. Defina claramente o comportamento esperado, os critérios de acessibilidade e a forma de validar o resultado.

> [!NOTE]
> Não existe uma única maneira correta de criar um agente personalizado. Teste e itere até encontrar uma configuração adequada ao ambiente da equipe.

[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
