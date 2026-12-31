# 📊 نتایج استخراج: (آخرین بروزرسانی: 22:43 10-10-1405)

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
| 1 | `cakes.cedarbakes.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cakes.cedarbakes.com&port=8443&secret=eebfa51c6df79b8b6e88757b06c07b94b86f616b2e74617276656e6c6f6769632e636f6d) |
| 2 | `delta.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=delta.heronglade.space&port=8443&secret=ee251f38427f89013b28f9114a754ee704706574726f766963682e7275) |
| 3 | `rudmoain.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=rudmoain.co.uk&port=443&secret=eef0eeb0bd9adc4fd4a93994ee3b2a216b63646e2e79656b74616e65742e636f6d) |
| 4 | `xenon.foriran.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=xenon.foriran.co.uk&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 5 | `catalog.tamarwood.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=catalog.tamarwood.com&port=8443&secret=ee57a44892b9e8b3f0b1d9b39fadc78ea9616c646572706174682e6272656e6b746563682e636f6d) |
| 6 | `37.202.226.179` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=37.202.226.179&port=2053&secret=eee047aca8ee01f8dfea1af6c567795b3f7777772e6265796f6e64746865626f72646572732e6972) |
| 7 | `66.187.6.244` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=66.187.6.244&port=8443&secret=eed6d155dc3f345d60f8dfd04fd23d003b646c2e676f6f676c652e636f6d) |
| 8 | `birchbrook.dornavolt.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=birchbrook.dornavolt.com&port=443&secret=eea4e91b0e8b6fd4dda0196cfbd4224f7d626972636862726f6f6b2e646f726e61766f6c742e636f6d) |
| 9 | `go.rebirthconnect.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=go.rebirthconnect.com&port=443&secret=ee2c4bbeca3fd78c78ba5cd10ffff74c86676f2e72656269727468636f6e6e6563742e636f6d) |
| 10 | `138.199.196.8` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=138.199.196.8&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 11 | `62.60.184.191` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.191&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 12 | `62.60.184.192` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.192&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 13 | `91.107.244.241` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.107.244.241&port=8443&secret=ee614e3066d9158e2be5c1bd9d8946c0b07777772e636c6f7564666c6172652e636f6d) |
| 14 | `62.60.184.141` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.141&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 15 | `62.60.184.144` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.144&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 16 | `116.203.34.169` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=116.203.34.169&port=443&secret=79e344818749bd7ac519130220c25d09) |
| 17 | `grove.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=grove.valencaroast.com&port=8443&secret=ee266a7867d90561f739e46dac9d0960ed67726f76652e76616c656e6361726f6173742e636f6d) |
| 18 | `zzzzzzzzzzzzzzzz.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=zzzzzzzzzzzzzzzz.top&port=443&secret=ee7a7a7a7a7a7a7a7a32dee75c442b80cb7a7a7a7a7a7a7a7a7a7a7a7a7a7a7a7a2e746f70) |
| 19 | `213.207.241.28` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=213.207.241.28&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 20 | `62.60.184.203` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.203&port=8880&secret=104462821249bd7ac519130220c25d09) |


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
