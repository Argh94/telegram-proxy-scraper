# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:23 17-09-1405)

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
| 1 | `94.249.148.25` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=94.249.148.25&port=7443&secret=79e344818749bd7ac519130220c25d09) |
| 2 | `85.133.200.231` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.231&port=443&secret=dd79e344818749bd7ac519130220c25d09) |
| 3 | `support.infinityhalo.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=support.infinityhalo.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 4 | `termsnal.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=termsnal.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 5 | `87.248.149.48` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.48&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 6 | `85.133.196.30` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.30&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 7 | `178.105.94.162` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=178.105.94.162&port=443&secret=ee549cd1053722b9e44e7241da6019531d69722e746f74616c6c796e6f74782e636f6d) |
| 8 | `hide.sincevidaokthen.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=hide.sincevidaokthen.co.uk&port=443&secret=15b83ef5e77d275f178d060abf6abeca) |
| 9 | `91.107.140.144` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.107.140.144&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 10 | `app.softplodabc.co.uk` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=app.softplodabc.co.uk&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 11 | `21.mmd1.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=21.mmd1.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 12 | `ethnicity.garbageology.unalienable.teleseryerepaly.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ethnicity.garbageology.unalienable.teleseryerepaly.com&port=443&secret=eedd3eb34cad64c5cf10dc277942e08750647a656e2e7275) |
| 13 | `malopo59.ashwren.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=malopo59.ashwren.xyz&port=443&secret=ee7f5e771494e85b136c03fd8ed176b77b62726f777365722e79616e6465782e7275) |
| 14 | `srv-kmgybb.sixlimp.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=srv-kmgybb.sixlimp.shop&port=443&secret=ee75c62721fd8bb33bcf33f6e43d165c50646c2e676f6f676c652e636f6d) |
| 15 | `87.248.149.217` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.217&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 16 | `178.105.94.162` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=178.105.94.162&port=443&secret=ee549cd1053722b9e44e7241da6019531d69722e746f74616c6c796e6f74782e636f6d) |
| 17 | `79.137.196.223` | `5443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=5443&secret=eeee1b84950935ebf99951bc30e394445c9b7777772e636c6f7564666c6172652e636f6d) |
| 18 | `85.133.200.243` | `1234` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.243&port=1234&secret=ee1603010200010001fc030386e24c3add63646e2e79656b74616e65742e636f6d) |
| 19 | `proxy.irmnets.com` | `4366` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxy.irmnets.com&port=4366&secret=dd79e344818749bd7ac519130220c25d09) |
| 20 | `135.126.43.249` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=135.126.43.249&port=443&secret=eeb9164a6d41fac22b4c88cc4c47e93000616e74656e6e612d6d7a742e6c697665) |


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
