# 📊 نتایج استخراج: (آخرین بروزرسانی: 22:47 06-10-1405)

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
| 1 | `17.new1.ramkal12.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=17.new1.ramkal12.uk&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 2 | `62.60.184.202` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.202&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 3 | `62.60.223.80` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.80&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 4 | `sunprism.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=sunprism.valencaroast.com&port=8443&secret=ee388a089dcaef06f7985e090437486c4f73756e707269736d2e76616c656e6361726f6173742e636f6d) |
| 5 | `13.61.46.191` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=13.61.46.191&port=443&secret=eeba80b186aff11142163952de1e7c8f6c706574726f766963682e7275) |
| 6 | `91.132.162.15` | `3256` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.132.162.15&port=3256&secret=1b0e31656f978c008270b53db3c92521) |
| 7 | `62.60.223.105` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.105&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 8 | `dub.telehelp.one` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dub.telehelp.one&port=443&secret=eea0afbf89dbef1b3b07e4b86ac0ee01c66475622e74656c6568656c702e6f6e65) |
| 9 | `lark.sorrelbay.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=lark.sorrelbay.xyz&port=443&secret=eecaf069ca63b45ad53e55bb6d55b45b566f7a6f6e2e7275) |
| 10 | `45.94.31.200` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=45.94.31.200&port=443&secret=104462821249bd7ac519130220c25d09) |
| 11 | `pr.6ml.ir` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pr.6ml.ir&port=443&secret=ddf0eeb0bd9adc4fd4a93994ee3b2a216b) |
| 12 | `api.com.mur-mur.cv` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=api.com.mur-mur.cv&port=443&secret=1603010200010001fc030386e24c3add) |
| 13 | `87.248.144.84` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.84&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 14 | `alderlake.brenktech.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=alderlake.brenktech.com&port=443&secret=ee698308788122cbabc4d9068e526f33cb616c6465726c616b652e6272656e6b746563682e636f6d) |
| 15 | `62.60.184.195` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.195&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 16 | `pishi.nanaz.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pishi.nanaz.co.uk&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 17 | `arash-kamangir.ir.igakwvwa.info` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=arash-kamangir.ir.igakwvwa.info&port=7443&secret=79e344818749bd7ac519130220c25d09) |
| 18 | `85.133.219.38` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.38&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 19 | `proxy.foriran.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxy.foriran.co.uk&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 20 | `17fh.masi.ir.he6fhd.ru` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=17fh.masi.ir.he6fhd.ru&port=8443&secret=dd104462821249bd7ac519130220c25d09) |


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
