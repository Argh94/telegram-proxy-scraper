# 📊 نتایج استخراج: (آخرین بروزرسانی: 03:31 30-09-1405)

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
| 1 | `soheil.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=soheil.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 2 | `yaghoub.leys.safari.ir.igakwvwa.info` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=yaghoub.leys.safari.ir.igakwvwa.info&port=7443&secret=79e344818749bd7ac519130220c25d09) |
| 3 | `reef.sorrelbay.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=reef.sorrelbay.xyz&port=8443&secret=ee4e2d628a4bc2358ba87e38c8d56f4c77786170692e6f7a6f6e2e7275) |
| 4 | `5.222.26.187` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.26.187&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 5 | `iq2.edu2iq.net` | `25565` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=iq2.edu2iq.net&port=25565&secret=a4d9c2e8b1f6037ea5c8d4b29f1e6a0c) |
| 6 | `85.133.199.193` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.193&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 7 | `anchorpolar.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=anchorpolar.brenktech.com&port=8443&secret=ee4221a81a2d7e2b542772a118adcd18e9616e63686f72706f6c61722e6272656e6b746563682e636f6d) |
| 8 | `91.234.147.63` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.234.147.63&port=443&secret=00000000000000000000000000000000) |
| 9 | `dpi.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dpi.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 10 | `2.26.87.240` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=2.26.87.240&port=443&secret=eea04d93701c5912f1e58cf67161dd45f6706c617932676f2e636c6f7564) |
| 11 | `w2b.silkgalaxy.click` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=w2b.silkgalaxy.click&port=8443&secret=ee1f27bae6233ccf450d22d8689510512d7732622e73696c6b67616c6178792e636c69636b) |
| 12 | `62.60.184.22` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.22&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 13 | `62.60.223.10` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.10&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 14 | `5.222.100.216` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.100.216&port=8880&secret=dddf67cd5dcd0fe874ab6e4f60fef5282f) |
| 15 | `web.eldoradou.living` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.eldoradou.living&port=443&secret=10400103324995b07c030386e886e7f1) |
| 16 | `onyxfalcon.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=onyxfalcon.brenktech.com&port=8443&secret=ee01cb705ac16af09f9f3589641fa056046f6e797866616c636f6e2e6272656e6b746563682e636f6d) |
| 17 | `b-telega.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=b-telega.shop&port=443&secret=ee9a3f90be73d8392fd072f9860a2699de622d74656c6567612e73686f70) |
| 18 | `support.infinityhalo.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=support.infinityhalo.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 19 | `nab.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nab.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 20 | `31.76.43.200` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=31.76.43.200&port=443&secret=ee91d3588c06eb5720dfec98b9b1cbef677368616e676861696175746f2e7275) |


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
