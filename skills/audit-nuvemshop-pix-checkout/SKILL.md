---
name: audit-nuvemshop-pix-checkout
description: Audit Nuvemshop payment clarity across Pix, cards and installments, distinguishing pending from paid orders.
---

# Pix and installment checkout

## Workflow

1. Confirm which methods are actually enabled and which gateway processes them. Nuvem Pago guidance applies when that gateway owns checkout; do not assume another gateway uses its rates, installments or expiration.
2. Compare visible list price, advertised Pix discount, payable total after delivery and coupons, and card installment terms. Distinguish the per-installment amount from total paid and check whether interest is included. Draft Portuguese storefront copy if the customer-facing store is in Brazil.
3. In approved screenshots or staging, trace a pending Pix order, an expired payment and a confirmed payment. Keep those statuses separate from an abandoned cart. Do not scan or pay a QR code, generate an order on a live store, or mark anything paid.
4. Reconcile actual paid orders independently of button clicks and purchase tags. If the price shown before checkout differs from the payable amount, fix the first misleading screen and recheck both payment paths.

## Return

A method-by-method price and status matrix, the first mismatch, and a paid-order success metric.

## References

[Pix in Nuvem Pago](https://atendimento.nuvemshop.com.br/pt_BR/formas-de-pagamento-e-parcelamento/como-ativar-e-usar-o-pix-no-nuvem-pago) · [Card installments in Nuvem Pago](https://atendimento.nuvemshop.com.br/pt_BR/formas-de-pagamento-e-parcelamento/como-configurar-o-parcelamento-no-nuvem-pago) · [Pix and boleto expiration](https://atendimento.nuvemshop.com.br/pt_BR/formas-de-pagamento-e-parcelamento/qual-o-prazo-de-vencimento-do-boleto-e-pix-no-nuvem-pago) · [Configuring Pix discounts](https://atendimento.nuvemshop.com.br/pt_BR/meios-de-pagamento/como-configurar-desconto-para-pagamentos-via-pix-na-nuvemshop) · [Shared platform checks](../../references/platform-and-safety.md)
