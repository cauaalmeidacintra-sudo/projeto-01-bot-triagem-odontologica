# Projeto 01 — Bot de Triagem Odontológica

> Automação de atendimento inicial para clínicas odontológicas via Telegram, com triagem inteligente por IA.

---

## Problema

Clínicas odontológicas perdem tempo de recepcionistas respondendo as mesmas perguntas repetidamente: tipos de plano aceito, disponibilidade de horário, valores de procedimentos. Fora do horário comercial, o atendimento simplesmente para — e leads se perdem.

## Solução

Bot no Telegram que atende pacientes 24/7, faz triagem automática das dúvidas mais comuns com linguagem natural (via Gemini 2.5 Flash) e, quando necessário, escalona para a recepcionista com o contexto já resumido.

## Stack

- **n8n** — orquestração do fluxo
- **Telegram Bot API** — canal de comunicação
- **Google Gemini 2.5 Flash** — processamento de linguagem natural
- **Google Sheets** — registro dos atendimentos

## Como Funciona

```
Paciente envia mensagem no Telegram
        ↓
n8n recebe via webhook
        ↓
Gemini classifica a intenção
(agendamento / dúvida / urgência / outro)
        ↓
    ┌───┴───┐
Resposta      Escalonamento
automática    para recepcionista
    └───┬───┘
        ↓
Registro no Google Sheets
```

## Resultado (dados fictícios — Clínica Bem Estar Odonto)

| Métrica | Antes | Depois |
|---------|-------|--------|
| Tempo médio de resposta inicial | 4h | < 1 min |
| Atendimentos fora do horário | 0% | 100% |
| Perguntas repetitivas respondidas automaticamente | 0% | ~70% |

## Portfólio Completo

Documentação detalhada com arquitetura, prints e seção de piloto disponível em:  
[Notion — Projeto 01](https://www.notion.so/84aea53e10f7458799bc20e79a886bca)

## Sobre

Desenvolvido por **Cauã Almeida** — Automação de processos para pequenas empresas.  
Ribeirão Preto/SP · [LinkedIn](https://linkedin.com/in/cauaalmeidacintra) · cauaalmeidacintra@gmail.com
