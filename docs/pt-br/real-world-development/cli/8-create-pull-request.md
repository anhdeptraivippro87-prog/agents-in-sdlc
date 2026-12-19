---
title: "Lição 8 - Criar um pull request"
description: "Revise a alteração completa, autorize a mesclagem e acompanhe a funcionalidade até o destino."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Depois de implementar e validar a funcionalidade, revise o conjunto completo de alterações antes de abrir um pull request.

## Revisar a alteração

1. Execute `/diff` e inspecione os arquivos alterados.
2. Compare o resultado com a issue e o plano.
3. Revise os testes e as verificações.
4. Confirme a evidência do Playwright e a revisão do agente de QA.
5. Solicite correções quando necessário.

## Criar e mesclar o PR

1. Solicite ao agente padrão que prepare o commit.
2. Execute `/pr create`.
3. Revise o título, a descrição e as verificações.
4. Selecione **Merge pull request** somente depois de concluir a revisão.

> [!WARNING]
> A aprovação pode iniciar ações como confirmação, mesclagem ou abertura de PR. Revise o repositório e o estado da branch antes de autorizar.

## Próximos passos

Continue para [Lição 9 - Comandos de barra][next-lesson].

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
