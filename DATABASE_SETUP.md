# DATABASE_SETUP.md — Базаи маълумот

> **Аз куҷо гирифта шудааст:** схема аз коди JavaScript-и сайт (bundle) барқарор карда шуд — ҳамон
> номҳои entity ва ҳамон field-ҳое, ки сайт воқеан истифода мебарад. Мазмуни воқеӣ дар
> `data/seed.json` аст. Схемаи мошинхон дар `data/schema.json`.
>
> **Чӣ санҷида нашудааст:** навъҳои дақиқ (string/number), маҳдудиятҳо (required/unique), ва
> қоидаҳои RLS дар Base44. Инҳо бояд ҳангоми экспорти код тафтиш шаванд.

---

## 1. Entity-ҳо

| Entity | Вазифа | Дастрасӣ |
|---|---|---|
| `User` | Корбарон (донишҷӯ/админ) — системаи дохилии Base44 | auth |
| `SiteSettings` | Танзимоти сайт (1 сабт) | оммавӣ хондан |
| `Course` | Курс (1 сабти фаъол) | оммавӣ хондан |
| `Lesson` | Дарсҳо (модулҳо) | оммавӣ хондан |
| `FreeVideo` | Видеоҳои ройгон | оммавӣ хондан |
| `Faq` | Саволҳои маъмул | оммавӣ хондан |
| `BankCard` | Кортҳои бонкӣ барои пардохт | оммавӣ хондан |
| `Order` | Фармоишҳо | танҳо соҳиб + админ |

---

## 2. Field-ҳо

### SiteSettings
| Field | Навъ | Эзоҳ |
|---|---|---|
| `site_name` | string | «SUNIY TJ ACADEMY» |
| `logo_url` | string/null | |
| `whatsapp_number` | string | `+992911132772` |
| `telegram_username` | string | **ҳоло холӣ** |
| `telegram_link` | string | **ҳоло холӣ** |
| `hero_title`, `hero_subtitle` | string/null | |
| `hero_image_url` | string | |
| `intro_video_url` | string | **ҳоло холӣ** |
| `about_text` | string | |
| `contact_email` | string | **ҳоло холӣ** |

### Course
| Field | Навъ | Эзоҳ |
|---|---|---|
| `title` | string | |
| `subtitle` | string | |
| `description` | string | |
| `price` | number | 499 |
| `sale_price` | number | 299 |
| `promo_text` | string | «Нархи аксия» |
| `features` | array\<string\> | рӯйхати имкониятҳо |
| `image_url` | string | |
| `telegram_link` | string | **ҳоло холӣ** |
| `telegram_username` | string | **ҳоло холӣ** |
| `telegram_channel` | string/null | |
| `is_active` | boolean | |

### Lesson
| Field | Навъ | Эзоҳ |
|---|---|---|
| `module_title` | string | «Модули 1. Шиносоӣ бо зеҳни сунъӣ» |
| `module_order` | number | 1..5 |
| `lesson_order` | number | 1..3 |
| `title` | string | |
| `description` | string | ҳоло холӣ |

> Эзоҳ: дар код `video_url`-и дарсҳо дида нашуд — эҳтимол дарсҳо дар канали Telegram ҷойгиранд.

### FreeVideo
| Field | Навъ | Эзоҳ |
|---|---|---|
| `title` | string | |
| `description` | string | |
| `video_url` | string | YouTube (`https://youtu.be/...`) |
| `thumbnail_url` | string | `i.ytimg.com` |
| `sort_order` | number | |
| `is_active` | boolean | |

### Faq
| Field | Навъ | Эзоҳ |
|---|---|---|
| `question` | string | |
| `answer` | string | |
| `sort_order` | number | |
| `is_active` | boolean | |

### BankCard
| Field | Навъ | Эзоҳ |
|---|---|---|
| `bank_name` | string | «Амонатбанк», «Душанбе Сити» |
| `card_owner` | string | **ҳоло холӣ** |
| `card_number` | string | **ҳоло холӣ** |
| `account_number` | string | `988072511`, `911132772` |
| `note` | string | |
| `sort_order` | number | |
| `is_active` | boolean | |

### Order
| Field | Навъ | Эзоҳ |
|---|---|---|
| `order_number` | string | рақами фармоиш |
| `full_name` | string | номи харидор |
| `phone` | string | телефон |
| `telegram_username` | string | ихтиёрӣ |
| `course_title` | string | нусхаи номи курс |
| `amount` | number | маблағ (сомонӣ) |
| `status` | enum | `pending`, `payment_submitted`, `confirmed`, `rejected`, `access_granted` |
| `receipt_file_uri` | string | файли квитансия (**хусусӣ — stored privately**) |
| `admin_note` | string | сабаби рад кардан |
| `created_by_id` | string | корбари соҳиб (системавӣ) |
| `created_date` | datetime | системавӣ |

---

## 3. Танзим дар Base44 (осонтарин)

1. Ба Builder дароед → **Data / Entities**.
2. Entity-ҳои болоро бо field-ҳои боло созед.
3. Маълумотро аз `data/seed.json` дастӣ ё бо скрипт ворид кунед.

## 4. Танзим дар Postgres (муҳити дигар)

```sql
create table site_settings (
  id uuid primary key default gen_random_uuid(),
  site_name text not null,
  logo_url text,
  whatsapp_number text,
  telegram_username text,
  telegram_link text,
  hero_title text,
  hero_subtitle text,
  hero_image_url text,
  intro_video_url text,
  about_text text,
  contact_email text,
  created_at timestamptz default now()
);

create table courses (
  id uuid primary key default gen_random_uuid(),
  title text not null,
  subtitle text,
  description text,
  price numeric(10,2) not null default 0,
  sale_price numeric(10,2),
  promo_text text,
  features jsonb default '[]'::jsonb,
  image_url text,
  telegram_link text,
  telegram_username text,
  telegram_channel text,
  is_active boolean default true,
  created_at timestamptz default now()
);

create table lessons (
  id uuid primary key default gen_random_uuid(),
  module_title text not null,
  module_order int not null,
  lesson_order int not null,
  title text not null,
  description text,
  created_at timestamptz default now()
);

create table free_videos (
  id uuid primary key default gen_random_uuid(),
  title text not null,
  description text,
  video_url text not null,
  thumbnail_url text,
  sort_order int default 0,
  is_active boolean default true,
  created_at timestamptz default now()
);

create table faqs (
  id uuid primary key default gen_random_uuid(),
  question text not null,
  answer text not null,
  sort_order int default 0,
  is_active boolean default true,
  created_at timestamptz default now()
);

create table bank_cards (
  id uuid primary key default gen_random_uuid(),
  bank_name text not null,
  card_owner text,
  card_number text,
  account_number text,
  note text,
  sort_order int default 0,
  is_active boolean default true,
  created_at timestamptz default now()
);

create type order_status as enum
  ('pending','payment_submitted','confirmed','rejected','access_granted');

create table orders (
  id uuid primary key default gen_random_uuid(),
  order_number text unique not null,
  user_id uuid not null references auth.users(id),
  full_name text not null,
  phone text not null,
  telegram_username text,
  course_title text,
  amount numeric(10,2) not null,
  status order_status not null default 'pending',
  receipt_file_uri text,
  admin_note text,
  created_at timestamptz default now()
);
```

## 5. RLS (тавсия барои Postgres/Supabase)

```sql
alter table orders enable row level security;

-- корбар танҳо фармоишҳои худро мебинад
create policy "own orders read" on orders
  for select using (auth.uid() = user_id);

-- корбар танҳо фармоиши худро месозад
create policy "own orders insert" on orders
  for insert with check (auth.uid() = user_id);

-- админ ҳамаро мебинад/тағйир медиҳад
create policy "admin all" on orders
  for all using (
    exists (select 1 from profiles p where p.id = auth.uid() and p.role = 'admin')
  );

-- маълумоти оммавӣ: хондан ба ҳама
alter table courses enable row level security;
create policy "public read courses" on courses for select using (true);
```

Барои `lessons`, `free_videos`, `faqs`, `bank_cards`, `site_settings` — `select using (true)` барои ҳама,
ва `all` танҳо барои админ.

## 6. Ворид кардани маълумот аз `data/seed.json`

`data/seed.json` ин сохторро дорад:
```json
{ "entities": { "SiteSettings": [...], "Course": [...], "Lesson": [...] } }
```

Бо Python:
```python
import json, psycopg2
seed = json.load(open("data/seed.json"))["entities"]
# мисол барои faqs
for f in seed["Faq"]:
    cur.execute("insert into faqs (question, answer, sort_order, is_active) values (%s,%s,%s,%s)",
                (f["question"], f["answer"], f["sort_order"], f["is_active"]))
```

## 7. Муҳоҷират (migrations)

Дар лоиҳаи аслӣ файлҳои migration **нест** (Base44 схемаро худкор идора мекунад).
Барои муҳити нав SQL-и болоро ҳамчун `001_init.sql` гузоред.
