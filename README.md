# 📊 نتایج استخراج: (آخرین بروزرسانی: 00:03 01-10-1405)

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
| 1 | `79.137.196.223` | `3443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=3443&secret=eeee33159ebd0ee0dcafef811a9bc7c2ab8d7777772e636c6f7564666c6172652e636f6d) |
| 2 | `185.99.135.31` | `4430` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.99.135.31&port=4430&secret=ee6f5287d83bff30ca701993886bb4acd67777772e636c6f7564666c6172652e636f6d) |
| 3 | `193.23.212.163` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=193.23.212.163&port=443&secret=eeea71e9682cc0567c88e93adf88a2ff686772616e6974652e64726966747175696c6c2e636c69636b) |
| 4 | `melli.sincevidaokthen.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=melli.sincevidaokthen.co.uk&port=8443&secret=838619267a919dacbdef5e65f34a1043) |
| 5 | `31.77.57.248` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=31.77.57.248&port=443&secret=ee68e32015794244550fdc96f22d6f8fd07777772e6d6963726f736f66742e636f6d) |
| 6 | `146.103.41.211` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=146.103.41.211&port=443&secret=ee89b909cdd8c084a1c43921dc9ee18986636c6f7564666c6172652e636f6d) |
| 7 | `62.60.184.230` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.230&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 8 | `65.109.147.39` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=65.109.147.39&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 9 | `62.60.184.200` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.200&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 10 | `lemon.sorrelbay.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=lemon.sorrelbay.xyz&port=443&secret=ee9c38052c4750fa1cf98a9391caf3eb24706574726f766963682e7275) |
| 11 | `62.60.184.120` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.120&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 12 | `terial.nofex-co.info` | `8770` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=terial.nofex-co.info&port=8770&secret=79e344818749bd7ac519130220c25d09) |
| 13 | `62.60.184.137` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.137&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 14 | `yyfdchiyf.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=yyfdchiyf.co.uk&port=443&secret=104462821249bd7ac519130220c25d09) |
| 15 | `3.144.37.1` | `7891` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=3.144.37.1&port=7891&secret=ddf8f3b96d9f797eb13cd9896becd8d28a) |
| 16 | `mmd.mci.abrdns.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mmd.mci.abrdns.com&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 17 | `62.60.184.27` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.27&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 18 | `5.222.100.216` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.100.216&port=8880&secret=dddf67cd5dcd0fe874ab6e4f60fef5282f) |
| 19 | `2.26.147.245` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=2.26.147.245&port=443&secret=ee1ea111de0ad024e24b9bf36998d1f1ee61646f2e67796172752e7275) |
| 20 | `87.248.144.215` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.215&port=8880&secret=dd1603010200010001fc030386e24c3add) |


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
