# DrWalls
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>esp-csi1 — كشف الحركة بالواي فاي عبر ESP32</title>
    <meta name="description"
          content="ثبّت مشروع esp-csi1 على شريحة ESP32 مباشرة من المتصفح. كشف الحركة عبر Wi-Fi CSI بدون كاميرات أو حساسات إضافية.">

    <script
        type="module"
        src="https://unpkg.com/esp-web-tools@10/dist/web/install-button.js?module">
    </script>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            min-height: 100vh;
            background:
                radial-gradient(circle at top, #202020 0%, #0b0b0b 42%, #050505 100%);
            color: #fff;
            font-family: "Segoe UI", Tahoma, Arial, sans-serif;
            direction: rtl;
            text-align: center;
            padding: 40px 20px;
        }

        .container {
            width: 100%;
            max-width: 720px;
            margin: auto;
            text-align: center;
        }

        .brand {
            color: #ff8a00;
            font-size: 14px;
            font-weight: bold;
            letter-spacing: 1px;
            margin-bottom: 12px;
        }

        h1 {
            margin: 0;
            font-size: clamp(42px, 8vw, 68px);
            letter-spacing: 0;
        }

        .subtitle {
            color: #ff8a00;
            font-size: 21px;
            font-weight: bold;
            margin-top: 8px;
        }

        .description {
            max-width: 580px;
            margin: 24px auto 0;
            color: #aaa;
            font-size: 17px;
            line-height: 1.8;
        }

        .card {
            margin-top: 38px;
            padding: 32px;
            background: rgba(255,255,255,0.045);
            border: 1px solid #292929;
            border-radius: 18px;
        }

        .card h2 {
            margin: 0 0 8px;
            font-size: 23px;
        }

        .card p {
            color: #888;
            line-height: 1.7;
            margin-bottom: 25px;
        }

        esp-web-install-button {
            display: block;
            margin: 20px auto;
        }

        .requirements {
            margin-top: 18px;
            color: #666;
            font-size: 12px;
            line-height: 1.8;
        }

        .steps {
            margin-top: 42px;
            text-align: right;
        }

        .steps h2 {
            text-align: center;
            margin-bottom: 25px;
        }

        .step {
            display: flex;
            align-items: flex-start;
            gap: 16px;
            margin: 18px 0;
            padding: 18px;
            border: 1px solid #222;
            border-radius: 12px;
            background: #0d0d0d;
        }

        .number {
            min-width: 34px;
            height: 34px;
            border-radius: 50%;
            background: #ff8a00;
            color: #000;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
        }

        .step strong {
            display: block;
            margin-bottom: 5px;
        }

        .step span {
            color: #888;
            font-size: 14px;
            line-height: 1.6;
        }

        .warning {
            margin-top: 35px;
            padding: 18px;
            border: 1px solid #493119;
            background: #171009;
            border-radius: 12px;
            color: #c99a64;
            font-size: 13px;
            line-height: 1.7;
        }

        code {
            color: #ff9d2e;
            direction: ltr;
            unicode-bidi: embed;
        }

        .footer {
            margin-top: 55px;
            color: #555;
            font-size: 12px;
            line-height: 1.9;
        }

        .footer strong {
            color: #777;
        }

        @media (max-width: 600px) {
            body {
                padding: 30px 16px;
            }

            .card {
                padding: 24px 16px;
            }
        }
    </style>
</head>

<body>

<div class="container">

    <div class="brand">مشروع blaletodrageneto-ui</div>

    <h1>esp-csi1</h1>

    <div class="subtitle">
        كشف الحركة بالواي فاي عبر Wi-Fi CSI
    </div>

    <div class="description">
        حوّل شريحة ESP32 إلى مستشعر حركة يعتمد على إشارات الواي فاي المنتشرة في المكان.
        <br>
        بدون كاميرا. بدون حساس حركة PIR. وبدون أي قطع استشعار إضافية.
    </div>

    <div class="card">
        <h2>تثبيت esp-csi1</h2>

        <p>
            وصّل شريحة ESP32 بالكمبيوتر عبر كابل USB وثبّت البرنامج
            مباشرة من المتصفح.
        </p>

        <esp-web-install-button manifest="manifest.json">
        </esp-web-install-button>

        <div class="requirements">
            يتطلب شريحة ESP32 متوافقة ومتصفحاً يدعم Web Serial مثل Google Chrome أو Microsoft Edge على الكمبيوتر.
        </div>
    </div>

    <div class="steps">

        <h2>بعد التثبيت</h2>

        <div class="step">
            <div class="number">1</div>
            <div>
                <strong>الاتصال بشبكة الإعداد</strong>
                <span>
                    بعد التثبيت، تنشئ شريحة ESP32 شبكة واي فاي مؤقتة خاصة بها.
                </span>
            </div>
        </div>

        <div class="step">
            <div class="number">2</div>
            <div>
                <strong>إعداد الواي فاي</strong>
                <span>
                    ستفتح صفحة الإعداد تلقائياً؛ اختر شبكة الواي فاي المنزلية وأدخل كلمة المرور.
                </span>
            </div>
        </div>

        <div class="step">
            <div class="number">3</div>
            <div>
                <strong>فتح رادار CSI</strong>
                <span>
                    بعد الاتصال بالشبكة، افتح
                    <code>http://drwalls.local</code>
                    من أي جهاز متصل على نفس الشبكة.
                </span>
            </div>
        </div>

        <div class="step">
            <div class="number">4</div>
            <div>
                <strong>تحرّك واختبر</strong>
                <span>
                    يحلّل النظام التغيرات في بيانات Wi-Fi CSI ويعرض حالة رصد الحركة مباشرة.
                </span>
            </div>
        </div>

    </div>

    <div class="warning">
        هذا المشروع تجريبي لصنّاع المحتوى والتقنية. قد تختلف دقة كشف الحركة حسب مكان وضع ESP32 وموقع الراوتر وتصميم الغرفة والتداخلات اللاسلكية والبيئة المحيطة.
    </div>

    <div class="footer">
        صُنع بحب لصنّاع المشاريع التقنية
        <br>
        <strong>blaletodrageneto-ui</strong>
        <br><br>
        مبني على تقنية Espressif ESP-CSI.
    </div>

</div>

</body>
</html>
