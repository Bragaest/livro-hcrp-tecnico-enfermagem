# Capítulo 33 · Correio Eletrônico, Segurança da Informação e Computação em Nuvem

## Cabeçalho do tópico

**Edital HCRP 38/2026 — IV Noções de Informática, itens 3, 5 e 6:**
- **3. Correio Eletrônico:** envio e recebimento de e-mails; anexos; cópia oculta; boas práticas e segurança.
- **5. Segurança da Informação:** senhas fortes, autenticação de dois fatores, malware, boas práticas de uso seguro de sistemas.
- **6. Computação em Nuvem e Colaboração Online:** Google Drive, OneDrive; edição colaborativa; compartilhamento de arquivos; ferramentas como Teams e Meet.

| Selo | Itens projetados | Por quê |
| --- | --- | --- |
| **ALTA** (estimativa editorial, não estatística) | 1–2 das 5 questões de Informática | 3 dos 6 itens do bloco IV; tema transversal com LGPD (Cap. 30) e Internet (Cap. 31) |

**Atribuições do Anexo II que ancoram o capítulo:**
- **28** — utilizar adequadamente equipamentos de informática, sistemas informatizados, prontuário eletrônico e demais tecnologias.
- **45** — preservar sigilo, privacidade e confidencialidade, usando dados e sistemas institucionais só para fins profissionais.
- **46** — observar a LGPD (Lei 13.709/2018) no âmbito de sua atuação.

**Cenário-âncora:** o técnico recebe no e-mail institucional uma mensagem "do TI" pedindo login e senha do PEP; precisa enviar a escala a 30 colegas sem expor os endereços; precisa compartilhar uma planilha com a chefia no OneDrive sem abrir para "qualquer pessoa com o link".

## 33.1 Correio eletrônico

**Regra-mãe:** quem está em **Cco** recebe a mensagem, mas **ninguém mais vê o endereço dele**. Para disparos a muitos colegas, Cco protege a privacidade e evita "responder a todos" em cascata.

### Anatomia da mensagem

| Campo | Função | Quem vê o endereço |
| --- | --- | --- |
| **De** | Remetente | Todos |
| **Para** | Destinatário principal (deve agir) | Todos |
| **Cc** (com cópia) | Destinatário para ciência | Todos |
| **Cco** (com cópia oculta; *Bcc*) | Recebe sem aparecer | Só o remetente. A Microsoft: "Outras pessoas que recebem a mensagem não veem o endereço de quem está na linha Cco." |
| **Assunto** | Resumo da mensagem | Todos |
| **Anexo** | Arquivo enviado junto (clipe) | Todos os destinatários recebem |

- Endereço: `usuario@dominio` — o **@** separa a caixa postal do domínio (ex. fictício: `fulano@instituicao.sp.gov.br`).
- Os nomes em Cco **contam** no limite de destinatários do provedor (Microsoft).
- No novo Outlook, o campo Cco aparece em **Opções > Mostrar campos > Mostrar Cco**.

### Responder × encaminhar

| Ação | Vai para | Anexo original |
| --- | --- | --- |
| **Responder** | Só o remetente | Não vai (convenção dos clientes de e-mail) |
| **Responder a todos** | Remetente + Para + Cc (nunca os Cco, que ninguém vê) | Não vai |
| **Encaminhar** | Novo destinatário escolhido | Vai junto |

### Protocolos

| Protocolo | Papel | Onde ficam as mensagens | Porta (Outlook.com) |
| --- | --- | --- | --- |
| **SMTP** | **Envio** | — | 587, STARTTLS |
| **POP3** | Recebimento por **download** | Baixadas e, em regra, **apagadas do servidor**; ficam no computador | 995, SSL/TLS |
| **IMAP** | Recebimento **sincronizado** | **No servidor**; leitura, pastas e exclusões sincronizam entre dispositivos | 993, SSL/TLS |

- Microsoft: no POP, depois de transferidas, as mensagens "são eliminados do serviço de e-mail" e só podem ser acedidas "através do mesmo computador"; o IMAP é "o método recomendado" para vários dispositivos.
- **Webmail** (navegador: Outlook na Web, Gmail) não exige configurar protocolo; **cliente de e-mail** (Outlook instalado, Thunderbird) usa IMAP/POP + SMTP.

### Boas práticas no hospital

- Dado de paciente por e-mail só por canal **institucional** e para quem precisa (Anexo II, 45; LGPD, Cap. 30).
- Desconfie de anexo inesperado (.exe, .zip, macro de Office) e de link que pede senha.
- Conferir o **domínio real** do remetente, não só o nome exibido.
- Nenhum TI legítimo pede sua senha por e-mail.

## 33.2 Segurança da informação

**Regra-mãe:** proteger a informação = garantir **confidencialidade, integridade, disponibilidade e autenticidade**. A maior parte dos ataques entra pelo **usuário** (engenharia social), não pela máquina.

### Propriedades (pilares)

| Propriedade | Pergunta-chave | Ameaça típica no hospital |
| --- | --- | --- |
| **Confidencialidade** | Só quem pode, vê? | Senha emprestada; tela do PEP aberta |
| **Integridade** | A informação não foi alterada indevidamente? | Prescrição modificada; dado editado sem rastro |
| **Disponibilidade** | Está acessível quando preciso? | Ransomware derruba o PEP |
| **Autenticidade** | Veio mesmo de quem diz? | E-mail falso "da diretoria" |
| **Não repúdio** (irretratabilidade) | O autor pode negar que fez? | Registro com login próprio impede negar a ação |

- GSI/PR (Portaria 93/2021, glossário): confidencialidade = a informação não fica disponível nem é revelada a pessoa não autorizada; autenticidade = a informação foi produzida, expedida, modificada ou destruída por quem se diz.

### Códigos maliciosos (malware) — CERT.br

| Tipo | Assinatura para a prova |
| --- | --- |
| **Vírus** | Insere cópias de si em **outros programas/arquivos**; precisa que o hospedeiro **seja executado** |
| **Worm** | Propaga-se **sozinho pela rede**, explorando vulnerabilidades; **não** infecta arquivos |
| **Bot / botnet** | Controlado **remotamente**; vários "zumbis" formam a botnet |
| **Cavalo de troia** | Faz o que promete **e**, escondido, funções maliciosas |
| **Spyware** | Monitora e envia dados a terceiros: **keylogger** (teclas), **screenlogger** (tela e cursor), **adware** (propaganda) |
| **Backdoor** | Garante o **retorno** do invasor |
| **Rootkit** | **Esconde** e mantém a presença do invasor/malware (não serve para obter o acesso, e sim para mantê-lo) |
| **Ransomware** | Torna os dados **inacessíveis** (em geral por criptografia) e exige **resgate** |

### Golpes (CERT.br)

- **Phishing:** fraude que tenta obter dados pessoais e financeiros combinando meios técnicos e **engenharia social** (a "isca").
- **Pharming:** phishing que **redireciona** a navegação para site falso por alteração do **DNS** — o endereço digitado parece certo.
- **Boato (hoax):** mensagem alarmante ou falsa que cita uma instituição como autora; não repassar.
- **Engenharia social:** persuadir a vítima a entregar a informação "voluntariamente" (ligação do "suporte", urgência, autoridade).

### Senhas fortes (CERT.br)

- Quanto **mais longa**, mais difícil de descobrir; misturar tipos de caracteres.
- Evitar dados pessoais, sequências de teclado (`1qaz2wsx`) e palavras de dicionário.
- **Frase longa** fácil de lembrar (CERT.br: "Escolha uma frase longa").
- **Não reutilizar** — "jamais" em e-mail e banco.
- Usar **gerenciador de senhas** (cofre com chave mestra).
- Trocar **imediatamente** ao suspeitar de vazamento.
- Senha é pessoal: emprestar login do PEP quebra confidencialidade, autenticidade e não repúdio.

### Autenticação de dois fatores (2FA) / multifator (MFA)

GSI/PR: MFA = "dois ou mais fatores de autenticação" para conceder acesso. **Os fatores precisam ser de categorias diferentes:**

| Categoria | Exemplos (GSI) |
| --- | --- |
| Algo que o usuário **conhece** | Senha, frase de segurança, PIN |
| Algo que o usuário **possui** | Certificado digital, token, código por SMS, app autenticador |
| Algo que o usuário **é** | Biometria (digital, face) |

- Senha + PIN = **um fator só** (ambos "conhece") → não é 2FA.
- gov.br: verificação em duas etapas por código gerado no **aplicativo gov.br**; exige conta nível **Prata ou Ouro** (SERPRO, 2025).
- Microsoft anunciou que vai **abandonar o SMS** como método de autenticação e recuperação nas contas pessoais.

### Mecanismos de proteção

| Mecanismo | O que faz (CERT.br) |
| --- | --- |
| **Antimalware / antivírus** | Detecta e anula/remove códigos maliciosos; atualizar assinaturas, de preferência diariamente |
| **Firewall pessoal** | Protege contra **acessos não autorizados vindos da Internet** (não "limpa" vírus) |
| **Backup** | Cópia de segurança; manter **desconectado do sistema** (defesa contra ransomware); não restaurar backup suspeito |
| **Atualizações** | Corrigem vulnerabilidades exploradas por worms |
| **Bloqueio de tela** | Windows + L ao sair do posto (Cap. 31) |

## 33.3 Computação em nuvem e colaboração online

**Regra-mãe (NIST SP 800-145, 2011):** nuvem é acesso **sob demanda, pela rede**, a um conjunto **compartilhado** de recursos configuráveis. Google Drive e OneDrive são **SaaS** de armazenamento e colaboração.

### Modelos de serviço — quem controla o quê

| Modelo | O cliente recebe | O cliente controla | Exemplo de prova |
| --- | --- | --- | --- |
| **SaaS** (software) | Aplicação pronta do provedor | Quase nada (só configurações do usuário) | Gmail, Outlook na Web, Google Drive, OneDrive, Teams, Meet |
| **PaaS** (plataforma) | Ambiente para implantar seus aplicativos | Os aplicativos que implanta | Plataforma de desenvolvimento |
| **IaaS** (infraestrutura) | Processamento, armazenamento, rede | Sistema operacional, armazenamento e aplicativos | Servidor virtual |

### Modelos de implantação (NIST)

| Nuvem | Para quem |
| --- | --- |
| **Privada** | Uso exclusivo de **uma organização** |
| **Comunitária** | Uso exclusivo de uma **comunidade** com interesses comuns |
| **Pública** | Uso aberto pelo **público em geral** |
| **Híbrida** | Composição de **duas ou mais** nuvens distintas, ligadas por tecnologia que permite portar dados e aplicações |

**5 características essenciais (NIST):** autosserviço sob demanda · amplo acesso pela rede · agrupamento de recursos (multi-inquilino) · **elasticidade rápida** · serviço **medido**.

### Compartilhar no OneDrive (Microsoft)

| Quem acessa pelo link | Alcance |
| --- | --- |
| **Somente as pessoas adicionadas** | Só quem já tem acesso |
| **Pessoas na organização** | Qualquer pessoa da instituição que receba o link (inclusive encaminhado) |
| **Qualquer pessoa** | Qualquer um com o link, **sem login**, inclusive de fora |

- Permissões: **Pode editar** · **Pode revisar** (sugerir) · **Pode exibir** · **Não é possível baixar**. Pelo link, o padrão inicial é **Pode exibir**.
- **Data de expiração** e **senha** valem para os "Outros links", não para o link principal; a senha deve ser enviada por canal separado.
- **Remover acesso** retira acessos diretos, de grupo, herdados e links extras. Só o **proprietário** altera ou remove permissões.
- A pessoa fica com a **maior** permissão que tiver por qualquer via: reduzir a permissão direta não reduz o que um link concede.

### Compartilhar no Google Drive (Google)

| Papel | Lê | Comenta | Edita | Compartilha / muda permissões |
| --- | --- | --- | --- | --- |
| **Leitor** | Sim | Não | Não | Não |
| **Comentador** | Sim | Sim | Não | Não |
| **Editor** | Sim | Sim | Sim | Sim, por padrão (o proprietário pode bloquear); **não muda o proprietário** |
| **Proprietário** | Sim | Sim | Sim | Sim (todas as permissões) |

- **Acesso geral:** **Restrito** (só quem tem acesso abre) · **Qualquer pessoa com o link** (sem login) · **Público** (achável na busca do Google, sem login).

### Edição colaborativa e reuniões

- Vários usuários editam o **mesmo arquivo na nuvem** ao mesmo tempo (Word/Excel on-line, Documentos/Planilhas Google); comentários e sugestões substituem o envio de versões por e-mail.
- **Teams** (Microsoft) e **Meet** (Google): videoconferência, chat e compartilhamento de tela no navegador ou app.
- Sincronização: o cliente de desktop mantém uma pasta local espelhada na nuvem — **apagar na pasta sincronizada apaga na nuvem**.

### Regras de ouro para o técnico

- Dado de paciente **nunca** em conta pessoal nem em link "Qualquer pessoa".
- Compartilhar com **pessoas específicas**, com o **menor** papel suficiente (Leitor/Pode exibir).
- Na videoconferência, conferir o que está na tela antes de compartilhar (PEP aberto expõe dados).

## Quadro CUIDADO / PEGADINHA DE BANCA

| # | A banca escreve | O correto é | Rótulo |
| --- | --- | --- | --- |
| 1 | Destinatários em Cc não veem os demais destinatários | Cc é **visível** a todos; quem fica oculto é o **Cco** | TROCA |
| 2 | O destinatário em Cco vê os outros endereços em Cco | Ninguém vê o endereço de quem está em Cco | ABSOLUTO |
| 3 | "Responder" devolve o anexo original ao remetente | Quem leva o anexo é o **Encaminhar** | TROCA |
| 4 | SMTP é o protocolo de recebimento de e-mails | SMTP **envia**; POP3 e IMAP **recebem** | TROCA |
| 5 | POP3 mantém as mensagens sincronizadas no servidor em vários aparelhos | Isso é **IMAP**; o POP baixa e, em regra, apaga do servidor | TROCA |
| 6 | Worm precisa ser executado pelo usuário e infecta arquivos | Isso é **vírus**; worm se propaga **sozinho** pela rede e **não** infecta arquivos | TROCA |
| 7 | Rootkit serve para obter acesso privilegiado | Rootkit **esconde e mantém** a presença do invasor (CERT.br) | TROCA |
| 8 | Keylogger captura imagens da tela | Keylogger = **teclas**; tela e cursor = **screenlogger** | TROCA |
| 9 | Pharming é o envio de e-mail falso com link | Pharming **redireciona** para site falso alterando o **DNS**; e-mail-isca é phishing | TROCA |
| 10 | Firewall remove vírus já instalados | Firewall bloqueia **acesso não autorizado**; remoção = **antimalware** | COMPETÊNCIA |
| 11 | Senha + PIN configuram autenticação de dois fatores | Ambos são "algo que se **conhece**" → um fator só | NÚMERO |
| 12 | Senha forte é a trocada todo mês, ainda que curta | O CERT.br prioriza **comprimento** + mistura de caracteres; trocar **imediatamente** se houver suspeita | ABSOLUTO |
| 13 | Backup sempre conectado ao computador é a melhor defesa contra ransomware | Backup **desconectado do sistema** (CERT.br) | ABSOLUTO |
| 14 | Google Drive e OneDrive são exemplos de IaaS | São **SaaS** (aplicação pronta); IaaS entrega servidor/infraestrutura | TROCA |
| 15 | Nuvem híbrida = uso exclusivo de uma comunidade | Comunidade = **comunitária**; híbrida = composição de **2+** nuvens | TROCA |
| 16 | No Google Drive, o Comentador pode editar o texto | Comentador só **comenta**; editar = **Editor** | COMPETÊNCIA |
| 17 | O Editor pode transferir a propriedade do arquivo | Editor **não muda o proprietário** (Google) | COMPETÊNCIA |
| 18 | "Qualquer pessoa com o link" exige login na conta Google | **Sem login** (Google e Microsoft) | ABSOLUTO |
| 19 | Reduzir a permissão direta de alguém elimina o acesso dado por link | Prevalece a **maior** permissão de qualquer via (Microsoft) | ABSOLUTO |
| 20 | O SMS segue como método preferencial da Microsoft para contas pessoais | A Microsoft anunciou a **retirada gradual do SMS** em contas pessoais | REVOGADA |

## Módulo de Fixação

**Questão 1.** O técnico de enfermagem precisa enviar, pelo e-mail institucional, a escala de dezembro a 30 colegas. A chefia pediu que nenhum colega veja o endereço dos demais. A conduta correta é:

- A) colocar todos os endereços no campo Para, pois o cliente de e-mail oculta listas longas.
- B) colocar todos os endereços no campo Cc, que é a cópia reservada.
- C) enviar ao primeiro colega e pedir que ele encaminhe aos demais.
- D) colocar os colegas no campo Cco, mantendo no Para apenas o próprio endereço ou o da chefia.
- E) anexar a lista de endereços à mensagem para cada um conferir o seu.

**Gabarito: D.** Em Cco, cada destinatário recebe sem que os outros vejam seu endereço (Microsoft); é a ferramenta para preservar a privacidade em envio coletivo.
- A) ABSOLUTO — o campo Para é visível a todos, de qualquer tamanho.
- B) TROCA — Cc é cópia **visível**; o oculto é o Cco.
- C) TROCA — encaminhar não oculta nada e ainda espalha a mensagem fora do controle do remetente.
- E) COMPETÊNCIA — expor a lista é exatamente o que a chefia vedou (sigilo, Anexo II, 45).

**Questão 2.** Uma técnica lê o e-mail no computador do posto e no celular. Quer que a mensagem lida ou apagada num aparelho apareça assim no outro, com as mensagens guardadas no servidor. O protocolo de recebimento adequado é:

- A) POP3.
- B) IMAP.
- C) SMTP.
- D) HTTP.
- E) FTP.

**Gabarito: B.** No IMAP as mensagens ficam no servidor e as mudanças sincronizam entre dispositivos; a Microsoft o indica como "o método recomendado" para vários aparelhos.
- A) TROCA — o POP baixa as mensagens e, em regra, apaga do servidor; não sincroniza.
- C) TROCA — SMTP é protocolo de **envio**.
- D) TROCA — HTTP é protocolo de navegação; o webmail o usa, mas não é o protocolo de recebimento pedido.
- E) TROCA — FTP é transferência de arquivos.

**Questão 3.** Durante o plantão, vários computadores do hospital passam a ficar lentos. O TI informa que um código malicioso se espalhou sozinho de máquina em máquina pela rede, explorando uma falha não corrigida, sem que ninguém abrisse arquivo algum. Segundo o CERT.br, trata-se de:

- A) vírus.
- B) spyware.
- C) rootkit.
- D) cavalo de troia.
- E) worm.

**Gabarito: E.** Worm se propaga **automaticamente pelas redes**, explorando vulnerabilidades, e não insere cópias em outros arquivos (CERT.br).
- A) TROCA — vírus se insere em arquivos e precisa que o hospedeiro **seja executado**.
- B) TROCA — spyware monitora e envia dados a terceiros; não se define pela propagação.
- C) TROCA — rootkit esconde e mantém a presença do invasor.
- D) TROCA — cavalo de troia depende de o usuário executar o programa "útil".

**Questão 4.** O técnico recebe e-mail com o logotipo do hospital, assinado "Suporte de TI", dizendo que o acesso ao prontuário eletrônico será bloqueado em 2 horas se ele não informar login e senha num link. A conduta correta é:

- A) não clicar nem responder e comunicar o fato ao TI pelo canal institucional, pois se trata de tentativa de phishing.
- B) responder ao e-mail informando a senha, já que a mensagem traz o logotipo oficial.
- C) clicar no link só para verificar, sem digitar a senha.
- D) encaminhar a mensagem a todos os colegas do setor para alertá-los, pedindo que respondam ao TI.
- E) trocar a senha e enviar a nova pelo mesmo link, para manter o acesso.

**Gabarito: A.** Phishing combina meios técnicos e engenharia social (urgência, autoridade, logotipo) para obter dados (CERT.br); nenhum TI legítimo pede senha por e-mail.
- B) ABSOLUTO — logotipo não prova autenticidade.
- C) TROCA — abrir o link já expõe o equipamento (página falsa, download).
- D) COMPETÊNCIA — espalhar a mensagem e mandar responder amplia o golpe; o alerta é tarefa do TI.
- E) TROCA — entregar a senha nova ao golpista é o mesmo erro.

**Questão 5.** Assinale a combinação que configura autenticação de dois fatores:

- A) senha e PIN.
- B) senha e resposta a pergunta secreta.
- C) senha e código gerado em aplicativo autenticador no celular.
- D) duas senhas diferentes digitadas em sequência.
- E) PIN e frase de segurança.

**Gabarito: C.** 2FA exige fatores de **categorias diferentes**: senha = algo que se **conhece**; código do app/token = algo que se **possui** (GSI/PR, Portaria 93/2021).
- A) NÚMERO — senha e PIN são ambos "conhece": um fator.
- B) NÚMERO — pergunta secreta também é "conhece".
- D) NÚMERO — duas senhas continuam sendo um único fator.
- E) NÚMERO — PIN e frase de segurança, ambos "conhece".

**Questão 6.** Um ransomware criptografou os arquivos da rede de uma unidade e exige resgate. A medida preventiva que mais reduz a perda de dados nesse cenário, segundo o CERT.br, é:

- A) manter o firewall pessoal ativo, que descriptografa os arquivos atingidos.
- B) trocar todas as senhas mensalmente.
- C) guardar o backup na mesma pasta compartilhada da rede, para recuperação rápida.
- D) pagar o resgate, que garante a devolução dos dados.
- E) manter backups atualizados e desconectados do sistema.

**Gabarito: E.** O CERT.br orienta manter os backups **desconectados do sistema**; backup ligado à rede pode ser criptografado junto.
- A) COMPETÊNCIA — firewall bloqueia acessos não autorizados; não descriptografa nada.
- B) TROCA — troca de senha não recupera arquivo já criptografado.
- C) ABSOLUTO — backup na mesma rede atingida tende a ser criptografado também.
- D) ABSOLUTO — pagar não garante devolução.

**Questão 7.** O hospital usa Google Drive, OneDrive, Teams e Meet: o usuário acessa aplicações prontas pelo navegador, sem gerenciar servidores nem sistema operacional. Pela classificação do NIST, esses serviços são:

- A) SaaS (software como serviço).
- B) PaaS (plataforma como serviço).
- C) IaaS (infraestrutura como serviço).
- D) nuvem privada, por exigirem login institucional.
- E) nuvem comunitária, por serem usados por vários setores.

**Gabarito: A.** No SaaS o consumidor usa as aplicações do provedor e não gerencia a infraestrutura, salvo configurações do usuário (NIST SP 800-145).
- B) TROCA — PaaS serve para implantar aplicativos próprios.
- C) TROCA — IaaS entrega processamento/armazenamento/rede e o cliente controla o sistema operacional.
- D) TROCA — mistura modelo de **serviço** com modelo de **implantação**; login não define nuvem privada.
- E) TROCA — comunitária = uso exclusivo de uma comunidade de **organizações** com interesses comuns, não setores de um hospital.

**Questão 8.** O técnico precisa mostrar à enfermeira-chefe uma planilha de controle de materiais salva no OneDrive institucional. Ela deve apenas visualizar, e ninguém mais deve abrir o arquivo. A opção correta é:

- A) gerar link "Qualquer pessoa", com permissão "Pode editar".
- B) gerar link "Pessoas na organização", com permissão "Pode editar".
- C) copiar o arquivo para o pen drive pessoal e entregá-lo à chefia.
- D) adicionar a enfermeira-chefe como pessoa específica, com permissão "Pode exibir".
- E) gerar link "Qualquer pessoa", com permissão "Pode exibir", pois sem edição não há risco.

**Gabarito: D.** Adicionar a pessoa específica com "Pode exibir" restringe quem abre e o que pode fazer (Microsoft) — menor privilégio.
- A) ABSOLUTO — "Qualquer pessoa" abre **sem login** e inclui gente de fora; e ainda dá edição.
- B) ABSOLUTO — qualquer pessoa da organização que receber o link abre, e com edição.
- C) TROCA — tira o dado do ambiente controlado e cria cópia fora da instituição.
- E) ABSOLUTO — visualização também expõe o conteúdo a quem receber o link.

### Gabarito-resumo

| Q | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Gab. | D | B | E | A | C | E | A | D |
| Tema | Cco | IMAP | Worm | Phishing | 2FA | Backup offline | SaaS | OneDrive |

## Ficha MEMOREX — Cap. 33

| Bloco | Grave isto |
| --- | --- |
| **E-mail** | Para/Cc = visíveis · **Cco = invisível** · Encaminhar leva anexo · Responder a todos = Para + Cc |
| **Protocolos** | **S**MTP = **S**ai (envio, 587) · **P**OP = **P**uxa e apaga (995) · **IMAP** = **I**gual em todos os aparelhos (993) |
| **Pilares** | **CIDA** + não repúdio: Confidencialidade · Integridade · Disponibilidade · Autenticidade |
| **Malware** | Vírus = arquivo + execução · Worm = rede, sozinho · Troia = "presente" · Keylogger = teclas · Screenlogger = tela · Rootkit = esconde · Backdoor = volta · Ransomware = sequestro |
| **Golpes** | Phishing = isca · Pharming = DNS · Hoax = boato · Engenharia social = persuasão |
| **Senha** | Longa · misturada · frase · sem reuso · gerenciador · trocar se suspeitar |
| **2FA** | **Sei + Tenho + Sou** — dois de categorias **diferentes** (senha + PIN = 1 fator) |
| **Proteção** | Antimalware remove · Firewall bloqueia acesso · Backup **desconectado** |
| **Nuvem (NIST)** | **SaaS** = uso (Drive, OneDrive, Teams, Meet) · **PaaS** = desenvolvo · **IaaS** = máquina · Privada/Comunitária/Pública/Híbrida |
| **OneDrive** | Somente adicionados < Organização < **Qualquer pessoa (sem login)** · Pode editar/revisar/exibir/não baixar |
| **Drive** | **Leitor** lê · **Comentador** comenta · **Editor** edita e compartilha (não troca dono) · Restrito / Link / Público |

**Mnemônico de plantão:** "**Cco cala, IMAP iguala, worm anda só, 2FA = sei + tenho.**"

## Fontes conferidas em 09/12/2026

- Edital HCRP 38/2026 (Projeto): IV itens 3, 5, 6; Anexo II atribuições 28, 45, 46.
- [Microsoft — Campo Cco no Outlook](https://support.microsoft.com/pt-br/outlook/mail/show-hide-and-view-the-bcc-blind-carbon-copy-field-in-outlook-for-windows)
- [Microsoft — O que são IMAP e POP?](https://support.microsoft.com/pt-PT/Outlook/what-are-imap-and-pop) · [en-US](https://support.microsoft.com/en-US/Outlook/what-is-the-difference-between-pop-and-imap)
- [Microsoft — POP, IMAP e SMTP do Outlook.com](https://support.microsoft.com/pt-pt/outlook/pop-imap-and-smtp-settings-for-outlook-com)
- [CERT.br — Cartilha de Segurança para Internet 4.0](https://cartilha.cert.br/livro/cartilha-seguranca-internet.pdf)
- [CERT.br — Fascículo Códigos Maliciosos (2020)](https://info.saude.df.gov.br/wp-content/uploads/2023/05/7o-fasciculo-codigos-maliciosos.pdf)
- [CERT.br — Fascículo Senhas (2020)](https://cartilha.cert.br/guardiao/fasciculo-senhas-egc-saida-grafica.pdf)
- [GSI/PR — Portaria 93/2021, Glossário de Segurança da Informação (DOU)](https://sintse.tse.jus.br/documentos/2021/Out/19/diario-oficial-da-uniao-secao-1/gabinete-de-seguranca-institucional-portaria-no-93-de-18-de-outubro-de-2021-aprova-o-glossario-de-se)
- [SERPRO — Verificação em duas etapas no gov.br (2025)](https://serpro.gov.br/menu/noticias/noticias-2025/aumente-seguranca-gov-br-verificacao-duas-etapas)
- [Microsoft — Verificação em duas etapas na conta Microsoft](https://support.microsoft.com/security/what-is-multifactor-authentication)
- [NIST SP 800-145 — The NIST Definition of Cloud Computing (2011)](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-145.pdf)
- [Microsoft — Compartilhar arquivos e pastas no OneDrive](https://support.microsoft.com/pt-BR/onedrive/share-files-and-folders-in-microsoft-onedrive)
- [Google — Compartilhar arquivos do Google Drive](https://support.google.com/drive/answer/2494822?hl=pt-PT)

**Não conferido literalmente:** definições GSI de integridade, disponibilidade e não repúdio (trecho D–Z do glossário lido só em resumo); "Responder" não levar o anexo (convenção dos clientes de e-mail); papel do SMTP (a Microsoft só o nomeia como servidor de envio); funções de Teams e Meet (descrição genérica, sem página oficial lida); comportamento da pasta sincronizada ao apagar.
