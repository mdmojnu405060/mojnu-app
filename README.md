# MOJNU MALAYSIA VISA CHECK — v1.9.1

## ফাইল
- `index.html` — অ্যাপের পুরো UI ও লজিক
- `config.json` — GitHub-এ আপলোড করার কনফিগ (এটাই অ্যাপ নামায়)
- `privacy-policy-malaysia-visa-services.html` — অনলাইন প্রাইভেসি পলিসি; config-এর `privacyPolicyUrl`-এর ফাইলনামের সাথে মিলিয়ে রাখা হয়েছে

## v1.9.1-এ যা ঠিক/যোগ হয়েছে
- লিংক দুইবার খোলার বাগ ঠিক (`navigateDirect`)
- Policy ও Help-এর লেখা বিজ্ঞাপন বন্ধ থাকার সাথে মিলিয়ে ঠিক; সাপোর্ট ইমেইল `mojnu405060@gmail.com`
- Exchange লিংক থেকে `utm_source=chatgpt.com` সরানো
- ইনলাইন `onclick` ঝুঁকি দূর (`addEventListener`)
- **ছবি ক্যাশ (IndexedDB):** ব্যানার, বাটন ব্যাকগ্রাউন্ড ও আইকন প্রথমবার নামলে ফোনে সেভ হয়; পরের বার নেট ছাড়াই সঙ্গে সঙ্গে দেখায়। লোড হওয়ার সময় শিমার দেখায়। সীমা ছাড়ালে পুরোনো ছবি নিজে মুছে যায়। ক্যাশ ব্যর্থ হলে সরাসরি URL থেকে দেখায়
- ছবি ছাঁটার কাজ এখন ক্যাশে সেভ করা ছবিতে একবারই হয়
- ব্যানার স্লাইডার: প্রথম ছবি ব্যর্থ হলে আর ফাঁকা থাকে না
- ভুয়া কাউন্টডাউন "বিজ্ঞাপন" সরানো; শুধু আসল native AdMob ব্রিজ
- Test Ad ID মুছে ফেলা; Google-এর Test ID বা ভুল ফরম্যাটের ID থাকলে অ্যাপ বিজ্ঞাপন দেখায় না
- **বিজ্ঞাপন কখন:** ফোল্ডার বাটন চাপলে বিজ্ঞাপন নেই, তালিকা সঙ্গে সঙ্গে খোলে। তালিকা থেকে অপশন বাছলে এবং সরাসরি লিংকের বাটনে চাপলে বিজ্ঞাপন, তারপর ওয়েবসাইট। `everyNthOpen: 1`, `minGapSeconds: 5`। WhatsApp/Facebook/ইমেইল সাপোর্ট লিংকে বিজ্ঞাপন হয় না
- **ব্যানার জায়গা:** বিজ্ঞাপন চালু থাকলে native ব্যানার WebView-এর নিচে আলাদা জায়গায় বসে এবং native `showBanner(adUnitId)` ডাকা হয়
- Accessibility (role, aria, কীবোর্ড, reduced-motion), CSP, notch/safe-area

## config.json-এর imageCache
`enabled`, `maxEntries` (40), `maxTotalMB` (20), `maxImageMB` (4), `maxAgeDays` (7), `fetchTimeoutMs` (25000)

## WebView wrapper যা ডাকতে/দিতে পারে
- `window.AndroidBridge.openUrl(url)` — লিংক বাইরের ব্রাউজারে খুলতে
- `window.handleBackPress()` — Back চাপলে ডাকুন; `true` মানে মডাল বন্ধ হয়েছে
- বিজ্ঞাপন চালু করলে native দিকে লাগবে: `AndroidAdMob.showInterstitial(url, adUnitId)`, `AndroidAdMob.showBanner(adUnitId)`, `AndroidAdMob.hideBanner()` (Android প্রজেক্টে এগুলো তৈরি করা আছে); বিজ্ঞাপন বন্ধ/ব্যর্থ হলে `window.onAdClosed()` বা `window.onAdFailed()` ডাকতে হবে
- WebView-এ `javaScriptEnabled` ও `domStorageEnabled` চালু থাকতে হবে (ক্যাশের জন্য)

## আপলোড করার আগে
`config.json` ও policy HTML GitHub-এ আগের জায়গায় বদলে দিন। Exchange লিংক (`democorp.digitalmta.com/exchange`) আপনার নিজের সাইট কিনা নিশ্চিত করুন।

## বিজ্ঞাপন: প্রথম ভার্সন থেকে SDK, config দিয়ে চালু
- Android অ্যাপে AdMob SDK ও চারটা ফাংশন (`showInterstitial`, `showBanner`, `hideBanner` + `onAdClosed/onAdFailed` কল) আগে থেকেই বসানো থাকবে; `config.json`-এ `ads.enabled: false` থাকবে
- Play Console-এ প্রথম দিন থেকেই "Contains ads" = Yes, Data safety-তে বিজ্ঞাপন/Advertising ID যোগ; policy HTML এই ZIP-এ ইতিমধ্যে বিজ্ঞাপনের কথা লিখে দেওয়া আছে
- প্রকাশের পর AdMob-এ অ্যাপ লিংক করে Ad Unit ID নিন, `config.json`-এ `websiteOpenAd` ও `bottomBanner`-এ ID বসিয়ে `ads.enabled`, `websiteOpenAd.enabled`, `bottomBanner.enabled` = `true` করে GitHub-এ আপলোড করুন

## AdMob ID (বসানো আছে)
- App ID: `ca-app-pub-6046953476235601~9236468289` (Android প্রজেক্টের `gradle.properties`-এ)
- Interstitial: `ca-app-pub-6046953476235601/7089651247` (`config.json` → `ads.websiteOpenAd.adUnitId`)
- Banner: `ca-app-pub-6046953476235601/7514650519` (`config.json` → `ads.bottomBanner.adUnitId`)
- বিজ্ঞাপন বন্ধ করতে: `config.json`-এ `ads.enabled` = `false`

## স্পন্সর স্লাইড ও পপআপ (v1.9.1)
- `banner.slides`: প্রতিটি স্লাইড আলাদা; `sponsor` থাকলে শুধু সেই স্লাইডে চাপলে বিস্তারিত ও যোগাযোগ (বিজ্ঞাপন ছাড়াই খোলে)
- `entryPopup`: প্রতিবার অ্যাপে ঢুকলে স্পন্সর ছবি পপআপ
- বিস্তারিত নিয়ম ও নমুনা: `SPONSOR_GUIDE.md`

## AdMob ID (সবগুলো)
- App Open: `ca-app-pub-6046953476235601/7836717160` (`config.json` → `ads.appOpenAd`) — অ্যাপ ব্যাকগ্রাউন্ড থেকে ফিরে এলে, ন্যূনতম ১২০ সেকেন্ড ব্যবধানে
- Native (অব্যবহৃত, ভবিষ্যতের জন্য সংরক্ষিত): `.../3120109938` ও `.../2574003382` — এই সংস্করণে অ্যাপে Native বিজ্ঞাপন দেখানোর কোড নেই
