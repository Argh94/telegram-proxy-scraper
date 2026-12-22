# 📊 نتایج استخراج: (آخرین بروزرسانی: 13:11 01-10-1405)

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
| 1 | `62.60.184.27` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.27&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 2 | `62.60.184.120` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.120&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 4 | `4475.masi.ir.he6fhd.ru` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=4475.masi.ir.he6fhd.ru&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 5 | `62.60.184.60` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.60&port=2083&secret=79e344818749bd7ac519130220c25d09) |
| 6 | `web.eldoradou.living` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.eldoradou.living&port=443&secret=10400103324995b07c030386e886e7f1) |
| 7 | `ad1.arixo.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ad1.arixo.shop&port=443&secret=eee09f46368021f91b92ad3dea14c7ac896164312e617269786f2e73686f70) |
| 8 | `85.133.196.10` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.10&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 9 | `85.133.196.35` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.35&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 10 | `lark.sorrelbay.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=lark.sorrelbay.xyz&port=443&secret=ee98647a841202bfaad8464ac5e6e03a686f7a6f6e2e7275) |
| 11 | `21.mmd1.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=21.mmd1.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 12 | `cover.hono.mrdatac.ir` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cover.hono.mrdatac.ir&port=443&secret=1690010222018701fc030386e36c4bdd) |
| 13 | `pinemeadow.paperteapot.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pinemeadow.paperteapot.com&port=443&secret=ee8e1c710afb4e07e6d6baed0c8c2881a170696e656d6561646f772e7061706572746561706f742e636f6d) |
| 14 | `embercrystal.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=embercrystal.valencaroast.com&port=8443&secret=ee375ea1c51c7006b9c3276f31e9f792b2656d6265726372797374616c2e76616c656e6361726f6173742e636f6d) |
| 15 | `169.58.220.25` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=169.58.220.25&port=443&secret=ee111111111111111111111111111111) |
| 16 | `87.248.144.141` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.141&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 17 | `anchorpolar.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=anchorpolar.brenktech.com&port=8443&secret=eeadd68ea1c8f82c30e2bedad311c4271c616e63686f72706f6c61722e6272656e6b746563682e636f6d) |
| 18 | `62.60.223.35` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.35&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 19 | `91.107.130.215` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.107.130.215&port=443&secret=eee3392db8a0fd2fe0b5ffac1bcfc15ca06662692d70616e656c2e636c6f636c6f75642e6376) |
| 20 | `176.117.107.224` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=176.117.107.224&port=8443&secret=ee71107f66105a24d5b5a4e6589d815aac7777772e636c6f7564666c6172652e636f6d) |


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
