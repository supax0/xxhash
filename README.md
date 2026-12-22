<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# إكس إكس إتش

**دالتا التجزئة XXH32 وXXH64**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

**العربية** · [English](docs/en/README.md)

</div>

<div dir="rtl">

دالتا تجزئة سريعتان لكميات كبيرة من البيانات، كما يستعملهما إل زد4 وزد ستاندرد للتحقق من محتواهما.

## الميزات

- XXH32 وXXH64 وفق المواصفة المنشورة
- بذرة اختيارية
- تجزئة جزء من متجه بايتات دون نسخه

## التثبيت

باستعمال [سوباكس](https://github.com/sultan-language/supax)، من دليل المشروع:

<div dir="ltr">

```sh
supax add xxhash
```

</div>

## الوحدات

| الوحدة | الاسم الإنجليزي | المحتوى |
|---|---|---|
| `إكس_إكس_إتش.إكس_إكس_إتش32` | `xxhash.xxh32` | التجزئة من 32 بتا |
| `إكس_إكس_إتش.إكس_إكس_إتش64` | `xxhash.xxh64` | التجزئة من 64 بتا |

## ملاحظات

- هاتان الدالتان ليستا آمنتين. لكشف التغيير المتعمد استعمل `crypto`.

## الترخيص

[MIT](LICENSE)

</div>
