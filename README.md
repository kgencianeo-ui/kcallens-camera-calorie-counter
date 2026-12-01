# KcalLens

KcalLens is a static meal logging page. Live photo scanning uses a Cloudflare Worker so API secrets are not exposed in the public HTML.

## Enable live scanning

1. Create a Gemini API key in Google AI Studio and a USDA FoodData Central API key.
2. Create a Cloudflare Worker and paste in [`worker.js`](./worker.js).
3. In the Worker settings, add these as **secrets** (not plain-text variables):
   - `GEMINI_API_KEY`
   - `USDA_API_KEY`
   - `TURNSTILE_SECRET_KEY`
4. Create a Cloudflare Turnstile widget for the hostname `kgencianeo-ui.github.io`. Copy its site key.
5. In [`index.html`](./index.html), replace `https://REPLACE_WITH_CLOUDFLARE_WORKER.workers.dev` with the Worker URL and replace `REPLACE_WITH_TURNSTILE_SITE_KEY` with the Turnstile site key. Publish the updated file to GitHub Pages.

The Worker checks requests from the KcalLens GitHub Pages origin, validates Turnstile tokens server-side, sends the photo to Gemini for food identification, and queries USDA for nutrition values. Photos are processed for the scan but not stored by this app; API keys remain in Worker secrets. Nutrition and portion sizes are estimates, not medical advice.
