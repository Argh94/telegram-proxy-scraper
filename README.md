# 📊 نتایج استخراج: (آخرین بروزرسانی: 04:14 05-10-1405)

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
| 1 | `37.49.227.53` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=37.49.227.53&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 2 | `66.187.6.244` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=66.187.6.244&port=8443&secret=eed6d155dc3f345d60f8dfd04fd23d003b646c2e676f6f676c652e636f6d) |
| 3 | `11gh1fh169.ir.meli-n13.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=11gh1fh169.ir.meli-n13.info&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 4 | `tide.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tide.valencaroast.com&port=8443&secret=ee16c9da495be8fdc1a3b862cca8acd887746964652e76616c656e6361726f6173742e636f6d) |
| 5 | `top.fastprx.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=top.fastprx.top&port=443&secret=ee2eaa3efe26957df17447871a78aa19b0786170692e6f7a6f6e2e7275) |
| 6 | `www.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 7 | `dewmint.sorrelbay.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dewmint.sorrelbay.xyz&port=8443&secret=ee375ea1c51c7006b9c3276f31e9f792b2706574726f766963682e7275) |
| 8 | `62.60.184.120` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.120&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 9 | `media.kimt.click` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=media.kimt.click&port=443&secret=ee1b153cf06dbd43c6085c359a6702eb936d61782e6b696d742e636c69636b) |
| 10 | `proxy-daemi-s1.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxy-daemi-s1.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 11 | `dub.telehelp.one` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dub.telehelp.one&port=443&secret=eea0afbf89dbef1b3b07e4b86ac0ee01c66475622e74656c6568656c702e6f6e65) |
| 12 | `65.109.106.179` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=65.109.106.179&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 13 | `85.133.219.47` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.47&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 14 | `sefid.goooalir.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=sefid.goooalir.co.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 15 | `web.my-miner.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.my-miner.info&port=8443&secret=104462821249bd7ac519130220c8dd09) |
| 16 | `yyfdchiyf.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=yyfdchiyf.co.uk&port=443&secret=104462821249bd7ac519130220c25d09) |
| 17 | `37.49.227.53` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=37.49.227.53&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 18 | `termsnal.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=termsnal.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 19 | `62.60.223.25` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.25&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 20 | `cherrystone.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cherrystone.valencaroast.com&port=8443&secret=ee28ad95997c54e65abe7daf6b0fc9698863686572727973746f6e652e76616c656e6361726f6173742e636f6d) |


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
