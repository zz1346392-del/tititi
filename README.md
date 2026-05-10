# 🪙 TiTi Coin Bot — Complete Deployment Guide

## Kya kya features hain?
- ✅ Professional TiTi branding aur visuals
- ✅ Daily tap (+100 credits, roz)
- ✅ Streak system (3-day, 7-day, 30-day bonuses)
- ✅ Referral system (+500 per invite — auto verify)
- ✅ 5 missions (channel join verify hota hai automatically)
- ✅ Wallet + level system (5 levels)
- ✅ Progress bar har level ke liye
- ✅ Leaderboard (top 10 + aapki rank)
- ✅ How it works page
- ✅ Admin: /stats, /broadcast, /addcredits
- ✅ Auto task completion (tap milestones, credit goals)

---

## STEP 1 — Naya Token lena

1. Telegram mein @BotFather kholo
2. `/newbot` type karo (ya `/mybots` agar bot already hai)
3. Bot ka naam likho: `TiTi Coin`
4. Username likho: `TiTiMinerBot` (ya jo available ho)
5. Token copy karo — yaise dikhta hai:
   ```
   1234567890:AABBccDDeeFFggHH...
   ```

---

## STEP 2 — GitHub par upload

1. github.com par free account banao
2. "New repository" → naam: `titibot` → Public → Create
3. "uploading an existing file" click karo
4. Yeh files drag karo:
   - `bot.py`
   - `requirements.txt`
   - `Procfile`
5. "Commit changes" karo

---

## STEP 3 — Railway par deploy

1. **railway.app** kholo
2. "Start a New Project" → "Deploy from GitHub repo"
3. GitHub se login karo → `titibot` repo select karo
4. Deploy shuru ho jayega

---

## STEP 4 — Environment Variables set karo

Railway mein apne project mein jaao → **Variables** tab:

| Variable Name | Value |
|--------------|-------|
| `BOT_TOKEN` | Aapka token @BotFather se |
| `BOT_USERNAME` | `TiTiMinerBot` (@ ke bina) |
| `ADMIN_ID` | `5517506058` |

Variables save karo → bot automatically restart hoga.

---

## STEP 5 — Test karo

Telegram mein `@TiTiMinerBot` dhundho → `/start` bhejo
Sab kuch kaam karna chahiye!

---

## Admin Commands

| Command | Kaam |
|---------|------|
| `/stats` | Users, active, credits sab dekho |
| `/broadcast <message>` | Sab users ko message |
| `/addcredits <user_id> <amount>` | Kisi ko manually credits do |

---

## Tasks customize karna

`bot.py` mein `init_db()` function mein yeh section dhundho:

```python
(1, "Join TiTi Channel", "Official channel join karo", 500, CHANNEL_LINK, "📢"),
```

Reward aur description apne hisaab se badlo.

---

## Sounds ke baray mein

Telegram bots standard sounds nahi bhej sakte directly — lekin
jab user tap karta hai to bot vibrate/sound effect deta hai
automatically Telegram ki notification sound se.

Agar aap WebApp banana chahein (jaise TapSwap ka actual tapping screen),
to woh alag step hai — batao to woh bhi banata hoon!

---

## Coin Launch Plan

Jab 10,000+ users ho jayein:
1. TON blockchain par free token create karo → https://minter.ton.org
2. Rate set karo: 1,000 credits = 1 TiTi Coin
3. `/broadcast` se announce karo
4. DEX (decentralized exchange) par list karo

---

## Support
Koi masla ho to batao!
