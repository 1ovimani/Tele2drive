# Tele2Drive – বাংলা ইনস্টলেশন নির্দেশিকা

## Tele2Drive কী?
Tele2Drive একটি Android অ্যাপ, যা Telegram-এর private channel-কে ফাইল সংরক্ষণের backend হিসেবে ব্যবহার করে। এর মাধ্যমে ফাইল আপলোড/ডাউনলোড, ফোল্ডার ও ক্যাটাগরি অনুযায়ী সাজানো, শেয়ার লিংক তৈরি, মিডিয়া স্ট্রিমিং এবং Wi-Fi দিয়ে FTP transfer করা যায়।

## ইনস্টল করার নিয়ম
1. GitHub-এর [Releases পেজ](https://github.com/1ovimani/Tele2drive/releases) খুলুন।
2. আপনার ডিভাইসের সঙ্গে সামঞ্জস্যপূর্ণ APK ডাউনলোড করুন।
3. ডাউনলোড করা APK-তে চাপ দিন।
4. Android অনুমতি চাইলে ব্যবহৃত Browser বা File Manager-এর জন্য সাময়িকভাবে “Install unknown apps” অনুমতি দিন।
5. Install শেষ হলে অ্যাপ খুলে অ্যাপের ভেতরের Telegram/API সেটআপ নির্দেশনা অনুসরণ করুন।

## Telegram API ও Account সেটআপ

প্রথমবার ব্যবহারের সময় নিজের Telegram API ID, API Hash এবং Telegram Account দিয়ে সংযোগ করতে হবে। সম্পূর্ণ ধাপের জন্য [বাংলা Telegram API Setup Guide](TELEGRAM_API_SETUP_BN.md) অথবা [English Guide](TELEGRAM_API_SETUP_EN.md) দেখুন। API Hash, login code, 2FA password বা session file কাউকে দেবেন না।

## v1.3 APK সম্পর্কে
এই প্রকল্পের জন্য সরবরাহ করা ফাইলের নাম: `Tele2Drive-v1.3-32bit.apk`। ফাইলের নাম অনুযায়ী এটি 32-bit ARM build। সব Android ফোনে এটি চলবে—এমন নিশ্চয়তা নেই। আপনার ডিভাইসের architecture ও Android version-এর সঙ্গে মিলিয়ে নিন।

## প্রধান সুবিধা
- Telegram private channel-এ ফাইল সংরক্ষণ।
- Folder, search, Photos/Videos/Documents/Audio category।
- Upload, download, progress, cancel ও retry।
- Telegram share link তৈরি ও revoke (অ্যাপ সমর্থন করলে)।
- Video/audio streaming, playback speed, subtitle ও audio track control।
- Picture-in-Picture, screen lock ও resume playback।
- Wi-Fi network দিয়ে FTP transfer; FileZilla-এর মতো FTP client ব্যবহার।
- Encrypted local API credential storage—অ্যাপের বর্ণনা অনুযায়ী।

## গুরুত্বপূর্ণ নিরাপত্তা নির্দেশনা
- Telegram API ID, API hash, login code বা session file কাউকে দেবেন না এবং GitHub-এ প্রকাশ করবেন না।
- Share link যার কাছে থাকবে, সে লিংক করা ফাইল দেখতে পারতে পারে। প্রয়োজন শেষ হলে link revoke করুন।
- FTP কেবল বিশ্বস্ত Wi-Fi network-এ চালু করুন এবং কাজ শেষে বন্ধ করুন।
- ব্যক্তিগত বা কপিরাইটযুক্ত ফাইল আপলোডের আগে আপনার অধিকার ও অনুমতি নিশ্চিত করুন।
- Telegram-এর file-size limit, account eligibility ও নীতিমালা পরিবর্তিত হতে পারে। “Unlimited” কথাটি Telegram-এর শর্ত ও সীমাবদ্ধতার ঊর্ধ্বে নয়।

## সমস্যা জানানো
[GitHub Issues](https://github.com/1ovimani/Tele2drive/issues)-এ সমস্যা জানানোর সময় app version, Android version, device architecture এবং সমস্যা পুনরায় ঘটানোর ধাপ লিখুন। কোনো password, API hash, login code, session বা private share link দেবেন না।

Tele2Drive একটি স্বতন্ত্র third-party app; এটি Telegram-এর সঙ্গে অনুমোদিত বা আনুষ্ঠানিকভাবে সংশ্লিষ্ট—এমন দাবি করা হচ্ছে না।
