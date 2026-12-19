---
title: "Lição 3 - Modos de agente: Plan e Autopilot"
description: "Use o modo Plan para concordar com uma abordagem, o Autopilot para criar a filtragem a partir de uma issue e o modo Interactive para revisar o resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Você começou adicionando uma funcionalidade pequena. Mudanças maiores exigem um processo mais robusto. O GitHub Copilot CLI se integra ao fluxo existente da equipe para ajudar a construir as coisas certas da maneira certa.

Nesta lição, você vai:

- iniciar uma conversa nova a partir de uma issue do GitHub.
- definir requisitos no modo Plan.
- implementar a funcionalidade no modo Autopilot.
- revisar o código.
- validar a funcionalidade em um navegador encaminhado.

## Cenário

O catálogo do Tailspin Toys está crescendo e os visitantes precisam filtrar jogos por categoria e editora. Use o modo Plan para esclarecer os detalhes antes da implementação e o modo Autopilot para autorizar uma implementação delimitada.

## Modos de conversa

O **modo de conversa** controla o grau de autonomia do agente. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar os modos:

- **Interactive**: você e o agente trabalham juntos.
- **Plan**: o agente cria um plano antes de editar os arquivos.
- **Autopilot**: o agente trabalha de forma autônoma, executa testes e continua até concluir a tarefa.

## Iniciar a partir da issue

1. Retorne ao Codespace e atualize `main`.
2. Confirme que o PR das classificações por estrelas foi mesclado.
3. Crie uma branch:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

4. Inicie o Copilot CLI:

   ```bash
   copilot --yolo
   ```

5. Abra a aba **Issues**, selecione todas as issues e escolha **Allow users to filter games by category and publisher**.
6. Adicione a issue ao prompt e retorne à aba **Session**.

## Planejar a funcionalidade

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar no modo Plan.
2. Depois da referência à issue, envie:

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. Revise o plano e peça ajustes que não correspondam às suas decisões.

## Aprovar o Autopilot

Selecione **Accept plan and build on autopilot (recommended)**, confirme que o indicador mostra **Autopilot** e acompanhe a implementação e as verificações.

> [!NOTE]
> A aprovação pode iniciar a implementação imediatamente. Revise o plano primeiro e resolva dependências ausentes ou conflitos de porta antes de considerar as verificações concluídas.

## Revisar e verificar a implementação

1. Entre no modo Interactive.
2. Execute `/diff` e inspecione a implementação e os testes.
3. Compare o resultado com a issue e com as decisões feitas no planejamento.
4. Peça ao Copilot que corrija eventuais falhas nas verificações.

## Resumo e próximos passos

Você usou modos diferentes para criar e revisar uma funcionalidade. Em seguida, aprofunde a configuração do projeto com [instruções personalizadas][next-lesson].

[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
