# internship
Internship verification Palak Khandelwal
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Internship Verification | Govindam Enterprises</title>
    <style>
        :root {
            --primary-color: #2c3e50;
            --gold: #c5a059;
            --border-color: #e0e0e0;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f4f7f6;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
        }

        .certificate-container {
            background-color: white;
            padding: 50px;
            width: 800px;
            position: relative;
            border: 15px solid var(--primary-color);
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            text-align: center;
        }

        .certificate-container::before {
            content: '';
            position: absolute;
            top: 10px; bottom: 10px; left: 10px; right: 10px;
            border: 2px solid var(--gold);
            pointer-events: none;
        }

        .logo {
            font-size: 24px;
            font-weight: bold;
            color: var(--primary-color);
            margin-bottom: 20px;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        h1 {
            font-size: 48px;
            color: var(--primary-color);
            margin: 10px 0;
            font-family: 'Georgia', serif;
        }

        .subtitle {
            font-size: 18px;
            color: #666;
            margin-bottom: 40px;
        }

        .recipient-name {
            font-size: 32px;
            font-weight: bold;
            color: var(--gold);
            border-bottom: 2px solid #eee;
            display: inline-block;
            padding: 0 50px;
            margin: 20px 0;
        }

        .details {
            font-size: 18px;
            line-height: 1.6;
            color: #444;
            max-width: 600px;
            margin: 0 auto 40px;
        }

        .verification-info {
            display: flex;
            justify-content: space-around;
            margin-top: 50px;
            border-top: 1px solid #eee;
            padding-top: 30px;
        }

        .info-block {
            text-align: center;
        }

        .label {
            display: block;
            font-size: 12px;
            text-transform: uppercase;
            color: #999;
            margin-bottom: 5px;
        }

        .value {
            font-weight: 600;
            color: var(--primary-color);
        }

        .seal {
            width: 100px;
            height: 100px;
            background: var(--gold);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
            font-size: 12px;
            margin: 20px auto;
            border: 4px double white;
            box-shadow: 0 0 0 5px var(--gold);
        }
    </style>
</head>
<body>

    <div class="certificate-container">
        <div class="logo">Govindam Enterprises</div>
        
        <p class="subtitle">This serves to certify that</p>
        
        <div class="recipient-name">Palak Khandelwal</div>
        
        <div class="details">
            has successfully completed their <strong>Professional Internship Program</strong>. 
            The candidate has demonstrated exceptional dedication and technical proficiency 
            during their tenure with Govindam Enterprises.
        </div>

        <div class="seal">OFFICIAL<br>VERIFIED</div>

        <div class="verification-info">
            <div class="info-block">
                <span class="label">Certificate ID</span>
                <span class="value">GE-INT-2024-001</span>
            </div>
            <div class="info-block">
                <span class="label">Issue Date</span>
                <span class="value">May 23, 2024</span>
            </div>
            <div class="info-block">
                <span class="label">Authorized By</span>
                <span class="value">Operations Manager</span>
            </div>
        </div>
    </div>

</body>
</html>
