Last updated: 2026-12-02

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
| `سجل_أضف` | `_apl_db.session.add` | دالة |
| `شغل` | `app.run` | دالة |
| `شغل_خدمة` | `app.run` | دالة |
| `استمع` | `app.run` | دالة |
| `ابدأ` | `app.run` | دالة |
| `طلب_جيت` | `request.args.get` | دالة |
| `طلب_نموذج` | `request.form.get` | دالة |
| `طلب_ملف` | `request.files.get` | دالة |
| `طلب_رأس` | `request.headers.get` | دالة |
| `طلب_كوكي` | `request.cookies.get` | دالة |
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
| `خطأ_400` | `(lambda *a, **k: abort(400, *a, **k))` | دالة |
| `خطأ_401` | `(lambda *a, **k: abort(401, *a, **k))` | دالة |
| `خطأ_403` | `(lambda *a, **k: abort(403, *a, **k))` | دالة |
| `خطأ_404` | `(lambda *a, **k: abort(404, *a, **k))` | دالة |
| `خطأ_500` | `(lambda *a, **k: abort(500, *a, **k))` | دالة |
| `إحباط` | `abort` | دالة |
| `معالج_خطأ` | `app.errorhandler` | دالة |
| `معالج_استثناء` | `app.errorhandler` | دالة |
| `جلسة` | `session.get` | دالة |
| `ضع_جلسة` | `session.__setitem__` | دالة |
| `احذف_جلسة` | `session.pop` | دالة |
| `احفظ_ملف` | `file.save` | دالة |
| `ملف_آمن` | `secure_filename` | دالة |
| `اسم_آمن` | `secure_filename` | دالة |
| `ذاكرة_مؤقتة` | `app.after_request` | دالة |
| `قبل_طلب` | `app.before_request` | دالة |
| `بعد_طلب` | `app.after_request` | دالة |
| `وسطاء` | `app.before_request` | دالة |
| `ضبط` | `app.config.update` | دالة |
| `ضع_تكوين` | `app.config.__setitem__` | دالة |
| `جدول` | `_apl_flask_db.Model` | دالة |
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
| `طلب_فلاسك` | `request` | ثابت |
| `طلب_جلسة` | `session` | ثابت |
| `طلب_طريقة` | `request.method` | ثابت |
| `طلب_مسار` | `request.path` | ثابت |
| `طلب_عنوان` | `request.url` | ثابت |
| `طلب_أي_بي` | `request.remote_addr` | ثابت |
| `وضع_تصحيح` | `app.debug` | ثابت |
| `مفتاح_سري` | `app.secret_key` | ثابت |
| `قاعدة_فلاسك` | `db` | ثابت |
| `نموذج_قاعدة` | `_apl_flask_db.Model` | ثابت |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `flask_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

كود الربط والكلمات العربية هنا ملك APL ومترخّص PSF-2.0، زي APL وبايثون.

المكتبة بتستدعي وحدات من مكتبة Python القياسية، والحقوق هناك لمؤسسة Python وبرخصة PSF.
