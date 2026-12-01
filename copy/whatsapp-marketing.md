# WhatsApp de marketing

Para mensagens que **promovem, reengajam, convidam ou vendem**. Mensagens transacionais (confirmação, lembrete, acesso) são outra categoria: ver `whatsapp-utility.md`. Estruturas: skill `copy-whatsapp-marketing`.

## 1. Princípios

1. **WhatsApp é conversa, não folheto.** Escrever como uma pessoa escreve para outra. Curto, direto, uma pergunta no fim.
2. **Uma mensagem, um objetivo, um CTA.**
3. **O objetivo da primeira mensagem é gerar resposta** (abre a janela de 24 h onde se pode falar livremente), não explicar tudo.
4. **Pessoa antes de empresa:** quem está falando, de onde, por que agora.
5. Tamanho: **2 a 5 linhas, ~200–450 caracteres**. Mais que isso só com áudio, vídeo ou quando a pessoa já está em conversa.
6. Emojis: leves e coerentes com o cliente. Clínica: 😊 ✨ 💗 com moderação. Cliente B2B ou do Eduardo: nenhum ou raro.
7. Nunca prometer resultado, preço ou condição que o cliente não confirmou.
8. Saída fácil em sequência recorrente: "Se preferir não receber, é só responder SAIR."

## 2. Regras de plataforma (template de marketing)

`[VALIDAR com a documentação atual da Meta]`
- Fora da janela de 24 h, só **template aprovado**. Categoria **marketing** vale para promoção, reengajamento, convite, venda e qualquer conteúdo promocional.
- Template precisa de **exemplo de variáveis**. Variáveis `{{1}}`, `{{2}}`: não começar nem terminar o texto com variável; não deixar variáveis coladas; ter texto suficiente em volta.
- Cabeçalho (texto, imagem, vídeo, documento), corpo (até ~1024 caracteres), rodapé curto, até 3 botões de resposta rápida ou botões de link/telefone.
- **Reengajamento de lead que preencheu formulário e não conversou é marketing**, não utility (ex.: template de recuperação do MedNexus, categoria marketing, sem variáveis).
- Respeitar opt-in. Lista comprada não.
- Nome do template em minúsculas e underscore: `recuperacao_mql_especialidade_v2`. Versionar (`_v2`).

## 3. Estrutura de mensagem que converte

```
[1 Abertura: quem sou + contexto de relevância]
[2 Gancho: motivo específico para a pessoa responder]
[3 Pergunta ou CTA de 1 passo]
```

**Modelos**
- **Recuperação de lead (3 minutos):** "Oi, [nome]! Aqui é a [pessoa] da [marca]. Vi que você deixou seu contato pra [benefício específico]. Posso te ajudar a [próximo passo]? Me conta [pergunta fácil]." (template sem variável: trocar nome por saudação genérica).
- **Follow-up com valor:** "Oi, [nome]! Separei [material/vídeo] sobre [tema da queixa dele]. Quer que eu te envie?"
- **Reativação:** "Faz um tempo que a gente não se fala. [Novidade real]. Faz sentido retomarmos?"
- **Convite (evento, aula):** "[Nome], dia [data] às [hora] vai ter [evento] em [local/online] para [perfil]. Posso reservar sua vaga?"
- **Fechamento:** "[Nome], sua vaga em [oferta] fecha [prazo real]. Quer que eu te mande o link para garantir?"

## 4. Cadência (exemplo para lead que não respondeu)

| Momento | Objetivo | Conteúdo |
|---|---|---|
| 3 min | Recuperar | Pergunta aberta sobre a queixa/objetivo |
| D+1 | Valor | Material ou prova relacionada à queixa |
| D+3 | Prova | Caso, vídeo do especialista, resultado autorizado |
| D+8 | Plano | Convite para transformar o objetivo em plano / agendar |
| D+13 | Outra porta | Segunda especialidade, outro produto, outro horário |
| D+21 | Despedida | "Posso encerrar por aqui?" (gera resposta pelo princípio da perda) |

Referência real (clínica Dr. Thiago): 1º contato com pergunta de queixa; ~8 dias com vídeo do médico; ~13 dias com outra especialidade. Intervalos exatos pendentes.

## 5. Por segmento

- **Clínica:** nome do atendente + clínica, pergunta de queixa, avaliação individual, sem preço/promessa. Convite para agendar **avaliação**.
- **Médicos (MedNexus, Império):** colega, objetivo e dado ("quantas consultas particulares você faz por semana?").
- **High ticket / Sessão Estratégica:** pergunta de qualificação leve + convite para a conversa; deixar claro o formato (30 min, vídeo).
- **Evento:** data, local, perfil, link de confirmação (a confirmação em si é utility).
- **E-commerce:** carrinho abandonado com benefício e frete, sem pressão falsa.

## 6. Entrega

Para cada mensagem: `Texto` + `Categoria sugerida (marketing)` + `Variáveis e exemplos` + `Botões` + `Gatilho/momento`. Informar contagem de caracteres. Em sequência, entregar a tabela de cadência.

## 7. Checklist

- [ ] Cabe em 2–5 linhas e termina com pergunta ou CTA de um passo?
- [ ] Soa como uma pessoa, sem "prezado cliente"?
- [ ] Zero promessa de resultado/preço proibido?
- [ ] Não parece utility disfarçado (se for transacional, usar `whatsapp-utility.md`)?
- [ ] Variáveis com exemplo e não nas pontas?
- [ ] Saída de recebimento em sequência recorrente?
