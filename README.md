# اسکرینر فیوچرز بایننس

صفحه‌ی وب سبک برای دیدن **همه‌ی کوین‌های فیوچرز USDT-M بایننس**، مرتب‌شده از بیشترین ریزش تا بیشترین رشد، در بازه‌های **۲ / ۶ / ۱۲ / ۲۴ ساعته**.

![نسخه](https://img.shields.io/badge/version-2.7.0-f0b90b?style=flat-square)
![لایسنس](https://img.shields.io/badge/license-MIT-0ecb81?style=flat-square)
![بدون وابستگی](https://img.shields.io/badge/dependencies-none-6b7785?style=flat-square)

**نسخه آنلاین (بدون نصب):** https://nigabyte031.github.io/binance-futures-screener/

**نمونه استقرار روی سرور شخصی (همین ریپازیتوری):** https://whatchlist.cc.cd
API آن: `https://whatchlist.cc.cd/api/v1` — مستندات تعاملی: https://whatchlist.cc.cd/api

![پیش‌نمایش — تم تیره](docs/preview.png)

<p align="center">
  <img src="docs/preview-light.png" alt="تم روشن" width="49%">
  <img src="docs/preview-watch.png" alt="حالت چک‌لیست" width="49%">
</p>

<p align="center">
  <img src="docs/preview-mobile.png" alt="نمای موبایل" width="34%">
</p>

---

## نصب با یک دستور

> **راهنمای کامل قدم‌به‌قدم (با عیب‌یابی و چک‌لیست): [INSTALL.md](INSTALL.md)**

روی سرور (Ubuntu / Debian / CentOS / Rocky / Alma / Fedora / Arch / Alpine / openSUSE) همین یک خط:

```bash
curl -fsSL https://raw.githubusercontent.com/NigaByte031/binance-futures-screener/main/install.sh | bash
```

**فقط یک سؤال می‌پرسد: دامنه.** اگر دامنه ندارید خالی بگذارید تا سایت با IP کار کند؛ اگر بدهید، nginx و HTTPS هم خودکار راه می‌افتند. لازم نیست `sudo` را خودتان بنویسید — اسکریپت اگر root نباشد خودش با sudo دوباره اجرا می‌شود. در پایان آدرس سایت را چاپ می‌کند.

برای نصب بدون هیچ سؤالی (اسکریپت، cloud-init، CI) از `--unattended` استفاده کنید:

```bash
curl -fsSL https://raw.githubusercontent.com/NigaByte031/binance-futures-screener/main/install.sh | bash -s -- --unattended
```

پشت صحنه چه می‌کند:

1. python3 و ابزار دانلود را بررسی و در صورت نبودن نصب می‌کند
2. **اولین پورت آزاد** را انتخاب می‌کند (از ۸۰۸۰ به بعد) — اگر پورت بگیرید، همان را می‌گیرد
3. فایل‌ها را در `/opt/binance-futures-screener` می‌نشاند و کاربر بدون دسترسی `bfscreener` می‌سازد
4. سرویس **systemd** (یا **OpenRC** روی Alpine) می‌سازد، در بوت ثبت می‌کند و بالا می‌آورد
5. اگر ufw یا firewalld فعال باشد پورت را باز می‌کند
6. با `/healthz` سالم بودن سرویس را **تأیید** می‌کند و آدرس نهایی را چاپ می‌کند

### با دامنه و HTTPS — باز هم یک دستور

```bash
curl -fsSL https://raw.githubusercontent.com/NigaByte031/binance-futures-screener/main/install.sh \
  | bash -s -- --domain screener.example.com --email you@example.com
```

دامنه بدهید، بقیه‌اش خودکار است: نصب nginx، ریورس‌پروکسی، گواهی رایگان Let's Encrypt و ریدایرکت به `https`. (اگر DNS هنوز به سرور وصل نباشد، نصب نمی‌شکند؛ با HTTP بالا می‌آید و دستور اصلاح را چاپ می‌کند.)

### سرورهایی که از پنل مدیریتی استفاده میکنند

نسخه ۲.۶.۰ نصبکننده بهطور خودکار تشخیص میدهد که nginx کدام پوشه را میخواند و فایل را در همانجا مینویسد. اگر از نصب قدیمی مهاجرت کردهاید یا به هر دلیل میخواهید ریورسپروکسی را دستی کنترل کنید، از مسیر زیر استفاده کنید:

در این حالت اجازه دهید نصبکننده فقط سرویس پایتون را بالا بیاورد و ریورسپروکسی را در کنار سایتهای موجود اضافه کنید:

```bash
curl -fsSL https://raw.githubusercontent.com/NigaByte031/binance-futures-screener/main/install.sh \
  | bash -s -- --port 18080 --bind 127.0.0.1 --domain screener.example.com --no-nginx --no-firewall
```

بعد یک vhost تازه در `/etc/nginx/sites-enabled/screener.example.com.conf` بسازید و حتماً مسیر `/api/v1/stream` را بدون بافر پراکسی کنید:

```nginx
server {
    listen 80;
    server_name screener.example.com;
    location ^~ /.well-known/acme-challenge/ { root /var/www/certbot; }
    location / { return 301 https://screener.example.com$request_uri; }
}

server {
    listen 443 ssl;
    http2 on;
    server_name screener.example.com;
    ssl_certificate     /etc/letsencrypt/live/screener.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/screener.example.com/privkey.pem;

    location /api/v1/stream {
        proxy_pass http://127.0.0.1:18080;
        proxy_http_version 1.1;
        proxy_set_header Connection '';
        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 3600s;
    }

    location / {
        proxy_pass http://127.0.0.1:18080;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

ترتیب درست: اول یک vhost موقت فقط HTTP بسازید تا certbot چالش را پاس دهد، گواهی را بگیرید، سپس بلوک HTTPS بالا را جایگزین و nginx را ریلود کنید. دستورهای کامل و deploy-hook تمدید گواهی در [INSTALL.md](INSTALL.md) است.

### حالت تعاملی (اگر می‌خواهید خودتان انتخاب کنید)

```bash
curl -fsSL https://raw.githubusercontent.com/NigaByte031/binance-futures-screener/main/install.sh | bash -s -- --interactive
```

پورت، دامنه، nginx، SSL، ایمیل و فایروال را تک‌تک می‌پرسد. اگر ترمینال تعاملی نباشد، خودش به حالت خودکار برمی‌گردد.

### گزینه‌ها

| گزینه | کار |
|---|---|
| `--port <n>` | پورت سرویس (پیش‌فرض: اولین پورت آزاد از ۸۰۸۰) |
| `--domain <d>` | دامنه؛ nginx و SSL را هم خودکار راه می‌اندازد |
| `--email <mail>` | ایمیل برای Let's Encrypt |
| `--dir <path>` | مسیر نصب (پیش‌فرض `/opt/binance-futures-screener`) |
| `--bind <addr>` | آدرس bind (پیش‌فرض `0.0.0.0` یا `127.0.0.1` پشت nginx) |
| `--unattended` | هیچ سؤالی نپرسد (برای نصب خودکار) |
| `--interactive`, `-i` | حالت پرسش‌وپاسخ کامل |
| `--no-domain` | حذف دامنه و برگشت به دسترسی با IP |
| `--menu` | باز کردن منوی تنظیمات (همان `binance-screener`) |
| `--no-nginx` / `--no-ssl` / `--no-firewall` | غیرفعال کردن هر مرحله |
| `--dry-run` | فقط نشان بده چه می‌کند؛ هیچ تغییری اعمال نمی‌شود |
| `--check` | گزارش وضعیت سیستم و نصب فعلی |
| `--uninstall` | حذف کامل |
| `--help` / `--version` | راهنما و نسخه |

### به‌روزرسانی

همان دستور نصب را دوباره بزنید. تنظیمات فعلی (پورت، دامنه، مسیر) از `/etc/binance-screener.install` خوانده می‌شود، از نسخه‌ی نصب‌شده بکاپ گرفته می‌شود و **اگر سرویس جدید بالا نیاید، نسخه‌ی قبلی خودکار برمی‌گردد**.

```bash
curl -fsSL https://raw.githubusercontent.com/NigaByte031/binance-futures-screener/main/install.sh | bash
```

### منوی مدیریت — بعد از نصب

یک دستور، یک منو. نه پرچم حفظ می‌کنی، نه فایل کانفیگ دست می‌زنی:

```bash
binance-screener        # یا کوتاه‌تر: bfs
```

```
  Binance Futures Screener // منوی مدیریت
────────────────────────────────────────────────────────────
  وضعیت   فعال
  آدرس    https://screener.example.com
  پورت    8080    دامنه  screener.example.com    SSL  فعال
────────────────────────────────────────────────────────────
   1   نمایش وضعیت و سلامت سرویس
   2   تغییر پورت
   3   تنظیم یا تغییر دامنه   (HTTPS خودکار)
   4   حذف دامنه و برگشت به دسترسی با IP
   5   ری‌استارت سرویس
   6   دیدن لاگ سرویس
   7   به‌روزرسانی به آخرین نسخه
   8   حذف کامل نصب
   0   بستن منو
────────────────────────────────────────────────────────────
```

هر گزینه همان نصب‌کننده را با تنظیمات جدید اجرا می‌کند، پس بکاپ/بازگشت خودکار و بررسی سلامت همیشه فعال است. منو خودش دسترسی root لازم ندارد؛ فقط هنگام اعمال تغییر رمز `sudo` می‌پرسد.

### وضعیت و عیب‌یابی

چک کامل استقرار (همراه گواهی TLS، API و جریان زنده) با یک دستور:

```bash
curl -fsSL https://raw.githubusercontent.com/NigaByte031/binance-futures-screener/main/smoke-test.sh -o smoke-test.sh
bash smoke-test.sh whatchlist.cc.cd 18080
```

اگر اسکریپت را خارج از سرور اجرا میکنید، چک پورت محلی را رد کنید: `BFS_SMOKE_SKIP_LOCAL=1 bash smoke-test.sh whatchlist.cc.cd`.


```bash
# گزارش یک‌نگاهی: سیستم‌عامل، init، پایتون، فایروال، پورت، وضعیت سرویس
curl -fsSL https://raw.githubusercontent.com/NigaByte031/binance-futures-screener/main/install.sh | bash -s -- --check

# ببینید دقیقاً چه کاری انجام می‌شود، بدون تغییر چیزی
curl -fsSL https://raw.githubusercontent.com/NigaByte031/binance-futures-screener/main/install.sh | bash -s -- --dry-run

# لاگ کامل نصب
tail -n 50 /var/log/binance-screener-install.log
```

### حذف کامل

```bash
curl -fsSL https://raw.githubusercontent.com/NigaByte031/binance-futures-screener/main/install.sh | bash -s -- --uninstall
```

سرویس، فایل‌ها، کاربر سرویس و کانفیگ nginx پاک می‌شوند (گواهی SSL در certbot می‌ماند و دستور حذفش چاپ می‌شود).

### چه چیزی روی سرور ساخته می‌شود

| مسیر | چیست |
|---|---|
| `/opt/binance-futures-screener/` | خود برنامه (`index.html` + `server.py`) |
| `/etc/systemd/system/binance-screener.service` | سرویس (یا `/etc/init.d/binance-screener` روی Alpine) |
| `/etc/binance-screener.install` | تنظیمات نصب برای به‌روزرسانی بعدی |
| `/etc/nginx/conf.d/binance-screener.conf` | فقط وقتی دامنه بدهید؛ روی Alpine `http.d` و روی سرورهای پنلداری مثل CyberPanel باید دستی در `sites-enabled` ساخته شود |
| `/var/log/binance-screener-install.log` | لاگ نصب |
| `/usr/local/bin/binance-screener` | دستور منوی تنظیمات (لینک `bfs` هم ساخته می‌شود) |
| `/usr/local/lib/binance-screener/install.sh` | کپی نصب‌کننده که منو از آن استفاده می‌کند |

سرویس با کاربر بدون دسترسی اجرا می‌شود و سخت‌سازی systemd دارد (`NoNewPrivileges`, `ProtectSystem`, `PrivateTmp`, محدودیت syscall و …).

---

## نصب با Docker

```bash
git clone https://github.com/NigaByte031/binance-futures-screener.git
cd binance-futures-screener

# پورت را در docker-compose.yml عوض کنید
docker compose up -d
```

یا بدون compose:

```bash
docker build -t binance-screener .
docker run -d --name binance-screener -p 8080:8080 --restart unless-stopped binance-screener
```

---

## اجرای دستی (بدون نصب)

فقط `python3` لازم است:

```bash
git clone https://github.com/NigaByte031/binance-futures-screener.git
cd binance-futures-screener
python3 server.py --port 8080
```

یا حتی ساده‌تر: فایل `index.html` را مستقیم در مرورگر باز کنید — به هیچ سروری نیاز ندارد.

---

## امکانات صفحه

**رابط بازطراحی‌شده (نسخه ۲.۷)**

- **نوار خلاصه‌ی بازار** به‌جای چهار کارت قبلی: یک نوار ۷۴ پیکسلی با شمارش صعودی/نزولی و نوار سهم بازار، میانگین تغییر، بیشترین رشد و بیشترین ریزش، و تعداد نماد فعال — داده در همان یک نگاه، بدون بلعیدن نیمه‌ی صفحه
- **جدول عدد-محور**: هر ستون درصد ۷۶ پیکسل با عدد ۱۳ پیکسلی راست‌چین و یک میله‌ی شدت ۲۶ پیکسلی زیر آن؛ ستون فعال با باند محو و هدر طلایی. دیگر کل سلول رنگی نیست، پس عدد اول دیده می‌شود
- **مرتب‌سازی واقعی روی هدرها** (با `aria-sort`): کلیک روی هر هدر همان ستون را مرتب می‌کند و کلیک دوباره جهت را برمی‌گرداند؛ کلیک روی هدر یک ستون درصد، بازه‌ی فعال را هم عوض می‌کند
- **کشوی جزئیات هر نماد**: کلیک روی ردیف یا کارت، پنل کنار/پایین با نمودار، چهار بازه، حجم و دکمه‌ی رفتن به بایننس را باز می‌کند — بدون ترک صفحه
- **به‌روزرسانی بدون پرش**: فقط خانه‌های تغییرکرده به‌روز می‌شوند، فلاش کوتاه می‌گیرند و ردیف‌ها با کمترین جابه‌جایی مرتب می‌مانند؛ اسکرول حفظ می‌شود
- **اسکلتون بارگذاری** به‌جای پوشش تمام‌صفحه، به‌همراه پیام خطا/داده‌ی کهنه با دکمه‌ی تلاش مجدد
- **میان‌بر صفحه‌کلید**: `/` جستجو، `۱–۴` بازه، `R` بارگذاری مجدد، `W` چک‌لیست، `T` تم، `?` راهنما، `Esc` بستن
- **دکمه‌ی بازنشانی فیلترها** و خط متای نتایج («۳۸۳ نماد · ۲ ساعته · بیشترین ریزش»)
- **اعلان کوتاه** برای هر افزودن/حذف از چک‌لیست
- **نوار بالای فشرده‌شونده** هنگام اسکرول

**چک‌لیست شخصی (نسخه ۲.۱)**

- هر کوین یک **ستاره** دارد: با یک کلیک به چک‌لیست اضافه یا از آن حذف می‌شود (دسکتاپ: ستون سمت چپ جدول، موبایل: گوشه‌ی کارت)
- شمارنده‌ی چک‌لیست روی دکمه‌ی بالای صفحه؛ با زدن آن فقط کوین‌های نشان‌شده نمایش داده می‌شوند
- در حالت چک‌لیست، نوار خلاصه‌ی بازار هم فقط روی همان کوین‌ها حساب می‌شود
- فهرست در `localStorage` مرورگر ذخیره می‌شود؛ بعد از بستن و باز کردن دوباره سر جایش است
- «پاک‌کردن همه» با تأیید دومرحله‌ای؛ در حالت چک‌لیست فیلتر حداقل حجم نادیده گرفته می‌شود تا کوین‌های کم‌حجم هم که خودتان علامت زده‌اید دیده شوند

**چیدمان و ظاهر (نسخه ۲ و ۳)**

- **دو تم آماده**: تیره و روشن — با دکمه‌ی بالای صفحه عوض می‌شود و در مرورگر ذخیره می‌ماند (بار اول از تنظیم سیستم‌عامل پیروی می‌کند)
- **ریسپانسیو واقعی**: روی دسکتاپ جدول کامل با هدر چسبان؛ زیر ۹۰۰ پیکسل هر کوین به **کارت** تبدیل می‌شود — تک‌ستون در موبایل و دوستون بین ۶۰۰ تا ۸۹۹ پیکسل، بدون اسکرول افقی در هیچ عرضی
- **حالت رنگ چین**: با یک گزینه در تنظیمات، قرمز = رشد و سبز = ریزش می‌شود
- **میله‌ی شدت درصدها**: طول میله‌ی زیر هر عدد با اندازه‌ی تغییر همان بازه متناسب است، پس ریزش‌های سنگین در یک نگاه دیده می‌شوند
- رنگ اختصاصی هر کوین (از روی نام آن ساخته می‌شود) برای پیدا کردن سریع‌تر در لیست
- اعداد فارسی، راست‌به‌چپ کامل، فونت وزیرمتن، `prefers-reduced-motion` و `safe-area` برای موبایل

**کارکرد**

- **چهار بازه**: ۲ / ۶ / ۱۲ / ۲۴ ساعته — با کلیک روی هدر هر ستون همان ستون مرتب می‌شود و کلیک دوم جهت را برمی‌گرداند
- **مرتب‌سازی پیش‌فرض**: از بیشترین ریزش تا بیشترین رشد
- هر ردیف هم‌زمان هر چهار بازه را نشان می‌دهد و ستون فعال هایلایت می‌شود
- نوار خلاصه: تعداد نماد، صعودی/نزولی با نوار سهم بازار، بیشترین ریزش و بیشترین رشد
- جستجوی نماد (میان‌بر `/`) + فیلتر حداقل حجم ۲۴ ساعته + بازنشانی یک‌کلیکی
- اسپارک‌لاین ۲۴ ساعته برای هر نماد
- کلیک روی هر ردیف → کشوی جزئیات همان نماد، با دکمه‌ی «بارگذاری در بایننس»
- به‌روزرسانی خودکار: جریان زنده‌ی SSE از سرور (با fallback به polling)، کندل‌ها هر ۵ دقیقه
- تنظیمات: آدرس API، رنگ‌بندی (سبز=رشد یا قرمز=رشد)، تعداد درخواست همزمان

---

## API عمومی (جدید در ۲.۴)

نمونه استقرار واقعی همین ریپازیتوری: `https://whatchlist.cc.cd/api/v1` — میتوانید مثالهای زیر را با جایگزین کردن `http://SERVER:8080` با این آدرس امتحان کنید.

علاوه بر صفحه، سرور یک **API RESTful فقط-خواندنی** هم ارائه میدهد تا بقیه بتوانند همان دادهها را در برنامهها و اسکریپتهای خود استفاده کنند:

```bash
# خلاصه بازار
curl -s http://SERVER:8080/api/v1/overview?tf=h6

# ۱۰ کوین با بیشترین ریزش ۲ ساعته
curl -s 'http://SERVER:8080/api/v1/tickers?dir=asc&limit=10'

# یک نماد
curl -s http://SERVER:8080/api/v1/ticker/BTCUSDT
```

- **بدون کلید و بدون ثبتنام**، فقط `GET`، و CORS باز (`*`) — از مرورگر هم فراخوانی میشود.
- اندپوینتها: `/health`، `/meta`، `/symbols`، `/tickers`، `/ticker/{symbol}`، `/overview` و `/stream` (همه زیر `/api/v1`).
- فیلتر، مرتبسازی، صفحهبندی و اسپارکلاین دارد.
- **راهنمای کامل:** [docs/API.md](docs/API.md) — و صفحه تعاملی `/api` روی همان سرور که هر درخواست را با دکمه «اجرا» امتحان میکند.
- سرور دادهها را **در پسزمینه و بصورت منظم** تازه نگه میدارد؛ تمام کلاینتها از **یک snapshot مشترک** میخوانند، پس ۱۰۰ کاربر همزمان تنها یک اسکن از بایننس ایجاد میکند.
- **بروزرسانی زنده**: اندپوینت `GET /api/v1/stream` (SSE) هر بار که دیتای سرور عوض شود، همان snapshot را به تمام صفحههای باز میفرستد. صفحه اصلی هم وقتی از سرور نصبشده سرو شود، از API میخواند و از همین جریان زنده بروز میشود؛ روی GitHub Pages به بایننس مستقیم برمیگردد.

---

## داده‌ها از کجا می‌آید

روی سرور نصبشده، سرور پایتون بهطور پیوسته از API فیوچرز بایننس میخواند و یک snapshot مشترک آماده نگه میدارد؛ صفحه و API هر دو از همان snapshot میخوانند. روی GitHub Pages که سروری وجود ندارد، مرورگر مستقیم به بایننس متصل میشود:

| محیط | منبع داده صفحه |
|---|---|
| سرور نصبشده | `/api/v1/tickers` + جریان زنده `/api/v1/stream` |
| GitHub Pages | مستقیم از بایننس (با همان fallback دامنهها) |

اندپوینتهای بایننس:

| کار | اندپوینت |
|---|---|
| لیست قراردادها | `GET /fapi/v1/exchangeInfo` (فیلتر `PERPETUAL` + `TRADING` + `USDT`) |
| قیمت و حجم ۲۴س | `GET /fapi/v1/ticker/24hr` |
| کندل‌ها | `GET /fapi/v1/klines?interval=15m&limit=97` برای هر نماد |

تغییر ۲/۶/۱۲ ساعته از قیمت مرجع همان لحظه (کندل ۱۵ دقیقه‌ای) حساب می‌شود و تغییر ۲۴ ساعته از خود API خوانده می‌شود.

### نکته‌ی مهم درباره‌ی محدودیت منطقه‌ای

آدرس رسمی `fapi.binance.com` در بعضی کشورها (از جمله ایران) کد **۴۵۱** برمی‌گرداند. به همین دلیل برنامه اول سراغ `www.binance.com/fapi/v1` می‌رود که همان API است و هدر `Access-Control-Allow-Origin: *` هم دارد، و اگر آن هم جواب نداد به‌ترتیب `fapi`، `fapi1`، `fapi2` و `fapi3` را امتحان می‌کند. آدرس سالم در `localStorage` ذخیره می‌شود.

اگر سرورتان پشت پروکسی است، از **تنظیمات** صفحه می‌توانید آدرس API دلخواه وارد کنید.

---

## ساختار پروژه

```text
.
├── index.html              # کل برنامه (HTML + CSS + JS، بدون وابستگی)
├── server.py               # وبسرور + API، فقط با کتابخانهی استاندارد پایتون
├── api.py                  # لایه داده و کش API (بدون وابستگی)
├── api.html                # صفحه راهنمای تعاملی API (روی /api)
├── install.sh              # نصبکنندهی تعاملی (systemd + nginx + SSL)
├── smoke-test.sh           # چک کامل استقرار (TLS, API, SSE, سرویسهای همسایه)
├── Dockerfile
├── docker-compose.yml
├── README.md
├── INSTALL.md              # راهنمای قدمبهقدم نصب
├── CHANGELOG.md            # تاریخچهی نسخهها
└── docs/
    ├── API.md              # مرجع کامل API
    ├── preview.png         # اسکرینشات تم تیره
    ├── preview-light.png   # اسکرینشات تم روشن
    ├── preview-watch.png   # اسکرینشات حالت چکلیست
    └── preview-mobile.png  # اسکرینشات موبایل
```

---

## مدیریت سرویس (نصب با اسکریپت)

```bash
systemctl status binance-screener     # وضعیت
systemctl restart binance-screener    # ری‌استارت
journalctl -u binance-screener -f     # لاگ زنده
curl -s localhost:8080/healthz        # هلث‌چک
```

---

## نسخه‌ها

آخرین نسخه: **2.7.0**.

```bash
git tag -l          # لیست نسخه‌ها
git checkout v2.6.0 # برگشت به یک نسخه
```

---

## هشدار

این ابزار فقط داده‌ی عمومی بازار را نمایش می‌دهد و **توصیه‌ی مالی یا معاملاتی نیست**. هیچ کلید API یا اطلاعات حساب لازم ندارد و هیچ سفارشی ارسال نمی‌کند.

## لایسنس

MIT — فایل [LICENSE](LICENSE) را ببینید.
