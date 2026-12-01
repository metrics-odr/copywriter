# WhatsApp utility (foco em aprovação)

Mensagens **transacionais**: confirmam, lembram ou entregam algo que a **pessoa pediu ou fez**. O objetivo é **aprovação como utility**, porque utility é mais barata e mais confiável de entregar. Estruturas: skill `copy-whatsapp-utility`.

> **Aviso:** regras da Meta mudam e a Meta pode **recategorizar** automaticamente. Esta lista é o padrão conservador. Antes de submeter, conferir a documentação atual e, na dúvida, escrever como marketing. `[VALIDAR]`

## 1. A regra que decide tudo

**Utility = informação específica sobre uma ação ou transação que a pessoa já iniciou.** Se a mensagem tem **qualquer** conteúdo promocional, a mensagem inteira vira marketing. Sem exceção para "só uma frasezinha".

Teste de 3 perguntas (todas têm que ser SIM):
1. A pessoa **fez algo** (comprou, se inscreveu, agendou, pediu) que justifica esta mensagem?
2. A mensagem traz **informação concreta** dessa ação (data, hora, local, link de acesso, código, status)?
3. Se eu removesse o texto, a pessoa perderia uma informação **necessária**, e não apenas uma oportunidade?

## 2. Casos que costumam ser aprovados como utility

| Caso | Exemplo de uso nos funis do Eduardo |
|---|---|
| Confirmação de agendamento | Consulta na clínica; sessão estratégica; reunião do comercial |
| Lembrete de agendamento | 24 h e 2 h antes da consulta ou da reunião (reduz no-show) |
| Reagendamento / cancelamento | Mudança de horário |
| Confirmação de inscrição ou vaga | Evento presencial (BFR, evento do Marcelo), masterclass, aula |
| Lembrete de evento em que a pessoa **está inscrita** | Check-in, horário, local, link da sala |
| Confirmação de compra e entrega de acesso | Infoproduto: link da área de membros, e-mail de acesso |
| Atualização de status de pedido | E-commerce: enviado, entregue, rastreio |
| Confirmação de cadastro/solicitação | "Recebemos sua solicitação" (apenas confirmação) |
| Aviso de pagamento | Pix gerado, boleto, pagamento confirmado/recusado (sem oferta de desconto) |

## 3. O que reprova ou reclassifica

- Palavras e ideias promocionais: **"aproveite", "imperdível", "últimas vagas", "garanta", "oferta", "desconto", "bônus", "só hoje", "corra", "exclusivo"**.
- **Upsell ou venda cruzada** dentro da mensagem ("aproveite para conhecer...").
- Convite para evento **que a pessoa não se inscreveu**.
- **Reengajamento** ("você não finalizou", "sentimos sua falta", recuperação de lead sem ação transacional) → marketing.
- Conteúdo genérico que não depende de uma ação do usuário ("Dicas para...").
- Texto vago sem dado concreto ("Temos novidades para você").
- Excesso de emoji, caixa alta, pontuação exagerada.
- Link encurtado suspeito ou domínio que não é do negócio.
- Variáveis mal usadas: no início ou no fim do texto, coladas, mais variáveis que palavras, valores com quebra de linha.
- Pedido de dado sensível (senha, cartão).

## 4. Anatomia de um template utility aprovável

```
Cabeçalho (opcional, texto): Confirmação de [ação]
Corpo:
Olá, {{1}}. [Fato da ação] foi [confirmado/registrado].
[Dado concreto 1: data/hora/local/produto]: {{2}}
[Dado concreto 2: código/link/status]: {{3}}
[Instrução prática neutra, se houver]
Rodapé (opcional): [Nome do negócio]
Botão (opcional): [Ver detalhes / Acessar] (URL do próprio negócio)
```

Regras de escrita:
- Tom **neutro e informativo**, 1ª frase já diz a ação confirmada.
- **Dado específico em variável**; texto fixo descreve o tipo de informação.
- Sem CTA de venda. Botões permitidos: ver detalhes, acessar, reagendar, confirmar presença.
- Idioma `pt_BR`. Nome em `snake_case` com versão (`confirmacao_agendamento_v1`).
- Sempre preencher **exemplos reais** das variáveis (nome fictício, data, link do domínio do cliente).
- Curto: 2 a 6 linhas.

## 5. Modelos prontos (adaptar)

**confirmacao_agendamento_v1**
> Olá, {{1}}. Seu agendamento com {{2}} está confirmado para {{3}} às {{4}}, em {{5}}. Para reagendar, responda esta mensagem ou use o botão abaixo.
> Botão: Reagendar

**lembrete_consulta_v1**
> Olá, {{1}}. Lembrete: sua consulta com {{2}} é amanhã, {{3}}, às {{4}}. Endereço: {{5}}. Para confirmar sua presença, responda SIM.

**confirmacao_inscricao_evento_v1**
> Olá, {{1}}. Sua inscrição no {{2}} foi confirmada. Data: {{3}}. Local: {{4}}. Apresente este código no check-in: {{5}}.

**lembrete_evento_v1**
> Olá, {{1}}. O {{2}}, no qual você se inscreveu, acontece {{3}} às {{4}}. Local: {{5}}. Chegue com 15 minutos de antecedência para o check-in.

**acesso_compra_v1**
> Olá, {{1}}. Seu pagamento de {{2}} foi confirmado. O acesso está disponível no link abaixo, com o e-mail usado na compra. Se tiver qualquer dificuldade, responda esta mensagem.
> Botão: Acessar

**cadastro_recebido_v1**
> Olá, {{1}}. Recebemos sua solicitação de {{2}} em {{3}}. Em breve nossa equipe entra em contato por este número.
> *Zona de risco:* se existir intuito de reengajar quem não conversou, tratar como marketing.

## 6. Como evitar a reclassificação

1. Um template, **uma função transacional**. Não misturar confirmação + convite.
2. Se precisar vender depois, enviar **outra mensagem** em categoria marketing, em outro momento.
3. Revisar o texto fixo: se tirar as variáveis, a mensagem ainda parece um aviso e não um anúncio?
4. Evitar frases de gentileza que viram persuasão ("Estamos ansiosos para te ver e transformar...").
5. Submeter só depois do checklist abaixo. Se for reclassificado, **não insistir reenviando igual**: reescrever mais neutro ou aceitar marketing.

## 7. Entrega

Para cada template: `Nome` · `Categoria: utility` · `Idioma` · `Corpo com {{n}}` · `Exemplos das variáveis` · `Botões` · `Gatilho (qual evento dispara)` · `Risco de reclassificação: baixo/médio/alto + motivo`.

## 8. Checklist de aprovação

- [ ] A pessoa iniciou a ação que originou a mensagem?
- [ ] Há dado concreto (data, hora, local, código, link, status)?
- [ ] Zero palavra promocional e zero upsell?
- [ ] Variáveis não estão nas pontas, não estão coladas e têm exemplo?
- [ ] Link é do domínio do negócio?
- [ ] Tom neutro, 2 a 6 linhas, no máximo 1 emoji ou nenhum?
- [ ] Uma única função por template?
