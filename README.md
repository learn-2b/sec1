<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>مرجع شامل: حماية البيانات، الأمن السيبراني، التشفير والنقل الآمن</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: linear-gradient(145deg, #f0f4fa 0%, #d9e2ef 100%);
            font-family: 'Segoe UI', 'Tahoma', system-ui, 'Cairo', sans-serif;
            padding: 30px 20px;
            color: #1a2a3a;
        }

        /* الحاوية الرئيسية */
        .container {
            max-width: 1300px;
            margin: 0 auto;
            background: rgba(255,255,255,0.85);
            border-radius: 60px 60px 40px 40px;
            box-shadow: 0 20px 35px rgba(0,0,0,0.2);
            backdrop-filter: blur(2px);
            overflow: hidden;
            padding: 20px 30px 40px;
        }

        h1 {
            text-align: center;
            font-size: 2.3rem;
            margin-bottom: 10px;
            color: #0b2b3b;
            border-bottom: 4px solid #1e6f5c;
            display: inline-block;
            width: auto;
            padding-bottom: 12px;
            letter-spacing: -0.5px;
        }

        .header-sub {
            text-align: center;
            margin-bottom: 35px;
            color: #2c5a6e;
            font-weight: bold;
            font-size: 1.1rem;
        }

        /* شبكة الأقسام (البطاقات) */
        .cards-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(330px, 1fr));
            gap: 28px;
            margin-bottom: 45px;
        }

        .card {
            background: white;
            border-radius: 32px;
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.1);
            transition: transform 0.2s ease, box-shadow 0.2s;
            cursor: pointer;
            overflow: hidden;
            border: 1px solid rgba(30,111,92,0.2);
        }

        .card:hover {
            transform: translateY(-8px);
            box-shadow: 0 25px 35px rgba(0, 0, 0, 0.2);
        }

        .card-header {
            background: #1e6f5c;
            color: white;
            padding: 18px 20px;
            font-size: 1.5rem;
            font-weight: bold;
            text-align: center;
            letter-spacing: 1px;
        }

        .card-preview {
            padding: 20px;
            font-size: 0.95rem;
            line-height: 1.5;
            color: #2c3e44;
            background: #fefefe;
            border-top: 2px dashed #d4e2e9;
        }

        .card-preview p {
            margin: 8px 0;
        }

        .badge {
            display: inline-block;
            background: #289672;
            color: white;
            border-radius: 60px;
            padding: 4px 14px;
            font-size: 0.75rem;
            margin-top: 12px;
        }

        /* منطقة عرض التفاصيل (القسم المفتوح) */
        .detail-section {
            background: #ffffffdd;
            backdrop-filter: blur(8px);
            border-radius: 48px;
            margin-top: 25px;
            padding: 25px 30px;
            box-shadow: 0 12px 28px rgba(0,0,0,0.2);
            border: 1px solid #cde3dc;
            transition: all 0.3s;
        }

        .detail-title {
            font-size: 1.9rem;
            font-weight: bold;
            color: #0b4f42;
            border-right: 8px solid #1e6f5c;
            padding-right: 20px;
            margin-bottom: 20px;
        }

        .detail-content {
            font-size: 1.05rem;
            line-height: 1.7;
            color: #1e2f3a;
        }

        .detail-content h3 {
            margin-top: 20px;
            margin-bottom: 10px;
            color: #1e6f5c;
        }

        .detail-content ul, .detail-content ol {
            margin-right: 25px;
            margin-bottom: 15px;
        }

        .detail-content li {
            margin: 8px 0;
        }

        .close-detail-btn {
            background: #c44536;
            color: white;
            border: none;
            padding: 12px 30px;
            border-radius: 60px;
            font-size: 1rem;
            font-weight: bold;
            margin-top: 25px;
            cursor: pointer;
            transition: 0.2s;
            display: inline-block;
        }

        .close-detail-btn:hover {
            background: #a13224;
            transform: scale(0.97);
        }

        .exit-zone {
            text-align: left;
        }

        footer {
            margin-top: 40px;
            text-align: center;
            font-size: 0.85rem;
            color: #2c5a4b;
            border-top: 1px solid #bdd4ce;
            padding-top: 20px;
        }

        @media (max-width: 700px) {
            .container {
                padding: 15px;
            }
            .detail-title {
                font-size: 1.5rem;
            }
        }

        .marker {
            background: #eef7f2;
            border-radius: 30px;
            padding: 6px 12px;
            font-size: 0.8rem;
            display: inline-block;
            margin-bottom: 12px;
        }
    </style>
</head>
<body>
<div class="container">
    <div style="text-align: center;">
        <h1>🛡️ مرجع الأمن السيبراني المتكامل</h1>
        <div class="header-sub">حماية البيانات · كلمات السر · التشفير · النقل الآمن · الأمن المادي والرقمي</div>
    </div>

    <!-- شبكة الأقسام الرئيسية (كل بطاقة تمثل عنواناً) -->
    <div class="cards-grid" id="cardsGrid">
        <!-- 1. أهمية حماية البيانات -->
        <div class="card" data-section="section1">
            <div class="card-header">🔐 ١. أهمية حماية البيانات</div>
            <div class="card-preview">
                <p>⚡ البيانات هي النفط الجديد في العصر الرقمي. حمايتها تضمن الخصوصية، السمعة، الامتثال القانوني، واستمرارية الأعمال.</p>
                <span class="badge">انقر للتفاصيل الكاملة + الخروج بعدها لتحصل على العلامة</span>
            </div>
        </div>
        <!-- 2. طرق حماية البيانات + كلمات السر -->
        <div class="card" data-section="section2">
            <div class="card-header">🔑 ٢. طرق حماية البيانات وكلمات السر</div>
            <div class="card-preview">
                <p>🔒 تشفير، مصادقة متعددة العوامل، سياسات كلمات سر قوية، مدير كلمات المرور، التوعية الأمنية.</p>
                <span class="badge">شرح متعمق لكلمات السر الآمنة</span>
            </div>
        </div>
        <!-- 3. مشكلات الأمن السيبراني وتوصياته -->
        <div class="card" data-section="section3">
            <div class="card-header">⚠️ ٣. مشكلات الأمن السيبراني وتوصياته</div>
            <div class="card-preview">
                <p>🦠 هجمات الفدية، التصيد، نقاط الضعف البرمجية، توصيات: التحديثات، النسخ الاحتياطي، جدران الحماية.</p>
                <span class="badge">التحديات والحلول العملية</span>
            </div>
        </div>
        <!-- 4. وسائل الأمن المادية والرقمية -->
        <div class="card" data-section="section4">
            <div class="card-header">🏢 ٤. وسائل الأمن المادية والرقمية</div>
            <div class="card-preview">
                <p>🛡️ المادية: كاميرات مراقبة، بطاقات دخول، أقفال الخوادم. الرقمية: جدران نارية، تشفير، أنظمة كشف التسلل.</p>
                <span class="badge">دمج الحماية المادية والرقمية</span>
            </div>
        </div>
        <!-- 5. مفهوم النقل الآمن -->
        <div class="card" data-section="section5">
            <div class="card-header">🚚 ٥. مفهوم النقل الآمن للبيانات</div>
            <div class="card-preview">
                <p>🌐 نقل البيانات عبر شبكات بطريقة محمية ضد الاعتراض والتلاعب. يشمل TLS، VPN، SFTP، SSH.</p>
                <span class="badge">ضمان سرية وسلامة البيانات أثناء الإرسال</span>
            </div>
        </div>
        <!-- 6. تطبيق طرق مختلفة من التشفير -->
        <div class="card" data-section="section6">
            <div class="card-header">🔢 ٦. تطبيق طرق مختلفة من التشفير</div>
            <div class="card-preview">
                <p>🧬 تشفير متماثل (AES) ، تشفير غير متماثل (RSA) ، التجزئة (SHA-256) ، التوقيع الرقمي.</p>
                <span class="badge">أمثلة تطبيقية وخوارزميات</span>
            </div>
        </div>
    </div>

    <!-- منطقة عرض التفاصيل (تظهر عند الضغط على أي بطاقة) -->
    <div id="detailsArea" style="min-height: 100px;">
        <!-- سيتم ملؤها ديناميكياً عند اختيار قسم -->
    </div>
    <footer>
        ✅ آلية المسابقة: اضغط على أي عنوان، اقرأ الشرح كاملاً، ثم اضغط زر "خروج من القسم واعتماد العلامة".  
        سيتم تسجيل أنك أنهيت هذا القسم، ويمكنك الانتقال لقسم آخر. تم تصميم الأقسام بشكل شامل للإجابة على كل نقطة.
    </footer>
</div>

<script>
    // ---------- البيانات الكاملة لكل قسم (شرح مفصل شامل يغطي جميع النقاط المطلوبة) ----------
    const sectionsData = {
        section1: {
            title: "📌 أهمية حماية البيانات",
            content: `
                <div class="marker">🏆 أساس المسابقة: أهمية حماية البيانات</div>
                <h3>🔹 لماذا حماية البيانات ضرورة قصوى؟</h3>
                <ul>
                    <li><strong>الخصوصية الشخصية:</strong> حماية المعلومات الحساسة مثل الهوية، البيانات الطبية، والمالية من الوصول غير المصرح به.</li>
                    <li><strong>الامتثال القانوني:</strong> قوانين مثل GDPR، HIPAA، وقانون حماية البيانات في الدول العربية تفرض غرامات ضخمة على التسريبات.</li>
                    <li><strong>استمرارية الأعمال:</strong> تسرب البيانات قد يؤدي إلى خسائر مالية، تدمير السمعة، وفقدان ثقة العملاء.</li>
                    <li><strong>حماية الملكية الفكرية:</strong> سرقة خطط المنتجات أو قواعد العملاء تدمر الميزة التنافسية.</li>
                    <li><strong>الأمن القومي:</strong> الهجمات السيبرانية قد تستهدف بنى تحتية حساسة كالمياه والكهرباء.</li>
                </ul>
                <p>💡 الخلاصة: حماية البيانات ليست رفاهية بل أساس الرقمنة المسؤولة.</p>
            `
        },
        section2: {
            title: "🛡️ طرق حماية البيانات - التركيز على كلمات السر",
            content: `
                <div class="marker">🔐 حماية البيانات: سياسات وتقنيات + أفضل ممارسات كلمات المرور</div>
                <h3>📌 طرق حماية البيانات العامة:</h3>
                <ul>
                    <li>التشفير الشامل (End-to-End Encryption) للبيانات المخزنة والمرسلة.</li>
                    <li>مصادقة متعددة العوامل (MFA) تمنع الاختراق حتى مع تسرب كلمة السر.</li>
                    <li>النسخ الاحتياطي المشفر والمنفصل عن الشبكة.</li>
                    <li>إدارة الوصول المبني على الأدوار (RBAC).</li>
                    <li>تحديث البرامج وأنظمة التشغيل باستمرار لسد الثغرات.</li>
                </ul>
                <h3>🔑 طرق خاصة لحماية كلمات السر (Password Security):</h3>
                <ul>
                    <li><strong>كلمات سر قوية:</strong> طول لا يقل عن 12 حرفًا، تشمل أحرف كبيرة/صغيرة، أرقام، ورموز خاصة.</li>
                    <li><strong>عدم إعادة استخدام كلمة السر:</strong> كلمة فريدة لكل خدمة.</li>
                    <li><strong>استخدام مدير كلمات المرور (مثل Bitwarden، KeePass):</strong> لتوليد وحفظ كلمات معقدة وتشفيرها.</li>
                    <li><strong>تفعيل المصادقة الثنائية (2FA) دائماً.</strong></li>
                    <li><strong>تخزين كلمات السر بتقنية التجزئة (Hashing) مع إضافة ملح (Salt) في قواعد البيانات،</strong> وليس كنص واضح.</li>
                    <li><strong>تغيير الكلمات الافتراضية للأجهزة والأنظمة فوراً.</strong></li>
                </ul>
                <p>✅ تدريب المستخدمين على اكتشاف هجمات التصيد التي تسرق الكلمات السرية.</p>
            `
        },
        section3: {
            title: "⚠️ مشكلات الأمن السيبراني وتوصياته",
            content: `
                <div class="marker">🕸️ أبرز المشكلات + توصيات عملية للتصدي</div>
                <h3>🚨 المشكلات الشائعة:</h3>
                <ul>
                    <li><strong>هجمات الفدية (Ransomware):</strong> تشفير البيانات وطلب فدية.</li>
                    <li><strong>التصيد الاحتيالي (Phishing):</strong> خداع المستخدمين للحصول على بيانات الاعتماد.</li>
                    <li><strong>ثغرات Zero-day:</strong> استغلال نقاط ضعف غير معروفة للمطورين.</li>
                    <li><strong>هجمات حجب الخدمة (DDoS):</strong> تعطيل الخدمات بإغراق الخوادم.</li>
                    <li><strong>التهديدات الداخلية:</strong> موظفون أو مقاولون يسربون بيانات عن عمد أو بغير قصد.</li>
                    <li><strong>ضعف التكوينات الأمنية:</strong> خوادم مكشوفة أو أذونات زائدة.</li>
                </ul>
                <h3>✅ توصيات الأمن السيبراني (Cyber Hygiene):</h3>
                <ul>
                    <li>تطبيق سياسة التحديث الدوري (Patch Management).</li>
                    <li>استخدام جدران الحماية (Firewall) وأنظمة كشف التسلل (IDS/IPS).</li>
                    <li>إجراء نسخ احتياطي متكرر وآمن (3-2-1 backup rule).</li>
                    <li>تفعيل مبدأ الامتياز الأدنى (Least Privilege).</li>
                    <li>إجراء اختبارات الاختراق (Penetration Testing) وتقييم الثغرات.</li>
                    <li>تثقيف المستخدمين بشكل مستمر بمحاكاة هجمات التصيد.</li>
                    <li>تطبيق التشفير على جميع البيانات الحساسة.</li>
                </ul>
            `
        },
        section4: {
            title: "🏭 وسائل الأمن المادية والرقمية",
            content: `
                <div class="marker">🏢 الأمن المادي (المباني، الخوادم) + الأمن الرقمي (البرمجيات والشبكات)</div>
                <h3>🔒 وسائل الأمن المادي:</h3>
                <ul>
                    <li>كاميرات مراقبة (CCTV) ودخول بنظام بطاقات ذكية أو بصمات الأصابع.</li>
                    <li>أقفال آمنة لغرف الخوادم وخزائن التخزين.</li>
                    <li>مراقبة الزوار وسجلات الدخول والخروج.</li>
                    <li>حماية ضد الكوارث الطبيعية (حرائق، فيضانات) وأنظمة إطفاء آلية.</li>
                    <li>تدمير آمن للأقراص والوثائق الورقية الحساسة (ممزق صناعي).</li>
                </ul>
                <h3>💻 وسائل الأمن الرقمية:</h3>
                <ul>
                    <li>جدران الحماية (Next-Gen Firewall) وتصفية المحتوى.</li>
                    <li>برامج مكافحة الفيروسات والـ EDR (الكشف والاستجابة للنقاط الطرفية).</li>
                    <li>تشفير البيانات أثناء التخزين وأثناء النقل (AES-256, TLS 1.3).</li>
                    <li>شبكات خاصة افتراضية (VPN) للاتصال الآمن عن بُعد.</li>
                    <li>أنظمة منع فقدان البيانات (DLP) لمنع تسرب المعلومات.</li>
                    <li>المصادقة متعددة العوامل (MFA) وإدارة الهوية الموحدة (SSO).</li>
                </ul>
                <p>⚙️ التكامل بين الأمن المادي والرقمي يخلق دفاعات متعددة الطبقات (Defense in depth).</p>
            `
        },
        section5: {
            title: "🌍 مفهوم النقل الآمن للبيانات",
            content: `
                <div class="marker">📡 النقل الآمن: ضمان السرية، السلامة، والتوفر أثناء إرسال البيانات عبر الشبكات</div>
                <h3>📖 تعريف النقل الآمن:</h3>
                <p>هو استخدام بروتوكولات وتقنيات تشفير لحماية البيانات أثناء تنقلها من المرسل إلى المستقبل، لمنع التنصت أو التعديل أو انتحال الهوية. يشمل حماية البريد الإلكتروني، الملفات، الاتصالات، وجلسات الويب.</p>
                <h3>🛠️ أبرز تقنيات النقل الآمن:</h3>
                <ul>
                    <li><strong>TLS/SSL:</strong> أساس أمان HTTPS للمواقع والخدمات، يوفر تشفيراً للقنوات.</li>
                    <li><strong>VPN (IPSec أو OpenVPN):</strong> إنشاء نفق مشفر بين نقطتين عبر الإنترنت غير آمن.</li>
                    <li><strong>SFTP / FTPS:</strong> نقل الملفات بشكل آمن بدلاً من FTP العادي.</li>
                    <li><strong>SSH:</strong> للوصول الآمن إلى الخوادم وتنفيذ الأوامر ونقل الملفات.</li>
                    <li><strong>التوقيع الرقمي والهوية:</strong> التحقق من سلامة البيانات ومصدرها عبر الشهادات الرقمية.</li>
                </ul>
                <p>🔔 مثال عملي: عند إرسال بيانات بطاقة ائتمان عبر الإنترنت، بروتوكول TLS يشفر المعلومات بين المتصفح والخادم، فلا يستطيع المخترق قراءتها حتى لو اعترض الحزمة.</p>
            `
        },
        section6: {
            title: "🧮 تطبيق طرق مختلفة من التشفير",
            content: `
                <div class="marker">🔐 التشفير المتماثل، غير المتماثل، التواقيع الرقمية، والتجزئة – مع أمثلة تطبيقية</div>
                <h3>1️⃣ التشفير المتماثل (Symmetric Encryption):</h3>
                <ul><li>مفتاح واحد للتشفير وفك التشفير. أمثلة: AES (المعيار المتقدم)، ChaCha20، DES المهجور.</li><li>تطبيق: تشفير قواعد البيانات، أقراص التخزين (BitLocker، LUKS).</li><li>السرعة عالية لكن مشكلة توزيع المفتاح بأمان.</li></ul>
                <h3>2️⃣ التشفير غير المتماثل (Asymmetric Encryption):</h3>
                <ul><li>زوج مفاتيح: عام (للتشفير) وخاص (لفك التشفير). المثال الشهير: RSA، ECC.</li><li>تطبيق: تبادل المفاتيح في TLS، التوقيعات الرقمية، تشفير البريد الإلكتروني (PGP).</li><li>أبطأ من المتماثل لكنه يحل مشكلة توزيع المفاتيح.</li></ul>
                <h3>3️⃣ التجزئة (Hashing) :</h3>
                <ul><li>دالة أحادية الاتجاه تحول النص إلى قيمة ذات طول ثابت، لا يمكن عكسها. أمثلة: SHA-256، SHA-3.</li><li>تطبيق: تخزين كلمات السر (مع إضافة ملح)، التحقق من سلامة الملفات، التوقيع الرقمي.</li></ul>
                <h3>4️⃣ التوقيع الرقمي (Digital Signature):</h3>
                <ul><li>يعتمد على التشفير غير المتماثل والتجزئة لضمان صحة المصدر وعدم الإنكار.</li><li>تطبيق: تحديثات البرامج الموثقة، المستندات القانونية الإلكترونية، العقود الذكية.</li></ul>
                <h3>📘 مثال تطبيقي شامل:</h3>
                <p>🔹 إرسال رسالة سرية: استخدام تشفير متماثل (AES) لتشفير البيانات نفسها، ثم تشفير مفتاح AES باستخدام RSA (غير متماثل).<br>
                🔹 تخزين كلمة مرور في قاعدة بيانات: تخزين القيمة الناتجة من bcrypt أو Argon2 (خوارزميات تجزئة متخصصة).<br>
                🔹 التأكد من سلامة ملف تم تحميله: حساب قيمة تجزئة (SHA-256) ومقارنتها مع القيمة الأصلية.</p>
            `
        }
    };

    // سجل الأقسام التي تم "الخروج منها" (لإعطاء علامة)
    let completedSections = new Set();

    // عنصر عرض التفاصيل
    const detailsArea = document.getElementById('detailsArea');

    // دالة عرض القسم المحدد مع زر الخروج
    function showSection(sectionId) {
        const data = sectionsData[sectionId];
        if (!data) return;

        // بناء محتوى القسم مع زر خروج مميز
        const detailHTML = `
            <div class="detail-section" id="activeDetailSection">
                <div class="detail-title">${data.title}</div>
                <div class="detail-content">
                    ${data.content}
                </div>
                <div class="exit-zone">
                    <button class="close-detail-btn" onclick="markAndExitSection('${sectionId}')">🚪 خروج من القسم واعتماد العلامة 🏅</button>
                    ${completedSections.has(sectionId) ? '<span style="margin-right:20px; background:#1e6f5c; padding:6px 12px; border-radius:50px; color:white;">✔️ تم إنجاز هذا القسم سابقاً</span>' : '<span style="margin-right:20px; color:#2c5a4b;">⚠️ بعد قراءة الشرح اضغط خروج لتسجيل العلامة</span>'}
                </div>
            </div>
        `;
        detailsArea.innerHTML = detailHTML;
        // تمرير سلس للمنطقة
        detailsArea.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }

    // دالة الخروج من القسم + منح العلامة
    window.markAndExitSection = function(sectionId) {
        if (!completedSections.has(sectionId)) {
            completedSections.add(sectionId);
            // يمكن تخزينها في localStorage إن أردنا استمرار التقدم
            localStorage.setItem('completedSections', JSON.stringify([...completedSections]));
            alert(`✅ ✅ ✅ أحسنت! لقد أنهيت قسم "${sectionsData[sectionId].title}" وحصلت على العلامة الكاملة. يمكنك الانتقال إلى قسم آخر.`);
        } else {
            alert(`ℹ️ هذا القسم سبق أن أنهيته وحصلت على علامته. يمكنك مراجعته لكن العلامة محفوظة.`);
        }

        // تحديث العرض ليعكس حالة الإنجاز في الزر (اختياري إعادة رسم)
        const exitDiv = document.querySelector('#activeDetailSection .exit-zone');
        if (exitDiv) {
            if (completedSections.has(sectionId)) {
                exitDiv.innerHTML = `<button class="close-detail-btn" onclick="markAndExitSection('${sectionId}')">🚪 خروج من القسم واعتماد العلامة 🏅</button>
                                      <span style="margin-right:20px; background:#1e6f5c; padding:6px 12px; border-radius:50px; color:white;">✔️ تم إنجاز هذا القسم (علامة ممنوحة)</span>`;
            } else {
                exitDiv.innerHTML = `<button class="close-detail-btn" onclick="markAndExitSection('${sectionId}')">🚪 خروج من القسم واعتماد العلامة 🏅</button>
                                      <span style="margin-right:20px; color:#2c5a4b;">⚠️ اضغط الخروج لتسجيل العلامة</span>`;
            }
        }
        // إضافة مؤشر في البطاقة نفسها (تحديث النص)
        const card = document.querySelector(`.card[data-section="${sectionId}"] .badge`);
        if(card && completedSections.has(sectionId)) {
            card.innerHTML = '✅ تم الإنجاز ✓';
            card.style.background = '#2a7f6e';
        } else if(card && !completedSections.has(sectionId)){
            card.innerHTML = 'انقر للتفاصيل + خروج للعلامة';
            card.style.background = '#289672';
        }
    };

    // ربط أحداث النقر على البطاقات
    const cards = document.querySelectorAll('.card');
    cards.forEach(card => {
        card.addEventListener('click', (e) => {
            // منع إذا كان النقر على الزر داخل البطاقة (لا مشكلة لكن الأفضل)
            const section = card.getAttribute('data-section');
            if (section && sectionsData[section]) {
                showSection(section);
                // تحديث مظهر البطاقة لعرض الإنجاز بشكل بصري
                const badgeSpan = card.querySelector('.badge');
                if (completedSections.has(section)) {
                    if(badgeSpan) badgeSpan.innerHTML = '✅ تم الإنجاز ✓';
                } else {
                    if(badgeSpan) badgeSpan.innerHTML = '📖 جاري الاطلاع ... اضغط خروج';
                }
            }
        });
    });

    // استعادة الأقسام المنجزة من التخزين المحلي (إن وجد)
    function loadCompletedFromStorage() {
        const stored = localStorage.getItem('completedSections');
        if(stored) {
            try {
                const arr = JSON.parse(stored);
                if(Array.isArray(arr)) {
                    arr.forEach(s => completedSections.add(s));
                }
            } catch(e) {}
        }
        // تحديث واجهة البطاقات لتظهر الأقسام المنجزة
        cards.forEach(card => {
            const sec = card.getAttribute('data-section');
            if(sec && completedSections.has(sec)) {
                const badgeSpan = card.querySelector('.badge');
                if(badgeSpan) {
                    badgeSpan.innerHTML = '✅ تم الإنجاز ✓';
                    badgeSpan.style.background = '#2a7f6e';
                }
            }
        });
    }

    loadCompletedFromStorage();

    // إذا لم يظهر أي قسم بشكل افتراضي يمكن عرض أول قسم تلقائياً؟
    // (اختياري، لكن الأفضل ترك المستخدم يختار)
    // ولتسهيل المسابقة: يمكن عرض رسالة ترحيبية بدلاً من منطقة فارغة
    if(detailsArea.innerHTML === "") {
        detailsArea.innerHTML = `<div style="background:#eef3ef; border-radius: 40px; padding: 25px; text-align:center;">
            <p style="font-size:1.3rem;">✨ اختر أحد الأقسام الستة من الأعلى ✨<br>
            بعد قراءة الشرح الشامل لكل عنوان، اضغط زر "خروج من القسم" لتسجيل إنجازك والحصول على العلامة.</p>
        </div>`;
    }
</script>
</body>
</html>
