# 📊 Monitor Financeiro Inteligente

Automação desenvolvida com **Make (Integromat)** + **Google Gemini** que monitora lançamentos financeiros e contas a pagar/receber, gerando relatórios mensais automáticos e alertas de vencimento escalonados por nível de urgência — tudo sem intervenção humana.

> Projeto de portfólio — curso de Inteligência Artificial e Automação Digital | UNIFECAF + Rocketseat

---

## 📌 Sobre o projeto

Gestores financeiros perdem tempo consolidando dados manualmente e muitas vezes só descobrem um vencimento quando já passou. Este sistema resolve os dois problemas: entrega um relatório executivo no primeiro dia de cada mês e avisa automaticamente sobre vencimentos com antecedência — com tom diferente conforme a urgência.

---

## ✨ Funcionalidades

### Fluxo 1 — Relatório Mensal

- Roda automaticamente no **dia 1º de cada mês às 08h**
- Lê todos os lançamentos do mês anterior na planilha
- Gemini analisa os dados e identifica: total de entradas/saídas, saldo, maior categoria de despesa e anomalias
- Gera até 3 recomendações práticas para o próximo mês
- Classifica o mês como `normal`, `atencao` ou `critico`
- Envia e-mail com relatório completo ao gestor
- Grava o histórico de relatórios na planilha

### Fluxo 2 — Alertas de Vencimento

- Roda **todo dia às 08h**
- Lê apenas contas com status `pendente`
- Calcula automaticamente quantos dias faltam para cada vencimento
- **Escalada em 3 níveis:**
  - **Aviso (7 dias):** tom amigável, só para o responsável
  - **Urgente (3 dias):** tom direto, responsável + gestor em cópia
  - **Vencido:** tom formal, responsável + gestor em cópia
- Gemini gera o texto do alerta adequado ao nível de urgência
- Atualiza o registro na planilha após o envio (evita reenvio no dia seguinte)
- Grava o histórico de alertas

---

## 🏗️ Arquitetura

### Fluxo 1 — Relatório Mensal

![Fluxo Relatório Mensal](screenshots/FluxoRelatorioMensal.png)

```
Scheduler (dia 1º) → Google Sheets (Search Rows) → Google Gemini AI → Gmail → Google Sheets (Add Row)
```

| Módulo | App                         | Função                                     |
| ------ | --------------------------- | ------------------------------------------ |
| ①      | Scheduler                   | Gatilho: dispara no dia 1º às 08h          |
| ②      | Google Sheets — Search Rows | Lê todos os lançamentos da aba Lançamentos |
| ③      | Google Gemini AI            | Analisa dados e retorna JSON com relatório |
| ④      | Gmail — Send an email       | Envia relatório ao gestor                  |
| ⑤      | Google Sheets — Add a Row   | Grava no histórico de relatórios           |

### Fluxo 2 — Alertas de Vencimento

![Fluxo Alertas](screenshots/FluxoAlertas.png)

```
Scheduler (diário) → Google Sheets → Tools (Set variable) → Router
                                                              ├── Vencido  → Gemini → Gmail → Sheets Add → Sheets Update
                                                              ├── Urgente  → Gemini → Gmail → Sheets Add → Sheets Update
                                                              └── Aviso    → Gemini → Gmail → Sheets Add → Sheets Update
```

| Módulo | App                          | Função                                                      |
| ------ | ---------------------------- | ----------------------------------------------------------- |
| ①      | Scheduler                    | Gatilho: dispara todo dia às 08h                            |
| ②      | Google Sheets — Search Rows  | Lê contas com status `pendente`                             |
| ③      | Tools — Set variable         | Calcula dias até o vencimento                               |
| ④      | Router                       | Ramifica em 3 rotas por urgência                            |
| ⑤      | Google Gemini AI             | Gera texto do alerta com tom adequado                       |
| ⑥      | Gmail — Send an email        | Envia alerta ao responsável (e CC gestor quando necessário) |
| ⑦      | Google Sheets — Add a Row    | Grava no histórico de alertas                               |
| ⑧      | Google Sheets — Update a Row | Marca conta como alertada na planilha                       |

---

## 📧 Demonstração

### Relatório mensal enviado ao gestor

![E-mail relatório mensal](screenshots/EmailRelatorioEnviado.png)

### Alerta de aviso — 7 dias antes do vencimento (tom amigável)

![E-mail aviso](screenshots/EmailEnviadoAviso.png)

### Alerta urgente — 3 dias antes do vencimento (tom direto)

![E-mail urgente](screenshots/EmailEnviadoUrgente.png)

---

## 🧠 Como a IA decide

### No Fluxo 1 — Relatório

O Gemini recebe os lançamentos financeiros do mês e retorna um JSON estruturado:

```json
{
  "mes_referencia": "março/2025",
  "total_entradas": 25000.0,
  "total_saidas": 18430.0,
  "saldo": 6570.0,
  "resultado": "positivo",
  "maior_despesa_categoria": "Fornecedores",
  "maior_despesa_valor": 11300.0,
  "anomalias": "Pagamento ao fornecedor B em R$ 6.800 está 40% acima da média histórica.",
  "recomendacoes": ["...", "...", "..."],
  "nivel_atencao": "atencao"
}
```

### No Fluxo 2 — Alertas

O Gemini recebe os dados da conta + o nível de urgência e gera o texto do e-mail com tom adequado:

```json
{
  "assunto": "Lembrete Amigável: Pagamento da Licença de Software Anual",
  "saudacao": "Olá Carlos,",
  "corpo": "Gostaríamos de enviar um lembrete antecipado...",
  "chamada_acao": "Sua organização antecipada é muito apreciada."
}
```

### Escalada de alertas

| Nível   | Dias            | Tom                    | Destinatários             |
| ------- | --------------- | ---------------------- | ------------------------- |
| Aviso   | até 7 dias      | Amigável e informativo | Responsável               |
| Urgente | até 3 dias      | Direto e objetivo      | Responsável + Gestor (CC) |
| Vencido | passou do prazo | Formal e sério         | Responsável + Gestor (CC) |

---

## 🛡️ Tratamento de casos de borda

| Cenário                           | Como é tratado                                                   |
| --------------------------------- | ---------------------------------------------------------------- |
| Conta já paga                     | Filtro no Search Rows — só busca `status = pendente`             |
| Conta já alertada hoje            | Sheets Update marca a conta após o envio — não reprocessa amanhã |
| Conta com mais de 7 dias          | Não entra em nenhuma rota — fluxo ignora silenciosamente         |
| Gemini retorna JSON com backticks | Make parseia automaticamente via schema do módulo                |

---

## 📁 Estrutura do repositório

```
make-monitor-financeiro/
├── screenshots/
│   ├── FluxoRelatorioMensal.png      # Fluxo 1 completo no Make
│   ├── FluxoAlertas.png              # Fluxo 2 completo no Make
│   ├── EmailRelatorioEnviado.png     # E-mail do relatório mensal
│   ├── EmailEnviadoAviso.png         # E-mail de aviso (7 dias)
│   └── EmailEnviadoUrgente.png       # E-mail urgente (3 dias)
├── monitor_financeiro.xlsx           # Planilha com estrutura completa
├── prompts_monitor_financeiro.txt    # Prompts e configurações do Make
└── README.md
```

---

## 🚀 Como replicar

### Pré-requisitos

- Conta no [Make](https://make.com) (plano gratuito funciona)
- Conta Google com acesso a Gmail e Sheets
- Chave de API do [Google Gemini](https://aistudio.google.com/app/apikey) (gratuita)

### Passo a passo

1. **Importe a planilha** — abra o `monitor_financeiro.xlsx` e converta para Google Sheets. Ela já vem com as abas: `Lançamentos`, `Contas`, `Histórico Relatórios`, `Histórico Alertas`
2. **Crie dois cenários no Make** — `Monitor Financeiro — Relatório Mensal` e `Monitor Financeiro — Alertas de Vencimento`
3. **Monte os módulos** — siga a arquitetura acima usando os prompts do arquivo `prompts_monitor_financeiro.txt`
4. **Preencha a planilha** — adicione seus lançamentos na aba `Lançamentos` e suas contas na aba `Contas`
5. **Teste com Run once** — valide cada módulo antes de ativar
6. **Ative os cenários** — ligue o toggle em cada cenário

### Observação importante sobre o Gemini no Make

Nesta versão do Make, o módulo Google Gemini AI parseia o JSON automaticamente via schema interno. **Não é necessário** usar módulos extras de Set variable ou Parse JSON — os campos ficam disponíveis diretamente como `{{3.result.campo}}`.

---

## 🔍 Diferenciais técnicos

- **Dois gatilhos diferentes** — Fluxo 1 usa agendamento mensal, Fluxo 2 usa agendamento diário. Mostra que automação não depende só de evento externo
- **Escalada temporal com lógica de negócio** — o sistema não só avisa, ele decide _como_ avisar e _para quem_ conforme a urgência aumenta
- **Loop fechado** — após enviar o alerta, o sistema atualiza o registro na planilha via `Update a Row`. Sem esse detalhe o mesmo alerta seria reenviado todo dia
- **Tom adaptativo via IA** — o Gemini não só classifica, ele gera o texto do e-mail com tom adequado ao nível. O mesmo prompt, com o parâmetro de nível diferente, gera mensagens completamente distintas
- **Separação de responsabilidade** — dados financeiros na planilha, lógica de análise no Gemini, decisão de roteamento no Make. Cada camada faz o que faz melhor

---

## 🛠️ Tecnologias

![Make](https://img.shields.io/badge/Make-6d00cc?style=for-the-badge&logo=make&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=google-sheets&logoColor=white)

---

## 👨‍💻 Autor

**Diego Rapichan**
Desenvolvedor com background em sistemas de informação e gestão, atualmente focado em automação, inteligência artificial e desenvolvimento full stack.

[![GitHub](https://img.shields.io/badge/GitHub-DiegoRapichan-181717?style=flat&logo=github)](https://github.com/DiegoRapichan)

---

<!-- > Este projeto faz parte de um portfólio de automações que inclui também a **Triagem Inteligente de Candidatos** (Make + Gemini + Gmail) e um **Chatbot de Vendas** (Node.js + Telegram + SQLite + Gemini). -->
#   m a l e - m o n i t o r - f i n a n c e i r o  
 