# Monitor Financeiro Inteligente

Automacao desenvolvida com **Make** + **Google Gemini** que monitora lancamentos financeiros e contas a pagar/receber, gerando relatorios mensais automaticos e alertas de vencimento escalonados por nivel de urgencia.

> Projeto de portfolio — curso de Inteligencia Artificial e Automacao Digital | UNIFECAF + Rocketseat

---

## Sobre o projeto

Gestores financeiros perdem tempo consolidando dados manualmente e muitas vezes so descobrem um vencimento quando ja passou. Este sistema resolve os dois problemas: entrega um relatorio executivo no primeiro dia de cada mes e avisa automaticamente sobre vencimentos com antecedencia, com tom diferente conforme a urgencia.

---

## Funcionalidades

### Fluxo 1 — Relatorio Mensal

- Roda automaticamente no **dia 1 de cada mes as 08h**
- Le todos os lancamentos do mes anterior na planilha
- Gemini analisa os dados e identifica totais, saldo, maior categoria de despesa e anomalias
- Gera ate 3 recomendacoes praticas para o proximo mes
- Classifica o mes como `normal`, `atencao` ou `critico`
- Envia e-mail com relatorio completo ao gestor
- Grava historico de relatorios na planilha

### Fluxo 2 — Alertas de Vencimento

- Roda **todo dia as 08h**
- Le apenas contas com status `pendente`
- Calcula automaticamente quantos dias faltam para cada vencimento
- Escalada em 3 niveis:
  - **Aviso (7 dias):** tom amigavel, so para o responsavel
  - **Urgente (3 dias):** tom direto, responsavel + gestor em copia
  - **Vencido:** tom formal, responsavel + gestor em copia
- Gemini gera o texto do alerta adequado ao nivel de urgencia
- Atualiza o registro na planilha apos o envio para evitar reenvio no dia seguinte
- Grava historico de alertas

---

## Arquitetura

### Fluxo 1 — Relatorio Mensal

![Fluxo Relatorio Mensal](screenshots/FluxoRelatorioMensal.png)

| Modulo | App | Funcao |
|--------|-----|--------|
| 1 | Scheduler | Gatilho: dispara no dia 1 as 08h |
| 2 | Google Sheets — Search Rows | Le todos os lancamentos da aba Lancamentos |
| 3 | Google Gemini AI | Analisa dados e retorna JSON com relatorio |
| 4 | Gmail — Send an email | Envia relatorio ao gestor |
| 5 | Google Sheets — Add a Row | Grava no historico de relatorios |

### Fluxo 2 — Alertas de Vencimento

![Fluxo Alertas](screenshots/FluxoAlertas.png)

| Modulo | App | Funcao |
|--------|-----|--------|
| 1 | Scheduler | Gatilho: dispara todo dia as 08h |
| 2 | Google Sheets — Search Rows | Le contas com status pendente |
| 3 | Tools — Set variable | Calcula dias ate o vencimento |
| 4 | Router | Ramifica em 3 rotas por urgencia |
| 5 | Google Gemini AI | Gera texto do alerta com tom adequado |
| 6 | Gmail — Send an email | Envia alerta ao responsavel |
| 7 | Google Sheets — Add a Row | Grava no historico de alertas |
| 8 | Google Sheets — Update a Row | Marca conta como alertada na planilha |

---

## Demonstracao

### Relatorio mensal enviado ao gestor

![E-mail relatorio mensal](screenshots/EmailRelatorioEnviado.png)

### Alerta de aviso — 7 dias antes do vencimento

![E-mail aviso](screenshots/EmailEnviadoAviso.png)

### Alerta urgente — 3 dias antes do vencimento

![E-mail urgente](screenshots/EmailEnviadoUrgente.png)

---

## Como a IA decide

### Fluxo 1 — Relatorio

O Gemini recebe os lancamentos financeiros do mes e retorna um JSON estruturado:

```json
{
  "mes_referencia": "marco/2025",
  "total_entradas": 25000.00,
  "total_saidas": 18430.00,
  "saldo": 6570.00,
  "resultado": "positivo",
  "maior_despesa_categoria": "Fornecedores",
  "anomalias": "Pagamento ao fornecedor B esta 40% acima da media historica.",
  "nivel_atencao": "atencao"
}
```

### Fluxo 2 — Alertas

O Gemini recebe os dados da conta e o nivel de urgencia e gera o texto do e-mail:

```json
{
  "assunto": "Lembrete Amigavel: Pagamento da Licenca de Software Anual",
  "saudacao": "Ola Carlos,",
  "corpo": "Gostariamos de enviar um lembrete antecipado...",
  "chamada_acao": "Sua organizacao antecipada e muito apreciada."
}
```

### Escalada de alertas

| Nivel | Dias | Tom | Destinatarios |
|-------|------|-----|---------------|
| Aviso | ate 7 dias | Amigavel e informativo | Responsavel |
| Urgente | ate 3 dias | Direto e objetivo | Responsavel + Gestor (CC) |
| Vencido | passou do prazo | Formal e serio | Responsavel + Gestor (CC) |

---

## Tratamento de casos de borda

| Cenario | Como e tratado |
|---------|----------------|
| Conta ja paga | Filtro no Search Rows — so busca status pendente |
| Conta ja alertada | Sheets Update marca a conta apos o envio |
| Conta com mais de 7 dias | Nao entra em nenhuma rota — ignorada silenciosamente |

---

## Estrutura do repositorio

```
make-monitor-financeiro/
├── screenshots/
│   ├── FluxoRelatorioMensal.png
│   ├── FluxoAlertas.png
│   ├── EmailRelatorioEnviado.png
│   ├── EmailEnviadoAviso.png
│   └── EmailEnviadoUrgente.png
├── monitor_financeiro.xlsx
├── prompts_monitor_financeiro.txt
└── README.md
```

---

## Como replicar

**Pre-requisitos**

- Conta no [Make](https://make.com) (plano gratuito funciona)
- Conta Google com acesso a Gmail e Sheets
- Chave de API do [Google Gemini](https://aistudio.google.com/app/apikey) (gratuita)

**Passo a passo**

1. Importe a planilha `monitor_financeiro.xlsx` e converta para Google Sheets
2. Crie dois cenarios no Make: `Monitor Financeiro — Relatorio Mensal` e `Monitor Financeiro — Alertas de Vencimento`
3. Monte os modulos seguindo a arquitetura acima e usando os prompts do arquivo `prompts_monitor_financeiro.txt`
4. Preencha a planilha com seus lancamentos e contas
5. Teste com Run once antes de ativar
6. Ative os dois cenarios

**Observacao sobre o Gemini no Make**

Nesta versao do Make, o modulo Google Gemini AI parseia o JSON automaticamente. Nao e necessario usar modulos extras de Set variable ou Parse JSON — os campos ficam disponiveis diretamente como `{{3.result.campo}}`.

---

## Diferenciais tecnicos

- **Dois gatilhos diferentes** — mensal para relatorio, diario para alertas. Automacao nao depende de evento externo
- **Escalada temporal com logica de negocio** — o sistema decide como avisar e para quem conforme a urgencia aumenta
- **Loop fechado** — apos enviar o alerta, o sistema atualiza o registro na planilha. Sem esse detalhe o mesmo alerta seria reenviado todo dia
- **Tom adaptativo via IA** — o mesmo prompt com parametro de nivel diferente gera mensagens completamente distintas
- **Separacao de responsabilidade** — dados na planilha, analise no Gemini, roteamento no Make

---

## Tecnologias

![Make](https://img.shields.io/badge/Make-6d00cc?style=for-the-badge&logo=make&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=google-sheets&logoColor=white)

---

## Autor

**Diego Rapichan**

Desenvolvedor com background em sistemas de informacao e gestao, atualmente focado em automacao, inteligencia artificial e desenvolvimento full stack.

[![GitHub](https://img.shields.io/badge/GitHub-DiegoRapichan-181717?style=flat&logo=github)](https://github.com/DiegoRapichan)

---

> Este projeto faz parte de um portfolio de automacoes que inclui tambem a [Triagem Inteligente de Candidatos](https://github.com/DiegoRapichan/make-analisador-curriculos) e um Chatbot de Vendas com Node.js + Telegram + SQLite + Gemini.
