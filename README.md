# Automações da Barbearia — AGS Prime Tech

> **Status: protótipo, não está em produção.** Estes workflows rodam com dados
> fictícios ("Barbearia Modelo"), no Telegram de teste e com Google Sheets como
> banco. Não estão integrados ao site da barbearia, não atendem clientes reais
> e o agente ainda **não marca agendamentos sozinho** — a criação do agendamento
> de verdade na API é o passo que falta (ver "O que falta" abaixo).

## Workflows

| Arquivo | O que faz |
|---|---|
| `workflows/agente-agendamento-telegram.json` | Agente de IA (Groq) no Telegram que atende o cliente, coleta nome, telefone, serviço, profissional, data e horário, consulta profissionais e horários ocupados na API da barbearia, valida conflitos e registra a solicitação como **Pendente** numa planilha, após confirmação explícita do cliente. |
| `workflows/reativacao-inteligente-clientes.json` | Identifica clientes há 30+ dias sem visitar e gera (não envia) uma mensagem de WhatsApp sugerida, registrada para aprovação. |
| `workflows/pos-atendimento-inteligente.json` | Gera (não envia) mensagem personalizada para atendimentos concluídos, registrada para aprovação. Não coleta avaliação. |
| `workflows/monitoramento-avaliacoes.json` | Registra alerta numa aba separada quando a avaliação é ≤ 3. Ninguém coleta a nota hoje — o ciclo de avaliação não fecha. |

## O que o agente já integra de verdade (versão 2026-12-14)

- `GET https://ags-barbearia-api.onrender.com/api/profissionais` — lista de
  profissionais vem da API (o agente só usa quem está ativo).
- `GET https://ags-barbearia-api.onrender.com/api/horarios/ocupados?data=...&profissionalId=...`
  — horários ocupados vêm do Firestore, via API.
- Antes de registrar, o workflow cruza três fontes: horários ocupados da API,
  confirmações pendentes (30 min) e solicitações já registradas na planilha.
  Se houver conflito, avisa o cliente e não registra nada.
- A confirmação é protegida: resumo pendente salvo, expiração de 30 minutos,
  confirmação só vale com clienteConfirmou + dadosConferem + dentroDoPrazo.

## O que falta para o agente marcar sozinho

1. **Criar o agendamento na API.** Não existe nenhum nó POST no workflow.
   O endpoint existe — `POST /api/agendamentos` — mas exige autenticação
   (token de usuário Firebase) e o n8n não tem essa credencial. É preciso
   decidir a forma de autenticação do n8n (ex.: token de serviço/conta
   dedicada — nunca expor a chave no workflow) e só então adicionar o nó POST.
2. **Tratar o retorno da criação.** Sucesso (201) → avisar o cliente que está
   agendado e marcar a solicitação como confirmada; 409 `HORARIO_INDISPONIVEL`
   → oferecer outro horário (hoje o 409 só é evitado pela checagem prévia, que
   tem janela de corrida).
3. **Corrigir uma inconsistência do prompt.** O prompt exige o telefone do
   cliente, mas o esquema JSON de saída que ele mesmo define não inclui o campo
   `telefone`. A validação do workflow só deixa registrar quando há telefone
   válido — se o modelo seguir o esquema à risca, o registro nunca acontece.
   Adicionar `telefone` ao esquema de saída.
4. **Ligar o nó órfão.** `Validação | Horário disponível?` foi criado mas
   nunca foi ligado a nenhum outro nó (não recebe nem envia dados). Ou ligá-lo
   no fluxo, ou removê-lo.
5. **Ativar e testar.** O workflow está com `active: false`. Ativar só depois
   dos itens acima, e testar o fluxo completo com dados de teste.

## Como configurar (suas próprias credenciais e planilhas)

1. Importe os JSONs de `workflows/` no seu n8n.
2. Substitua todos os placeholders:
   - `SEU_ID_DA_PLANILHA` — o ID da sua planilha Google (uma por workflow,
     ou a mesma, conforme a aba indicada em cada nó).
   - `ID_DA_SUA_CREDENCIAL` — crie as credenciais no seu n8n e vincule:
     Google Sheets (OAuth2), Telegram (bot) e Groq (API).
3. Confira as abas das planilhas: `Agendamentos` e `ConfirmacoesPendentes`
   no workflow do agente; as demais usam as abas indicadas em cada nó.
4. Ajuste o catálogo de serviços e preços no prompt do agente para o
   catálogo real da barbearia (hoje ele traz a lista da "Barbearia Modelo").
5. Mantenha o workflow **inativo** até concluir os itens de "O que falta".

## Segurança

- Nenhum ID de planilha, token, chave ou ID de credencial real está nestes
  arquivos — todos foram substituídos por placeholders.
- Nunca versione credenciais, chaves de API, tokens do Telegram/Groq ou o
  conteúdo de planilhas com dados de clientes reais.
- O canal do cliente hoje é o Telegram de teste. Para clientes reais, o canal
  seria o WhatsApp (API oficial/provedor, com custo e aprovação de templates
  a avaliar) — não está implementado aqui.
