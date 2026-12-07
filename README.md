# Rout-Roman — PWA-планувальник рутин

Чистий скелет застосунку для **власного** використання: усі ключі, акаунти й сервери — ваші. У коді немає жодних чужих даних, адрес чи секретів; перший запуск — порожній планувальник.

React 19 + Vite + TypeScript + Tailwind v4 + Recharts. Дані в `localStorage` (експорт/імпорт JSON), офлайн через service worker, синхронізація між пристроями через **ваш** Google Drive, push-сповіщення через **ваш** Cloudflare Worker (необов'язково), хостинг — **ваш** GitHub Pages.

## Швидкий старт (локально)
```bash
npm install
npm run dev            # http://localhost:5173
npm test               # Vitest
npm run typecheck
npm run build
```
Без жодного налаштування додаток уже працює: справи, повтори, нагадування в додатку, таймер «Почати / Завершити», графіки, експорт/імпорт JSON. Хмарні можливості вмикаються кроками нижче.

## Вкладки (клавіші 1–5, `N` нова справа, `T` до сьогодні)
☀️ День · 🗓️ Тиждень · 💼 Work (картки вашого Trello) · 📈 Графіки · ⚙️ Ще (push, Google Drive, Календар, Trello, дані).

## Що вміє
- Справи й рутини (разово / щодня / дні тижня / кожні N днів / щороку), статуси (виконано, частково, пропущено, перенесено), прострочені й пропущені підсвічуються рожевим із червоною рамкою.
- **Нагадування за 5 хв** (`REMIND_LEAD_MIN`, `src/lib/reminders.ts`) → вікно **«Почати / Завершити»** → таймер зворотного відліку → сигнал кожні 5 хв після завершення часу, доки не «Завершити». Витрачений час (`spentSec`) іде в «Графіки → Час із таймера».
- Графіки: виконання, серії (дні з виконанням ≥ 80%), категорії, час із таймера.
- Автосинхронізація кожні 5 хв (`AUTO_SYNC_MS`) Drive / Календаря / Trello, кнопки ручної синхронізації лишаються.
- Довірений пристрій 90 днів (якщо ввімкнено обмеження за поштою), автоматичний вхід у Google, `ErrorBoundary` на вкладках.

## Підключення ваших ресурсів (по черзі, усе необов'язкове)

### 1. GitHub Pages (хостинг)
1. Репозиторій на вашому GitHub-акаунті → **Settings → Pages → Source: GitHub Actions**.
2. Пуш у `main` запускає `.github/workflows/deploy.yml` (тести, збірка з `BASE=/<назва-репозиторію>/`, публікація).
3. Адреса: `https://<ваш-акаунт>.github.io/<назва-репозиторію>/`. На iPhone: Safari → «Поділитися» → «На екран Додому» (iOS 16.4+); на Android — «Встановити додаток».

### 2. Google (Drive-синхронізація, Календар, вхід)
1. [console.cloud.google.com](https://console.cloud.google.com) → новий проєкт → **Library** → увімкнути **Google Drive API** і **Google Calendar API**.
2. **OAuth consent screen**: External, свою пошту додати в **Test users**.
3. **Credentials → OAuth client ID → Web application**; **Authorized JavaScript origins**: `http://localhost:5173` і `https://<ваш-акаунт>.github.io`.
4. Client ID — у змінну репозиторію `VITE_GOOGLE_CLIENT_ID` (Settings → Secrets and variables → Actions → **Variables**) і/або в `.env.local` (див. `.env.example`), або введіть у «Ще → Синхронізація».
5. *(Необов'язково)* обмеження доступу лише вашою поштою: `npm run lock -- ваша@пошта` → хеш у змінну `VITE_ALLOWED_EMAIL_SHA256`.

### 3. Push-сповіщення при закритому додатку (Cloudflare Worker)
Безкоштовний акаунт Cloudflare; інструкція й API — у [push-worker/README.md](push-worker/README.md). Коротко: `cd push-worker && npm install && npx wrangler login`, створити KV `STATE`, згенерувати VAPID (`npm run vapid`), додати секрети, `npx wrangler deploy`, адресу Worker записати в змінну репозиторію `VITE_PUSH_URL`. У `push-worker/wrangler.toml` замініть `REPLACE_WITH_KV_ID` і `REPLACE_WITH_GITHUB_USER`. Далі на кожному пристрої: «Ще → Сповіщення (push) → Увімкнути».
Коли `VITE_PUSH_URL` задано, події Google Календаря створюються без нагадувань (сповіщає лише ваш додаток); без нього нагадування за 5 хв робить Календар.

### 4. Trello
«Ще → Trello»: ваш API key і токен (https://trello.com/power-ups/admin; токен зі `scope=read,write`), у *Allowed origins* ключа — `http://localhost:5173` і `https://<ваш-акаунт>.github.io`. Ключ і токен зберігаються лише в браузері пристрою.

## Структура
```
src/            App, store, sync, calendar, trello (провайдери), types, seed (демо-дані за кнопкою)
src/components/ вкладки й UI + хуки useReminders / useSession / usePushSync
src/lib/        чиста логіка: schedule, stats, reminders, timer, push, calendar, trello, drive, merge, storage, date, gate, notify
public/         іконки PWA, notify-sw.js (push і кнопки сповіщень)
push-worker/    Cloudflare Worker (cron щохвилини + Web Push)
scripts/        gen-icons.mjs, lock.mjs
```

## Відомі обмеження
- Токен Google без власного сервера живе ~1 год; на iOS іноді потрібен один дотик для входу.
- iOS не показує кнопок у push-сповіщеннях веб-додатків: дотик відкриває додаток на вікні «Почати / Завершити».
- Автосинхронізація працює, поки додаток відкритий; push-нагадування й сигнали таймера — і при закритому.
