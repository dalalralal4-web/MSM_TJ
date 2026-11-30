# SUNIY TJ ACADEMY — Бастаи экспорт ва ҳуҷҷатҳо

> **Хондани ҳатмӣ, то ҳама чиз равшан шавад.**
>
> Ин репозиторӣ **коди сарчашмаи (source code) сайтро надорад**. Дар вақти сохтани ин баста, репозиторий
> `dalalralal4-web/MSM_TJ` танҳо як файли `README.md` дошт ва дигар ҳеҷ файле надошт.
> Сайти зиндаи `https://suniy-learn-hub.base44.app` дар **Base44 Builder** сохта шудааст ва коди он
> дар Base44 нигоҳ дошта мешавад, на дар GitHub. Аз ин муҳит (sandbox) дастрасӣ ба коди он имконнопазир аст.
>
> Пас, дар ин баста **чизҳои воқеан сохташуда** ҳастанд:
>
> 1. `EXPORT_AUDIT.md` — санҷиши пурраи сайт аз берун (ҳама саҳифаҳо, тугмаҳо, RLS, хатогиҳо).
> 2. `DATABASE_SETUP.md` + `data/schema.json` — сохтори пурраи базаи маълумот, ки аз коди сайт барқарор шуд.
> 3. `data/seed.json` — мазмуни воқеии ҳозираи сайт (курс, дарсҳо, видеоҳо, саволҳо, кортҳо, танзимот).
> 4. `INSTALLATION.md`, `DEPLOYMENT.md`, `ENVIRONMENT_VARIABLES.md`, `.env.example`.
> 5. `AI_CONTINUATION_PROMPT.md` — дастур барои AI-и навбатӣ.
> 6. `SOURCE_README.md` — ба куҷо коди аслӣ гузошта мешавад.
>
> **Барои гирифтани ZIP-и аслии коди сарчашма** як қадам лозим аст, ки танҳо шумо метавонед иҷро кунед
> (ба токени Base44-и худ ниёз дорад). Дастури дақиқ дар поён ва дар `SOURCE_README.md` оварда шудааст.

---

## 1. Ин сайт чист?

**SUNIY TJ ACADEMY** — платформаи тоҷикии омӯзиши зеҳни сунъӣ (AI). Сайт курси видеоӣ мефурӯшад:

- саҳифаи асосӣ бо муаррифӣ, омор ва видеоҳои ройгон;
- барномаи курс (модулҳо ва дарсҳо);
- сабти ном / воридшавӣ бо email ва Google;
- фармоиш → пардохт бо корти бонкӣ → бор кардани квитансия → тасдиқи админ → дастрасӣ ба курс дар Telegram;
- кабинети донишҷӯ ва панели админ.

## 2. Функсияҳои сайт (воқеӣ, санҷидашуда)

| Функсия | Ҳолат |
|---|---|
| Саҳифаҳои оммавӣ: `/`, `/course`, `/videos`, `/faq`, `/contact`, `/privacy`, `/terms` | Кор мекунанд |
| Сабти ном: `/register`, воридшавӣ: `/login`, барқарорсозии рамз: `/forgot-password`, `/reset-password` | Кор мекунанд |
| Google OAuth + email/рамз | Мавҷуд аст |
| MFA (тасдиқи дуқадама) | Мавҷуд аст |
| Фармоиш: `/checkout` (танҳо барои воридшудагон) | Кор мекунад |
| Пардохт: `/payment/:orderId` — кортҳои бонкӣ + бор кардани квитансия | Кор мекунад, вале рақами корт холӣ аст (ниг. аудит) |
| Кабинети донишҷӯ: `/dashboard` | Кор мекунад |
| Панели админ: `/admin` (омор), `/orders` (фармоишҳо) | Танҳо барои role=admin |
| Танзимот: `/settings` (маълумоти сайт, кортҳо, саволҳо) | Танҳо барои админ |
| Идоракунии курс ва дарсҳо (Course/Lesson CRUD) | Танҳо барои админ |
| Видеоҳои ройгон (YouTube) | 3 видео, на 4 (ниг. аудит) |
| WhatsApp | Линки `wa.me/992911132772` кор мекунад |
| Telegram | **Танзим нашудааст** — линк холӣ аст (ниг. аудит) |

## 3. Технологияҳо

- **Frontend:** React + Vite, JavaScript/JSX, React Router, TanStack Query, Tailwind CSS, Lucide icons.
- **Платформа:** Base44 (Base44 SDK) — Authentication, Entities (базаи маълумот), Server Functions (backend), File Storage, Media CDN.
- **Шрифтҳо:** Manrope, Unbounded (Google Fonts).
- **Видео:** YouTube (embed).
- **Пардохт:** гузаронидани дастӣ ба корти бонкӣ + бор кардани квитансия. Даргоҳи пардохти онлайн (Stripe ва ғ.) **нест**.

## 4. Чӣ тавр лоиҳаро дар компютери худ кушоям?

1. ZIP-и коди аслиро гиред (бахши 9-ро бинед).
2. ZIP-ро кушоед:
   ```bash
   unzip SUNIY_TJ_ACADEMY_SOURCE.zip
   cd <папкаи лоиҳа>
   ```
3. Node.js 20+ насб кунед.

## 5. Чӣ тавр dependency-ҳоро насб кунам?

```bash
npm install
```
(агар `pnpm-lock.yaml` бошад — `pnpm install`; агар `yarn.lock` бошад — `yarn`)

## 6. Чӣ тавр базаи маълумот пайваст мешавад?

Ду роҳ:

- **Дар Base44 (осонтарин):** база дар Base44 автоматӣ аст. Танзими entity-ҳо дар `DATABASE_SETUP.md`.
- **Дар муҳити дигар (Postgres/MySQL/Supabase):** схема дар `data/schema.json` ва SQL-и намунавӣ дар
  `DATABASE_SETUP.md` оварда шудааст. Мазмуни ҳозира дар `data/seed.json` аст.

## 7. Чӣ тавр сайтро оғоз кунам?

```bash
npm run dev
```
Барои лоиҳаҳои Base44 инчунин:
```bash
npm install -g base44@latest
base44 login
base44 link     # лоиҳаро бо app-id-и Base44 пайваст мекунад
base44 dev
```

## 8. Чӣ тавр сайтро онлайн кунам?

Ду варианти асосӣ дар `DEPLOYMENT.md`:
1. **Дар Base44** — тугмаи Publish дар Builder.
2. **Дар муҳити дигар** — `npm run build` + хостинги статикӣ (Vercel/Netlify/Cloudflare Pages),
   вале аввал қисмҳои вобаста ба Base44 (auth, entities, functions, файлҳо) бояд иваз карда шаванд.

## 9. Чӣ тавр ZIP-и аслии коди сарчашмаро гирам? (муҳим!)

Ин кор танҳо аз ҳисоби шумо имконпазир аст, чунки ба **токени Base44** ниёз дорад. Се роҳ ҳаст:

### Роҳи 1 — API-и расмӣ (тезтарин, ZIP-и тайёр медиҳад)

Base44 API-и расмии экспорт дорад: `GET /api/apps/{app_id}/coding/export-to-zip`

```bash
# app_id-и сайтро доред: 6b0d1fb3a307cc25f419f043
curl -L \
  -H "Authorization: Bearer <ТОКЕНИ_BASE44_ШУМО>" \
  "https://app.base44.com/api/apps/6b0d1fb3a307cc25f419f043/coding/export-to-zip" \
  -o SUNIY_TJ_ACADEMY_FULL_PROJECT.zip
```

Бе токен ин суроға `401` медиҳад (санҷида шуд), яъне бе иҷозати шумо кор намекунад.

### Роҳи 2 — GitHub Integration (тавсия дода мешавад)

Дар Base44 ба лоиҳаи `suniy-learn-hub` дароед → бахши **GitHub** (ё Code/Export) → репозиториро пайваст кунед.
Base44 тамоми кодро ба GitHub тела медиҳад. Баъд:
```bash
git clone https://github.com/<аккаунти_шумо>/<репозиторий>.git
```

### Роҳи 3 — Code view дар Builder

Дар Builder бахши **Code** -ро кушоед ва файлҳоро аз он ҷо нусхабардорӣ кунед.

Баъд аз гирифтани код, онро ба ин репозиторӣ гузоред (ниг. `SOURCE_README.md`).

## 10. Кадом танзимотро иваз кардан лозим?

Ҳамааш дар `data/seed.json` ва `ENVIRONMENT_VARIABLES.md`:

- `SiteSettings`: `whatsapp_number`, `telegram_username`, `telegram_link`, `intro_video_url`
- `Course`: `telegram_link`, `telegram_username`, `price`, `sale_price`
- `BankCard`: `card_number`, `card_owner` (ҳоло холӣ!)
- Токенҳо ва app-id дар `.env`

## 11. Кадом API ё credentials лозиманд?

- **Base44:** `app_id` + токен/сессия (барои auth, entities, functions).
- **Google OAuth:** client id/secret (барои «Воридшавӣ бо Google»).
- **YouTube:** ҳеҷ калид лозим нест (embed-и оммавӣ), вале видеоҳо бояд оммавӣ бошанд.
- **SMTP / email-сервис:** барои барқарорсозии рамз ва огоҳиномаҳо (дар Base44 дохилӣ аст; дар муҳити дигар лозим мешавад).
- **Пардохт:** дар ҳоли ҳозир даргоҳ нест; агар Stripe хоҳед — калидҳои Stripe лозим мешаванд.

## 12. Кадом қисмҳо ба сервисҳои беруна вобастаанд?

| Қисм | Вобастагӣ |
|---|---|
| Воридшавӣ | Base44 Auth (+ Google) |
| Базаи маълумот | Base44 Entities |
| Backend (фармоиш, пардохт, статус) | Base44 Server Functions |
| Квитансияҳо | Base44 File Storage (хусусӣ — **stored privately**) |
| Тасвирҳо | `media.base44.com` CDN — **бояд нусхабардорӣ шаванд** |
| Видеоҳо | YouTube |
| Паёмҳо | WhatsApp (линк), Telegram (танзим нашудааст) |

---

## Файлҳои баста

```
README.md                     ← ин файл
EXPORT_AUDIT.md               ← санҷиши пурраи сайт + хатогиҳои ёфтшуда
INSTALLATION.md               ← насб дар компютер
DEPLOYMENT.md                 ← онлайн кардан
DATABASE_SETUP.md             ← базаи маълумот
ENVIRONMENT_VARIABLES.md      ← ҳамаи тағйирёбандаҳо
.env.example                  ← намунаи танзимот (бидуни маълумоти махфӣ)
AI_CONTINUATION_PROMPT.md     ← дастур барои AI-и навбатӣ
SOURCE_README.md              ← ба куҷо коди аслӣ меравад
data/schema.json              ← схемаи entity-ҳо (аз код барқароршуда)
data/seed.json                ← мазмуни воқеии ҳозира
```

## Маҳдудиятҳо (бо ростӣ)

- Коди сарчашма дар ин баста **нест** — он дар Base44 аст ва танҳо бо токени шумо гирифта мешавад.
- Номҳои дақиқи server functions ва RLS-и backend аз берун дида намешаванд; онҳо дар
  `DATABASE_SETUP.md` ҳамчун «бояд тафтиш шавад» қайд шудаанд.
- Санҷиши мобилӣ ва ҷараёни пурраи фармоиш (бо аккаунти воқеӣ) аз берун гузаронида нашуд.
