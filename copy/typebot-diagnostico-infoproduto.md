# Formulário Typeform: Diagnóstico de Tráfego Gratuito (infoprodutor)

Página: `/eduardo/diagnostico-infoproduto`. **Formato Typeform:** uma pergunta por tela, tela de boas-vindas e tela final. Mesma sequência do formulário atual (gestores de tráfego), com a copy falando com infoprodutor. Entrega para o webdesigner (2026-12-03).

> Nota: o arquivo mantém o nome `typebot-...` por histórico (CHANGELOG). O formato válido é **Typeform**.

**Regras de montagem**
- **Sem split.** Todo mundo percorre as mesmas telas e chega ao agendamento. Nenhuma resposta bloqueia ou desvia.
- Todas as perguntas obrigatórias.
- `{{nome}}` = recall da resposta da pergunta 1. **Negrito** e _itálico_ como marcado. Sem emoji.
- Choice questions em lista de botões, sem "Outro".

---

## TELA DE BOAS-VINDAS

**Título:** Seu gerenciador de anúncios mostra um número e a plataforma de vendas mostra outro?

**Descrição:**
Se os dados não batem, **você está otimizando no escuro.**

No **Diagnóstico de Tráfego Gratuito**, eu te mostro como usar **dados reais** de leads e vendas para decidir o que escalar, otimizar e cortar nas suas campanhas, conjuntos e anúncios.

Já vi o mesmo conjunto de anúncios com **CPA de R$ 291 no Meta e R$ 680 com dado real.**

Ao final, você sai com um **plano de rastreamento desenhado para o seu funil.**

Tenho poucas agendas essa semana.

**Botão:** Quero meu Diagnóstico Gratuito

---

## PERGUNTAS

**1. Nome** (texto curto)
- Título: Para começar, qual seu nome?
- Placeholder: Seu nome

**2. WhatsApp** (telefone, país padrão Brasil, +55)
- Título: {{nome}}, qual seu melhor WhatsApp?
- Descrição: Usamos só para falar sobre o seu diagnóstico.

**3. E-mail** (e-mail)
- Título: E seu melhor e-mail?
- Placeholder: nome@email.com

**Tela de transição** (statement, sem resposta)
- Título: Obrigado, {{nome}}!
- Descrição: Agora preciso entender como você vende.
- Botão: Continuar

**4. Funil** (escolha única)
- Título: Qual **funil** representa melhor a sua venda principal?
- Opções:
  - Lançamento
  - High Ticket
  - Tráfego Direto ou VSL
  - Low Ticket
  - Estou estruturando meu funil

**5. Ticket** (escolha única)
- Título: Qual o **ticket** do seu produto principal?
- Opções:
  - Até R$ 200
  - Entre R$ 200 e R$ 1.000
  - Entre R$ 1.000 e R$ 5.000
  - Acima de R$ 5.000

**6. Comercial** (escolha única, Sim/Não)
- Título: Você possui time ou alguém responsável pelo **comercial**?
- Opções: Sim · Não

**7. Quem cuida do tráfego** (escolha única)
- Título: Quem cuida do seu **tráfego pago** hoje?
- Opções:
  - Eu mesmo
  - Gestor ou agência
  - Time interno

**8. Onde olha os resultados** (escolha única)
- Título: Onde você olha os **resultados das campanhas** para otimizá-las?
- Opções:
  - Apenas pelo Gerenciador de Anúncios
  - Na plataforma de vendas, cruzando na mão
  - Em planilhas e controles manuais
  - Com Dashboards de BI e rastreamento integrados

**9. Investimento** (escolha única)
- Título: Quanto você investe em **Tráfego Pago** por mês?
- Opções:
  - Menos de R$ 10 mil
  - Entre R$ 10 mil e R$ 15 mil
  - Entre R$ 15 mil e R$ 20 mil
  - Entre R$ 20 mil e R$ 30 mil
  - Entre R$ 30 mil e R$ 40 mil
  - Entre R$ 40 mil e R$ 50 mil
  - Entre R$ 50 mil e R$ 100 mil
  - Mais de R$ 100 mil

---

## TELA FINAL (igual para todos)

**Título:** {{nome}}, analisando suas respostas, o **Diagnóstico de Tráfego Gratuito** é o próximo passo certo para o seu funil.

**Descrição:**
Escolha um horário disponível para a nossa conversa.

Como as vagas são limitadas, reserve um horário apenas se realmente puder comparecer.

**Botão:** Escolher Dia e Hora → link do Calendly (abaixo)

---

## Campos ocultos (hidden fields)
`utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`. Capturar da URL da página.

## Link do botão final (Calendly)
Base: `https://calendly.com/eduardomezzavilla/diagnostico`

| Parâmetro | Valor |
|---|---|
| `name` | resposta 1 |
| `email` | resposta 3 |
| `t2` | resposta 2 (telefone com `+` codificado como `%2B`; o atual envia espaço no lugar do `+`) |
| `a1` | resposta 4 (funil) |
| `a2` | resposta 5 (ticket) |
| `a3` | resposta 6 (comercial) |
| `a4` | resposta 7 (quem cuida do tráfego) |
| `a5` | resposta 8 (onde olha) |
| `a6` | resposta 9 (investimento) |
| `utm_*` | hidden fields acima (hoje saem vazios) |

Todos os valores com URL encode. No Calendly, criar 6 perguntas personalizadas na ordem a1 a a6 para a qualificação chegar junto com o agendamento.

## Pendências para o Eduardo
- Confirmar que "Tenho poucas agendas essa semana" e "as vagas são limitadas" refletem a agenda real (escassez só se for real).
