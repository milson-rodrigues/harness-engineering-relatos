# Novidades

O que mudou e o que foi corrigido em cada versão do Harness Engineering. A versão aparece em **Ajuda › Sobre o Harness Engineering** e em todo relato: cada relato ganha sozinho a etiqueta «versão X.Y.Z» da versão em que foi feito.

Como ler o número **X.Y.Z**:
- **X**: mudança grande, que pode mudar o jeito de usar.
- **Y**: novidades (melhorias).
- **Z**: só correções.

---

## Versão 1.0.11 · 19/12/2026

Relatos desta versão: [etiqueta «versão 1.0.11»](https://github.com/milson-rodrigues/harness-engineering-relatos/issues?q=label%3A%22vers%C3%A3o+1.0.11%22). Instaladores na [página da versão](https://github.com/milson-rodrigues/harness-engineering-relatos/releases/tag/v1.0.11).

### Atualização automática
- O app procura versão nova ao abrir e a cada hora, e baixa sozinho sem atrapalhar o seu trabalho.
- Aparece o aviso «Versão nova pronta»; só instala quando você clica em «Reiniciar agora».
- Se houver terminais abertos, o aviso diz quantos são, quantos voltam sozinhos e onde retomar os outros.
- Antes de instalar, o app confere que o arquivo é o mesmo que foi publicado e que a publicação é autêntica.
- Em Preferências › Atualizações e Privacidades há a chave «Atualizar sozinho» e o botão «Procurar agora».

### Conversa e terminal
- A mensagem que sumia depois do Enter agora volta à fila, com o aviso «mensagem voltou à fila».
- Esc, Ctrl+W, Delete e Ctrl+K antes do Enter não prendem mais a mensagem na caixa.
- Pedidos de uma linha, até 600 caracteres, são escritos direto no terminal quando cabem na caixa.
- Ctrl+C volta a parar a IA que está trabalhando, mesmo em janela estreita.
- Comando rodando em segundo plano continua aparecendo como «trabalhando».
- Fechar um terminal não deixa mais processos sobrando na memória nem causa o erro «write EOF».
- Esc depois de abrir um arquivo pela árvore de Arquivos volta para a tela, o terminal e o modo em que você estava.
- A troca do Terminal para a Conversa ficou rápida (antes levava cerca de 12 segundos).
- A caixa de pergunta da IA abre no modo Conversa, uma pergunta de cada vez.

### Ajudantes e orquestrador
- Terminal que você parou só é destravado por você; tarefa nova fica na fila e o app avisa «parado por você».
- O ajudante que entregou fecha sozinho, e fica aberto se você começou a escrever nele.
- Todo ajudante já nasce com persona, skills e contexto da tarefa, em qualquer IA.
- Quando o ajudante abre com uma lista de skills, as outras ficam bloqueadas; onde não dá, o app avisa.
- Reabrir depois de uma queda não estoura a memória: sobe só o orquestrador e oferece os ajudantes um a um.
- O texto de «papel» do ajudante e os pedidos enviados a ele não viram mais comando no computador.

### Telas e ferramentas
- Telas novas: Início, Ferramentas, Decisões, Memória, Agentes e skills.
- Na «Última sessão», um botão retoma cada conversa; arquivos `.md` abrem num leitor formatado.
- «Agora não» tira o aviso da última sessão de todos os lugares, inclusive o botão «Abrir N terminais novos».
- Se a pasta de um trabalho sumiu, o app avisa com clareza e não reabre a conversa em outra pasta.
- Navegador do app com menu «…» e senhas escondidas da IA.
- Correções no ditado por voz.

### Contas e uso
- Uso e Custos mostra quem cobra cada gasto, o que sai do seu bolso e o valor de tabela, sempre com os tokens ao lado.
- Minhas IAs ganhou anéis de uso, % disponível e botão de reset.
- O «usar até %» e o cadeado valem em toda abertura em que o app escolhe a conta.
- O teto em dólar do OpenRouter passa a contar o gasto e a barrar.
- O aviso falso de «erro de login, saldo ou pedido recusado» não aparece mais em terminal que trabalha normalmente.
- Quando a IA bate no limite, o app espera sem digitar na tela de escolha.

### Segurança
- Na tela de entrada, a mensagem é sempre a mesma e não revela se um e-mail está cadastrado.
- Os instaladores são conferidos por assinatura antes de qualquer atualização.

Esta versão reúne 341 commits (296 sem contar as junções) desde a 1.0.10.

### Problemas conhecidos
- O instalador para macOS fica para a próxima versão.
- O rascunho da caixa pode se perder ao alternar entre Terminal e Conversa; envie a mensagem antes de trocar. Conserto previsto na 1.0.12.

---

## Versão 1.0.0 · 16/11/2026

Relatos desta versão: [etiqueta «versão 1.0.0»](https://github.com/milson-rodrigues/harness-engineering-relatos/issues?q=label%3A%22vers%C3%A3o+1.0.0%22). Cada item corrigido traz o número do relato quando houver (ex.: «#12»).

### Melhorias
- **Topo no estilo do VS Code:** os menus na barra de título e, embaixo, as abas dos projetos. A janela não tem mais a moldura do Windows.
- **Menus organizados:** Arquivo, Configurações, Terminal, Ferramentas e Preferências, com atalhos à direita e a busca de comandos (Ctrl+Shift+P).
- **«Projeto» no lugar de «workspace»** em todos os textos.
- **Ordem de prioridade das contas:** cada conta tem o menu ⋯ (subir e descer na ordem, apelido, entrar de novo, desativar, usar só esta, tirar), e o número da conta fica fixo.
- **Limites por conta** («usar até X% em 5 horas e Y% na semana») em Minhas IAs.
- **Versão de cada IA**, com «Checar» e «Atualizar» (o comando roda num terminal visível).
- **Atualizar e reiniciar**, que volta para a versão anterior se a nova não abrir.
- **Sino de avisos**, **busca de comandos** e, no Mapa, «Mandar mensagem» e «Reabrir os N».
- **Ícone novo do orquestrador**, com a borda dourada, e **bolinhas de estado** iguais em todo lugar (verde rodando, laranja esperando você, cinza inativo, vermelho parado).
- **Ordenar os modelos** pelas setas, e o botão **«Recolher/Abrir todas»** nas tarefas.

### Correções de defeitos
- A área de escrever do terminal ficava cortada embaixo.
- O botão de fechar o terminal sumia em colunas estreitas.
- «Expandir terminal» não ocupava a área toda.
- O terminal não se redesenhava ao mudar de tamanho.
- O painel «Nuvem e CLIs» cortava os últimos modelos em janelas pequenas.
- O orquestrador não ficava sabendo quando você fechava um ajudante.
- Não dava para renomear a conta principal.
- «Migrar sessão» podia gravar uma conversa menor por cima de uma maior.
- A trilha no alto das telas não batia com o menu.
- A descrição das seções aparecia longe do título.

### Segurança
- Todo texto que vem de fora (páginas, relatos) chega à IA marcado como «dado de terceiro», sem brecha por caracteres especiais.
- O «Reportar problema» esconde senhas e chaves antes de gravar e só grava na pasta do próprio projeto.
- «Atualizar e reiniciar» não aplica mudanças que não foram gravadas.
