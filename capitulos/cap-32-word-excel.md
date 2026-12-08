# Capítulo 32 · Word e Excel

Doc: https://claude.ai/artifact/6bYkAUeDjuDPYcNNHWXqCP · 08/12/2026

## Cabeçalho do tópico

Word e Excel valem, na projeção editorial, 1 a 2 das 5 questões de Informática: a banca cobra referência de célula, função e atalho, não estética de documento.

| Item | Conteúdo |
| --- | --- |
| Edital HCRP 38/2026 | Bloco IV, item 2 — "Word: formatação, tabelas, mala direta, revisão e demais utilidades" · "Excel: fórmulas, gráficos, filtros, tabelas dinâmicas e demais utilidades" |
| Selo | **MÉDIA (40–74%)** — estimativa editorial, não estatística |
| Itens projetados | 1–2 de 5 em Informática (estimativa) |
| Atribuição do Anexo II | 45 — dados e sistemas institucionais só para fins profissionais; 46 — LGPD (Cap. 30) |
| Versão de referência | Microsoft 365, Windows, pt-BR; funções em português; separador de argumentos ponto e vírgula |

## 32.1 Word: formatação, tabelas, mala direta e revisão

### Formatação em três níveis

| Nível | O que muda | Exemplos |
| --- | --- | --- |
| Caractere | Aparência da letra selecionada | Fonte, tamanho, negrito, itálico, sublinhado, maiúsculas/minúsculas |
| Parágrafo | Bloco até o Enter | Alinhamento, recuo, espaçamento entre linhas |
| Página/seção | Folha inteira | Margens, orientação, quebra de página (Ctrl+Enter) |

### Atalhos do Word conferidos (página oficial pt-BR)

| Ação | Atalho |
| --- | --- |
| Negrito | Ctrl+N |
| Itálico | Ctrl+I |
| Sublinhado | Ctrl+S |
| Salvar | Ctrl+B |
| Salvar como | F12 |
| Novo documento | Ctrl+O |
| Imprimir | Ctrl+P |
| Centralizar | Ctrl+E |
| Alinhar à esquerda | Ctrl+Q |
| Justificar | Ctrl+J |
| Desfazer / Refazer | Ctrl+Z / Ctrl+Y |
| Quebra de página | Ctrl+Enter |
| Aumentar / diminuir fonte | Ctrl+Shift+> / Ctrl+Shift+< |
| Alternar maiúsculas/minúsculas | Shift+F3 |
| Editor | F7 |
| Hiperlink | Ctrl+K |
| Controlar Alterações | Ctrl+Shift+E |

Não cobrados: a página avisa que lista o layout dos EUA e se contradiz em Ctrl+A, alinhar à direita, Localizar e Substituir.

Pegadinha: no Word pt-BR, Ctrl+N = negrito e Ctrl+S = sublinhado (distrator: "New"/"Save" do inglês).

### Tabelas

Inserir > Tabela. Tab avança de célula e, na última, cria linha (clássico, não conferido).

### Mala direta

Documento principal + fonte de dados + campos de mesclagem; uma cópia por linha.

- Fonte: Excel, .txt (tabulação) ou .csv (Microsoft).
- 1ª linha = nomes de coluna únicos, sem linhas em branco; feche o Excel antes (Tecnoblog).
- CEP como **Texto** (como número perde o zero à esquerda, ex. "00399").
- Correspondências: Iniciar Mala Direta → Selecionar Destinatários → Inserir Campo de Mesclagem → Visualizar Resultados → Concluir e Mesclar (rótulos clássicos).

### Revisão

- Controlar Alterações (Ctrl+Shift+E).
- "A única maneira de remover alterações controladas permanentemente de um documento é aceitá-las ou rejeitá-las."
- Marcação Simples (padrão), Todas as Marcações, Sem Marcação ("não exclui as alterações"), Original.
- Editor (F7): sublinhados vermelho, azul e roxo; a página não define as cores.

## 32.2 Excel

### Fórmula e operadores

- Começa com `=`; Enter; até 8.192 caracteres; separador `;` em pt-BR.

| Tipo | Operadores |
| --- | --- |
| Aritméticos | + − * / % ^ |
| Comparação | = > < >= <= <> |
| Texto | & |
| Referência | : intervalo · ; união · espaço interseção |

### Precedência oficial

1. Referência (: espaço ;)
2. Negação
3. %
4. ^
5. * /
6. + −
7. &
8. Comparação

Mesmo nível: esquerda → direita. `=5+2*3` = 11; `=(5+2)*3` = 21. `=-2^2` = 4 (deduzido da tabela).

### Referências

| Original | Tipo | Copiada 2 linhas e 2 colunas |
| --- | --- | --- |
| `A1` | relativa | `C3` |
| `$A$1` | absoluta | `$A$1` |
| `A$1` | mista (linha) | `C$1` |
| `$A1` | mista (coluna) | `$A3` |

F4 alterna os tipos. `=B4*C4` em D4 copiada para D5 → `=B5*C5`; `=$B$4*$C$4` não muda.

### Funções

| Função | Sintaxe | Banca explora |
| --- | --- | --- |
| SOMA | `=SOMA(A1:A10)` · Alt+= | AutoSoma abaixo da coluna / à direita da linha |
| SE | `=SE(teste_lógico;valor_se_verdadeiro;[valor_se_falso])` | texto entre aspas; 3º opcional |
| CONT.SE | `=CONT.SE(intervalo;critério)` | ">=140" entre aspas; sem maiúsc./minúsc.; ? e *; vários = CONT.SES |
| CONT.NÚM | `=CONT.NÚM(valor1;...)` | só números; CONT.VALORES p/ texto |
| PROCV | `=PROCV(valor_procurado;matriz_tabela;núm_índice_coluna;[intervalo_pesquisa])` | 1ª coluna; FALSO/0 exata; omitido = aproximada; #N/D |
| SEERRO | `=SEERRO(valor;valor_se_erro)` | #N/D, #VALOR!, #REF!, #DIV/0!, #NÚM!, #NOME? |

### Erros

- #DIV/0!: divisão por zero ou célula vazia; `=SE(A3;A2/A3;0)` ou `=SEERRO(A2/A3;0)` (SEERRO esconde todos os erros).
- #N/D: PROCV não encontrou.

### Gráficos, filtros, tabela dinâmica

- F11 = folha de Gráfico separada; Alt+F1 = gráfico inserido.
- Filtro (Dados > Filtro) oculta temporariamente; não exclui.
- Tabela dinâmica: Inserir > Tabela Dinâmica; uma linha de cabeçalho, sem células mescladas; Valores: número = Soma, texto = Contagem; precisa Atualizar/Atualizar Tudo.

### Atalhos do Excel conferidos

Ctrl+; data · Ctrl+Shift+: hora · F2 editar · F4 repetir · Ctrl+1 Formatar Células · Ctrl+PgDn/PgUp planilhas · Shift+F11 nova planilha · Ctrl+Enter preenche seleção · Alt+Enter nova linha na célula · Ctrl+D preencher para baixo · F9 calcular · Ctrl+Alt+T Criar Tabela (pt-BR).

## 32.3 CUIDADO / PEGADINHA DE BANCA

| # | Rótulo | A banca escreve | O correto é |
| --- | --- | --- | --- |
| 1 | ABSOLUTO | Ao copiar, referências nunca mudam | Só o que tem cifrão fica fixo |
| 2 | TROCA | `A$1` trava a coluna | Trava a linha; `$A1` trava a coluna |
| 3 | NÚMERO | `=-2^2` = −4 | = 4 (negação antes de ^) |
| 4 | TROCA | Soma e multiplicação mesma prioridade | * / antes de + − |
| 5 | TROCA | PROCV sem 4º argumento = exata | Omitido = aproximada |
| 6 | ABSOLUTO | PROCV busca em qualquer coluna | Só na 1ª coluna |
| 7 | TROCA | Filtro exclui linhas | Oculta temporariamente |
| 8 | ABSOLUTO | Dinâmica se atualiza sozinha | Precisa Atualizar |
| 9 | TROCA | Número em Valores = Contagem | Soma; texto = Contagem |
| 10 | TROCA | CONT.SE diferencia maiúsculas | Não diferencia; 1 critério |
| 11 | TROCA | CONT.NÚM conta texto | Só números; CONT.VALORES |
| 12 | TROCA | F11 insere na planilha | F11 folha separada; Alt+F1 inserido |
| 13 | TROCA | Sem Marcação aceita alterações | Só oculta |
| 14 | COMPETÊNCIA | Word pt-BR: Ctrl+N novo, Ctrl+S salvar | N negrito, S sublinhado, O novo, B salvar |
| 15 | NÚMERO | CEP como Número preserva o zero | Formatar como Texto |

## 32.4 Módulo de Fixação (8 q)

1. D2 `=B2*$C$1` copiada para D5. A) `=B2*$C$1` B) `=B5*$C$4` C) `=B5*C4` D) `=B5*$D$1` **E) `=B5*$C$1`** — A ABSOLUTO; B, C, D TROCA.
2. `=10+20/5*2^2` → **A) 26**; B) 24, C) 11, D) 144, E) 74 — todos NÚMERO (contas em Python).
3. Contar PAS ≥ 140 em E2:E31 → **C) `=CONT.SE(E2:E31;">=140")`**; A SOMASE, B CONT.NÚM com critério, D ordem invertida, E sem aspas — TROCA.
4. `=PROCV(A2;Itens!A2:C200;3;FALSO)` → **B) procura na 1ª coluna; sem igual exato, #N/D**; A TROCA, C TROCA, D ABSOLUTO, E NÚMERO.
5. Tabela dinâmica com dados novos → **D) Atualizar/Atualizar Tudo**; A ABSOLUTO, B/C/E TROCA.
6. Filtro "Vencido" → **C) demais linhas ocultas temporariamente**; A/B/D/E TROCA.
7. Sem Marcação → **E) alterações continuam; só aceitar/rejeitar remove**; A/B/D TROCA, C ABSOLUTO.
8. Mala direta → **A) fonte de dados; colunas = campos de mesclagem**; B ABSOLUTO, C NÚMERO, D/E TROCA.

| Q | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Gab. | E | A | C | B | D | C | E | A |

(Texto integral das questões e comentários: ver o doc.)

## 32.5 Ficha MEMOREX

Cifrão trava o que vem depois; PROCV sem FALSO é aproximado; filtro oculta; dinâmica não se atualiza; Sem Marcação não aceita.

Mnemônicos: "NIS + BO" (N negrito, I itálico, S sublinhado; B salvar, O novo) · precedência "Ref, Neg, Por, Pot, MuDi, SoSu, E, Compara".

## Fontes conferidas em 08/12/2026

- https://support.microsoft.com/pt-BR/Accessibility/word/keyboard-shortcuts-in-word
- https://support.microsoft.com/pt-BR/Word/prepare-your-excel-data-source-for-a-word-mail-merge
- https://support.microsoft.com/pt-br/Accessibility/word/use-a-screen-reader-to-track-and-review-changes-in-a-document-in-word
- https://support.microsoft.com/pt-br/word/training/check-grammar-spelling-and-more-in-word
- https://tecnoblog.net/responde/como-fazer-mala-direta-no-word/
- https://support.microsoft.com/pt-br/Excel/switch-between-relative-absolute-and-mixed-references
- https://support.microsoft.com/en-us/excel/calculation-operators-and-precedence-in-excel
- https://support.microsoft.com/pt-PT/Excel/using-calculation-operators-in-excel-formulas
- https://support.microsoft.com/pt-br/Excel/create-a-simple-formula-in-excel
- https://support.microsoft.com/pt-br/Excel/functions/if-function
- https://support.microsoft.com/pt-br/Excel/get-started/use-the-countif-function-in-microsoft-excel
- https://support.microsoft.com/pt-br/Excel/functions/vlookup-function
- https://support.microsoft.com/pt-br/Excel/functions/count-function
- https://support.microsoft.com/pt-br/Excel/functions/iferror-function
- https://support.microsoft.com/pt-BR/Excel/how-to-correct-a-div-0-error
- https://support.microsoft.com/pt-br/Excel/get-started/filter-data-in-a-range-or-table-in-excel
- https://support.microsoft.com/pt-br/Excel/get-started/create-a-pivottable-to-analyze-worksheet-data
- https://support.microsoft.com/pt-BR/Accessibility/excel/keyboard-shortcuts-in-excel

Não conferido: ciclo de F4; `=-2^2` sem exemplo oficial; #REF!/#NOME?/#VALOR!; MÉDIA/MÁXIMO/MÍNIMO; Tab em tabela do Word; rótulos atuais da guia Correspondências; área Filtros; Ctrl+Shift+L e Ctrl+R no Excel; atalhos Word de selecionar tudo, direita, Localizar, Substituir; cores do Editor.
