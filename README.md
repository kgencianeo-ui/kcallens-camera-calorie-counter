# KcalLens

KcalLens is a static meal logging page. Live photo scanning uses a Cloudflare Worker so API secrets are not exposed in the public HTML.

## Finish configuring live scanning

The Worker is deployed at `https://kcallens-scan.kgencianeo.workers.dev`, and [`index.html`](./index.html) is configured to use it.

1. Create a Gemini API key in [Google AI Studio](https://aistudio.google.com/app/apikey).
2. In Cloudflare, open **Workers & Pages → kcallens-scan → Settings → Runtime variables and secrets**. Add these as **secrets** (not plain-text variables):
   - `GEMINI_API_KEY`
   - `TURNSTILE_SECRET_KEY`
3. Save the secrets and redeploy the Worker. The Turnstile widget and public site key are already configured for `kgencianeo-ui.github.io`.

The Worker checks requests from the KcalLens GitHub Pages origin, validates Turnstile tokens server-side, sends the photo to Gemini for food identification, and queries USDA FoodData Central for nutrition values. USDA's shared `DEMO_KEY` is used by default, so no USDA key signup is needed; its rate limit is lower than a personal key. After a successful scan, the app saves meals, photos, and daily summaries in IndexedDB in the current browser, including the local time at which each meal was recorded. The Today view also shows a live local clock. Use the header control to switch between light and dark themes; your choice is saved in this browser. Profile details and the theme preference are stored in local storage; water and exercise records are also stored in IndexedDB. This data is not uploaded or synced between devices, and clearing the browser's site data removes it. The adult calorie target uses the Mifflin–St Jeor resting-energy equation with a self-selected activity multiplier and modest goal adjustment. It is an estimate, not an exact measurement or medical recommendation; it is not intended for people under 18, pregnancy, or medical conditions. Real needs vary, so seek qualified guidance when appropriate. Hydration needs vary, and users can set their own water goal. Photos are sent to Gemini for scanning; the Gemini key remains in Worker secrets. Gemini usage may be subject to account quotas or charges. Nutrition and portion sizes are estimates, not medical advice.
