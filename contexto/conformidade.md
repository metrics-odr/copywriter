# Conformidade: o que não pode ir para o ar

> **Aviso:** o que está aqui combina regras que o Eduardo já escreveu em seus repositórios e conhecimento geral sobre CFM, Meta e WhatsApp, que **mudam com frequência**. Não é parecer jurídico. Itens marcados `[VALIDAR]` devem ser conferidos na fonte oficial ou com o responsável técnico do cliente antes de publicar. Quando o Eduardo confirmar ou corrigir algo, registrar aqui com data.

## 1. Clínicas e médicos (CFM)

Fonte do Eduardo: nota de conformidade em `agente-trafego-pago/docs/roteiros-videos-medicos.md` (Resolução CFM 2.336/2023 sobre publicidade médica) e regra "cada caso precisa de uma avaliação individual".

**Sempre**
- Identificar o médico com **nome, CRM/UF** (e RQE quando anunciar especialidade) `[VALIDAR]`.
- Usar a frase de proteção: **"Cada caso precisa de uma avaliação individual."**
- Falar de **avaliação, planejamento, segurança, estrutura, acompanhamento**. A promessa é o cuidado, não o resultado.
- Depoimento, vídeo de paciente e imagem de procedimento só com **autorização escrita** do paciente.

**Nunca** `[VALIDAR]`
- Garantir, prometer ou sugerir resultado ("você vai ficar com...", "resultado garantido", "perca X cm").
- Divulgar preço, promoção, desconto, parcelamento, sorteio ou "condição especial" em anúncio de procedimento.
- Sensacionalismo, comparação com outro profissional, "o melhor", "único", "o mais procurado".
- "Antes e depois" em anúncio sem validação do responsável da clínica. Foi usado em vídeos de follow-up por WhatsApp da clínica do Dr. Thiago, mas isso **não** autoriza uso em anúncio.
- Inventar credencial: número de procedimentos, anos de experiência, formação. Só o que o médico comprovar (o vídeo institucional da clínica cita números que **precisam ser comprováveis**).

### 1.1 Quando o público é o médico (B2B) (2026-12-01)
As regras da seção 1 protegem a **comunicação ao paciente**. Em e-mail, anúncio ou mensagem **escrita para médicos** (prospecção do serviço de tráfego do Eduardo, MedNexus, Império Médico), o público é o profissional. Nesses casos **não aplicar** alertas de CFM sobre o texto (ex.: "CRM não é seu número do Conselho!" foi aprovado sem ressalva pelo Eduardo). Continuam valendo: sem promessa garantida de resultado, prova real e autorizada (caso, print de dashboard de cliente), e as regras do Meta quando for anúncio. **Não inserir avisos de conformidade que o Eduardo já dispensou.**

## 2. Políticas de anúncio do Meta (resumo operacional) `[VALIDAR]`

- **Atributos pessoais:** não afirmar nem sugerir que você sabe algo sensível sobre a pessoa (saúde, condição física, finanças, endividamento, orientação). Evitar "Você está acima do peso?", "Sua gordura localizada te incomoda?" como afirmação direta ao leitor. Preferir descrever o tema em terceira pessoa ou como pergunta neutra ("Gordura localizada é uma das queixas mais comuns na consulta."). Esse é um ponto de risco real: os vídeos de follow-up da clínica usam "te incomoda?" **em WhatsApp, não em anúncio**.
- **Saúde e aparência:** sem imagem de antes e depois, sem resultado irrealista, sem foco em partes do corpo de forma depreciativa.
- **Promessa financeira:** sem "ganhe R$ X", sem garantia de renda, sem prova de ganhos inventada. Faturamento citado precisa ser **verídico e do próprio anunciante**.
- **Linguagem:** sem clickbait enganoso, sem "isso vai te chocar", sem pressão falsa.
- **Lead Ads e WhatsApp:** o texto deve refletir o que acontece depois do clique.

## 3. Infoproduto: promessa e renda

- **Nunca** prometer ou garantir resultado financeiro. A LP do Eduardo usa o aviso: *"Este produto não garante a obtenção de resultados. Qualquer referência ao desempenho de uma estratégia não deve ser interpretada como garantia de resultados."* Replicar em páginas de venda.
- Depoimento e resultado de aluno só real e autorizado, com a ressalva de que resultados variam.
- Escassez e bônus só se forem reais.
- **Saúde hormonal e emagrecimento** (Reset Hormonal): sem afirmação de cura, tratamento ou diagnóstico; sem promessa de perda de peso; sem "equilibre seus hormônios" como alegação terapêutica `[VALIDAR com cliente]`.
- Garantia (ex.: 7 dias): destacar e cumprir; é obrigação do CDC no online.

## 4. WhatsApp (Meta Business)

- **Opt-in** é obrigatório para enviar mensagens por template fora da janela de atendimento. Lead de formulário ou quem escreveu para o número tem opt-in implícito do contexto; lista comprada não.
- **Janela de 24 horas:** após a última mensagem do usuário, pode responder livremente. Fora dela, só template aprovado.
- **Categorias:** marketing (promoção, reengajamento, convite), utility (transacional), authentication. Categoria errada gera reclassificação, custo maior ou rejeição. Detalhes em `copy/whatsapp-utility.md` e `copy/whatsapp-marketing.md`.
- Dar saída fácil ("Responda SAIR para não receber mais mensagens") em sequências de marketing recorrentes.

## 5. E-mail e dados (LGPD)

- Link de descadastro funcionando em todo e-mail de marketing; remetente identificável.
- Base própria com consentimento. Não prometer o que o cadastro não entrega.
- Não usar dado de paciente ou comprador em exemplo de copy. Máscara de e-mail, nome fictício.

## 6. Checklist rápido (rodar antes de entregar)

- [ ] Alguma frase promete resultado, ganho ou prazo de resultado?
- [ ] Alguma frase afirma algo sobre a saúde, o corpo ou a finança da pessoa?
- [ ] Peça de clínica: tem nome e CRM, frase de avaliação individual, e **não** tem preço, promoção ou antes/depois?
- [ ] Número, credencial ou prova citada tem fonte (cliente, LP, documento)? Se não, `[CONFIRMAR]`.
- [ ] Escassez e bônus são reais?
- [ ] WhatsApp utility: passa no checklist de `copy/whatsapp-utility.md`?
- [ ] Idioma estrangeiro: veio com tradução em português?
