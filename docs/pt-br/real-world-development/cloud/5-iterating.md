---
title: "Exercício 5 - Iterar sobre o trabalho do GitHub Copilot"
description: "Revise pull requests geradas pelo agente e solicite melhorias quando necessário."
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Ao longo deste workshop, você trabalhou com o GitHub Copilot em tarefas de documentação, funcionalidades e acessibilidade. Agora, revise as alterações geradas e use o processo normal de DevOps.

## Segurança

O agente de nuvem trabalha de forma assíncrona em um ambiente protegido:

- o Copilot tem acesso de leitura ao repositório e acesso de escrita à branch usada pelo agente;
- o trabalho é executado no GitHub Actions em um ambiente temporário;
- os fluxos de trabalho exigem aprovação humana;
- o acesso a recursos externos é limitado por padrão.

## Revisar a documentação gerada

1. Retorne ao repositório no GitHub.
2. Selecione **Pull Requests**.
3. Abra o pull request relacionado à documentação.
4. Aguarde a conclusão do trabalho, se o PR estiver marcado como **WIP**.
5. Selecione **Files changed** e revise todas as alterações.
6. Solicite ajustes com comentários específicos quando necessário.

## Revisar outras funcionalidades

Compare cada pull request com a issue, revise testes e comportamento e confirme que as alterações seguem as instruções do projeto.

## Próximos passos

Depois da revisão e das verificações, aproxime os resultados da branch padrão ou solicite uma nova rodada de alterações. Continue aprendendo com os outros workshops disponíveis no repositório.
