---
title: "Exercício 2 - Adicionar funcionalidades com o modo de agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Até as atualizações mais simples de um aplicativo podem exigir alterações em vários arquivos e a execução de testes. O fluxo de trabalho costuma envolver localizar os arquivos necessários, fazer alterações, executar testes, depurar e descobrir o que ficou faltando. O modo de agente do Copilot ajuda a coordenar essas etapas.

No modo de agente, o Copilot trabalha de forma mais autônoma no IDE. Ele explora a estrutura do projeto, faz as alterações necessárias, executa tarefas como testes e corrige erros encontrados. Vamos usá-lo para adicionar funcionalidades ao site.

> [!NOTE]
> Embora os nomes sejam semelhantes, o modo de agente e o agente de nuvem oferecem experiências diferentes. O modo de agente trabalha no IDE, com ciclos rápidos de feedback e interação. O agente de nuvem trabalha de forma assíncrona, como uma pessoa da equipe, e interage por meio de issues e pull requests.

Neste exercício, você vai aprender:

- como o modo de agente explora o projeto, identifica arquivos e coordena alterações;
- como implementar funcionalidades na interface e na camada de dados;
- como revisar alterações e testes antes de mesclar o código.

## Cenário

À medida que a lista de jogos cresce, você quer permitir a filtragem por categoria e editora. No exercício anterior, você adicionou um auxiliar de editoras. Agora, conclua com o modo de agente o restante do trabalho na camada de dados, na interface e nos testes.

## Execute o site da Tailspin Toys

Antes de fazer alterações, explore o site para entender as funcionalidades atuais. O site de financiamento coletivo para jogos de tabuleiro com temática de desenvolvimento permite listar jogos e exibir detalhes. É um único aplicativo Astro que renderiza páginas como HTML estático durante a compilação. As páginas consultam diretamente um banco de dados SQLite local no frontmatter, usando o Drizzle ORM. Não há uma API de backend separada nem framework de interface no cliente. Os auxiliares reutilizáveis de acesso a dados ficam em `src/lib/`, e a interatividade usa pequenos elementos `<script>` do Astro com APIs padrão do DOM.

### Inicie o site

Uma tarefa `npm run dev` inicia o servidor de desenvolvimento Astro. Execute-a no GitHub Codespace:

1. Volte ao codespace. Você deverá estar no branch `main` depois do exercício anterior.
2. Abra um terminal pressionando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crie um branch para o trabalho de filtragem:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicie o site:

   ```bash
   npm run dev
   ```

   Quando o servidor Astro estiver pronto, verá uma mensagem semelhante a:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Se uma janela pedir para abrir `http://localhost:4321` em um navegador, feche-a selecionando **x**.

5. Abra o site mantendo pressionada a tecla <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux) e selecionando `http://localhost:4321` no terminal.

> [!NOTE]
> Em um codespace, selecionar o link localhost no terminal redireciona para `https://<your-codespace-name>-4321.app.github.dev/`, um túnel privado para o servidor do codespace.

### Explore o site

Os principais recursos do site são:

- **Home Page**: exibe a lista de jogos de tabuleiro, com títulos, imagens e descrições.
- **Game Details Page**: ao selecionar um jogo, você verá uma página com mais informações, como título, descrição, editora e categoria.

## Explore o backlog com o Copilot

> [!TIP]
> **Abra o Copilot Chat**
>
> Antes de continuar, volte ao codespace, abra o painel Copilot Chat e selecione **New Chat**. O modo e o modelo variam por exercício, e cada etapa indicará quando isso for importante.

O site já funciona, mas queremos adicionar recursos. O modelo do projeto cria automaticamente um backlog de issues. Peça ao GitHub Copilot para mostrá-las.

1. Selecione **Agent** na lista de agentes da exibição Chat. O agente planeja e implementa alterações em vários arquivos, executa comandos de terminal e chama ferramentas.

   ![Captura de tela mostrando o seletor de agentes na exibição Chat.](../../../_images/shared-chat-mode-selector.png)

2. Selecione **Claude Sonnet 4.5** na lista de modelos.

> [!CAUTION]
> Os autores do workshop não recomendam um modelo em particular. Usamos Claude Sonnet 4.5 ao criá-lo e o incluímos para oferecer sugestões relativamente consistentes. Como os LLMs são probabilísticos, as sugestões podem variar; isso é normal.

> [!NOTE]
> Devido à natureza probabilística dos LLMs, o Copilot pode usar outro comando MCP e ainda concluir a tarefa.

3. Envie este prompt:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecione **Continue** para permitir o comando que lista as issues.
5. Revise a lista criada e a priorização proposta pelo Copilot.

## Revise os arquivos de instruções

Antes de iniciar o agente, revise o arquivo de instruções que fornecerá contexto. O arquivo [UI](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md) explica como adicionar funcionalidades ao site.

1. No codespace, abra `.github/instructions/ui.instructions.md`.
2. Observe as orientações: arquitetura, princípios de design de componentes, testabilidade e acessibilidade, além de links para instruções de Astro, Tailwind CSS e Drizzle.

> [!TIP]
> Os arquivos de instruções podem apontar para outros arquivos de instruções e para arquivos do projeto. Os caminhos são relativos ao arquivo de instruções, o que permite reutilizar conteúdo, dividir orientações grandes e fornecer exemplos.

## Implemente a filtragem

Para concluir a filtragem, serão necessárias pelo menos três alterações:

- adicionar ou aprimorar a lógica de filtragem na camada de dados (`src/lib/`);
- adicionar ou atualizar testes do comportamento de filtragem;
- atualizar a página de listagem de jogos com a interface de filtragem.

Os testes também devem passar antes da mesclagem. O modo de agente pode executar essas tarefas.

1. Continue na conversa atual ou selecione **New Chat**.
2. Selecione **Add Context**, **Instructions** e **ui** como arquivo de instruções.

   ![Captura de tela mostrando a seleção do arquivo de instruções da interface](../../../_images/ex3-select-instructions-file.png)

3. Confirme se **Agent** está selecionado na lista de agentes.
4. Confirme se **Claude Sonnet 4.5** continua selecionado.
5. Peça ao Copilot para implementar a funcionalidade conforme a issue relacionada no backlog:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observe o Copilot explorar o projeto, encontrar auxiliares de dados, interface e testes, alterar arquivos e executar testes.

   ![Captura de tela mostrando o Copilot explorando arquivos do projeto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> O Copilot explorará, modificará arquivos e executará testes. Isso pode levar alguns minutos. Durante o processo, os botões **Keep** e **Undo** talvez apareçam no editor; aguarde a conclusão antes de aceitar ou desfazer o conjunto de alterações.

7. Quando solicitado, selecione **Continue** para executar os testes.

   ![Captura de tela do painel Copilot Chat solicitando autorização para executar testes](../../../_images/ex3-agent-mode-run-tests.png)

8. Alguns testes podem falhar durante o processo. O Copilot alterna entre a geração de código e os testes até concluir e não detectar erros.

   ![Captura de tela de uma sessão concluída do modo de agente do Copilot](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Examine o código gerado em busca de problemas.

> [!CAUTION]
> Revise sempre o código gerado pelo Copilot ou por outras ferramentas de IA.

10. Volte ao navegador com o site em execução e explore o recurso.
11. Quando confirmar que tudo funciona e revisar o código, selecione **Keep** na janela Copilot Chat.

## Resumo e próximos passos

Parabéns! Neste exercício, usamos o modo de agente do GitHub Copilot para adicionar recursos ao site da Tailspin Toys. Você aprendeu:

- como o modo de agente implementa funcionalidades na interface e na camada de dados;
- como o Copilot explora o projeto, identifica arquivos e coordena alterações;
- como revisar alterações e testes antes de mesclar o código.

Em seguida, você [testará o recurso com o servidor Playwright MCP][next-lesson] e abrirá um pull request.

### Exercício extra opcional — implemente paginação

À medida que a lista de jogos cresce, será necessário oferecer paginação. Use o que aprendeu para pedir ao Copilot que atualize o site. Considere:

- seguir as práticas recomendadas e usar os arquivos de instruções existentes;
- decidir se as pessoas usuárias poderão escolher o tamanho da página ou se ele será fixo;
- fornecer ao Copilot as orientações necessárias no prompt;
- iterar e fornecer contexto adicional conforme necessário — esse é o fluxo normal ao trabalhar com o Copilot.

## Recursos

- [Modos Ask, Edit e Agent do Copilot: o que fazem e quando usar cada um][choose-mode]
- [Modo de agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
