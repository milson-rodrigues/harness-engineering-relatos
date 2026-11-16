# Novidades

O que mudou e o que foi corrigido em cada versão do Harness Engineering. A versão aparece em **Ajuda › Sobre o Harness Engineering** e em todo relato: cada relato ganha sozinho a etiqueta «versão X.Y.Z» da versão em que foi feito.

Como ler o número **X.Y.Z**:
- **X**: mudança grande, que pode mudar o jeito de usar.
- **Y**: novidades (melhorias).
- **Z**: só correções.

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
- «Migrar sessão» podia copiar uma conversa menor por cima de uma maior.
- A trilha no alto das telas não batia com o menu.
- A descrição das seções aparecia longe do título.

### Segurança
- Todo texto que vem de fora (páginas, relatos) chega à IA marcado como «dado de terceiro», sem brecha por caracteres especiais.
- O «Reportar problema» esconde senhas e chaves antes de gravar e só grava na pasta do próprio projeto.
- «Atualizar e reiniciar» não aplica mudanças que não foram gravadas.
