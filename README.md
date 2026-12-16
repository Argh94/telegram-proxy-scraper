# 📊 نتایج استخراج: (آخرین بروزرسانی: 19:58 25-09-1405)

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
| 1 | `nocloudnew.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nocloudnew.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 2 | `45.56.72.215` | `4366` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=45.56.72.215&port=4366&secret=dd344818749bd7ac519130220c25d09000) |
| 3 | `31.77.57.248` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=31.77.57.248&port=443&secret=ee68e32015794244550fdc96f22d6f8fd07777772e6d6963726f736f66742e636f6d) |
| 4 | `79.137.196.223` | `19443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=19443&secret=ee34faea79631cc8b7b884a3d513857e7b7777772e636c6f7564666c6172652e636f6d) |
| 5 | `194.60.228.93` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.60.228.93&port=8880&secret=79e344818749bd7ac519130220c25d09) |
| 6 | `5.222.105.208` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.105.208&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 7 | `85.133.200.234` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.234&port=443&secret=dd79e344818749bd7ac519130220c25d09) |
| 8 | `5.222.111.207` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.111.207&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 9 | `nocloudnew.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nocloudnew.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 10 | `rako.master.bookmarksman.ir` | `44300` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=rako.master.bookmarksman.ir&port=44300&secret=88e462779949db7ec888130660c40c77) |
| 11 | `85.133.200.149` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.149&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 12 | `194.60.228.240` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.60.228.240&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 13 | `87.248.149.90` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.90&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 14 | `pub.ultra-fast.cc` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pub.ultra-fast.cc&port=443&secret=eee7995b4c3c0973002082a77098bed4177075622e756c7472612d666173742e6363) |
| 15 | `62.60.184.100` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.100&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 16 | `87.248.149.90` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.90&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 17 | `aaa.pikov.online` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=aaa.pikov.online&port=443&secret=eef5e5f9cdd1221f3e3664ab39ee24a8186161612e70696b6f762e6f6e6c696e65) |
| 18 | `petalamber.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=petalamber.valencaroast.com&port=8443&secret=ee375ea1c51c7006b9c3276f31e9f792b2706574616c616d6265722e76616c656e6361726f6173742e636f6d) |
| 19 | `iphone.sincevidaokthen.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=iphone.sincevidaokthen.co.uk&port=443&secret=6fad7a2d1f258d09a776c9242ff16872) |
| 20 | `62.60.184.137` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.137&port=2096&secret=79e344818749bd7ac519130220c25d09) |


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
