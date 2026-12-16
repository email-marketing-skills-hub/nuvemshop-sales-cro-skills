---
name: design-nuvemshop-cart-recovery
description: Design Nuvemshop cart recovery, welcome and post-purchase flows without duplicating messages or treating unpaid Pix as an abandoned cart.
---

# Lifecycle email and cart recovery

## Workflow

1. Map who owns each native or connected message, when a cart becomes eligible, and what permissions apply. Keep order and payment notices separate from promotional sequences.
2. Model distinct branches: customer left without an order; order exists and Pix is pending; payment expired; payment confirmed; recipient unsubscribed. Do not use a cart reminder for a paid order or mislabel an existing order as a cart.
3. Verify whether the chosen sender receives the needed event and can stop on payment, conversion or unsubscribe. A popup installation does not establish an order or cart integration. Do not copy personal recovery URLs into tickets or analytics.
4. Write one short recovery draft; cover the destination, product data, expiry where confirmed, and stop rules. Use a synthetic timeline in an approved setup before enabling live sends.

## Return

An event-owner map, one email draft and at least four pass/fail branches.

## References

[When Nuvemshop registers an abandoned cart](https://atendimento.nuvemshop.com.br/pt_BR/carrinhos-abandonados/quando-e-gerado-o-carrinho-abandonado-na-loja-da-nuvemshop) · [Abandoned-cart email preferences](https://atendimento.nuvemshop.com.br/pt_BR/carrinhos-abandonados/o-que-acontece-quando-o-meu-cliente-nao-aceita-e-mail-marketing) · [Nuvemshop’s automatic emails](https://atendimento.nuvemshop.com.br/pt_BR/12312-emails/quais-sao-os-e-mails-enviados-automaticamente-para-os-meus-clientes) · [Pix and boleto expiration](https://atendimento.nuvemshop.com.br/pt_BR/formas-de-pagamento-e-parcelamento/qual-o-prazo-de-vencimento-do-boleto-e-pix-no-nuvem-pago) · [Shared platform checks](../../references/platform-and-safety.md)
