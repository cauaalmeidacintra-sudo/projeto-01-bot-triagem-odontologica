# Arquitetura Técnica — Projeto 01

## Fluxo n8n

### Nós utilizados

| Nó | Tipo | Função |
|----|------|--------|
| Webhook | Trigger | Recebe mensagens do Telegram |
| Gemini Chat | AI | Classifica intenção e gera resposta |
| IF | Lógica | Separa fluxo: resposta automática vs. escalonamento |
| Telegram Send | Action | Envia resposta ao paciente |
| Google Sheets | Action | Registra atendimento com timestamp e intenção |

### Prompt do Gemini (resumido)

O bot recebe o contexto da clínica (especialidades, planos aceitos, horários) como system prompt e responde exclusivamente com informações da clínica. Perguntas fora do escopo são redirecionadas para a recepcionista.

## Configuração do Webhook Telegram

```
POST https://api.telegram.org/bot{TOKEN}/setWebhook
{
  "url": "https://seu-n8n.railway.app/webhook/triagem-odonto"
}
```

## Variáveis de Ambiente Necessárias

```env
TELEGRAM_BOT_TOKEN=          # Token do BotFather
GEMINI_API_KEY=              # Google AI Studio
GOOGLE_SHEETS_CREDENTIALS=  # JSON da service account
SPREADSHEET_ID=              # ID da planilha de registros
```

> Nenhuma dessas variáveis está neste repositório. Use sempre .env local ou variáveis do Railway.
