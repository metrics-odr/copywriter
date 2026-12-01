# Eduardo Mezzavilla e o Método ODR

Fonte: repositório `lp-metodo-odr` (landing page publicada) e `CLAUDE.md` do agente de tráfego. Levantado em 2026-12-01.

## 1. Quem é

Gestor de tráfego sênior. Engenharia Química (UFPE). Trabalha com tráfego pago, rastreamento, automações e Business Intelligence **desde 2020**. Já geriu **mais de R$ 20 milhões em mídia** (dado da LP). Opera cerca de 50 contas de anúncios no Meta Ads. Foco em **infoprodutos** (VSL, lançamento, high ticket) e **clínicas médicas**. Tem site e blog pessoal com conteúdo técnico (por exemplo, setup de rastreamento server-side).

Constrói para si e para os clientes a mesma estrutura de dados: planilhas centrais, nomenclatura de campanha, UTMs, automações (n8n, Make), dashboards (GitHub Pages) e análise por IA.

## 2. Produto: Método ODR (Otimização com Dados Reais)

| Item | Valor |
|---|---|
| Formato | Treinamento em vídeo-aulas, 7 módulos, com modelos e bônus |
| Público | Gestores de tráfego que atendem mais de um cliente; agências; infoprodutores que querem saber de onde vêm os melhores leads e vendas; funis com qualificação (MQL, check-in) |
| Não é para | Quem busca só "estratégia de criativo"; quem quer ferramenta pronta sem implementar; quem nunca trabalhou com campanha, lead ou métrica |
| Preço | De R$ 697 por **12x de R$ 41,06** ou **R$ 397 à vista** |
| Garantia | Incondicional de 7 dias |
| Checkout | Kiwify |
| Upsell | Mentoria ODR (página de oferta após a compra: acompanhamento direto, conteúdos exclusivos, condição especial só na página) |
| Aviso legal | "Este produto não garante a obtenção de resultados." |

**Módulos:** 1 Introdução · 2 Planilhas Centrais · 3 Padrões de Nomenclatura · 4 Configuração de UTMs · 5 Automações · 6 Data Studio · 7 Dashboards com IA.

**Bônus:** modelos de planilha (lançamento clássico, lançamento pago, VSL, high ticket); modelos de relatório em Data Studio; modelos de relatório com IA (via GitHub); planilha geradora de UTM; planilha geradora de nomenclatura; aula de como ligar uma IA para analisar o funil.

## 3. A tese central (usar como big idea)

> O gerenciador de anúncios não sabe quem realmente comprou. Ele só sabe quem o pixel achou que comprou.

Argumentos de apoio, todos extraídos da LP:
- O pixel duplica conversão, erra atribuição entre dispositivos, não diferencia lead curioso de MQL e não sabe quem virou venda depois do checkout.
- **Prova central:** mesmo conjunto de anúncios, **CPA R$ 291 no Meta e R$ 680 com dado real**. Quem otimiza só pelo gerenciador corta o conjunto errado e escala o errado.
- Dores do gestor: relatório manual todo mês; não saber responder "por que o CAC subiu?"; escalar campanha que gera lead curioso; anúncio saturando porque não olha CPL/CAC real por anúncio; muito trabalho com poucos clientes.
- Diferencial: não é visualizar métrica bonita, é **conectar o anúncio ao resultado real e transformar em decisão**; a IA devolve o que **escalar, otimizar, cortar e observar**, com o motivo. A decisão e a execução continuam sendo do gestor.
- Perguntas que o método responde: qual anúncio trouxe mais MQL (não só lead); qual campanha gerou mais check-in; qual é o CAC e o ROAS real; onde está o gargalo do funil.

## 4. Estrutura da LP atual (13 seções) como modelo de página

1. Hero: kicker "Exclusivo para Gestores de Tráfego" + promessa + o que o método faz + CTA + 3 selos ("Não precisa saber programar", "Não precisa dominar BI", "Implementação guiada")
2. Consciência: a tese + print do CPA R$ 291 × R$ 680 + CTA
3. Dia a dia: 5 dores + virada + CTA
4. Apresentação do método + o sistema que você constrói + perguntas que responde + CTA
5. Módulos (7) + aula real + CTA
6. Diferencial: agente de IA + print do briefing + CTA
7. Autoridade: foto, história, número
8. Para quem é e para quem não é
9. Bônus
10. Oferta: preço ancorado, 12x, empilhamento, garantia, CTA
11. Garantia de 7 dias + CTA
12. FAQ (7 perguntas) + CTA
13. Última chamada: dois caminhos (confiar no gerenciador ou otimizar com dado real) + CTA

CTAs usados (referência de estilo): "Quero Otimizar com Dados Reais", "Quero Parar de Otimizar no Escuro", "Quero Sair Dessa Rotina", "Quero Construir Meu Dashboard", "Quero Acesso aos 7 Módulos", "Quero Esse Nível de Clareza no Meu Funil", "Quero Aprender Com Essa Estrutura", "Esse Método é Pra Mim", "Quero Todos os Bônus", "Garantir Minha Vaga", "Quero Testar Sem Risco", "Ainda Tenho Dúvidas — Quero Garantir Minha Vaga Mesmo Assim".

## 5. Como escrever para vender o ODR

- **Público:** gestor de tráfego. Fala de CAC, MQL, ROAS, UTM sem explicar o que é.
- **Gancho forte:** a discrepância de números (R$ 291 × R$ 680), a pergunta do cliente sem resposta, o relatório manual de fim de mês.
- **Prova:** a própria operação do Eduardo (o mesmo dashboard que ele usa nos clientes), aula real, print da IA. Evitar depoimento inventado: **a página ainda não tem depoimentos** (a pasta de uploads cita "depoimentos que ainda não existem").
- **Objeções reais já mapeadas (FAQ):** já tenho pixel; preciso programar; serve para Google; já uso planilha ou Data Studio; poucos leads; a IA otimiza sozinha; tem garantia de resultado.
- **Rastreamento de origem:** os CTAs da LP repassam UTMs, fbclid e dados de lead ao checkout. Em anúncios para a LP, usar UTMs padronizadas (ver `contexto/funis.md`).
- **Segmentação por funil:** a LP do ODR é o único produto próprio com funil de página. Não há VSL, e-mail ou WhatsApp do ODR registrados: pendência.
