# Firestore rules for Hikma Assistant — DO NOT REPLACE the current rules

**መጀመሪያ ይህን አንብብ: ምንም መተካት አያስፈልግም!**

Anu's current rules (in project `my-ai-eaf27`, pasted 29 Nov 2026) already allow
all four collections this bot uses — the rules are per-collection
(`match /bot_settings/{doc}` means ANY document in that collection), so
Hikma's docs are already covered:

- `bot_settings/8930398755` (Hikma's mode) — allowed by `match /bot_settings/{doc}`
- `bot_profiles/{chatId}` — allowed by `match /bot_profiles/{doc}`
- `bot_paused_inbox/{chatId}` — allowed by `match /bot_paused_inbox/{doc}`
- `bot_analytics/{date}` — allowed by `match /bot_analytics/{doc}`

**Do NOT paste the snippet below as a replacement** — it would DELETE the
`users` and `telegram_users` rules that Anu web chat sync needs, plus
`bot_memory`, `bot_status`, `bot_introduced`, `bot_ratelimits`. Only use it
if you open the Rules tab and one of the four collections above is missing —
and then ADD only the missing line(s) to the existing rules, never delete
the other lines.

```javascript
// Add ONLY if missing from the current rules:
match /bot_settings/{doc} { allow read, write: if true; }
match /bot_profiles/{doc} { allow read, write: if true; }
match /bot_paused_inbox/{doc} { allow read, write: if true; }
match /bot_analytics/{doc} { allow read, write: if true; }
```

Full current rules live in `firestore-rules-fix.md` (Anu repair workspace).
