# کارگاه صفر — آزمایشگاه کاربردی هوش مصنوعی

پیشنهاد یک برنامه آموزشی پروژه‌محور برای دانشجویان مؤسسه آموزش عالی زند شیراز.

**مدل آموزشی:** هسته مشترک + سه مسیر تخصصی + پروژه نهایی

- **Creative AI Studio:** طراحی، تصویر، صدا، ویدیو و ارائه
- **AI Builder & Agent Engineering:** API، توسعه نرم‌افزار، گردش‌کار، Agent و RAG
- **AI Research & Intelligent Systems:** پژوهش، داده، ارزیابی، مدل محلی و امنیت

برنامه کامل و پیشنهاد اجرایی در [پروپوزال فارسی](content/proposal/proposal.md) و صفحه اصلی وب‌سایت قرار دارد.

## تصمیم آموزشی مهم

این مخزن کاتالوگ ماژول‌ها را مستند می‌کند، نه تقویم اجباری. Pilot Zero نقطه شروع کوچک و قابل انتخاب است: دانشجو هسته مشترک را بر اساس پیش‌نیاز خود می‌گذراند، سپس یکی از سه شاخه را انتخاب می‌کند. ماژول‌ها می‌توانند کوتاه، ترکیب یا در صورت نیاز عمیق‌تر شوند؛ هیچ تعداد ساعت، هفته یا نشست شرط تکمیل نیست. همه ماژول‌ها برای همه اجباری نیستند.

## اصول اجرایی

- دانشجوها هماهنگی، آماده‌سازی جلسه و تسهیل‌گری گروه‌های کوچک را اداره می‌کنند؛ جلسه گروهی استاد مشاور با تناوب مورد توافق برگزار می‌شود.
- هر نشست با طول متناسب با تمرین، یک مهارت مشخص و یک خروجی قابل بررسی دارد.
- هدف ۱۰۰ شرکت‌کننده، مجموع نوبت‌های ترم است؛ نه حضور هم‌زمان ۱۰۰ نفر. محل و ظرفیت هر نوبت باید پیش از اعلام تأیید شود.
- با کمتر از ۲۰ رایانه، تمرین‌ها تیمی و چرخشی طراحی می‌شوند؛ تعداد دستگاه‌های سالم هنوز باید بررسی شود.
- تیم رسمی کمتر از ۵ نفر می‌ماند؛ نقش‌های کوچک دانشجویی چرخشی‌اند و جای متخصص یا مسئول ایمنی را نمی‌گیرند.
- مدل مشترک همه مسیرهای انجمن در [چارچوب برنامه‌ریزی](https://github.com/Shaiinarab/zand-ce-hub/blob/main/06-research/program-planning.md) آمده است.
- ابزارها قابل جایگزینی‌اند؛ هیچ سرویس تجاری، API پولی یا GPU اختصاصی پیش‌نیاز اجباری نیست.
- متن‌باز و قابل نصب اولویت دارند؛ سرویس‌های رایگان محدود با وضعیت دسترسی و جایگزین مشخص معرفی می‌شوند.
- فایل تمرین و مسیر آفلاین برای شرایط اینترنت ناپایدار آماده می‌شود.
- داده حساس دانشگاه یا دانشجو در سرویس عمومی بارگذاری نمی‌شود.
- ارزیابی بر اساس کیفیت خروجی، اعتبارسنجی، مستندسازی و ارائه انجام می‌شود.

## نقشه جلسه‌ها

مرجع واحد برنامه در [content/sessions/sessions.md](content/sessions/sessions.md) است: هسته مشترک و سه مسیر تخصصی، به‌صورت ماژول‌های مستقل. آزمون و نقشه راه وب‌اپ نمونه اولیه‌اند؛ اگر برنامه عوض شد، هر دو باید با این فایل هم‌راستا بمانند — راهنمای تدریس و اجرای پایلوت در `projects/Uni/private-courses.md` است (داخلی، منتشر نشود).

## برنامه‌ریز شخصی‌سازی‌شده

در صفحه ماژول‌ها می‌توان یک یا چند ماژول را انتخاب کرد؛ نقشه راه از همان انتخاب ساخته می‌شود. در صفحه نقشه راه، زمان قابل‌تعهد فقط برای پیشنهاد اندازه تمرین استفاده می‌شود و deadline یا طول اجباری تعیین نمی‌کند. نسخه GitHub Pages همه ترکیب‌های ممکن ماژول‌ها را به‌صورت ایستا تولید می‌کند تا برنامه‌ریز بدون سرور و API کار کند. آزمون اولیه همچنان چهار ماژول پیشنهادی می‌دهد، اما انتخاب دستی می‌تواند کوچک‌تر یا بزرگ‌تر باشد.

## وب‌اپلیکیشن

این مخزن یک وب‌اپ سبک برای معرفی پیشنهاد، نمایش برنامه، منابع و نمونه ابزار شخصی‌سازی مسیر یادگیری دارد.

~~~bash
go run ./cmd/server
# http://localhost:8080

go run ./cmd/server freeze dist
~~~

ساختار فنی فعلی:
- Go برای سرور و رندر HTML
- htmx برای تعاملات تدریجی
- TypeScript برای تعاملات کوچک مرورگر
- محتوای Markdown و JSON جاسازی‌شده در باینری
- خروجی ایستا برای میزبانی و مشاهده آفلاین

**توجه:** آزمون و نقشه راه در وب‌اپ ابزار پیشنهادی شخصی‌سازی مسیرند؛ زمان‌بندی با ساعت هفتگی و مدت نشست قابل تنظیم است. این ابزار تقویم رسمی سه مسیر تخصصی نیست و ظرفیت اجرایی هر دوره باید جداگانه تأیید شود.

## منابع طراحی

- [UNESCO AI Competency Framework for Students](https://www.unesco.org/en/articles/ai-competency-framework-students)
- [Microsoft AI for Beginners](https://github.com/microsoft/AI-For-Beginners)
- [Stanford CS329Z — Engineering AI Agents](https://cs329z.stanford.edu/)
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)

## اکوسیستم آموزشی زند

این کارگاه مستقل است و از طریق پورتال انجمن به دو مسیر آموزشی دیگر متصل می‌شود:

- [پورتال انجمن مهندسی کامپیوتر زند](https://shaiinarab.github.io/zand-ce-hub/)
- [بوت‌کرفت — سیستم‌عامل و بازیابی امن](https://shaiinarab.github.io/zand-ce-event-bootcraft/)
- [Web3 & DeFi Roadmap](https://shaiinarab.github.io/zand-ce-roadmap-web3/)

## توسعه و بررسی

~~~bash
go build ./...
go vet ./...
go test ./...
npx tsc -p tsconfig.json
go run ./cmd/server freeze dist
~~~

## وضعیت

- پروپوزال آموزشی به مدل سه‌مسیره و اجرای مرحله‌ای بازطراحی شده است.
- صفحه اصلی وب‌سایت با مسیرهای جدید هم‌راستا شده است.
- آزمون و سازنده نقشه راه باید با ماژول‌ها و معیارهای تسلط همگام بمانند.
- وضعیت دسترسی ابزارها و سهمیه رایگان باید پیش از هر اجرای واقعی دوباره بررسی شود.


## اتصال به اکوسیستم Zand CE

این مسیر مستقل است، اما از هسته مشترک مهارت‌ها و معیارهای تحویل در [Zand CE Hub](https://shaiinarab.github.io/zand-ce-hub/) و [معماری یادگیری میان‌رشته‌ای](https://github.com/Shaiinarab/zand-ce-hub/blob/main/06-research/learning-architecture.md) پیروی می‌کند.

- [Workshop Zero — AI & Agent Engineering](https://shaiinarab.github.io/zand-ce-event-workshop-zero/)
- [Bootcraft — Systems & Linux](https://shaiinarab.github.io/zand-ce-event-bootcraft/)
- [Zand Researcher — Research Skills](https://shaiinarab.github.io/zand-ce-roadmap-research/)
- [CE English — Technical English](https://shaiinarab.github.io/zand-ce-course-technical-english/)
- [Web3 & DeFi Roadmap](https://shaiinarab.github.io/zand-ce-roadmap-web3/)
- [Quantitative Finance Roadmap](https://shaiinarab.github.io/zand-ce-roadmap-quant/)
- [FinTech Roadmap](https://shaiinarab.github.io/zand-ce-roadmap-fintech/)

تیم‌های پروژه بر اساس مسئله شکل می‌گیرند؛ دانشجوها می‌توانند از چند مسیر عضو بگیرند و با Project Brief، interfaceهای روشن و بازبینی همتا همکاری کنند.
