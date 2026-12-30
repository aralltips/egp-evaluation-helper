# e-GP Evaluation Helper — নতুন আলাদা প্রজেক্ট

> **স্ট্যাটাস: সংস্করণ 0.8.14 — সরল ইন্টারফেস, ছোট তারিখ, আপডেট চেক। নকল পেজে 230/230 টেস্ট পাস; লাইভ e-GP পেজে এখনো পরীক্ষা হয়নি (আপনাকে নিজের Chrome-এ যাচাই করতে হবে)।**
>
> এটি আগের **TenderForm AutoFill** থেকে সম্পূর্ণ আলাদা প্রজেক্ট (আলাদা নাম, ফোল্ডার, storage)। আগের প্রজেক্ট স্পর্শ করা হয়নি।

## আপনি যা নিশ্চিত করেছেন
| পেজ | Extension যা করবে | কখনো নয় |
|---|---|---|
| View Question & Answer | Popup-এ আপনার বাছা Accept/Reject + Reason ঘরে বসানো (ডিফল্ট Accept + `ok`, বদলানো যায়) | Submit |
| TER1 | Popup-এ বাছা **একটি Criteria সারি**-তে Yes/No/NA বসানো | Save |
| TER2 | Popup-এ বাছা **একটি কলাম**-এ Yes/No/NA বসানো | Save; Evaluation Status/Reason কলাম ছোঁয়া |
| View Forms (প্রতি কোম্পানির ফর্ম) | Popup থেকে “পরবর্তী Pending Form খুলুন”; লুপে সব Pending ফর্ম ধরে ধরে মূল্যায়ন করে List-এ ফেরে |
| Tenderers List (Clarification) | Popup থেকে “পরবর্তী Evaluate Tenderer খুলুন” — ক্রম অনুযায়ী পরের bidder-এর পেজ খোলে (পেজ লোডে অটো খোলে না) | — |
| Member's Declaration | শুধু আপনার দেওয়া **Comments** বসানো | Password পড়া/ভরা, Submit |

নমুনা HTML (আপনি হাতে ভরে সেভ করা) থেকে গঠন নেওয়া: `docs/PAGE_STRUCTURE.md` — সেখানে কোনো ব্যক্তিগত তথ্য নেই।

## গুরুত্বপূর্ণ প্রযুক্তিগত তথ্য
- সাইট: `www.eprocure.gov.bd` — শুধু ৬টি নির্দিষ্ট পেজে (`ViewQueAnsLTM.jsp`, `TER1.jsp`, `TER2.jsp`, `EvalApp.jsp`, `EvalclarifyLTM.jsp`, `SeekEvalClariLTM.jsp`) content script চলে।
- select-এর option **value**-তে suffix থাকে (যেমন `Yes_12345_1`), তাই মান মেলানো হয় option-এর **লেবেল** দেখে।
- QA Reason-এ পেজের নিয়ম অনুযায়ী সর্বোচ্চ 1000 অক্ষর, খালি রাখা যাবে না।
- Storage: শেষ QA পছন্দ ও TER মান `chrome.storage.local`-এ থাকে; Declaration Comments সংরক্ষণ করা হয় না; Password কখনো পড়া হয় না।
- Permissions: শুধু `storage` + উপরের ৬ পেজের host permission। কোনো বাইরের সার্ভার কল নেই।

## Auto মোড (v0.3.2) — v0.8.14-এ popup থেকে সরানো হয়েছে
- **ডিফল্ট Auto ON** — ইনস্টলের পর থেকেই প্রতিটি পেজ লোড হওয়ার সময় একবার টেমপ্লেট অনুযায়ী মান বসে। Popup থেকে বন্ধ করলে (স্পষ্টভাবে) আর বসবে না।
- Q&A টেমপ্লেট: Accept/Reject + Reason (ডিফল্ট Accept/`ok`)। TER preset: আপনার হাতে-ভরা নমুনার mapping (`content/logic.js`-এ `TER1_PRESET`/`TER2_PRESET`) — README/Popup-এ তালিকা দেওয়া আছে। অচেনা Criteria/কলাম ছোঁয়া হয় না।
- Declaration Comments টেমপ্লেট: প্রস্তাবিত লেখা ("I have reviewed all the tender documents and agree with the evaluation report.") popup-এ আগে থেকে ভরা থাকে, সম্পাদনযোগ্য; storage-এ থাকে ও অটো বসে। খালি করলেই কিছু বসে না।
- **Save/Submit/Sign ও Password সবসময় ম্যানুয়াল** — Auto হলেও নয়।

### 🔁 সব কোম্পানি Auto লুপ (v0.5.0)
- Popup-এ **START** চাপুন → নিশ্চিতকরণ বক্সে **হ্যাঁ, শুরু করুন** (একবার) করলে লুপ চালু থাকবে; তারপর Tenderers List লোড হলেই পরের কোম্পানির ফর্ম-তালিকা অটো খুলবে।
- View Forms পেজে: প্রথম Pending ফর্ম খুলবে → Q&A পেজে টেমপ্লেট বসিয়ে যাচাই করে Submit → ফর্ম-তালিকায় ফিরে পরের Pending ফর্ম। সব ফর্ম Accepted হলে List-এ ফিরে পরের কোম্পানি। সব শেষে লুপ থামবে (`qaDone`)।
- TER1/TER2 পেজে লুপ চালু থাকলে preset যাচাই করে Save হবে; **অচেনা Criteria/কলাম থাকলে Save হবে না, লুপ থামবে**। TER ধাপে প্রতিবার ওই পেজে গিয়ে START করতে হবে।
- Declaration-এ শুধু Comments বসে লুপ থামে — **Password ও ফাইনাল Submit সবসময় ম্যানুয়াল**।
- ম্যানুয়াল “ঘরে বসান” বোতামগুলো আগের মতোই Submit/Save করে না — Submit/Save করে শুধু লুপ।
- ⚠️ সীমাবদ্ধতা: Q&A Submit-এর পরের পেজের নমুনা এখনো পাওয়া যায়নি। লুপ ধরে নেয় Submit-এর পর Tenderers List-এ ফিরবে; অন্য পেজ এলে নিরাপদে থেমে Popup-এ কারণ জানাবে। ওই পেজের নমুনা দিলে সঠিকভাবে চালিয়ে দেওয়া যাবে।

## Premium / Professional UI (v0.7.1)
- Popup-এ প্রিমিয়াম লোগোসহ header, PRO badge, navy/gold theme, switch-style Auto toggle ও পরিষ্কার card layout — লজিক ও সকল ID আগের মতোই।
- **আগের তথ্য অপরিবর্তিত থাকে:** storage key একই (Auto/Q&A টেমপ্লেট, Declaration টেমপ্লেট, TER preset built-in, লুপ অবস্থা/ক্রম)। একই ফোল্ডার থেকে Reload করলে Chrome storage ধরে রাখে।
- (v0.8.14-এ Export/Import popup থেকে সরানো হয়েছে; সেটিংস ব্যাকআপ এখন নেই।) Extension সম্পূর্ণ Remove করলে Chrome storage মুছে দেয়।

## ফাইল গঠন
```
manifest.json
popup.html / popup.css / popup.js
content/logic.js    — মূল লজিক (browser + Node টেস্ট দুই জায়গায় চলে)
content/content.js  — popup ↔ logic বার্তা আদানপ্রদান
icons/
INSTRUCTIONS_BN.md  — বাংলা ব্যবহার নির্দেশিকা
docs/PAGE_STRUCTURE.md, PROJECT_PLAN.md, STEP1_SCREENSHOT_CHECKLIST.md
tests/run-tests.js + tests/fixtures/*.html (নকল নামহীন পেজ)
```

## ইনস্টল (Load unpacked)
1. `chrome://extensions` → Developer mode ON
2. **Load unpacked** → এই ফোল্ডার (`manifest.json` যেখানে আছে) সিলেক্ট করুন
3. বিস্তারিত: `INSTRUCTIONS_BN.md`

## পরীক্ষা
- `tests/` ফোল্ডারে: `npm install` তারপর `npm test` (jsdom দিয়ে নকল পেজে 230টি assertion)।
- বাস্তব ফল ও সীমাবদ্ধতা: `tests/VALIDATION_NOTES.md`। **লাইভ পেজে login/submit করে পরীক্ষা করা হয়নি** — সেটা আপনি নিজে সাবধানে যাচাই করবেন (প্রথমে Save/Submit না করে শুধু “বসানো” ও preview মিলিয়ে দেখুন)।

## 🔑 লাইসেন্স (PC ID)
স্বাক্ষরিত (ECDSA P-256) কোডভিত্তিক লাইসেন্স: মাসিক ৩০ / ত্রৈমাসিক ৯০ / অর্ধবার্ষিক ১৮০ / বার্ষিক ৩৬৫ দিন। Popup-এ PC ID তৈরি/দেখানো/কপি, কোড সক্রিয়করণ, প্ল্যান-মেয়াদ-বাকিদিন প্রদর্শন; ভুল/মেয়াদোত্তীর্ণ কোডে Auto ও লুপ বন্ধ থাকে। কোড জেনারেটর (বিক্রেতা-শুধু) `license-generator/`-তে; private key প্রজেক্টের বাইরে (`/home/user/license-keys/`) রাখা — কোনো প্যাকেজেই নেই, শুধু public key এক্সটেনশনে embedded।

## ⬆ আপডেট (v0.8.14)
- Popup-এ **আপডেট** প্যানেল থেকে GitHub raw `update.json` চেক করে নতুন সংস্করণ দেখায়; থাকলে ZIP ডাউনলোড বোতাম আসে। ডাউনলোডের পর unzip করে একই ফোল্ডারে রেখে extensions পেজে Reload করলেই আপডেট শেষ (লাইসেন্স/সেটিংস থাকে)।
- বিক্রেতাকে `popup.js`-এ `UPDATE_MANIFEST_URL` (এখন https://github.com/aralltips/egp-evaluation-helper — বিক্রেতা চাইলে নিজের repo দিয়ে বদলাবে) `update.json` + release ZIP হোস্ট করতে হবে। ডাউনলোড URL শুধু `github.com`/`raw.githubusercontent.com` হলে গ্রহণ করা হয়।

## ZIP
- `egp-evaluation-helper-v0.8.14-source.zip` — পুরো প্রজেক্ট (docs/tests সহ)
- `egp-evaluation-helper-v0.8.14-customer.zip` — শুধু runtime + নির্দেশিকা (tests/docs/নমুনা তথ্য ছাড়া)

---
© ২০২৬ [Atiqur Rahman](https://www.facebook.com/bdtubetech1/) — সাপোর্ট / নতুন লাইসেন্স / আপডেটের জন্য নামের উপর ক্লিক করে পেজে মেসেজ করুন · [👤 প্রোফাইল](https://www.facebook.com/atiq2544)

## ⚖ ডিসক্লেইমার ও সম্মতি (v0.8.14)
- Popup-এর footer-এ "ডিসক্লেইমার ও ব্যবহারের শর্ত" লিংক এবং প্রজেক্টে `disclaimer.html` পেজ।
- লুপ START চাপলে একটি নিশ্চিতকরণ বক্স আসে (সব Submit/Save সার্ভারে যাওয়ার সতর্কতা + ডিসক্লেইমার মানার কথা); "হ্যাঁ, শুরু করুন" চাপলেই লুপ শুরু হয়।
- ডিসক্লেইমারের লেখা প্রকাশের আগে আইনজীবীর সাথে যাচাই করা ভালো।

## 📊 কোম্পানি গণনা (v0.8.14)

- **Analyze (সম্পন্ন যাচাই):** Tenderers তালিকা পেজে থেকে বাটনে চাপলে প্রতিটি কোম্পানির ফর্ম-পাতা পড়ে সম্পন্ন/বাকি ঠিক করা হয়। সব ফর্ম Accepted হলে "সম্পন্ন", কোনো Pending থাকলে "বাকি"। এটি শুধু পড়ে, কিছু Save বা Submit করে না। লুপ চালু থাকলে এটি চলবে না। কোম্পানির নাম দেখানো হয় না, শুধু সংখ্যা।

- Tenderers List পেজে popup-এর লুপ প্যানেলে দেখাবে: **মোট · সম্পন্ন · বাকি** এবং বাকি কোম্পানির নাম।
- লুপ কোম্পানি নাম ধরে এগোয়; যে কোম্পানির সব ফর্ম Accepted হয়ে তালিকায় ফেরে সেটি "সম্পন্ন" হয়।
- কোনো কোম্পানির Evaluate লিংক না থাকলে লুপ নাম সহ থামে — চুপচাপ বাদ যায় না।
- "প্রথম থেকে" শুরু বা "গণনা রিসেট" করলে সম্পন্ন তালিকা খালি হয়।
