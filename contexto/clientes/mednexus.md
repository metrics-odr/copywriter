# MedNexus (Clã da Medicina) e Clínica Mantelli

Fontes: `agente-trafego-pago/docs` (guia Meta Ads e arquivo do cliente), `dash-mednexus`. Atualizado em 2026-12-01.

## 1. Resumo
| Item | Valor |
|---|---|
| O que é | "A vitrine digital dos médicos de sucesso" (descrição do dashboard) |
| Público | **Médicos.** O critério de MQL é o lead **ser médico** (pergunta "É médico?") |
| Venda | 1:1 pelo comercial, por conversa ou reunião (não é checkout direto) |
| Funil | Anúncio → página de captura com botão de WhatsApp (ou Lead Ads) → WhatsApp oficial (Umbler) → comercial → reunião → venda |
| Medição | Impressões → Cliques → Leads → MQLs (médicos) → Agendamentos → Reuniões realizadas → Vendas |
| Especialidade | O dashboard cruza leads por especialidade médica; copy por especialidade é possível |
| Clínica Mantelli | Segunda conta de anúncios sob o mesmo business. Segmento e oferta não documentados `[CONFIRMAR]` |

## 2. Campanhas
Nomes seguem `MEDNEXUS | ... | LEAD-ADS | ...`. Há campanhas de conversão e de Lead Ads (formulário nativo `Form MedNexus`). Teste de ads constante (AD01, AD52...). CPM alto (cerca de R$ 90 ou mais em 30/10/2026): cada clique é caro, então a copy precisa **qualificar** para evitar clique de não médico.

## 3. WhatsApp de recuperação (já em produção)
- Regra: lead de formulário que **não mandou mensagem em 3 minutos** recebe um template.
- Template atual: **"Recuperação MQL especialidade v2 - novo"**, categoria **MARKETING**, **sem variáveis**.
- Há também gatilhos manuais "Recuperação" e "Recuperação com resposta" no bot de atendimento.
- Existe uma automação antiga que também envia, então o lead pode receber duas vezes (decisão do Eduardo, 25/11/2026).
- Implicação para a copy: o template precisa funcionar **sem personalização**, tem que ser curto e terminar com pergunta que gere resposta (o que abre a janela de 24 h).

## 4. Voz
Colega que entende a realidade do médico (agenda vazia, dependência de convênio ou indicação, falta de posicionamento digital, tempo escasso). Executivo, direto, sem motivacional. Não explicar o óbvio do consultório.

## 5. Pendências
Oferta e preço do serviço; provas (casos de médicos atendidos e permissão de uso); ângulos que já performaram; texto do template v2 (não está no repositório); regras de marca; segmento e oferta da Clínica Mantelli.
