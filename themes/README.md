# Shayan AI interfaces (themes)

Settings → **Interfaces** lists every pack from `themes/index.json`. A pack is installed (copied into the browser's local storage), then activated.

Add a new interface:
1. Create `themes/<id>/theme.css`. Scope every rule under `body[data-ui="<id>"]`. CSS only: scripts, `@import` and external `url(...)` are rejected on install.
2. Add an entry to `themes/index.json` (`id`, `version`, `file`, `name.en/fa`, `desc.en/fa`, `swatches`).
3. Add the file path to `SHELL_FILES` in `sw.js` so it works offline, and bump the cache name.

# رابط‌های Shayan AI

تنظیمات ← **رابط‌های کاربری** همه‌ی بسته‌های `themes/index.json` را نشان می‌دهد. بسته اول نصب می‌شود (داخل حافظه‌ی محلی مرورگر) و بعد فعال می‌شود.
برای افزودن رابط تازه: یک `theme.css` بسازید که همه‌ی قانون‌هایش زیر `body[data-ui="<id>"]` باشد (فقط CSS)، آن را در `themes/index.json` ثبت کنید و مسیرش را به `SHELL_FILES` در `sw.js` اضافه کنید.
