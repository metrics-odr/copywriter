# Funis do Eduardo: tipos, siglas, métricas e o que isso muda na copy

Fonte: dashboards `dash-*`, `agente-trafego-pago` e `guto-reset-hormonal` (levantado em 2026-12-01). Todos seguem o mesmo método: planilha central + nomenclatura + UTM + dashboard.

## 1. Glossário

| Sigla | Significado | Por que importa na copy |
|---|---|---|
| **MQL** | Lead qualificado (critério varia por cliente: ser médico, faturamento mínimo, score, resposta de pesquisa) | A copy do anúncio deve atrair o perfil MQL e afastar o resto |
| **CPL / CPMQL** | Custo por lead / por MQL | Anúncio que traz lead barato e sem perfil piora o CPMQL |
| **AGD** | Agendamento | Meta de funil de clínica e de venda 1:1 |
| **No-show** | Agendou e não compareceu | Lembretes utility e copy de comprometimento reduzem |
| **Check-in** | Vaga confirmada antes de um evento presencial | Mensagem de confirmação é utility |
| **CAC / ROAS** | Custo de aquisição / retorno sobre gasto | Meta final da copy de venda |
| **Ticket** | Faturamento ÷ vendas | Ancora a oferta e o tom (R$ 29 ≠ R$ 397 ≠ high ticket) |
| **VSL** | Vídeo de vendas, tráfego direto (sem etapa de lead) | Funil sem MQL: a copy vende direto |
| **FSE / SE** | Sessão Estratégica / Funil de Sessão Estratégica | Venda 1:1 por reunião, a copy leva a agendar |
| **APD** | Aplicação (formulário de aplicação) | Copy de "candidatura" filtra e cria exclusividade |
| **DIAG** | Diagnóstico | Oferta de diagnóstico como porta de entrada |
| **CBO / ABO** | Orçamento na campanha / no conjunto | Só estrutura; não afeta a copy |
| **Público frio / quente** | Sem contato prévio / já engajou, visitou ou está em lista | Frio: ensinar o problema. Quente: ir direto à oferta e à objeção |
| **Repescagem** | Nova campanha que reaproveita anúncios com bom ROAS mas pouco volume | Reaproveita o criativo; não reescrever o que já provou |
| **Teste de Ads** | Campanha de teste de criativo | Entregar variações de gancho |
| **Lead Ads** | Formulário nativo do Meta | A copy não leva a site; o formulário é o destino |
| **Kommo / Umbler** | CRMs/atendimento WhatsApp usados nos funis de clínica e MedNexus | A primeira mensagem e o template alimentam automações |

**Nomenclatura que aparece nas campanhas:** `PREFIXO DO FUNIL | ETAPA | PÚBLICO | CBO/ABO | tipo | data | tema`. Exemplos reais: `EPN | E4-VEN | P1-FRIO | CBO | 2026-11-12 | Repescagem 9`; `DRTV | E2-CAP | P1-QUENTE | ABO | LEAD ADS | ... | Endomela | Teste de Ads`. Etapas observadas: `E1-DIST` (distribuição), `E2-CAP` (captação), `E4-VEN` (vendas). `E3` não foi visto. Código de anúncio: `AD02_VID_Endomela` (número, formato VID/IMG, tema). Ao entregar copy de anúncio, nomear cada peça nesse padrão quando o Eduardo informar a numeração.

## 2. Tipos de funil e o trabalho da copy em cada um

### 2.1 VSL / tráfego direto (sem lead, sem MQL)
`Impressões → Cliques → Page Views → Checkouts → Vendas → Faturamento`
Clientes: Thais Junqueira (Efeito Próximo Nível, USD), Larissa Topper (Código da Rainha), Guto (Protocolo Reset Hormonal), Império Médico (Protocolo R10K).
**Métricas e o que cada uma diz da copy:**
- CTR e CPC baixos → gancho do anúncio.
- **CR (cliques ÷ page views) baixo** → promessa do anúncio não bate com a página, ou página lenta.
- **VisCHK (checkouts ÷ page views) baixo** → VSL ou página não converte em intenção.
- **ConvCHK (vendas ÷ checkouts) baixo** → oferta, preço, garantia, checkout ou meio de pagamento.
Copy: anúncio → VSL/página → checkout, com orderbump e upsell no pós. Ver `copy/anuncios.md`, `copy/vsl.md`, `copy/landing-pages.md`.

### 2.2 Captura + qualificação + reunião (high ticket / venda 1:1)
`Impressões → Cliques → Leads → MQLs → Agendamentos → Reuniões realizadas → Vendas → Faturamento`
Clientes: Larissa Topper (Mentoria Versalhes, APD/DIAG), Luana Ferreira (FSE), Davi Braga (FSE), Thais Junqueira (Sessão Estratégica), MedNexus (WhatsApp, MQL = ser médico), Secre (assinatura).
Copy: o anúncio e a página **qualificam**; o formulário pergunta o critério de MQL; a mensagem pós-lead agenda; os lembretes (utility) reduzem no-show.

### 2.3 Evento presencial gratuito
`Impressões → Cliques/formulário → Leads → MQLs → Check-ins → Presenças → Vendas`
Clientes: Davi Braga (Business For Real, a cada ~2 meses, MQL = faturamento acima de R$ 2 milhões/ano), Marcelo (evento para empresários seletos; MQL = advogados, contadores, representantes comerciais ou faturamento acima de R$ 30 mil/mês).
Copy: convite exclusivo, data e local reais, o que se leva do evento, filtro de perfil. Confirmação de vaga e lembrete são WhatsApp utility.

### 2.4 Mensagem direta (anúncio → WhatsApp → CRM) em clínica
`Impressão → Clique → Mensagem → Agendamento → Consulta → Venda`
Cliente: Dr. Thiago Virgili. Mensagem pré-preenchida do anúncio é usada pelo n8n para identificar a origem: **mudar a frase muda o rastreio** (ver arquivo do cliente).
Copy: o gancho conversa com a queixa; o CTA leva à mensagem; o primeiro atendimento qualifica pela queixa; follow-ups por segmento corporal.

### 2.5 Lead Ads → WhatsApp (recuperação)
Formulário nativo do Meta → lead cai na planilha → se não iniciou conversa em 3 minutos, recebe um template de WhatsApp de recuperação (MedNexus) ou entra no Kommo com tag de recuperação (Dr. Thiago).
Copy: formulário curto e honesto; template de recuperação em **categoria marketing** (reengajamento não é utility).

### 2.6 Lançamento pago
Clientes: Dany Sakugawa (Masterclass Best-Seller de Verdade, ingresso de cerca de R$ 29, edição E16), Thais Junqueira (Black Friday 2026, captura com pesquisa).
Copy: sequência de e-mail e WhatsApp com aquecimento, aula, abertura de carrinho e fechamento. Ver `copy/emails.md`.

### 2.7 E-commerce
Clientes: Maya Massafera, Made in Colors (Europa, FR/EN/DE, moeda €), AnaGrow (Google Ads + GA4). Funil medido no GA4: `page_view → view_item → add_to_cart → begin_checkout → purchase`.
Copy: sensorial, ocasião de uso, prova, oferta clara, frete e devolução. Produto de **atenção, não de intenção** (Made in Colors): anúncio precisa despertar curiosidade, pois quase ninguém busca o produto.

### 2.8 Assinatura de app
Cliente: Secre App, funil "Publicar Vaga": página de publicar vaga → dados da vaga → dados do lead → paywall → compra. A copy do anúncio e da página leva ao primeiro passo e antecipa o valor antes do paywall.

## 3. UTMs e rastreio (para a copy não quebrar o dado)

Convenção do método: `utm_campaign` = nome da campanha, `utm_medium` = nome do conjunto, `utm_content` = nome do anúncio. A venda é atribuída pelo anúncio. Por isso:
- Nunca renomear anúncio já publicado sem avisar o Eduardo.
- Link em e-mail ou WhatsApp: sempre com UTM (`utm_source=email|whatsapp`, `utm_medium`, `utm_campaign`, `utm_content`).
- Anúncio com formulário nativo ou mensagem pré-preenchida: o texto do botão e da mensagem é parte do rastreio.
