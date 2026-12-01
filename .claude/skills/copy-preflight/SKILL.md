---
name: copy-preflight
description: Passo obrigatório antes de escrever QUALQUER peça de copy (anúncio, WhatsApp, e-mail, página, VSL, legenda, Google Search). Lista os documentos-chave do projeto que devem ser lidos e a checagem final, para não esquecer nenhuma informação importante do cliente, do funil, do tom de voz ou da conformidade.
---

# Pré-checagem obrigatória da copy

**Regra do Eduardo:** sempre que ele pedir uma peça, consultar os documentos-chave do projeto antes de escrever, para não deixar de usar nenhuma informação importante. Esta skill é a lista oficial. Todas as skills de canal começam por ela.

## 1. Documentos-chave (ler nesta ordem)

| # | Documento | Para quê |
|---|---|---|
| 1 | `CLAUDE.md` | Regras de ouro, formato de entrega, protocolo de atualização, privacidade |
| 2 | `contexto/tom-de-voz.md` | Voz do Eduardo e do segmento; fazer/não fazer; exemplos aprovados |
| 3 | `contexto/funis.md` | Tipo de funil, etapa, métricas, siglas, nomenclatura, UTM |
| 4 | `contexto/clientes/<cliente>.md` (ou `outros.md`; `eduardo-e-metodo-odr.md` para o produto próprio) | Oferta, público, regras específicas, provas, pendências |
| 5 | `contexto/conformidade.md` | O que não pode ir ao ar (CFM, Meta, renda, saúde, WhatsApp, LGPD) |
| 6 | `copy/<canal>.md` | Instruções precisas do canal |
| 7 | `.claude/skills/<skill-do-canal>/estruturas.md` | Estruturas que convertem para o canal |
| 8 | `.claude/skills/persuasao/` (SKILL, gatilhos, armas, frameworks) | Escolher ângulo, gatilho, prova e estrutura |
| 9 | `contexto/lacunas-e-perguntas.md` | Saber o que **não** sei sobre o cliente (para marcar `[CONFIRMAR]`) |

Se algum arquivo do cliente não existir, usar `contexto/clientes/_modelo.md` e dizer ao Eduardo o que faltou.

## 2. Resumo mental antes de redigir (responder em silêncio)

1. Quem fala e com quem? (voz + público + nível de consciência)
2. Qual funil, etapa e temperatura? O que vem antes e depois da peça?
3. Qual é a **única** ação desejada?
4. Qual é a big idea / ângulo em uma frase?
5. Qual gatilho principal e qual prova real eu tenho?
6. O que **não** posso dizer (conformidade) e o que **não sei** (`[CONFIRMAR]`)?
7. Que métrica essa peça move (CTR, CR, MQL, AGD, resposta, venda)?

## 3. Regras de uso de informação do projeto

- **Usar** todo dado relevante já levantado (oferta, preço quando confirmado, garantia, público, restrições, persona de atendimento, nomenclatura, mensagem pré-preenchida).
- **Não inventar** o que não está nos documentos. Marcar `[CONFIRMAR: ...]`.
- **Respeitar** regras específicas do cliente (ex.: mensagem pré-preenchida do Dr. Thiago; sem preço em títulos do Google; tradução em português; não afirmar alergia/asma no Made in Colors).
- **Comparar com exemplos aprovados** do canal, se houver.

## 4. Fechamento (sempre incluir ao entregar)

Terminar a resposta com uma linha:
`Consultei: <lista curta dos arquivos usados> | Pendências: <[CONFIRMAR] principais>`
e a **checagem de conformidade** (2 a 5 linhas). Se o Eduardo corrigir algo, aplicar o protocolo de atualização de `CLAUDE.md` seção 5.
