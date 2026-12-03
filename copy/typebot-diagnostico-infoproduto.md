# Typebot: Diagnóstico de Tráfego Gratuito (infoprodutor)

Página: `/eduardo/diagnostico-infoproduto`. Mesmo layout e fluxo do Typebot atual (gestores de tráfego), com a copy falando com infoprodutor. Entrega para o webdesigner (2026-12-03).

**Regras de montagem**
- **Sem split.** Todo mundo percorre o mesmo fluxo e chega ao agendamento. Nenhuma resposta bloqueia ou desvia.
- Texto em **negrito** e _itálico_ como marcado.
- Sem emoji. Mesmo avatar do Eduardo nos balões.
- Perguntas de múltipla escolha viram botões. Salvar cada resposta na variável indicada.

---

## TELA 1: abertura

Balão 1
> Seu gerenciador de anúncios mostra um número e a plataforma de vendas mostra outro?
>
> Se os dados não batem, **você está otimizando no escuro.**

Balão 2
> No **Diagnóstico de Tráfego Gratuito**, eu te mostro como usar **dados reais** de leads e vendas para decidir o que escalar, otimizar e cortar nas suas campanhas, conjuntos e anúncios.

Balão 3
> Já vi o mesmo conjunto de anúncios com **CPA de R$ 291 no Meta e R$ 680 com dado real.**

Balão 4
> Chamei esse jeito de trabalhar de **Método ODR** - _Otimização com Dados Reais._

Balão 5
> Ao final, você sai com um **plano de rastreamento desenhado para o seu funil**: de onde vem cada lead e cada venda, sem achismo.

Balão 6
> Tenho poucas agendas essa semana. Toque no botão e escolha seu horário.

Botão: **Quero meu Diagnóstico Gratuito**

---

## TELA 2: contato

Balão
> Show! Antes de abrir a agenda, preciso de algumas informações rápidas.

| Pergunta | Tipo | Variável |
|---|---|---|
| Qual seu nome? | Texto | `nome` |
| Qual seu melhor WhatsApp? | Telefone (com DDI, +55) | `whatsapp` |
| E seu melhor e-mail? | E-mail | `email` |

Balão (após os três campos)
> Obrigado, {{nome}}!
>
> Agora preciso entender como você vende.

---

## TELA 3: qualificação (6 perguntas, todas para todo mundo)

**P1. Variável `funil`**
> Selecione o **funil que melhor representa** a sua venda principal
- Lançamento
- High Ticket
- Tráfego Direto ou VSL
- Low Ticket
- Estou estruturando meu funil

**P2. Variável `ticket`**
> Qual o **ticket** do seu produto principal?
- Até R$ 200
- Entre R$ 200 e R$ 1.000
- Entre R$ 1.000 e R$ 5.000
- Acima de R$ 5.000

**P3. Variável `comercial`**
> Você possui time ou alguém responsável pelo **comercial**?
- Sim
- Não

**P4. Variável `trafego`**
> Quem cuida do seu **tráfego pago** hoje?
- Eu mesmo
- Gestor ou agência
- Time interno

**P5. Variável `onde_olha`**
> Onde você olha os **resultados das campanhas** para otimizá-las?
- Apenas pelo Gerenciador de Anúncios
- Na plataforma de vendas, cruzando na mão
- Em planilhas e controles manuais
- Com Dashboards de BI e rastreamento integrados

**P6. Variável `investimento`**
> Quanto você investe em **Tráfego Pago** por mês?
- Menos de R$ 10 mil
- Entre R$ 10 mil e R$ 15 mil
- Entre R$ 15 mil e R$ 20 mil
- Entre R$ 20 mil e R$ 30 mil
- Entre R$ 30 mil e R$ 40 mil
- Entre R$ 40 mil e R$ 50 mil
- Entre R$ 50 mil e R$ 100 mil
- Mais de R$ 100 mil

---

## TELA 4: agendamento (igual para todos)

Balão 1
> {{nome}}, analisando suas respostas, o **Diagnóstico de Tráfego Gratuito** é o próximo passo certo para o seu funil.

Balão 2
> O próximo passo é escolher um horário disponível para nossa conversa.

Balão 3
> Como as vagas são limitadas, reserve um horário apenas se realmente puder comparecer.

Botão: **Escolher Dia e Hora** → abre o Calendly

---

## Link do Calendly (montagem)

Base: `https://calendly.com/eduardomezzavilla/diagnostico`

| Parâmetro | Valor |
|---|---|
| `name` | `{{nome}}` |
| `email` | `{{email}}` |
| `t2` | `{{whatsapp}}` (telefone com `+` codificado como `%2B`; o atual envia espaço no lugar do `+`) |
| `a1` | `{{funil}}` |
| `a2` | `{{ticket}}` |
| `a3` | `{{comercial}}` |
| `a4` | `{{trafego}}` |
| `a5` | `{{onde_olha}}` |
| `a6` | `{{investimento}}` |
| `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term` | Repassar os UTMs que chegaram na URL da página (hoje saem vazios) |

Todos os valores devem ir codificados (URL encode).

**Para o Calendly:** criar 6 perguntas personalizadas na ordem a1 a a6 (funil, ticket, comercial, tráfego, onde olha, investimento), para a qualificação chegar junto com o agendamento.

## Pendências para o Eduardo
- Confirmar que "Tenho poucas agendas essa semana" e "vagas são limitadas" refletem a agenda real (escassez só se for real).
