# راه‌اندازی روی GitHub Pages

1. در GitHub یک Repository بسازید (مثلاً alzahra) و همه فایل‌های این پوشه را آپلود کنید.
2. Settings > Pages > Source: Deploy from a branch > main و پوشه root.
3. آدرس سایت می‌شود https://USERNAME.github.io/REPO/
4. در فایل‌های index.html، robots.txt و sitemap.xml عبارت `https://USERNAME.github.io/REPO` را با آدرس واقعی عوض کنید.
   (روی لینوکس/مک: sed -i 's#https://USERNAME.github.io/REPO#https://آدرس-شما#g' index.html robots.txt sitemap.xml)

## سئو (مهم‌تر از خود سایت)
- Google Business Profile بسازید (اردوگاه الزهرا، زیباشهر شیراز، تلفن، عکس‌ها). برای جستجوی محلی از همه چیز مؤثرتر است.
- در Google Search Console سایت را اضافه و تأیید کنید، sitemap.xml را ثبت کنید و Request Indexing بزنید.
- آدرس سایت را در اینستاگرام/ایتا/بله، نشان و بلد و Google Maps بگذارید. نام و تلفن همه‌جا یکسان باشد.
- مقاله‌های بیشتر درباره اردوی تربیتی، پینت‌بال شیراز و اردوی مدرسه‌ای بنویسید.
- دامنه اختصاصی (مثل alzahracamp.ir) از github.io اعتبار بیشتری دارد.

## محدودیت‌ها
- ذخیره درخواست‌ها و پنل مدیریت روی GitHub کار نمی‌کند؛ رزرو فقط با پیامک انجام می‌شود (بک‌اند لازم است).
- صفحه‌ها با # جدا شده‌اند و گوگل آن‌ها را آدرس جدا نمی‌بیند. برای سئوی قوی‌تر بهتر است هر صفحه فایل HTML جدا شود.
