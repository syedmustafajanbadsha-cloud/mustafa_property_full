# مصطفی پراپرٹی — مکمل Django ویب سائٹ

## اس ورژن میں
- صارف رجسٹریشن اور لاگ اِن
- ڈیلر پروفائل: تصویر، تعارف، دفتر، شہر، فون، WhatsApp
- ڈیلر کی اپنی پراپرٹی لسٹنگ اور ڈیش بورڈ
- پراپرٹی کی تفصیل، تصاویر، شہر/قسم/مقصد کے فلٹر
- ایڈمن منظوری: نئی لسٹنگ اور ڈیلر پروفائل پہلے Pending رہتے ہیں
- Django Admin
- موبائل فرینڈلی اردو انٹرفیس
- PostgreSQL-ready اور Fly.io Docker deployment فائلیں

## اپنے کمپیوٹر پر چلائیں (Windows)
1. Python 3.12 انسٹال کریں۔
2. ZIP extract کریں اور اس فولڈر میں CMD کھولیں۔
3. چلائیں:
   `py -m venv .venv`
   `.venv\Scripts\activate`
   `pip install -r requirements.txt`
   `python manage.py migrate`
   `python manage.py createsuperuser`
   `python manage.py runserver`
4. براؤزر میں `http://127.0.0.1:8000` کھولیں۔
5. ایڈمن: `http://127.0.0.1:8000/admin/`

## GitHub اور Fly.io
1. ZIP extract کریں، پورا فولڈر GitHub repository میں upload کریں۔
2. `fly.toml` میں `app` کے نام کو اپنے منفرد Fly app نام سے بدلیں۔
3. Fly.io پر PostgreSQL بنائیں/attach کریں اور `DATABASE_URL` secret configure کریں۔
4. کم از کم secrets:
   - `SECRET_KEY` = لمبی random secret key
   - `DEBUG` = `False`
   - `ALLOWED_HOSTS` = آپ کا Fly hostname، مثلاً `your-app.fly.dev`
   - `CSRF_TRUSTED_ORIGINS` = `https://your-app.fly.dev`
5. Deploy کے بعد `python manage.py createsuperuser` چلانے کے لیے Fly console استعمال کریں۔

## اہم: تصاویر کی مستقل اسٹوریج
Fly machines کی local filesystem مستقل محفوظ نہیں ہوتی۔ پروڈکشن میں user-uploaded تصاویر کے لیے S3-compatible object storage (مثلاً Tigris) configure کریں، یا مستقل mounted volume استعمال کریں۔ اس starter میں local media uploads شامل ہیں؛ production پر persistent storage لگائے بغیر user images کے ضائع ہونے کا خطرہ ہے۔

## حقیقت پسندانہ حد
یہ ایک مکمل قابلِ چلانے والا ابتدائی پورٹل ہے، مگر live کرنے سے پہلے اپنے اصل فون، ای میل، domain، hosting secrets، database اور image storage configure کرنا ضروری ہے۔ ادائیگی، شناختی تصدیق، نقشے اور SMS OTP اس ورژن میں شامل نہیں۔
