# 📊 نتایج استخراج: (آخرین بروزرسانی: 22:28 28-09-1405)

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
| 1 | `oasissapphire.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=oasissapphire.brenktech.com&port=8443&secret=ee801b67c6a7ac77c031e32ba25b8381006f6173697373617070686972652e6272656e6b746563682e636f6d) |
| 2 | `88.198.11.59` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=88.198.11.59&port=443&secret=6df09696ed9579bc8a3bb0699d28dc06) |
| 3 | `pro.trapxan.ir` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pro.trapxan.ir&port=2020&secret=eeae7069c07d0d41772d1c598c955b83d17777772e7370656564746573742e6e6574) |
| 4 | `191.44.90.214` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=191.44.90.214&port=443&secret=ee0a3c55c05f348a0fc2c17b373f9a9157786170692e6f7a6f6e2e7275) |
| 5 | `146.103.43.30` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=146.103.43.30&port=8443&secret=ee3bacb290147085c626fe034e1efcd49d7777772e676f6f676c652e636f6d) |
| 6 | `2.26.87.240` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=2.26.87.240&port=443&secret=eea04d93701c5912f1e58cf67161dd45f6706c617932676f2e636c6f7564) |
| 7 | `anchorpolar.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=anchorpolar.brenktech.com&port=8443&secret=eeadd68ea1c8f82c30e2bedad311c4271c616e63686f72706f6c61722e6272656e6b746563682e636f6d) |
| 8 | `rose.ashwren.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=rose.ashwren.xyz&port=8443&secret=eed5807cd8ecfdb9637c270be7d14be62c706574726f766963682e7275) |
| 9 | `bb42.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=bb42.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 10 | `server3.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server3.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 11 | `anchorpolar.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=anchorpolar.brenktech.com&port=8443&secret=eeadd68ea1c8f82c30e2bedad311c4271c616e63686f72706f6c61722e6272656e6b746563682e636f6d) |
| 12 | `nectarember.kelpmoor.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=nectarember.kelpmoor.xyz&port=8443&secret=eeb7e968928916916a7bed06e219ce81266f7a6f6e2e7275) |
| 13 | `91.234.147.202` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.234.147.202&port=443&secret=00000000000000000000000000000000) |
| 14 | `s7n.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=s7n.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 15 | `server2.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server2.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 16 | `web.eldoradou.living` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.eldoradou.living&port=443&secret=10400103324995b07c030386e886e7f1) |
| 17 | `67.159.52.118` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=67.159.52.118&port=443&secret=eea4fe5aa1555a2a037da9a96bb22f1e847777772e676f6f676c652e636f6d) |
| 18 | `meadowriver.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=meadowriver.heronglade.space&port=443&secret=eea4e91b0e8b6fd4dda0196cfbd4224f7d786170692e6f7a6f6e2e7275) |
| 19 | `62.60.184.65` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.65&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 20 | `api.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=api.esantion.info&port=443&secret=00000000000000000000000000000000) |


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
