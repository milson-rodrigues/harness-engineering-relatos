# Novidades

O que mudou e o que foi corrigido em cada versão do Harness Engineering. A versão aparece em **Ajuda › Sobre o Harness Engineering** e em todo relato: cada relato ganha sozinho a etiqueta «versão X.Y.Z» da versão em que foi feito.

Como ler o número **X.Y.Z**:
- **X**: mudança grande, que pode mudar o jeito de usar.
- **Y**: novidades (melhorias).
- **Z**: só correções.

---

## Versão 1.0.12 · 25/12/2026

Relatos desta versão: [etiqueta «versão 1.0.12»](https://github.com/milson-rodrigues/harness-engineering-relatos/issues?q=label%3A%22vers%C3%A3o+1.0.12%22). Instaladores na [página da versão](https://github.com/milson-rodrigues/harness-engineering-relatos/releases/tag/v1.0.12).

Por enquanto só há instalador para Windows 64 bits. O de Linux ainda está em teste e entra quando passar; o de macOS fica para a próxima versão; o de Windows 32 bits não foi gerado nesta versão.

### Abrir e fechar
- Ao abrir o app, nada volta sozinho: você escolhe o que trazer, inclusive os ajudantes. Quem volta espera seu «Retomar», uma mensagem sua ou um pedido do orquestrador.
- Orquestrador do Claude com conversa grande pode voltar numa conversa nova, com um resumo. A antiga continua guardada.
- Fechar o app pede confirmação e mostra quantos terminais estão trabalhando.

### Conversa
- A pergunta do Claude aparece mesmo quando ele pede outra ação junto.
- Enter envia a resposta; Shift+Enter quebra a linha.
- Projeto com pergunta esperando fica laranja na barra de cima.
- Recado preso avisa em qual terminal responder.
- Mensagem na fila pode ser editada.

### Contas e modelos
- O app recusa pedido de IA para guardar, trocar ou apagar senhas e chaves: só pela tela.
- Entraram Opus 5.6, Sonnet 5.6 e Fable 5.2.
- Minhas IAs mostra o consumo ou o que resta.
- Instalar uma IA pede confirmação e explica a falha.
- No Claude, trocar o modelo espera a resposta terminar.

### Ajudantes
- Quem volta mantém papel e skills.
- Orquestrador e ajudantes abrem sem suas conexões (Notion, Google…); o ajudante recebe as que o pedido citar. No Cursor e no Gemini, algumas continuam.
- Importar do GitHub copia só o que você marcar.

### Telas e desempenho
- Listas mais rápidas, e terminal fechado libera a memória.
- Só há temas Escuro e Claro; o cursor não pisca mais.

### O que ainda pode acontecer
- Ao atualizar, o aviso diz que os terminais voltam sozinhos, mas eles ficam em «Última sessão», esperando você. O app pode reabrir atrás das outras janelas: procure na barra de tarefas.
- Não escreva senha ou chave num pedido: ela pode aparecer no nome da tarefa e no histórico. Confira o arquivo de diagnóstico antes de enviá-lo.
- Sem VS Code ou Cursor, «Abrir no editor externo» usa o programa padrão do Windows, que pode executar o arquivo. Só abra arquivo de confiança.
- Apagar uma tarefa pode apagar entregas feitas em outra, se o terminal mudou de tarefa.
- Pedido na fila de Limites se perde ao fechar o app.
- Quando o app troca de conta por limite, o orquestrador pode ficar parado: escreva «continue».
- No Codex 0.180.0, «Retomar» pode não achar a conversa.
- No OpenCode, conversa começada não muda de modelo: abra um terminal novo.
- «Retomar a conversa inteira» pode virar resumo na primeira resposta.
- Alternar depressa entre Conversa e Terminal pode apagar o texto ou impedir o envio.
- O texto antes de uma pergunta do Claude pode só aparecer depois da resposta.
- Abrir um terminal pelo menu pode criar outra tarefa.
- Raramente, um aviso a um terminal se perde, ou o texto fica espremido na grade de uma coluna.
- Ctrl+C com uma lista na tela pode impedir a mensagem seguinte de chegar.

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

## Versão 1.0.10 · 02/12/2026

### Conversa e terminal
- A troca do Terminal para a Conversa não redesenha tudo: o que já estava na tela fica, sem barras cinza no lugar das mensagens, e só entra o que chegou depois.
- As mensagens que você manda enquanto a IA está ocupada saem na ordem em que você as mandou, e as que ainda esperam na fila passam para a sessão nova quando você atualiza, troca o modelo ou migra a sessão.
- Uma linha muito longa não trava mais o app.
- O que você digita logo depois de trocar de modo espera o texto da caixa aparecer e entra depois dele.
- As perguntas e os planos que a IA deixa esperando você aparecem na Conversa como um bloco com a pergunta, as opções e o plano, e passam a «Respondida» quando você responde no terminal (antes aparecia só o nome da ferramenta); avisos do app e mensagens automáticas entre IAs não aparecem mais como se fossem você que escreveu.
- Se o app demora a responder, a Conversa tenta de novo sozinha e mostra «Tentar de novo» em vez de ficar carregando; a barra de baixo diz «O motor não responde há N s».

### Ajudantes e orquestrador
- Abrir um ajudante deixou de travar o app.
- O ajudante que termina o turno esperando um comando em segundo plano aparece como «trabalhando em segundo plano» (por até 30 minutos, quando o app não sabe o prazo), e não mais como «esperando você».
- Dois pedidos de «Atualizar» ou «Trocar modelo» no mesmo terminal não se atropelam mais; o segundo clique diz «Já atualizando, aguarde.».

### Contas e IAs
- Depois de reiniciar o Windows, o app não diz mais «Instale o Claude Code» com o programa instalado: a Última sessão espera as IAs responderem e tenta de novo, em vez de recusar de cara.
- O Antigravity conectado em Minhas IAs aparece como conectado também na tela de mídia, e os itens que o app ainda não executa dizem o motivo.

---

## Versão 1.0.9 · 01/12/2026

### Conversa e terminal
- A mensagem que você envia enquanto a IA está ocupada passa a aparecer no histórico da Conversa.

Versão pequena, com uma melhoria só.

---

## Versão 1.0.8 · 01/12/2026

### Conversa e terminal
- Na Conversa, caminhos de arquivo, imagens coladas ou soltas e endereços da internet agora podem ser clicados, como já era no terminal; ao fechar o que abriu, você volta à mesma tela, ao mesmo terminal, à mesma rolagem e ao mesmo modo.
- Um caminho que a IA mostrou quebrado em duas linhas abre o arquivo certo; se o nome de uma imagem colada ou solta chega cortado, o app abre a única imagem que começa assim e avisa.
- Ao trocar entre Terminal e Conversa, o app não confunde o rodapé da IA com texto seu, e os avisos de «mensagem não pronta» voltam a aparecer.

### Ajudantes e orquestrador
- O ajudante só fecha sozinho quando entregou o resultado como concluído; se aparecer texto novo no terminal dele depois disso, o app não fecha.
- A memória da tarefa deixou de reaproveitar um resumo que você marcou como «Errado» e deixa de guardar pedaços da tela da IA, como molduras e indicadores de espera.

### Contas e IAs
- Ao sair de uma conta que você tirou da lista, o terminal só é trocado depois de provar que a conta nova abre; se não abrir, ele fica como estava.

---

## Versão 1.0.7 · 01/12/2026

### Conversa e terminal
- Trocar entre Terminal e Conversa não gera mais avisos falsos, e o rodapé não fica por cima no cartão estreito.
- Clicar no caminho de uma imagem colada ou solta abre a imagem.

### Ajudantes e orquestrador
- Se o app ia fechar um ajudante e chega uma entrega nova, uma mensagem ou um pedido novo, o fechamento é cancelado.

### Contas e IAs
- «Tirar da lista» uma conta que tem terminal aberto nunca fecha esse terminal; ao abri-lo de novo, ele usa a pasta padrão da IA (no Claude, com a mesma conversa).
- Em Minhas IAs, o login do Antigravity, do Copilot e do OpenCode passa a ser reconhecido, e o cartão e a página dizem a mesma coisa.

### Skills e agentes
- Skills e agentes que mudaram de nome continuam sendo achados pelo nome antigo.

---

## Versão 1.0.6 · 30/11/2026

### Contas e IAs
- Dá para tirar da lista uma conta que tem terminal aberto; antes o app recusava.

### Ajudantes e orquestrador
- Um terminal aberto à mão que já entregou não conta mais como ajudante.

### Telas e ferramentas
- Itens do catálogo mantêm a licença original, e imagens e outros arquivos que não são texto vêm do catálogo inteiros, sem corromper.

### Conversa e terminal
- O app reconhece a caixa de digitação do Claude também no rodapé estreito e nos modos de permissão.

---

## Versão 1.0.5 · 29/11/2026

### Ajudantes e orquestrador
- O app não fecha mais o orquestrador sozinho, e o orquestrador não recebe o aviso de delegação como se fosse um ajudante.
- O ajudante só fecha sozinho depois de entregar o resultado, e não fecha se ainda tem um ajudante de IA aberto.
- «Aguardando ajudantes» passa a contar só ajudantes de IA: shell, navegador e terminal aberto à mão deixam de contar, e a etiqueta «aguardando ajudantes» também aparece quando o orquestrador é de outra IA (não só do Claude).

### Contas e IAs
- Gemini CLI e Antigravity ficam separados: os modelos «gemini» que o Antigravity oferece abrem pelo Antigravity, uma conversa retomada nunca troca de IA em silêncio, e o Gemini CLI só é oferecido quando o programa está instalado.
- Na Última sessão, um terminal do Gemini CLI sem o programa instalado mostra um aviso, continua na oferta e não toma o lugar do orquestrador nem reabre sozinho em outra IA.

### Conversa e terminal
- O destaque dos seus pedidos no terminal usa o texto que o app realmente enviou; um parágrafo seu que começa igual a uma linha da IA continua sendo seu, e o destaque do seu pedido não corta mais uma mensagem longa.
- Uma lista numerada comum não é mais tomada por menu de opções.
- Uma linha tracejada na resposta da IA não faz mais o app apagar linhas ao limpar a tela.

---

## Versão 1.0.4 · 24/11/2026

### Telas e ferramentas
- O cabeçalho do terminal de um ajudante mostra um ícone da etapa em que ele está (recebeu, executando, esperando, bloqueado, entregou, finalizou) no lugar da bolinha, e «aguardando ajudantes» aparece em cinza no cartão, na lista lateral, no Mapa e na contagem do topo, com a mesma regra em todos os lugares.
- Em Preferências há o submenu «Modo de exibição» (Terminal ou Conversa), com opção de aplicar a todos os terminais abertos.

### Conversa e terminal
- Na Conversa, o botão direito oferece Copiar, Recortar, Colar e Selecionar tudo.
- Ao limpar a tela, a caixa de digitação antiga não sobe para o histórico, e o terminal ocupa a largura toda do cartão.
- O cartão do orquestrador e o Mapa se atualizam na hora em que o ajudante termina.

---

## Versão 1.0.3 · 23/11/2026

### Conversa e terminal
- Cada mensagem da Conversa mostra a hora em que chegou (com os segundos ao passar o mouse), e um separador marca o dia: «Hoje», «Ontem» ou a data.
- Na troca de Terminal para Conversa, o texto que estava na caixa da IA não se perde se você continuar digitando durante a leitura (a tela avisa «lendo a linha…» enquanto o app lê a caixa), e some o falso aviso «o motor não respondeu».
- Ao reiniciar a IA, o terminal novo já nasce no tamanho atual da tela, e um cartão que reaparece com outra largura não apaga o histórico.
- O nome no cabeçalho do cartão cede lugar ao ⋯ e ao ✕, que não saem mais da caixa em colunas estreitas.

### Ajudantes e orquestrador
- O cabeçalho do orquestrador mostra «N avisos na fila» e de quais ajudantes eles são, enquanto a IA está ocupada.
- Fechar com o ✕ um ajudante que está trabalhando pede confirmação.
- O app não fecha mais um ajudante que, ao entregar, ainda tem um comando ou um acompanhamento (monitor) que a IA deixou rodando em segundo plano (no Claude Code), e reconhece melhor quando o texto da entrega é só uma nota de andamento («aguardo o build…») e não o resultado.
- Na Última sessão há no máximo um orquestrador por tarefa, e o app só reabre sozinho o último desligamento.

### Contas e IAs
- O aviso de uso da IA («você usou N% do limite») deixa de ser tratado como erro de cota; quando a cota tem retomada automática o app fica em silêncio ao voltar e, ao pausar, avisa a hora, uma vez por episódio.
- Depois de tirar a conta Principal da lista, o terminal que a usava só cai na pasta padrão da IA ao reabrir ou reiniciar, com aviso na tela.

---

## Versão 1.0.2 · 23/11/2026

### Conversa e terminal
- Ao redimensionar, o terminal volta ao fim mesmo se você tinha rolado para cima, e a caixa de escrever não some mais; em terminais comuns (sem IA) a rolagem não muda.
- O app reconhece melhor quando a IA está esperando você escolher uma opção, e não confunde isso com uma lista numerada ou com a frase «press enter» no meio do texto.

### Ajudantes e orquestrador
- Antes de fechar um ajudante que entregou, o app confere se ele ainda tem um comando ou um acompanhamento (monitor) que a IA deixou rodando em segundo plano (no Claude Code), e entregas que dizem «ainda estão rodando» ou «o monitor avisa» contam como andamento, não como resultado.

### Contas e IAs
- A conta da pasta padrão da IA pode ser tirada da lista do app (só o registro; a pasta e o login da IA ficam intactos) e não volta ao reiniciar.
- Um terminal que usava a conta Principal tirada reabre e reinicia sem erro, e o app avisa quantos terminais em uso ela tem ao ser tirada.

### Telas e ferramentas
- Na Última sessão, restaurar um terminal cuja conta está sem cota abre mesmo assim e diz quando a cota volta, e a entrada já reaberta sai da lista.
- Na tela do GitHub, um commit com muitos arquivos, ou com arquivos que não aparecem na lista, pede confirmação; o botão «Ver como fica» saiu de Pull Requests; e o envio forçado (force push, que troca o histórico do GitHub pelo seu) avisa quantos commits do GitHub serão perdidos.

---

## Versão 1.0.1 · 22/11/2026

### Abertura do app
- Na abertura, o pacote de skills é lido uma vez e o motor só é preparado de novo quando algo mudou; o aviso «Está demorando» só aparece depois de 30 s parado na mesma etapa, e o app espera até 60 s pelo motor (a parte do app que cuida dos terminais por trás da tela) antes de desistir.

### Motor e avisos
- Um erro isolado no motor não derruba mais todos os terminais: fechar um terminal, abrir um modelo ou criar uma tarefa deixam de levar tudo junto.
- O sino reúne os erros numa linha só («N erros»), diz em português o que fazer, e passa a mostrar só erros e o que precisa de você; um terminal que saiu do login entra em «Precisa de você».

### Conversa e terminal
- O histórico de antes da «Sessão renovada» continua acessível ao rolar para cima, e o orquestrador reaberto herda o histórico da conversa anterior.
- Depois de fechar e reabrir o app, o texto dos terminais continua disponível: em «Última sessão», «Ver histórico» mostra o que foi guardado, mesmo sem cota, e «Retomar» reabre a IA.
- Fechar, reiniciar ou migrar um terminal passa a encerrar também os programas que a IA abriu a partir dele, sem tocar em outros programas do seu computador.

### Telas e ferramentas
- Times podem ser exportados e importados em arquivo, com uma prévia do que vai acontecer; os botões do cartão do time viraram ícones pequenos com título.
- Na árvore, tarefas e terminais podem ser renomeados com duplo clique.
- Um clique duplo (duas ordens iguais em seguida) para criar uma «tarefa agêntica» não cria mais duas tarefas e dois orquestradores.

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
