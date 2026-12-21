# 📊 نتایج استخراج: (آخرین بروزرسانی: 13:23 30-09-1405)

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
| 1 | `www.zone51.website` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.zone51.website&port=443&secret=ee3c3e7fd2980e2b3c5d8ffaf8bf4caffa7777772e7a6f6e6535312e77656273697465) |
| 2 | `62.60.184.11` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.11&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 3 | `51.158.213.119` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=51.158.213.119&port=443&secret=ee2a4905e52c0b5fa1b009ec835de0e9b6616d73322e746c67666173742e636f6d) |
| 4 | `79.137.196.223` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=2053&secret=eeee1701dff011da0ee1313d584fc565187777772e636c6f7564666c6172652e636f6d) |
| 5 | `nova.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nova.heronglade.space&port=443&secret=ee251f38427f89013b28f9114a754ee704786170692e6f7a6f6e2e7275) |
| 6 | `winterdawn.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=winterdawn.brenktech.com&port=8443&secret=ee6ae8adf60187af83ce29aca6176506a577696e7465726461776e2e6272656e6b746563682e636f6d) |
| 7 | `79.137.196.223` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=443&secret=eeee525b778775d1c3b1e2beb8af08e2017777772e636c6f7564666c6172652e636f6d) |
| 8 | `gingerpetal.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=gingerpetal.brenktech.com&port=8443&secret=ee01cb705ac16af09f9f3589641fa0560467696e676572706574616c2e6272656e6b746563682e636f6d) |
| 9 | `85.133.199.192` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.192&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 10 | `mosssky.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mosssky.dornavolt.com&port=8443&secret=ee4b0c7ce22fbf78a95e1beee3435aed6a6d6f7373736b792e646f726e61766f6c742e636f6d) |
| 11 | `212.108.98.9` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=212.108.98.9&port=443&secret=dd1603010200010001fc030386e24c3add) |
| 12 | `212.108.98.119` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=212.108.98.119&port=2020&secret=00000000000000000000000000000000) |
| 13 | `146.103.41.211` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=146.103.41.211&port=443&secret=ee89b909cdd8c084a1c43921dc9ee18986636c6f7564666c6172652e636f6d) |
| 14 | `85.133.196.10` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.10&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 15 | `85.133.219.36` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.36&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 16 | `62.60.184.60` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.60&port=2083&secret=79e344818749bd7ac519130220c25d09) |
| 17 | `193.23.212.114` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=193.23.212.114&port=443&secret=eefd7fd1e8f728bad75c6c2cbf71854a52786170692e6f7a6f6e2e7275) |
| 18 | `193.23.212.77` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=193.23.212.77&port=443&secret=dd616cf892574b078aab3f73e63b8b7df4) |
| 19 | `62.60.184.23` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.23&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 20 | `reef.sorrelbay.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=reef.sorrelbay.xyz&port=8443&secret=eecaf069ca63b45ad53e55bb6d55b45b56706574726f766963682e7275) |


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
