# rout-roman-push — Web Push для Rout-Roman

Cloudflare Worker: приймає від застосунку розклад нагадувань і таймер, щохвилини (cron `* * * * *`) надсилає Web Push на підписані пристрої (iPhone/Apple Watch, Mac, Android). Адреса: з'явиться після `wrangler deploy` (https://rout-roman-push.<ваш-субдомен>.workers.dev) — запишіть її у змінну репозиторію `VITE_PUSH_URL`.

## API (усе, крім `/health` і `/config`, потребує `Authorization: Bearer <Google access token власника>`)
| Метод | Шлях | Що робить |
|---|---|---|
| GET | `/health` | `{ok:true}` |
| GET | `/config` | публічний VAPID-ключ |
| POST | `/subscribe` | `{subscription}` — додати пристрій |
| POST | `/unsubscribe` | `{endpoint}` |
| PUT | `/schedule` | `{items:[{id,at,title,body,key,tag}]}` — замінити розклад |
| PUT / DELETE | `/timer` | `{key,title,endAt}` / скасувати таймер (сигнал кожні 5 хв після `endAt`) |
| POST | `/test` | тестовий push на всі пристрої |

Стан у KV `STATE`: `subs`, `schedule`, `sent`, `timer`. Файли: `src/core.ts` (чиста логіка, тести в `../src/lib/push.test.ts`), `src/index.ts` (HTTP + cron).

## Розгортання / оновлення
Покроково з поясненнями — у кореневому README (крок 5). Коротко:
```bash
npm install
npx wrangler login
npx wrangler kv namespace create STATE     # id → wrangler.toml (REPLACE_WITH_KV_ID)
# у wrangler.toml: ALLOWED_ORIGINS (ваш https://<акаунт>.github.io) і VAPID_SUBJECT (mailto:ваша@пошта)
npx wrangler deploy                        # спершу деплой, потім секрети
npm run vapid                              # пара ключів VAPID
npx wrangler secret put VAPID_PUBLIC
npx wrangler secret put VAPID_PRIVATE
npx wrangler secret put ALLOWED_EMAIL_SHA256   # хеш пошти: npm run lock -- you@gmail.com у корені (значення після «=»)
```
Зміна VAPID-ключів знецінює всі підписки: на кожному пристрої треба вимкнути й знову увімкнути push. Секрети (`VAPID_PRIVATE`) не комітяться.

## Діагностика
- `npx wrangler tail` — журнал у реальному часі.
- «Сервер push не впустив» у застосунку → пошта Google не збігається з хешем у `ALLOWED_EMAIL_SHA256`.
- Тест не приходить на iPhone → застосунок має бути відкритий з іконки на головному екрані, сповіщення дозволені, iOS ≥ 16.4.
