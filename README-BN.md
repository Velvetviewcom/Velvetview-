# VelvetView — GitHub Pages + Cloudflare R2/Workers/D1

এই প্যাকেজে `index.html` ও `admin.html` GitHub Pages-এ থাকবে। Worker API ভিডিও R2-তে রাখবে এবং D1-তে তথ্য রাখবে। পুরোনো IndexedDB ডেমো ভিডিও স্বয়ংক্রিয়ভাবে স্থানান্তর হবে না—আবার আপলোড করতে হবে।

## ১. Cloudflare-এ তৈরি করুন
1. Cloudflare account খুলে R2-তে `velvetview-media` নামে bucket তৈরি করুন। Bucket-টি public করবেন না।
2. D1-তে `velvetview-db` নামে database তৈরি করুন; পাওয়া database ID `wrangler.toml`-এর `database_id`-তে বসান।
3. Cloudflare Workers & Pages → Create Worker অথবা Wrangler CLI দিয়ে এই Worker deploy করুন।
4. Worker settings → Bindings-এ R2 binding `MEDIA` → `velvetview-media` এবং D1 binding `DB` → `velvetview-db` যোগ করুন (wrangler.toml দিয়েও হবে)।
5. Worker → Settings → Variables and Secrets-এ Secrets যোগ করুন: `ADMIN_PASSWORD` (নিজের শক্তিশালী পাসওয়ার্ড), `JWT_SECRET` (কমপক্ষে 32 অক্ষরের random secret)। এগুলো HTML/ GitHub-এ লিখবেন না।
6. D1 Console-এ `schema.sql` চালান।
7. Worker deploy করুন; URL হবে যেমন `https://velvetview-api.<account>.workers.dev`।

## ২. API URL বসান
`index.html` ও `admin.html`-এর প্রথম script-এ `API_BASE`-এর placeholder-টি আপনার Worker URL দিয়ে বদলান।

## ৩. GitHub-এ প্রকাশ
`index.html`, `admin.html` ও চাইলে `README-BN.md` repository root-এ দিন। Settings → Pages → Deploy from branch → `main` → `/ (root)`। Worker-এর `ALLOWED_ORIGIN` অবশ্যই আপনার Pages origin (`https://velvetviewcom.github.io`) হতে হবে।

## ৪. নিরাপত্তা ও সীমা
- Bucket public করবেন না; ভিডিও Worker দিয়ে পরিবেশন হবে।
- `ADMIN_PASSWORD` ও `JWT_SECRET` কেবল Worker Secrets-এ রাখবেন।
- আপলোড সীমা default 500 MB; `MAX_UPLOAD_MB` বদলানো যায়। বড় ভিডিওর জন্য Cloudflare Worker request body/platform সীমা বিবেচনা করে chunked multipart upload যোগ করতে হবে।
- বর্তমান `/media` endpoint basic full-object response দেয়; বড় ফাইলের জন্য production-এ HTTP Range support/streaming যাচাই ও উন্নত করা উচিত।
- Free quota ছাড়ালে খরচ হতে পারে।
- এই প্যাকেজ deploy বা Cloudflare account-এ কোনো পরিবর্তন নিজে থেকে করেনি।
