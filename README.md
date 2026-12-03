# Fridge Chef

Game-style AI recipe app. One static page + one serverless function. No dependencies.

Features: 4 chef personalities, Fridge Score + roast, twist wheel and daily challenge,
step-by-step cook mode with timers, XP / levels / streaks / badges (saved in the browser),
downloadable share card, Post on X button.

## Deploy free on Vercel (about 5 minutes)

1. Put this folder in a GitHub repo (or run `npx vercel` in it).
2. Import the repo at vercel.com/new.
3. Add ONE environment variable:
   - **Free:** `GEMINI_API_KEY` (create a key at aistudio.google.com, no credit card). Optional `GEMINI_MODEL` to pick a model.
   - Or paid: `ANTHROPIC_API_KEY` (console.anthropic.com).
   If both are set, Gemini is used.
4. Deploy and send the `.vercel.app` link to Frank.

Tip: set a monthly spend limit on the API key so a viral post cannot surprise you.

## Adgentek ad slot

`index.html` has an empty `<div id="ad-slot">` right under the recipe, the moment people are
reading and cooking. After Adgentek approves the app, point your AI coding tool at their docs
and have it render the labeled "Sponsored" ad inside that div.
