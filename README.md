# 📊 نتایج استخراج: (آخرین بروزرسانی: 08:52 25-09-1405)

<p align="center">
  <img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT License" />
  <img src="https://img.shields.io/badge/python-3.9-blue" alt="Python 3.11" />
  <img src="https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat" alt="Contributions Welcome" />
  <img src="https://img.shields.io/badge/Proxy%20Scraper-Running-green" alt="Proxy Scraper" />
  <img src="https://github.com/Argh94/telegram-proxy-scraper/actions/workflows/main.yml/badge.svg" alt="Proxy Scraper Workflow" />
  <img src="https://img.shields.io/github/last-commit/Argh94/telegram-proxy-scraper" alt="GitHub Last Commit" />
  <img src="https://img.shields.io/github/issues/Argh94/telegram-proxy-scraper" alt="GitHub Issues" />
</p>

این پروژه یک اسکریپت پایتون برای جمع‌آوری خودکار پروکسی‌های MTProto تلگرام از منابع متنی و کانال‌های تلگرام است. پروکسی‌ها در فایل `proxy.txt` ذخیره می‌شوند و هر 3 ساعت به‌صورت خودکار به‌روزرسانی می‌شوند.

## ✨ درباره پروژه

این اسکریپت با استفاده از `requests` برای منابع متنی و کانال‌های تلگرام، پروکسی‌های MTProto را جمع‌آوری می‌کند. پروکسی‌های تکراری حذف شده و نتایج در فایل `proxy.txt` ذخیره می‌شوند. این فرآیند به‌صورت خودکار با **GitHub Actions** هر 3 ساعت اجرا می‌شود.

## 🚀 ویژگی‌ها
- 🌐 جمع‌آوری پروکسی از منابع متنی و کانال‌های تلگرام
- 🔄 به‌روزرسانی خودکار هر 3 ساعت
- 🗑 حذف پروکسی‌های تکراری
- 🔑 بدون نیاز به API تلگرام
- 📱 مناسب برای کاربران در جستجوی پروکسی‌های فعال MTProto

## 📋 پیش‌نیازها
- 🐍 پایتون 3.9
- 📦 کتابخانه‌های مورد نیاز: `requests`, `beautifulsoup4`, `pytz`, `jdatetime`
- نصب وابستگی‌ها با: `pip install -r requirements.txt`

## 🛠 نحوه استفاده
1. فایل `proxy.txt` را از [اینجا](proxy.txt) دانلود کنید.
2. لینک‌های پروکسی (با فرمت `tg://proxy?...` یا `https://t.me/proxy?...`) را در کلاینت تلگرام وارد کنید.
3. در جدول زیر، روی لینک‌های ستون **لینک پروکسی** کلیک کنید تا به تلگرام هدایت شوید یا لینک را کپی کنید.
4. برای به‌روزرسانی دستی، به تب **Actions** در مخزن بروید و روی **Run workflow** کلیک کنید.

## 🌍 منابع پروکسی
- **منابع متنی**:
  - [MahsaNetConfigTopic](https://raw.githubusercontent.com/MahsaNetConfigTopic/proxy/main/proxies.txt)
  - [MhdiTaheri](https://raw.githubusercontent.com/MhdiTaheri/ProxyCollector/main/proxy.txt)
  - [SoliSpirit/mtproto](https://raw.githubusercontent.com/SoliSpirit/mtproto/master/all_proxies.txt)
  - [hookzof/socks5_list](https://raw.githubusercontent.com/hookzof/socks5_list/master/tg/mtproto.json)
- **کانال‌های تلگرام**:
  - iporoto, HiProxy, iproxy, iRoProxy, proxyforopeta, IRN_Proxy, MProxy_ir, ProxyHagh, PyroProxy, ProxyMTProto, MTPro_XYZ, vpns, mtmvpn, asr_proxy, proxyskyy

## 📈 نمونه پروکسی‌ها
جدول زیر نمونه‌ای از 20 پروکسی فعال از فایل `proxy.txt` را نمایش می‌دهد. برای استفاده، روی لینک پروکسی کلیک کنید یا آن را کپی کنید:

| # | سرور (Server) | پورت (Port) | وضعیت | لینک پروکسی |
|---|---------------|-------------|-------|-------------|
| 1 | `113h1.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=113h1.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 2 | `87.248.144.222` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.222&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 3 | `62.60.184.60` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.60&port=2083&secret=79e344818749bd7ac519130220c25d09) |
| 4 | `linensierra.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=linensierra.heronglade.space&port=8443&secret=eea4e91b0e8b6fd4dda0196cfbd4224f7d706574726f766963682e7275) |
| 5 | `birch.ashwren.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=birch.ashwren.xyz&port=8443&secret=eea82a786ec952abcb4fe6929c6263cce36f7a6f6e2e7275) |
| 6 | `1.dohezari.info` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=1.dohezari.info&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 7 | `62.60.184.137` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.137&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 8 | `79.137.196.223` | `19443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=19443&secret=ee34faea79631cc8b7b884a3d513857e7b7777772e636c6f7564666c6172652e636f6d) |
| 9 | `exiscos.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=exiscos.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 10 | `194.120.230.120` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.120.230.120&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 11 | `iris.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=iris.heronglade.space&port=8443&secret=ee6fadbef58a18996e50991bf44461d55f706574726f766963682e7275) |
| 12 | `62.60.190.4` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.190.4&port=2020&secret=00000000000000000000000000000000) |
| 13 | `146.103.43.30` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=146.103.43.30&port=8443&secret=ee3bacb290147085c626fe034e1efcd49d7777772e676f6f676c652e636f6d) |
| 14 | `jhndoes.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=jhndoes.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 15 | `5.222.25.221` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.25.221&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 16 | `mt11.telehelp.one` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mt11.telehelp.one&port=443&secret=ee56942a3c0d461a249cb84099d3d73c716d7431312e74656c6568656c702e6f6e65) |
| 17 | `3.mci.abrdns.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=3.mci.abrdns.com&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 18 | `62.60.184.220` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.220&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 19 | `87.248.149.213` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.213&port=8880&secret=dd79e344818749bd7ac519130220c25d09) |
| 20 | `a2.callofdutyc.com` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=a2.callofdutyc.com&port=2083&secret=df9cb1eb497ea0e49d3b1af2cb774e6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.

## 🤝 مشارکت
از ایده‌ها و مشارکت شما استقبال می‌کنیم! برای بهبود پروژه:
1. یک **Issue** در مخزن باز کنید.
2. یا یک **Pull Request** با تغییرات پیشنهادی ارسال کنید.

## 📜 لایسنس
این پروژه تحت [لایسنس MIT](https://github.com/Argh94/telegram-proxy-scraper/blob/main/Files/LISENSE) منتشر شده است.

## 🔗 لینک‌های مفید
- 📄 [لیست پروکسی‌ها](proxy.txt)
- 🚀 [وضعیت GitHub Actions](https://github.com/Argh94/telegram-proxy-scraper/actions)
- ⭐ [ما را ستاره دهید!](https://github.com/Argh94/telegram-proxy-scraper)

## 📊 Stargazers در گذر زمان
<p align="center">
  <img src="https://starchart.cc/Argh94/telegram-proxy-scraper.svg?variant=adaptive" alt="Stargazers over time" />
</p>

---

🌟 **سپاس از استفاده از Telegram Proxy Scraper!** اگر سؤالی دارید، در بخش Issues مطرح کنید.
