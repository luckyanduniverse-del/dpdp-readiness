# DPDP readiness register (prototype)
Sample data only. The checks are simplified scenario rules, not an official legal determination.
Rules decide Pass/Fail/Unknown. The LLM (Gemini) only explains a finding.

## Deploy on Vercel
1. Push these files to a GitHub repository (keep the `api` folder).
2. In Vercel, import the repository.
3. Add the environment variable `GEMINI_API_KEY` (optional: `GEMINI_MODEL`).
4. Deploy. If you add the variable later, redeploy.

Never put the API key in the code or in GitHub.
