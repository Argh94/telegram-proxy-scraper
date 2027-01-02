# 📊 نتایج استخراج: (آخرین بروزرسانی: 05:16 12-10-1405)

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
| 1 | `85.133.199.20` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.20&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 2 | `lake.heronglade.space` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=lake.heronglade.space&port=443&secret=eeaf7f6f53296502f28927ec2998b1e6936c616b652e6865726f6e676c6164652e7370616365) |
| 3 | `21.mmd1.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=21.mmd1.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 4 | `spring.ashwren.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=spring.ashwren.xyz&port=8443&secret=eefd7fd1e8f728bad75c6c2cbf71854a526f7a6f6e2e7275) |
| 5 | `185.19.40.94` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.19.40.94&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 6 | `87.248.144.91` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.91&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 7 | `62.60.184.65` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.65&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 8 | `gar01a632511kkkkk.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=gar01a632511kkkkk.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 9 | `79.137.196.223` | `6443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=6443&secret=eeee121e233e90f2720d1154f701937cc5b67777772e636c6f7564666c6172652e636f6d) |
| 10 | `vale.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=vale.dornavolt.com&port=8443&secret=eea4e91b0e8b6fd4dda0196cfbd4224f7d76616c652e646f726e61766f6c742e636f6d) |
| 11 | `62.60.184.175` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.175&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 12 | `crystalsun.ashwren.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=crystalsun.ashwren.xyz&port=443&secret=eed5807cd8ecfdb9637c270be7d14be62c6f7a6f6e2e7275) |
| 13 | `85.133.200.84` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.84&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 14 | `e3fand.fesgheli.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=e3fand.fesgheli.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 15 | `web.pushinero.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.pushinero.info&port=443&secret=ec742282124f04d318551341ead76457) |
| 16 | `85.133.200.214` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.214&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 17 | `cakes.cedarbakes.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cakes.cedarbakes.com&port=8443&secret=eeede129209dbbd21d51627906012582556f616b2e74617276656e6c6f6769632e636f6d) |
| 18 | `85.133.219.112` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.112&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 19 | `116.203.34.169` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=116.203.34.169&port=443&secret=79e344818749bd7ac519130220c25d09) |
| 20 | `Sorena.ir.igakwvwa.info.` | `88` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=Sorena.ir.igakwvwa.info.&port=88&secret=ee0000f00f0f775555fffffff5006e2e69626973636f7474692e79656b74616e65742e636f6d) |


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
