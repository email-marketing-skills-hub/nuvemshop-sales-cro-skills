---
name: audit-nuvemshop-store
description: Audit a public Nuvemshop storefront and rank the three changes most likely to help shoppers complete a purchase.
---

# Store conversion audit

## Workflow

1. Confirm the exact store URL, country, device and one purchase goal. Use Brazil-specific payment and shipping guidance only for the Brazilian store. If the shop is Tiendanube in another market, verify that market’s features instead of mapping Pix or Nuvem Envio onto it.
2. Follow the main traffic entry through navigation, two representative product pages and the public shopping cart. Compare the displayed BRL price, availability, freight estimate and next step. Use redacted screenshots if the checkout is private; do not submit shopper data or place orders.
3. Separate observed facts, merchant-reported facts, and untested hypotheses. Do not infer traffic levels, discounts or order losses from an observation alone.
4. Rank three findings by customer impact, evidence and effort. Propose one reversible change with a success signal and a margin or cancellation guardrail.

## Return

A URL/device evidence table, the next three actions, and one test with a clear stop rule.

## References

[Product-detail layout](https://atendimento.nuvemshop.com.br/pt_BR/pagina-do-produto/como-personalizar-a-pagina-de-detalhe-do-produto) · [Pix in Nuvem Pago](https://atendimento.nuvemshop.com.br/pt_BR/formas-de-pagamento-e-parcelamento/como-ativar-e-usar-o-pix-no-nuvem-pago) · [Nuvem Envio rate calculation](https://atendimento.nuvemshop.com.br/pt_BR/sobre-o-nuvem-envio/como-funciona-o-calculo-de-frete-no-nuvem-envio) · [Shared platform checks](../../references/platform-and-safety.md)
