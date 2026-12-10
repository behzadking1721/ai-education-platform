# OPEN_SOURCE_PROJECTS.md

> فهرست پروژه‌های متن‌باز مورد بررسی AI School، با لایسنس، امکان استفادهٔ تجاری، وضعیت چندمستأجری و روش ادغام.
> آخرین بررسی: ۲۰۲۶-۱۲-۱۰. لایسنس‌ها از README/LICENSE ریپو یا سایت رسمی پروژه گرفته شده‌اند؛ هرجا تأیید مستقیم از منبع رسمی نشده، در ستون وضعیت «نیازمند بررسی» ثبت شده است.
> این سند مشاورهٔ حقوقی نیست. قبل از عرضهٔ تجاری، موارد «مشروط» و «نیازمند بررسی» باید با متخصص حقوق مالکیت فکری مرور شوند.

## راهنمای ستون‌ها

| ستون | مقادیر |
|---|---|
| تجاری | **مجاز**: بدون محدودیت جدی. **مشروط**: با رعایت شرایط (کاپی‌لفت، محدودیت چندمستأجری و غیره). **ممنوع**: بدون قرارداد تجاری جدا نباید وارد محصول شود. |
| روش ادغام | **هسته**: می‌تواند وارد کد اختصاصی شود. **سرویس مستقل**: فقط به‌صورت کانتینر/سرویس جدا با ارتباط شبکه‌ای. **الهام**: فقط مرجع ایده و طراحی، بدون کپی کد. |
| وضعیت | **تأییدشده**: لایسنس از منبع رسمی دیده شد. **نیازمند بررسی**: مبهم، متناقض یا تأییدنشده. |

سیاست کامل تصمیم‌گیری در `LICENSING_POLICY.md` است.

---

## ۱. Core و زیرساخت دادهٔ اصلی

| پروژه | کاربرد | مخزن | License | تجاری | Multi-Tenant | روش ادغام | وضعیت |
|---|---|---|---|---|---|---|---|
| PostgreSQL | دیتابیس اصلی | [postgresql.org](https://www.postgresql.org/about/licence/) | PostgreSQL License (شبیه BSD/MIT) | مجاز | با طراحی خودمان (RLS/schema) | هسته (زیرساخت) | تأییدشده |
| Supabase | Auth، Realtime، API خودکار روی Postgres | [supabase/supabase](https://github.com/supabase/supabase) | Apache-2.0 (ریپو اصلی؛ اجزای داخلی مثل PostgREST، GoTrue، Realtime، Kong لایسنس خودشان را دارند) | مجاز | با RLS | سرویس مستقل | نیازمند بررسی (لایسنس تک‌تک اجزا) |
| Redis 8 | کش و صف | [redis/redis](https://github.com/redis/redis) | AGPLv3 (از Redis 8؛ نسخه‌های ۷.۴ تا ۸ قبل از آن RSALv2/SSPLv1 بودند) | مشروط | — | سرویس مستقل، بدون تغییر در کد | نیازمند بررسی (جایگزین Valkey؛ لایسنس Valkey در این بررسی تأیید نشد) |

## ۲. Storage (ذخیره‌سازی فایل)

| پروژه | کاربرد | مخزن | License | تجاری | Multi-Tenant | روش ادغام | وضعیت |
|---|---|---|---|---|---|---|---|
| SeaweedFS | ذخیره‌سازی S3-سازگار | [seaweedfs/seaweedfs](https://github.com/seaweedfs/seaweedfs) | Apache-2.0 | مجاز | با bucket/prefix و policy | سرویس مستقل | تأییدشده (طبق مقالات؛ فایل LICENSE مستقیم خوانده نشد) |
| RustFS | ذخیره‌سازی S3-سازگار | [rustfs/rustfs](https://github.com/rustfs/rustfs) | Apache-2.0 | مجاز | با bucket/prefix و policy | سرویس مستقل | نیازمند بررسی (پروژهٔ جدید؛ بلوغ و پایداری بررسی شود) |
| Garage | ذخیره‌سازی S3-سازگار سبک | [garagehq.deuxfleurs.fr](https://garagehq.deuxfleurs.fr/) | AGPLv3 | مشروط | با bucket/policy | سرویس مستقل بدون تغییر | تأییدشده |
| MinIO | ذخیره‌سازی S3-سازگار | [minio/minio](https://github.com/minio/minio) | AGPLv3 | مشروط | — | **پیشنهاد نمی‌شود**: ریپوی اصلی در ۲۵ آوریل ۲۰۲۶ آرشیو شد، باینری رسمی منتشر نمی‌شود | تأییدشده |

## ۳. AI Engine

| پروژه | کاربرد | مخزن | License | تجاری | Multi-Tenant | روش ادغام | وضعیت |
|---|---|---|---|---|---|---|---|
| LangGraph | گردش کار و Agent | [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | MIT (ادعای مورد انتظار) | مجاز | ماژول ندارد؛ جداسازی با ساختار خودمان | هسته (کتابخانه) | نیازمند بررسی: ریپوی رسمی در این بررسی مستقیم خوانده نشد |
| Haystack | RAG و پایپ‌لاین جست‌وجو | [deepset-ai/haystack](https://github.com/deepset-ai/haystack) | Apache-2.0 | مجاز | با ساختار خودمان | هسته (کتابخانه) | تأییدشده |
| Qdrant | پایگاه برداری | [qdrant/qdrant](https://github.com/qdrant/qdrant) | Apache-2.0 | مجاز | امکانات جداسازی tenant دارد (payload filter و غیره؛ طراحی دقیق در ARCHITECTURE) | سرویس مستقل | تأییدشده |
| RAGFlow | پردازش اسناد و RAG | [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | نشان ریپو: Apache-2.0؛ ولی README نسخه‌ای قدیمی‌تر لایسنس را «Apache 2.0 با چند محدودیت اضافی» نوشته بود | مشروط تا روشن شدن | — | سرویس مستقل | نیازمند بررسی (فایل LICENSE فعلی خوانده شود) |
| AnythingLLM | چت با اسناد | [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm) | MIT | مجاز | multi-user دارد؛ چندسازمانی را باید بررسی کرد | الهام یا سرویس مستقل | تأییدشده |
| Langflow | طراحی بصری Flow | [langflow-ai/langflow](https://github.com/langflow-ai/langflow) | MIT | مجاز | — | سرویس مستقل/ابزار داخلی | تأییدشده |
| Flowise | طراحی بصری Flow | [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) | Apache-2.0؛ پوشهٔ `enterprise` لایسنس تجاری جدا دارد | مجاز (به‌جز بخش enterprise) | — | سرویس مستقل | تأییدشده |
| Dify | پلتفرم ساخت اپ AI | [langgenius/dify](https://github.com/langgenius/dify) | Apache-2.0 با شروط اضافی: ساخت محیط چندمستأجری (هر workspace یک tenant) بدون اجازهٔ کتبی ممنوع، حذف لوگو/کپی‌رایت فرانت ممنوع | **ممنوع** برای محصول چندمدرسه‌ای | ممنوع به‌صورت قراردادی | فقط ابزار داخلی خودمان، نه داخل محصول فروشی | تأییدشده |
| Apache Tika | استخراج متن از فایل | [tika.apache.org](https://tika.apache.org/) | Apache-2.0 | مجاز | — | سرویس مستقل/کتابخانه | تأییدشده |
| Unstructured | پردازش اسناد | [Unstructured-IO/unstructured](https://github.com/Unstructured-IO/unstructured) | — | — | — | — | نیازمند بررسی (در این دور بررسی نشد) |
| FSRS (open-spaced-repetition) | زمان‌بندی مرور فاصله‌دار | [open-spaced-repetition](https://github.com/open-spaced-repetition) | MIT (کتابخانه‌های py-fsrs و cljc-fsrs دیده شد) | مجاز | — | هسته (جایگزین ادغام Anki) | تأییدشده (برای کتابخانه‌های دیده‌شده؛ بقیهٔ ریپوهای سازمان جدا چک شود) |

## ۴. Education (مدیریت کلاس، دوره، آزمون)

| پروژه | کاربرد | مخزن | License | تجاری | Multi-Tenant | روش ادغام | وضعیت |
|---|---|---|---|---|---|---|---|
| Moodle | LMS | [moodle/moodle](https://github.com/moodle/moodle) | GPL (v2 یا بالاتر) | مشروط | تک‌نصبی | الهام | تأییدشده |
| Open edX | LMS مقیاس‌بزرگ | [openedx/edx-platform](https://github.com/openedx/edx-platform) | AGPL v3 | مشروط | — | الهام | تأییدشده |
| Canvas LMS | LMS | [instructure/canvas-lms](https://github.com/instructure/canvas-lms) | AGPLv3 + فروش لایسنس تجاری (dual)؛ بعضی افزونه‌ها، از جمله چندمستأجری، متن‌باز نیستند | مشروط | افزونهٔ multi-tenancy اوپن‌سورس نیست | الهام | تأییدشده |
| LearnHouse | LMS مدرن، API/Headless | [learnhouse/learnhouse](https://github.com/learnhouse/learnhouse) | AGPL-3.0؛ قابلیت‌های Enterprise (از جمله Multi-Org) لایسنس جدا | مشروط | Multi-Org فقط Enterprise | الهام، یا سرویس مستقل بدون تغییر | تأییدشده |
| Chamilo | LMS | [chamilo/chamilo-lms](https://github.com/chamilo/chamilo-lms) | GPLv3 یا بالاتر | مشروط | — | الهام | تأییدشده |
| Gibbon | مدیریت مدرسه | [GibbonEdu/core](https://github.com/GibbonEdu/core) | GPLv3 | مشروط | طبق مستندات، چندمستأجری «هدف آینده» است | الهام | تأییدشده |
| RosarioSIS | مدیریت اطلاعات دانش‌آموز | [francoisjacquet/rosariosis](https://www.github.com/francoisjacquet/rosariosis/wiki) | GPL v2 | مشروط | — | الهام | تأییدشده |
| TAO | آزمون و ارزیابی | [oat-sa](https://github.com/oat-sa) | GPL-2.0 | مشروط | — | الهام | تأییدشده |
| PrairieLearn | آزمون/تمرین خودکار | [PrairieLearn/PrairieLearn](https://github.com/PrairieLearn/PrairieLearn) | — | — | — | — | نیازمند بررسی (لایسنس ریپوی اصلی تأیید نشد) |
| INGInious | تصحیح خودکار کد | [INGInious/INGInious](https://github.com/INGInious/INGInious) | افزونه‌های رسمی: AGPL 3.0؛ هسته مستقیم تأیید نشد | مشروط | — | الهام/سرویس مستقل | نیازمند بررسی |
| Anki | فلش‌کارت | [ankitects/anki](https://github.com/ankitects/anki) | AGPL v3 یا بالاتر (+ بخش‌های BSD-3) | مشروط | — | الهام؛ برای الگوریتم از FSRS (MIT) استفاده شود | تأییدشده |
| Adapt Framework | تولید محتوای e-learning | [adaptlearning/adapt_framework](https://github.com/adaptlearning/adapt_framework) | GPL v3 | مشروط | — | الهام | تأییدشده |

## ۵. Content (تولید و ویرایش محتوا)

| پروژه | کاربرد | مخزن | License | تجاری | Multi-Tenant | روش ادغام | وضعیت |
|---|---|---|---|---|---|---|---|
| H5P (کتابخانهٔ PHP اصلی) | محتوای تعاملی | [h5p/h5p-php-library](https://github.com/h5p/h5p-php-library) | GPL (به‌علت استفاده از کد GPL برای پاکسازی HTML) | مشروط | — | سرویس مستقل (iframe/embed)؛ نه داخل هسته | تأییدشده |
| H5P Editor PHP Library | ویرایشگر H5P | [h5p/h5p-editor-php-library](https://github.com/h5p/h5p-editor-php-library) | MIT | مجاز | — | — | تأییدشده |
| H5P محتواهای تکی (مثل h5p-blanks) | قالب‌های محتوا | [h5p](https://github.com/h5p) | MIT (نمونهٔ h5p-blanks)؛ هر قالب جدا چک شود | مجاز | — | — | نیازمند بررسی (فقط نمونه‌ای خوانده شد) |
| Lumi | ادیتور دسکتاپ H5P | [Lumieducation/Lumi](https://github.com/Lumieducation/Lumi) | AGPL v3؛ طبق مستندات Moodle گیت‌هابش از اکتبر ۲۰۲۲ به‌روز نشده | مشروط | — | الهام | تأییدشده (برای لایسنس)، پروژه احتمالاً غیرفعال |
| eXeLearning | تولید محتوای آموزشی | [exelearning/exelearning](https://github.com/exelearning/exelearning) | منابع متناقض: ویکی‌پدیا GPL-2/LGPL، ولی ریپوی جدید خودش «AGPL v3» را ذکر می‌کند | مشروط | — | الهام | نیازمند بررسی |
| Tiptap (هسته) | ویرایشگر محتوا | [ueberdosis/tiptap](https://github.com/ueberdosis/tiptap) | MIT؛ بخش‌های Pro/Cloud (همکاری، کامنت، AI و غیره) پولی و لایسنس جدا | مجاز (هسته) | — | هسته | تأییدشده |
| Hocuspocus | بک‌اند همکاری لحظه‌ای برای Tiptap | [ueberdosis/hocuspocus](https://github.com/ueberdosis/hocuspocus) | MIT | مجاز | با ساختار room/document | هسته/سرویس مستقل | تأییدشده |
| BlockNote (هسته) | ادیتور بلوکی | [TypeCellOS/BlockNote](https://github.com/TypeCellOS/BlockNote) | MPL-2.0 | مشروط (تغییر فایل‌های MPL باید منتشر شود) | — | هسته | تأییدشده |
| BlockNote XL | خروجی PDF/Docx، AI، چندستونه | همان ریپو | GPL-3.0 یا لایسنس تجاری | **ممنوع** بدون خرید لایسنس | — | استفاده نشود | تأییدشده |
| Editor.js | ادیتور بلوکی | [codex-team/editor.js](https://github.com/codex-team/editor.js) | Apache-2.0 (از فهرست ریپوی قدیمی دیده شد) | مجاز | — | هسته (جایگزین) | نیازمند بررسی (فایل LICENSE فعلی) |
| Excalidraw | تخته و نمودار | [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw) | MIT | مجاز | — | هسته (کتابخانه npm) | تأییدشده |
| tldraw | تخته و canvas | [tldraw/tldraw](https://github.com/tldraw/tldraw) | tldraw SDK License: استفادهٔ production به کلید لایسنس نیاز دارد؛ تجاری = لایسنس پولی، غیرتجاری = hobby با واترمارک و تأیید دستی | **ممنوع** بدون لایسنس تجاری | — | استفاده نشود (جایگزین: Excalidraw) | تأییدشده |
| OpenBoard | تخته هوشمند دسکتاپ | [openboard.ch](https://openboard.ch/en) | GPL-3.0-only | مشروط | — | نامرتبط با وب (اپ دسکتاپ)؛ فقط الهام | تأییدشده |
| Manim | انیمیشن ریاضی | [ManimCommunity/manim](https://github.com/ManimCommunity/manim) | — | — | — | — | نیازمند بررسی (در این دور بررسی نشد) |

## ۶. Communication (کلاس آنلاین، تماس تصویری)

| پروژه | کاربرد | مخزن | License | تجاری | Multi-Tenant | روش ادغام | وضعیت |
|---|---|---|---|---|---|---|---|
| BigBlueButton | کلاس آنلاین | [bigbluebutton/bigbluebutton](https://github.com/bigbluebutton/bigbluebutton) | LGPL | مجاز (با رعایت LGPL) | هر کلاس = یک meeting؛ جداسازی tenant با طراحی ما | سرویس مستقل | تأییدشده |
| Jitsi Meet | تماس تصویری | [jitsi/jitsi-meet](https://github.com/jitsi/jitsi-meet) | Apache-2.0 | مجاز | — | سرویس مستقل | تأییدشده |
| LiveKit | زیرساخت WebRTC | [livekit/livekit](https://github.com/livekit/livekit) | Apache-2.0 (سرور) | مجاز | room-based | سرویس مستقل | تأییدشده |
| OpenVidu CE | تماس تصویری | [OpenVidu/openvidu](https://github.com/OpenVidu/openvidu) | CE: Apache-2.0؛ Pro/Enterprise تجاری | مجاز (CE) | — | سرویس مستقل | تأییدشده |

## ۷. Automation

| پروژه | کاربرد | مخزن | License | تجاری | Multi-Tenant | روش ادغام | وضعیت |
|---|---|---|---|---|---|---|---|
| n8n | اتوماسیون | [n8n-io/n8n](https://github.com/n8n-io/n8n) | Sustainable Use License (source-available، نه OSI): استفادهٔ داخلی مجاز، فروش/میزبانی n8n برای دیگران یا گنجاندن آن در محصول فروشی بدون لایسنس Embed ممنوع | **ممنوع** داخل محصول | — | فقط ابزار داخلی خودمان | تأییدشده |
| Activepieces | اتوماسیون | [activepieces/activepieces](https://github.com/activepieces/activepieces) | MIT؛ پوشهٔ `packages/ee` لایسنس تجاری | مجاز (به‌جز ee) | — | سرویس مستقل | تأییدشده |
| Windmill | اتوماسیون/اسکریپت | [windmill-labs/windmill](https://github.com/windmill-labs/windmill) | AGPLv3 (+ کد enterprise اختصاصی؛ کتابخانه‌های کلاینت Apache-2.0) | مشروط | — | فقط ابزار داخلی | تأییدشده |
| Node-RED | اتوماسیون رویدادمحور | [node-red/node-red](https://github.com/node-red/node-red) | Apache-2.0 | مجاز | — | ابزار داخلی/سرویس | تأییدشده |

## ۸. Administration و Analytics

هسته اختصاصی (چندمستأجری، نقش‌ها، پلن‌ها، گزارش‌ها). از پروژه‌های بالا فقط الهام طراحی می‌گیریم (Gibbon و RosarioSIS برای مدیریت مدرسه، Moodle و Canvas برای گزارش‌ها)؛ هیچ کد کاپی‌لفتی وارد این بخش نمی‌شود.

## ۹. پشتهٔ فنی هسته (از پیشنهاد معماری، لایسنس‌ها هنوز بررسی نشده)

| پروژه | کاربرد | وضعیت |
|---|---|---|
| Next.js، Tailwind CSS، shadcn/ui | فرانت‌اند | نیازمند بررسی (لایسنس‌ها در این دور خوانده نشدند) |
| FastAPI یا NestJS | بک‌اند | نیازمند بررسی |
| Ollama | مدل محلی | نیازمند بررسی |

---

## موارد باز

1. فایل LICENSE فعلی RAGFlow، LangGraph، Editor.js، PrairieLearn، INGInious، Unstructured، Manim مستقیم از ریپو خوانده شود.
2. لایسنس اجزای داخلی Supabase (PostgREST، GoTrue، Realtime، Kong) تک‌تک ثبت شود.
3. انتخاب بین Redis (AGPL) و Valkey؛ لایسنس Valkey تأیید شود.
4. تصمیم دربارهٔ H5P: فقط به‌صورت سرویس مستقل، یا ساخت محتوای تعاملی اختصاصی.
5. هر پروژه با لایسنس ناروشن به این سند اضافه نشود مگر پس از تأیید.

## یادآوری تغییر لایسنس

در همین بررسی چند پروژه لایسنس یا مدل تجاری‌شان را عوض کرده بودند: MinIO (Apache → AGPL → آرشیو)، Redis (BSD → SSPL/RSAL → AGPL)، tldraw (غیرتجاری → واترمارک → کلید لایسنس)، Tiptap (بعضی افزونه‌های Pro به MIT منتقل شدند، پلن رایگان Cloud حذف شد). به همین دلیل نسخه و لایسنس هر وابستگی هنگام پذیرش ثبت و در هر ارتقا دوباره چک می‌شود.