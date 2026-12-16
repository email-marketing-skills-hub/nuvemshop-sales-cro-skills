# Nuvemshop platform and operating checks

- Scope each audit to a real storefront, market, currency, device and observed theme. The Brazilian workflows reference Nuvemshop, Pix, BRL, Nuvem Envio and CEP; do not assume these apply to every Tiendanube market.
- Separate a real order awaiting payment from a cart without an order. Never count a pending Pix transaction as paid or trigger recovery after a confirmed purchase. A displayed payment method does not prove it settles correctly.
- Compare shipping estimates and final rates for approved synthetic baskets and CEPs, not real customer addresses. No live order, payment, form submission, coupon activation or email is needed.
- App-directory presence establishes an available listed integration, not a specific merchant’s install, plan, checkout extension or event sync. For implementation, confirm store and current supported tracking/installation paths, and test in an approved environment.
- Collect only data needed for a stated purpose. Use redacted reports and synthetic records; separate promotional permissions and operational notifications. Do not put emails, phone numbers, subscriber records or order recovery links in analytics or screenshots.
- Define success using paid orders or contribution alongside guardrails. Incomplete attribution or insufficient traffic does not prove a failed sale or a conversion lift.

## Official references

- [Product variants](https://atendimento.nuvemshop.com.br/pt_BR/organizar-produtos/como-cadastrar-variacoes-em-meus-produtos)
- [Images for product variants](https://atendimento.nuvemshop.com.br/pt_BR/adicionar-um-novo-produto/como-adicionar-imagens-nas-variacoes-dos-produtos)
- [Product-detail layout](https://atendimento.nuvemshop.com.br/pt_BR/pagina-do-produto/como-personalizar-a-pagina-de-detalhe-do-produto)
- [Inventory management](https://atendimento.nuvemshop.com.br/pt_BR/gestao-inventario/como-administrar-o-estoque-dos-meus-produtos)
- [Pix in Nuvem Pago](https://atendimento.nuvemshop.com.br/pt_BR/formas-de-pagamento-e-parcelamento/como-ativar-e-usar-o-pix-no-nuvem-pago)
- [Card installments in Nuvem Pago](https://atendimento.nuvemshop.com.br/pt_BR/formas-de-pagamento-e-parcelamento/como-configurar-o-parcelamento-no-nuvem-pago)
- [Pix and boleto expiration](https://atendimento.nuvemshop.com.br/pt_BR/formas-de-pagamento-e-parcelamento/qual-o-prazo-de-vencimento-do-boleto-e-pix-no-nuvem-pago)
- [Nuvem Envio rate calculation](https://atendimento.nuvemshop.com.br/pt_BR/sobre-o-nuvem-envio/como-funciona-o-calculo-de-frete-no-nuvem-envio)
- [Nuvem Envio shipping simulation](https://atendimento.nuvemshop.com.br/pt_BR/primeiros-passos-nuvem-envio/como-calcular-e-simular-fretes-dentro-do-painel-nuvem-envio)
- [Payment discounts, coupons and promotion stacking](https://atendimento.nuvemshop.com.br/pt_BR/promocoes/como-combinar-os-descontos-de-meios-de-pagamento-com-cupons-e-promocoes)
- [Configuring Pix discounts](https://atendimento.nuvemshop.com.br/pt_BR/meios-de-pagamento/como-configurar-desconto-para-pagamentos-via-pix-na-nuvemshop)
- [Poptin in the Nuvemshop app directory](https://www.nuvemshop.com.br/loja-aplicativos-nuvem/poptin-pop-ups-and-contact-forms)
- [Nuvemshop’s Poptin installation guide](https://atendimento.nuvemshop.com.br/pt_BR/marketing-e-comunicacao/como-instalar-aplicativo-poptin)
- [When Nuvemshop registers an abandoned cart](https://atendimento.nuvemshop.com.br/pt_BR/carrinhos-abandonados/quando-e-gerado-o-carrinho-abandonado-na-loja-da-nuvemshop)
- [Abandoned-cart email preferences](https://atendimento.nuvemshop.com.br/pt_BR/carrinhos-abandonados/o-que-acontece-quando-o-meu-cliente-nao-aceita-e-mail-marketing)
- [Nuvemshop’s automatic emails](https://atendimento.nuvemshop.com.br/pt_BR/12312-emails/quais-sao-os-e-mails-enviados-automaticamente-para-os-meus-clientes)
- [WhatsApp storefront chat](https://atendimento.nuvemshop.com.br/pt_BR/chat-do-whatsapp/como-habilitar-o-whatsapp-em-minha-loja)
- [GA4 connection](https://atendimento.nuvemshop.com.br/pt_BR/google-analytics/como-vincular-o-google-analytics-4-na-minha-nuvemshop)
- [External tools after legacy tracking code changes](https://atendimento.nuvemshop.com.br/pt_BR/12313-codigos-externos/como-vincular-ferramentas-externas-na-nuvemshop-apos-desativacao-dos-codigos-de-rastreamento)
- [Google Shopping setup](https://atendimento.nuvemshop.com.br/pt_BR/google-shopping/como-ativar-o-google-shopping)

Further resources: [Poptin Blog](https://www.poptin.com/blog/) · [Poptin Academy](https://www.poptin.com/academy/).
