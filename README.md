# TELESHOP — ishga tayyorlanadigan demo do‘kon

Ushbu papkada saytning to‘g‘ri nomlangan `index.html`, `style.css`, `script.js` fayllari, mahsulot katalogi va Vercel/Netlify buyurtma funksiyasi bor. Siz yuborgan asl fayllar o‘zgartirilmagan nusxada `source-originals/` ichida saqlangan.

## Saytda ishlaydigan qismlar
- 19 ta aniq model nomi bilan smartfon katalogi; qidiruv, brend, xotira, RAM, narx va saralash filtrlari.
- Har bir mahsulot uchun qurilmaning haqiqiy suratiga tashqi manba havolasi; mahsulot oynasida rasm manbasini ochish havolasi ham bor.
- Mahsulot tafsilotlari, rang tanlash, sevimlilar, savat va miqdorni o‘zgartirish.
- UZ/EN/RU tillari, yorug‘/qorong‘i rejim va PWA/offline katalog kesh.
- Buyurtma shakli. Server narxni brauzerdan emas, `data/products.json` faylidan qayta hisoblaydi.

## Muhim: demo ma’lumotlari
`data/products.json` ichidagi narxlar, reytinglar va `stock` (qoldiq) — namuna qiymatlar. Haqiqiy sotuvdan oldin ularni do‘koningiz narxlari va ombor qoldig‘iga almashtiring. Ba’zi ishlab chiqaruvchilar RAM yoki batareya sig‘imini rasmiy sahifalarida e’lon qilmaydi; katalogdagi ayrim qiymatlar bozor konfiguratsiyasiga oid ko‘rsatkich bo‘lib, sotuvdan oldin tekshirilishi kerak.

Rasmlar rasm manbalarining o‘z serverlaridan olinadi. Tashqi saytlar hotlinkni cheklashi yoki rasm manzilini o‘zgartirishi mumkin. Tijoriy foydalanishdan oldin rasm litsenziyasi va foydalanish shartlarini tekshiring; kerak bo‘lsa, ruxsat etilgan rasmlarni `images/` ichida mahalliy saqlab, JSONdagi `image` maydonini shu faylga yo‘naltiring. Yuklanmagan rasm uchun skript Wikipedia sahifasidan rasm izlaydi; topilmasa, aniq “rasm topilmadi” belgisi chiqadi.

## Lokal ishga tushirish
1. Node.js 18 yoki undan yangisini o‘rnating.
2. Terminalda `npm i -g vercel` buyrug‘ini bajaring.
3. `.env.example` faylidan nusxa olib `.env` nomlang va Telegram qiymatlarini kiriting.
4. `npm run dev` buyrug‘ini bajarib, `http://localhost:3000` ni oching.

## Telegram orqali buyurtma olish
1. Telegramda BotFather yordamida bot yarating.
2. Bot tokenini va buyurtma keladigan chat ID raqamini aniqlang.
3. `.env` faylga quyidagilarni yozing (haqiqiy qiymatlarni hech kimga yubormang):
   - `TELEGRAM_BOT_TOKEN=...`
   - `TELEGRAM_CHAT_ID=...`
4. Vercel yoki Netlify hosting sozlamalarida ham shu ikkita Environment Variable ni qo‘shing va qayta deploy qiling.

Token sozlanmaguncha `/api/order` buyurtmani qabul qilmaydi — sahifada sozlama xabari ko‘rsatiladi. Buyurtma Telegramga yuboriladi; alohida ma’lumotlar bazasi qo‘shilmagan.

## Deploy
- **Vercel:** GitHub repozitoriyasini ulang. `api/order.js` Vercel API yo‘li bo‘lib ishlaydi.
- **Netlify:** `netlify.toml` `netlify/functions/order.js` funksiyasini `/api/order` yo‘liga yo‘naltiradi.
- GitHub Pages faqat statik saytni ko‘rsatadi; server funksiyasi va Telegram buyurtma API ishlashi uchun Vercel yoki Netlify kabi serverless hosting kerak.

## Kirish/ro‘yxatdan o‘tish haqida
Hozirgi login/ro‘yxatdan o‘tish funksiyasi siz yuborgan koddagi kabi demo rejimda, ma’lumotlar shu brauzerning `localStorage` xotirasida saqlanadi. Haqiqiy mijoz akkauntlari uchun Supabase/Firebase kabi auth va database xizmatini ulash kerak. Bu loyiha hozircha bunday tashqi xizmatga ulanmagan.

## Mahsulot qo‘shish tugmasi
Pastdagi `+ Product` formasi mahsulotni faqat shu brauzerda saqlaydi. Uni hammaga chiqarish uchun eksport qilingan yozuvni `data/products.json` katalogiga qo‘shib, repozitoriyga qayta deploy qiling.
