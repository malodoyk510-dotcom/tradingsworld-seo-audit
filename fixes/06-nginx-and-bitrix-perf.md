# Готовые конфигурации Nginx и PHP/Bitrix для tradingsworld.com

> ВАЖНО: перед применением на production протестируйте `nginx -t` на staging и сверьте список доверенных доменов в `Content-Security-Policy` (Яндекс.Метрика, Kinescope, Bitrix CDN, TradingView, YouTube/VK).

## 1. Nginx: 301-редиректы битых URL, сжатие Brotli, заголовки безопасности и кеш статики

```nginx
# 1) 301-редирект со старого раздела /katalog/sovetniki/ (3 битые ссылки 404)
location ~ ^/katalog/sovetniki/(.*)$ {
    return 301 https://tradingsworld.com/katalog/trading-sovetniki/$1;
}

# 2) HSTS с includeSubDomains (включайте preload только после проверки всех поддоменов: learn, crmform, landings!)
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
add_header Cross-Origin-Opener-Policy "same-origin-allow-popups" always;
add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;

# 3) CSP (сначала внедрять в режиме Report-Only, чтобы ничего не сломать!)
add_header Content-Security-Policy-Report-Only "default-src 'self' https:; script-src 'self' 'unsafe-inline' 'unsafe-eval' https://mc.yandex.ru https://mc.yandex.com https://bitrix.info https://cdnjs.cloudflare.com; img-src 'self' data: https:; style-src 'self' 'unsafe-inline' https:; frame-src 'self' https://kinescope.io https://www.youtube.com https://vk.com https://vk.ru https://rutube.ru;" always;

# 4) Brotli (если установлен модуль ngx_brotli)
brotli on;
brotli_comp_level 5;
brotli_types text/plain text/css application/json application/javascript text/xml application/xml image/svg+xml;

# 5) Кеширование статики (JS/CSS/шрифты/изображения)
location ~* \.(?:css|js|woff2?|svg|webp|avif|png|jpe?g|gif|ico)$ {
    expires 30d;
    add_header Cache-Control "public, max-age=2592000, immutable";
}
```

## 2. PHP / Bitrix (`php.ini` / `.htaccess` / `bitrix/.settings.php`): безопасные флаги cookies

Сейчас `PHPSESSID` и `BITRIX_ST_SALE_UID` выставляются на HTTPS-сайте без флагов `Secure` и `SameSite`:

```ini
; php.ini (для PHPSESSID)
session.cookie_secure = 1
session.cookie_httponly = 1
session.cookie_samesite = Lax
```

В `bitrix/.settings.php` (секция `cookies`) — включить `secure => true` и `samesite => 'Lax'` для системных cookies Битрикса (`BITRIX_ST_SALE_UID` и др.).

## 3. Bitrix: оптимизация скорости (LCP 10.91s -> <2.5s, FCP 5.69s -> <1.8s, CLS 0.165 -> <0.1)

1. **Настройки -> Настройки продукта -> Настройки модулей -> Главный модуль:**
   - Включить «Объединять CSS файлы» и «Объединять JS файлы» (сейчас загружается 21-29 CSS и 21-31 JS файлов на каждой странице, из них 381 KiB CSS и 1184 KiB JS не используются при загрузке!).
   - Включить «Создавать сжатую копию объединённых CSS и JS файлов».
   - Проверить и включить **Композитный сайт (Composite Cache)** или Nginx FastCGI micro-caching для неавторизованных посетителей (и не стартовать PHP-сессию `PHPSESSID` для анонимных гостей/краулеров на контентных страницах — это резко снизит TTFB и нагрузку на сервер).
2. **Удалить/заменить сезонный и тяжёлый мусор на всех страницах:**
   - Модуль `burbon.snow`: отключить загрузку древнего `jquery-1.10.0.min.js` (из-за него jQuery грузится дважды на 33/50 страниц и инжектируются 25 `<img>` снежинок без `alt=""` и без `width`/`height`).
   - Модуль `skyweb24.popuppro`: сжать баннер `shk2inxv8j71g2841mk4zfeh9lgnwwlc.png` с **1,810 КБ** до `<80 КБ` (WebP/AVIF), загружать скрипт и стили попапа отложенно (по таймеру/скроллу, не в `<head>`), и отключить полноэкранные exit-intent оверлеи на мобильных (сейчас `mobile-interstitials` срабатывает на 16/50 страницах).
3. **Изображения и вёрстка:**
   - Убрать `loading="lazy"` с выше-сгиба (above-the-fold) изображений на 17 страницах каталога (`perf-lazy-above-fold`), добавить `fetchpriority="high"` и `<link rel="preload" as="image">` для главного LCP-элемента.
   - Проставить явные `width` и `height` на всех 48/71 изображениях без размеров + добавить `max-width: 100%; height: auto;` для устранения горизонтального переполнения (`mobile-horizontal-scroll` на 23/50 страницах, включая фото `width="450"` в слайдере трейдеров).
4. **Проверка безопасности PHP (CVE-2026-109618 / CVE-2026-109619):**
   - Сервер использует PHP (`Set-Cookie: PHPSESSID=`), точная версия скрыта. Выполните на сервере `php -v` и подтвердите у хостера, что установлена исправленная версия PHP (`8.5.12+`, `8.4.27+`, `8.3.36+`, `8.2.35+`) или пропатченный вендорский бэкпорт.
