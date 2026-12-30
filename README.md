# 📊 نتایج استخراج: (آخرین بروزرسانی: 00:28 10-10-1405)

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
| 1 | `fox.kelpmoor.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=fox.kelpmoor.xyz&port=8443&secret=ee4de8688eb87423566f7282cf0fa954526f7a6f6e2e7275) |
| 2 | `lite.telehelp.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=lite.telehelp.top&port=443&secret=ee833cf117afc64c6a6dde267a1d1f35346c6974652e74656c6568656c702e746f70) |
| 3 | `www.prxtg.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.prxtg.top&port=443&secret=ee4274afdce63c4c3a2b341bad09220a047777772e70727874672e746f70) |
| 4 | `83.243.86.228` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=83.243.86.228&port=7443&secret=79e344818749bd7ac519130220c25d09) |
| 5 | `85.133.199.17` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.17&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 6 | `spring.ashwren.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=spring.ashwren.xyz&port=8443&secret=eefd7fd1e8f728bad75c6c2cbf71854a526f7a6f6e2e7275) |
| 7 | `62.60.184.207` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.207&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 8 | `lookatbase.iaubpanel.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=lookatbase.iaubpanel.info&port=8443&secret=1603010200010001fc030386e24c3add) |
| 9 | `85.133.199.138` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.138&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 10 | `polarspruce.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=polarspruce.valencaroast.com&port=8443&secret=ee930f828335e7d5b9230f423732a51482706f6c61727370727563652e76616c656e6361726f6173742e636f6d) |
| 11 | `for.you.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=for.you.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 12 | `5.222.196.188` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.196.188&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 14 | `21.mmd1.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=21.mmd1.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 15 | `62.60.184.11` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.11&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 16 | `go.rebirthconnect.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=go.rebirthconnect.com&port=443&secret=ee2c4bbeca3fd78c78ba5cd10ffff74c86676f2e72656269727468636f6e6e6563742e636f6d) |
| 17 | `cruSt.lanternloaf.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cruSt.lanternloaf.com&port=8443&secret=ee4717fc62204565bed96635e6dedec6df6865617468706174682e646f726e61766f6c742e636f6d) |
| 18 | `116.203.46.55` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=116.203.46.55&port=443&secret=79e344818749bd7ac519130220c25d09) |
| 19 | `79.137.196.223` | `2443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=2443&secret=eeeed28dc05b23b7ccba27a3d352abf1467c7777772e636c6f7564666c6172652e636f6d) |
| 20 | `jackal.keremlino.lifestyle` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=jackal.keremlino.lifestyle&port=443&secret=00000000000000000000000000000000) |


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
