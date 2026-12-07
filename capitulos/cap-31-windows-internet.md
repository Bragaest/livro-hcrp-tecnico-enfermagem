# Capítulo 31 · Informática — Windows e Internet

07/12/2026 · Rafael Braga Esteves (coautor) · Editor didático

## 31.0 Cabeçalho do tópico

**Edital HCRP 38/2026, Bloco IV — Noções de Informática (5 questões):** item 1 "Windows: pastas, arquivos, atalhos, área de trabalho e configurações básicas" e item 4 "Internet: navegação, links, URL, busca, impressão de páginas, uso seguro e privacidade".

| Campo | Conteúdo |
| --- | --- |
| Selo de recorrência | **MÉDIA (40–74%)** — estimativa editorial, não estatística. São 2 dos 6 itens do bloco; projeção de 1 a 2 das 5 questões de Informática. |
| Itens projetados | atalhos de teclado do Windows e do navegador; mover × copiar × atalho; Lixeira; extensões e nomes proibidos; partes de uma URL e HTTPS; operadores de busca; navegação anônima (o que ela NÃO protege); impressão de páginas. |
| Anexo II (atribuições do técnico) | item 28 "utilizar adequadamente os equipamentos de informática, sistemas informatizados, prontuário eletrônico"; itens 13, 15, 16 e 31 (registro em PEP). |
| Ganho tático | Informática não tem nota mínima por bloco, mas cada acerto vale os mesmos 2 pontos de uma questão de PCR. Atalho e URL são os pontos mais baratos da prova. |

**Regra deste capítulo:** atalhos e comportamentos foram conferidos nas páginas oficiais da Microsoft, do Google e da Mozilla. A prova pode citar Windows 10 ou 11; onde há diferença, o texto avisa.

## 31.1 Windows: área de trabalho, arquivos, pastas, atalhos e configurações

**Ponto central:** no Windows, quase toda questão de prova cai em três perguntas — qual atalho faz o quê, para onde vai o arquivo apagado e que nome um arquivo pode ter. Situação de plantão: o técnico precisa travar a estação do PEP ao sair do posto (Win+L) e não pode "apagar e pronto" um arquivo de rede, porque ele não passa pela Lixeira.

### Versão vigente

- O **Windows 10 chegou ao fim do suporte em 14/10/2025**: sem atualizações de segurança, de recursos ou assistência técnica. O computador continua funcionando. O programa ESU para usuário doméstico protege até **12/10/2027**.
- A página oficial de atalhos da Microsoft vale para **Windows 11 e Windows 10**. A banca pode usar qualquer um dos dois; os atalhos clássicos são iguais.

### Área de trabalho e elementos

| Elemento | Função |
| --- | --- |
| Área de trabalho | tela inicial com ícones e atalhos; Win+D mostra ou oculta |
| Barra de tarefas | botão Iniciar, pesquisa, apps fixados e abertos, área de notificação e relógio |
| Menu Iniciar | abre com a tecla Windows sozinha |
| Explorador de Arquivos | gerencia pastas e arquivos; abre com Win+E |
| Lixeira | guarda itens excluídos do disco local até serem restaurados ou apagados de vez |
| Configurações | substitui boa parte do antigo Painel de Controle; abre com Win+I |
| Gerenciador de Tarefas | encerra programa travado e mostra desempenho; Ctrl+Shift+Esc |

### Arquivo, pasta, extensão e atalho

- **Arquivo** = unidade de dados com nome e, em geral, **extensão** depois do último ponto (.docx, .xlsx, .pdf, .jpg, .exe). A extensão indica o programa que abre o arquivo.
- **Pasta** = contêiner que organiza arquivos e outras pastas (subpastas). O caminho mostra a hierarquia: `C:\Usuarios\Ana\Documentos\escala.xlsx`.
- **Atalho** = ícone com seta que **aponta** para o original. Apagar o atalho não apaga o arquivo; apagar ou mover o original deixa o atalho "quebrado".
- Caracteres **proibidos** em nome de arquivo ou pasta: `< > : " / \ | ? *`. Nomes reservados: CON, PRN, AUX, NUL, COM1–COM9, LPT1–LPT9 (também com extensão: NUL.txt equivale a NUL).
- O nome **não deve terminar em espaço ou ponto**. Hífen, sublinhado, espaço no meio, acento e parênteses são permitidos.
- O Windows **não diferencia maiúsculas de minúsculas** por padrão: RELATORIO.docx e relatorio.docx são o mesmo nome na mesma pasta.

### Excluir, Lixeira e exclusão permanente

1. **Delete** (ou Ctrl+D) no Explorador: o item do disco rígido vai para a **Lixeira** e pode ser restaurado.
2. **Shift+Delete**: exclusão **permanente**, sem passar pela Lixeira.
3. Arquivo em **local de rede, CD ou disco removível**: segundo a Microsoft, ao ser excluído, "será destruído" — não vai para a Lixeira do computador.
4. Esvaziar a Lixeira apaga de vez o que estava nela.

### Mover, copiar e criar atalho com o mouse

| Ação ao arrastar | Resultado |
| --- | --- |
| Ctrl + arrastar | **copia** |
| Shift + arrastar | **move** |
| Alt + arrastar | cria **atalho** |
| Arrastar sem tecla, mesma unidade | move (comportamento clássico) |
| Arrastar sem tecla, outra unidade (ex.: pen drive) | copia (comportamento clássico) |

Pelo teclado: Ctrl+C copia, Ctrl+X recorta, Ctrl+V cola. Recortar + colar = mover.

### Atalhos de teclado essenciais (Windows)

| Atalho | Ação |
| --- | --- |
| Tecla Windows | abre ou fecha o menu Iniciar |
| Win+D | mostra e oculta a área de trabalho |
| Win+M | minimiza todas as janelas |
| Win+E | abre o Explorador de Arquivos |
| Win+L | **bloqueia** o computador |
| Win+I | abre Configurações |
| Win+R | caixa Executar |
| Win+S | pesquisa |
| Win+V | histórico da área de transferência (vem desativado; precisa ligar) |
| Win+Tab | Visão de Tarefas |
| Win+Shift+S | captura de uma região da tela para a área de transferência |
| Win+PrtScn | captura a tela inteira e salva em Imagens > Capturas de tela |
| Win+. (ponto) | painel de emojis |
| Win+setas | ajusta a janela a um lado da tela; Win+seta para baixo minimiza |
| Alt+Tab | alterna entre janelas abertas |
| Alt+F4 | fecha a janela ativa; sem janela aberta, oferece desligar |
| Ctrl+Shift+Esc | abre o Gerenciador de Tarefas direto |
| Ctrl+Alt+Del | tela de segurança: bloquear, trocar usuário, sair, alterar senha, Gerenciador de Tarefas |
| Ctrl+A | seleciona todos os itens |
| Ctrl+Z / Ctrl+Y | desfaz / refaz |
| F2 | renomeia o item selecionado |
| F5 | atualiza a janela ativa |
| Ctrl+Shift+N (Explorador) | cria nova pasta |
| Alt+Enter | propriedades do item |
| Alt+P | painel de visualização |
| Alt+seta para cima | sobe um nível de pasta |
| Shift+F10 | menu de contexto (equivale ao botão direito) |
| PrtScn | no Windows 11 atual, seleciona uma região para captura (pode ser alterado em Configurações) |

### Configurações básicas (Win+I)

- **Sistema:** tela, som, notificações, armazenamento, área de transferência.
- **Personalização:** plano de fundo, cores, tela de bloqueio, barra de tarefas.
- **Contas:** opções de entrada (senha, PIN, Windows Hello).
- **Windows Update:** atualizações de segurança (no Windows 10, só com ESU após 14/10/2025).
- **Privacidade e segurança:** permissões de câmera, microfone, localização; Segurança do Windows (antivírus Microsoft Defender).
- **Acessibilidade:** lupa, narrador, alto contraste, tamanho do texto.

## 31.2 Internet: navegação, URL, links, busca, impressão, segurança e privacidade

**Ponto central:** a banca cobra a anatomia da URL, os atalhos do navegador e o limite da navegação anônima. Situação de plantão: o técnico consulta um protocolo no site do Ministério da Saúde no computador do posto; ele confere o endereço, não salva senha e fecha a sessão ao terminar.

### Conceitos de navegação

| Termo | Definição para prova |
| --- | --- |
| Navegador (browser) | programa que exibe páginas: Chrome, Edge, Firefox, Safari |
| Mecanismo de busca | site que pesquisa páginas: Google, Bing |
| Link (hiperlink) | texto ou imagem que leva a outro endereço |
| Guia (aba) | página aberta dentro da mesma janela |
| Favoritos | endereços salvos para voltar depois (Ctrl+D) |
| Histórico | lista de páginas visitadas (Ctrl+H) |
| Cache | cópia local de partes das páginas para carregar mais rápido |
| Cookie | pequeno dado que o site guarda no navegador (sessão, preferências) |
| Download | baixar arquivo para o computador (Ctrl+J abre a lista) |

### Anatomia da URL

Exemplo: `https://www.exemplo.gov.br:443/protocolos/sepse.html?versao=2&fonte=pdf#dose`

| Parte | No exemplo | O que é |
| --- | --- | --- |
| Esquema (protocolo) | `https` | como o navegador conversa com o servidor; separado por `://` |
| Domínio | `www.exemplo.gov.br` | nome do servidor |
| Porta | `:443` | em geral omitida: padrão **80 no HTTP** e **443 no HTTPS** |
| Caminho | `/protocolos/sepse.html` | localização do recurso no servidor |
| Parâmetros (query) | `?versao=2&fonte=pdf` | pares chave=valor após `?`, separados por `&` |
| Âncora (fragmento) | `#dose` | ponto dentro da página; **não é enviada ao servidor** |

- **HTTPS** = HTTP com criptografia. A conexão protegida impede que terceiros leiam os dados no caminho, mas **não prova que o site é honesto**: site falso também pode ter HTTPS.
- **URL absoluta** traz todas as partes; **relativa** depende da página atual (`../manual.pdf`, `/contato`).
- O domínio se lê da direita para a esquerda: em `www.saude.gov.br.exemplo.com`, quem manda é `exemplo.com`, não o governo. Esse é o golpe clássico de phishing.

### Atalhos do navegador (Chrome, Windows)

| Atalho | Ação |
| --- | --- |
| Ctrl+T | nova guia |
| Ctrl+Shift+T | reabre guias fechadas, na ordem em que foram fechadas |
| Ctrl+N | nova janela |
| Ctrl+Shift+N | nova janela anônima |
| Ctrl+W / Ctrl+F4 | fecha a guia atual |
| Ctrl+Shift+W / Alt+F4 | fecha a janela atual |
| Ctrl+Tab / Ctrl+Shift+Tab | próxima guia / guia anterior |
| Ctrl+1 a Ctrl+8 / Ctrl+9 | vai para a guia de número N / para a última guia |
| Alt+seta esquerda / direita | volta / avança no histórico da guia |
| Alt+Home | página inicial |
| F5 ou Ctrl+R | atualiza a página |
| Shift+F5 ou Ctrl+Shift+R | atualiza ignorando o cache |
| Esc | interrompe o carregamento |
| Ctrl+L, Alt+D ou F6 | vai para a barra de endereço |
| Ctrl+F ou F3 | localizar na página |
| Ctrl+P | imprimir |
| Ctrl+S | salvar a página |
| Ctrl+D | adicionar aos favoritos |
| Ctrl+Shift+B | mostra ou oculta a barra de favoritos |
| Ctrl+H | histórico |
| Ctrl+J | downloads |
| Ctrl+Shift+Delete | limpar dados de navegação |
| Ctrl+U | código-fonte da página |
| F11 | tela cheia |
| Ctrl + / Ctrl − / Ctrl+0 | aumenta / diminui / volta o zoom ao padrão |
| F12 ou Ctrl+Shift+J | ferramentas do desenvolvedor |
| Ctrl+clique no link | abre em nova guia, em segundo plano |
| Shift+clique no link | abre em nova janela |
| Ctrl+Shift+clique no link | abre em nova guia e vai até ela |

### Busca: operadores documentados pelo Google

| Operador | Uso | Exemplo |
| --- | --- | --- |
| `" "` (aspas) | frase exata | `"lesão por pressão"` |
| `-` (hífen) | exclui termo | `sepse -neonatal` |
| `site:` | resultados de um site ou domínio | `vacina site:gov.br` |
| `filetype:` | tipo de arquivo | `protocolo quedas filetype:pdf` |
| `before:` / `after:` | documentos atualizados antes/depois de uma data | `nota técnica after:2025` |

Regra do Google: **não coloque espaço entre o operador e o termo** (`site:gov.br`, não `site: gov.br`). A página oficial chama a lista de "alguns dos operadores mais conhecidos"; OR, `*` e `intitle:` não aparecem nela.

### Impressão de páginas

- **Ctrl+P** abre as opções de impressão da página atual.
- Na janela de impressão escolhem-se impressora, páginas, cópias, orientação e, em geral, a opção de **salvar como PDF**.
- **Ctrl+S** salva a página; não imprime. Para imprimir só parte, selecione o trecho e escolha imprimir a seleção, se o navegador oferecer.

### Uso seguro e privacidade

**Navegação anônima (Chrome: Ctrl+Shift+N):**

| Não fica no dispositivo ao fechar | Continua existindo |
| --- | --- |
| registro dos sites visitados | **favoritos** criados |
| cookies e dados de site (apagados ao fim da sessão) | **arquivos baixados** |
| | a atividade continua visível para **os sites**, o **empregador ou escola** que gerencia a rede e o **provedor de internet** |

O Google afirma que o modo anônimo "não torna você invisível". No hospital, a rede institucional continua vendo o tráfego.

**Boas práticas no posto de enfermagem:**

1. Conferir o domínio antes de digitar senha; desconfiar de link recebido por e-mail ou mensagem.
2. Não salvar senha do PEP ou do e-mail institucional em computador compartilhado.
3. Sair da conta (logout) e bloquear a estação (Win+L) ao deixar o posto.
4. Baixar arquivos só de fontes oficiais; não executar `.exe` recebido de terceiros.
5. Manter navegador e sistema atualizados; usar Ctrl+Shift+Delete para limpar dados quando a política local pedir.
6. Dado de paciente só em sistema institucional: a LGPD trata dado de saúde como **sensível** (Cap. 30).

## 31.3 CUIDADO / PEGADINHA DE BANCA

Em Informática a banca troca **teclas**, **contexto** (Windows × navegador) e **absolutos** ("sempre", "nunca", "invisível"). Leia a tecla modificadora antes do verbo.

| # | Rótulo | A banca escreve | O correto é |
| --- | --- | --- | --- |
| 1 | TROCA | "Shift+Delete envia o arquivo para a Lixeira." | Shift+Delete **exclui permanentemente**; Delete (ou Ctrl+D) envia para a Lixeira. |
| 2 | ABSOLUTO | "Todo arquivo excluído pode ser recuperado na Lixeira." | Arquivo em **local de rede, CD ou disco** é destruído, não vai para a Lixeira. |
| 3 | TROCA | "Win+D bloqueia o computador." | Win+D mostra/oculta a área de trabalho; **Win+L bloqueia**. |
| 4 | TROCA | "Ctrl+Alt+Del abre direto o Gerenciador de Tarefas." | Ctrl+Alt+Del abre a **tela de segurança**; **Ctrl+Shift+Esc** abre o Gerenciador direto. |
| 5 | TROCA | "Alt+arrastar copia o arquivo." | **Ctrl** copia, **Shift** move, **Alt** cria atalho. |
| 6 | ABSOLUTO | "Excluir o atalho apaga o arquivo original." | O atalho só aponta; apagá-lo **não** afeta o original. |
| 7 | NÚMERO | "O nome 'Escala:Dezembro.xlsx' é válido." | Dois-pontos é proibido. Proibidos: < > : " / \ ? * e a barra vertical. |
| 8 | ABSOLUTO | "O Windows trata ESCALA.docx e escala.docx como arquivos diferentes." | Por padrão **não diferencia** maiúsculas de minúsculas. |
| 9 | REVOGADA | "O Windows 10 segue recebendo atualizações de segurança normais." | Suporte terminou em **14/10/2025**; só com ESU (doméstico até 12/10/2027). |
| 10 | TROCA | "Ctrl+D, no navegador, exclui a página." | No navegador, Ctrl+D **adiciona aos favoritos**; no Explorador, Ctrl+D manda para a Lixeira. Contexto muda tudo. |
| 11 | TROCA | "Ctrl+Shift+T abre uma nova guia." | Ctrl+T abre nova guia; **Ctrl+Shift+T reabre a guia fechada**. |
| 12 | TROCA | "Ctrl+J mostra o histórico." | Ctrl+**H** = histórico; Ctrl+**J** = downloads. |
| 13 | ABSOLUTO | "Na navegação anônima, o empregador e o provedor não veem a atividade." | Sites, empregador/escola e provedor **continuam vendo**; o modo "não torna você invisível". |
| 14 | ABSOLUTO | "Arquivos baixados na janela anônima são apagados ao fechá-la." | **Downloads e favoritos permanecem**. |
| 15 | ABSOLUTO | "Site com HTTPS é sempre confiável." | HTTPS só **criptografa** a conexão; golpista também usa. Confira o domínio. |
| 16 | NÚMERO | "A porta padrão do HTTPS é 80." | **80 = HTTP; 443 = HTTPS**. |
| 17 | TROCA | "Em `https://www.saude.gov.br.login-seguro.com`, o domínio é saude.gov.br." | O domínio registrado é **login-seguro.com** (leitura da direita para a esquerda). |
| 18 | TROCA | "A parte após `#` é enviada ao servidor como parâmetro." | `#` = âncora (fragmento), **não vai ao servidor**; parâmetros vêm após `?`. |
| 19 | TROCA | "Para excluir uma palavra da busca no Google, use o sinal +." | Exclusão = **hífen (-)**; frase exata = aspas. |
| 20 | TROCA | "Ctrl+S imprime a página." | Ctrl+**P** imprime; Ctrl+S salva. |

## 31.4 Módulo de Fixação (8 questões)

**Questão 1.** No fim do plantão noturno, o técnico de enfermagem precisa deixar o posto por alguns minutos com o prontuário eletrônico aberto na estação de trabalho. Para impedir o acesso de terceiros com **um único atalho**, sem fechar os programas, ele deve pressionar:

A) Win+D
B) Win+L
C) Ctrl+Alt+Del
D) Alt+F4
E) Win+M

**Gabarito: B.** Win+L bloqueia o computador e mantém os programas abertos sob a sessão do usuário.
- A — TROCA: Win+D só mostra/oculta a área de trabalho; o PEP continua acessível.
- C — TROCA: Ctrl+Alt+Del abre a tela de segurança; bloquear exige um segundo clique.
- D — TROCA: Alt+F4 fecha a janela ativa; não bloqueia a sessão.
- E — TROCA: Win+M minimiza janelas; qualquer pessoa pode restaurá-las.

**Questão 2.** Uma enfermeira pede ao técnico que apague um rascunho de escala salvo numa **pasta compartilhada da rede** do hospital. Ele seleciona o arquivo no Explorador de Arquivos e pressiona Delete. Segundo a documentação da Microsoft, o arquivo:

A) vai para a Lixeira do computador do técnico e pode ser restaurado por 30 dias.
B) vai para a Lixeira apenas se tiver extensão .xlsx.
C) só seria destruído se ele tivesse usado Ctrl+Z.
D) fica oculto na pasta de rede até o administrador restaurá-lo.
E) é destruído, sem passar pela Lixeira do computador.

**Gabarito: E.** A Microsoft informa que, se o local for "disco, CD ou local de rede", o arquivo excluído "será destruído"; só o disco rígido local manda para a Lixeira.
- A — ABSOLUTO/NÚMERO: arquivo de rede não vai para a Lixeira local, e "30 dias" é invenção.
- B — TROCA: a extensão não decide o destino; o local de armazenamento decide.
- C — TROCA: Ctrl+Z desfaz ação; não é comando de exclusão.
- D — ABSOLUTO: não há regra de "ocultar até restaurar" na documentação.

**Questão 3.** No Explorador de Arquivos, o técnico arrasta o arquivo "POP_quedas.pdf" da pasta Protocolos para a área de trabalho **segurando a tecla Alt**. O resultado é:

A) a criação de um atalho na área de trabalho que aponta para o arquivo original.
B) a movimentação do arquivo para a área de trabalho.
C) a cópia do arquivo para a área de trabalho.
D) a movimentação do arquivo e a criação de um atalho na pasta de origem.
E) a exclusão permanente do arquivo da pasta Protocolos.

**Gabarito: A.** Alt + arrastar cria atalho; o original fica onde estava.
- B — TROCA: mover com o mouse é Shift + arrastar.
- C — TROCA: copiar com o mouse é Ctrl + arrastar.
- D — TROCA: nenhuma tecla move e cria atalho ao mesmo tempo.
- E — TROCA: exclusão permanente é Shift+Delete, não arrasto.

**Questão 4.** Ao salvar a passagem de plantão, qual nome de arquivo o Windows **aceita**?

A) Escala:dezembro.xlsx
B) Plantao?noturno.docx
C) Passagem_plantao-UTI (07-12).docx
D) Relatorio*final.pdf
E) Balanco/hidrico.xlsx

**Gabarito: C.** Sublinhado, hífen, espaço e parênteses são permitidos.
- A — NÚMERO: dois-pontos (:) está entre os caracteres reservados.
- B — NÚMERO: ponto de interrogação (?) é reservado.
- D — NÚMERO: asterisco (*) é reservado.
- E — NÚMERO: barra (/) é reservada e indicaria caminho.

**Questão 5.** Considere o endereço `https://www.hospital-exemplo.sp.gov.br:443/protocolos/quedas.pdf?v=3#tabela`. Assinale a afirmativa correta.

A) "www" é o protocolo de comunicação usado pelo navegador.
B) ":443" é a porta padrão do HTTP e poderia ser trocada por ":80" sem efeito.
C) "?v=3" é o caminho do arquivo no servidor.
D) "#tabela" é a âncora (fragmento), que aponta um ponto da página e não é enviada ao servidor.
E) "protocolos" é o domínio do site.

**Gabarito: D.** O MDN define o fragmento (âncora) como parte que nunca é enviada ao servidor.
- A — TROCA: o esquema/protocolo é "https"; "www" faz parte do domínio.
- B — NÚMERO: 443 é a porta padrão do HTTPS; a do HTTP é 80.
- C — TROCA: "?v=3" são parâmetros; o caminho é "/protocolos/quedas.pdf".
- E — TROCA: o domínio é "www.hospital-exemplo.sp.gov.br"; "protocolos" é parte do caminho.

**Questão 6.** Um e-mail pede que o técnico "atualize a senha do prontuário" pelo link `https://pep.hospital.sp.gov.br.atualiza-senha.net/login`. Assinale a análise correta.

A) O domínio registrado é "atualiza-senha.net"; o endereço não pertence ao hospital, e o link não deve ser usado.
B) O endereço é seguro porque começa com "https".
C) O endereço pertence ao governo de SP porque contém "sp.gov.br".
D) Basta abrir o link em janela anônima para eliminar o risco.
E) O link é confiável porque "pep" indica o prontuário eletrônico do paciente.

**Gabarito: A.** O domínio se lê da direita para a esquerda; tudo antes de "atualiza-senha.net" é subdomínio escolhido pelo dono desse domínio.
- B — ABSOLUTO: HTTPS só criptografa a conexão; site falso também usa.
- C — TROCA: "sp.gov.br" aparece como subdomínio, não como domínio final.
- D — ABSOLUTO: o modo anônimo não protege contra phishing; a senha digitada vai ao golpista do mesmo jeito.
- E — TROCA: o rótulo "pep" é texto livre do criador do endereço.

**Questão 7.** Sobre o modo de navegação anônima do Google Chrome, segundo a ajuda oficial, é correto afirmar:

A) o empregador que gerencia a rede deixa de ver os sites acessados.
B) os favoritos criados na janela anônima são apagados ao fechá-la.
C) o provedor de internet não consegue observar a atividade.
D) o modo anônimo torna o usuário invisível para os sites visitados.
E) os arquivos baixados permanecem no dispositivo depois que a sessão anônima termina.

**Gabarito: E.** O Chrome "retém os favoritos salvos e os arquivos baixados" ao sair do modo anônimo.
- A — ABSOLUTO: organizações que gerenciam a rede (escola, empregador) podem observar a atividade.
- B — TROCA: favoritos são retidos, como os downloads.
- C — ABSOLUTO: o provedor também pode observar.
- D — ABSOLUTO: o Google afirma que o modo "não torna você invisível".

**Questão 8.** O técnico fechou por engano a guia do Chrome em que consultava a bula de um medicamento. Qual atalho reabre essa guia?

A) Ctrl+T
B) Ctrl+H
C) Ctrl+J
D) Ctrl+Shift+T
E) Ctrl+D

**Gabarito: D.** Ctrl+Shift+T reabre guias fechadas, na ordem em que foram fechadas.
- A — TROCA: Ctrl+T abre uma guia nova, vazia.
- B — TROCA: Ctrl+H abre o histórico; ajuda a achar a página, mas não reabre a guia.
- C — TROCA: Ctrl+J abre os downloads.
- E — TROCA: Ctrl+D adiciona a página aos favoritos.

### Gabarito-resumo

| Questão | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Gabarito | B | E | A | C | D | A | E | D |
| Tema | Win+L | exclusão em rede | Alt+arrastar | nome de arquivo | URL | phishing | anônima | Ctrl+Shift+T |

## 31.5 Ficha MEMOREX — Windows e Internet

**Regra de ouro:** primeiro o contexto (Windows ou navegador), depois a tecla modificadora, por fim o verbo.

| Bloco | Guarde assim |
| --- | --- |
| Win + letra | **D** desktop · **E** Explorador · **L** Lock (bloquear) · **I** Configurações · **M** minimizar · **R** Executar · **V** histórico da área de transferência · **Tab** Visão de Tarefas |
| Ctrl+Shift+Esc × Ctrl+Alt+Del | Esc = Gerenciador **direto**; Del = tela de segurança |
| Excluir | Delete/Ctrl+D → Lixeira · **Shift+Delete → permanente** · rede/CD/disco → destruído |
| Arrastar | **C**trl = **C**opia · **S**hift = de**S**loca (move) · **A**lt = **A**talho |
| Nome de arquivo | proibidos < > : " / \ ? * e barra vertical · não termina em espaço/ponto · CON, PRN, AUX, NUL reservados · maiúscula = minúscula |
| Windows 10 | sem suporte desde 14/10/2025 · ESU doméstico até 12/10/2027 |
| URL | esquema :// domínio :porta /caminho ?parâmetros #âncora · 80 HTTP · 443 HTTPS · # não vai ao servidor |
| Domínio | ler da direita para a esquerda · "gov.br" no meio não prova nada |
| Navegador | T nova guia · **Shift+T reabre** · N janela · Shift+N anônima · W fecha guia · H histórico · J downloads · D favorito · P imprime · S salva · F localiza · L barra de endereço |
| Atualizar | F5/Ctrl+R · **Shift+F5/Ctrl+Shift+R ignora o cache** |
| Busca Google | "aspas" exata · -hífen exclui · site: · filetype: · before:/after: · sem espaço após os dois-pontos |
| Anônima | apaga histórico e cookies ao fechar · **mantém downloads e favoritos** · sites, empregador e provedor veem · "não torna invisível" |
| HTTPS | criptografa a conexão · não prova que o site é honesto |
| Plantão | Win+L ao sair · logout · não salvar senha · dado de paciente só no sistema institucional (LGPD) |

**Mnemônico do navegador:** "**H**oje **J**á **D**ei **P**lantão" = **H**istórico, downloads (**J**), favorito (**D**), im**P**rimir.

### Fontes conferidas em 07/12/2026

- [Microsoft — Atalhos de teclado no Windows (pt-BR)](https://support.microsoft.com/pt-br/windows/atalhos-do-teclado-no-windows-dcc61a57-8ff0-cffe-9796-cb9706c75eec)
- [Microsoft — Keyboard shortcuts in Windows (en-US)](https://support.microsoft.com/en-us/windows/keyboard-shortcuts-in-windows-dcc61a57-8ff0-cffe-9796-cb9706c75eec)
- [Microsoft — Excluir um arquivo](https://support.microsoft.com/pt-br/office/excluir-um-arquivo-abaa4886-6a79-4d81-842d-46652e08c72a)
- [Microsoft Learn — Naming Files, Paths, and Namespaces](https://learn.microsoft.com/en-us/windows/win32/fileio/naming-a-file)
- [Microsoft — O suporte ao Windows 10 terminou em 14 de outubro de 2025](https://support.microsoft.com/pt-br/windows/deployment/updates-lifecycle/windows-10-support-has-ended-on-october-14-2025)
- [Google — Atalhos de teclado do Chrome](https://support.google.com/chrome/answer/157179?hl=pt-BR&co=GENIE.Platform%3DDesktop)
- [Google — Navegação anônima no Chrome](https://support.google.com/chrome/answer/95464?hl=pt-BR&co=GENIE.Platform%3DDesktop)
- [Google — Como o modo anônimo mantém sua navegação privada](https://support.google.com/chrome/answer/9845881?hl=pt-BR)
- [Google — Refinar pesquisas do Google](https://support.google.com/websearch/answer/2466433?hl=pt)
- [MDN — What is a URL?](https://developer.mozilla.org/en-US/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_URL)

Não conferido em fonte primária: atalhos da tabela da tecla Windows e do Explorador (Win+R, Win+S, Win+V, Win+Tab, Win+Shift+S, Win+PrtScn, Win+., F2, Shift+Delete, Ctrl+D, Ctrl+Shift+N, Alt+Enter, Alt+P, Alt+seta acima, Shift+F10) e o arrasto com Ctrl/Shift/Alt — vistos só no resumo da página oficial da Microsoft, coerente em três versões; arrasto sem tecla (mesma unidade move, outra unidade copia), categorias do app Configurações e opção "salvar como PDF" — conhecimento clássico.
