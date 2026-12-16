---
name: measure-nuvemshop-cro
description: Reconcile Nuvemshop order status with GA4 or ad-platform conversion reports and design an evidence-led test.
---

# GA4, paid orders and experiment design

## Workflow

1. Match time zone, currency, storefront, traffic cohort and order status. Use successful paid orders for sales outcomes; report pending Pix, canceled orders and returns separately.
2. Check for duplicate purchase events from repeated confirmation-page loads or parallel tracking, missing events due to consent or payment handoffs, and values in inconsistent currencies. Use approved aggregate exports or fake data; never copy buyer identifiers into an analysis.
3. Verify the current supported GA4 connection and placement of any third-party code. Do not use legacy global-script instructions without checking current documentation and the merchant’s setup.
4. Pick one primary measure, e.g. paid orders per 1,000 eligible sessions or contribution per visit, and one guardrail. Predefine traffic split, decision/stop rule and minimum evidence. With limited volume or changepoints such as a large promotion, report when results are inconclusive.

## Return

A metric definition, a reconciliation table and a ship/revert/inconclusive decision rule.

## References

[GA4 connection](https://atendimento.nuvemshop.com.br/pt_BR/google-analytics/como-vincular-o-google-analytics-4-na-minha-nuvemshop) · [External tools after legacy tracking code changes](https://atendimento.nuvemshop.com.br/pt_BR/12313-codigos-externos/como-vincular-ferramentas-externas-na-nuvemshop-apos-desativacao-dos-codigos-de-rastreamento) · [Pix in Nuvem Pago](https://atendimento.nuvemshop.com.br/pt_BR/formas-de-pagamento-e-parcelamento/como-ativar-e-usar-o-pix-no-nuvem-pago) · [Shared platform checks](../../references/platform-and-safety.md)
