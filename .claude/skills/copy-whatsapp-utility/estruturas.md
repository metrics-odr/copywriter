# Estruturas utility que costumam ser aprovadas

> `[VALIDAR]` com a documentação atual da Meta. Padrão conservador.

## 1. Fórmula
`[Saudação + nome]` → `[Fato confirmado: o que a pessoa fez/pediu]` → `[Dados: data, hora, local/link, código, status]` → `[Instrução prática neutra]` → `(botão informativo)`

## 2. Vocabulário
**Usar:** confirmamos, registramos, recebemos, agendado, lembrete, seu pedido, sua inscrição, acesse, endereço, código, status, reagendar, confirmar presença.
**Evitar:** aproveite, imperdível, garanta, última chance, bônus, oferta, desconto, exclusivo, corra, novidade, convidamos você a conhecer, que tal.

## 3. Modelos por caso de uso

### Agendamento / consulta (clínica)
**confirmacao_agendamento_v1**
```
Olá, {{1}}. Seu agendamento com {{2}} foi confirmado para {{3}}, às {{4}}.
Endereço: {{5}}.
Se precisar reagendar, responda esta mensagem.
```
Exemplos: Maria · Dr. Thiago Virgili · 12/12 · 14h30 · Rua Exemplo, 123, São Paulo.
Risco: baixo.

**lembrete_consulta_v1**
```
Olá, {{1}}. Lembrete da sua consulta com {{2}}: {{3}}, às {{4}}.
Endereço: {{5}}.
Para confirmar sua presença, responda SIM.
```
Risco: baixo.

**remarcacao_consulta_v1**
```
Olá, {{1}}. Sua consulta com {{2}} foi reagendada para {{3}}, às {{4}}.
Em caso de dúvidas, responda esta mensagem.
```

### Reunião / sessão estratégica (high ticket)
**confirmacao_reuniao_v1**
```
Olá, {{1}}. Sua sessão estratégica com {{2}} está confirmada: {{3}}, às {{4}}.
Link da sala: {{5}}
```
Botão: Entrar na sala (URL do domínio do cliente).
**lembrete_reuniao_v1** (24 h e 1 h antes)
```
Olá, {{1}}. Sua sessão com {{2}} começa {{3}} às {{4}}. Link: {{5}}
```
Risco: baixo. Ajuda no **no-show**.

### Evento presencial (BFR, evento Marcelo)
**confirmacao_inscricao_evento_v1**
```
Olá, {{1}}. Sua inscrição no {{2}} foi confirmada.
Data: {{3}} | Horário: {{4}} | Local: {{5}}
Seu código de check-in: {{6}}
```
**lembrete_checkin_evento_v1**
```
Olá, {{1}}. O {{2}}, no qual você se inscreveu, acontece {{3}}, às {{4}}, em {{5}}.
Apresente o código {{6}} na entrada.
```
Risco: baixo a médio (evitar adjetivos).

### Infoproduto (compra e acesso)
**acesso_compra_v1**
```
Olá, {{1}}. Recebemos o pagamento de {{2}}.
Seu acesso está liberado com o e-mail {{3}}. Para entrar, use o botão abaixo.
Em caso de dúvida, responda esta mensagem.
```
Botão: Acessar (URL da área de membros).
**pix_gerado_v1**
```
Olá, {{1}}. O Pix do seu pedido {{2}} foi gerado e vale até {{3}}. Código: {{4}}
```
Risco: baixo. Não incluir oferta de desconto.

### E-commerce
**pedido_enviado_v1**
```
Olá, {{1}}. Seu pedido {{2}} foi enviado. Código de rastreio: {{3}}. Previsão de entrega: {{4}}.
```
**pedido_entregue_v1** — confirmação simples, sem pedido de avaliação promocional.

### Cadastro / solicitação recebida
**cadastro_recebido_v1**
```
Olá, {{1}}. Recebemos sua solicitação de {{2}} em {{3}}. Nossa equipe entrará em contato por este número.
```
Risco: **médio** se o objetivo for recuperar quem não conversou. Se o disparo for para reengajar, usar marketing.

## 4. Checklist de aprovação

- [ ] A pessoa iniciou a ação?
- [ ] Há dado concreto?
- [ ] Zero palavra promocional?
- [ ] Variáveis fora das pontas, não coladas, com exemplos?
- [ ] Link do domínio do negócio?
- [ ] Uma função só?
- [ ] 2 a 6 linhas, no máximo 1 emoji?
- [ ] Nome em snake_case com versão?

## 5. Matriz de risco (para informar ao Eduardo)

| Elemento | Risco |
|---|---|
| Confirmação/lembrete de agendamento | Baixo |
| Entrega de acesso após compra | Baixo |
| Status de pedido | Baixo |
| Lembrete de evento com inscrição | Baixo/médio |
| "Recebemos seu cadastro" sem ação posterior | Médio |
| Qualquer texto motivacional ou convite | **Alto (vira marketing)** |
| Recuperação de lead que não conversou | **Marketing** |

## 6. Se for reclassificado
1. Não reenviar igual. 2. Reescrever mais neutro, removendo adjetivos e convites. 3. Se o objetivo é promover, **assumir marketing** (custo maior, mas sem retrabalho).
