---
title: "Lição 2 - Adicionar classificações por estrelas: uma vitória rápida"
description: "Use o Copilot CLI para fazer uma pequena alteração nos cartões dos jogos, revisá-la em um navegador encaminhado e mesclá-la como seu primeiro pull request."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Agora que você instalou o Copilot CLI e experimentou uma conversa, é hora de fazer sua primeira alteração no projeto. Comece com algo pequeno: os jogos já têm uma classificação por estrelas nos dados, mas os cartões da página inicial ainda não a exibem. Solicite ao agente que apresente essa informação, revise a alteração e mescle-a como seu primeiro pull request.

Nesta lição, você vai:

- iniciar uma conversa focada do Copilot em uma branch de funcionalidade.
- solicitar ao agente que faça uma pequena alteração no projeto.
- revisar a alteração com `/diff`.
- executar o aplicativo para confirmar a alteração em um navegador encaminhado.
- abrir e mesclar seu primeiro pull request.

## Cenário

Cada jogo no Tailspin Toys pode ter uma classificação por estrelas, e ela já aparece na página de detalhes. Os cartões da página inicial mostram apenas título, categoria, editora e descrição. Como aquecimento, peça ao agente que exiba a classificação existente em cada cartão.

## Anatomia de uma conversa

Uma **conversa** é onde você trabalha com o Copilot CLI em uma tarefa. Ao contrário do aplicativo Copilot, uma conversa normal da CLI usa o repositório e a branch Git atualmente selecionados no terminal.

Dentro de uma conversa, você verá os prompts e as respostas do agente, a atividade das ferramentas enquanto ele explora e edita arquivos e as alterações que pode inspecionar com `/diff`.

## Iniciar uma conversa e solicitar a alteração

1. Retorne ao seu Codespace.
2. Abra o terminal com <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux), se necessário.
3. Inicie o Copilot:

   ```bash
   copilot --yolo
   ```

4. Execute `/new` e pressione <kbd>Enter</kbd>.
5. Use este prompt:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

O Copilot explora o projeto, localiza os arquivos usados para exibir detalhes dos jogos e cria o código necessário.

## Revisar o diff

Todas as alterações geradas por IA devem ser revisadas antes da mesclagem.

1. Execute `/diff` e inspecione cada arquivo alterado.
2. Confirme que o cartão mostra a classificação numérica quando ela existe e `No rating yet` quando `starRating` é `null`.
3. Confirme que os testes cobrem os dois estados.
4. Revise os resultados das verificações e peça ao Copilot que corrija eventuais falhas.

> [!NOTE]
> Como todas as ferramentas de IA generativa, o Copilot é probabilístico e não determinístico. Revise o comportamento em vez de esperar uma implementação exata.

## Abrir e mesclar o primeiro pull request

1. Solicite ao agente padrão que confirme a alteração.
2. Execute `/pr create`.
3. Abra o PR pela URL exibida pelo Copilot CLI.
4. Revise os arquivos alterados e as verificações.
5. Se estiver pronto, selecione **Merge pull request** e confirme a mesclagem.
6. Execute `/exit`.
7. Atualize `main`:

   ```bash
   git checkout main
   git pull
   ```

## Resumo e próximos passos

Você criou sua primeira alteração com o GitHub Copilot CLI. Em seguida, [inicie a partir da issue de filtragem e use os modos Plan e Autopilot][next-lesson] para criar uma funcionalidade maior.

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
