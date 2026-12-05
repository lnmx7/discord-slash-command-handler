# Slash Command Handler — One File per Command

> Ready-made Discord.js code that loads slash commands from a commands folder (one file per command), registers them automatically and runs them with a per-user cooldown and error handling, plus an example command file.

[🌐 Live page / صفحة المشروع](https://ahmadds.qzz.io/w/discord-slash-command-handler)

**Language:** JavaScript  
`Discord` `discord.js` `Slash Commands` `Handler` `Cooldown` `Bot` `Code`

## 🚀 Setup
1. Create a `commands` folder in your bot project and put one file per command in it, shaped like the example at the end of the code
2. Copy the code into the project's `index.js`
3. Install discord.js with `npm install discord.js` and set the token in `DISCORD_TOKEN`
4. Start it with the {{Run command}}; the commands are registered automatically in every server the bot is in
5. To change a command's cooldown add `cooldown: 10` (seconds) inside its file; the default is 3 seconds

```bash
# Run command
node index.js
```

## 🚀 طريقة التشغيل
1. أنشئ مجلد `commands` في مشروع البوت وضع فيه ملف لكل أمر بنفس شكل المثال في آخر الكود
2. انسخ الكود وضعه في ملف `index.js` في المشروع
3. ثبّت discord.js عن طريق `npm install discord.js` وأضف التوكن في `DISCORD_TOKEN`
4. شغّل المشروع عن طريق {{أمر التشغيل}}، وستُسجَّل الأوامر تلقائياً في كل سيرفر فيه البوت
5. لتغيير الكولداون لأمر معين أضف `cooldown: 10` (بالثواني) داخل ملف الأمر، والافتراضي 3 ثواني

## 💻 Code

See [`index.js`](index.js).

## 📝 بالعربي

**كود هاندلر أوامر السلاش**

كود Discord.js جاهز لتحميل أوامر السلاش من مجلد commands (ملف لكل أمر) وتسجيلها تلقائياً وتنفيذها مع كولداون لكل مستخدم ومعالجة للأخطاء، مع مثال لملف أمر.

---
Made with ❤️ — more projects at https://ahmadds.qzz.io

📦 [All versions / كل الإصدارات](https://github.com/lnmx7/discord-slash-command-handler/releases)
