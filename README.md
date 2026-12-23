# استوديو كشف الأسرار المسرّبة في الكود | Code Secrets Leak Scanner Studio

**المبرمج مرتضى / Programmer Mortada** — أمن سيبراني دفاعي | Defensive cybersecurity

🔗 المعاينة Live Preview: https://murtaza-omr.github.io/code-secrets-leak-scanner/
📦 المستودع Repository: https://github.com/Murtaza-omr/code-secrets-leak-scanner
🌐 منصة المبرمج مرتضى Mortada Platform: https://murtaza-omr.github.io/

## العربية

افحص كودك وملفات `.env` والإعدادات قبل النشر عن الأسرار المسرّبة — **محلياً بالكامل داخل متصفحك، لا يُرسل أي سر إلى أي خادم**. مثل أدوات GitGuardian وGitleaks الأمريكية/الأوروبية، بالعربي والإنجليزي.

### الميزات الحقيقية
- **27 قاعدة كشف** بصيغ المزوّدين الرسمية: AWS، GitHub (مع تحقق CRC32 حقيقي)، GitLab، OpenAI، Anthropic، Google، Stripe (حي/تجريبي)، Slack، Discord، تيليغرام، SendGrid، Twilio، npm، Shopify، مفاتيح خاصة PEM، JWT، روابط قواعد بيانات وبمصادقة أساسية، Bearer، وإسنادات عامة `password=…` مع إنتروبيا شانون وفلترة القيم النائبة (`your_key_here`، `${ENV}`، `process.env`).
- **تحقق رياضي فعلي**: بصمة CRC32 لتوكنات GitHub، Luhn لبطاقات الدفع، Mod-97 لأرقام IBAN، وإنتروبيا لكل نتيجة.
- **لوحة تحكم حية بارزة**: درجة نظافة شفافة الصيغة، ملفات/أسطر، نتائج، حرجة، أسرار فريدة، قواعد منطلقة، أعلى إنتروبيا، مكتومة، ملفات نظيفة + رسما خطورة وأنواع متحركان.
- **لكل نتيجة**: الملف والسطر والعمود، سياق منقّح، ثقة، إنتروبيا، بصمة SHA-256، وخطوات إصلاح خاصة بالمزوّد. كتم الإيجابيات الكاذبة أو تعليق `nosecret` في السطر.
- **صادرات منقّحة دائماً** (لا تحتوي السر كاملاً أبداً): JSON وCSV وSARIF (متوافق مع GitHub Code Scanning) وقائمة إصلاح وإعداد pre-commit + gitleaks و`.gitignore` للأسرار.
- سحب وإفلات حتى 30 ملفاً حقيقياً من جهازك، عيّنة اصطناعية موسومة بوضوح، ثنائي اللغة عربي RTL/إنجليزي LTR، ومساعد **صابونة AI** 🔴 يشرح المشروع ويقرأ نتائجك الحالية ويرفض إرسال أي سؤال يحتوي سراً.

### طريقة الاستخدام
1. الصق كوداً أو ملف `.env`، أو اسحب ملفاتك إلى منطقة الإفلات (تبقى على جهازك).
2. اضغط **افحص الآن** وراجع لوحة التحكم والنتائج.
3. أي سر حقيقي: **دوّره عند المزوّد فوراً أولاً**، ثم انقله لمتغيرات بيئة واحذفه من الكود وتاريخ Git.
4. صدّر تقريراً منقّحاً وفعّل pre-commit لمنع التكرار.

> تنبيه صادق: الفحص بالأنماط والإنتروبيا لا يضمن اكتشاف كل سر ممكن (خاصة الأسرار بلا صيغة معروفة أو المشفّرة). هو طبقة دفاع قوية قبل النشر، لا بديل عن تدوير الأسرار المكشوفة ومراجعة سجلات المزوّد.

## English

Scan your code, `.env` and config files before you ship for leaked secrets — **fully locally in your browser; no secret is ever sent to any server**. Like US/European GitGuardian and Gitleaks, in Arabic and English.

### Real features
- **27 detection rules** using official provider formats: AWS, GitHub (with real CRC32 checksum validation), GitLab, OpenAI, Anthropic, Google, Stripe (live/test), Slack, Discord, Telegram, SendGrid, Twilio, npm, Shopify, PEM private keys, JWT, database and basic-auth URLs, Bearer tokens, and generic `password=…` assignments with Shannon entropy and placeholder filtering (`your_key_here`, `${ENV}`, `process.env`).
- **Real mathematical validation**: GitHub token CRC32, payment-card Luhn, IBAN Mod-97, and per-finding entropy.
- **Prominent live dashboard**: transparent clean score, files/lines, findings, critical count, unique secrets, triggered rules, max entropy, suppressed, clean files, plus animated severity and type charts.
- **Per finding**: file, line, column, redacted context, confidence, entropy, SHA-256 fingerprint, and provider-specific fix steps. Suppress false positives or add a `nosecret` line comment.
- **Always-redacted exports** (never contain the full secret): JSON, CSV, SARIF (GitHub Code Scanning compatible), fix checklist, pre-commit + gitleaks config, and a secrets `.gitignore`.
- Drag & drop up to 30 real files from your device, a clearly labeled synthetic sample, full Arabic RTL / English LTR bilingual UI, and the **Sabouna AI** 🔴 assistant that explains the project, reads your current results, and refuses to send any question containing a secret.

### How to use
1. Paste code or a `.env`, or drop your files (they stay on your device).
2. Press **Scan now** and read the dashboard and findings.
3. For any real secret: **rotate it at the provider immediately first**, then move it to environment variables and purge it from code and Git history.
4. Export a redacted report and enable pre-commit to prevent repeats.

> Honest note: pattern + entropy scanning cannot guarantee finding every possible secret (especially format-less or encrypted ones). It is a strong pre-publish defense layer, not a substitute for rotating exposed secrets and reviewing provider logs.

## التواصل | Contact
- Instagram: [@hd34](https://instagram.com/hd34)
- Phone / WhatsApp: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المبرمج مرتضى / Programmer Mortada**
