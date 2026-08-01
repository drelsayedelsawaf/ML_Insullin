<div dir="rtl">

# خطة مشروع توقع مقاومة الإنسولين

## الهدف

بناء واجهة ويب حديثة باللغة الإنجليزية بديلة لواجهة Gradio، مع Backend باستخدام FastAPI لتشغيل نموذج:

`models/research_grade_type2_logistic_regression_model.pkl`

## الهيكل

- `backend/`: خدمة FastAPI التي تحمل النموذج وتوفر API للتوقع.
- `frontend/`: تطبيق Next.js بواجهة باللغة الإنجليزية.
- `models/`: ملف النموذج المدرب المستخدم في التوقع.
- `vercel.json`: إعدادات نشر الـ Frontend والـ Backend داخل مشروع Vercel واحد بدون Docker.

## مسار الاستخدام

1. المستخدم يدخل بيانات المريض والمؤشرات الحيوية من الواجهة.
2. Next.js يرسل البيانات إلى `/api/predict` على نفس الدومين.
3. FastAPI يحسب `cholesterol_ratio = LDL / HDL`.
4. يتم تجهيز صف البيانات بنفس ترتيب أعمدة التدريب.
5. النموذج يرجع احتمال مقاومة الإنسولين.
6. الواجهة تعرض التصنيف، الاحتمال، الثقة، ونسبة الكوليسترول.

## حقول النموذج

- العمر
- النوع
- مؤشر كتلة الجسم
- الجلوكوز الصائم
- HbA1c
- الإنسولين
- الدهون الثلاثية
- HDL
- LDL
- ضغط الدم
- النشاط البدني

## خطة النشر على Vercel كمشروع واحد

1. رفع المشروع إلى GitHub.
2. ربط المستودع مع Vercel كمشروع واحد فقط.
3. Vercel سيستخدم `vercel.json` لتوجيه `/api/*` إلى FastAPI وباقي المسارات إلى Next.js.
4. لا يوجد Docker في المشروع.

## أوامر التشغيل المحلي

Backend:

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

Frontend:

```bash
cd frontend
npm install
npm run dev
```

عند تشغيل الواجهة محليا مع Backend منفصل يمكن إنشاء ملف `frontend/.env.local` بالقيمة:

```bash
NEXT_PUBLIC_API_URL=http://127.0.0.1:8000
```

## ملاحظات

هذا النموذج مساعد بحثي ولا يغني عن التقييم الطبي المتخصص أو القرار السريري.

</div>
