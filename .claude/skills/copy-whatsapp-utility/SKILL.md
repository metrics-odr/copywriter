---
name: copy-whatsapp-utility
description: Escrever templates de WhatsApp na categoria utility (confirmação de agendamento ou inscrição, lembrete de consulta, evento ou reunião, entrega de acesso, status de pedido) com máxima chance de aprovação e sem reclassificação para marketing. Usar sempre que a mensagem for transacional.
---

# Skill: WhatsApp utility (aprovação)

## Antes de escrever (obrigatório)
Executar `.claude/skills/copy-preflight/SKILL.md`; ler `copy/whatsapp-utility.md` por inteiro e `.claude/skills/copy-whatsapp-utility/estruturas.md`.

## Fluxo
1. Confirmar que existe **ação do usuário** que gera a mensagem e **dado concreto** a informar.
2. Escolher o modelo em `estruturas.md`; escrever em tom **neutro e informativo**.
3. **Zero persuasão**: não usar gatilhos mentais. Remover qualquer palavra promocional.
4. Variáveis: `{{1}}...`, **fora das pontas e não coladas**, com **exemplos reais**.
5. Rodar o checklist de aprovação e classificar o **risco de reclassificação**.
6. Se o Eduardo quiser vender junto, **separar em dois templates** (utility + marketing).
7. Entregar: nome, categoria, idioma, corpo, exemplos, botões, gatilho, risco.

## Regras
- Uma função por template.
- Link só do domínio do negócio.
- Se não passar no teste das 3 perguntas, **é marketing**: usar `copy-whatsapp-marketing`.
