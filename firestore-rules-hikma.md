# Firestore rules for Hikma Assistant (only if /pause says "Firestore rule የለም")

If Anani reuses his own Firebase project `my-ai-eaf27`, the bot writes to these
collections: `bot_settings`, `bot_profiles`, `bot_paused_inbox`, `bot_analytics`.
Anu's existing rules may only allow Anu's own docs — if Hikma's `/pause` fails
with 403 PERMISSION_DENIED, paste the rules below in the Firebase console
(project `my-ai-eaf27` → Firestore Database → Rules → Publish). They allow
exactly the four collections this bot uses, nothing else.

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /bot_settings/{doc} { allow read, write: if true; }
    match /bot_profiles/{doc} { allow read, write: if true; }
    match /bot_paused_inbox/{doc} { allow read, write: if true; }
    match /bot_analytics/{doc} { allow read, write: if true; }
  }
}
```

Note: these rules are per-collection, not per-bot — Anu and Hikma share the
same four collections when they share one project, but their docs are separate
(Hikma's mode lives in `bot_settings/8930398755`, Anu's in `bot_settings/global`,
per-person profiles are keyed by chat id), so one bot never changes the other's
mode. A separate Firebase project for Hikma removes the sharing entirely.
