# Luma Chat (produto próprio do Eduardo)

> Só fatos com fonte. Fonte: repositório `metrics-odr/luma-chat` (README, `docs/produto/*`, `docs/guia-de-uso/*`, `docs/decisoes/*`, CHANGELOG e código), lido em 2026-12-08. Sem IDs, telefones, tokens ou dados de cliente.

Atualizado em 2026-12-08.

## 1. Resumo
| Item | Valor |
|---|---|
| Segmento | SaaS de atendimento, CRM (kanban) e automação para WhatsApp pela **API oficial da Meta (Cloud API)** |
| Dono | Eduardo Mezzavilla. Começou como uso interno; abre para clientes depois |
| Estágio | **MVP em construção** (CHANGELOG 0.x, sem versões numeradas). App no ar; evolui várias vezes por semana |
| Preço | **Sem cobrança no MVP ("tudo liberado")**: sem plano, sem limite de contatos, conversas ou números, sem gateway de pagamento. Planos previstos: Básico, Médio e Completo (sem valores). A Meta cobra pela API na conta de WhatsApp Business do cliente; o Luma não intermedeia |
| Canais | **Só WhatsApp oficial** (ADR 0003). Sem Instagram, Messenger, Telegram |
| Identidade | Logo com balão violeta em degradê + "LUMA" índigo escuro + "CHAT" violeta. Cor de marca `#6d4aff` (escuro `#7d5fff`), fundo `#f6f6f9`, texto `#16161d`, tema claro e escuro. Arquivos em `public/brand/` do repositório |

## 2. Público (inferido; confirmar com o Eduardo)
- Quem vende pelo WhatsApp com lead de anúncio (Click-to-WhatsApp), formulário ou indicação: infoprodutores, serviços, clínicas, negócios locais.
- Papéis no produto: dono/administrador, gerente, atendente.
- Dores que o produto resolve: conversa sem etapa nem responsável, follow-up de memória, disparo sem segmentação, origem do anúncio perdida, várias ferramentas coladas (atendimento, disparo, CRM, planilha).
- Referências de uso do Eduardo (ADRs): Kommo ("Automatize" por etapa), ManyChat (fluxo depois do template), ActiveCampaign (tags). Não citar essas marcas em copy sem ele autorizar.

## 3. O que o produto faz hoje (fonte: mapa funcional de 06/12/2026 + código)
| Área | Pode afirmar | Cuidado |
|---|---|---|
| Caixa de entrada | Receber e enviar texto, áudio, imagem e documento; abas Abertas/Pendentes/Resolvidas; nota interna; assumir conversa (pausa a automação por 1 h); template pela conversa; janela de 24 h com bloqueio de texto livre | Atualiza a cada **8 s** (polling). **Não dizer "tempo real"** (a tela de login do app diz; está desalinhado) |
| Coexistência | Usar o mesmo número no app WhatsApp Business do celular e no Luma; mensagem enviada pelo celular aparece como "pelo celular"; histórico (até 6 meses) e contatos do app pedidos na conexão | ADR 0015 diz "falta provar com número real"; a ajuda tem prints de conexão real. Meta: app 2.24.17+, abrir ao menos a cada ~14 dias, sem grupos. Pode exigir Tech Provider (dúvida aberta no ADR) |
| Conectar | Botão "Conectar com a Meta" (Embedded Signup) ou colar IDs/token; cada cliente usa o **próprio app da Meta**; guia clique a clique com prints | **Exige criar app na Meta** (atrito real). Não prometer "conecta em 5 minutos" |
| Funil (CRM) | Kanban, vários funis, etapas editáveis (tipo Agendamento/Ganho/Perda com dado obrigatório), motivos de perda, tela do negócio, importar CSV, **mensagem nova de contato sem card aberto cria card na 1ª etapa** | Distribuição de leads por % e por tag existe, mas depende de ter mais de um membro |
| Contatos | Tags com histórico (remover não apaga), listas, campos personalizados com grupos, Instagram, histórico de ações, opt-in/opt-out | Importar planilha, mesclar duplicados e botão LGPD de anonimização: planejados |
| Origem do lead | Anúncio Click-to-WhatsApp grava `ctwa_clid`, id do anúncio e URL de origem; UTMs, fbc, fbp, fbclid etc. na ficha; webhook de entrada com mapeamento por campo | **Não envia conversão à Meta** (planejado). Dá para o cliente fazer via webhook de saída + n8n/Make |
| Gatilhos do funil | Por etapa: ao criar/mover/ficar parado há X tempo; ação: webhook de saída assinado (com `contact.tracking`), adicionar/remover tag, iniciar automação | Iniciar automação exige automação ativa e contato com conversa |
| Automações | Editor visual em grafo; palavra-chave inicia fluxo (código chama `startKeywordAutomations`); blocos que executam: mensagem (texto, até 3 botões, link, template), esperar, esperar até, horário, etiqueta, opt-out, chamar atendente, alterar dado, randomizador, fim | O mapa funcional diz "só roda como fluxo de transmissão" mas o código já inicia por palavra-chave e por gatilho de etapa. **Confirmar em produção.** Perguntar, mover no funil, condição, webhook: o mapa diz que o motor ainda não executa |
| Templates | Criar, enviar para aprovação da Meta, sincronizar status, variáveis nomeadas, imagem/vídeo/PDF no cabeçalho, pastas | Botão de telefone e código de cópia: planejados |
| Transmissões | Público por lista e tags (incluir todas / excluir qualquer), agendar, fila de 10 em 10, relatório de enviadas/entregues/lidas/falhas, fluxo depois do template (cada botão leva a um caminho) | Opt-in padrão é "autorizado até pedir opt-out" (decisão do Eduardo, 06/12/2026); o cliente responde pela autorização |
| Integrações | Webhook de entrada (passo a passo, teste, mapeamento) e de saída com assinatura HMAC e reenvio (1 min, 5 min, 30 min, 2 h); chaves de API geradas | **API pública que usa as chaves: planejada** |
| Segurança | Isolamento por conta com RLS no banco; tokens e chaves criptografados (AES-256-GCM); páginas de privacidade, termos e exclusão de dados | Não prometer certificação |
| IA | **Não existe ainda** (agente com chave do próprio provedor, repasse para humano: planejado) | Não vender como disponível |
| Equipe | Equipe aparece só em lista de leitura | **Convidar atendentes: planejado.** Não prometer "time inteiro respondendo" |
| Várias empresas por usuário | Modelo permite; tela usa a primeira conta, sem seletor | Não prometer para agência |

## 4. Prova e autoridade (fontes)
- Eduardo: Engenharia Química (UFPE), tráfego/rastreamento/automação desde 2020, mais de R$ 20 milhões em mídia (dados da LP do Método ODR; ver `contexto/eduardo-e-metodo-odr.md`).
- Usuários, depoimentos e números de uso do Luma: **nenhum registrado**. Não inventar.

## 5. Voz
A do Eduardo (ver `contexto/tom-de-voz.md`): direto, específico, honesto sobre limites, sem guru. Para SaaS, trocar "método" por "ferramenta" e mostrar tela real no lugar de adjetivo.

## 6. Regras específicas
- Dados em qualquer print ou mockup: **fictícios**. Nunca contatos, conversas, tokens, IDs de WABA/app ou números reais de clientes.
- Não usar o logotipo oficial do WhatsApp como marca do Luma; incluir aviso de que não é afiliado à Meta.
- Não citar Kommo, ManyChat ou ActiveCampaign por nome sem autorização.
- Escassez e bônus: nenhum real hoje. Não criar.

## 7. Decisões do Eduardo (2026-12-08)
- Ação da página: **lista de espera**. Nenhum preço ou plano em peça pública.
- **Equipe de atendentes: sim** (convite de membros ainda planejado no app; entregar antes de liberar o acesso).
- Público: todos que precisam de CRM e API oficial do WhatsApp, sem segmento exclusivo.
- Automações e transmissões: tratar como funcionando.
- Coexistência provada com número real. Não gerar objeção: não mencionar Tech Provider; conexão apresentada como guiada.
- Sem vídeo, sem foto, sem prova social. Sem IA e sem API pública em peça pública. Sem citar concorrentes.
- Rodapé sem e-mail, razão social, CNPJ. Botões **sem** parâmetros de URL (decisão final, 2026-12-08; SUPERADO o repasse de UTM).
- Texto de login do app: não alterar.
SUPERADO (2026-12-08): "criar conta direto", "sem cobrança no lançamento" como argumento e "IA no plano" (itens da primeira versão da página).

## 7.1 Pendências
Texto do botão x tela de login (opção A ou B). Convite de atendentes: Eduardo disse que não é problema (2026-12-08), a página mantém a promessa de equipe.

## 8. Histórico
- 2026-12-08: arquivo criado a partir da leitura do repositório `luma-chat` para a página de vendas.
