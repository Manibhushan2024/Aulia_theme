# Checkout — how the prototype's 4-step flow maps to Shopify

The prototype's custom **WhatsApp/Email OTP → Details → Razorpay → Confirmation** flow was a *demo*.
On a real Shopify store you **do not** (and cannot) hand-build checkout — Shopify owns it for PCI
security. Here's the correct mapping:

| Prototype step | Real Shopify equivalent |
|---|---|
| Step 1 — OTP verify | Shopify Checkout's customer step (email/phone). Add **OTP login** via an app (e.g. *Shopify’s native phone auth* or an OTP app) if you want WhatsApp/SMS verification. |
| Step 2 — Details/address | Shopify Checkout address step (built-in, address validation, saved addresses). |
| Step 3 — Razorpay payment | Install the **Razorpay** payment app/gateway → it appears as a payment option in Shopify Checkout. UPI, cards, netbanking, COD all configured in Shopify **Settings → Payments**. |
| Step 4 — Confirmation | Shopify's **Thank-you / order-status page** (customizable; the confetti-free elegant style can be themed in checkout branding). |

## What the theme does
- The cart drawer + cart page **`Proceed to Checkout`** button posts to `/cart` → Shopify's
  `/checkout`. That's all the theme needs to do.
- **Gift wrap** and **Personalisation** travel as **line-item properties** (already wired in
  `main-product.liquid`) and show on the order in admin + on the packing slip.

## To finish (in Shopify admin / VS Code)
1. **Settings → Payments** → activate **Razorpay** (+ COD if wanted).
2. **Settings → Checkout** → enable phone/email, set the branding (logo, gold accent) to match.
3. (Optional) Install an **OTP login app** for the WhatsApp/SMS verify experience.
4. (Optional) **Checkout extensibility** (Plus) for custom gift-message/upsell blocks in checkout.

> Net: the theme stops at "Proceed to Checkout"; Shopify Checkout + Razorpay handle the rest securely.
> The OTP worker we built earlier (`otp-worker/`) is only needed if you want OTP **outside** checkout
> (e.g. gated content) — not for standard purchase flow.
