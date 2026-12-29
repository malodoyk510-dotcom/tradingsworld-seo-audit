# Полный глубокий SEO-аудит сайта tradingsworld.com («Мир Трейдинга»)

Дата аудита: 29.12.2026  
Целевой домен: `https://tradingsworld.com/`  
Выявленный технологический стек: 1С-Битрикс (основной шаблон `/local/templates/main/` + движок Bitrix Sites24/Landing для раздела `/o-nas/`), Nginx, PHP (`PHPSESSID`, `BITRIX_ST_SALE_UID`)  
Тип бизнеса и риск-профиль: EdTech / финансовое обучение трейдингу и продажа торгового софта (индикаторы/советники) — **строгая YMYL-тематика (финансы)**

---

## 1. Executive Verdict (Главный вывод)

**Диагноз:** Сайт `tradingsworld.com` обладает сильным базовым активом — чистый SSR HTML (2 206 слов без JS), 1 462 уникальных URL в валидной структуре карт сайта (694 термина словаря, 393 статьи журнала, 177 материалов базы знаний, 153 обзора книг, 29 карточек каталога), живой бренд с 7 профилями трейдеров и корректный HTTPS (TLS 1.3). Однако органический рост и видимость в поиске и ИИ-ответах прямо сейчас сдерживаются **пятью конкретными техническими и контентными блокерами**: критическим провалом мобильной скорости (`LCP 10.91s`, `FCP 5.69s`, `TTFB 3845ms`, `CLS 0.165`), блокировкой критических ресурсов в `robots.txt` (WebP, SVG, favicon и 4 шрифта WOFF2), дублированием и каннибализацией коммерческих карточек (включая копию Title/Description раздела `/katalog/` на карточке «Индикатор Снайпер для TradingView» и 95–96% дубли по тарифам индикаторов), тремя битыми внутренними ссылками 404 в каталоге советников и внутренними противоречиями NAP/E-E-A-T между основным шаблоном и Bitrix Sites24 (`/o-nas/*`).

**Интегральные оценки (два независимых фреймворка):**
- **Claude SEO Health Score (взвешенная эвристическая оценка с учётом YMYL/CWV/GEO):** **61.4 / 100** (Требует приоритетных правок).
- **SEOmator CLI (50-страничный краул по HTTP, 398 правил):** **87 / 100 (Grade B)** — 13 367 pass, 2 910 warn, 557 fail.
- **SEOmator CLI (главная страница `--cwv --mobile` с реальным рендером Chrome):** **86 / 100 (Grade B)** — 258 pass, 57 warn, 14 fail, при этом категория **Performance = 52 / 100**.

> Почему оценки SEOmator (86–87) и Claude SEO (61.4) различаются: SEOmator усредняет 398 широких технических правил (где `i18n`, `legal`, `htmlval` и `url` дают 98–100/100), тогда как модель Claude SEO жёстче штрафует за провал мобильного CWV (`LCP 10.91s`), 95–96% дубли коммерческих карточек, отсутствие авторства на 570 YMYL-статьях, противоречия NAP и провал в GEO-видимости по ключевым продуктовым запросам. Обе оценки являются диагностическими эвристиками, а не внутренними сигналами Google.

**Главный рычаг роста:** Устранение «быстрых» технических блокеров (разблокировка ресурсов в `robots.txt`, исправление 404 и дублей мета-тегов в каталоге, отключение тяжёлых сезонных модулей `burbon.snow` и 1.81 МБ PNG-попапа, объединение CSS/JS и кеширование в Битрикс) + привязка существующих 7 профилей трейдеров-экспертов к 570 статьям `/base/` и `/magazine/news/` через валидный JSON-LD.

**Топ-3 критических блокера:**
1. **Мобильная скорость и вес фронтенда:** `LCP 10.91s`, `FCP 5.69s`, `TTFB 3845ms`, `CLS 0.165`, `1 184 KiB` неиспользуемого JS, `381 KiB` неиспользуемого CSS, `1.81 МБ` PNG в `skyweb24.popuppro`, дубль jQuery 1.10.0 (`burbon.snow`) на 33/50 страниц, горизонтальный скролл на 23/50 страниц.
2. **Блокировка ассетов в `robots.txt` и битые ссылки:** `Disallow: /local/` закрывает 6 изображений на 50/50 страниц (включая `logo-ny.webp` и SVG-иконки), оба `favicon` (`.ico`, `.svg`) и все 4 preloaded-шрифта Montserrat `.woff2`; на `/katalog/trading-sovetniki/` ведут 3 битые ссылки `HTTP 404` на `/katalog/sovetniki/profitbot-*`.
3. **Каннибализация и дубли коммерческого каталога:** карточка `indikator-snayper-dlya-tradingview` полностью копирует Title/Description раздела `/katalog/`; 4 карточки `Money Hunter SMC 1.0` и 2 карточки `Smart Trade Assistant` совпадают на 95–96%.

---

## 2. Покрытие аудита и ограничения данных

| Параметр | Фактическое значение / статус | Комментарий |
|---|---|---|
| Всего уникальных URL в sitemap | **1 462** (1 463 записей в 7 дочерних картах, 1 дубль `/books/`) | Проверено через `sitemap_discovery.py --expand` |
| Страниц обойдено в SEOmator (`--crawl -m 50`) | **50 HTML-страниц** (3.4% от объёма sitemap) | Охвачены главная, каталог, курсы, индикаторы, советники, журнал, кейсы, видео, weekly-plan. Сетевые счётчики по всему сайту являются нижней границей |
| Мобильный CWV и паритет (`--cwv --mobile`) | **Главная страница** (desktop + mobile рендер в Google Chrome 159) | Замерены LCP, FCP, TTFB, CLS, unused JS/CSS, axe-core, 5/5 mobile-parity |
| Глубокий разбор шаблонов Claude SEO | **13 репрезентативных шаблонов** (`parse_html.py`, `page_checks.py`, `content_quality.py`, `metadata_template.py`) | Главная, `/katalog/`, курс, индикатор, `/base/`, словарь, журнал, книга, `/o-nas/`, контакты, трейдер, отзывы, вебинары |
| Выборочная проверка кодов ответа sitemap | **25 URL** (по 4 URL из каждой дочерней карты + `webinars.ics`) | 25/25 вернули `HTTP 200 OK` без редиректов |
| Недоступные источники | GSC, GA4, CrUX, PSI API (анонимный 429 без ключа), DataForSEO, Common Crawl (таймаут) | Полевой `INP`, реальные клики/показы и числовые частотности ключевых слов **не измерялись** (указаны как `null` / unmeasured) |
| Технические нюансы замера | 1) Краул `--crawl -m 50 --cwv` превысил 600s и вызвал временный `nginx 403` из-за 38 параллельных Chrome -> заменён на 50-страничный HTTP-краул + браузерный `--cwv --mobile` на главной.<br>2) `capture_screenshot.py` (дефолтный `HeadlessChrome` UA) получил `nginx 403 Forbidden` -> скриншоты отброшены.<br>3) Внешние ссылки `youtube.com` показали `domain does not resolve` из-за локальной сетевой среды аудита -> **не** классифицированы как битые ссылки сайта.<br>4) Рабочая папка проекта была пустой (исходники не открыты) -> правки привязаны к живому стеку 1С-Битрикс/Nginx. | Соблюдена строгая верификация первичных данных без подмены |

---

## 3. Сводка оценок по категориям

### 3.1. Claude SEO — взвешенная матрица (Итог: 61.4 / 100)

| Категория | Вес | Оценка | Вклад | Главный вывод |
|---|---:|---:|---:|---|
| Technical SEO | 22% | 68 | 14.96 | Чистый HTTPS/SSR/sitemap, но `robots.txt` режет WebP/SVG/шрифты/favicon, 3 ссылки 404, 16+1 noindex-страниц в меню, cookies без `Secure` |
| Content Quality (E-E-A-T) | 23% | 64 | 14.72 | Сильный объём и уникальность текстов, но 95–96% дубли индикаторов, 0 авторов на 570 YMYL-статьях, конфликт NAP и PDF вместо HTML-документов |
| On-Page SEO | 20% | 66 | 13.20 | Дубль Title/Desc на «Снайпер TradingView», 10 дублей Desc, нет `<main>` на 50/50 страниц, пустые `<h2>` и `href=""`, дубли OG и двойной H1 в `/o-nas/` |
| Schema / Structured Data | 10% | 60 | 6.00 | Хорошие JSON-LD `Organization` и `Course`/`Product`, но сломанный `datePublished` (`05.11.2021MSK00:00:00`), дубль Microdata/JSON-LD, 0 JSON-LD и 0 `Person` в `/o-nas/` |
| Performance (CWV) | 10% | 40 | 4.00 | Критический провал мобильного CWV: `LCP 10.91s`, `FCP 5.69s`, `TTFB 3845ms`, `CLS 0.165`, `1.81 МБ` PNG попапа, дубль jQuery 1.10.0, 1.56 МБ неиспользуемого JS/CSS |
| AI Search Readiness (GEO) | 10% | 58 | 5.80 | SSR и все ИИ-краулеры открыты, но сайт невидим по 3/6 запросам (вкл. «индикатор снайпер для tradingview»), Agent-UX 68/100, раздробленность бренда |
| Images | 5% | 55 | 2.75 | 6 картинок закрыты в `robots.txt`, 48/71 без `width`/`height`, 22/50 страниц с пустым `alt`, 5 категорий с `og:image` 313×313, 93% без `srcset` |
| **ИТОГО** | **100%** | — | **61.4** | **Приоритет №1: мобильный CWV + robots.txt + дубли/404 каталога + YMYL E-E-A-T** |

### 3.2. SEOmator CLI — детализация по всем 20 категориям

| Категория SEOmator | Главная (`--cwv --mobile`) | 50-стр. краул (HTTP) | Критические / предупреждения (50 стр.) |
|---|---:|---:|---|
| Core SEO | 100 | 99 | 0 fail / 71 warn (длинные Title 21, короткие/длинные Desc 25, robots noindex 16, дубли Title 4) |
| Performance | **52** | **70** | 50 fail (`perf-css-file-size`) + на главной `cwv-lcp`, `cwv-fcp`, `cwv-ttfb`, `perf-unused-css`, `perf-unused-js`, `cwv-cls` |
| Links | 87 | 95 | **1 fail (`links-broken-internal`: 3 ссылки 404)** / 178 warn (>180 ссылок на 50/50, пустые `href=""`, битые якоря `#`) |
| Images | 84 | **74** | **22 fail (`images-alt-present`)** / 251 warn (нет размеров 50/50, нет lazy 50/50, 31.8% WebP, 93% без `srcset`) |
| Security | 89 | 89 | 0 fail / 337 warn (cookies без `Secure`/`SameSite`, нет CSP/COOP/Permissions-Policy, HSTS без `includeSubDomains`, 11 `_blank` без `noopener`) |
| Technical SEO | 97 | 97 | 0 fail / 56 warn (GET-формы 50/50, URL >100 симв. 6/50) |
| Crawlability | 94 | 92 | **66 fail** (`crawl-blocked-images` 50/50, `crawl-schema-noindex-conflict` 16/50) / 200 warn (дрейф слешей каноникалов, 1 дубль sitemap, 91% sitemap вне 50-стр. графа) |
| Structured Data | 98 | 95 | 0 fail / 93 warn (нет JSON-LD `WebSite`, конфликт типов `Product` vs `Course`, нехватка рекомендованных полей) |
| Accessibility | 76 | **70** | **249 fail** (нет `<main>` 50/50, нет `aria-label` 50/50, 14 проблем анкоров 50/50, 47/50 инпуты без label, 17/50 пустые `<h2>`, 17/50 iframe без title, 15/50 видео без субтитров) |
| Content | 81 | 84 | **122 fail** (`content-broken-html` 50/50, `content-text-html-ratio` 43/50, `content-description-pixel-width` 23/50, `content-duplicate-near` 6/50) |
| Social | 89 | 89 | 5 fail (`og:image` 313×313 на 5 категориях) / 100 warn (дубли OG на 10 стр.) |
| E-E-A-T | **73** | **74** | 0 fail / 341 warn (нет авторства 48/50, нет дат 28/50, нет HTML-ссылок на политику/оферту/редакционную политику) |
| URL Structure | 100 | 98 | 0 fail / 27 warn (27 URL >75 симв., 6 URL >100 симв., висячие дефисы) |
| Mobile | 81 | 80 | **40 fail** (`mobile-horizontal-scroll` 23/50, `mobile-interstitials` 16/50, `mobile-font-size` <12px 1/50); **5/5 mobile-parity PASSED** |
| Internationalization | 100 | 100 | `lang="ru"` на 50/50 страниц |
| HTML Validation | 100 | 100 | Валидный doctype/charset/head (но 7 структурных ошибок в `content-broken-html`) |
| JavaScript Rendering | 91 | 85 | На главной **1 fail (`js-console-errors`: 2 uncaught `null.style`)**, 50/50 `js-blocked-resources` |
| Redirects | 92 | 94 | 0 fail / 50 warn (2 паттерна JS-редиректа, 2 цепочки ресурсов Яндекс.Метрики) |
| AI/GEO Readiness | 81 | **76** | **7 fail (`geo-content-structure` на 7 стр.)** / 309 warn (нет `<main>`, нет `llms.txt`/`AGENTS.md`, `geo-schema-drift` на 6 стр.) |
| Legal Compliance | 100 | 100 | Баннер согласия cookie присутствует (`r52.acceptcookies`) |

---

## 4. Семантические возможности, вопросы (PAA) и матрица конкурентов

### 4.1. Приоритетные ключевые кластеры (WebSearch fallback, без платных инструментов)

> Примечание о точности: без подключённых GSC/DataForSEO/Вордстат числовые частотности, KD и точные позиции не измерялись (в `audit-data.json` строго `null`).

| Ключевой запрос | Кластер | Интент | Сложность (SERP) | Потенциал | Наблюдаемый статус (WebSearch) | Рекомендуемое действие и целевой URL |
|---|---|---|---:|---:|---|---|
| индикатор снайпер для tradingview | Индикаторы | Транзакц. | Низкая | Высокий | **Нет в топ-10 / ИИ отрицает наличие** | Срочно заменить дубль Title/Desc + блок ответа на `/katalog/torgovye-indikatory/indikator-snayper-dlya-tradingview/` |
| индикатор money hunter smc | Индикаторы | Транзакц. | Низкая | Высокий | Цитируется, но делится с `m-hunter.ru` и `moneyhuntersmc.ru` | Объединить 4 дубля тарифов (95–96%) в один канонический URL |
| обучение smart money трейдинг | Smart Money | Коммерч. | Высокая | Высокий | Цитируется в WebSearch | Ускорить мобильный CWV (`LCP 10.91s`), усилить кейсы и E-E-A-T на `/` и `/katalog/kursy-smart-money/` |
| что такое smart money в трейдинге | SMC-хаб | Инфо | Высокая | Высокий | Нет в топ-10 (выигрывают `smart-money.trading`, `binance`, `incrypted`) | Создать флагманский pillar-гайд в `/base/` с автором, схемами BOS/CHoCH/FVG и перелинковкой |
| ликвидность и структура рынка smart money | SMC-хаб | Инфо | Средняя | Высокий | Нет в топ-10 | Статья-кластер с таблицами BOS/CHoCH/EQH/EQL + ссылки в Словарь |
| курсы по трейдингу с нуля | Обучение | Коммерч. | Высокая | Высокий | Нет в топ-10 (`Skillbox`, `SF Education`, `Финам`, `Герчик`) | Переработать `/katalog/dlya-novichkov/`: программа, лицензия, автор, кейсы |
| торговые советники форекс купить | Алготрейдинг | Транзакц. | Средняя | Высокий | Не измерялось | Починить 3 битые ссылки 404 на ProfitBot + уникальный Title на `profitbot-layt` |
| стратегия снайпер трейдинг обучение | Снайпер | Коммерч. | Средняя | Высокий | Цитируется | Расширить короткий Description `spetspredlozhenie-smart-snayper-klassik` и обновить `og:image` 313×313 |
| мир трейдинга отзывы | Бренд/SERM | Навигац. | Средняя | Высокий | Цитируется, но сильное давление `Otzovik`/`Vklader`/`Coinspot` | Усилить `/o-nas/otzivy/` верифицированными кейсами, убрать дубли OG и добавить Schema |
| онлайн торговля трейдинг обучение | Наставничество | Коммерч. | Средняя | Средний | Не измерялось | Убрать дубль H1 и 19-символьные Title/Description на `/katalog/online-torgovlia/onlayn-torgovlya-20/` |
| словарь трейдера термины | Словарь (694 URL) | Инфо | Средняя | Высокий | Не измерялось | Связать 694 термина (91% sitemap слабо перелинкованы) со статьями `/base/` и каталогом |
| smart trade assistant индикатор | Индикаторы | Транзакц. | Низкая | Средний | Не измерялось | Объединить 2 дубля (1 мес / безлимит, сходство 95%) |
| книги по smart money трейдингу | Книги (153 URL) | Инфо | Низкая | Средний | Не измерялось | Перелинковать обзоры книг с SMC-хабом, убрать дубль `/books/` из `sitemap-files.xml` |
| уровни поддержки и сопротивления в трейдинге | База знаний | Инфо | Высокая | Средний | Не измерялось | Сократить Title (78→58) и Desc (214→131), добавить автора и `Article` JSON-LD |
| вебинары по трейдингу расписание | Вебинары | Коммерч. | Средняя | Средний | **Закрыт `noindex, nofollow`** | Решить стратегию `/webinars/active/` (89 слов) и наполнить архив `/webinars/past/` (1 URL) |

### 4.2. Конкурентный срез и матрица контент-разрывов

Конкуренты по пересечению выдачи (WebSearch): `smart-money.trading`, `sf.education`, `skillbox.ru` (а также `tbank.ru`, `binance.com`, `incrypted.com` в информационных SMC-запросах).

| Измерение | tradingsworld.com | Конкуренты | Лидер |
|---|---|---|---|
| Справочный охват (словарь, книги, база) | 694 термина + 153 книги + 570 статей — мощная база | У нишевых SMC-школ меньше справочной глубины | **tradingsworld.com** |
| Собственный торговый софт | Уникальные продукты (Money Hunter SMC, Снайпер, ProfitBot) | У крупных EdTech-школ нет своих индикаторов | **tradingsworld.com** |
| Информационный SMC pillar-хаб | Разрозненные статьи без авторов и `dateModified` | Структурированные методички «от А до Я» (`smart-money.trading`, `tbank.ru`) | Конкуренты |
| Коммерческая гигиена и E-E-A-T | Дубли карточек (95–96%), 404, конфликты NAP, PDF-оферты | Чистые посадочные, HTML-документы, прозрачные лицензии | Конкуренты |

---

## 5. Готовность под ИИ-поиск (GEO), Agentic и Off-Site Entity Consistency

> Позиция Google (официальный гайд AI Optimization Guide, ред. 2026-07-10): «Оптимизация под генеративный ИИ-поиск — это по-прежнему SEO». Файл `/llms.txt`, искусственный chunking и накрутка упоминаний **не** влияют на ранжирование и цитирование в Google AI Overviews и AI Mode.

### 5.1. Матрица доступа ИИ-краулеров (`robots.txt` проверен через `agentic_check.py`)

Все краулеры подпадают под общую секцию `User-agent: *` (специальных запретов нет):
- **Поисковая цитируемость (Search / Citation):** `Googlebot` (Google Search / AI Overviews / AI Mode) — **Разрешён**; `OAI-SearchBot` (ChatGPT Search) — **Разрешён**; `Claude-SearchBot` (поиск Claude) — **Разрешён**; `PerplexityBot` (индекс Perplexity) — **Разрешён**; `Applebot` — **Разрешён**.
- **Обучение моделей (Training — отдельные токены, не влияют на поиск):** `GPTBot`, `ClaudeBot`, `Google-Extended`, `Applebot-Extended`, `CCBot` — **Разрешены** (при желании закрыть обучение без потери цитируемости можно добавить явные блоки только для обучающих ботов, обязательно продублировав все `Disallow` или сохранив совместимость, см. комментарий в вашем `robots.txt`).
- **Пользовательские фетчеры:** `Google-Agent`, `Google-GeminiNotebook`, `Perplexity-User` (игнорируют robots.txt), `ChatGPT-User` (может не учитывать), `Claude-User` (учитывает) — **Доступны**.
- **`/llms.txt`:** `HTTP 404` (84 КБ HTML-страница 404). Google Search его игнорирует; опциональный шаблон для сторонних систем и Lighthouse Agentic подготовлен в `fixes/03-robots-and-llms.txt`.
- **Agent-UX (`agent_ux_check.py`):** **68 / 100** (эвристика; снято -20 за 10 безымянных интерактивных узлов и -12 за 3 поля форм без `<label>`).

### 5.2. Search & Entity Grounding Check (WebSearch Proxy — 29.12.2026; перепроверка: 28.01.2027)

| Запрос | Тип | Бренд упомянут? | Домен цитируется? | Цитируемые источники | Фактические ошибки / пробелы |
|---|---|:---:|:---:|---|---|
| `"Мир Трейдинга" обучение трейдингу` | Brand | Да | **Да** | `tradingsworld.com`, `youtube.com`, `vk.ru`, `coinspot.io`, `brokertribunal.com` | Нет |
| `"tradingsworld" отзывы OR обзор OR обучение трейдингу` | Brand | Да | **Да** | `tradingsworld.com`, `coinspot.io`, `vklader.ru`, `otzovik.com`, `bitok.blog` | Упоминается старое написание `Tradings.world`; доминирует негативный фон на отзовиках |
| `обучение smart money трейдинг курсы` | Category | Да | **Да** | `tradingsworld.com`, `smart-money.trading`, `stepik.org`, `afin.online`, `smart-mani.ru` | Нет |
| `лучшие курсы по трейдингу с нуля россия` | Category | **Нет** | **Нет** | `skillbox.ru`, `sf.education`, `finam.ru`, `schoollive.ru`, `sostav.ru`, `vc.ru` | Бренд отсутствует |
| `индикатор снайпер для tradingview` | Use-Case | **Нет** | **Нет** | `youtube.com`, `etsy.com`, `substack.com` | **Критическая ошибка восприятия:** ИИ прямо пишет, что официального индикатора для TradingView нет (следствие дубля мета-тегов на карточке) |
| `что такое smart money в трейдинге ликвидность структура рынка` | Use-Case | **Нет** | **Нет** | `fibalgo.com`, `fsr-develop.ru`, `binance.com`, `hmarkets.com`, `incrypted.com`, `smart-money.trading` | Бренд отсутствует |

### 5.3. Off-Site Entity Consistency (согласованность сущности бренда)

- **Внутренние противоречия NAP на самом сайте (критично исправить первыми):**
  1. **Офис:** в JSON-LD `Organization` и в футере указано `ул. Торжковская, д. 5, литера А, офис 5-Н`, а в тексте и meta description `/o-nas/contacts/` — `офис 30/3, пом. 9-Н` и `помещ./офис 30` (при `офис 5-Н` в футере этой же страницы!).
  2. **Телефон:** основной шаблон и JSON-LD — `+7 (812) 214-14-41`; футер всех страниц `/o-nas/*` — `+7 (499) 999-12-24`.
  3. **ВКонтакте:** основной шаблон и `sameAs` — `https://vk.com/tradings_world`; футер `/o-nas/*` — `https://vk.com/trading_learning`.
- **Внешние расхождения:**
  - Две разные ссылки на один YouTube-канал (`@tradingsworld` и `/channel/UCIweD7dPU_QlmuxOCautWIA`).
  - Официальный блог на Дзене и профиль TradingView (`SuperMoneyHunter`) не связаны через `sameAs`.
  - Отдельные домены-сателлиты `m-hunter.ru` и `moneyhuntersmc.ru` делят видимость и сущность продукта `Money Hunter SMC` с основным доменом `tradingsworld.com`.

---

## 6. Детальный разбор находок по категориям

### 6.1. Техническое SEO, Sitemap, Robots и Безопасность
1. **`robots.txt` режет ассеты рендера (`CRITICAL`, 50/50 страниц):**
   - После чистки 09.09.2026 в `robots.txt` остались `Disallow: /local/` и `Disallow: /bitrix/` при узком списке исключений (`Allow: /local/*.js`, `.css`, `.jpg`, `.jpeg`, `.png`, `.gif`).
   - Из-за отсутствия разрешений на `.webp`, `.avif`, `.svg`, `.ico`, `.woff`, `.woff2` **заблокированы**: 6 изображений на 50/50 страниц (включая `/local/ny/img/logo-ny.webp`, `/local/ny/img/garland-strip.webp` и SVG-иконки соцсетей), оба favicon (`/local/templates/main/images/favicon.ico` и `favicon.svg` — несмотря на правку 09.09.2026 для Яндекс.Вебмастера!) и все 4 preloaded-шрифта Montserrat `.woff2`.
   - Также стоит добавить `Allow: *PAGEN_2=*` (Битрикс часто использует `PAGEN_2`), объединить дублирующиеся строки `Clean-param` и убрать дублирующие строки `Sitemap: sitemap-vocabulary.xml` и `Sitemap: sitemap-books.xml` (они уже перечислены в `sitemap.xml`).
2. **Карты сайта (`sitemap_discovery.py --expand`):**
   - Структура: `sitemap.xml` (индекс из 7 карт) -> `sitemap-vocabulary.xml` (694 URL), `sitemap-iblock-6.xml` (393 URL, `/magazine/`), `sitemap-iblock-1.xml` (177 URL, `/base/`), `sitemap-books.xml` (153 URL), `sitemap-iblock-15.xml` (29 URL, `/katalog/`), `sitemap-files.xml` (16 URL, `/o-nas/` и др.), `sitemap-iblock-9.xml` (1 URL, `/webinars/past/`).
   - **Проблемы:** URL `https://tradingsworld.com/books/` продублирован в `sitemap-books.xml` и `sitemap-files.xml`; 25/25 выборочно проверенных URL отдают `HTTP 200`, все `lastmod` валидные W3C Datetime (не равномерные), но в `sitemap-iblock-9.xml` всего 1 прошедший вебинар (при неиндексируемом `/webinars/active/`).
   - В 50-страничном крауле 1 330 из 1 462 URL (91%) не были связаны ссылками с верхних 50 страниц — это ожидаемо для лимита `-m 50`, но подтверждает глубокую вложенность словаря/книг/старых статей и необходимость сквозной перелинковки.
3. **3 реальные битые внутренние ссылки 404 (`CRITICAL`):**
   - Источник: `https://tradingsworld.com/katalog/trading-sovetniki/`.
   - Битые URL (все возвращают `HTTP 404` без редиректа):
     - `https://tradingsworld.com/katalog/sovetniki/individualnyy-obuchayushchiy-kompleks-po-avtomaticheskoy-torgovle-profitbot-ekspert/`
     - `https://tradingsworld.com/katalog/sovetniki/individualnyy-obuchayushchiy-kompleks-po-avtomaticheskoy-torgovle-profitbot-layt/`
     - `https://tradingsworld.com/katalog/sovetniki/individualnyy-obuchayushchiy-kompleks-po-avtomaticheskoy-torgovle-profitbot-master-/`
   - Причина: при переименовании раздела `sovetniki` → `trading-sovetniki` не обновили жёсткие ссылки в тексте и не поставили 301-редирект.
4. **Конфликт `noindex, nofollow` (`HIGH`):**
   - Раздел `/magazine/video/*` (16 страниц в крауле) и `/webinars/active/` закрыты `<meta name="robots" content="noindex, nofollow">`, хотя на них ведут ссылки из главного меню/футера и они отдают `Organization` JSON-LD.
5. **Безопасность, Cookies и стек PHP (`MEDIUM` / `INFO`):**
   - TLS 1.3 (`TLS_AES_256_GCM_SHA384`), сертификат GlobalSign `*.tradingsworld.com` валиден до 2027-04-05 (96 дней). HTTP→HTTPS и www→non-www идут за 1 хоп (`301`).
   - Отсутствуют заголовки `Content-Security-Policy`, `Permissions-Policy`, `Cross-Origin-Opener-Policy`; `HSTS` (`max-age=31536000`) без `includeSubDomains` и `preload`.
   - Cookies `PHPSESSID` (50/50 страниц) и `BITRIX_ST_SALE_UID` (21/50 страниц каталога) передаются по HTTPS **без `Secure` и без `SameSite`**.
   - 11 внешних ссылок `target="_blank"` на главной (и 50/50 страниц) без `rel="noopener noreferrer"`; 2 сторонних ресурса без SRI-хешей на 37/50 страниц.
   - **PHP CVE-2026-109618 / CVE-2026-109619 (CVSS 9.2, Info-уведомление):** по cookie `PHPSESSID` подтверждён PHP-стек, точная версия скрыта. Требуется внутренняя проверка `php -v` на сервере (исправлено в PHP 8.5.12 / 8.4.27 / 8.3.36 / 8.2.35 или вендорских бэкпортах).
   - **Nginx 403 на `HeadlessChrome`:** дефолтный Playwright `HeadlessChrome` получает `403 Forbidden`. Проверьте правила WAF/nginx, чтобы гарантированно не резались зарубежные IP Googlebot и инструменты мониторинга.

### 6.2. Скорость загрузки, Core Web Vitals и JS-рендеринг
- **Замеры мобильной главной (`seomator --cwv --mobile`):**
  - `LCP`: **10.91s** (Critical; порог Good ≤ 2.5s)
  - `FCP`: **5.69s** (Critical; порог Good ≤ 1.8s)
  - `TTFB` (под мобильным троттлингом): **3 845ms** (Critical; порог Good ≤ 800ms; прямой `curl` на тёплом кеше: 195–336ms)
  - `CLS`: **0.165** (Warning / Needs Improvement; порог Good ≤ 0.1)
  - `INP`: **не измерен** (лабораторный краул не заменяет полевые данные CrUX/RUM)
- **Главные причины тормозов (подтверждено по коду 13/13 шаблонов):**
  1. **Необъединённые CSS/JS:** 21–29 `<link rel="stylesheet">` и 21–31 `<script src>` на каждой странице; на главной **381 KiB неиспользуемого CSS** и **1 184 KiB неиспользуемого JS**.
  2. **Сезонный и попап-мусор на 13/13 шаблонах:**
     - `skyweb24.popuppro` грузит **1 810 КБ несжатый PNG** (`shk2inxv8j71g2841mk4zfeh9lgnwwlc.png`) + `animation.css` (91 КБ) + `script_public.js` (95 КБ) прямо в `<head>` и вызывает `mobile-interstitials` (exit-intent попап) на 16/50 страниц.
     - `burbon.snow` подключает древний `jquery-1.10.0.min.js` (дубль jQuery на **33/50 страниц**!) и инжектирует 25 `<img>` снежинок без `alt=""` и без размеров.
     - `/local/ny/img/garland-strip.webp` весит **179 КБ**.
  3. **Ошибки кеша и сжатия:** `Cache-Control: private, max-age=0, must-revalidate` + выдача `PHPSESSID` каждому анонимному визиту и краулеру; нет Brotli (`br`), нет `alt-svc` (HTTP/2-3).
  4. **LCP и CLS-ловушки:** на **17/50 страниц** каталога на выше-сгиба картинках стоит `loading="lazy"`; отсутствует `fetchpriority="high"` и preload для LCP-кандидата; **48/71 картинок** на главной без `width`/`height`; HTML-документ 215 КБ (1 514 DOM-узлов, text-to-HTML 7.9%).
  5. **JS-рендеринг и ошибки консоли:** `render_page.py` подтверждает отличный SSR (`js_gap.significant = false`: 2 206 слов raw vs 2 278 rendered, title/canonical/H1/Schema идентичны), **но** в консоли 2 необработанные ошибки `Cannot read properties of null (reading 'style')` и `Permissions policy violation: unload`.
  6. **Мобильная вёрстка:** все 5 проверок `mobile-parity-*` пройдены, **но** на **23/50 страниц** обнаружен риск горизонтального скролла (например, фото `width="450"` в слайдере трейдеров и фиксированные `iframe` на страницах курсов).

### 6.3. Внутренняя оптимизация, Контент, Изображения и Доступность
- **Дубли и ошибки мета-тегов:**
  - `indikator-snayper-dlya-tradingview` полностью копирует Title и Description `/katalog/`.
  - Дубли Title — 4/50 страниц (`osnovy-tekhnicheskogo-analiza`, `profitbot-layt` и др.), дубли Description — 10/50 страниц.
  - На `onlayn-torgovlya-20` Title = Description = `Онлайн-торговля 2.0` (19 симв.) + дубль H1 с родительским разделом `/katalog/online-torgovlia/`.
  - Опечатка в Description `Money Hunter SMC 1.0`: «Подерживается» вместо «Поддерживается».
  - 23/50 страниц превышают ~920px ширины Description (главная — 173 симв. / ~1210px), 21/50 страниц превышают 60 симв. по Title.
  - На всех 4 проверенных страницах `/o-nas/*` (Bitrix Sites24) дублируются `og:title`, `og:description`, `og:url`, `og:type`, а в `/o-nas/contacts/` в `og:title` сломано экранирование (`&amp;quot;`).
- **Каннибализация карточек (95–96% сходства):**
  - 4 карточки `Money Hunter SMC 1.0` (`1 мес`, `6 мес`, `12 мес`, `бессрочно`) — 95–96% дубль.
  - 2 карточки `Smart Trade Assistant` (`1 мес`, `бессрочно`) — 95% дубль.
- **Структура заголовков, HTML и ссылок:**
  - 50/50 страниц основного шаблона **не содержат `<main>`**.
  - 50/50 страниц содержат 7 HTML-ошибок (включая дубль `id="clip0_649_1527"`, устаревшие `<noindex>`, `<center>` на `/o-nas/contacts/`).
  - 17/50 страниц каталога содержат пустой `<h2>`; на `/o-nas/` двойной нецелевой `<h1>Добро пожаловать</h1>` и сломанные `<h2>На образовательной</h2>` × 3.
  - На главной 3 пустых `href=""` в слайдере команды (при наличии живых страниц `/o-nas/ilya-medvedev/` и `/o-nas/trader-mihail-morozov/`!), а ссылка `/o-nas/` в футере подписана анкором «Контакты».
  - На 5 страницах кейсов (`/magazine/keysy/*`) найдено по 2 битых якорных ссылки (`#...`), а на 2 страницах — таблицы без `<th>`.
  - На 17/50 страниц `iframe` Kinescope не имеет `title`, на 50/50 — 12 интерактивных элементов без `aria-label`, на 47/50 — 3 инпута форм без `<label>`.
- **Изображения:**
  - 22/50 страниц имеют контентные картинки без `alt` (в т.ч. `/local/templates/main/images/icon-g-03.svg` на карточках курсов/индикаторов).
  - 5 категорий каталога (`kursy-smart-money`, `torgovye-indikatory`, `online-torgovlia`, `trading-sovetniki`, `kurs-snayper`) используют `og:image` размером **313×313** (ниже минимума 600×315).
  - 24/41 ниже-сгиба картинок на главной не используют `loading="lazy"`, 93.2% не используют `srcset`/`sizes`, лишь 31.8% в WebP/AVIF.

### 6.4. Микроразметка Schema.org
- **Что уже хорошо:** JSON-LD `Organization` (с реквизитами ООО «МИР»), `["Product", "Course"]` на курсах, `Product` на индикаторах, Microdata `BreadcrumbList`, `Book`, `DefinedTerm`.
- **Что сломано или отсутствует:**
  1. **Невалидный `datePublished`** (`05.11.2021MSK00:00:00` на `/magazine/news/`, `29.12.2026` на главной) — не соответствует ISO 8601.
  2. **Сломанная Microdata `WebSite` + `SearchAction`** на главной: `href="https://tradingsworld.com//"` (двойной слеш) и относительный `target="/search/?q={query}"`; отсутствует `WebSite` JSON-LD.
  3. **Дублирование `Organization`** одновременно в Microdata и JSON-LD без связки `@id`.
  4. **Полное отсутствие JSON-LD в разделе `/o-nas/*`** (Bitrix Sites24): нет `Organization`, нет `ContactPage`, нет `ProfilePage`/`Person` на 7 страницах трейдеров.
  5. **Ошибки полей и дрейф:** на `Smart Money Pro` стоит `"educationalLevel": "Начинающий"` (противоречит описанию тарифа для опытных); на 6/50 страниц зафиксирован `geo-schema-drift` (описание в Schema расходится с видимым текстом); индикаторам не хватает типа `SoftwareApplication` / `ProductGroup`.

---

## 7. Топ-4 готовых правки (полный комплект в папке `seo-audit/fixes/`)

1. **Разблокировка WebP/SVG/favicon/шрифтов в `/robots.txt`** → полный файл `seo-audit/fixes/03-robots-and-llms.txt` (добавлены `Allow: /local/*.webp`, `.avif`, `.svg`, `.ico`, `.woff`, `.woff2`, `Allow: *PAGEN_2=*`, очищены дубли `Sitemap` и `Clean-param`).
2. **Единый JSON-LD `@graph` (`Organization` + `WebSite` с абсолютным `SearchAction`)** → `seo-audit/fixes/01-organization-website-schema.jsonld` (убирает двойной слеш `//`, относительный `SearchAction` и связывает все страницы через `#organization` и `#website`).
3. **JSON-LD `ProfilePage` + `Person` для трейдеров-экспертов** → `seo-audit/fixes/02-person-trader-schema.jsonld` (на примере Сергея Чистого с верифицированным `myfxbook`, YouTube, Telegram и связкой `worksFor: #organization`).
4. **Таблица исправленных Title/Description (10 приоритетных URL) + Nginx/Bitrix-конфиги** → `seo-audit/fixes/04-titles-and-descriptions.csv`, `05-copy-and-offsite.md`, `06-nginx-and-bitrix-perf.md`, чек-лист подтверждений `TO CONFIRM` в `fixes/README.md`.

---

## 8. Привязка правок к архитектуре сайта (1С-Битрикс + Nginx)

Поскольку в текущей рабочей папке исходный код проекта отсутствует, все решения привязаны к подтверждённым узлам живого сайта:
- **Корень сайта:** `/robots.txt`, `/llms.txt` (опционально), генерация `sitemap-files.xml` в модуле `seo` Битрикс (убрать дубль `/books/`).
- **Основной шаблон Битрикс (`/local/templates/main/`):** `header.php` (включить `<main>`, единый JSON-LD `@graph`, исправить `WebSite` Microdata, убрать дубль `aria-label` на кнопках поиска/меню), `footer.php` (разделить анкоры «О платформе» и «Контакты», добавить `rel="noopener noreferrer"` на `_blank`), шаблон слайдера команды (заполнить `href` на `/o-nas/ilya-medvedev/` и `/o-nas/trader-mihail-morozov/`), шаблоны компонентов `/base/` и `/magazine/news/` (блок автора, ISO-даты `datePublished`/`dateModified`), шаблон каталога (убрать пустой `<h2>`, снять `loading="lazy"` с первого экрана, проставить `width`/`height` и `alt` на `icon-g-03.svg`).
- **Модули Битрикс:** отключить `burbon.snow`, оптимизировать `skyweb24.popuppro` (сжать 1.81 МБ PNG → WebP, отложенная загрузка, отключить exit-intent на мобильных), включить объединение/минификацию CSS/JS и Композитный сайт в Главном модуле.
- **Раздел `/o-nas/*` (Bitrix Sites24 / Landing):** синхронизировать футер (телефон, адрес, VK), подключить `Organization` и `ProfilePage`/`Person` JSON-LD, убрать дублирующий вывод `og:*` и двойные responsive-заголовки `H1`/`H2`.
- **Сервер Nginx / PHP:** 301-редирект `/katalog/sovetniki/*`, заголовки безопасности (`COOP`, `Permissions-Policy`, `CSP Report-Only`, `HSTS`), Brotli, кеш статики, флаги `Secure` + `SameSite=Lax` для `PHPSESSID` и `BITRIX_ST_SALE_UID`, проверка `php -v` по CVE-2026-109618/109619.
