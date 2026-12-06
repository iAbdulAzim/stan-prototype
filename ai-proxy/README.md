# Turn on Claude for the STAN trip agent (public site)

The trip agent on the home page already answers on its own with STAN's built-in guide: honest feasibility checks, routes, distances, borders, visas, booking rules and picks from the STAN catalog. It needs no setup.

To have **Claude** answer free-form questions on the public GitHub Pages site, add this small proxy. The Anthropic API key stays in Cloudflare and never appears in the web page.

## One-time setup (about 10 minutes)

1. **Get an Anthropic API key.** Sign in at https://platform.claude.com, open *API keys*, create a key and copy it. Under *Limits*, set a monthly spend limit (for example USD 20).
2. **Create the Worker.** Sign in at https://dash.cloudflare.com (the free plan is enough). Go to *Workers & Pages* → *Create* → *Create Worker*, name it `stan-ai`, click *Deploy*, then *Edit code*. Replace everything with the contents of `worker.js` from this folder and click *Deploy*.
3. **Add the key as a secret.** In the Worker, open *Settings* → *Variables and Secrets* → *Add*. Type: *Secret*, name `ANTHROPIC_API_KEY`, value: your key. Save.
4. **Copy the Worker address**, for example `https://stan-ai.your-name.workers.dev`.
5. **Point the site at it.** In `index.html`, find
   `<meta name="stan-ai-proxy" content="">`
   and put the Worker address between the quotes. Commit to `main`. GitHub Pages updates in about a minute.

The badge next to "STAN AI trip agent" then changes from "STAN guide · offline" to "Claude AI · STAN catalog".

## How it behaves

- The page sends the question, the last few chat turns, and the STAN catalog and knowledge base. The Worker adds the fixed rules and asks Claude (`claude-opus-5-5`, low effort, JSON answer).
- Claude recommends only experiences from the STAN catalog. Ids it returns that are not in the catalog are dropped by the page.
- If the Worker is down, slow (45 s) or refuses, the page answers with the built-in guide instead, so travellers always get an answer.
- Only requests from `https://iabdulazim.github.io` are accepted, with about 40 questions per visitor per hour. Change `ALLOWED_ORIGINS` in `worker.js` if the site moves to its own domain.
- Refusal fallback is on (`fallbacks: "default"`): if Claude declines a request on safety grounds, the API retries on another model. If your account does not have that option yet, the Worker retries without it.

## Cost

Each question sends about 5,000 tokens of catalog and rules and gets about 400 back, roughly USD 0.03 per question with Claude Opus 5.5. 1,000 investor and tester questions cost about USD 30. To cut cost, change `MODEL` to `claude-sonnet-5-5` (about half) in `worker.js`.
