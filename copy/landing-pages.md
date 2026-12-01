# Landing pages e páginas

Regra do Eduardo: **páginas claras, persuasivas, com CTA em todas as dobras e fluxo lógico.** Estruturas por tipo de página: skill `copy-pagina`.

## 1. Princípios

1. **Uma página, um objetivo, uma ação.** Todos os CTAs levam à mesma ação.
2. **CTA em toda dobra** (cada seção termina com botão). Texto do CTA em 1ª pessoa e específico ("Quero Otimizar com Dados Reais", "Quero ver se me qualifico"). Barra fixa de CTA no mobile depois do hero.
3. **Fluxo lógico:** a ordem responde, na sequência, às perguntas que a pessoa faz: *O que é isto? É para mim? Por que acreditar? Como funciona? O que eu levo? Quanto custa e qual é o risco? E se eu tiver dúvida?*
4. **Mobile-first:** 90%+ do tráfego é Meta mobile. Hero com título, subtítulo e CTA visíveis sem rolar em 375×667. Frases curtas, blocos de até 3 linhas.
5. **Mensagem igual ao anúncio** (continuidade de promessa). Se o anúncio fala de X, o título fala de X.
6. **Dizer para quem é e para quem não é** (filtra e aumenta confiança). Padrão da LP do ODR.
7. **Honestidade legal:** sem promessa de resultado; aviso de ausência de garantia de resultados quando for infoproduto; garantia real destacada.
8. **Prova visual descrita** (print, aula real, dashboard) em vez de adjetivo.

## 2. Estrutura-base (venda de infoproduto / produto de ticket médio)

| # | Dobra | Conteúdo | CTA |
|---|---|---|---|
| 1 | **Hero** | Kicker (para quem) + Título (promessa/ideia central) + Subtítulo (mecanismo) + CTA + 3 selos que derrubam objeção | Sim |
| 2 | **Problema / consciência** | A verdade incômoda; prova numérica; agitar o custo de continuar | Sim |
| 3 | **Dia a dia / dores** | 4 a 6 situações reconhecíveis; virada "você não precisa de X, você precisa de Y" | Sim |
| 4 | **Solução / método** | Nome, o que é, o que você constrói; perguntas que responde | Sim |
| 5 | **Conteúdo / módulos** | Lista concreta; aula real; entregáveis | Sim |
| 6 | **Diferencial** | Por que não é "mais um"; mecanismo único | Sim |
| 7 | **Autoridade** | Foto, história curta, número verificável | Sim |
| 8 | **Para quem é / não é** | Duas listas | Sim |
| 9 | **Bônus** | Itens concretos | Sim |
| 10 | **Oferta** | Âncora, preço, parcela, empilhamento, garantia, CTA principal | **Sim** |
| 11 | **Garantia** | Prazo, como funciona, tom sem burocracia | Sim |
| 12 | **FAQ** | 6–8 objeções reais | Sim |
| 13 | **Última chamada** | Dois caminhos (continuar como está × mudar) + CTA final | Sim |
| – | Rodapé | Aviso legal, contato, política | – |

Referência real: a LP do Método ODR segue esta estrutura (ver `contexto/eduardo-e-metodo-odr.md`).

## 3. Outros tipos de página

**Captura de lead:** título com benefício + para quem + 3 bullets + formulário curto (nome, e-mail, WhatsApp; no MQL, 1 pergunta de qualificação) + prova + CTA. Curta. Segunda tela: agradecimento com próximo passo.
**Aplicação / sessão estratégica (high ticket):** promessa + critérios de quem pode aplicar + o que acontece depois + formulário com perguntas de qualificação (renda, momento) + agenda. Tom de convite seletivo.
**Página de WhatsApp (botão):** promessa curta + o que vai acontecer ao clicar + botão "Chamar no WhatsApp" com mensagem pré-preenchida + prova.
**Página de evento presencial:** nome, data, local, para quem, programação, o que se leva, perfil exigido, formulário, vagas reais.
**Página de VSL:** headline + vídeo + botão de compra **que aparece no momento da oferta** + garantia + FAQ curto. Ver `vsl.md`.
**Página de obrigado:** confirma, diz o próximo passo único (entrar no grupo, agendar, assistir), reforça expectativa.
**Página de upsell:** reconhece a compra, oferta única, benefício, prazo da condição, botão sim e "Não, vou avançar sozinho".
**Página de clínica:** quem é o médico (nome, CRM), estrutura, como é a avaliação, FAQ, agendar por WhatsApp. Sem preço, sem antes/depois, sem promessa.

## 4. Como escrever cada elemento

- **Título:** afirma uma ideia, não descreve a empresa. Fórmulas: *Resultado desejado + sem a dor principal*; *Descubra [revelação]*; *Para [perfil] que querem [objetivo]*. Até ~14 palavras.
- **Subtítulo:** o mecanismo em 1–2 frases.
- **Bullets de benefício:** benefício + prova ou especificidade, não só característica.
- **Seção de dores:** situações, não adjetivos; 2ª pessoa.
- **Oferta:** âncora (preço cheio), preço, parcelamento, o que inclui, garantia, **dado de risco reverso**, botão.
- **FAQ:** pergunta como a pessoa fala; resposta em 1–3 frases; a mais difícil primeiro ou perto da oferta.
- **Escassez/urgência:** só real (data, lote, turma).

## 5. Entrega (formato que serve ao Converte.Page / Elementor)

O repositório `webdesigner` (Converte.Page) lê a copy e identifica headline, texto de apoio, benefícios e CTA. Entregar com marcações claras:

```
## DOBRA 1 — HERO
KICKER: ...
H1: ...
H2: ...
BULLETS (selos): ...
CTA: ...
NOTA VISUAL: (imagem/print desejado)

## DOBRA 2 — ...
```
Entregar também: **título da aba/SEO (60 caracteres)**, **meta description (155)**, **og:title/description**, lista de **CTAs com texto**, **notas de rastreio** (eventos nos CTAs, UTM) e **avisos legais**.

## 6. Checklist

- [ ] Promessa do hero = promessa do anúncio?
- [ ] Hero legível sem rolar no celular?
- [ ] Toda dobra tem CTA e todos levam à mesma ação?
- [ ] Ordem das dobras responde às perguntas na ordem natural?
- [ ] Há "para quem é e não é"?
- [ ] Garantia e FAQ presentes quando há compra?
- [ ] Aviso legal conforme `conformidade.md`?
- [ ] Prova tem fonte; nada inventado?
