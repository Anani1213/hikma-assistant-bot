# Hikma Assistant Bot — @HikmaAssistant_bot

Anu clone for Hikma (owner Telegram ID `8930398755`, Premium — confirmed 29 Nov 2026).
Bot display name: **HikmaAi**, username: **@HikmaAssistant_bot**.
Base: Anu `business_bot.js`, 29 Nov 2026 version. Syntax checked with `node --check` — OK.

## What was changed from Anu
- Identity: bot name `Hikma Assistant`, owner `Hikma` (env `BOT_NAME`, `OWNER_NAME`).
- Webhook default does **NOT** point at Anu's deployment — set `ANU_WEBHOOK_URL` to this project's URL.
- Mode lives in Firestore `bot_settings/<OWNER_CHAT_ID>` (not `global`), global style in `bot_profiles/<OWNER_CHAT_ID>-global` — Hikma's STOP never pauses Anu.
- Firebase project is env `FIREBASE_PROJECT_ID` — use a **separate** Firebase project for Hikma if possible. If you reuse Anani's `my-ai-eaf27`, memory/profiles/analytics for the same customers are still shared.
- System prompt says Hikma is a woman (she/her) — "who is Hikma?" → "a wonderful Ethiopian woman", "tell her", Amharic "አንች ማነሽ?" → "እኔ የHikma assistant ነኝ". Identity: never says Gemini/model names — "I'm Hikma Assistant, Hikma's AI assistant".
- Reply prefix is `hiku bot: `.
- Default Gemini model is `gemini-3.8-flash` (same as Anu).

## Later — just add the keys (no code change needed)
Firebase, Groq and Cerebras are already fully wired in the code. When Anani
likes it, he only adds these in Vercel → Settings → Environment Variables →
Redeploy, and they work directly:
- `FIREBASE_API_KEY` (Anani's, from the Anu project) — memory, per-person
  learning, /pause persistence, Contacts/Drafts/Stats start working at once.
  Project defaults to `my-ai-eaf27`, so `FIREBASE_PROJECT_ID` is optional.
- `GROQ_API_KEY` (Anani's) — 2nd AI fallback, so the bot never goes silent
  when Gemini fails.
- `CEREBRAS_API_KEY` (optional 3rd fallback).
- If `/pause` then fails with "Firestore rule የለም", open the current rules
  and ADD only the missing lines from `firestore-rules-hikma.md` — never
  replace the whole rules (Anu's current rules already allow all four
  collections, so most likely nothing is needed at all).

## Files for the new Vercel project
- `api/business_bot.js` — the bot (Vercel Serverless Function, Node 20+, ESM, no npm packages)
- `package.json` — `{"type":"module"}` only
- `firestore-rules-hikma.md` — Firestore rules to paste only if /pause fails with 403

## New Vercel project — steps
1. GitHub: new repo `hikma-assistant-bot`, upload these two files (`api/business_bot.js`, `package.json`), commit.
2. Vercel: Add New → Project → Import that repo → Deploy (first deploy can be with placeholder env vars, then set the real ones and redeploy).
3. Vercel → Project → Settings → Environment Variables — add these (token/key values go **only** here, never in chat):

| Variable | Value |
|---|---|
| `BUSINESS_BOT_TOKEN` | Token from BotFather for @HikmaAssistant_bot |
| `OWNER_CHAT_ID` | `8930398755` |
| `OWNER_NAME` | `Hikma` |
| `BOT_NAME` | `Hikma Assistant` |
| `GEMINI_API_KEY` | Hikma's own free key from Google AI Studio, or reuse Anani's |
| `GROQ_API_KEY` | Reuse Anani's, or Hikma's own (2nd AI fallback) |
| `FIREBASE_API_KEY` | From Hikma's Firebase project (or Anani's, see warning above) |
| `FIREBASE_PROJECT_ID` | Hikma's Firebase project ID (or `my-ai-eaf27` if shared) |
| `ANU_WEBHOOK_URL` | `https://<this-project>.vercel.app/api/business_bot` — set after first deploy, then redeploy |
| `ANU_APP_URL` | `https://<this-project>.vercel.app` (optional) |

4. Check health: open `https://<this-project>.vercel.app/api/business_bot?health=1` — must show `"ok":true`, `botToken:true`, `ownerId:true`, `gemini:true`.
5. Set webhook: Hikma messages @HikmaAssistant_bot with `/webhook set` (owner command), or Anani sets it once via the Telegram API with the token. Then Hikma sends `/mode` — must say START.
6. Hikma only, on her phone: Telegram → Settings → Telegram Business → Chatbots → add @HikmaAssistant_bot. Without this step the bot cannot reply on her behalf.

## Owner commands (Hikma, in the bot chat)
- `/pause [reason]` — stop auto-replies (bot still learns + drafts, silently)
- `/resume` — start again
- `/mode`, `/contacts`, `/drafts`, `/webhook`, `/test <chatId> <message>`

## Status (30 Nov 2026)
- Deployed: `hikma-assistant-bot.vercel.app`, health `ok:true`, webhook set.
- Still to do: Hikma connects the bot in Telegram Business → Chatbots, live
  test with a friend's message, token revoke (token was pasted in chat once),
  and the keys in "Later — just add the keys" above.
