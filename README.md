# 📊 نتایج استخراج: (آخرین بروزرسانی: 16:52 09-10-1405)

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
| 1 | `api.my-miner.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=api.my-miner.info&port=8443&secret=104462821249bd7ac519130220c8dd09) |
| 2 | `lemon.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=lemon.heronglade.space&port=443&secret=ee0b9d1429d658f24858b7e21f0f7a6871786170692e6f7a6f6e2e7275) |
| 3 | `baysail.sorrelbay.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=baysail.sorrelbay.xyz&port=443&secret=eeb7e968928916916a7bed06e219ce8126706574726f766963682e7275) |
| 4 | `85.133.199.138` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.138&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 5 | `nectar.sorrelbay.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nectar.sorrelbay.xyz&port=8443&secret=eed5161be1ae90c584bb84ebd70115a9de62726f777365722e79616e6465782e7275) |
| 6 | `87.248.144.40` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.40&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 7 | `85.133.199.197` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.197&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 8 | `153.70.231.122` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=153.70.231.122&port=8443&secret=eed09fb30e9ba945e3eb272875413c8c94746974616e2e7061706572746561706f742e636f6d) |
| 9 | `87.248.144.94` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.94&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 10 | `185.19.40.130` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.19.40.130&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 11 | `5.75.200.199` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.75.200.199&port=8443&secret=eea2c8021b23509aa5acc0c4c0a836d6be646c2e676f6f676c652e636f6d) |
| 12 | `online.prxtg.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=online.prxtg.top&port=443&secret=eeb0e34b2c1bef72ac06b44351571b978e6f6e6c696e652e70727874672e746f70) |
| 13 | `i.mismari.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=i.mismari.com&port=443&secret=b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9) |
| 14 | `62.60.184.70` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.70&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 15 | `62.60.184.95` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.95&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 16 | `87.248.144.82` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.82&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 17 | `llh86.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=llh86.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 18 | `vseti.cfd` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=vseti.cfd&port=443&secret=ee477ff2073ee3ff9f8e40b7719a21dfb076736574692e636664) |
| 19 | `tassian.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tassian.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 20 | `catalog.tamarwood.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=catalog.tamarwood.com&port=8443&secret=ee57a44892b9e8b3f0b1d9b39fadc78ea9616c646572706174682e6272656e6b746563682e636f6d) |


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
