# KcalLens

KcalLens is a static meal logging page. Live photo scanning uses a Cloudflare Worker so API secrets are not exposed in the public HTML.

## Finish configuring live scanning

The Worker is deployed at `https://kcallens-scan.kgencianeo.workers.dev`, and [`index.html`](./index.html) is configured to use it.

1. Create a Gemini API key in [Google AI Studio](https://aistudio.google.com/app/apikey).
2. In Cloudflare, open **Workers & Pages → kcallens-scan → Settings → Runtime variables and secrets**. Add these as **secrets** (not plain-text variables):
   - `GEMINI_API_KEY`
   - `TURNSTILE_SECRET_KEY`
3. Save the secrets and redeploy the Worker. The Turnstile widget and public site key are already configured for `kgencianeo-ui.github.io`.

The Worker checks requests from the KcalLens GitHub Pages origin, validates Turnstile tokens server-side, sends the photo to Gemini for food identification, and queries USDA FoodData Central for nutrition values. USDA's shared `DEMO_KEY` is used by default, so no USDA key signup is needed; its rate limit is lower than a personal key. Photos are processed for the scan but not stored by this app; the Gemini key remains in Worker secrets. Gemini usage may be subject to account quotas or charges. Nutrition and portion sizes are estimates, not medical advice.
