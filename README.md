# 📊 نتایج استخراج: (آخرین بروزرسانی: 20:34 27-09-1405)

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
| 1 | `194-63.aghaee.54-65-43-p.ir` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194-63.aghaee.54-65-43-p.ir&port=2020&secret=00000000000000000000000000000000) |
| 2 | `185.99.135.31` | `4430` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.99.135.31&port=4430&secret=ee6f5287d83bff30ca701993886bb4acd67777772e636c6f7564666c6172652e636f6d) |
| 3 | `dunequill.ashwren.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dunequill.ashwren.xyz&port=443&secret=eefd7fd1e8f728bad75c6c2cbf71854a52617669746f2e7275) |
| 4 | `karen.mrdatac.ir` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=karen.mrdatac.ir&port=443&secret=88e462779949db7ec888130660c40c77) |
| 5 | `mokatebe-275hs.ramezan-83.ir` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mokatebe-275hs.ramezan-83.ir&port=2020&secret=00000000000000000000000000000000) |
| 6 | `62.60.223.35` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.35&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 7 | `91.107.170.11` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.107.170.11&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 8 | `87.248.144.92` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.92&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 9 | `maplecherry.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=maplecherry.heronglade.space&port=8443&secret=ee0b9d1429d658f24858b7e21f0f7a6871706574726f766963682e7275) |
| 10 | `server3.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server3.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 12 | `azure.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=azure.valencaroast.com&port=8443&secret=ee18d6f7408c9eaba7ad56afaa88c4de0c617a7572652e76616c656e6361726f6173742e636f6d) |
| 13 | `cover.hono.mrdatac.ir` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cover.hono.mrdatac.ir&port=443&secret=1690010222018701fc030386e36c4bdd) |
| 14 | `anchorpolar.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=anchorpolar.brenktech.com&port=8443&secret=eeadd68ea1c8f82c30e2bedad311c4271c616e63686f72706f6c61722e6272656e6b746563682e636f6d) |
| 15 | `rr.ourtune.loc.cc` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=rr.ourtune.loc.cc&port=8880&secret=eeec40c91774a234b3b916c8f99e83ab9c7777772e636c6f7564666c6172652e636f6d) |
| 16 | `reef.sorrelbay.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=reef.sorrelbay.xyz&port=8443&secret=ee4e2d628a4bc2358ba87e38c8d56f4c77786170692e6f7a6f6e2e7275) |
| 17 | `0867.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=0867.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 18 | `5.222.77.229` | `6` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.77.229&port=6&secret=ddeeaaa0e0e0eaedde0eddcaaaaaaaaa) |
| 19 | `oasissapphire.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=oasissapphire.brenktech.com&port=8443&secret=ee801b67c6a7ac77c031e32ba25b8381006f6173697373617070686972652e6272656e6b746563682e636f6d) |
| 20 | `79.137.196.223` | `4443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=4443&secret=eeee4026e99e99216664b0cb156da676d7707777772e636c6f7564666c6172652e636f6d) |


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
