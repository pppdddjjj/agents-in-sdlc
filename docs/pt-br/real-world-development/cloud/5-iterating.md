---
title: "Exercício 5: Iterar no trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revise o trabalho

Durante este laboratório, você trabalhou com o GitHub Copilot em várias tarefas para melhorar a experiência e adicionar funcionalidades. Você pediu ao Copilot que documentasse o código, criasse um recurso de jogos relacionados para a equipe de design iterar e implementasse recursos de acessibilidade, incluindo alternâncias para os modos de alto contraste e claro. Agora, vamos explorar as alterações e, se necessário, orientar o Copilot para aprimorar o trabalho.

### Cenário

Os fundamentos do design de software e do DevOps não mudam com a IA generativa. Sempre revisamos o código gerado e seguimos o processo normal de DevOps. Portanto, vamos revisar as sugestões do GitHub Copilot para a documentação, os jogos relacionados e os recursos de acessibilidade antes de habilitar a revisão para o restante da equipe.

## Segurança e agente de nuvem do GitHub Copilot

Como o agente de nuvem executa tarefas de forma assíncrona e sem supervisão direta, há restrições de segurança:

- O Copilot tem acesso de leitura ao repositório e acesso de gravação **somente** ao branch usado para o código.
- O agente de nuvem é executado no GitHub Actions, em um ambiente separado e temporário.
- Workflows do GitHub Actions precisam de aprovação humana antes de serem executados.
- [O acesso a recursos externos é limitado por padrão](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluindo servidores MCP.

## Revise a documentação gerada

Vamos começar pelo primeiro pull request (PR) criado pelo agente de nuvem do GitHub Copilot: adicionar documentação ao código. Você fará isso na interface padrão de PRs do GitHub.com.

> [!NOTE]
> Ao abrir o PR, você talvez veja um aviso de que o firewall bloqueou o GitHub Copilot. Isso é **esperado**: por padrão, o acesso do Copilot a recursos externos, incluindo servidores MCP, é limitado. Se quiser, você pode [personalizar ou desabilitar o firewall do agente de nuvem][agent-firewall].

1. Volte ao repositório no github.com.
2. Selecione **Pull Requests** para abrir a lista de PRs.
3. Abra o pull request com título semelhante a **Add missing documentation**.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando, o PR terá a indicação **[WIP]**. Aguarde a conclusão, que pode levar alguns minutos.

4. Quando o PR estiver pronto, selecione a guia **Files changed** e revise as alterações.

    ![Guia Files changed](../../../_images/shared-pr-files-changed.png)

5. Explore o código atualizado, que inclui comentários TSDoc e outra documentação. As alterações exatas variam. Procure comentários TSDoc, convenções de TypeScript e cabeçalhos de comentários, derivados dos arquivos de instruções personalizados vistos no início do Exercício 2.
6. Depois da revisão, volte à guia **Conversation** e role a página para baixo.
7. Você verá um indicador se algum workflow estiver aguardando aprovação.
8. Se houver workflows aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)

9. Os workflows serão adicionados à seção de verificações do pull request. As verificações do projeto devem ser aprovadas para o aplicativo Astro. Isso pode levar alguns minutos.

## Peça alterações ao GitHub Copilot

Trabalhar com o Copilot em um pull request não é uma via de mão única. Você pode mencioná-lo em comentários do PR ou comentários em linha no código. O Copilot verá esses comentários e iniciará outra sessão para atendê-los. Como os resultados não são determinísticos, não há um texto único a recomendar. Algumas ideias:

- adicionar cabeçalhos de comentário no início de cada arquivo de código;
- adicionar comentários TSDoc a arquivos TypeScript e Astro;
- criar um README que descreva a estrutura do aplicativo Astro.

1. Comente uma alteração na documentação gerada e marque **@copilot**, como faria com outra pessoa. Use uma das ideias acima ou solicite outra melhoria.
2. Selecione **View Session** para acompanhar o trabalho do Copilot. Observe que ele inicia uma nova sessão.
3. Selecione **Back to pull request** para voltar ao PR.

    ![Voltar ao pull request](../../../_images/ex7-back-to-pr.png)

4. Quando o Copilot terminar, aparecerá um novo commit no PR.
5. Selecione **Files changed** e revise as alterações.

Continue iterando até ficar satisfeito. Depois, marque o PR como pronto para revisão e mescle-o.

![Marcar PR como pronto para revisão](../../../_images/ex7-ready-for-review.png)

## Revise o recurso de jogos relacionados

Agora, volte ao PR criado pelo Copilot para exibir jogos relacionados na página de detalhes.

1. Volte ao repositório no GitHub.com.
2. Selecione a guia **Pull Requests**.
3. Selecione o PR com um título semelhante a **Show related games on the game details page**.
4. Selecione **Files changed** para revisar o código.
5. Depois da revisão, volte à guia **Conversation** e role para baixo.
6. Verifique se há um indicador de workflows aguardando aprovação.
7. Se houver, selecione **Approve and run workflows**.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)

8. Confira se as verificações do projeto foram aprovadas.
9. **Opcional:** teste o recurso no Codespace. Abra o terminal, substitua `<branch-name>` pelo nome do branch criado pelo Copilot (por exemplo, **copilot/fix-8**) e execute:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

O Copilot criou o recurso de jogos relacionados. Você pode pedir atualizações iterativamente por meio de comentários na guia **Conversation**, como ajustar a quantidade de jogos relacionados ou adicionar cabeçalhos de comentários e comentários TSDoc.

## Revise os recursos de acessibilidade

Por fim, revise os recursos de acessibilidade implementados pelo agente personalizado. Esse PR deve incluir o modo de alto contraste solicitado no Exercício 3 e o modo claro solicitado no centro de controle no Exercício 4.

1. Volte ao repositório no GitHub.com.
2. Selecione a guia **Pull Requests**.
3. Selecione o PR com um título semelhante a **Add high contrast mode to website**.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando, o PR terá a indicação **[WIP]**. Aguarde a conclusão.

4. Selecione **Files changed** para revisar o código gerado.
5. Revise a implementação, especialmente:
   - os componentes de interface para alternar entre modos;
   - o uso de armazenamento local para persistir as preferências;
   - as alterações de estilo dos modos de alto contraste e claro;
   - os atributos de acessibilidade, como rótulos ARIA e navegação pelo teclado;
   - o código JavaScript/TypeScript que controla a alternância.
6. Volte à guia **Conversation** e role para baixo.
7. Verifique se há workflows aguardando aprovação.
8. Se houver, selecione **Approve and run workflows**.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)

9. Confira se as verificações do projeto foram aprovadas.
10. **Opcional:** teste os recursos no Codespace. Obtenha o branch criado pelo Copilot:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    Inicie o aplicativo e teste os modos de alto contraste e claro no navegador. Confirme se funcionam e se as preferências persistem após recarregar a página.

Observe como o agente personalizado de acessibilidade orientou o Copilot a implementar os recursos seguindo práticas recomendadas. Se encontrar problemas de acessibilidade ou oportunidades de melhoria, mencione **@copilot** em um comentário e solicite atualizações.

## Exercício opcional — continue delegando

O agente de nuvem funciona melhor quando você pode delegar itens reais do backlog e cuidar de outras tarefas. Para desenvolver esse hábito, crie mais algumas issues no repositório e atribua-as ao Copilot. Algumas ideias:

- criar um formulário de interesse de apoiadores na página de detalhes do jogo;
- implementar paginação na lista de jogos;
- adicionar validação de entrada e tratamento de erros aos auxiliares de acesso a dados.

## Resumo

Você concluiu o ambiente do agente de nuvem. Durante estas lições, você:

- **inspecionou os arquivos de instruções personalizados** incluídos no repositório e viu seu efeito no trabalho do agente;
- **atribuiu issues ao agente de nuvem do Copilot** e acompanhou a configuração, o planejamento e a execução assíncrona;
- **criou e usou um agente personalizado** de acessibilidade para adicionar modos de alto contraste e claro;
- **usou a página de agentes do Copilot como centro de controle** para acompanhar e orientar a sessão;
- **revisou e iterou nos pull requests do agente de nuvem**, mencionando `@copilot` e aprovando workflows.

## Revisão e próximos passos

Você concluiu o ambiente do agente de nuvem. Se quiser continuar explorando os recursos de agentes, os outros ambientes complementam o que você praticou:

- 🖥️ **[Ambiente do VS Code](../../vscode/)** — explore o modo de agente do Copilot Chat e a integração MCP diretamente no IDE.
- 💻 **[Ambiente do CLI](../../cli/)** — entregue duas alterações revisadas no terminal usando os modos Plan e Autopilot, skills de agente, um agente de QA personalizado, Playwright MCP, Agent Merge e uma ponte opcional `/delegate` para o agente de nuvem.

No seu repositório, experimente estas ideias:

- atribua uma issue de refatoração ou cobertura de testes ao agente de nuvem;
- crie um agente personalizado para outro domínio;
- configure `copilot-setup-steps.yml` para outra pilha de tecnologias.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas para o workflow de configuração do agente de nuvem][cloud-agent-best-practices]
- [Configurar o firewall do agente de nuvem][agent-firewall]

---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
