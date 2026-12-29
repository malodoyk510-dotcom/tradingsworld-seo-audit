# Ready-to-Paste Fix Kit — tradingsworld.com

Дата подготовки: 2026-12-29

## Состав комплекта правок

| Файл | Назначение | Куда внедрять | Влияние | Трудоёмкость | Готовность |
|---|---|---|---|---|---|
| `01-organization-website-schema.jsonld` | Единый JSON-LD `@graph` (`Organization` + `WebSite` с абсолютным `SearchAction`) | `<head>` всех шаблонов (включая `/o-nas/` Sites24!) + удалить дублирующую Microdata `Organization` и `https://tradingsworld.com//` | Высокое | Низкая | Требует подтверждения NAP (см. TO CONFIRM) |
| `02-person-trader-schema.jsonld` | Шаблон JSON-LD `ProfilePage` + `Person` для трейдеров-экспертов (пример: Сергей Чистый) | `<head>` страниц `/o-nas/trader-*` + привязать `#person` как `author` в `Article` | Высокое | Низкая | Готов к внедрению |
| `03-robots-and-llms.txt` | Исправленный `robots.txt` (разблокировка `.webp`, `.svg`, `.ico`, `.woff2`, `PAGEN_2=`, очистка `Clean-param` и дублей `Sitemap`) + опциональный `/llms.txt` | Корень сайта (`/robots.txt`, `/llms.txt`) | Критичное (robots.txt) / Низкое (llms.txt) | Низкая | Готов к внедрению |
| `04-titles-and-descriptions.csv` | Исправление дублирующихся, пустых, обрезаемых и содержащих опечатки `title` / `description` на 10 ключевых URL | SEO-поля инфоблоков Битрикс и настройки страниц Sites24 | Высокое | Низкая | Готов к внедрению |
| `05-copy-and-offsite.md` | Устранение противоречий NAP, исправление 3 битых ссылок 404 и 3 пустых `href=""`, GEO-блок для «Снайпер TradingView», консолидация бренда | Шаблоны Битрикс, текст `/katalog/trading-sovetniki/`, внешние соцсети | Высокое | Средняя | Требует подтверждения NAP (см. TO CONFIRM) |
| `06-nginx-and-bitrix-perf.md` | Конфиги Nginx (301, HSTS, COOP, Permissions-Policy, CSP Report-Only, Brotli, кеш), безопасные cookies и план оптимизации Битрикс CWV | Сервер Nginx, `php.ini`, `bitrix/.settings.php`, админка Битрикс | Критичное | Средняя | Готов к тестированию на staging |

## TO CONFIRM (факты, требующие подтверждения владельца перед деплоем)

1. **Актуальный юридический/фактический адрес офиса ООО «МИР»:** на сайте обнаружен конфликт — в JSON-LD и футере указано `ул. Торжковская, д. 5, литера А, офис 5-Н`, а на `/o-nas/contacts/` — `офис 30/3, пом. 9-Н` и `помещ./офис 30`. Подтвердите единый правильный вариант перед обновлением `01-organization-website-schema.jsonld` и страницы контактов.
2. **Актуальный телефон поддержки:** в основном шаблоне и JSON-LD указано `+7 (812) 214-14-41`, в футере раздела `/o-nas/*` — `+7 (499) 999-12-24`. Подтвердите, какой номер основной (или оба действующие).
3. **Группа ВКонтакте:** в основном шаблоне и `sameAs` указана `https://vk.com/tradings_world`, в футере `/o-nas/*` — `https://vk.com/trading_learning`. Подтвердите актуальный URL сообщества.
4. **Статус индексации разделов `/webinars/active/` и `/magazine/video/*`:** оба раздела сейчас закрыты `<meta name="robots" content="noindex, nofollow">`, но при этом на них ведут прямые ссылки из главного меню и футера. Подтвердите, закрыты ли они намеренно (если да — уберите их из сквозных меню или снимите nofollow/подготовьте посадочные; если случайно — снимите `noindex`).
5. **Точная версия PHP на сервере:** подтвердите через `php -v` или у хостера, что сборка PHP защищена от критических RCE-уязвимостей CVE-2026-109618 / CVE-2026-109619 (исправлено в PHP 8.5.12 / 8.4.27 / 8.3.36 / 8.2.35 или бэкпортом ОС).
6. **Судьба 4 дублей карточек `Money Hunter SMC 1.0` и 2 дублей `Smart Trade Assistant`:** подтвердите предпочтительный вариант — объединение тарифов (1 мес / 6 мес / 12 мес / бессрочно) в одну карточку товара с переключателем периодов (рекомендуется для SEO) либо настройка `rel="canonical"` + `ProductGroup`.
7. **Домены-сателлиты (`m-hunter.ru`, `moneyhuntersmc.ru`, `tradings.world`):** подтвердите, принадлежат ли они компании и используются ли под платный трафик (в этом случае стоит закрыть их от дублирования органики или явно связать с основным брендом `tradingsworld.com`).
8. **Проверка поддоменов для HSTS `includeSubDomains` / `preload`:** перед добавлением `includeSubDomains` убедитесь, что `learn.tradingsworld.com`, `crmform.tradingsworld.com`, `landings.tradingsworld.com` и все остальные поддомены имеют валидный HTTPS.

## Команды верификации после внедрения

```bash
# 1. Проверка robots.txt, sitemap, заголовков и cookies
python "C:\Users\malod\.gemini\config\skills\claude-seo\scripts\runtime.py" run transport_check.py https://tradingsworld.com --json
python "C:\Users\malod\.gemini\config\skills\claude-seo\scripts\runtime.py" run sitemap_discovery.py https://tradingsworld.com --expand --json

# 2. Повторный аудит SEOmator и сравнение прогресса с базовым замером
seomator audit https://tradingsworld.com --cwv --mobile --format llm
seomator audit https://tradingsworld.com --crawl -m 50 --format llm
seomator compare tradingsworld.com
```
