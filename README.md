TON-REFERRAL

"فارسی" (#فارسی) | "English" (#english)

---

فارسی

معرفی

"TON-REFERRAL" یک ربات تلگرام مبتنی بر Python و کتابخانه "python-telegram-bot" است که امکانات معرفی دوستان، مدیریت موجودی TON، ثبت درخواست برداشت، فروش دستی محصولات تلگرامی مبتنی بر Stars و ابزارهای مدیریتی را در یک ربات جمع می‌کند.

این پروژه از SQLite برای نگهداری اطلاعات کاربران، سفارش‌ها، درخواست‌های برداشت، تنظیمات و کدهای هدیه استفاده می‌کند.

امکانات

- ثبت‌نام کاربران و ساخت حساب کاربری
- سیستم دعوت دوستان و ثبت پاداش رفرال
- نمایش موجودی و سوابق مرتبط با کاربران
- ثبت درخواست برداشت TON با بررسی قالب آدرس کیف پول
- بررسی و مدیریت دستی درخواست‌های برداشت توسط مدیران
- فروش محصولات مبتنی بر Telegram Stars با ثبت سفارش و دریافت رسید
- پشتیبانی و ارسال پیام بین کاربر و مدیر
- عضویت اجباری در کانال‌های مشخص
- کپچا برای مرحله ورود
- کدهای هدیه و مدیریت استفاده از آن‌ها
- لیدربرد و رتبه‌بندی کاربران
- پنل مدیریت، آمار، جست‌وجوی کاربران و تنظیم موجودی
- ارسال پیام همگانی و گزارش خطا

پیش‌نیازها

- Python 3.10 یا جدیدتر
- "python-telegram-bot" نسخه 22.7 یا جدیدتر
- دسترسی شبکه به Telegram Bot API

نصب وابستگی اصلی:

python -m pip install "python-telegram-bot>=22.7"

پیکربندی

اطلاعات حساس و تنظیمات محیطی را از طریق متغیرهای محیطی وارد کنید. توکن ربات یا اطلاعات پرداخت را داخل فایل کد قرار ندهید.

متغیر| کاربرد
"BOT_TOKEN"| توکن ربات تلگرام؛ ضروری
"ADMIN_IDS"| شناسه عددی مدیران، جداشده با کاما؛ ضروری
"PAYMENT_CARD_NUMBER"| شماره کارت برای پرداخت دستی
"PAYMENT_BANK_NAME"| نام بانک
"PAYMENT_ACCOUNT_NAME"| نام صاحب حساب
"FORCE_JOIN_CHANNELS_JSON"| آرایه JSON کانال‌های عضویت اجباری؛ هر مورد شامل "id" و "url"
"WITHDRAW_ANNOUNCE_CHANNEL"| کانال اختیاری برای اعلان درخواست‌های برداشت
"SUPPORT_USERNAME"| نام کاربری پشتیبانی، بدون "@"
"COLLECT_PHONE_FOR_STARS"| با مقدار "1" دریافت شماره برای سفارش Stars فعال می‌شود؛ پیش‌فرض خاموش است

نمونه تنظیم در Linux:

export BOT_TOKEN="YOUR_BOT_TOKEN"
export ADMIN_IDS="123456789,987654321"
export PAYMENT_CARD_NUMBER="YOUR_CARD_NUMBER"
export PAYMENT_BANK_NAME="YOUR_BANK"
export PAYMENT_ACCOUNT_NAME="ACCOUNT_OWNER"
python TON-REFERRAL.py

نمونه "FORCE_JOIN_CHANNELS_JSON":

export FORCE_JOIN_CHANNELS_JSON='[{"id":"@example_channel","url":"https://t.me/example_channel"}]'

اجرا

پس از نصب وابستگی و تنظیم متغیرهای محیطی:

python TON-REFERRAL.py

داده‌ها در فایل "ton_free_bot.db" و گزارش خطاها در "bot_errors.log" در پوشه اجرای اسکریپت نگهداری می‌شوند.

نکات مهم

- درخواست برداشت در این پروژه برای بررسی مدیر ثبت می‌شود؛ ثبت یا تأیید درخواست به‌تنهایی به معنی انتقال خودکار TON روی شبکه نیست.
- سفارش‌های Stars در جریان فعلی به‌صورت دستی مدیریت می‌شوند؛ وجود سفارش یا تأیید مدیریتی به‌تنهایی تضمین‌کننده تحویل خودکار Stars نیست.
- پیش از به‌روزرسانی نسخه فعال، از فایل SQLite نسخه پشتیبان تهیه کنید.
- دسترسی فایل دیتابیس، گزارش خطا و متغیرهای محیطی را در سرور محدود نگه دارید.
- برای استفاده واقعی، مسیرهای خرید، رسید، برداشت، دسترسی مدیران و بازیابی خطا را در یک محیط آزمایشی بررسی کنید.
- این مخزن به‌تنهایی تضمین‌کننده امنیت کامل یا صحت عملیات مالی نیست.

---

English

Overview

"TON-REFERRAL" is a Telegram bot built with Python and "python-telegram-bot". It combines a referral system, TON balance tracking, withdrawal requests, manual Telegram Stars order handling, and administration tools.

The project uses SQLite to store user records, orders, withdrawal requests, settings, and gift coupons.

Features

- User registration and account profiles
- Referral links and referral reward tracking
- User balance and account information
- TON withdrawal request submission with wallet-address format validation
- Manual withdrawal review by administrators
- Telegram Stars product ordering and receipt submission
- User support and administrator replies
- Mandatory channel membership checks
- Entry CAPTCHA
- Gift coupons and redemption tracking
- Referral leaderboard
- Admin dashboard, statistics, user search, and balance adjustments
- Broadcast messaging and error reporting

Requirements

- Python 3.10 or newer
- "python-telegram-bot" 22.7 or newer
- Network access to the Telegram Bot API

Install the main dependency:

python -m pip install "python-telegram-bot>=22.7"

Configuration

Provide secrets and configuration through environment variables. Do not hard-code the bot token or payment details in the source file.

Variable| Purpose
"BOT_TOKEN"| Telegram bot token; required
"ADMIN_IDS"| Comma-separated numeric Telegram administrator IDs; required
"PAYMENT_CARD_NUMBER"| Card number for manual payments
"PAYMENT_BANK_NAME"| Bank name
"PAYMENT_ACCOUNT_NAME"| Account holder name
"FORCE_JOIN_CHANNELS_JSON"| JSON array of required channels; each item contains "id" and "url"
"WITHDRAW_ANNOUNCE_CHANNEL"| Optional channel for withdrawal announcements
"SUPPORT_USERNAME"| Support username without "@"
"COLLECT_PHONE_FOR_STARS"| Set to "1" to enable phone collection for Stars orders; disabled by default

Example on Linux:

export BOT_TOKEN="YOUR_BOT_TOKEN"
export ADMIN_IDS="123456789,987654321"
export PAYMENT_CARD_NUMBER="YOUR_CARD_NUMBER"
export PAYMENT_BANK_NAME="YOUR_BANK"
export PAYMENT_ACCOUNT_NAME="ACCOUNT_OWNER"
python TON-REFERRAL.py

Example "FORCE_JOIN_CHANNELS_JSON":

export FORCE_JOIN_CHANNELS_JSON='[{"id":"@example_channel","url":"https://t.me/example_channel"}]'

Run

After installing the dependency and configuring the environment variables:

python TON-REFERRAL.py

The bot stores its data in "ton_free_bot.db" and its error log in "bot_errors.log", in the script directory.

Important Notes

- A withdrawal request is submitted for administrator review. Submitting or approving a request does not, by itself, transfer TON on-chain.
- Stars orders are handled manually in the current flow. Creating or administratively approving an order does not, by itself, guarantee automatic Stars delivery.
- Back up the SQLite database before updating a running deployment.
- Restrict server access to the database, error logs, and environment variables.
- Test purchase, receipt, withdrawal, administrator-access, and error-recovery flows in a non-production environment before real use.
- This repository does not, by itself, guarantee complete security or correctness of financial operations.
