# DEPLOYMENT.md — Сайтро онлайн кардан

## Варианти 1 — Base44 (осонтарин ва бе тағйирот)

Сайт аллакай дар Base44 кор мекунад: `https://suniy-learn-hub.base44.app`.

1. Ба Builder-и лоиҳа дароед.
2. Тугмаи **Publish** -ро пахш кунед.
3. Домени худро пайваст кунед (агар лозим): Settings → Domain.

**Бартарӣ:** auth, база, functions ва файлҳо худкор кор мекунанд.
**Камӣ:** вобастагӣ ба платформаи Base44.

---

## Варианти 2 — Хостинги статикӣ (Vercel / Netlify / Cloudflare Pages)

Лоиҳаи Base44 бо Vite сохта мешавад, пас build-и статикӣ мумкин аст — **аммо** танҳо агар
қисмҳои вобаста ба Base44 иваз карда шаванд.

### 2.1. Чӣ бояд иваз шавад

| Қисм | Дар Base44 | Ба ҷои он |
|---|---|---|
| Authentication | Base44 Auth (email, Google, MFA) | Supabase Auth / Clerk / Auth.js |
| База | Base44 Entities | Supabase / Postgres + API |
| Backend (фармоиш, пардохт, статус) | Base44 Server Functions | API routes (Next.js) / Express / Supabase Edge Functions |
| Файлҳо (квитансия) | Base44 File Storage (хусусӣ) | Supabase Storage (bucket private) / S3 |
| Тасвирҳо | media.base44.com | CDN-и худ |

### 2.2. Қадамҳо (Vercel)

```bash
npm run build          # папкаи dist/ сохта мешавад
npm install -g vercel
vercel                 # лоиҳаро тела медиҳад
```

Дар Vercel:
1. Repository-ро пайваст кунед.
2. Build command: `npm run build`
3. Output directory: `dist`
4. Environment variables-ро илова кунед (ниг. `ENVIRONMENT_VARIABLES.md`).
5. Deploy.

### 2.3. Муҳим

- `sitemap.xml` ва `robots.txt`-ро илова кунед (ҳоло нестанд).
- Домени навро дар Google OAuth (Authorized redirect URIs) илова кунед.
- Агар база дар Base44 монад, ҳамин тавр кор мекунад — танҳо фронтенд дар хостинги нав.

---

## Варианти 3 — VPS (Docker / nginx)

```bash
npm run build
# dist/ -ро ба сервер гузоред
# nginx-ро ба dist/ равона кунед
```

Намунаи nginx:
```nginx
server {
  listen 80;
  root /var/www/suniy/dist;
  index index.html;
  location / { try_files $uri $uri/ /index.html; }
}
```

---

## Санҷиши баъд аз deploy

1. `/` кушояд ва тасвирҳо намоиш дода шаванд.
2. `/register` ва `/login` кор кунанд.
3. `/checkout` ба воридшавӣ равон кунад.
4. Фармоиши санҷишӣ сохта шавад ва дар `/orders` пайдо шавад.
5. HTTPS кор кунад.
6. `robots.txt` ва `sitemap.xml` дастрас бошанд.
