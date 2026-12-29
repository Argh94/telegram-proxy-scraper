# 📊 نتایج استخراج: (آخرین بروزرسانی: 08:44 08-10-1405)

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
| 1 | `85.133.196.125` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.125&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 2 | `heathmeadow.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=heathmeadow.dornavolt.com&port=8443&secret=eea4e91b0e8b6fd4dda0196cfbd4224f7d68656174686d6561646f772e646f726e61766f6c742e636f6d) |
| 3 | `194.120.230.26` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.120.230.26&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 5 | `vasle.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=vasle.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 6 | `vseti.cfd` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=vseti.cfd&port=443&secret=ee477ff2073ee3ff9f8e40b7719a21dfb076736574692e636664) |
| 7 | `167.233.188.82` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=167.233.188.82&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 8 | `beacon.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=beacon.heronglade.space&port=443&secret=eeb682303bbbaf9f694c76300ce2b0f0b9786170692e6f7a6f6e2e7275) |
| 9 | `62.60.184.200` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.200&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 10 | `62.83.173.241` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.83.173.241&port=443&secret=3f724d6d3981441a1cf77e8ae47c7f41) |
| 11 | `201.8.71.221` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=201.8.71.221&port=443&secret=dd045adfaa278192dc39f8782b9fa17dd5) |
| 12 | `0o03.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=0o03.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 13 | `85.133.199.21` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.21&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 14 | `trailbrook.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=trailbrook.valencaroast.com&port=8443&secret=ee930f828335e7d5b9230f423732a51482747261696c62726f6f6b2e76616c656e6361726f6173742e636f6d) |
| 15 | `62.60.223.125` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.125&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 18 | `62.60.184.65` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.65&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 19 | `catalog.tamarwood.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=catalog.tamarwood.com&port=8443&secret=ee57a44892b9e8b3f0b1d9b39fadc78ea9616c646572706174682e6272656e6b746563682e636f6d) |
| 20 | `62.60.184.23` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.23&port=8880&secret=104462821249bd7ac519130220c25d09) |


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
