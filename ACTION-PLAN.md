# Приоритизированный план внедрения SEO-правок — tradingsworld.com

Дата составления: 29.12.2026  
Базовые метрики: Claude SEO Health Score **61.4 / 100** | SEOmator Mobile CWV **86 / 100** (`LCP 10.91s`, `FCP 5.69s`, `TTFB 3845ms`, `CLS 0.165`) | SEOmator 50-стр. краул **87 / 100**  
Готовые файлы правок: папка `seo-audit/fixes/` (перед деплоем сверьте пункты `TO CONFIRM` в `fixes/README.md`)

---

## БЛОК 1. Быстрые победы — Quick Wins (Дни 1–7, максимальный эффект за 1–2 дня работы)

### 1.1. [КРИТИЧНО] Разблокировать WebP, SVG, favicon и шрифты WOFF2 в `/robots.txt`
- **Поверхность (Surface):** `Hosting/DNS` (`/robots.txt`)
- **Трудоёмкость (Effort):** Низкая (15 минут)
- **Зависимости (Unblocks / Depends On):** Разблокирует корректный мобильный рендер Googlebot/YandexBot, отображение SVG-фавикона в Яндексе и индексацию логотипа/иконок в `/local/`.
- **Что сделать:** Заменить `/robots.txt` версией из `fixes/03-robots-and-llms.txt` (добавлены `Allow` для `.webp`, `.avif`, `.svg`, `.ico`, `.woff`, `.woff2` в `/local/` и `/bitrix/`, `Allow: *PAGEN_2=*`, объединён `Clean-param`, оставлен один `Sitemap: https://tradingsworld.com/sitemap.xml`).
- **Как проверить (Verify / Falsify):** Запустить `seomator audit https://tradingsworld.com --format llm` — правило `crawl-blocked-images` должно перейти в `pass` (0 заблокированных картинок), в Яндекс.Вебмастере инструмент анализа `robots.txt` должен разрешать `/local/templates/main/images/favicon.svg` и `/local/templates/main/fonts/montserrat-regular.woff2`.
- **Опережающий индикатор (Leading Indicator):** Исчезновение предупреждений о заблокированных ресурсах в GSC / Яндекс.Вебмастере в течение 3–7 дней.

### 1.2. [КРИТИЧНО] Починить 3 битые внутренние ссылки 404 в каталоге советников + 301-редирект
- **Поверхность:** `Codebase/CMS` (`/katalog/trading-sovetniki/`) + `Hosting/DNS` (Nginx)
- **Трудоёмкость:** Низкая (20 минут)
- **Зависимости:** Убирает единственную критическую ошибку `links-broken-internal` во всём 50-страничном крауле и восстанавливает переходы на карточки ProfitBot.
- **Что сделать:** В тексте `/katalog/trading-sovetniki/` заменить `/katalog/sovetniki/individualnyy-obuchayushchiy-kompleks-po-avtomaticheskoy-torgovle-profitbot-*` на `/katalog/trading-sovetniki/...` и добавить правило `location ~ ^/katalog/sovetniki/(.*)$ { return 301 ...; }` из `fixes/06-nginx-and-bitrix-perf.md`.
- **Как проверить:** `curl -I` по всем трём старым URL возвращает `HTTP 301` -> `HTTP 200`; `seomator audit --crawl -m 50` даёт `links-broken-internal = 0`.
- **Опережающий индикатор:** Снижение 404-ответов в логах Nginx и рост переходов в карточки ProfitBot.

### 1.3. [КРИТИЧНО] Устранить дубли Title/Description на карточках каталога (в первую очередь «Индикатор Снайпер для TradingView»)
- **Поверхность:** `Codebase/CMS` (SEO-поля инфоблока каталога Битрикс)
- **Трудоёмкость:** Низкая (1–2 часа)
- **Зависимости:** Разблокирует индексацию и видимость в поиске и ИИ-ответах по прямому коммерческому запросу «индикатор снайпер для tradingview».
- **Что сделать:** Прописать уникальные Title и Description для 10 приоритетных URL из `fixes/04-titles-and-descriptions.csv` (исправляет дубль `/katalog/` на `indikator-snayper-dlya-tradingview`, 19-символьные мета-теги `onlayn-torgovlya-20`, короткий Description `spetspredlozhenie-smart-snayper-klassik`, опечатку «Подерживается» в Money Hunter, обрезку Description главной с 173 до 134 символов). Также проверить и уникализировать Title у `osnovy-tekhnicheskogo-analiza` и `profitbot-layt`.
- **Как проверить:** `seomator audit --crawl -m 50` → `core-title-unique = 0`, `content-duplicate-description = 0`, `content-title-same-as-description = 0`.
- **Опережающий индикатор:** Появление обновлённых сниппетов в выдаче через 7–14 дней и рост CTR коммерческих карточек в GSC/Вебмастере.

### 1.4. [КРИТИЧНО] Отключить `burbon.snow` и оптимизировать 1.81 МБ PNG-попап `skyweb24.popuppro`
- **Поверхность:** `Codebase/CMS` (модули Битрикс)
- **Трудоёмкость:** Низкая (1–2 часа)
- **Зависимости:** Мгновенно снимает ~1.9 МБ лишнего веса со всех страниц, убирает дубль `jquery-1.10.0.min.js` (33/50 страниц), 25 снежинок без `alt`/`width`/`height` и мобильные exit-intent оверлеи (16/50 страниц).
- **Что сделать:** Деактивировать `burbon.snow`; в `skyweb24.popuppro` пережать `shk2inxv8j71g2841mk4zfeh9lgnwwlc.png` (1 810 КБ → `<80 КБ` WebP), перевести загрузку стилей/скриптов попапа в отложенный режим (не в `<head>`), отключить полноэкранный exit-intent на мобильных устройствах.
- **Как проверить:** `seomator audit --cwv --mobile` и `--crawl -m 50` → `perf-duplicate-js = 0`, `mobile-interstitials = 0`, падение веса изображений >1.7 МБ.
- **Опережающий индикатор:** Мгновенное падение времени загрузки и снижение показателя отказов на мобильных.

### 1.5. [ВЫСОКИЙ] Починить пустые `href=""`, анкор футера `/o-nas/`, дубль `/books/` в sitemap и невалидный `datePublished`
- **Поверхность:** `Codebase/CMS` (шаблоны Битрикс + настройки sitemap)
- **Трудоёмкость:** Низкая (1–2 часа)
- **Что сделать:**
  1. В слайдере команды на главной прописать `href="/o-nas/ilya-medvedev/"`, `href="/o-nas/trader-mihail-morozov/"` и `href="/o-nas/traders/"` вместо `href=""`.
  2. В футере разделить ссылку «Контакты» (`/o-nas/`) на две: «О платформе» (`/o-nas/`) и «Контакты» (`/o-nas/contacts/`).
  3. Убрать `/books/` из `sitemap-files.xml` (дублирует `sitemap-books.xml`).
  4. Перевести `itemprop="datePublished"` в шаблонах `/magazine/news/` и главной в строгий формат ISO 8601 (`Y-m-d\TH:i:sP`, например `2021-11-05T00:00:00+03:00`).
- **Как проверить:** `sitemap_discovery.py --expand --json` → `duplicates_across_files: 0`; `seomator audit` → 0 пустых `href` на главной; проверка статьи в Google Rich Results Test без ошибок формата даты.
- **Опережающий индикатор:** Рост внутренних переходов на страницы трейдеров и корректные даты публикаций в сниппетах.

### 1.6. [ВЫСОКИЙ] Безопасные cookies, заголовки Nginx и проверка PHP (CVE-2026-109618 / CVE-2026-109619)
- **Поверхность:** `Hosting/DNS` (`php.ini`, `bitrix/.settings.php`, Nginx)
- **Трудоёмкость:** Низкая (1 час)
- **Что сделать:**
  1. Проверить `php -v` на сервере и подтвердить у хостера защиту от критических RCE CVE-2026-109618 / CVE-2026-109619 (PHP 8.5.12 / 8.4.27 / 8.3.36 / 8.2.35 или вендорский бэкпорт).
  2. Включить `Secure` и `SameSite=Lax` для `PHPSESSID` и `BITRIX_ST_SALE_UID` (`fixes/06-nginx-and-bitrix-perf.md`).
  3. Добавить заголовки `Cross-Origin-Opener-Policy`, `Permissions-Policy`, `Content-Security-Policy-Report-Only` и (после проверки HTTPS на всех поддоменах) `includeSubDomains` в HSTS.
  4. Добавить `rel="noopener noreferrer"` на 11 оставшихся `target="_blank"` ссылок.
- **Как проверить:** `transport_check.py https://tradingsworld.com --json` → 0 предупреждений по cookies и заголовкам безопасности.
- **Опережающий индикатор:** Зелёный статус безопасности в `transport_check.py` и SEOmator Security ≥ 96/100.

---

## БЛОК 2. Приоритетные технические, CWV и архитектурные доработки (Недели 1–3)

### 2.1. [КРИТИЧНО] Привести мобильные Core Web Vitals в зелёную зону (`LCP 10.91s → ≤2.5s`, `CLS 0.165 → ≤0.1`)
- **Поверхность:** `Codebase/CMS` (Битрикс) + `Hosting/DNS` (Nginx)
- **Трудоёмкость:** Высокая (3–5 дней)
- **Зависимости:** Требует выполнения п. 1.4 (`burbon.snow` и `skyweb24.popuppro`) первым шагом.
- **Что сделать:**
  1. В Главном модуле Битрикс включить объединение и минификацию CSS и JS (убрать 21–29 отдельных CSS и 21–31 JS на страницу; вычистить неиспользуемые бандлы — сейчас 1 184 KiB JS и 381 KiB CSS мёртвым грузом).
  2. Настроить **Композитный сайт** Битрикс (или Nginx FastCGI micro-caching) и отключить старт PHP-сессии `PHPSESSID` для анонимных посетителей и роботов на контентных страницах.
  3. Включить Brotli (`ngx_brotli`) и HTTP/2 (HTTP/3 `alt-svc`), добавить `preconnect` для `cdnjs.cloudflare.com`.
  4. Снять `loading="lazy"` с выше-сгиба изображений на 17 страницах каталога (`perf-lazy-above-fold`), добавить `fetchpriority="high"` и preload для LCP-кандидата.
  5. Проставить явные `width`/`height` на 48/71 изображениях и `max-width: 100%; height: auto;` (решает `CLS 0.165` и `mobile-horizontal-scroll` на 23/50 страницах, вкл. фото `450px` и `iframe`).
  6. Перевести оставшиеся PNG/JPG в WebP/AVIF с `srcset`/`sizes`.
- **Как проверить:** Повторный `seomator audit https://tradingsworld.com --cwv --mobile` → `LCP ≤ 2.5s`, `FCP ≤ 1.8s`, `TTFB ≤ 800ms`, `CLS ≤ 0.1`, `mobile-horizontal-scroll = 0`.
- **Опережающий индикатор:** Переход URL в статус «Хорошие» в отчёте Core Web Vitals в Google Search Console (окно 28 дней).

### 2.2. [КРИТИЧНО] Устранить 95–96% дублирование и каннибализацию карточек индикаторов
- **Поверхность:** `Codebase/CMS` (инфоблок каталога Битрикс)
- **Трудоёмкость:** Средняя (1–2 дня)
- **Зависимости:** Требует подтверждения владельца по п. 6 из `fixes/README.md`.
- **Что сделать:**
  - Объединить 4 карточки `Money Hunter SMC 1.0` (`1 мес`, `6 мес`, `12 мес`, `бессрочно`) в **одну** каноническую карточку с переключателем периода подписки (301-редирект со старых URL на основной + несколько `Offer` внутри `offers` / `ProductGroup`), аналогично объединить 2 карточки `Smart Trade Assistant` (`1 мес` и `бессрочно`).
  - Если коммерчески нужно оставить отдельные URL — уникализировать текст минимум на 60% и внедрить схему `ProductGroup` (`hasVariant`).
- **Как проверить:** `seomator audit --crawl -m 50` → `content-duplicate-near = 0` и `social-duplicate-og = 0`.
- **Опережающий индикатор:** Консолидация показов и рост позиций по «индикатор money hunter smc» и «smart trade assistant».

### 2.3. [ВЫСОКИЙ] Синхронизировать NAP и починить раздел `/o-nas/*` (Bitrix Sites24) + единый JSON-LD
- **Поверхность:** `Codebase/CMS` (шаблон `/local/templates/main/` и Sites24 `/o-nas/*`)
- **Трудоёмкость:** Средняя (1–2 дня)
- **Зависимости:** Требует подтверждения единых NAP-данных владельцем (п. 1–3 в `fixes/README.md`).
- **Что сделать:**
  1. Утвердить и выровнять во всех шаблонах единый офис (`5-Н` vs `30/3, пом. 9-Н`), телефон (`+7 812` vs `+7 499`) и VK (`vk.com/tradings_world` vs `vk.com/trading_learning`).
  2. Внедрить `fixes/01-organization-website-schema.jsonld` на **всех** страницах (включая `/o-nas/*`), удалить дублирующую Microdata `Organization` и сломанную Microdata `WebSite` (`https://tradingsworld.com//` и относительный `SearchAction`).
  3. В Sites24 `/o-nas/*` отключить двойной вывод `og:title`/`og:description`/`og:url`/`og:type`, исправить `&amp;quot;` в `og:title` контактов, заменить двойной `<h1>Добро пожаловать</h1>` на один ключевой H1, убрать сломанные H2 (`На образовательной` × 3) и тег `<center>`.
  4. Добавить `fixes/02-person-trader-schema.jsonld` (`ProfilePage` + `Person`) на все 7 страниц трейдеров; исправить `educationalLevel` на `Smart Money Pro` (с «Начинающий» на «Средний / Продвинутый») и убрать дрейф `geo-schema-drift` на 6 карточках.
- **Как проверить:** `parse_html.py` и `page_checks.py` на `/`, `/o-nas/`, `/o-nas/contacts/`, `/o-nas/trader-chisty/` → 0 `duplicate-meta-tags`, 0 `multiple-h1`, валидный JSON-LD `@graph` на всех страницах.
- **Опережающий индикатор:** Единая карточка организации и профили авторов без ошибок в Rich Results Test.

### 2.4. [ВЫСОКИЙ] Семантическая разметка, доступность, JS-ошибки и OG-картинки категорий
- **Поверхность:** `Codebase/CMS` (шаблоны Битрикс)
- **Трудоёмкость:** Средняя (2 дня)
- **Что сделать:**
  1. Обернуть основной контент всех страниц основного шаблона в `<main>` (убирает Critical `a11y-main-landmark` на 50/50 страниц и `geo-content-structure`).
  2. Исправить 2 необработанные JS-ошибки `Cannot read properties of null (reading 'style')` на главной.
  3. Убрать пустой `<h2>` в шаблоне карточек курсов (17/50 страниц), добавить `alt` на `icon-g-03.svg` (22/50 страниц) и на 7 control-иконок, добавить `aria-label` на кнопки поиска/меню/закрытия, `<label>` на 3 поля форм авторизации/поиска и `title` на `iframe` Kinescope (17/50 страниц).
  4. Заменить `og:image` размером 313×313 на 5 категориях каталога (`kursy-smart-money`, `torgovye-indikatory`, `online-torgovlia`, `trading-sovetniki`, `kurs-snayper`) на баннеры **1200×630**.
  5. Исправить битые якорные ссылки `#` на 5 кейсах и добавить `<th>` в таблицы на 2 кейсах; унифицировать внутренние ссылки со слешем на конце (`crawl-canonical-form-drift`).
- **Как проверить:** `seomator audit --crawl -m 50` → `a11y-main-landmark = 0`, `images-alt-present = 0`, `social-og-image-reachable = 0`, `js-console-errors = 0`; `agent_ux_check.py ≥ 90/100`.
- **Опережающий индикатор:** Рост оценки Accessibility (с 70 до ≥90) и корректные превью ссылок в Telegram/VK.

---

## БЛОК 3. Стратегические инвестиции — E-E-A-T, Контент, Перелинковка и GEO (Недели 3–8)

### 3.1. [ВЫСОКИЙ] Внедрить авторство (bylines), `dateModified` и JSON-LD `Article` на 570 YMYL-статьях
- **Поверхность:** `Codebase/CMS` (шаблоны `/base/` и `/magazine/news/`)
- **Трудоёмкость:** Средняя (3–5 дней)
- **Зависимости:** Опирается на п. 2.3 (`ProfilePage`/`Person` JSON-LD на страницах трейдеров).
- **Что сделать:** Добавить на всех 177 статьях `/base/` и 393 статьях `/magazine/news/` видимый блок «Автор / Проверил эксперт» со ссылкой на `/o-nas/trader-*`, видимые даты публикации и последнего обновления, а также JSON-LD `Article` с привязкой `author: {"@id": "...#person"}` и `publisher: {"@id": "...#organization"}`.
- **Как проверить:** `seomator audit` → `eeat-author-byline` и `eeat-content-dates` в статусе `pass`.
- **Опережающий индикатор:** Положительная динамика позиций информационных запросов при непрерывных core-обновлениях Google.

### 3.2. [ВЫСОКИЙ] Контент-рычаги для GEO и коммерческого спроса
- **Поверхность:** `Codebase/CMS` + `Off-Site Accounts`
- **Трудоёмкость:** Высокая (2–4 недели)
- **Что сделать:**
  1. На странице `/katalog/torgovye-indikatory/indikator-snayper-dlya-tradingview/` добавить блок прямого ответа (60–140 слов), скриншоты из TradingView, инструкцию подключения и таблицу сравнения с Money Hunter SMC.
  2. Создать флагманский pillar-гайд «Smart Money (SMC) от А до Я: структура, ликвидность, OB, FVG» в `/base/` и связать его контекстной перелинковкой с 694 терминами Словаря, 153 книгами и коммерческими курсами `/katalog/kursy-smart-money/`.
  3. Опубликовать HTML-версии ключевых документов (Политика конфиденциальности, Договор оферты, Уведомление о рисках, Редакционная политика) со ссылками из футера (сейчас только PDF).
  4. Определиться со статусом `/webinars/active/` и `/magazine/video/*` (п. 4 в `fixes/README.md`): либо открыть и дополнить текстовыми конспектами + `VideoObject` JSON-LD, либо убрать из сквозной навигации.
  5. Консолидировать бренд на внешних площадках (единое имя «Мир Трейдинга (tradingsworld.com)» на YouTube, VK, RuTube, Дзене, Telegram, TradingView; решить политику сателлитов `m-hunter.ru` / `moneyhuntersmc.ru`).
  6. Опционально опубликовать `/llms.txt` (`fixes/03-robots-and-llms.txt`) и подключить IndexNow (Яндекс/Bing).
- **Как проверить:** Рост цитируемости на повторном 6-запросном Search & Entity Grounding Check.
- **Опережающий индикатор:** Появление `tradingsworld.com` в ответах по «индикатор снайпер для tradingview» и рост небрендового трафика на `/base/` и `/katalog/`.

### 3.3. [СРЕДНИЙ] Сетевая диагностика WAF/Nginx и подключение аналитики первого лица
- **Поверхность:** `Hosting/DNS`
- **Трудоёмкость:** Низкая (2–3 часа)
- **Что сделать:**
  1. Проверить правила Nginx/WAF: убедиться, что не блокируются зарубежные IP Googlebot (при аудите зарубежный VPN IP получал таймаут на 149.154.71.8, а `HeadlessChrome` получал 403).
  2. Подключить API Google Search Console / CrUX и Яндекс.Вебмастера для отслеживания полевых CWV (`LCP`, `INP`, `CLS`) и индексации всех 1 462 URL.

---

## БЛОК 4. Протокол контрольной перепроверки через 30 дней (целевая дата: 28.01.2027)

1. **Автоматический diff в SEOmator:**
   - `seomator audit https://tradingsworld.com --cwv --mobile --format llm`
   - `seomator audit https://tradingsworld.com --crawl -m 50 --format llm`
   - `seomator compare tradingsworld.com`
   - **Критерии успеха:** Performance ≥ 85, `LCP ≤ 2.5s`, `CLS ≤ 0.1`, `crawl-blocked-images = 0`, `links-broken-internal = 0`, `core-title-unique = 0`, `content-duplicate-near = 0`, `a11y-main-landmark = 0`.
2. **Проверки Claude SEO:**
   - `transport_check.py https://tradingsworld.com --json` → 0 ошибок по cookies/заголовкам.
   - `sitemap_discovery.py https://tradingsworld.com --expand --json` → `duplicates_across_files: 0`.
   - `agent_ux_check.py https://tradingsworld.com --json` → score ≥ 90.
   - Валидация 4 типов страниц (`/`, `/katalog/kursy-smart-money/smart-money-pro/`, `/magazine/news/...`, `/o-nas/trader-chisty/`) в Google Rich Results Test.
3. **Повторный Search & Entity Grounding Check (6 запросов):**
   - Повторить все 6 запросов из раздела 5.2 `FULL-AUDIT-REPORT.md`.
   - **Критерий успеха:** появление и цитирование `tradingsworld.com` по «индикатор снайпер для tradingview» (минимум 4/6 запросов вместо 3/6) и отсутствие противоречий NAP в сниппетах.
