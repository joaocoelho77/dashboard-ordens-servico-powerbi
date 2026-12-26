<p align="right"><b>English</b> · <a href="README.pt-BR.md">Português</a></p>

# BI Dashboard for Service Order Monitoring

PUC-SP extension project with a **real HVAC company** (Jan–Jun 2026). The company needed to track its service orders and be notified whenever its spreadsheets changed.

> The system was implemented and is used in the company's day-to-day operations.

![Service orders and TAT dashboard](imagens/bi-dashboard.png)

*Values blurred to protect the company's data.*

## What was delivered

- **Interactive Power BI dashboard** with KPIs (average TAT, total orders, completed orders) and status flags for different levels of the organization.
- **Spreadsheet automation** that detects any change.
- **Email alerts** sent to the responsible team as soon as something changes.

## How it works

![From record to decision](imagens/bi-fluxo.png)

1. **Service order spreadsheet:** each order is logged and updated.
2. **Automation → email alert:** notifies the team when something changes.
3. **Dashboard → centralized view:** management tracks deadlines and decides faster.

**Result:** fewer overdue orders and a shorter TAT (turnaround time).

## Structure

```
docs/      project documentation and materials
imagens/   README images
```

## Tools

Microsoft Power BI · KPI reporting · Spreadsheet automation

## Team

João Pedro Coelho, Théo Henrique, [Maria Gabriela](https://github.com/mgabrieladumont) and team · Data Science & AI · PUC-SP
