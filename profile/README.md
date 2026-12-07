<p align="center">
  <img src="../assets/astro-logo.svg" alt="Astro Engine" width="280">
</p>

<p align="center"><strong>Payment infrastructure for SaaS products.</strong></p>

Astro Engine gives founders and development teams one place to build checkout experiences, connect payment providers, manage billing and subscriptions, and automate payment routing—without adding an Astro percentage fee to each transaction. Your connected payment providers still charge their own processing fees.

## Build the payment layer your SaaS needs

- Create hosted, embedded, or custom checkout experiences.
- Accept the payment methods available through your connected provider, including Pix and cards where supported.
- Route payment attempts through visual flows and configure automatic fallback between providers.
- Manage customers, orders, payments, subscriptions, invoices, and signed webhooks.
- Integrate through the developer API, Astro.js, OpenAPI, and AI-readable documentation.

Astro's orchestration layer evaluates the checkout's published payment flow, sends each attempt to the configured provider, normalizes the result, and can continue to a fallback branch when the flow permits it. Provider capabilities and payment-method availability vary by connection and environment.

## Supported payment providers

Astro Engine currently integrates with Stripe, Mercado Pago, Asaas, AbacatePay, and PayPal. Sandbox and production availability depends on each provider's credentials, capabilities, and account configuration.

## Start integrating

1. Create an account and publish a checkout in Astro Engine.
2. Create a scoped API key in **Developers → API keys**.
3. Create a checkout session from your server with `POST /developer/v1/checkout-sessions`.
4. Redirect to the returned URL or use an embedded/custom session.
5. Validate signed webhooks before granting access to your product.

Keep API keys and webhook secrets on your server. Treat browser events as user-interface feedback; use verified `payment.approved` and `subscription.activated` webhooks as the source of truth for access control.

## Public resources

- [Documentation](https://astroengine.com.br/docs/)
- [API reference](https://astroengine.com.br/docs/openapi.json)
- [AI-readable docs](https://astroengine.com.br/docs/llms.txt)
- [Website](https://astroengine.com.br)
- [Live checkout demo](https://checkout.astroengine.com.br/demo)
- [Next.js starter](https://github.com/astroenginebr/nextjs-starter)
- [AI integration prompts](https://github.com/astroenginebr/ai-prompts)
- [Integration examples](https://github.com/astroenginebr/examples)

Questions or partnership inquiries: [contact@astroengine.com.br](mailto:contact@astroengine.com.br) · [Instagram](https://www.instagram.com/astroengine.br/)

