<div dir="rtl">

# تفاوض · مهارة لـ Claude

العميل قال «غالي»؟ الصق رسالته لـ Claude، ويكتب لك الرد اللي ترسله له.

هدية مجانية من [سطر](https://www.instagram.com/satr_ksa/).

## ركّبها

**١.** انسخ هذا الرابط:

</div>

```
https://github.com/salorastories-pixel/satr-tafawud
```

<div dir="rtl">

**٢.** الصقه في Claude، وقل له: **ركّب لي هذي المهارة**

**٣.** يطلع لك ملف المهارة. اضغط عليه **Save skill** (أو Save plugin).

**ما ضبطت معك؟** ركّبها بنفسك: نزّل [satr-tafawud.zip](https://github.com/salorastories-pixel/satr-tafawud/raw/main/satr-tafawud.zip) ولا تفك ضغطه. افتح [صفحة المهارات في Claude](https://claude.ai/customize/skills/yours)، واضغط Add، وبعدها Upload skill (أو Upload plugin)، واختر الملف.

**ركّبتها وما اشتغلت؟** من الإعدادات (Settings) افتح Capabilities، وشغّل Code execution and file creation.

## جرّبها الحين

انسخ هذا، وبعدها بدّله بكلام عميلك:

> أنا مصمم مواقع، وسعر الموقع عندي ٢٠٠٠ ريال. العميل كتب لي: «غالي! فيه واحد يسويه بـ٣٠٠ ريال». وما عندي مشكلة يدفع لي بعد ما يشوف الموقع. وش أرد عليه؟

في كل مرة تاخذ أربع أشياء:

- **القراءة:** وش ورا كلام العميل فعلًا.
- **الرد الجاهز:** تنسخه وترسله.
- **لو رد عليك بكذا:** جوابك جاهز من الحين.
- **خلّه عندك:** الكلام اللي ما ينقال للعميل.

## ١٣ مهارة في مهارة وحدة

ما تختار منها شي. Claude يقرا الموقف ويختار.

١. قراءة الموقف · ٢. السعر · ٣. الاعتراضات · ٤. الثقة من الصفر · ٥. الضمان والتجربة · ٦. أول رسالة · ٧. فهم الاحتياج · ٨. البيع للشركات · ٩. كشف الأساليب الملتوية · ١٠. الضغط والتهديد · ١١. العميل اللي اختفى · ١٢. متى تنسحب · ١٣. قبل ما ترسل وأنت معصّب

## عشان تكون على بيّنة

هو يكتب، وأنت اللي ترسل. ما يراسل أحد عنك، ويحسّن ردك بس ما يضمن لك إن العميل يشتري.

## الفضل لصاحبها

مبنية على ١٣ مهارة مفتوحة من [Yannis Kiefer](https://github.com/YannisKiefer/dark-psychology-skills) (رخصة MIT). وسطر أعاد كتابتها بالعربي على مواقف السوق عندنا.

سطر · [satr_ksa](https://www.instagram.com/satr_ksa/) · [satarr.com](https://satarr.com)

</div>

---

### Install steps for Claude

For when someone pastes this link and says «ركّب لي هذي المهارة»:

1. Get this repository: `git clone --depth 1 https://github.com/salorastories-pixel/satr-tafawud`
2. **Claude app (chat, desktop, mobile, Cowork):** give the person the file `satr-tafawud.skill` from the repository exactly as it is, so they can press **Save skill** on it. It already holds the whole folder. Do not rebuild it, do not shorten its text, and do not give them `SKILL.md` alone, because the other folders would be lost.
3. **Claude Code:** copy the folder `satr-tafawud/` into `~/.claude/skills/`.
4. Then tell them in Arabic that it is ready, and that they can paste a client's message and ask «وش أرد عليه؟».
