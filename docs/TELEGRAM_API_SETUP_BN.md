# Tele2Drive – Telegram API ও Account Setup (বাংলা)

এই নির্দেশিকায় Tele2Drive-এ নিজের Telegram API ID, API Hash এবং Telegram Account দিয়ে সংযোগ করার ধাপ দেখানো হয়েছে।

- অ্যাপ: Tele2Drive v1.3
- GitHub: https://github.com/1ovimani/Tele2drive
- APK Releases: https://github.com/1ovimani/Tele2drive/releases
- Telegram-এর অফিসিয়াল API নির্দেশিকা: https://core.telegram.org/api/obtaining_api_id

> **গুরুত্বপূর্ণ:** Tele2Drive একটি স্বতন্ত্র third-party app, Telegram-এর official app নয়। নিজের API credentials ও Telegram account access একটি third-party app-এ দেওয়ার আগে সেটিকে বিশ্বাস করেন কি না নিশ্চিত হন। কোনো অবস্থাতেই API Hash, login code, 2-step verification password বা session file অন্য কাউকে পাঠাবেন না।

## অংশ A — API ID ও API Hash সংগ্রহ

### যা লাগবে
- সক্রিয় Telegram account ও সেই account-এ লগইন থাকা Telegram app
- ওয়েব ব্রাউজার
- ইন্টারনেট সংযোগ

### ধাপ ১: Telegram Developer Portal খুলুন
ব্রাউজারে নিজে টাইপ করে খুলুন: https://my.telegram.org

### ধাপ ২: Telegram account দিয়ে প্রবেশ করুন
1. Telegram account-এর ফোন নম্বর international format-এ লিখুন। বাংলাদেশের নম্বর হলে উদাহরণ: `+8801XXXXXXXXX` (নিজের আসল নম্বর ব্যবহার করবেন)।
2. Continue/Next চাপুন।
3. Telegram app-এ Telegram থেকে আসা login confirmation code দেখুন। কোডটি SMS-এ আসবেই এমন নয়; Telegram-এর ভেতরের service message-ও হতে পারে।
4. ওয়েবসাইটে কোড লিখে sign in করুন।
5. কোড বা password কাউকে দেবেন না।

### ধাপ ৩: API Development Tools খুলুন
Login হওয়ার পর **API development tools** নির্বাচন করুন।

### ধাপ ৪: নতুন Application তৈরি করুন
ফর্মে নিজের অ্যাপের জন্য পরিচিতিমূলক তথ্য দিন। উদাহরণ:

| Field | উদাহরণ |
|---|---|
| App title | Tele2Drive |
| Short name | Tele2DriveClient |
| URL | https://github.com/1ovimani/Tele2drive |
| Platform | Android |
| Description | Telegram-based cloud storage and file manager for Android |

ফর্মে যে field দেখানো হয় সেটি অনুযায়ী পূরণ করুন। Short name-এ সাধারণত অক্ষর ও সংখ্যা ব্যবহার করুন; গ্রহণ না করলে Telegram-এর দেখানো validation অনুসরণ করুন। এরপর **Create application** চাপুন।

### ধাপ ৫: Credentials সংরক্ষণ করুন
Telegram application details পেজে:
- **App api_id** — সংখ্যাসূচক Application ID
- **App api_hash** — গোপন Application Hash

দুটিই নিরাপদ password manager বা নিজের নিরাপদ offline জায়গায় রাখুন। API Hash GitHub, screenshot, public chat, Facebook post বা support issue-তে দেবেন না।

**মনে রাখুন:** Telegram-এর নিয়ম অনুযায়ী একটি ফোন নম্বরের সঙ্গে বর্তমানে একটি api_id যুক্ত থাকতে পারে। আগে Application তৈরি করে থাকলে নতুনটি বানানোর বদলে API Development Tools-এ আগের credentials দেখা যেতে পারে।

## অংশ B — Tele2Drive-এ নিজের API Credentials দিন

1. Tele2Drive খুলুন।
2. Setup/Login screen-এ API ID এবং API Hash চাওয়া হলে নিজের সদ্য পাওয়া মান দুটি লিখুন।
3. কোনো অতিরিক্ত space বা quotation mark যোগ করবেন না।
4. Continue/Save/Connect—অ্যাপে যে বোতাম দেখায় সেটি চাপুন।
5. অ্যাপ যদি credentials গ্রহণ না করে, error message হুবহু নোট করুন; API Hash কাউকে পাঠাবেন না।

> অ্যাপের সংস্করণভেদে screen ও button-এর নাম আলাদা হতে পারে। এই নির্দেশিকা কোনো অদেখা UI button-এর নাম নিশ্চিত করছে না।

## অংশ C — নিজের Telegram Account দিয়ে Login

1. API credentials সংরক্ষণের পর অ্যাপ যদি phone number চায়, নিজের Telegram account-এর নম্বর international format-এ দিন।
2. Telegram যে login code পাঠায়, সেটি অ্যাপের নির্ধারিত code field-এ নিজে লিখুন।
3. Telegram account-এ Two-Step Verification (2FA) চালু থাকলে অ্যাপ অতিরিক্ত password চাইতে পারে। কেবল নিজের ডিভাইসের Tele2Drive-এর আসল login screen-এ নিজে লিখুন।
4. Login সফল হলে অ্যাপের নির্দেশনা অনুসরণ করুন।

**কখনোই** login code, 2FA password বা session file অন্য কাউকে দেবেন না। কেউ support-এর নামে এগুলো চাইলে দেবেন না।

## অংশ D — Private Storage Channel

Tele2Drive যদি storage channel তৈরি বা নির্বাচন করতে বলে:
1. অ্যাপের নির্দেশনা অনুসরণ করুন।
2. Channel private রাখুন, যদি না আপনার স্পষ্টভাবে public sharing প্রয়োজন হয়।
3. অ্যাপ যদি channel admin permission চায়, permission screen ভালো করে পড়ুন এবং কেবল প্রয়োজনীয় অনুমতিই দিন।
4. Channel link বা file share link যাদের কাছে যায়, তারা সেই content দেখতে পারতে পারে—তাই sensitive file share করার আগে সতর্ক থাকুন।

Channel তৈরির সুনির্দিষ্ট button বা permission এই documentation থেকে নিশ্চিত করা যাচ্ছে না; অ্যাপের বর্তমান screen-ই অনুসরণ করুন।

## নিরাপত্তা ও গোপনীয়তা

- API Hash গোপন রাখুন। Telegram/third-party client documentation অনুযায়ী এটি secret; প্রকাশিত বা অপব্যবহৃত API ID অকার্যকর হতে পারে।
- Login code ও 2FA password কারও সঙ্গে share করবেন না।
- Session data হলো account access-এর সমতুল্য সংবেদনশীল তথ্য। GitHub-এ commit করবেন না, অন্যকে পাঠাবেন না।
- API credentials দেওয়ার আগে অ্যাপটি কোথায় সংরক্ষণ করে এবং কীভাবে সুরক্ষিত রাখে তা যাচাই করুন। README-তে encrypted storage বলা থাকলেও নিজের build-এর implementation যাচাই করা জরুরি।
- অচেনা বা অবিশ্বস্ত APK-তে নিজের মূল Telegram account ব্যবহার করবেন না।
- Telegram API ব্যবহার Telegram-এর Terms of Service মেনে করতে হবে। Spam, flooding বা platform abuse করলে account সীমাবদ্ধ বা ban হতে পারে।
- Private channel-এর share link-ও access দিতে পারে; প্রয়োজন শেষে revoke করুন।
- FTP কেবল বিশ্বস্ত Wi-Fi network-এ ব্যবহার করুন এবং কাজ শেষে বন্ধ করুন।

## সমস্যা সমাধান

| সমস্যা | কী পরীক্ষা করবেন |
|---|---|
| API_ID_INVALID | api_id সঠিকভাবে কপি হয়েছে কি না দেখুন |
| API_HASH_INVALID / credentials rejected | নিজের API Hash ঠিকভাবে কপি হয়েছে কি না যাচাই করুন |
| API_ID_PUBLISHED_FLOOD | API ID প্রকাশিত/অপব্যবহৃত হয়ে থাকতে পারে; Telegram-এর নির্দেশনা অনুসরণ করুন |
| PHONE_NUMBER_INVALID | country code-সহ international format ব্যবহার করুন |
| PHONE_CODE_INVALID | সর্বশেষ login code ব্যবহার করুন; পুরোনো code মেয়াদোত্তীর্ণ হতে পারে |
| SESSION_PASSWORD_NEEDED | account-এ 2-Step Verification password প্রয়োজন |
| PHONE_NUMBER_FLOOD / FLOOD | বারবার code চাওয়া বন্ধ করে Telegram-এর নির্ধারিত সময় অপেক্ষা করুন |
| Login আটকে যায় | Internet, device time, app version ও Telegram service status পরীক্ষা করুন |

Error report করার সময় error code, Tele2Drive version, Android version ও device architecture দিন। API Hash, login code, phone number, password, session file বা private channel link দেবেন না।

## অফিসিয়াল রেফারেন্স
- Telegram: https://core.telegram.org/api/obtaining_api_id
- Telegram API: https://core.telegram.org/api
- User Authorization: https://core.telegram.org/api/auth
- Telegram API Terms: https://core.telegram.org/api/terms

---
**Tele2Drive Developer:** Md. Shariful Islam  
**GitHub:** https://github.com/1ovimani
