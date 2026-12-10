# NexProxy Telegram contact ও proxy delivery — সেটআপ গাইড

**বর্তমান অবস্থা:** `NexProxyDeliveryBot` চালু আছে এবং প্রয়োজনীয় bot secrets Supabase Edge Function Secrets-এ server-side রাখা হয়েছে। Admin-এর Telegram chat verified; `telegram_required=true`। Database-এর order-insert trigger verified chat ID ও verification timestamp পরীক্ষা করে। 2026-12-10-এর test delivery সফল হয়েছে এবং test data মুছে ফেলা হয়েছে।

## গ্রাহক কীভাবে যুক্ত হবেন

1. NexProxy-তে sign in করে Account/Profile খুলুন।
2. **Create secure Telegram link** চাপুন। Link-টি ১০ মিনিটের জন্য একবার ব্যবহার করা যায়।
3. Telegram-এ link খুলে bot-এর private chat-এ **Start** চাপুন। এতে chat-টি NexProxy account-এর সঙ্গে যুক্ত হবে।
4. Account-এ `Verified` দেখালে, order verification ও proxy assignment-এর পরে connection details ওই private chat-এ পাঠানো হবে।

Order form-এর Telegram username ঐচ্ছিক support তথ্য। Bot message পাঠাতে username নয়, verified private chat ব্যবহার হয়।

## Bot ও secret-এর অবস্থা

Bot `NexProxyDeliveryBot` এবং এই দুই secret Supabase Dashboard → Project `mviohrcnkxodltwjqvyy` → **Edge Functions → Secrets**-এ আছে:

- `TELEGRAM_BOT_TOKEN` — server-side bot credential
- `TELEGRAM_BOT_USERNAME` — bot username, `@` ছাড়া

Secret value chat, screenshot, source file, GitHub, Cloudflare public variable, frontend JavaScript বা database-এ কপি করবেন না। Token বদলাতে হলে শুধু Supabase Edge Function Secrets-এ নতুন value দিন।

## Telegram order gate

Admin Account/Profile থেকে Telegram verification চালু করা হয়েছে। Live database-এ `telegram_required=true`; `orders_require_telegram_contact` trigger নতুন order insert-এর সময় verified chat ID ও verification timestamp বাধ্যতামূলক করে। Unverified customer-এর order database-এ সংরক্ষিত হবে না।

Order review page status দেখায়। Telegram status API ব্যর্থ হলে page বর্তমানে Confirm button unlock করতে পারে; তবে database trigger unverified order প্রত্যাখ্যান করে। UI-তে ওই অবস্থায় button locked রাখা ও পরিষ্কার error দেখানো এখনও উন্নতির বিষয়।

## Production test-এর ফল

2026-12-10-এ signed-in admin account দিয়ে normal order/review flow-তে একটি স্পষ্টভাবে চিহ্নিত test order তৈরি করা হয়। Paid payment screen-এ instructions unavailable দেখিয়েছে, কারণ production-এ কোনো payment method enabled নেই। তাই authenticated backend-এ শুধু `NO-FUNDS` test reference ব্যবহার হয়েছে; কোনো টাকা পাঠানো বা payment screenshot upload করা হয়নি।

Admin payment verification ও dummy inventory assignment সফল হয়েছে। `proxy_assigned` notification verified Telegram chat-এ গেছে; database delivery event `SENT` হয়েছে প্রথম চেষ্টায়। Email function-ও payment-submitted, payment-verified ও proxy-assigned event-এর জন্য `emailSent=true` ফিরিয়েছে। Dummy proxy ছিল nonfunctional `example.invalid` address।

Test order, assignment, fulfillment, Telegram/email event, test activity log এবং dummy inventory মুছে ফেলা হয়েছে। Cleanup-এর পরে মোট order count 3 ছিল এবং test rows শূন্য ছিল। আগের তিনটি order পরিবর্তন করা হয়নি। Telegram-এ পাঠানো test message নিজে থেকে মুছে যায়নি; সেটিকে ব্যবহারযোগ্য proxy হিসেবে ধরবেন না।

Paid customer checkout চালুর আগে বৈধ payment method configure ও enable করতে হবে। এখন বাস্তব payment গ্রহণের ব্যবস্থা চালু নেই।

## নিরাপত্তা ও retry

Link token database-এ hash করে রাখা হয়, ১০ মিনিটে মেয়াদ শেষ হয় এবং একবারই ব্যবহার করা যায়। Telegram webhook কেবল configured secret header মিলে গেলে গ্রহণ করে। Bot token, chat ID ও প্রকৃত proxy credential browser log-এ দেখানো হয় না। Telegram delivery event একই order ও assignment-এর duplicate send ঠেকায়; retry limit সর্বোচ্চ তিনবার।

## প্রযুক্তিগত ফাইল

- `supabase/migrations/20261105090000_add_telegram_contact_delivery.sql` — contact tables, one-time link completion ও mandatory-order trigger।
- `supabase/functions/telegram-contact/index.ts` — account status, link creation ও admin activation।
- `supabase/functions/telegram-webhook/index.ts` — private-chat link verification।
- `supabase/functions/dynamic-action/index.ts` — proxy assignment-এর পরে idempotent Telegram delivery।
- `public/account/index.html`, `public/assets/js/account.js`, `public/assets/css/account.css` — Account/Profile link controls।
- `public/order/review/index.html`, `public/assets/js/order-review.js` — order confirmation-এর আগে Telegram status।
