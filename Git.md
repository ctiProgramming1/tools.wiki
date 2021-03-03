<div dir="rtl">

## ارسال التعديلات الى GitHub

1. اضافة الملفات التي تم التعديل عليها: 
</div>

```
git add file
```

<div dir="rtl">

2. اعتماد هذه التعديلات: </div>

```
git commit -m "your message"
```

<div dir="rtl">

3. ارسال التعديلات الى GitHub: </div>
 
```
git push
```

<div dir="rtl">

ملاحظة: تستطيع اضافة جميع من الملفات الموجودة في مجلد بإستخدام * كالتالي:</div>

```
git add dir/*
```

<div dir="rtl">

## العمل مع الزملاء

1. يقوم مدير المشروع بإضافة زميله للمشروع عن طريق دعوته من خلال اعدادات المشروع Setting ومن ثم اختيار Manage Access من القائمة الجانبية.

2. بعد الموافقة على الاضافة يقوم الزميل بجلب ملفات المشروع عن طريق الأوامر التالية:

</div>

```
cd directory

git clone git@github.com:user/project.git

cd project
```

<div dir="rtl">

3. الخطوة الأخيرة هي اضافة المستخدم الحالي للمشروع

</div>

```
`git config --global user.email "your_email"`
```

<div dir="rtl">

بعد القيام بهذه الخطوات يستطبع الزميل تعديل ملفات المشروع على جهازه ومن ثم ارسال التعديلات الى GitHub كما في الشروحات أعلاه.


## توثيق جهازك على حسابك في الـGitHUb لكي يتم التعرف عليك تلقائياً


الشرح موجود في [هذا الرابط](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh)


</div>

