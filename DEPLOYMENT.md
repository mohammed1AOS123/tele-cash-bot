# 🚀 دليل النشر على الإنترنت

## الخيار الأول: نشر على Railway (الأفضل للمبتدئين)

### الخطوات:

1. **اذهب إلى** https://railway.app
2. **سجّل دخول** باستخدام حسابك في GitHub
3. **انقر على** "New Project"
4. **اختر** "Deploy from GitHub repo"
5. **اختر** `mohammed1AOS123/tele-cash-bot`
6. **انتظر** حتى ينتهي من البناء
7. **اذهب إلى** "Variables" وأضف:
   ```
   BOT_TOKEN = 8938143996:AAFd0HvLvAEP8gjf5ps6HpnQU2RzIM21Szo
   ADMIN_ID = 7079221193
   WEB_APP_URL = https://your-app-url.railway.app
   ```
8. **انقر** "Deploy"

✅ **تم! البوت يعمل 24/7**

---

## الخيار الثاني: نشر على Render

### الخطوات:

1. **اذهب إلى** https://render.com
2. **سجّل دخول** باستخدام GitHub
3. **اضغط** "New +"
4. **اختر** "Web Service"
5. **اختر** `mohammed1AOS123/tele-cash-bot`
6. **ملأ البيانات:**
   - Name: `tele-cash-bot`
   - Runtime: `Python 3`
   - Build Command: `pip install -r requirements.txt`
   - Start Command: `gunicorn app:app --bind 0.0.0.0:$PORT & python bot.py`

7. **أضف Environment Variables:**
   ```
   BOT_TOKEN = 8938143996:AAFd0HvLvAEP8gjf5ps6HpnQU2RzIM21Szo
   ADMIN_ID = 7079221193
   WEB_APP_URL = https://your-render-url.onrender.com
   ```

8. **اضغط** "Create Web Service"

✅ **تم! البوت جاهز**

---

## الخيار الثالث: نشر على Heroku

### الخطوات:

1. **ثبّت Heroku CLI** من https://devcenter.heroku.com/articles/heroku-cli

2. **افتح Terminal وشغّل:**
```bash
heroku login
```

3. **أنشئ تطبيق جديد:**
```bash
heroku create tele-cash-bot-yourname
```

4. **أضف المتغيرات:**
```bash
heroku config:set BOT_TOKEN=8938143996:AAFd0HvLvAEP8gjf5ps6HpnQU2RzIM21Szo
heroku config:set ADMIN_ID=7079221193
heroku config:set WEB_APP_URL=https://tele-cash-bot-yourname.herokuapp.com
```

5. **انشر:**
```bash
git push heroku main
```

✅ **تم!**

---

## ✅ اختبر البوت بعد النشر

1. افتح Telegram
2. ابحث عن بوتك
3. أرسل `/start`
4. يجب أن يرد البوت عليك بترحيب

---

## 🐛 إذا حصل خطأ

### Railway:
- اذهب إلى "Logs"
- اقرأ الخطأ

### Render:
- اذهب إلى "Logs"
- اقرأ الخطأ

### Heroku:
```bash
heroku logs --tail
```

---

## 📱 تفعيل Web App

بعد النشر، تحتاج تخبر Telegram عن رابط الويب:

1. افتح BotFather
2. اختر البوت الخاص بك
3. اضغط "Edit Bot"
4. اختر "Menu Button"
5. اختر "Web App"
6. أدخل الرابط: `https://your-domain.com`

---

## 🔄 تحديث البوت

إذا عدّلت الكود:

```bash
git add .
git commit -m "description of changes"
git push origin main
```

البوت سيُحدّث نفسه تلقائياً! ✅
