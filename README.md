# KcalLens

KcalLens is a static meal logging page. Live photo scanning uses a Cloudflare Worker so API secrets are not exposed in the public HTML.

## Finish configuring live scanning

The Worker is deployed at `https://kcallens-scan.kgencianeo.workers.dev`, and [`index.html`](./index.html) is configured to use it.

1. Create a Gemini API key in [Google AI Studio](https://aistudio.google.com/app/apikey).
2. In Cloudflare, open **Workers & Pages → kcallens-scan → Settings → Runtime variables and secrets**. Add these as **secrets** (not plain-text variables):
   - `GEMINI_API_KEY`
   - `TURNSTILE_SECRET_KEY`
3. Save the secrets and redeploy the Worker. The Turnstile widget and public site key are already configured for `kgencianeo-ui.github.io`.

The Worker checks requests from the KcalLens GitHub Pages origin, validates Turnstile tokens server-side, sends the photo to Gemini for food identification, and queries USDA FoodData Central for nutrition values. USDA's shared `DEMO_KEY` is used by default, so no USDA key signup is needed; its rate limit is lower than a personal key. Before the first scan, the app asks for consent to send the selected photo to Gemini through the Worker. After a successful scan, meals, photos, and daily summaries are saved in IndexedDB in the current browser, including each meal's local recording time. The Today, History, and Profile views keep the meal dashboard separate from profile setup. The Today view has calorie and illustrative macro progress rings, data-based tips, and a live local clock. Use the header control to switch between light and dark themes.

Profile details, unit preference, theme preference, and photo consent are stored in local storage; water and exercise records are stored in IndexedDB. Data is not synced between devices, and clearing browser site data removes it. Weight and height can be entered in metric or imperial units. The adult calorie target uses the Mifflin–St Jeor resting-energy equation with a self-selected activity multiplier and modest goal adjustment. The estimate blocks weight-loss targets for underweight and higher-risk BMI ranges, and enforces equation-specific minimum calorie floors (1,200 kcal/day for the female equation and 1,500 kcal/day for the male equation). These are safeguards, not medical recommendations. The calculator is not intended for people under 18, pregnancy, or medical conditions; seek qualified guidance for individual advice.

Activity calories use rough MET-based estimates, and the Today view's net calories subtract that estimate from logged intake. Logged exercise also adds up to 1,000 ml to the user's chosen baseline water reminder (250 ml per 30 minutes). Neither exercise burn nor hydration goals are precise; follow clinical advice, especially if you have fluid restrictions. Gemini usage may be subject to account quotas or charges. Food, portions, calories, and macros are estimates, not medical advice.
