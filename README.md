# 📊 نتایج استخراج: (آخرین بروزرسانی: 21:59 01-10-1405)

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
| 1 | `95.179.255.101` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=95.179.255.101&port=443&secret=ee7a6047adf345e77b0fcb75c92485211a7777772e6d6f7a696c6c612e6f7267) |
| 2 | `iq2.edu2iq.net` | `25565` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=iq2.edu2iq.net&port=25565&secret=a4d9c2e8b1f6037ea5c8d4b29f1e6a0c) |
| 3 | `91.98.133.81` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.98.133.81&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 4 | `mist.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mist.brenktech.com&port=8443&secret=ee801b67c6a7ac77c031e32ba25b8381006d6973742e6272656e6b746563682e636f6d) |
| 5 | `178.105.221.129` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=178.105.221.129&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 6 | `lotusrose.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=lotusrose.dornavolt.com&port=8443&secret=eef068e3028ec88e7423fef36af345dd576c6f747573726f73652e646f726e61766f6c742e636f6d) |
| 7 | `amber.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=amber.dornavolt.com&port=8443&secret=ee3594e6131ded81a08d2db4656f796555616d6265722e646f726e61766f6c742e636f6d) |
| 8 | `85.133.219.44` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.44&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 9 | `62.60.223.70` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.70&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 10 | `azure.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=azure.valencaroast.com&port=8443&secret=ee375ea1c51c7006b9c3276f31e9f792b2617a7572652e76616c656e6361726f6173742e636f6d) |
| 11 | `236f1.mmd1.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=236f1.mmd1.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 12 | `sn.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=sn.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 13 | `max.donttouchmeon.com` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=max.donttouchmeon.com&port=2053&secret=ee73e27ec7015b3362e0912f9fdf25db4463646e2e646f6e74746f7563686d656f6e2e636f6d) |
| 14 | `nsmartdns.ariprivateservice.ir` | `20209` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nsmartdns.ariprivateservice.ir&port=20209&secret=d54545cd7edcc9ddafca7f3d8058711b) |
| 15 | `citrus.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=citrus.brenktech.com&port=8443&secret=eee3c6c602fd02398dae83e20af80c7bc16369747275732e6272656e6b746563682e636f6d) |
| 16 | `ir-www.webmastering.info` | `5500` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ir-www.webmastering.info&port=5500&secret=88e462779949db7ec888130660c40c77) |
| 17 | `62.60.184.200` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.200&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 18 | `vv44.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=vv44.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 19 | `topaz.kelpmoor.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=topaz.kelpmoor.xyz&port=8443&secret=eef5ee6a178ac47a38df0cf8dbb619d5f46f7a6f6e2e7275) |
| 20 | `deltapalm.kelpmoor.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=deltapalm.kelpmoor.xyz&port=8443&secret=ee1b23e2b8b77686e9178974a63cef7b786f7a6f6e2e7275) |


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
