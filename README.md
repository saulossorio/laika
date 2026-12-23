# Laika

Ferramenta para abrir, analisar, limpar e exportar planilhas de contatos (pessoas e empresas). É um único arquivo HTML: abre no navegador, funciona sem internet e **os dados não saem do seu computador**.

O caso principal é o relatório "Vínculos Empresariais" do Sirius, que vem com pessoas e empresas juntas e vira duas tabelas ligadas, Pessoas e Empresas, mais uma tabela de Dados financeiros quando o arquivo tem valores.

## Como usar

1. Abra `index.html` no navegador (duplo clique). Não há nada para instalar.
2. Carregue o arquivo: CSV, TXT, TSV, XLSX ou o `.xls` do Sirius (que na verdade é uma página HTML salva com essa extensão). Planilhas `.xls` binárias antigas não abrem: salve como `.xlsx` ou CSV.
3. Escolha o formato da planilha (Pessoas e Empresas, Pessoas, Empresas ou Livre). O Laika já marca o provável e liga as colunas que reconhece pelo nome. A tela de mapear colunas só aparece se sobrar coluna sem campo, ou se você pedir para conferir. Os dados de exemplo abrem direto na tabela.
4. Revise os problemas, do mais grave ao mais leve: **Crítico**, **Atenção**, **Informação**. Nada é corrigido sozinho: use as ferramentas de limpeza (separar valores, trocar valores, completar zeros, mesclar duplicados) ou edite a célula.
5. Exporte. Antes de gerar o arquivo, o Laika avisa quantas linhas a importação recusaria.

Para experimentar sem dados reais, use o link "abra os dados de exemplo" na tela inicial ou abra `tests/dados/sirius-vinculos-ficticio.xls`.

## Na tela

- **Tour guiado:** abre sozinho na primeira visita e fica na página **Ajuda** (último item da barra lateral), que documenta cada tela, os níveis de problema e os atalhos de teclado. É um exercício com os dados de exemplo: abrir uma linha com problema, corrigir, marcar como conferida, ver a Revisão, os Duplicados e a exportação. Feita cada ação, o tour espera o Próximo.
- **Tabela:** a coluna Saúde mostra o problema mais grave da linha; a coluna estreita ao lado marca as linhas conferidas. O número da linha na planilha original fica escondido e se liga em Colunas, "Linha da planilha". Os nomes dos campos, a ordem das colunas e os blocos da gaveta são os do Canis; a gaveta é a ficha do Canis, em leitura, com um formulário por bloco e os botões das abas (Adicionar pessoa, Adicionar valor, Trocar de empresa, Desvincular). Pessoas e valores adicionados entram no fim da tabela e da exportação. O título que a coluna tem no arquivo aparece no ícone ao lado do campo e na dica do título da coluna. Os campos do Canis que o arquivo não tem aparecem vazios e só saem na exportação depois de preenchidos.
- **Colunas:** o menu mostra ou esconde cada coluna, muda a ordem (arrastar pela alça ou Alt e setas) e fixa colunas à esquerda. "Restaurar" volta à ordem da importação. Tudo fica salvo com a sessão.
- **Revisão:** só as linhas com problema, das mais graves às mais leves. Acima da tabela, as tabelas (Pessoas e Empresas) e o botão Tipos de problema, com o menu de escolha múltipla agrupado por nível (Crítico, Atenção, Observação) e o número de linhas de cada tipo; os tipos escolhidos ficam como chips ao lado. As ações de cada problema e Conferir ficam na gaveta da linha. As mesmas funções da Revisão do Canis.
- **Ferramentas de limpeza:** um botão só com ícone, ao lado de Colunas. As correções em várias linhas são feitas por coluna e com prévia; não há correção em lote pelos níveis.
- **Duplicados**, **Histórico** (uma linha por alteração, com busca e filtros por tabela e ação, como no Canis) e **Exportar**, que avisa quantas linhas a importação recusaria.

## O que o Laika confere

Cada problema tem um nível de severidade. A lista completa, com exemplos e a função do código de cada regra, está em [docs/regras.md](docs/regras.md).

| Nível | Significado |
|---|---|
| Crítico | A importação recusaria a linha. Por exemplo: e-mail inválido, CNPJ com dígito errado, valor fora da lista, pessoa sem nome, e-mail ou identificação duplicados |
| Atenção | A importação aceita, mas vale conferir. Por exemplo: e-mail de função, telefone ou CEP fora do padrão, gênero diferente do nome, possível duplicado |
| Informação | Nota. Por exemplo: espaços extras, nome em maiúsculas |

## Segmentos

As empresas têm Segmento e Subsegmento, dos 20 segmentos oficiais. Os segmentos, os subsegmentos, a tabela CNAE → subsegmento e a equivalência das categorias antigas do Sirius ficam num lugar só: o bloco `<script id="segmentos">` do `index.html` (procurar por `SEGMENTOS`). O começo do bloco explica como mudar um nome, acrescentar ou tirar um segmento e mudar a tabela da CNAE. Depois de mudar, rodar `node tests/regras.test.cjs`, que confere se toda linha aponta para um segmento que existe.

O mesmo bloco existe no Canis (`codigo/src/lib/segmentos.js`) e no Webb, cada um com a sua cópia: para mudar em todos, mudar num e colar o bloco inteiro nos outros.

Na planilha, a coluna CNAE principal indica o segmento quando ele falta (Preencher pela CNAE) e avisa quando o informado é outro; o informado fica. Categoria da lista antiga do Sirius vira o segmento novo pela troca de valores, que já vem com a equivalência escolhida.

## Privacidade

- O arquivo não faz chamadas de rede e não carrega nada de fora.
- A sessão fica salva só no navegador de quem usa (armazenamento local).
- Não guarde neste repositório relatórios nem exportações com dados reais. O `.gitignore` bloqueia `.xls`, `.xlsx` e `.csv` fora de `tests/dados/`, que só tem dados fictícios.

## Onde está cada coisa

| Caminho | O que é |
|---|---|
| `index.html` | O Laika inteiro: o Grin 3.38 (estilos e scripts, copiados da release), os segmentos (`<script id="segmentos">`), as regras (`<script id="regras">`) e a tela |
| `docs/regras.md` | Todas as regras, agrupadas por severidade |
| `docs/formato-sirius.md` | Como é o relatório do Sirius e como o Laika o lê |
| `docs/decisoes.md` | Por que o Laika é assim, e de onde vêm os IDs (`RN-*`, `D-*`) |
| `tools/atualizar-grin.cjs` | Troca o Grin embutido no `index.html` por outra versão publicada |
| `tools/check-tone.cjs` | Verificador de tom dos textos da tela, copiado do Grin (`dist/check-tone.cjs`). Roda antes de cada commit |
| `AGENTS.md` | Instruções para agentes de IA que forem mudar o código. O `CLAUDE.md` aponta para ele |
| `tests/` | Testes das regras e dados fictícios. Veja [tests/README.md](tests/README.md) |
| `assets/laika-logo.svg` | Logo |
| `assets/OFL.txt` | Licença das fontes Geist e Geist Mono, que vêm com o Grin |
| `CHANGELOG.md` | Histórico de versões |

## Testes

Precisa só do Node.js:

```sh
node tests/regras.test.cjs
```

## Origem

O Laika nasceu como o Canis Lite, a versão em arquivo único do Canis. Usa as mesmas colunas, listas e regras de detecção, mas é um projeto à parte. Veja [docs/decisoes.md](docs/decisoes.md#laika-e-canis).
