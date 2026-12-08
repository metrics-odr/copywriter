# Luma Chat: página de vendas (copy + instruções para o web designer)

Versão 1 · 2026-12-08 · Autor da copy: Claude para o Eduardo Mezzavilla.

Leitura rápida para quem for diagramar:
- `[CONFIRMAR: ...]` é dado que o Eduardo ainda precisa validar. Não publicar sem resolver.
- `NOTA VISUAL` é instrução para o web designer. Não é texto da página.
- `PONTE` é texto da página: a frase que fecha uma dobra e abre a seguinte (o fio condutor).
- Todo texto marcado `H1`, `H2`, `H3`, `CORPO`, `BULLETS`, `CTA` entra na página exatamente como está.

---

## 0. PREMISSAS (Eduardo, leia antes)

| Item | O que assumi |
|---|---|
| Cliente | Luma Chat, produto do próprio Eduardo (SaaS de atendimento, CRM e automação para WhatsApp pela API oficial da Meta). Ver `contexto/clientes/luma-chat.md` |
| Funil / etapa | Anúncio (Meta) ou link → **esta página** → criar conta no app. Uma ação só |
| Temperatura | Fria a morna. Já vende pelo WhatsApp e conhece o problema; talvez já use CRM, ferramenta de disparo ou planilha |
| Ação desejada | **Criar conta** (`{URL_CRIAR_CONTA}`) `[CONFIRMAR: criar conta direto, lista de espera ou demonstração?]` |
| Oferta | Sem cobrança no lançamento, sem limite de contatos, conversas ou números (decisão do MVP, ADR 0004). Sem preço, sem plano `[CONFIRMAR até quando e o que acontece depois]` |
| Público principal | Quem vende pelo WhatsApp com lead de anúncio: infoprodutos, serviços, clínicas e negócios locais `[CONFIRMAR]` |
| Prova | Não há usuário, depoimento nem número de uso. A prova é o **produto na tela** e a autoridade do Eduardo (dado da LP do ODR). Sem depoimento inventado |
| Honestidade de MVP | A página vende só o que existe hoje. IA, convite de atendentes e API pública **não** aparecem como disponíveis (ver seção 14) |
| Big idea | **Cada conversa do WhatsApp nasce com etapa, histórico e origem.** Nada some, e você sabe de qual anúncio veio |
| Nível de consciência | Problema/solução conhecidos. Estrutura: PAS na abertura, BAB nos recursos, prova por demonstração |
| Gatilho principal | Especificidade + demonstração (tela real). Apoio: aversão à perda (lead pago esquecido) e autoridade |

### Mapa de conexão (como as dobras se encaixam)

| # | Dobra | Pergunta que responde | Como entrega a próxima (PONTE) |
|---|---|---|---|
| 1 | Hero | O que é isto? | Promessa + selos → "mas o que acontece hoje?" |
| 2 | Problema | Por que isso me importa? | "É falta de lugar para a conversa" → "reconhece estas cenas?" |
| 3 | Dia a dia | Isso é comigo? | "Você precisa de um processo" → "é isto que o Luma faz" |
| 4 | Como funciona | Como funciona? | "Três movimentos" → "agora, por dentro" |
| 5 | Atender e organizar | O que eu levo (parte 1)? | "Organizado o atendimento, falta o que anda sozinho" |
| 6 | Rastrear, automatizar, disparar | O que eu levo (parte 2)? | "Isso existe em outras ferramentas, o que muda é o que está embaixo" |
| 7 | Diferencial | Por que o Luma e não outro? | "Quem construiu isto?" |
| 8 | Autoridade | Por que acreditar? | "Para quem serve" |
| 9 | Para quem é / não é | É para mim? | "Se é você, falta o risco" |
| 10 | Como começar | Quanto custa, qual o risco? | "Ainda tem dúvida?" |
| 11 | FAQ | E se eu tiver dúvida? | "Respondidas as dúvidas, a escolha é sua" |
| 12 | Última chamada | Qual caminho eu escolho? | CTA final |

---

## 1. BRIEFING VISUAL GLOBAL (para o web designer)

**Sensação:** SaaS moderno, limpo, confiável e rápido. O **produto é o protagonista**: a página prova com telas reais, não com fotos de banco de imagem. Sem "pessoa sorrindo com notebook". Sem clichê de robô.

**Marca (usar os arquivos do repositório `luma-chat`, pasta `public/brand/`):**
- `logo.png` em fundo claro, `logo-on-dark.png` em fundo escuro, `logo-white.png` sobre o violeta da marca.
- Violeta da marca `#6d4aff` (no escuro `#7d5fff`), violeta suave `#efeaff`, texto `#16161d`, fundo `#f6f6f9`, linhas `#e6e6ee`, superfície `#ffffff`. Fundo escuro `#0f0f15`, superfície escura `#17171f`. O degradê do logo (violeta `#9b5cff` para azul-violeta `#4a1bff`) vale para o fundo do hero e da última chamada, **só nesses dois lugares**.
- Alternar seções claras e uma ou duas escuras (sugestão: dobra 7 escura) para criar ritmo.
- **Verde do WhatsApp** só dentro de balões de conversa. Nunca como cor da marca ou de botão. Não usar o logotipo oficial do WhatsApp como se fosse do Luma.

**Tipografia:** uma sans moderna e variável (Inter, Geist ou similar), no máximo 2 pesos de uso (400 e 700). H1 mobile 30–34 px, desktop 52–60 px. Corpo 17–18 px mobile. Parágrafos de até 3 linhas.

**Layout:** mobile-first (375 px). Container desktop 1120 px. Cartões com cantos de 16 px e sombra suave, como o app. Espaço generoso entre dobras (80 px desktop, 56 px mobile).

**Botão CTA:** violeta da marca, texto branco, 56 px de altura, largura total no mobile, seta à direita. Todos os CTAs levam à **mesma ação** e têm o **mesmo texto**: "Quero criar minha conta". Barra fixa de CTA no mobile aparece depois que o hero sai da tela.

**Menu fixo (topo):** logo à esquerda; âncoras "Como funciona", "O que tem dentro", "Perguntas"; CTA à direita. No mobile: logo + CTA (sem menu hambúrguer).

**Velocidade (requisito, não desejo):**
- Meta: LCP abaixo de 2,5 s no celular 4G, CLS abaixo de 0,1.
- Imagens em WebP ou AVIF, com `srcset` (mobile 640 px, desktop 1280 px), dimensões declaradas, `loading="lazy"` abaixo da primeira dobra. A imagem do hero tem `fetchpriority="high"` e pré-carregamento.
- Vídeo da demonstração: só o pôster carrega; o player entra ao clicar.
- Sem biblioteca de animação pesada. Animações apenas de entrada suave (opacidade e 12 px de deslocamento), desligadas com `prefers-reduced-motion`.
- Fonte variável hospedada junto, com `font-display: swap`.

**Acessibilidade:** contraste AA, alvo de toque mínimo 44 px, foco visível, `alt` de cada imagem conforme indicado.

### Regras para todas as imagens do produto
1. **Preferir captura real do app** (conta demonstração, tema claro, resolução 2x), recortada no que importa. Se algum estado não puder ser gerado, **montar o mockup com os componentes reais** do app, com os mesmos rótulos. Nunca inventar função.
2. **Dados 100% fictícios.** Conta demo: "Atelier Demo" (curso de fotografia). Contatos: Camila Duarte, Rafael Nogueira, Bianca Torres, Marcos Lemos, Letícia Prado, Henrique Salles. Telefones mascarados `+55 11 9XXXX-0000`. Valores entre R$ 297 e R$ 2.400. **Nunca** usar conversa, contato, token, ID de WABA, ID de app ou número de cliente real. Mascarar qualquer ID na tela.
3. **Recortar, não encolher.** A tela inteira do app fica ilegível no celular. Em cada imagem há um "recorte mobile" indicado.
4. **Moldura:** navegador minimalista (barra cinza clara, três pontos, **sem URL**) para telas desktop; moldura de celular genérica (sem marca de fabricante) para telas de conversa. Sombra suave, cantos arredondados.
5. **Anotações (callouts):** círculos e rótulos curtos em violeta da marca, no máximo 3 por imagem, desenhados pelo designer por cima. Anotação não é tela do app: não deve parecer botão clicável.
6. **O que NÃO pode aparecer em nenhuma imagem** (não existe hoje): agente de IA respondendo, tela de planos ou preços, "convidar atendente", relatório por atendente, Instagram/Messenger/Telegram, selo "tempo real".
7. Entregar cada imagem em 2 versões (desktop e recorte mobile) e informar o peso final.

### Preparar a conta demonstração (antes das capturas)
- Criar uma conta nova **sem dado real**. Renomear as etapas do funil para: Novo lead, Em conversa, Proposta, Call agendada, Ganho, Perdido (em Configurar Etapas; marcar tipos Agendamento, Ganho e Perda).
- Criar 12 a 16 cards com os nomes fictícios acima, distribuídos nas etapas, com valores.
- Criar as tags: Lead quente, Veio do anúncio, Comprou. Criar uma lista "Turma de março" e um grupo de campos "Formulário Turma Março".
- Para a ficha com origem do anúncio: gerar contatos pelo **webhook de entrada** com UTMs fictícias. Para `ctwa_clid`, `fbc` e `fbp`, usar valores de exemplo (formato `fb.1.1700000000.1234567890`). Se não der para gerar de verdade, montar o bloco com os rótulos reais da ficha.

---

## 2. CABEÇALHO FIXO

```
LOGO | Como funciona · O que tem dentro · Perguntas | [Quero criar minha conta]
```

---

## DOBRA 1 — HERO

KICKER: Atendimento, CRM e automação para quem vende pelo WhatsApp

H1: Cada conversa do WhatsApp vira um card no funil, com o anúncio de onde veio.

H2: O Luma Chat junta caixa de entrada, funil de vendas e follow-up na API oficial do WhatsApp. Cada lead tem etapa e próximo passo, e você vê de qual anúncio ele veio.

CTA: Quero criar minha conta

MICROCOPY (abaixo do botão): Entre com Google ou e-mail. Sem cartão de crédito. `[CONFIRMAR: continua valendo no lançamento]`

SELOS (3, em linha no desktop, empilhados no mobile):
- API oficial da Meta, sem QR Code
- Seu número continua no app do celular
- Sem cobrança do Luma no lançamento `[CONFIRMAR]`

NOTA VISUAL IMG-01 (imagem do hero)
- **Tipo:** composição de produto (captura real + mockup de celular). É a imagem mais importante da página.
- **O que deve transmitir em 2 segundos:** uma conversa de WhatsApp virou um card organizado, com origem. Três elementos que se leem da esquerda para a direita: conversa → card → origem.
- **Elemento A (fundo, desktop em moldura de navegador):** tela `/app/crm` (Funil "Vendas") da conta demo, tema claro. 5 colunas visíveis: Novo lead (5 cards), Em conversa (4), Proposta (3), Call agendada (2), Ganho (1). Cabeçalho de cada coluna com quantidade e soma em R$. Um card em destaque, com leve elevação e contorno violeta: "Camila Duarte · R$ 1.200".
- **Elemento B (frente, à direita, moldura de celular, sobreposto ao A):** conversa de WhatsApp. Balão do cliente (cinza/branco): "Oi! Vi o anúncio da turma de março. Ainda tem vaga?" Balão de resposta (verde WhatsApp claro): "Oi, Camila! Tem sim. Posso te explicar como funciona?" Horário "22:14" visível no primeiro balão (reforça a cena do lead que chega à noite).
- **Elemento C (flutuante, entre A e B, estilo etiqueta):** recorte real do bloco "Origem do lead" da ficha do contato: título "Origem do lead", linha "Anúncio · clique para WhatsApp" e, abaixo, "utm_source: meta". Fundo branco, sombra, pequeno ícone de megafone em violeta.
- **Composição:** A ocupa ~70% da largura, B sobrepõe a borda direita (~35% da largura), C encosta na junção. Fundo da seção: degradê da marca, muito suave (10–15% de opacidade) sobre `#f6f6f9`.
- **Mobile:** só B centralizado, com C sobreposto no canto inferior esquerdo e uma faixa de A visível atrás, cortada. Peso máximo 80 KB.
- **Proporção:** desktop 16:10; mobile 4:5.
- **Alt:** "Conversa de WhatsApp ao lado do funil de vendas do Luma Chat, com a etiqueta de origem do anúncio".

VARIAÇÕES DE H1 (para teste A/B):
1. Cada conversa do WhatsApp vira um card no funil, com o anúncio de onde veio. *(base: promessa concreta)*
2. Seu anúncio traz a conversa. O Luma garante que ela não se perde. *(base: medo da perda)*
3. Saiba qual anúncio trouxe cada venda no WhatsApp, sem planilha. *(base: rastreio, público gestor)*

PONTE: Para entender por que isso importa, veja o que acontece hoje depois da primeira mensagem.

---

## DOBRA 2 — O PROBLEMA

KICKER: A verdade incômoda

H2: Você paga pelo clique. O que acontece depois da primeira mensagem quase nunca é medido.

CORPO:
O lead chama no WhatsApp. A partir daí, a operação depende de memória: quem respondeu, quem ficou de voltar, quem pediu para falar amanhã.

Imagine 200 conversas iniciadas por anúncio em um mês. Se uma em cada cinco fica sem resposta no mesmo dia, são **40 pessoas** que você pagou para trazer e deixou falando sozinhas. *(exemplo hipotético)*

E quando alguém pergunta qual anúncio trouxe quem comprou, a resposta está espalhada entre o Gerenciador, uma planilha e a cabeça do vendedor.

DESTAQUE (frase em caixa, tipografia maior): O anúncio continua gastando. A conversa continua esfriando.

CTA: Quero criar minha conta

PONTE: Isso não é falta de esforço do time. É falta de um lugar onde cada conversa tenha etapa, histórico e próximo passo. Você provavelmente reconhece pelo menos uma destas cenas.

NOTA VISUAL IMG-02 (ao lado do texto no desktop; abaixo do texto no mobile)
- **Tipo:** ilustração/mockup de "caos", em estilo coerente com a marca (formas limpas, sem fotografia).
- **O que deve transmitir:** sobrecarga e perda de controle, sem dramatizar.
- **Composição:** celular em perspectiva leve, com o WhatsApp Business mostrando 6 a 8 conversas fictícias, várias com bolinha verde de não lida e um selo "99+". Atrás, uma planilha de grade com colunas "Nome", "Status", "Falar em" e células preenchidas pela metade, uma delas em amarelo "ligar sexta?". Um post-it com a mesma anotação. Um relógio digital "22:14" no canto.
- **Cores:** dessaturadas (cinzas e violeta apagado) com **um único acento laranja/vermelho** nas notificações e na célula amarela. É o oposto da imagem IMG-13, que será limpa e luminosa.
- **Proporção:** 1:1. **Alt:** "Celular com dezenas de conversas não lidas e uma planilha de acompanhamento desatualizada".

---

## DOBRA 3 — O DIA A DIA

H2: Se você vende pelo WhatsApp, já viveu alguma destas cenas

BULLETS (6 cenas; cada uma é um cartão):
1. O lead chamou às 22h. Você viu às 9h do dia seguinte. Ele já tinha fechado com outro.
2. Alguém prometeu "te retorno na sexta". A sexta passou e ninguém anotou.
3. Você mandou a promoção para a base inteira, inclusive para quem comprou ontem.
4. Foi preciso abrir três ferramentas para descobrir em que pé está um único cliente.
5. O follow-up de 3, de 7 e de 15 dias depende de alguém lembrar de mandar.
6. Você quer saber qual anúncio trouxe quem comprou e descobre que ninguém guardou a origem.

VIRADA (frase grande, centralizada):
Você não precisa de mais um aplicativo para abrir. Você precisa de um processo em que cada conversa já nasce com etapa, histórico e próximo passo.

CTA: Quero criar minha conta

PONTE: É isso que o Luma Chat organiza, em três movimentos.

NOTA VISUAL IMG-03 (grade de 6 cartões)
- **Tipo:** ícones de linha + microdetalhe visual em cada cartão. Sem foto.
- **Layout:** 3 colunas x 2 linhas no desktop; 1 coluna no mobile (cartões de altura compacta, ícone à esquerda).
- **Cada cartão:** círculo violeta suave `#efeaff` com ícone de linha violeta (relógio, calendário com "?", megafone, três janelas empilhadas, ampulheta, lupa sobre gráfico), o texto da cena e, quando fizer sentido, um **chip de detalhe** em cinza: "22:14" (cena 1), "sexta" riscado (cena 2), "Comprou" (cena 3).
- **Destaque final:** a frase da VIRADA em um bloco largo, fundo violeta da marca, texto branco, abaixo da grade. É o ponto de virada emocional da página: do "dor" para o "solução".
- **Alt:** não necessário (decorativo), `aria-hidden`.

---

## DOBRA 4 — COMO FUNCIONA

KICKER: Como funciona

H2: Do clique no anúncio ao card ganho, em três movimentos

PASSO 1: **Conecte seu número oficial.**
Pelo botão da Meta, você conecta o número que já usa no aplicativo WhatsApp Business do celular, ou um número novo. O app continua funcionando no seu celular, e as conversas recentes e os contatos do aplicativo podem vir junto. `[CONFIRMAR: provado com número real]`

PASSO 2: **A conversa vira card.**
Chegou mensagem de quem ainda não está no funil? O Luma cria o contato, abre a conversa e coloca o card na primeira etapa. Se a pessoa veio de um anúncio que leva ao WhatsApp, a origem fica salva no contato.

PASSO 3: **O funil trabalha com você.**
Mova o card de etapa e o Luma pode marcar uma tag, avisar outro sistema ou iniciar um fluxo de mensagens. Card parado na etapa por mais de 24 horas? Dá para disparar o próximo passo sozinho. `[CONFIRMAR: motor de automação em produção]`

CTA: Quero criar minha conta

PONTE: Agora, o que existe dentro de cada passo.

NOTA VISUAL IMG-04 (três capturas em sequência, ligadas por linha tracejada violeta com círculos numerados 1, 2, 3)
- **Layout:** desktop em linha (3 colunas iguais); mobile empilhado, com a linha tracejada vertical à esquerda.
- **O que deve transmitir:** fluxo simples e sequencial. Cada captura tem legenda de uma linha abaixo (a legenda é o título do passo).
- **IMG-04A (passo 1):** tela `/app/canais`. Recortar a lista de canais com um canal "Atelier Demo" com status **Conectado** e o selo de coexistência, e o botão **Conectar com a Meta** visível no topo do painel. **Mascarar** ID da conta WhatsApp, ID do número e telefone. Proporção 4:3.
- **IMG-04B (passo 2):** tela `/app` (Caixa de entrada). Lista à esquerda com 5 conversas (uma selecionada), conversa aberta à direita com a mensagem de Camila ("Vi o anúncio da turma de março...") e, no painel do contato, o card "Novo lead". Anotação do designer (1 só): rótulo violeta "Card criado automaticamente" apontando para o painel do contato. Proporção 4:3.
- **IMG-04C (passo 3):** tela `/app/crm/gatilhos`. Recortar 3 colunas do quadro: "Novo lead" (gatilho: criado nesta etapa → webhook de saída), "Proposta" (movido para esta etapa → adicionar tag "Lead quente"), "Call agendada" (está há mais de 24 h → iniciar automação). Os gatilhos precisam estar visíveis e legíveis. Proporção 4:3.
- **Alt:** 04A "Tela de canais do Luma Chat com número conectado"; 04B "Caixa de entrada com uma conversa nova e o card criado"; 04C "Quadro de gatilhos por etapa do funil".

---

## DOBRA 5 — ATENDER E ORGANIZAR

KICKER: O que tem dentro (1 de 2)

H2: Atenda, organize e não perca o fio da conversa

BLOCO 5A — CAIXA DE ENTRADA
H3: Todas as conversas num lugar só
CORPO: Abertas, pendentes e resolvidas. Texto, áudio, imagem e documento. Nota interna que o cliente não vê. Ao assumir uma conversa, a automação pausa para você falar sem atropelo. E, fora da janela de 24 horas da Meta, o Luma bloqueia o texto livre e oferece o template aprovado, para você não esbarrar na regra.
BULLETS:
- Assuma, marque como pendente ou resolva com um clique
- Responda com template quando a janela fechou
- Grave áudio direto na conversa

NOTA VISUAL IMG-05 (texto à esquerda, imagem à direita; alternar o lado nos blocos seguintes)
- **Tipo:** captura real, desktop, moldura de navegador.
- **Tela:** `/app`, Caixa de entrada, conta demo, tema claro.
- **Estado:** lista de conversas com abas Abertas/Pendentes/Resolvidas e 6 conversas; conversa aberta com a Camila: mensagem do cliente, uma mensagem de áudio, resposta do atendente, e **uma nota interna em fundo amarelo** ("Ligar quando abrir a turma de março"). Botões Assumir, Pendente e Resolver visíveis no topo. Painel do contato à direita.
- **Anotações (3):** "Nota interna: só a equipe vê" (na nota amarela); "Assumir pausa a automação" (no botão); "Janela de 24 h" (no compositor).
- **Inset (recorte pequeno sobreposto no canto inferior direito):** compositor de uma conversa com a janela fechada, mostrando o aviso do sistema e o botão **Enviar template**. É a prova de que o Luma protege o usuário da regra da Meta.
- **Recorte mobile:** só a conversa aberta (sem a lista), com a nota amarela e o inset.
- **Proporção:** 16:10. **Alt:** "Caixa de entrada do Luma Chat com conversa aberta, nota interna e botões de assumir e resolver".

BLOCO 5B — COEXISTÊNCIA
H3: Seu número continua no celular
CORPO: Você segue respondendo pelo aplicativo WhatsApp Business. O que for enviado pelo celular aparece no Luma, identificado como "pelo celular". Quem está na rua usa o celular. Quem está no computador usa o Luma. A mesma conversa, a mesma linha do tempo.
ASTERISCO (letra pequena): Regras da Meta para coexistência: aplicativo atualizado e aberto ao menos a cada 14 dias; sem grupos.

NOTA VISUAL IMG-06 (imagem à esquerda, texto à direita)
- **Tipo:** composição lado a lado, uma ideia só: **mesma conversa, dois lugares.**
- **Esquerda:** moldura de celular com a interface do WhatsApp Business: a mensagem enviada "Oi, Camila! Segue o link da turma de março." (verde, com os dois tiques).
- **Direita:** recorte da conversa no Luma (captura real) com a **mesma mensagem** e o rótulo real **"pelo celular"** visível ao lado do horário.
- **Meio:** ícone de sincronização (duas setas circulares) em círculo violeta, entre as duas telas.
- **Fonte para reaproveitar:** `public/ajuda/criar-app-meta/mensagem-pelo-celular.webp` e `canal-conectado-coexistencia.webp` do repositório `luma-chat` são capturas reais; usar como base **depois de mascarar** qualquer ID, nome e telefone.
- **Mobile:** empilhado, celular em cima, recorte do Luma embaixo, seta para baixo no meio.
- **Proporção:** 3:2. **Alt:** "A mesma mensagem aparecendo no WhatsApp Business do celular e na caixa de entrada do Luma Chat".

BLOCO 5C — FUNIL
H3: Um funil por processo, com o valor de cada etapa à vista
CORPO: Kanban com quantidade e soma em R$ por etapa. Crie quantos funis precisar. As etapas de agendamento, ganho e perda pedem o dado certo na hora: a data da call, o valor final, o motivo da perda. No fim do mês você sabe por que perdeu, não só quanto.

NOTA VISUAL IMG-07 (texto à esquerda, imagem à direita)
- **Tipo:** captura real, desktop, moldura de navegador, tela cheia do funil.
- **Tela:** `/app/crm`. Barra do topo com **Novo card**, **Configurar Etapas**, **Gatilhos** e **Opções** visíveis. 6 colunas (Novo lead, Em conversa, Proposta, Call agendada, Ganho, Perdido), cada uma com quantidade e soma.
- **Movimento:** um card "Marcos Lemos · R$ 2.400" **no meio do arrasto**, levemente inclinado e com sombra, saindo de Proposta em direção a Call agendada. Transmite que mover é arrastar.
- **Inset (canto inferior direito, ~40% da largura):** a janela que abre ao mover para Ganho, pedindo o **valor final**. Mostra que o Luma pede o dado certo na etapa certa.
- **Anotação (1):** "Cada movimento grava o histórico" no card arrastado.
- **Recorte mobile:** 3 colunas centrais com o card em movimento; o inset fica abaixo.
- **Proporção:** 16:10. **Alt:** "Funil kanban do Luma Chat com cartão sendo arrastado entre etapas".

BLOCO 5D — CONTATOS
H3: Cada contato com histórico, tags e os campos que você criar
CORPO: Tags que guardam o histórico (remover não apaga). Listas para separar. Campos personalizados agrupados, como as respostas de um formulário. E uma ficha que mostra tudo o que aconteceu com a pessoa, com data e hora.

NOTA VISUAL IMG-08 (imagem à esquerda, texto à direita)
- **Tipo:** captura real, desktop, moldura de navegador.
- **Tela:** `/app/contatos/[id]` da contato "Camila Duarte".
- **Estado:** topo com nome e telefone mascarado; chips de tag "Lead quente" e "Veio do anúncio"; card de campos personalizados com o grupo "Formulário Turma Março" (3 campos preenchidos: "Já fotografa?", "Cidade", "Melhor horário"); na coluna da direita, **Histórico de ações** com 5 linhas com data e hora (contato criado, virou lead no funil, tag aplicada, etapa movida, webhook enviado).
- **Anotação (1):** "Histórico de tudo, com data e hora" na coluna da direita.
- **Recorte:** cortar o espaço vazio. Foco nas tags, nos campos e no histórico.
- **Proporção:** 4:3. **Alt:** "Ficha de contato com tags, campos personalizados e histórico de ações".

CTA: Quero criar minha conta

PONTE: Atendimento organizado é metade do caminho. A outra metade é saber de onde veio e fazer o funil andar sozinho.

---

## DOBRA 6 — RASTREAR, AUTOMATIZAR E DISPARAR

KICKER: O que tem dentro (2 de 2)

H2: Saiba de onde veio, automatize o follow-up e dispare para quem importa

BLOCO 6A — ORIGEM DO LEAD
H3: De qual anúncio veio esta conversa?
CORPO: Quando a pessoa chama por um anúncio que leva ao WhatsApp, o Luma guarda no contato o anúncio de origem, o ID do clique e os parâmetros de rastreio (UTMs, fbc, fbp e outros). Leads de formulário entram por um endereço seu, e você escolhe onde cada campo vai.

Quando o card muda de etapa, o Luma avisa o sistema que você quiser (n8n, Make, Zapier ou o seu) com os dados do contato e do rastreio, assinados para você conferir que vieram dele. Prontos para alimentar a sua API de Conversões ou o seu BI.

NOTA VISUAL IMG-09 (largura total; é a imagem-prova do diferencial de rastreio)
- **Tipo:** composição em dois painéis ligados por seta.
- **Painel esquerdo (captura real ou montagem fiel):** ficha do contato, bloco **Origem do lead** com os 6 campos UTM preenchidos (`utm_source: meta`, `utm_medium: cpc`, `utm_campaign: turma-marco`, `utm_content: video-01`...) e, expandido, **Campos Avançados de Trackeamento** com `ctwa_clid`, `fbc`, `fbp`, `external_id`. Valores fictícios, formato realista.
- **Painel direito:** cartão de código (fundo escuro `#17171f`, texto monoespaçado, realce de sintaxe discreto) com um trecho do JSON do webhook de saída: `{ "contact": { "tracking": { "external_id": "...", "utm_source": "meta", "ctwa_clid": "...", "fbc": "...", "fbp": "..." } } }`. Dados fictícios, 8 a 10 linhas, legível.
- **Meio:** seta tracejada violeta com rótulo "n8n · Make · Zapier · seu sistema" e ícones genéricos (sem logotipos de terceiros).
- **Mobile:** painéis empilhados, seta para baixo. Reduzir o JSON a 6 linhas.
- **Proporção:** 21:9 desktop; 4:5 mobile. **Alt:** "Origem do lead na ficha do contato e o mesmo dado enviado por webhook para outro sistema".

BLOCO 6B — AUTOMAÇÃO E FOLLOW-UP
H3: Follow-up que não depende de lembrar
CORPO: Monte o fluxo arrastando blocos: mensagem com botões, espera, espera até um horário, etiqueta, chamar atendente, pedido de saída e sorteio de caminhos para testar duas versões. Uma palavra-chave pode iniciar o fluxo. E, quando você assume a conversa, a automação pausa. `[CONFIRMAR: cada bloco citado executa em produção]`

NOTA VISUAL IMG-10 (imagem à esquerda, texto à direita)
- **Tipo:** captura real do editor, desktop, moldura de navegador.
- **Tela:** `/app/automacoes/[id]` com o canvas aberto, fluxo fictício "Follow-up da turma":
  Início → **Enviar mensagem** ("Oi {{primeiro_nome}}, ainda quer garantir sua vaga?" com 2 botões: **Quero** e **Depois**) →
  botão **Quero** → **Etiqueta** "Lead quente" → **Chamar atendente**;
  botão **Depois** → **Esperar 24 h** → **Enviar mensagem** ("Passando para lembrar da turma de março") → fim.
- **Cores dos blocos (regra do produto):** mensagens em verde com balão; ações (etiqueta, esperar, chamar atendente) em laranja. Não recolorir.
- **Estado:** painel "Para revisar" sem erros (ou com um aviso discreto). Linhas bem espaçadas, sem cruzamento.
- **Anotação (1):** "Cada botão leva a um caminho" no bloco de mensagem.
- **Recorte mobile:** apenas o trecho Início → mensagem → dois caminhos, em zoom.
- **Proporção:** 16:10. **Alt:** "Editor visual de automação com mensagem de dois botões e dois caminhos".

BLOCO 6C — TEMPLATES E TRANSMISSÕES
H3: Dispare para quem importa, não para a base inteira
CORPO: Crie o template, envie para aprovação da Meta e acompanhe o status sem sair do Luma. Monte o público por lista e por tag: inclua "Lead quente", exclua "Comprou". Agende, e veja depois quantas foram enviadas, entregues, lidas e quantas falharam. Cada botão do template pode levar a um caminho diferente. Quem pediu para sair não recebe.

NOTA VISUAL IMG-11 e IMG-12 (duas imagens lado a lado no desktop, empilhadas no mobile)
- **IMG-11 (captura real):** `/app/templates/novo`, editor em 3 colunas. Esquerda: nome, categoria **Marketing**, idioma. Centro: corpo "Oi {{primeiro_nome}}, abriu a turma de março. Quer receber os detalhes?" com botão de resposta "Quero saber mais". Direita: prévia no celular com o balão como o cliente vê. **Inset:** recorte da lista de templates com um chip **Aprovado** (verde). Mensagem: do rascunho à aprovação sem sair da tela.
- **IMG-12 (captura real):** `/app/transmissoes/nova`. Bloco de público com **"Com TODAS estas tags: Lead quente"** e **"Sem NENHUMA destas tags: Comprou"**, e o rodapé com a contagem ("1.284 contatos receberão", fictício). **Inset:** relatório com 4 números: Enviadas 1.284 · Entregues 1.251 · Lidas 702 · Falhas 33 (fictícios, coerentes entre si). Mensagem: filtro certo e resultado medido.
- **Anotações:** uma por imagem ("Aprovado pela Meta" em IMG-11; "Quem comprou fica de fora" em IMG-12).
- **Proporção:** 4:3 cada. **Alt:** IMG-11 "Editor de template de WhatsApp com prévia e status aprovado"; IMG-12 "Montagem de transmissão por tags e relatório de entrega".

CTA: Quero criar minha conta

PONTE: Muitas ferramentas oferecem partes disso. O que muda no Luma é o que está por baixo.

---

## DOBRA 7 — DIFERENCIAL (seção escura)

KICKER: Por que o Luma não é só mais um CRM de WhatsApp

H2: Menos ferramentas, dados seus e nenhuma gambiarra

PILAR 1: **Só a API oficial.**
Sem QR Code, sem extensão de navegador, sem sessão que cai. Você usa o canal que a Meta oferece para empresas, com as regras dela: janela de 24 horas, templates aprovados e permissão de marketing.

PILAR 2: **O app da Meta é seu. Os dados também.**
Você conecta com o seu próprio app da Meta. Tokens e chaves ficam criptografados no servidor, e cada conta é isolada no banco: uma conta nunca enxerga os dados de outra.

PILAR 3: **Rastreio de origem desde o primeiro dia.**
Feito por quem opera tráfego pago. A origem do anúncio, as UTMs e o ID do clique ficam no contato, e saem por webhook quando você precisar.

BLOCO "ANTES E DEPOIS" (comparação sem citar marcas):
- **Antes:** uma ferramenta para atender, outra para disparar, outra para o funil e uma planilha para guardar a origem. Tudo colado na mão.
- **Depois:** o Luma Chat: atendimento, funil, disparo, automação e origem do lead no mesmo lugar.

CTA: Quero criar minha conta

PONTE: Uma ferramenta assim nasce de uma necessidade real. Veja de quem.

NOTA VISUAL IMG-13 (diagrama antes/depois)
- **Tipo:** diagrama vetorial limpo, sobre fundo escuro `#0f0f15`.
- **Esquerda, "Antes":** 4 blocos empilhados e desalinhados, cada um com ícone genérico de linha em cinza: balão de chat, megafone, colunas de kanban, grade de planilha. Entre eles, linhas pontilhadas **emaranhadas** em laranja-apagado e o rótulo "copia e cola".
- **Direita, "Depois":** um único bloco grande com o logo do Luma (`logo-on-dark.png`) e quatro chips alinhados dentro dele: Atendimento · Funil · Disparo · Origem do lead. Linhas retas, violeta, sem cruzamento.
- **Meio:** seta larga violeta apontando para a direita.
- **Contraste visual:** a esquerda é opaca e confusa; a direita, luminosa e organizada. É a ideia da página em uma imagem.
- **Não usar** logotipos de outras ferramentas.
- **Mobile:** "Antes" em cima, seta para baixo, "Depois" embaixo.
- **Proporção:** 16:9 desktop; 3:4 mobile. **Alt:** "Quatro ferramentas separadas substituídas por um único painel do Luma Chat".

---

## DOBRA 8 — AUTORIDADE

KICKER: Quem construiu

H2: Feito por quem vive de tráfego pago e de WhatsApp

CORPO:
Prazer, sou o Eduardo. Sou engenheiro químico formado pela UFPE e trabalho com tráfego pago, rastreamento e automação desde 2020. Já gerenciei mais de R$ 20 milhões em mídia. `[CONFIRMAR: atualizar o número]`

O Luma Chat nasceu como ferramenta de uso interno. Eu usava ferramentas diferentes para atender, para disparar e para acompanhar o funil, e queria ver tudo isso num lugar só, com a origem do anúncio junto. `[CONFIRMAR: história aprovada pelo Eduardo]`

Ele ainda é um produto novo e muda toda semana. Eu uso, corrijo o que aparece e publico a melhoria. Quem entra agora entra cedo, e pode me dizer o que falta. `[CONFIRMAR: canal de contato e promessa de resposta]`

DESTAQUE: Veja o Luma por dentro, em 90 segundos.

CTA: Quero criar minha conta

PONTE: Se isso faz sentido para a sua operação, falta saber se o Luma é para você.

NOTA VISUAL IMG-14 (foto + vídeo, lado a lado)
- **Foto do Eduardo (a fornecer por ele):** retrato do peito para cima, luz natural, fundo neutro escuro ou o escritório real dele, olhar para a câmera, roupa casual-profissional, sem pose de guru, sem fundo de estúdio genérico. Recorte quadrado 1:1 (400 px). Tratamento: cantos de 20 px e uma moldura fina de violeta. Se não houver foto, **não usar foto de banco de imagem**: deixar o espaço para a foto dele.
- **Vídeo de demonstração (a gravar):** pôster 16:9 com um **recorte do funil** (IMG-07) escurecido a 40%, botão de play grande em círculo violeta no centro e o texto "Veja o Luma por dentro · 1:30" no canto inferior esquerdo. Só o pôster carrega; o vídeo entra ao clicar.
- **Selos de autoridade abaixo da foto (3 chips de texto, sem logos de terceiros):** "Tráfego pago desde 2020" · "Mais de R$ 20 milhões em mídia" · "Engenharia Química, UFPE".
- **Roteiro sugerido do vídeo de 90 s (tela do app + voz do Eduardo):**

| Tempo | Visual | Fala |
|---|---|---|
| 0:00–0:10 | Mensagem chegando no Luma | "Essa mensagem veio de um anúncio. Olha o que acontece." |
| 0:10–0:30 | Card nascendo no funil; abrir a ficha com a origem | "Ela já virou card, e eu vejo de qual anúncio veio." |
| 0:30–0:50 | Responder, nota interna, assumir | "Respondo aqui, e o celular continua funcionando." |
| 0:50–1:10 | Arrastar o card; janela de ganho; gatilho de etapa | "Cada etapa pode disparar uma ação sozinha." |
| 1:10–1:25 | Transmissão com tags e relatório | "E disparo só para quem importa, com o resultado na tela." |
| 1:25–1:30 | Tela de criar conta | "Cria a conta e testa." |

- **Alt:** foto "Eduardo Mezzavilla, criador do Luma Chat"; pôster "Vídeo de demonstração do Luma Chat".

---

## DOBRA 9 — PARA QUEM É / PARA QUEM NÃO É

H2: O Luma é para você se... e não é se...

LISTA "É para você se":
- Você recebe lead no WhatsApp, de anúncio, formulário ou indicação, e quer processo no lugar de improviso.
- Vende infoproduto, serviço, clínica ou negócio local por conversa. `[CONFIRMAR segmentos]`
- Quer saber qual anúncio traz venda, não só conversa.
- Aceita as regras do WhatsApp oficial: templates aprovados, permissão de marketing e janela de 24 horas.
- Topa criar um app na Meta uma única vez. O guia dentro do Luma mostra clique a clique.

LISTA "Não é para você se":
- Quer disparar para lista comprada ou sem autorização.
- Quer usar WhatsApp não oficial, por QR Code.
- Precisa de Instagram, Messenger ou Telegram na mesma caixa. Hoje o Luma é só WhatsApp.
- Precisa de um robô de IA respondendo sozinho agora. Isso ainda está no plano.
- Precisa de vários atendentes ou de várias empresas numa mesma tela. `[CONFIRMAR: ver pergunta 3]`

CTA: Quero criar minha conta

PONTE: Se você se reconheceu na primeira lista, falta só ver o que custa e qual o risco.

NOTA VISUAL IMG-—  (sem imagem nova)
- **Layout:** duas colunas de cartões. Esquerda, fundo branco com borda violeta e ícones de "check" violeta. Direita, fundo cinza claro com ícones de "x" cinza (não vermelho: a lista não é punição, é filtro honesto).
- **Mobile:** as duas listas empilhadas, a primeira aberta e a segunda recolhível por acordeão, com o título visível.

---

## DOBRA 10 — COMO COMEÇAR (oferta, risco e o que você leva)

KICKER: Comece hoje

H2: Sem cartão e sem limite de contatos durante o lançamento `[CONFIRMAR]`

CORPO:
Durante o lançamento, o Luma Chat não cobra assinatura nem limita contatos, conversas ou números. Você paga à Meta apenas o que ela cobra pelo uso da API, direto na sua conta de WhatsApp Business. O Luma não intermedeia nem acrescenta taxa sobre isso.

`[CONFIRMAR: política para quem entra agora quando os planos pagos começarem. Sugestão de frase, só se for verdade: "Quando os planos chegarem, quem já estiver dentro será avisado antes."]`

LISTA "Ao criar a conta, você leva":
- Caixa de entrada com texto, áudio, imagem e documento
- Funil kanban, com quantos funis precisar
- Contatos com tags, listas e campos personalizados
- Origem do anúncio guardada no contato
- Templates com aprovação da Meta, sem sair da ferramenta
- Transmissões por lista e por tag, com agendamento e relatório
- Automações em fluxo e gatilhos por etapa do funil
- Webhooks de entrada e de saída, assinados
- Guia clique a clique para conectar o número à Meta

REDUÇÃO DE RISCO (3 linhas curtas):
- Sem cartão. Sem contrato.
- Seu número continua no aplicativo do celular. `[CONFIRMAR: o que acontece ao desconectar o canal]`
- Cada conta é isolada, e seus dados não aparecem para outras contas.

CTA (principal, maior): Quero criar minha conta

MICROCOPY: Leva cerca de um minuto para criar a conta. A conexão do número é feita depois, com o guia. `[CONFIRMAR: tempo]`

PONTE: Ainda tem dúvida? Estas são as perguntas que mais fazem.

NOTA VISUAL IMG-15 (cartão da oferta)
- **Tipo:** cartão grande e centralizado, fundo branco, borda violeta de 2 px, sombra média; é o ponto de maior peso visual da página depois do hero.
- **Conteúdo do cartão:** o H2, a lista "você leva" em duas colunas com check violeta, e o botão CTA no rodapé.
- **Imagem de apoio (ao lado, desktop):** recorte real do guia **"Criar o app na Meta e conectar o número"** (central de ajuda do app, rota `/ajuda`): a página do artigo com **uma** das imagens de passo à vista (por exemplo `usuario-do-sistema-acesso-total.webp`), com legenda "Guia dentro do Luma, clique a clique". **Mascarar IDs, nomes e tokens.** Mensagem: conectar é guiado, não é um abismo técnico. Proporção 4:3.
- **Não colocar** preço, risco de plano pago nem selo "grátis" em destaque de fita/etiqueta; o texto da oferta é sóbrio.
- **Alt:** "Guia passo a passo para conectar o número do WhatsApp dentro do Luma Chat".

---

## DOBRA 11 — FAQ (acordeão; primeira pergunta aberta)

H2: Perguntas que costumam aparecer

**1. Preciso de um número novo?**
Não necessariamente. Você pode conectar o número que já usa no aplicativo WhatsApp Business do celular, e o aplicativo continua funcionando. Também dá para conectar um número novo.

**2. É difícil conectar?**
Exige criar um app na Meta, uma única vez. O Luma traz o guia clique a clique, com imagens de cada tela. Se travar em algum passo, `[CONFIRMAR: canal de ajuda]`.

**3. Quanto custa?**
No lançamento, o Luma Chat não cobra assinatura e não limita contatos, conversas ou números `[CONFIRMAR]`. A Meta cobra pelo uso da API conforme a tabela dela, na sua conta de WhatsApp Business. O Luma não intermedeia isso.

**4. Posso usar o celular e o Luma ao mesmo tempo?**
Pode. O que você enviar pelo celular aparece no Luma como "pelo celular". Pelas regras da Meta, o aplicativo precisa estar atualizado e ser aberto ao menos a cada 14 dias, e grupos não funcionam nesse modo.

**5. Posso mandar mensagem para qualquer contato?**
Não. Fora da janela de 24 horas, só com template aprovado pela Meta, e mensagem de marketing exige autorização do contato. O Luma bloqueia texto livre fora da janela e deixa de fora das transmissões quem pediu para sair. Garantir a permissão dos contatos é responsabilidade de quem envia.

**6. Tem inteligência artificial?**
Ainda não responde conversas. Está no plano: agentes que usam a chave do seu próprio provedor de IA e param quando uma pessoa assume. `[CONFIRMAR: manter no roadmap público ou omitir]`

**7. Meus dados ficam seguros?**
Cada conta é isolada no banco, então uma conta não enxerga os dados de outra. Tokens e chaves ficam criptografados no servidor. Há política de privacidade, termos e página para pedir exclusão de dados.

**8. Funciona para mais de um atendente?**
`[CONFIRMAR: decisão do Eduardo. Hoje o convite de membros ainda não existe.]` Texto honesto se não existir: "A conta hoje é pensada para uma operação enxuta. O convite de atendentes está no plano. Se isso é essencial para você, me diga e eu priorizo."

CTA (abaixo do FAQ): Quero criar minha conta

PONTE: Respondidas as dúvidas, a escolha é só sua.

NOTA VISUAL (FAQ)
- Acordeão simples, uma linha por pergunta, ícone "+" que vira "−". Primeira aberta. Sem imagem. Marcar o markup com `FAQPage` (dados estruturados). Mobile: perguntas em 17 px, respostas em 16 px.

---

## DOBRA 12 — ÚLTIMA CHAMADA (fundo degradê da marca)

H2: Dois caminhos a partir daqui

CAMINHO A (cartão cinza, texto atenuado):
**Continuar como está.** Conversas espalhadas, follow-up de memória e anúncio gastando sem você saber o que virou venda.

CAMINHO B (cartão branco com borda violeta, destacado):
**Colocar cada conversa num funil.** Com origem, etapa e próximo passo, a partir de hoje.

CTA: Quero criar minha conta

MICROCOPY: Entre com Google ou e-mail. Sem cartão de crédito. `[CONFIRMAR]`

NOTA VISUAL IMG-16
- **Tipo:** fundo com o degradê do logo (violeta `#9b5cff` para `#4a1bff`), com uma **textura sutil** do balão do logo (forma ampliada, 8% de opacidade) no canto direito. Logo em `logo-white.png` acima do H2.
- **Cartões A e B:** lado a lado no desktop, empilhados no mobile (B primeiro, A depois, para o último contato visual ser o caminho desejado). B com leve elevação.
- **Botão CTA:** branco com texto violeta (inverso, para contrastar com o fundo), 56 px.
- **Sem foto.**

---

## RODAPÉ

- Logo (`logo-on-dark.png`).
- Links: Termos · Privacidade · Exclusão de dados (rotas do app: `/termos`, `/privacidade`, `/exclusao-de-dados`).
- Contato: `[CONFIRMAR: e-mail ou canal de suporte]`
- Identificação: `[CONFIRMAR: razão social e CNPJ]`
- **Aviso legal (obrigatório):**
  "O Luma Chat é uma ferramenta de atendimento e CRM. Não garante vendas nem resultados: o resultado depende da oferta, do atendimento e do investimento de cada negócio. WhatsApp é marca da Meta Platforms, Inc. O Luma Chat usa a API oficial do WhatsApp Business e não é afiliado, patrocinado nem endossado pela Meta. Os dados exibidos nas imagens desta página são fictícios."

---

## 3. BARRA FIXA DE CTA (mobile)

Aparece ao rolar além do hero, some perto do rodapé. Conteúdo: botão "Quero criar minha conta" em largura total, 56 px, sobre faixa branca com sombra superior suave. Respeitar a área segura do celular.

---

## 4. SEO E COMPARTILHAMENTO

| Campo | Texto | Caracteres |
|---|---|---|
| TITLE | Luma Chat: CRM e atendimento no WhatsApp oficial | 48 |
| META DESCRIPTION | Cada conversa do WhatsApp vira um card no funil, com o anúncio de origem. Caixa de entrada, CRM e follow-up na API oficial. Crie sua conta. | 139 |
| OG TITLE | Cada conversa do WhatsApp vira um card no funil | 47 |
| OG DESCRIPTION | Caixa de entrada, CRM e automação na API oficial da Meta, com a origem do anúncio em cada contato. | 98 |
| OG IMAGE (1200x630) | Fundo degradê da marca, logo branco no canto superior esquerdo, texto "Cada conversa do WhatsApp vira um card no funil." em 64 px, e à direita um recorte do funil (IMG-07) em moldura de navegador, inclinado 4°. Sem texto pequeno | – |

Dados estruturados: `Organization`, `SoftwareApplication` (categoria BusinessApplication; **sem** campo de preço, até o Eduardo definir) e `FAQPage`.

---

## 5. LISTA DE CTAs (todos levam a `{URL_CRIAR_CONTA}`)

| Posição | Texto | `data-cta` |
|---|---|---|
| Cabeçalho | Quero criar minha conta | `header` |
| Dobra 1 | Quero criar minha conta | `d1-hero` |
| Dobra 2 | Quero criar minha conta | `d2` |
| Dobra 3 | Quero criar minha conta | `d3` |
| Dobra 4 | Quero criar minha conta | `d4` |
| Dobra 5 | Quero criar minha conta | `d5` |
| Dobra 6 | Quero criar minha conta | `d6` |
| Dobra 7 | Quero criar minha conta | `d7` |
| Dobra 8 | Quero criar minha conta | `d8` |
| Dobra 9 | Quero criar minha conta | `d9` |
| Dobra 10 | Quero criar minha conta | `d10-oferta` |
| Dobra 11 | Quero criar minha conta | `d11` |
| Dobra 12 | Quero criar minha conta | `d12-final` |
| Barra mobile | Quero criar minha conta | `bar-mobile` |

## 6. NOTAS DE RASTREIO

- Evento `cta_click` com o parâmetro `position` (valor de `data-cta`). Eventos de rolagem a 25, 50, 75 e 100%. Evento `video_play` no pôster da demonstração. Evento `faq_open` com o número da pergunta.
- Repassar `utm_*`, `fbclid` e demais parâmetros da URL da página para `{URL_CRIAR_CONTA}`. `[CONFIRMAR: o app hoje não guarda UTM no cadastro; sem isso não dá para ligar anúncio a conta criada. Ver pergunta 9]`
- Pixel da Meta: `ViewContent` ao carregar a página. O evento de cadastro concluído depende do app (`[CONFIRMAR]`).

---

## 7. LISTA DE ASSETS (índice para o designer)

| ID | Onde | Tipo | Fonte |
|---|---|---|---|
| IMG-01 | Hero | Composição produto + celular | Captura `/app/crm` + mockup + recorte da ficha |
| IMG-02 | Dobra 2 | Ilustração de caos | Criar |
| IMG-03 | Dobra 3 | Ícones + cartões | Criar |
| IMG-04A/B/C | Dobra 4 | 3 capturas | `/app/canais`, `/app`, `/app/crm/gatilhos` |
| IMG-05 | Dobra 5A | Captura + inset | `/app` |
| IMG-06 | Dobra 5B | Composição celular + Luma | Capturas da ajuda mascaradas |
| IMG-07 | Dobra 5C | Captura + inset | `/app/crm` |
| IMG-08 | Dobra 5D | Captura | `/app/contatos/[id]` |
| IMG-09 | Dobra 6A | Dois painéis + seta | Ficha + JSON fictício |
| IMG-10 | Dobra 6B | Captura | `/app/automacoes/[id]` |
| IMG-11 | Dobra 6C | Captura + inset | `/app/templates/novo` |
| IMG-12 | Dobra 6C | Captura + inset | `/app/transmissoes/nova` |
| IMG-13 | Dobra 7 | Diagrama antes/depois | Criar |
| IMG-14 | Dobra 8 | Foto + pôster de vídeo | Eduardo fornece; vídeo a gravar |
| IMG-15 | Dobra 10 | Cartão + recorte do guia | Central de ajuda mascarada |
| IMG-16 | Dobra 12 | Fundo degradê | Criar |
| OG | Compartilhamento | 1200x630 | Criar |

---

## 8. CHECAGEM DE CONFORMIDADE

- Sem promessa de venda ou resultado; aviso legal presente e com a ressalva de marca da Meta.
- Nenhum depoimento, número de uso ou escassez inventados. Exemplo numérico da dobra 2 está declarado como hipótese.
- Autoridade do Eduardo (R$ 20 milhões, desde 2020) vem da LP do Método ODR; `[CONFIRMAR]` se está atual.
- Promessas só sobre o que existe (conferido no código e no mapa funcional de 06/12/2026). Itens fora: IA, convite de atendentes, API pública, envio de conversão à Meta. Eles aparecem só como "ainda não" (FAQ e "Não é para você").
- Regras do WhatsApp oficial explicadas com honestidade (janela de 24 h, template, permissão de marketing).
- Sem marcas de concorrentes. Sem uso do logotipo do WhatsApp como marca do produto.

---

## 9. PERGUNTAS PARA O EDUARDO (por impacto; cada uma com o que assumi)

1. **Ação da página.** Criar conta direto, lista de espera ou demonstração no WhatsApp? *Assumi criar conta.*
2. **Preço e política.** Manter "sem cobrança no lançamento"? Até quando, e o que acontece com quem entra agora quando os planos começarem? *Assumi sem cobrança, sem frase sobre o futuro.*
3. **Atendentes.** O convite de membros ainda não existe. Entra antes da página ir ao ar, ou usamos a resposta honesta do FAQ 8 e a linha em "Não é para você"? *Assumi honestidade.* Isso muda o hero se a resposta for "sim, vem aí".
4. **Público principal.** Infoproduto, serviço e clínica, ou gestores de tráfego e agências também? (Agência hoje esbarra em "uma conta por usuário, sem seletor".) *Assumi infoproduto, serviço e clínica, sem agência.*
5. **Motor de automação.** O mapa funcional diz que a automação só roda como fluxo de transmissão, mas o código já inicia por palavra-chave e por gatilho de etapa. O que roda de verdade em produção? Preciso disso para fechar as dobras 4 e 6B.
6. **Coexistência.** Foi provada com número real? E a Meta exige que o app seja Tech Provider (dúvida aberta no ADR 0015)? Se exigir, o passo 1 e o FAQ 2 precisam mudar.
7. **História e prova.** Aprova a história da dobra 8 (uso interno, ferramentas separadas)? Tem foto e topa gravar o vídeo de 90 s? Os números (R$ 20 milhões, desde 2020) estão atuais? Existe algum usuário que autorize depoimento ou número de uso?
8. **Endereços e identificação.** URL final de cadastro, e-mail de suporte, razão social e CNPJ para o rodapé.
9. **Atribuição do cadastro.** Hoje o app não guarda UTM nem `fbclid` no cadastro. Sem isso, você não liga anúncio a conta criada. Quer que eu escreva o pedido para esse ajuste?
10. **IA e concorrentes.** Mostro IA como "no plano" no FAQ ou omito? Posso citar Kommo e ManyChat por nome em algum ponto? *Assumi: IA no plano, concorrentes sem nome.*
11. **Texto do app.** A tela de login do app diz "caixa de entrada em tempo real", mas ela atualiza a cada 8 s, e lista "agentes de IA", que não existem. Quer que eu proponha texto alinhado?

---

Consultei: `CLAUDE.md`, `copy-preflight`, `tom-de-voz`, `funis`, `conformidade`, `copy/landing-pages.md`, `copy-pagina/estruturas.md`, `persuasao`, `eduardo-e-metodo-odr`, `lacunas-e-perguntas`; repositório `luma-chat` (README, produto, mapa funcional, guias de uso, decisões, CHANGELOG, código de recebimento e gatilhos, marca) | Pendências: preço e política (2), atendentes (3), motor de automação (5), coexistência real (6), história e prova (7), URL e rodapé (8).
