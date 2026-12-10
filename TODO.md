## Authentication gate for ordering

- [x] Homepage pricing-এর সব plan Choose/Start CTA এবং Custom pricing CTA এখন আগে active Supabase session যাচাই করে; signed-out user-কে Account Sign In form-এ পাঠায়।
- [x] Signed-out user সরাসরি `/order/`, `/order/review/` বা `/payment/` খুললেও Account Sign In page-এ redirect হয়।
- [x] Successful email/password, Google/GitHub OAuth এবং instantly-created signup session-এর পরে original order/payment URL-এ automatic return হয়; signup email confirmation callback-এও destination রাখা হয়।
- [x] সব front-facing menu থেকে Sign Up button সরিয়ে শুধু Sign In button রাখা হয়েছে। Account page-এর internal Create account tab এখনও available আছে।
- [x] Shared auth guard, account redirect logic, menu state এবং JavaScript syntax যাচাই করা হয়েছে।

## Country detection and admin order location

- [x] Order form now loads all 249 ISO country/territory options and auto-selects the IP-detected country; customers can change the selection.
- [x] Confirmed orders are saved through an authenticated Supabase RPC.
- [x] Coarse IP-derived country/region/city and rounded coordinates are stored separately, without storing a raw IP address.
- [x] Order and IP-location rows have RLS enabled; only the configured admin can read them. The approximate Google Map appears only in the admin customer-detail modal.
- [x] The order form discloses approximate IP-area collection; location is not precise GPS.

## IPinfo Lite country cross-check

- [x] সার্ভার `IPINFO_API_TOKEN` environment variable থাকলে IPinfo Lite থেকে দেশ-স্তরের যাচাই করে; token browser-এ পাঠানো বা source/GitHub-এ রাখা হয় না।
- [x] IPinfo Lite শুধু দেশ/মহাদেশ/ASN তথ্য দেয়; বিদ্যমান শহর, অঞ্চল ও আনুমানিক স্থানাঙ্কের provider অক্ষত থাকে।
- [x] `IPINFO_API_TOKEN` Cloudflare Worker secret হিসেবে যোগ এবং live country cross-check যাচাই করা হয়েছে; শহর/অঞ্চলের আগের fallback অক্ষত আছে।

## Cloudflare Workers hosting প্রস্তুতি

- [x] Existing Node backend-এর API logic পুনর্ব্যবহার করে Cloudflare Worker entrypoint, Node HTTP adapter ও `public/` static-assets binding যোগ করা হয়েছে; সাধারণ Node server mode-ও রাখা হয়েছে।
- [x] `/blog/<slug>` URL Cloudflare static asset-এর canonical path-এ rewrite হয়; local Wrangler runtime-এ homepage, blog, `/api/health`, `/api/geo`, unauthenticated admin denial ও 404 যাচাই হয়েছে।
- [x] Wrangler OAuth login সফল; authenticated account ID dashboard link-এর সঙ্গে মিলেছে।
- [x] User Workers Free plan নিশ্চিত করেছেন; account-level `mynexproxy.workers.dev` prefix register করে Worker `nexproxy`-কে `https://nexproxy.mynexproxy.workers.dev`-এ deploy করা হয়েছে। Custom domain, zone DNS record বা paid billing বদলানো হয়নি।
- [x] Live read-only GET-এ `/`, `/blog/`, `/blog/deployment-smoke-test/` ও `/api/health` 200 দিয়েছে; health-এ `ok=true` এবং Supabase `database=true`।

## Payment and fulfillment backend

- [x] `dynamic-action` Edge Function-এ active payment settings পাঠানো, account-নির্ভর order ownership যাচাইসহ payment proof upload/submission, এবং শুধু admin-এর জন্য ৬০-সেকেন্ডের private proof link যুক্ত হয়েছে।
- [x] JPG/PNG/WEBP, সর্বোচ্চ ৫ MB payment proof private `payment-proofs` Storage bucket-এ রাখা হয়; customer কেবল নিজের order-এর proof জমা দিতে পারে।
- [x] `proxy_inventory`, `proxy_assignments`, `proxy_fulfillments`, `payment_settings`, `admin_activity_log` ও `payment_proofs` schema, RLS এবং admin-only RPC তৈরি হয়েছে; admin email `mamunfb13@gmail.com` ছাড়া admin mutations অনুমোদিত নয়।
- [x] `verify_payment`, `create_proxy_assignment`, `extend_proxy_assignment`, `get_admin_fulfillment_status`, `get_admin_payment_settings`, `repair_proxy_fulfillment`, `replace_proxy_assignment` ও `update_payment_settings` চালু হয়েছে। Assignment-এর আগে payment verify থাকতে হবে এবং proxy inventory-তে AVAILABLE record থাকতে হবে।
- [x] Live payment-settings action HTTP 200 দিয়েছে। Production-এ কোনো payment method enabled নেই, তাই paid checkout-এ payment instructions unavailable দেখায়; কোনো wallet বা payment setting বদলানো হয়নি।
- [x] 2026-12-10-এ authenticated no-money test-এ payment submission, admin verification, dummy inventory assignment ও Telegram delivery যাচাই করা হয়েছে। বিস্তারিত End-to-end test status-এ আছে।

## Brevo transactional email

- [x] Transactional-only Brevo API key, verified sender `mamunfb13@gmail.com`, এবং `SEND_EMAIL_HOOK_SECRET` Supabase Edge Function Secrets-এ সংরক্ষিত; 2026-11-04 23:23 UTC-এ Auth Hook ও Edge Function secret নতুন করে rotate করে fingerprint মিলিয়ে যাচাই করা হয়েছে। কোনো value source code বা Git-এ নেই।
- [x] Brevo API-key IP blocking বন্ধ; SMTP IP blocking চালু রাখা হয়েছে। NexProxy শুধু server-side Brevo REST API ব্যবহার করে।
- [x] Supabase Send Email Auth Hook সক্রিয় এবং `send-auth-email` function deploy করা হয়েছে; নতুন signing key দুই জায়গায় সমান। Signup confirmation-এ welcome copy, password recovery, sign-in/OTP ও অন্যান্য Auth notice hook দিয়ে পাঠানো হয়।
- [x] Supabase dashboard নিশ্চিত করেছে: Send Email Hook সক্রিয় থাকলে built-in Auth templates ব্যবহার হয় না; তাই ওই templates আলাদা করে সম্পাদনা প্রয়োজন হয়নি।
- [x] অর্ডার receipt, payment submitted, payment verified এবং proxy assigned-এর fixed Bengali/English notification যুক্ত; recipient আসে confirmed Supabase account থেকে, caller থেকে নয়।
- [x] `transactional_email_events` private deduplication table যোগ; customer/admin authorization server-এ যাচাই হয়, email-এ proxy credential বা payment proof অন্তর্ভুক্ত হয় না।
- [x] Updated `dynamic-action` ও `send-auth-email` deploy; unauthenticated order-email request 401 দিয়েছে, এবং function endpoints active আছে।
- [x] Test inbox-এ Brevo delivery যাচাই হয়েছে। Supabase confirmation link-এর জন্য signup action `type=email`-এ map করার fix deploy করা হয়েছে; temporary test account-এর confirmation ও sign-in timestamp 2026-11-02 00:49:10 UTC-এ রেকর্ড হয়েছে।
- [x] 2026-12-10 E2E-তে `payment_submitted`, `payment_verified` ও `proxy_assigned` transactional email call-গুলো `emailSent=true` ফিরিয়েছে।
- [ ] এই তিনটি notice এবং `order_received`-এর প্রকৃত inbox delivery আলাদাভাবে নিশ্চিত করা বাকি।

## End-to-end test status

- [x] 2026-12-10-এ Starter test order-টি normal order/review flow দিয়ে তৈরি হয়েছিল। Paid UI-তে payment instructions unavailable থাকায় authenticated payment API-তে স্পষ্ট `NO-FUNDS` test reference ব্যবহার করা হয়েছে; কোনো টাকা বা screenshot পাঠানো হয়নি।
- [x] Admin `verify_payment`, একটিমাত্র dummy inventory assignment এবং `proxy_assigned` notification সফল হয়েছে। Telegram delivery event `SENT` হয়েছে প্রথম চেষ্টায়। Test proxy ছিল nonfunctional `example.invalid` address।
- [x] Test order, assignment, fulfillment, Telegram/email events, payment proof rows, test activity-log entries এবং dummy inventory cleanup করা হয়েছে। শেষে মোট order count 3; test rows 0। আগের তিনটি order পরিবর্তন করা হয়নি।
- [ ] Paid customer checkout চালুর আগে বৈধ payment method configure ও enable করতে হবে। কোনো বাস্তব payment পাঠানো হয়নি।

## Telegram verified contact ও proxy delivery

- [x] Telegram account link, status ও admin activation-এর `telegram-contact` Edge Function deploy হয়েছে; Telegram private-chat webhook `telegram-webhook`-ও deploy হয়েছে। দুটো function secret না থাকলে activation/delivery করে না।
- [x] `customer_contact_settings`, one-use hashed link tokens, verified contact mapping, idempotent delivery events এবং order insert-এর database-side verification trigger Supabase migration-এ প্রয়োগ হয়েছে। `telegram_required` default `false`।
- [x] Account/Profile-এ 10 মিনিটের secure Telegram link, status polling ও admin activation control যোগ হয়েছে; order review-তে verification status দেখায়। Proxy details শুধু linked private chat-এ পাঠানোর code `dynamic-action`-এ যোগ হয়েছে।
- [x] Telegram setup নির্দেশিকা তৈরি: `TELEGRAM_DELIVERY_SETUP_BN.md`।
- [x] 2026-11-07-এ `TELEGRAM_BOT_TOKEN` ও `TELEGRAM_BOT_USERNAME` Supabase Edge Function Secrets-এ server-side যোগ হয়েছে; bot username `NexProxyDeliveryBot`। Secret value কোনো source file, Git বা এই status note-এ রাখা হয়নি।
- [x] Admin Account/Profile-এ Telegram verified এবং `telegram_required=true`; live database-এ `orders_require_telegram_contact` trigger active, যা required flag, verified timestamp ও chat ID পরীক্ষা করে।
- [x] Admin-এর verified private chat-এ test proxy message সফলভাবে পাঠানো হয়েছে। Telegram event `SENT` হয়েছে; exact test order ও dummy inventory পরে মুছে ফেলা হয়েছে।
- [x] Telegram delivery-সহ `dynamic-action` deploy, GitHub `main` sync এবং Cloudflare Workers frontend publish হয়েছে। Live `/account/`, `/order/`, `/order/review/` ও account JS-এ Telegram UI marker HTTP 200 দিয়েছে; unauthenticated contact API HTTP 401 দিয়ে প্রত্যাখ্যান করেছে।
- [ ] Review page-এ Telegram status request ব্যর্থ হলে Confirm button এখনো UI-তে unlock হয়; database trigger insert আটকে দেয়। UI-তে fail-closed বার্তা দেখানোর উন্নতি বাকি।

## WhatsApp phone OTP (inactive alternative)

- [x] পুরনো Twilio Send SMS Hook scaffold deploy হয়েছে, কিন্তু Phone Auth/SMS Hook configuration এখনো disabled; frontend account UI থেকে WhatsApp OTP সরিয়ে দেওয়া হয়েছে।
- [ ] এই task-এ Telegram-ই মূল verified delivery channel। WhatsApp বিকল্প চালু করতে চাইলে পরে আলাদা করে Twilio sender/template, secrets এবং E2E configure করতে হবে।
