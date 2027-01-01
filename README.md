# 📊 نتایج استخراج: (آخرین بروزرسانی: 22:43 11-10-1405)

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
| 1 | `5.222.111.207` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.111.207&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 2 | `web.pushinero.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.pushinero.info&port=443&secret=ec742282124f04d318551341ead76457) |
| 3 | `62.60.223.135` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.135&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 4 | `5.222.51.192` | `56497` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.51.192&port=56497&secret=2db729f057f7c95491929d1a29b9134b) |
| 5 | `ir.closcloud.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ir.closcloud.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 6 | `91.107.180.53` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.107.180.53&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 7 | `62.60.223.190` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.190&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 8 | `87.248.144.91` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.91&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 9 | `85.133.200.198` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.198&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 10 | `79.137.196.223` | `10443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=10443&secret=ee63fccdeb9951e5f99d66d274148278b97777772e636c6f7564666c6172652e636f6d) |
| 11 | `clover.silkgalaxy.click` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=clover.silkgalaxy.click&port=443&secret=ee3c8522eb08f052da4a79f17354743409636c6f7665722e73696c6b67616c6178792e636c69636b) |
| 12 | `lanternloaf.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=lanternloaf.com&port=8443&secret=ee2f3bfee1270930aaed547a3c863db2d56865617468706174682e646f726e61766f6c742e636f6d) |
| 13 | `web.mtp-roto.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.mtp-roto.info&port=8443&secret=104462821249bd7ac519130220c8dd09) |
| 14 | `91.234.147.180` | `2021` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.234.147.180&port=2021&secret=ee00000000000000000000000000000000626973636f7474692e79656b74616e65742e636f6d) |
| 15 | `mghfgho.masi.ir.he6fhd.ru` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mghfgho.masi.ir.he6fhd.ru&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 16 | `85.133.199.130` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.130&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 17 | `87.248.144.82` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.82&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 18 | `pinelake.paperteapot.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pinelake.paperteapot.com&port=443&secret=ee8e1c710afb4e07e6d6baed0c8c2881a170696e656c616b652e7061706572746561706f742e636f6d) |
| 19 | `79.137.196.223` | `2443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=2443&secret=eeeed28dc05b23b7ccba27a3d352abf1467c7777772e636c6f7564666c6172652e636f6d) |
| 20 | `62.60.184.207` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.207&port=8880&secret=104462821249bd7ac519130220c25d09) |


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
