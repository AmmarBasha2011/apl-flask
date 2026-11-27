# مكتبة flask للغة APL

كلمات عربية إضافية للغة APL (flask).

## التثبيت

```
عمار مكتبة تحميل flask
```

أو من داخل مشروعك:

```apl
استورد flask
```

## الاستخدام

المكتبة مكتوبة بـ Python القياسي بس، مفيش أي حزمة خارجية.

## الكلمات اللي بتضيفها

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `تطبيق_فلاسك` | `Flask` | دالة |
| `فلاسك` | `Flask` | دالة |
| `خدمة_ويب` | `Flask` | دالة |
| `مسار_فلاسك` | `@app.route` | دالة |
| `متحكم` | `@app.route` | دالة |
| `سجل_أضف` | `current_app.db.session.add` | دالة |
| `شغل` | `app.run` | دالة |
| `شغل_خدمة` | `app.run` | دالة |
| `استمع` | `app.run` | دالة |
| `ابدأ` | `app.run` | دالة |
| `طلب_فلاسك` | `request` | دالة |
| `طلب_جيت` | `request.args` | دالة |
| `طلب_نموذج` | `request.form` | دالة |
| `طلب_ملف` | `request.files` | دالة |
| `طلب_رأس` | `request.headers` | دالة |
| `طلب_كوكي` | `request.cookies` | دالة |
| `طلب_جلسة` | `session` | دالة |
| `طلب_طريقة` | `request.method` | دالة |
| `طلب_مسار` | `request.path` | دالة |
| `طلب_عنوان` | `request.url` | دالة |
| `طلب_أي_بي` | `request.remote_addr` | دالة |
| `استجابة` | `make_response` | دالة |
| `استجابة_نص` | `make_response` | دالة |
| `استجابة_جسون` | `jsonify` | دالة |
| `جسونيا` | `jsonify` | دالة |
| `حول` | `redirect` | دالة |
| `إعادة_توجيه` | `redirect` | دالة |
| `رابط_دائم` | `url_for` | دالة |
| `بناء_رابط` | `url_for` | دالة |
| `عرض` | `render_template` | دالة |
| `قالب` | `render_template` | دالة |
| `عرض_قالب` | `render_template` | دالة |
| `خطأ` | `abort` | دالة |
| `خطأ_400` | `abort` | دالة |
| `خطأ_401` | `abort` | دالة |
| `خطأ_403` | `abort` | دالة |
| `خطأ_404` | `abort` | دالة |
| `خطأ_500` | `abort` | دالة |
| `إحباط` | `abort` | دالة |
| `معالج_خطأ` | `app.errorhandler` | دالة |
| `معالج_استثناء` | `app.errorhandler` | دالة |
| `جلسة` | `session` | دالة |
| `ضع_جلسة` | `session.__setitem__` | دالة |
| `احذف_جلسة` | `session.pop` | دالة |
| `احفظ_ملف` | `file.save` | دالة |
| `ملف_آمن` | `secure_filename` | دالة |
| `اسم_آمن` | `secure_filename` | دالة |
| `ذاكرة_مؤقتة` | `after_request` | دالة |
| `قبل_طلب` | `before_request` | دالة |
| `بعد_طلب` | `after_request` | دالة |
| `وسطاء` | `before_request` | دالة |
| `ضبط` | `app.config.update` | دالة |
| `ضع_تكوين` | `app.config.__setitem__` | دالة |
| `وضع_تصحيح` | `app.debug` | دالة |
| `مفتاح_سري` | `app.secret_key` | دالة |
| `قاعدة_فلاسك` | `db` | دالة |
| `جدول` | `_apl_flask_db.Model` | دالة |
| `نموذج_قاعدة` | `_apl_flask_db.Model` | دالة |
| `استعلام` | `_apl_db.session.query` | دالة |
| `نفذ_فلاسك` | `_apl_db.session.commit` | دالة |
| `أضف_فلاسك` | `_apl_db.session.add` | دالة |
| `احذف_سجل` | `_apl_db.session.delete` | دالة |
| `تراجع_فلاسك` | `_apl_db.session.rollback` | دالة |
| `هجرة` | `_apl_db.create_all` | دالة |
| `سجل_دخول` | `login_user` | دالة |
| `سجل_خروج` | `logout_user` | دالة |
| `المستخدم_الحالي` | `current_user` | دالة |
| `محمي` | `login_required` | دالة |
| `تأكد_دخول` | `login_required` | دالة |
| `تحقق_من` | `check_password_hash` | دالة |
| `شفر_كلمة` | `generate_password_hash` | دالة |
| `اختبار_عميل` | `app.test_client` | دالة |
| `عميل` | `app.test_client` | دالة |
| `api_مسار` | `api.add_resource` | دالة |
| `مورد` | `Resource` | دالة |
| `تحقق_من_بيانات` | `request.get_json` | دالة |
| `احصل_على_جسون` | `request.get_json` | دالة |
| `تأكد_نوع` | `request.is_json` | دالة |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `flask_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

كود الربط والكلمات العربية هنا ملك APL ومترخّص PSF-2.0، زي APL وبايثون.

المكتبة بتستدعي وحدات من مكتبة Python القياسية، والحقوق هناك لمؤسسة Python وبرخصة PSF.
