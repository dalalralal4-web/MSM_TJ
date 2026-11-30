# SOURCE_README.md — Ба куҷо коди аслӣ меравад

## Ҳолати ҳозира

Ин репозиторӣ **коди сарчашма надорад**. Ҳангоми сохтани ин баста дар он танҳо `README.md` буд.
Сайт дар Base44 Builder сохта шудааст ва коди он дар Base44 нигоҳ дошта мешавад.

## Чӣ тавр коди аслиро гирифтан мумкин (танҳо шумо)

### Роҳи 1 — API-и расмӣ (ZIP-и тайёр)

```bash
curl -L \
  -H "Authorization: Bearer <ТОКЕНИ_BASE44_ШУМО>" \
  "https://app.base44.com/api/apps/6b0d1fb3a307cc25f419f043/coding/export-to-zip" \
  -o SUNIY_TJ_ACADEMY_FULL_PROJECT.zip
```

- Бе токен: `401` (санҷида шуд).
- Токенро дар Base44: Profile → API keys (ё `base44 login`).

### Роҳи 2 — GitHub Integration

Дар Builder → **GitHub** → пайваст кардани репозиторий. Base44 тамоми кодро тела медиҳад.

### Роҳи 3 — Code view

Дар Builder бахши **Code** — файлҳоро нусхабардорӣ кунед.

---

## Баъд аз гирифтани код

ZIP-ро кушоед ва мундариҷаро ба ин репозиторӣ гузоред:

```
<репозиторӣ>/
├── README.md                  ← ин файлҳои ҳуҷҷат (нигоҳ доред)
├── EXPORT_AUDIT.md
├── ...
├── package.json               ← аз ZIP
├── vite.config.js             ← аз ZIP
├── index.html                 ← аз ZIP
├── src/                       ← аз ZIP
├── entities/                  ← аз ZIP (схемаи entity-ҳо)
└── functions/                 ← аз ZIP (server functions)
```

### Чеклисти баъд аз гузоштан

- [ ] `package.json`, `vite.config.*`, `index.html` ҳастанд
- [ ] `src/` пур аст (pages, components, api)
- [ ] `entities/*.json` ҳастанд (7 entity)
- [ ] `functions/` ҳастанд (фармоиш, пардохт, статус)
- [ ] `.env.example` пур карда шуд
- [ ] `npm install` бе хато гузашт
- [ ] `npm run dev` кор мекунад
- [ ] Тасвирҳо аз `media.base44.com` нусхабардорӣ шуданд
- [ ] README баъд аз дидани код нав карда шуд (агар чизе фарқ кунад)

### Чӣ тавр тафтиш кунам, ки код пурра аст

```bash
ls src/pages        # бояд ҳама роутҳо бошанд
ls entities         # бояд Course.json, Lesson.json, Order.json ... бошанд
ls functions        # бояд функсияҳои фармоиш бошанд
```
