# Hview — নতুন সংস্করণ (রিপো: noushadjnu11/Hview, Public)

## ১. রিপোতে ফাইল আপলোড
zip-এর সব ফাইল ও ফোল্ডার (`.github`, `www`, `resources`, `signing-config.gradle`, `capacitor.config.json`, `package.json`, `README.md`) রিপোর মূল জায়গায় আপলোড করুন।
**keystore বা secrets ফাইল রিপোতে আপলোড করবেন না।**

## ২. GitHub Secrets যোগ করুন (একবার)
রিপো → **Settings → Secrets and variables → Actions → New repository secret**।
`Hview-github-secrets.txt` ফাইল থেকে চারটি যোগ করুন:
- `KS_B64`
- `KS_PASS`
- `KS_ALIAS`
- `KS_KEY_PASS`

যোগ করার পর secrets ফাইলটি মুছে ফেলুন।

## ৩. APK বানান
**Actions → Build Hview APK → Run workflow**। শেষ হলে **Hview-release-apk** থেকে `app-release.apk` নামান।

## ৪. ইনস্টল ও ডেটা
- এই APK-টি স্থায়ী সাইনিং কী দিয়ে বানানো। ভবিষ্যতে নতুন APK এলে আগের অ্যাপের উপরেই ইনস্টল হবে এবং ডেটা থাকবে।
- আগের debug APK-র উপর এটি সরাসরি ইনস্টল হবে না (সাইনিং আলাদা)। তাই প্রথমে আগের অ্যাপে **⤓ ব্যাকআপ** নিন, তারপর আগের অ্যাপ আনইনস্টল করে নতুনটি ইনস্টল করুন, এবং **⤒ ফেরত** দিন।

## ৫. ছোট আপডেট (APK ছাড়া)
`www/index.html` বদলে push করলে **Publish web update** চলে এবং `update/` তৈরি হয়। অ্যাপে ⟳ চাপলে বা অ্যাপ খুললে নতুন সংস্করণ নামে। ↺ দিয়ে মূল সংস্করণে ফেরা যায়।

## কখন নতুন APK লাগবে
অনুমতি, আইকন, অ্যাপের নাম, বা নেটিভ অংশ (যেমন ফাইল ম্যানেজার থেকে "Hview দিয়ে খুলুন") বদলালে।

## সতর্কতা
খোলা HTML পাতা অ্যাপের ডেটা পড়তে পারে। শুধু নিজের বা বিশ্বস্ত ফাইল খুলুন।
