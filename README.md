# How agents run a real store

This is the architecture write-up of the agent system that runs [Ideal Cooler](https://etiquetas-idealcooler.vercel.app), a Brazilian auto parts e-commerce. This is the "(private repository, public write-up coming)" from [my profile](https://github.com/diogozani). The code stays private because it carries business rules, credentials and real order data, but the design is all here.

## The idea

Instead of one monolithic automation, the system is a team of small agents, each named like an employee and each owning one business function. An agent is a scheduled Python job: it wakes up on GitHub Actions, reads what it needs from the store's APIs, does its one job, reports what it did, and goes back to sleep.

| Agent | Function | Talks to |
|---|---|---|
| **Rodrigo** | Purchasing: watches stock levels, drafts purchase orders | Tiny ERP API |
| **Helena** | Finance: profit per order, expense categorization, marketplace settlement reports | Tiny ERP, Mercado Livre, PayPal |
| **Alex** | Pricing: audits costs and margins per sales channel, checks promotions | Tiny ERP, Mercado Livre |
| **Albert** | Growth: scans Mercado Livre's catalog for product opportunities | Mercado Livre API |
| **Enzo** | Catalog: fills product sheets, packaging dimensions and descriptions from supplier data | Tiny ERP, supplier site |
| **Kássia** | WhatsApp: end-of-day sales closing from the chat funnel | BotConversa |

## Architecture

```mermaid
flowchart LR
    GHA[GitHub Actions<br/>cron schedules] --> A[Agents<br/>Python jobs]
    A <--> TINY[Tiny ERP API]
    A <--> ML[Mercado Livre API]
    A --> MAIL[Email reports<br/>SMTP]
    IMAP[Supplier invoices<br/>NF-e XML via IMAP] --> A
    A -- events --> DASH[Dashboard on Vercel<br/>status, reports, failures]
    TOK[Token keeper<br/>scheduled refresh] --> A
```

**Scheduler: GitHub Actions.** Each agent is a workflow with its own cron schedule. No servers to maintain, logs and run history for free, secrets in the repository vault. One extra workflow exists only to keep OAuth tokens fresh.

**Shared infrastructure as one module.** Everything agents have in common (sending email reports, downloading supplier invoice XMLs over IMAP, posting events to the dashboard) lives in a single shared module. An agent script is mostly business logic.

**OAuth tokens are encrypted at rest.** Tiny ERP and Mercado Livre use short-lived OAuth tokens. They are stored encrypted in the repo and a dedicated scheduled job refreshes them, so every agent always finds a valid token without handling the OAuth dance itself.

**Agents report, humans decide.** Agents draft purchase orders, flag margin problems and produce reports; the owner approves anything that spends money. Every run posts an event (report, warning, failure or plain "I ran") to a small dashboard hosted on Vercel, so one page answers "did everything run today, and what did it find?"

**Failures are loud.** A run that breaks sends an alert email with the error. The dashboard shows the agent as broken until a healthy run replaces the status. Silent failure is the only unacceptable failure mode.

## Lessons learned

1. **Name agents like people.** "Rodrigo found 14 products below minimum stock" is instantly understandable to a non-technical operator. Naming by function (`stock_monitor_v2`) never had the same effect on daily operations.
2. **One agent, one function.** When Helena (finance) started touching pricing, bugs got hard to place. Splitting Alex out of Helena made both simpler.
3. **The scheduler you already have beats the one you'd have to run.** GitHub Actions cron is not precise to the minute, and for daily business jobs that's completely fine.
4. **Report every run, not just failures.** "No news" is ambiguous: it means either "all good" or "nothing ran". The dashboard removed that ambiguity.

## Related public repos

- [idc-agentes](https://github.com/diogozani/idc-agentes): a public, standalone version of the low-stock alert pattern
- [zpl-to-pdf](https://github.com/diogozani/zpl-to-pdf): browser tool born from the same operation ([live](https://etiquetas-idealcooler.vercel.app))

---

### Em português

Sistema de agentes que opera um e-commerce real de autopeças: jobs Python agendados no GitHub Actions, cada um com uma função de negócio (compras, financeiro, preços, catálogo), integrados ao Tiny ERP e ao Mercado Livre, com tokens OAuth criptografados, relatórios por e-mail e um dashboard de monitoramento no Vercel. O código é privado por conter regras de negócio e credenciais; este write-up documenta a arquitetura.
