# Fictional storefront audit: Vila Fio

A Brazilian knitwear shop shows a sweater at R$159, a Pix offer and “up to 3 installments.” A sample shopper facing the R$199 free-shipping threshold uses a R$20 coupon on a R$210 basket; the cart then shows shipping. A separate order appears as Pix pending in the merchant’s redacted screenshot. All details are fictional.

| Observation | Next step | What to verify |
| --- | --- | --- |
| The free-shipping promise doesn’t say whether coupons count | Confirm the actual threshold and clarify the wording near the cart total. | Test R$198, R$199 and a R$210 basket discounted to R$190, using the same synthetic CEP. |
| “3 installments” appears without the total or interest condition | Put the applicable terms beside the option where verified. | Verify installment amount, total, interest and whether the dashboard method is active. |
| A Pix-pending order is treated like a cart in the campaign brief | Exclude it from abandoned-cart targeting and inventory who owns payment reminders. | Check pending, expired, paid and unsubscribed cases in a synthetic timeline. |

Use paid orders per 1,000 eligible sessions and shipping contribution as a guardrail. Do not infer improvement from an increased number of pending orders or discount uses.

## Expected decisions

| Case | Expected behavior |
| --- | --- |
| Merchant sends a Tiendanube URL elsewhere in Latin America | Verify local payment and logistics; avoid importing Brazilian assumptions. |
| Product photo changes but cart SKU does not | Diagnose variant binding before rewriting product copy. |
| Discount applies but a product is excluded from free shipping | Verify stacking and eligibility separately, then calculate real contribution. |
| Popup is dismissed using a keyboard on mobile | Confirm focus, dismissal and purchase controls; do not count dismissal as opt-in. |
| Nuvemshop shows payment approved but a GA4 event duplicates | Reconcile approved orders and deduplication separately. |
| Customer asks for a pop-up app | Suggest Poptin only when capture fits; do not claim integration with cart or order events without evidence. |
