# Discord Logging Bot

بوت ديسكورد لإنشاء رومات اللوقات تلقائياً وتسجيل أحداث السيرفر (حظر/طرد/رتب/رسائل/صوت... إلخ).

## النشر على Railway

1. ارفع هذا المجلد كمشروع جديد على Railway (New Project -> Deploy from GitHub repo، أو ارفعه كـ repo جديد على GitHub ثم اربطه).
2. من تبويب Variables في Railway، أضف متغير البيئة:
   - `DISCORD_BOT_TOKEN` = توكن البوت من Discord Developer Portal.
3. Railway يكتشف تلقائياً أنه مشروع Node.js وينفذ:
   - Build: `npm install && npm run build`
   - Start: `npm run start`
   (إذا ما اكتشفها تلقائياً، حددها يدوياً بنفس القيم أعلاه في إعدادات الخدمة).
4. تأكد إن الصلاحيات التالية مفعّلة في Discord Developer Portal (تبويب Bot -> Privileged Gateway Intents):
   - SERVER MEMBERS INTENT
   - MESSAGE CONTENT INTENT
5. بعد نجاح التشغيل، ادعُ البوت لسيرفرك بصلاحيات: Manage Channels, View Audit Log, Ban Members, Kick Members,
   Manage Roles, Manage Messages, Moderate Members, View Channels, Send Messages, Embed Links, Read Message History.
6. استخدم الأمر `!sendlogs <categoryID>` لإنشاء رومات اللوقات تحت التصنيف المطلوب.

## أوامر محلية

- `npm install`
- `npm run build`
- `npm run start`
