# Changelog

Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/). Versionamento semântico.

## [1.34.0] - 2026-12-22

### Adicionado
- Botões das abas da ficha, como no Canis: Adicionar pessoa (empresa, aba Pessoas), Adicionar valor (empresa, aba Financeiro), Trocar de empresa e Desvincular (pessoa, aba Vínculos). Cada um abre o diálogo do Canis, com 480 px, a legenda "* obrigatório", as mesmas larguras de campo, ajudas e mensagens de erro, e grava no arquivo com Desfazer e Refazer.
- Linhas novas: a pessoa e o valor adicionados entram no fim da tabela e saem no fim do arquivo exportado. O bloco Registro mostra a origem "Adicionada no Laika". A pessoa nova recebe nome e sobrenome do texto digitado e abre o editor de Contato, porque falta o e-mail. O valor novo vem com a moeda do país da empresa.
- Quadro vazio das abas com o botão da ação, como o do Canis: borda tracejada, texto e botão à esquerda.

### Mudado
- No menu Mais ações de uma pessoa com empresa, Trocar de empresa e Desvincular abrem os diálogos novos.
- Na tela estreita, o cabeçalho dos blocos da ficha quebra a linha, como no Canis: os botões descem em vez de sair da gaveta.

## [1.33.0] - 2026-12-22

### Mudado
- O redesenho mantém os elementos que continuam na tela e muda só o que mudou, como o Canis. As transições do Grin (cor dos botões, abas, fundos) passam a acontecer em vez de pular.
- Verificar usa o estado ligado do Grin (aria-pressed): fundo e ícone verdes, com o pulso e o anel do Canis ao clicar. Botão ligado mantém a cor com o mouse em cima.
- Saem regras próprias de tamanho de ícone (blocos da ficha, ajuda e Fechar) e de cor dos botões dos blocos: valem as do Grin, como no Canis.

## [1.32.0] - 2026-12-22

### Mudado
- Ficha da pessoa como no Canis: o bloco Afiliação passa a se chamar Empresa e cargo, e o relacionamento da pessoa vai para um bloco próprio, Relacionamento, com o campo Tipo, a ajuda e, abaixo, o relacionamento da empresa. Verificação por área com Relacionamento depois de Empresa e cargo.

## [1.31.0] - 2026-12-22

### Mudado
- Abas da ficha iguais às do Canis: empresa com Dados, Pessoas, Financeiro, Soluções, Eventos, Notas e Histórico; pessoa com Dados, Vínculos, Eventos, Comunidades, Notas e Histórico. As que o arquivo não preenche mostram os blocos do Canis vazios (Nenhuma solução cadastrada., Nenhum prêmio. etc.). Vínculos mostra a empresa, o cargo, o tipo e o nível do arquivo.
- Verificação por área, como no Canis: cada bloco mostra Verificado em ou Nunca verificado e tem o ícone para verificar só aquela área (também nas abas Pessoas, Financeiro e Vínculos). A linha fica conferida quando todas as áreas estão verificadas.
- Verificar tudo sai do menu Mais ações e vira o ícone à esquerda dele.
- Cabeçalho: imagem com 52 px; um subtítulo só, em cinza (empresa: razão social · identificação · país; pessoa: cargo · empresa).
- Histórico sem contador, como no Canis.
- Selo Patrocinador em azul; status Inativa ou Arquivada no cabeçalho, como no Canis.
- Dados da pessoa com Saudação (calculada pelo gênero), Início do vínculo, Telefone da empresa e o bloco Privacidade (Não contatar). Registro com Criado em, Origem (com a linha do arquivo), Atualizado em e Verificado em.
- Aba Pessoas com a coluna Desde. Aba Financeiro com os cartões do Grin (stat), Ano e Valor ordenáveis, Valor à direita, ajuda em Fonte, Confiança com cor, coluna Observações e o gráfico de evolução com 3 anos ou mais.
- Pessoas e Histórico vazios no quadro tracejado do Canis.

## [1.30.0] - 2026-12-22

### Mudado
- Ficha igual à do Canis: os selos de relacionamento têm o ícone e as cores do Canis (Patrocinador na cor da marca); o Site é um link que abre o endereço; o menu Mais ações tem 260 px e abre alinhado à direita do botão, como no Canis.

## [1.29.0] - 2026-12-22

### Mudado
- Ficha, no painel e em página inteira: sai do cabeçalho a linha com Linha no arquivo, Porte e Pessoas no arquivo. O porte está no bloco Classificação e o número de pessoas na aba Pessoas. A linha do arquivo fica no rodapé, também no painel.
- O botão Conferida sai do cabeçalho e vira Verificar tudo, no menu Mais ações. Com a linha já verificada, o item é Desfazer verificação. Alt+Enter continua marcando a linha e abrindo a próxima.

## [1.28.1] - 2026-12-20

### Mudado
- Na ficha, os valores com aviso de atenção ou observação ficam na cor normal, como no Canis (o nome de um possível duplicado, por exemplo). Só o valor com problema crítico fica em vermelho. O problema continua no quadro Problemas e na dica do valor.

## [1.28.0] - 2026-12-20

### Mudado
- Grin 3.38. A ficha em página inteira usa o componente Registro em página inteira: barra com a volta à lista, a posição com as setas e as ações; avatar de 56 px ao lado do nome, selos e linha de contexto; Conferida à direita; abas e conteúdo na mesma margem. A linha do arquivo passa para o rodapé, e o número de pessoas da empresa fica só na aba Pessoas. O painel lateral não muda.

## [1.27.1] - 2026-12-20

### Mudado
- Sai da ficha o botão Conferir e abrir a próxima, que o Canis não tem. Alt+Enter continua marcando a linha como conferida e abrindo a próxima.

## [1.27.0] - 2026-12-20

### Mudado
- A gaveta da linha é a ficha do Canis: mesma largura, cabeçalho com iniciais, cargo e empresa (ou razão social, país e identificação), selos, abas e rodapé com a posição na lista. Os dados aparecem em leitura, com traço nos campos vazios; o lápis de cada bloco abre o formulário dele por cima, com listas, botões de relacionamento e Salvar alterações. Sair com algo digitado pede confirmação.
- Empresas têm as abas Pessoas e Dados financeiros, com o valor mais recente de cada métrica e uma tabela por métrica. A aba Histórico traz as alterações da linha.
- Trocar de empresa, Desvincular e Excluir linha ficam no menu Mais ações. A ficha abre também em página inteira.
- Na tabela Pessoas, a coluna Nome mostra o nome completo, e Sobrenome fica no menu Colunas. O nome da empresa é um link para a ficha dela.
- O título que a coluna tem no arquivo aparece no ícone ao lado do campo.

### Corrigido
- A gaveta repetia a animação de entrada a cada mudança.

## [1.26.0] - 2026-12-20

### Mudado
- Pessoas e Empresas aparecem como no Canis: os mesmos nomes de campo, a mesma ordem de colunas e a gaveta dividida nos mesmos blocos (Identificação, Contato, Afiliação, Classificação, Contato e endereço, Descrição, Resumo e Registro). O título da gaveta é o nome da pessoa ou da empresa; o número da linha fica embaixo.
- O título que a coluna tem no arquivo aparece embaixo do campo, na gaveta ("No arquivo: Sexo Pessoa"), e na dica do título da coluna. O reconhecimento dos relatórios do Sirius não mudou. Um nome trocado à mão no mapeamento continua valendo.
- As colunas do arquivo sem campo no Canis ficam no bloco Só no arquivo.
- Sessões salvas abrem com os nomes novos; a ordem de colunas escolhida antes fica.

### Adicionado
- Os campos do Canis que o arquivo não tem aparecem vazios na gaveta, para serem preenchidos. Sobrenome, Tipo de cargo e Nível também aparecem na tabela; os outros entram nela ao ganhar valor, ou pelo menu Colunas. Enquanto estiverem vazios em todas as linhas, não saem na exportação.
- O teste confere se os campos e as listas são os mesmos do Canis, quando o repositório dele está ao lado.

## [1.25.0] - 2026-12-20

### Corrigido
- Na gaveta de uma empresa, um dado financeiro abre na própria gaveta, com os campos e os problemas dele. Antes, o clique fechava a gaveta e ia para Pessoas. Fechar o valor volta para a empresa, e as setas percorrem os valores dela. No Histórico, a linha de um dado financeiro abre do mesmo jeito.
- A contagem da Revisão na barra lateral é a soma dos críticos de Pessoas e Empresas, e a de cada aba é o número de linhas da lista, com as de Observação. Antes, a barra somava problemas que nenhuma tela mostrava, e as abas deixavam as Observações de fora.
- Nos Duplicados, Não são duplicados e Comparar e mesclar ficam juntos, à direita. Em janelas estreitas, o segundo descia sozinho para a esquerda.

### Mudado
- Os problemas dos dados financeiros aparecem na linha da empresa, na Revisão, em Empresas e na visão geral, com o botão Abrir valor.

## [1.24.1] - 2026-12-20

### Corrigido
- Na visão geral, o título da página é Saúde da tabela; o nome do arquivo fica na linha de dados embaixo dele, como nas outras telas. Antes, estava trocado.

## [1.24.0] - 2026-12-20

### Mudado
- Filtros abre direto a lista de campos da tabela, como no Canis: cada coluna, mais Conferência e Situação. Os tipos de problema saem de Filtros e ficam no botão Tipos de problema, ao lado, também em Pessoas e Empresas.
- As linhas excluídas e mescladas aparecem pelo filtro Situação.

### Corrigido
- O filtro por coluna, aberto pelo painel Filtros, aparecia fora da tela.

## [1.23.0] - 2026-12-20

### Removido
- Ações rápidas na Revisão, por decisão do dono do produto: a coluna, o menu de três pontos e a opção no menu Colunas. As ações de cada problema e Conferir continuam na gaveta da linha. O código fica no histórico do Git (1.22.2).

## [1.22.2] - 2026-12-20

### Corrigido
- Grin 3.37. No celular, a página da Revisão rolava inteira para o lado desde a 1.21.0. Agora só a tabela rola.

## [1.22.1] - 2026-12-20

### Mudado
- Na Revisão, o botão Tipos de problema fica ao lado de Filtros, na barra da tabela, com os tipos escolhidos como chips.
- No menu Colunas, Ações rápidas vem no fim da lista, na mesma ordem da tabela.

### Corrigido
- Com a rolagem horizontal, as colunas fixas à esquerda andavam até 10 px antes de prender: a tabela era mais larga que a soma das colunas, e elas esticavam.

## [1.22.0] - 2026-12-20

### Mudado
- Na Revisão, Ações rápidas mostra um botão por linha, o do problema mais grave; as outras ações e Conferir ficam no menu do botão de três pontos. A coluna passa de 440 para 250 px. O menu traz todas as ações da linha; antes, apareciam no máximo três.

### Adicionado
- Ações rápidas aparece no menu Colunas da Revisão: dá para esconder a coluna e para soltá-la da borda direita. Ela fica sempre no fim da tabela.

## [1.21.0] - 2026-12-20

### Mudado
- Na Revisão, Ações rápidas passa a ser sempre a última coluna, presa na borda direita. No meio da tabela, partia em dois um bloco de células marcadas. Em telas de até 900 px, fica no fim, sem prender.
- Grin 3.36. Os decimais das colunas numéricas são copiados com vírgula, e os avisos aparecem por cima de uma janela aberta.

## [1.20.0] - 2026-12-20

### Adicionado
- Grin 3.34. Na tabela, na Revisão e no Histórico, o botão direito numa célula abre um menu: abrir a linha, editar o campo da célula e copiar as células marcadas. A linha do clique fica com um fundo leve enquanto o menu está aberto. Excluir e mesclar continuam na gaveta e nas ações em lote.

## [1.19.3] - 2026-12-20

### Corrigido
- Grin 3.33. Depois da cópia de células, os traços da borda correm em volta do retângulo marcado, como no Excel.

## [1.19.2] - 2026-12-19

### Corrigido
- Grin 3.32. O clique no título marca a coluna sem mudar para a última página.

## [1.19.1] - 2026-12-19

### Alterado
- Grin 3.31, a mesma versão do Vezen e do Canis.

## [1.19.0] - 2026-12-19

### Adicionado
- **Células marcadas como no Excel** na Tabela, na Revisão e no Histórico (pedido do dono do produto; Grin › Tabela, `data-cells`), como no Vezen e no Canis: clique, arraste ou Shift+clique para um retângulo; o título marca a coluna inteira, com todas as linhas dos filtros em uso; setas, Shift+setas, Shift+Espaço, Ctrl+Espaço e Ctrl+A; Esc limpa. Ctrl+C copia em tabulações, com o título quando a coluna inteira está marcada. O pé da tabela mostra o número de células.
- Ajuda: seção Tabela e células e os atalhos novos.

### Alterado
- **Grin 3.30**, a mesma versão do Vezen e do Canis.
- Um clique na linha marca a célula, sem abrir a gaveta. A linha abre pelo nome (a primeira coluna), pelo clique duplo ou com Enter.
- O ícone ao lado do título ordena a tabela; o texto do título marca a coluna.
- Tour: o passo Abrir uma linha pede o clique no nome.

## [1.18.1] - 2026-12-18

### Corrigido
- Ajuda: o item clicado no índice fica marcado, também nas últimas seções, que não chegam ao topo da página.

## [1.18.0] - 2026-12-18

### Alterado
- **Grin 3.28.** Ajuda deixa de ser um painel e vira uma página, último item do rodapé da barra lateral, depois de Aparência. Texto de documentação com o índice à esquerda: visão geral, fluxo de trabalho, níveis de problema, Revisão, Duplicados, Histórico, Exportação, segmento e subsegmento, atalhos de teclado e Sobre (versão, autor, Grin, Código e documentação, Fechar tabela e Limpar cache). Abre também sem tabela carregada.
- Tour: o último passo aponta para a página Ajuda.
- Exportação: a opção do histórico diz o conteúdo atual do arquivo (todas as alterações).

## [1.17.0] - 2026-12-18

### Alterado
- **Histórico igual ao do Canis:** tabela com uma linha por alteração (Quando, Linha, Tabela, Ação e Detalhe com coluna, antes e depois), busca, filtros por Tabela e por Ação, ordem por data e páginas de 50. A linha abre a gaveta. Sem Usuário: o Laika tem uma pessoa só.
- **Filtros:** no menu "Filtrar por", o campo com filtro mostra o que foi escolhido, no lugar de só indicar que está em uso, como no Canis.

## [1.16.1] - 2026-12-18

### Alterado
- **Histórico só com as alterações** (pedido do dono do produto): sai o Resumo da limpeza, que repetia o estado das tabelas já mostrado na tela inicial e ainda contava Dados financeiros. A tela mostra direto a lista de alterações, da mais nova para a mais antiga. O arquivo de Exportar histórico fica só com a aba Alterações.

## [1.16.0] - 2026-12-18

### Alterado
- **Segmento e Subsegmento no lugar de Categoria** (decisão do dono do produto, 17/12/2026): os 20 segmentos oficiais, com os subsegmentos, no bloco `<script id="segmentos">`, o único lugar para mudá-los (README, Segmentos). O mesmo bloco está no Canis e no Webb. Colunas Segmento, Subsegmento e CNAE principal; a antiga coluna Categoria, ou Segmento do Sirius, é reconhecida como Segmento.
- **Categoria antiga do Sirius:** aviso Categoria antiga, com "Trocar para" o segmento novo. Na troca de valores, o segmento novo já vem escolhido, e o subsegmento entra quando a categoria indica um. Outros, Serviços, Manufatura, Setor Público e Governo não têm equivalente e ficam para escolher.
- **CNAE:** a CNAE principal indica o segmento que falta (Preencher pela CNAE, que acrescenta as colunas se não existirem) e avisa quando o informado é outro; o informado fica. Subsegmento de outro segmento é aviso.
- Segmento fora da lista passa a ser Crítico, como as outras listas: a Categoria aceitava valor novo.

## [1.15.0] - 2026-12-17

### Alterado
- **Revisão com as mesmas funções do Canis** (decisão do dono do produto): mesmas ações, filtros, indicadores e ordem nas telas que as duas ferramentas têm.
- **Tipos de problema:** botão próprio na Revisão, ao lado das tabelas, como Tipos de duplicado. O menu é de escolha múltipla, agrupado por nível (Crítico, Atenção, Observação, só os níveis presentes), com o número de linhas de cada tipo. Os tipos escolhidos aparecem como chips ao lado do botão, e o botão mostra quantos são. No painel Filtros da Revisão ficam Situação e o filtro por coluna.
- **Ordem da Revisão:** das linhas mais graves às mais leves (Crítico, Atenção, Observação) e, dentro do nível, na ordem da planilha. A ordenação pelas colunas continua.
- **Tour guiado:** o passo Filtros passa a Tipos de problema, e o passo novo Ações rápidas mostra a coluna.
- **Exemplo:** receita e investimento em TI das empresas da Colômbia e dos Estados Unidos na escala da moeda delas, como no Canis.

### Adicionado
- **Ações rápidas na Revisão:** coluna com até 3 botões por linha, as ações dos problemas mais graves (as mesmas da gaveta: Comparar e mesclar, Não é duplicado, Trocar para..., O gênero está certo, Tirar da pessoa, Acrescentar na empresa, Separar valores, Trocar valores) e Conferir, que marca a linha como conferida. O clique numa ação não abre a linha.

## [1.14.2] - 2026-12-17

### Corrigido
- **Tour guiado com um arquivo já aberto.** O passo Dados de exemplo sai (antes esperava um botão que só existe na tela inicial e mostrava erro). Fora da visão geral, o passo Visão geral pede o clique no logo, que leva até ela.
- Passo Visão geral destaca a tela inteira (saúde e últimas alterações), não só as roscas.
- Texto da ação do primeiro passo: "Clique em Abrir dados de exemplo".

## [1.14.1] - 2026-12-14

### Alterado
- **Grin 3.26**, a mesma versão do Vezen: controles `.sm` com a altura padrão na densidade compacta, barra lateral no celular sem a faixa da gaveta fechada, nomes da barra ocultos enquanto ela se expande, véu do tour na página inteira.
- **Visão geral:** o nome do arquivo usa o título de página do Grin, com o mesmo tamanho das outras telas; nome longo quebra em linhas, sem reticências.

## [1.14.0] - 2026-12-14

### Alterado
- **Grin 3.25**, a mesma versão do Vezen.
- **Visão geral com o cabeçalho no lugar de sempre.** O título fica na mesma posição das outras telas, a 48 px do topo; o conteúdo deixa de ser centrado na vertical e numa coluna de 900 px. No celular, o nome do arquivo aparece inteiro e a tabela das últimas alterações fica legível.
- **Troca de tela com o movimento do Grin** (`Grin.swapView`): o conteúdo novo entra pela direita e o cabeçalho fica no lugar. Sem movimento com "reduzir movimento".
- **Aviso ao carregar:** só "Arquivo carregado.". Empresas sem pessoas, pessoas sem empresa e linhas que não viraram pessoa vão para o registro da carga no Histórico; nome e razão social vazios continuam na Revisão.
- **Textos mais curtos.** Saem as frases sobre a cópia da exportação (erro ao salvar, Fechar tabela, Substituir), "O aviso não volta para essas linhas", as segundas linhas de Fechar tabela e Limpar cache na Ajuda, e a descrição da tela inicial fica "Planilhas de contatos em CSV ou XLSX.". "Edições à mão" passa a "Edições de célula" no Resumo.
- **Ajuda na ordem das outras ferramentas:** Tour guiado, Fechar tabela, Código e documentação (novo, leva ao repositório), Limpar cache e a assinatura.
- **Verificador de tom do Grin** (`tools/check-tone.cjs`, copiado de `dist/check-tone.cjs`), que também recusa explicação depois do dado. `tools/atualizar-grin.cjs` o copia a cada atualização.

## [1.13.0] - 2026-12-13

### Alterado
- **Limpar cache apaga tudo** o que o Laika guardou neste navegador, inclusive a planilha em edição, com confirmação quando há uma planilha que não é o exemplo. Grin 3.24, a mesma versão do Vezen.

## [1.12.3] - 2026-12-06

### Alterado
- **Visão geral mais compacta.** Roscas menores, com a legenda ao lado. Sai a linha com as contagens embaixo do título; "Salvo neste navegador" fica à direita do nome do arquivo, e nome longo é cortado com reticências.
- **Últimas alterações.** Até 5 registros, com data e hora completas e o número de células alteradas.

## [1.12.2] - 2026-12-06

### Alterado
- **Grin 3.23** (tela de opções). Nada muda nas telas do Laika.

## [1.12.1] - 2026-12-06

### Alterado
- **Arquivo abre na visão geral.** Ao carregar uma planilha ou retomar a sessão, a primeira tela é a visão geral, não mais a tabela de Pessoas. O tour ganhou os passos Visão geral e Pessoas.
- **Visão geral centrada.** O conteúdo fica numa coluna de até 900 px, no centro da área principal.
- **Últimas alterações em tabela.** Colunas Quando, Alteração e Células.

## [1.12.0] - 2026-12-06

### Alterado
- **Exemplo maior, igual ao do Canis.** A planilha de exemplo passa de 36 para cerca de 2.200 pessoas, em 414 empresas, com receita e investimento em TI. As linhas novas vêm da mesma base de exemplo do Canis, e uma parte pequena delas tem erros comuns (e-mail pessoal, nome em maiúsculas, cargo vazio, celular sem DDD, inscrição repetida). As linhas do tour continuam as primeiras.
- **Limpar cache reinicia o exemplo.** Com Grin 3.22, o Limpar cache apaga a sessão do exemplo e o que foi feito com ele; ao abrir de novo, o exemplo vem como era. Planilhas importadas ficam.

## [1.11.1] - 2026-12-06

### Alterado
- **Visão geral mais leve.** Sai o quadro Próximo passo. As duas roscas ficam lado a lado em quadros com mais espaço, e as últimas alterações ficam embaixo, em toda a largura.
- **Grin 3.21.** O logo da barra lateral reage ao mouse como um link.

## [1.11.0] - 2026-12-06

### Adicionado
- **Visão geral da tabela.** Com uma tabela carregada, o logo do Laika abre a visão geral: a saúde de Pessoas e de Empresas em duas roscas lado a lado (Crítico, Atenção, Observação e Sem problema, nas cores do Grin), as últimas alterações e o próximo passo, com o botão que leva até ele. Cabe na altura da janela. Sem tabela, o logo leva à importação.
- **Troca de tela com movimento.** O conteúdo de cada tela nova entra com o movimento do Grin, uma vez só por troca.

## [1.10.0] - 2026-12-06

### Alterado
- **Barra lateral como a do Canis.** No alto, Revisão e Duplicados; depois o nome da tabela importada como título, com Pessoas e Empresas. Histórico vai para o rodapé, acima de Ajuda. Saem Dados financeiros e Importar outro arquivo; Fechar tabela passa para o menu Ajuda.
- **Revisão e Duplicados.** Os botões de tabela mostram o nome (Pessoas, Empresas) além do ícone, e Dados financeiros sai deles. A Revisão não repete mais "N linhas com problemas" sob o título.
- **Tipos de duplicado.** "Todos", "Mesmo nome" e "Mesmo e-mail" viram um menu só, de escolha múltipla por nível, como Tipos de problema; os tipos escolhidos aparecem à direita do botão, cada um com o X para tirar.

## [1.9.8] - 2026-12-06
### Alterado
- Grin 3.19 → 3.20: barras de rolagem finas, em cinza de baixo contraste e sem trilho.

## [1.9.7] - 2026-12-05

### Adicionado
- **Ajuda > Limpar cache (Grin 3.19).** Apaga a cópia da página guardada pelo navegador e recarrega; a tabela salva neste navegador fica.

## [1.9.6] - 2026-12-05

### Alterado
- **Grin 3.18, a mesma versão do Vezen e do Canis.** Diálogos e gavetas do Grin fecham com movimento. A tela do Laika não muda.

## [1.9.5] - 2026-12-05

### Alterado
- **Grin 3.17.** O terceiro nível de saúde aparece por extenso: Observação.

## [1.9.4] - 2026-12-05

### Alterado
- **Grin 3.16.** O terceiro nível de saúde passa a se chamar Obs, no lugar de Informação: não é erro, é um dado que vale observar.

## [1.9.3] - 2026-12-05

### Alterado
- **Grin 3.15, a mesma versão do Vezen e do Canis.** O botão Colunas da barra da tabela mostra só o ícone, com o nome na dica, como pede o Grin 3.15.

## [1.9.2] - 2026-12-04

### Alterado
- **Grin 3.14, a mesma versão do Vezen.** Traz os componentes novos do Grin (campo de data, campo com máscara, filtro por campo, indicador de saúde, opção Criar no combobox e o script da tabela, que só atua nas tabelas com `data-sortable` ou `data-resizable`). A tela do Laika não muda.

## [1.9.1] - 2026-12-01

### Corrigido
- **Revisão e Duplicados abrem na tabela que tem o que mostrar.** A tela ficava na tabela que estava aberta antes: com os dados financeiros abertos, Duplicados mostrava "Nenhum duplicado encontrado" enquanto a barra lateral marcava um grupo em Pessoas. Agora, com zero na tabela atual, abre na primeira tabela que tem registros.

## [1.9.0] - 2026-12-01

### Alterado
- **Arquivos exportados com o prefixo `laika_`.** As tabelas saem como `laika_pessoas_…`, `laika_empresas_…` e `laika_financeiro_…`, e o histórico como `laika_historico_…` (antes `canis_`).

## [1.8.0] - 2026-12-01

### Alterado
- **Textos da tela sem o nome do Canis.** A tela inicial, o mapeamento, os avisos, a exportação, a gaveta, as ferramentas e o tour descrevem o que o Laika faz sem citar o Canis ("campo reconhecido", "cabeçalho padrão", "a importação recusaria"). O Canis fica só na documentação, como contexto e histórico. O README acompanha.

## [1.7.0] - 2026-12-01

### Corrigido
- **Grin 3.8, a mesma versão do Vezen.** Janelas Aparência e Ajuda, menus e etiquetas saem animados (antes sumiam de uma vez). Nas tabelas, a célula com avatar e duas linhas cabe na linha: avatar menor, linha com respiro e segunda linha em cinza.

## [1.6.0] - 2026-12-01

### Alterado
- **Grin 3.6, a mesma versão do Vezen.** Mais espaço em todas as telas: margens de 56 px dos lados (`--gutter`) e 32 px entre o cabeçalho e o conteúdo, título em 32 px, barra lateral com mais respiro em cima.

## [1.5.0] - 2026-12-01

### Alterado
- **Grin 3.4, a mesma versão do Vezen.**
- **Tela inicial com respiro.** A área de upload segue o Grin 3.4: "Arquivo CSV ou XLSX", uma linha de apoio e os botões Escolher arquivo e Abrir dados de exemplo lado a lado, sem o "ou" repetido; sai o padding próprio que apertava a área.

## [1.4.3] - 2026-12-01

### Alterado
- **Regra de tom mais estrita.** O verificador recusa qualquer "ainda"; textos reescritos ("Sem colunas escolhidas", "sem alterações", "Sem ações registradas").

## [1.4.2] - 2026-12-01

### Alterado
- **Grin 3.3, a mesma versão do Vezen.**
- **Regra dura de tom.** `tools/checar-tom.cjs` confere todos os textos da tela e falha com segunda pessoa, ordens, "ainda", "dá para" e exclamação. Entra nos testes e no AGENTS.md.

## [1.4.1] - 2026-12-01

### Alterado
- **Grin 3.2, a mesma versão do Vezen.**
- **Tom dos textos.** Avisos, regras de validação, dicas e mensagens deixam de dar ordens ("Confira", "Informe", "Use", "Arraste") e passam a dizer o que falta ou o que acontece, por exemplo "O ano precisa de 4 dígitos" e "Os valores aceitos são Sim e Não". A área de importação diz "Arquivo CSV ou XLSX solto aqui".
- **Sai o botão de altura da linha da barra da tabela.** A densidade fica só no painel Aparência, como manda o Grin.

## [1.4.0] - 2026-12-01

### Alterado
- **Grin 3.1, a mesma versão do Vezen.**
- **Painel Filtros.** Cabe na janela (rola por dentro em vez de passar da borda), se move pelo título para mostrar a tabela embaixo sem fechar, e os grupos Crítico, Atenção e Informação levam o ícone e a cor do nível.
- **Tela inicial com descrição.** Abaixo de "Limpar uma tabela", uma linha diz o que o Laika faz, como na tela inicial do Vezen.

## [1.3.1] - 2026-12-01

### Alterado
- A confirmação de Fechar tabela ganhou o botão Exportar, como a de Apagar dados do Vezen, e o texto ficou impessoal.
- Textos da tela sem segunda pessoa nem "dá para": tipo Livre, Ferramentas de limpeza, mesclar e o passo Duplicados do tour.

## [1.3.0] - 2026-12-01

### Alterado
- **Grin 3.0, a mesma versão do Vezen.** Densidade compacta como padrão: controles de 32 px, texto de 14 px e linhas de 36 px. Na mesma tela de 900 px cabem cerca de 20 linhas, contra 9 antes. A densidade confortável continua no painel Aparência e no botão de altura da linha.
- O nome do arquivo saiu da linha própria acima do título e foi para a linha de dados sob o título, junto com a contagem e "Salvo neste navegador".
- Barra da tabela numa linha só: busca, Filtros e os filtros ligados como chips; à direita, Ferramentas de limpeza, altura da linha e Colunas.
- Os botões Só com problemas, Não conferidas e Mostrar excluídas e os botões de nível da Revisão foram para o painel Filtros, que abre por cima da tabela com os tipos de problema de cada nível e o número de linhas de cada um. O filtro por coluna abre pelo mesmo painel.
- Células com problema sem fundo colorido: texto na cor do nível e uma linha na borda esquerda. A coluna Saúde mostra ícone e texto, sem a pílula.
- Passo Filtros do tour descreve o painel novo.

## [1.2.0] - 2026-11-26

### Alterado
- **Painel Ajuda (Grin 2.55, a mesma versão do Vezen).** O botão Tour guiado da barra lateral virou o botão Ajuda, que abre um painel com o Tour guiado e, no fim, a versão do Laika, o autor e a versão do Grin. A assinatura saiu do fim da tela inicial. O último passo do tour aponta para Ajuda.

## [1.1.25] - 2026-11-25

### Corrigido
- Grin 2.54. No tour, depois de abrir uma linha, o destaque da linha não atravessa mais a gaveta aberta por cima.

## [1.1.24] - 2026-11-25

### Alterado
- Grin 2.53. Novo texto da boas-vindas do tour, em dois parágrafos: o que o Laika faz e a oferta do tour. Os passos não falam mais com a pessoa em segunda pessoa.

## [1.1.23] - 2026-11-25

### Corrigido
- O README citava o Grin 2.51. `tools/atualizar-grin.cjs` agora avisa quando um documento não cita a versão nova.

## [1.1.22] - 2026-11-25

### Alterado
- Grin 2.52. O tour começa com uma janela de boas-vindas, maior e no centro, com o logo: conta o problema que o Laika resolve e lista o que a pessoa faz no tour. Os passos seguintes ficaram mais curtos e falam com a pessoa ("você").

## [1.1.21] - 2026-11-25

### Adicionado
- `AGENTS.md` (com `CLAUDE.md` apontando para ele): o que é o Laika, como o `index.html` está organizado, como a tela funciona (estado, eventos, histórico, gravação, tour), regras que não podem quebrar, a relação com o Grin, testes e o que fazer ao terminar uma mudança.
- `tools/atualizar-grin.cjs`: troca o Grin embutido por outra versão publicada, atualiza a versão nos documentos e confere as fontes.

## [1.1.20] - 2026-11-25

### Alterado
- A busca da tabela mostra "Buscar", que cabe inteiro no celular. O nome completo, "Buscar na tabela", continua para leitores de tela.

## [1.1.19] - 2026-11-25

### Alterado
- Grin 2.51. No celular, a Tabela e a Revisão mostram uma linha só acima da tabela: busca, Filtros, Ferramentas e Colunas. O botão Filtros (com a contagem dos ligados) abre a linha das tabelas e dos níveis, os filtros, "Não conferidas" e "Só com problemas". No computador nada muda. O passo do tour sobre os filtros aponta para o botão Filtros no celular.

## [1.1.18] - 2026-11-25

### Adicionado
- Tour guiado, com o tour do Grin. Abre sozinho na primeira visita e fica na barra lateral, em "Tour guiado". É um exercício com os dados de exemplo: abrir o exemplo, ver a tabela e a coluna Saúde, abrir uma linha com problema, corrigir um campo, marcar como conferida, fechar a linha, ver os filtros da Revisão, um grupo de Duplicados e o botão Exportar. Feita cada ação, o cartão diz "Feito" e espera o Próximo.

### Alterado
- Grin 2.50.
- Documentação: o README ganhou a seção "Na tela" (tour, colunas Saúde e conferida, Linha da planilha, menu Colunas, filtros da Revisão, Ferramentas sem correção em lote); `docs/decisoes.md` e `docs/regras.md` usam o nome atual do botão "Não são duplicados".

## [1.1.17] - 2026-11-25

### Alterado
- Grin 2.49. Na tela inicial, a área do arquivo volta à altura própria; o espaço livre abaixo fica vazio.

## [1.1.16] - 2026-11-25

### Alterado
- Grin 2.48, a mesma versão do Vezen.

## [1.1.15] - 2026-11-25

### Alterado
- A coluna Linha (o número na planilha original) fica escondida; quem precisa liga em Colunas, "Linha da planilha". A marca de conferida ganhou uma coluna estreita própria, logo depois de Saúde.

## [1.1.14] - 2026-11-25

### Adicionado
- Menu Colunas com a ordem e as colunas fixas, como em Configurar colunas do Grin 2.47. Cada coluna tem uma alça para arrastar (ou Alt e setas), a caixa que mostra ou esconde e um alfinete que fixa a coluna à esquerda. As fixas ficam num grupo no topo. "Restaurar" volta à ordem e às colunas da importação. Com mais de 12 colunas, o menu tem busca. A ordem e as fixas ficam salvas com a sessão.

## [1.1.13] - 2026-11-25

### Alterado
- Grin 2.46. Na Revisão saiu o botão Correções em lote; as mesmas correções (espaços, maiúsculas, separar valores, valores fora da lista) ficam em Ferramentas, por coluna e com prévia. O botão Ferramentas mostra só o ícone, com o nome no tooltip.

## [1.1.12] - 2026-11-25

### Alterado
- Grin 2.45. Na tela inicial, a área do arquivo ocupa a altura livre até a assinatura, com o botão no meio; o título continua no lugar de sempre.

## [1.1.11] - 2026-11-25

### Alterado
- Grin 2.44.
- Tela inicial só com o título e a área do arquivo. Saíram a descrição, o aviso sobre o navegador e a lista de formatos; o link para os dados de exemplo fica dentro da área do arquivo, centralizado com o resto.
- Revisão com duas linhas de filtros. A primeira junta a tabela (só ícone e contagem, com o nome no tooltip), os níveis e as correções em lote; a segunda é a busca. No celular, os botões com ícone mostram só o ícone e a contagem. Em Duplicados, a tabela e os motivos ficam na mesma linha.
- Busca com o texto "Buscar na tabela"; a busca diminui para a barra caber numa linha.
- Histórico › Resumo da limpeza em seções na largura da página, no lugar de um cartão estreito por tabela. Conferidas em indicadores, problemas numa tabela só com um bloco por tabela do arquivo, alterações numa tabela com uma coluna por tabela, células alteradas por coluna e ações registradas. Saíram os parágrafos explicativos do topo.

## [1.1.10] - 2026-11-24

### Alterado
- Grin 2.43, a mesma versão do Vezen.

## [1.1.9] - 2026-11-24

### Alterado
- Importação em passos, como no padrão Importar arquivo do Grin 2.42. Depois do arquivo, a tela Formato da planilha pergunta só o formato, já com o provável marcado, e diz quantas colunas foram reconhecidas. As colunas reconhecidas já vêm ligadas aos campos. Mapear colunas só é a ação principal quando sobra coluna sem campo, e mostra só essas colunas (com "Mostrar as N colunas"). Separador, codificação e cabeçalho ficam em "Opções do arquivo".
- Os dados de exemplo abrem direto na tabela.

## [1.1.8] - 2026-11-24

### Alterado
- Mapear colunas: a explicação longa do modelo fica fechada em "Como as colunas são usadas". A tabela de colunas sobe e aparece sem rolar.

## [1.1.7] - 2026-11-24

### Alterado
- Revisão: os tipos de problema saem da área de cima. Crítico, Atenção e Informação abrem um menu com caixas de seleção ("Todos" e cada tipo), e dá para combinar tipos de níveis diferentes. As correções em lote ficam num só botão de menu. A tabela começa logo abaixo.
- "Info" passa a "Informação", como no Grin.
- Celular: a página inteira rola e a tabela cresce com as linhas, em vez de ficar numa janela pequena embaixo do cabeçalho.
- Grin 2.41.

## [1.1.6] - 2026-11-24

### Alterado
- Grin 2.40. Os níveis atenção e informação usam o Grin: `.cell-info` na tabela e `.field-message.info` na gaveta. O campo com atenção mantém a borda normal; só o erro muda a borda.
- Barra de ações em massa com os botões `.btn.xs` do Grin, e Excluir em vermelho (`.btn.xs.danger`).
- O botão Confortável/Compacta sai da barra da tabela: a densidade se muda no painel Aparência. A barra cabe numa linha.
- O rodapé da gaveta tem só botões. As dicas de teclado saem dali; os atalhos estão no texto de ajuda de cada botão.

## [1.1.5] - 2026-11-24

### Alterado
- Grin 2.39. Diálogos e gaveta seguem a regra do diálogo desenhado: `.dialog-veil` do Grin no lugar do véu próprio, e o resto da tela fica `inert` enquanto estão abertos, para o foco não sair deles com Tab.
- Diálogo novo sem foco definido (Exportar, Mesclar) começa no primeiro campo, como pede o Grin.

## [1.1.4] - 2026-11-24

### Alterado
- Grin 2.38, a mesma versão do Vezen.

## [1.1.3] - 2026-11-24

### Alterado
- Grin 2.37.
- Diálogos pela regra do modal do Grin. Na confirmação, o foco começa em Cancelar, e não mais na ação (por exemplo, "Fechar tabela"). O rodapé tem só os botões: a dica "Ctrl+Enter confirma · Esc fecha" saiu, porque empurrava o botão principal para outra linha. Os atalhos continuam funcionando.

## [1.1.2] - 2026-11-24

### Alterado
- Grin 2.35.
- Largura do Grin: em telas largas, o cabeçalho e o conteúdo crescem até 1440 px e depois ficam centralizados. Só a tabela da Planilha vai de borda a borda, como no tipo Planilha do Grin. Antes o cabeçalho, os cartões de Duplicados e o Histórico iam até a borda da janela.
- As ações do cabeçalho ficam alinhadas pelo topo com o título, pela regra do Grin (antes uma regra própria do Laika fazia o mesmo).

## [1.1.1] - 2026-11-24

### Alterado
- Grin 2.32, a mesma versão do Vezen. O tooltip some com um clique e com a rolagem.

## [1.1.0] - 2026-11-24

### Alterado
- Grin 2.30.
- Sem barra superior, como pede o Grin. O nome do arquivo e o aviso de salvo ficam acima do título, e desfazer e refazer ficam ao lado de Exportar. O título fica no mesmo lugar em todas as telas e no mesmo lugar do Vezen.
- A barra lateral usa o `sidebar.js` do Grin para recolher, expandir e abrir no celular. A escolha de recolher fica guardada pelo Grin, e no celular a barra fecha ao escolher uma tela.
- O botão de tema é o do Grin (`data-theme-toggle`).
- Todos os ícones vêm do Grin. Antes 18 eram desenhos próprios do Laika.
- O logo usa `.app-logo-mark`, o quadrado de 24 px do Grin.

### Removido
- O botão "Recolher barra superior", que não tem mais função.

## [1.0.2] - 2026-11-21

### Alterado
- Grin 2.27. A tela inicial tem a mesma estrutura das outras telas: barra superior, cabeçalho no mesmo lugar e conteúdo na largura da página, com a assinatura no fim da janela. A coluna centralizada mudava a posição do título ao abrir uma tabela.
- Margem lateral de 32 px em todas as telas, a mesma do Grin e do Vezen (antes 24 px). No celular, 16 px.

## [1.0.1] - 2026-11-21

### Alterado
- Grin 2.26. A tela inicial usa a largura do padrão Tela inicial do Grin (`--size-start`, 680 px), a mesma do Vezen. Visualmente não muda.

## [1.0.0] - 2026-11-21

Primeira versão estável do Laika, aprovada pelo dono do produto em 21/11/2026. Não há mudança de funcionamento em relação à 0.3.4.
- Visual e partes obrigatórias do Grin 2.25: barra lateral do Grin, versão no logo, tema claro e escuro com sol e lua, painel Aparência e assinatura na tela inicial.
- Regras de detecção, importação, mapeamento, duplicados com mescla manual, histórico e exportação no formato do Canis, conferidas por `tests/regras.test.cjs`.

## [0.3.4] - 2026-11-21

### Alterado
- Tela inicial: o conteúdo fica centralizado na vertical, com o mesmo espaço acima e abaixo, e a assinatura no fim da janela.

## [0.3.3] - 2026-11-21

### Alterado
- Tela inicial cabe numa janela de notebook (1346 × 734) sem rolar, com ou sem sessão guardada.
- Sem barra superior na tela inicial, onde não há tabela aberta.
- Com uma sessão guardada, "Continuar" é o botão principal e "Escolher arquivo" passa a secundário. "Continuar de onde parei" virou "Continuar", e a data da sessão fica numa linha própria.
- Textos mais curtos na apresentação, na área de arrastar e no aviso sobre os dados.

## [0.3.2] - 2026-11-21

### Alterado
- Grin 2.25. Na tela inicial, a assinatura fica no fim da janela, com 20 px de espaço embaixo, como no Vezen.

## [0.3.1] - 2026-11-21

### Alterado
- Grin 2.23. A assinatura aparece só na tela inicial, no fim do conteúdo, e rola com ele. Antes era uma faixa fixa embaixo de todas as telas.
- O logo cabe num quadrado de 24 px, como os do Grin e do Vezen. O desenho, mais largo que alto, fica centralizado nesse quadrado.

## [0.3.0] - 2026-11-21

### Adicionado
- Versão ao lado do nome, no logo da barra lateral.
- **Painel Aparência do Grin** no pé da barra lateral, logo abaixo do botão de tema, com tema, alto contraste, densidade e tamanho da fonte. O tema e a densidade escolhidos ali e os dos botões do Laika ficam sempre iguais.
- **Assinatura** embaixo de cada tela: "Laika 0.3.0 · por Saúl Ossorio", com a versão do Grin usada.

### Alterado
- Grin 2.22 (https://github.com/saulossorio/grin/releases/tag/v2.22).

### Não mudou
- Regras de detecção, importação, mapeamento, duplicados, histórico e exportação.

## [0.2.0] - 2026-11-21

### Alterado
- Visual do Laika trocado pelo Grin 2.19 (https://github.com/saulossorio/grin/releases/tag/v2.19). O `index.html` traz `dist/grin.inline.css` e `dist/grin.js` copiados dessa versão.
- Fontes Geist e Geist Mono no lugar de Public Sans e JetBrains Mono. A licença SIL OFL 1.1 das fontes está em `assets/OFL.txt`.
- Barra lateral, cabeçalho, botões, tabela, gaveta, diálogos, menus, avisos, filtros e campos usam as classes do Grin. O CSS próprio do Laika ficou só com o que é desta ferramenta (tabela de largura fixa, mapeamento, duplicados, histórico), sempre com tokens do Grin.
- A densidade Compacta e Confortável muda também a altura dos controles, como no Grin.
- No celular, a barra lateral abre pelo botão de menu no canto superior esquerdo.
- Logo novo: três triângulos equiláteros verdes do mesmo tamanho, duas orelhas e o rosto, na barra lateral, no favicon e em `assets/laika-logo.svg`.

## [0.1.0] - 2026-10-29

Primeira versão como projeto próprio. Parte do Canis Lite de 23/10/2026.

### Adicionado
- Logo do Laika (cabeça de cachorro com capacete) no cabeçalho e no favicon, em `assets/laika-logo.svg`.
- `docs/regras.md`: todas as regras de detecção agrupadas por severidade (Crítico, Atenção, Info), com ID, exemplo, ferramenta e função do código.
- `docs/formato-sirius.md` e `docs/decisoes.md`.
- `tests/regras.test.cjs`: confere cada regra e que `docs/regras.md` cita todos os tipos de problema e IDs do código.
- Dados fictícios em `tests/dados/` e o script que os gera.

### Alterado
- Renomeado de Canis Lite para Laika: nome, título, favicon, cabeçalho e chaves de armazenamento do navegador (`laika-*`). O Laika não compartilha sessão nem preferências com o Canis Lite.
- `index.html` é o próprio Laika (antes era uma página "em construção").
- Comentários que mandavam rodar `node lite/montar.cjs` agora apontam para `docs/regras.md` e `tests/`.
