# 📊 نتایج استخراج: (آخرین بروزرسانی: 07:47 27-09-1405)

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
| 1 | `iq2.edu2iq.net` | `25565` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=iq2.edu2iq.net&port=25565&secret=a4d9c2e8b1f6037ea5c8d4b29f1e6a0c) |
| 2 | `193.23.212.114` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=193.23.212.114&port=443&secret=eefd7fd1e8f728bad75c6c2cbf71854a52786170692e6f7a6f6e2e7275) |
| 3 | `mist.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mist.brenktech.com&port=8443&secret=ee801b67c6a7ac77c031e32ba25b8381006d6973742e6272656e6b746563682e636f6d) |
| 4 | `apple.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=apple.brenktech.com&port=8443&secret=ee4221a81a2d7e2b542772a118adcd18e96170706c652e6272656e6b746563682e636f6d) |
| 5 | `85.133.219.35` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.35&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 6 | `server63.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server63.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 7 | `embercrystal.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=embercrystal.valencaroast.com&port=8443&secret=ee18d6f7408c9eaba7ad56afaa88c4de0c656d6265726372797374616c2e76616c656e6361726f6173742e636f6d) |
| 8 | `birch.ashwren.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=birch.ashwren.xyz&port=8443&secret=eea82a786ec952abcb4fe6929c6263cce36f7a6f6e2e7275) |
| 9 | `rubysage.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=rubysage.heronglade.space&port=8443&secret=eeea1640a7b0b4eadad9281c30f4b42ca8786170692e6f7a6f6e2e7275) |
| 10 | `62.60.184.70` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.70&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 11 | `156.9.34.65` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=156.9.34.65&port=443&secret=eecaab8aa7d969dbdb8a28fd187e52e26c312e66697870726963652e6f6e6c696e65) |
| 12 | `autumnpolar.kelpmoor.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=autumnpolar.kelpmoor.xyz&port=443&secret=ee19985ef4c0f2c3677c8296c771726d006f7a6f6e2e7275) |
| 13 | `87.248.144.213` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.213&port=8880&secret=dd79e344818749bd7ac519130220c25d09) |
| 14 | `5.222.77.229` | `6` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.77.229&port=6&secret=ddeeaaa0e0e0eaedde0eddcaaaaaaaaa) |
| 15 | `kazempollazm.cactostel.site` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=kazempollazm.cactostel.site&port=443&secret=ddc9f5894548801fde6a4088a10cb73525) |
| 16 | `107.161.86.86` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=107.161.86.86&port=443&secret=ee00000000000000000000000000000000636c6f7564666c6172652e636f6d) |
| 17 | `soheil.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=soheil.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 18 | `server2.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server2.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 19 | `rose.ashwren.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=rose.ashwren.xyz&port=8443&secret=eed5807cd8ecfdb9637c270be7d14be62c706574726f766963682e7275) |
| 20 | `kako3yd.cactostel.site` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=kako3yd.cactostel.site&port=443&secret=dd499ad120c0ea710d3792dbcde033fc61) |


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
