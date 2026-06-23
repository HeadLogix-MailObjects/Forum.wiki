<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>USPS Presort Requirements Dashboard</title>
<style>
    body {
        font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        background-color: #f4f6f8;
        margin: 0;
        padding: 20px;
    }
    .container {
        max-width: 1200px;
        margin: 0 auto;
        background: #ffffff;
        border: 2px solid #ccc;
        border-radius: 8px;
        overflow: hidden;
        box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    }
    /* Main Header */
    .header {
        background-color: #0b3d91;
        color: #ffffff;
        text-align: center;
        padding: 20px;
    }
    .header h1 { margin: 0; font-size: 28px; letter-spacing: 1px; text-transform: uppercase; }
    .header h2 { margin: 5px 0 0 0; font-size: 18px; font-weight: 400; color: #e0e0e0; }
    
    /* Sub Header (Target Box) */
    .sub-header {
        display: flex;
        align-items: center;
        padding: 15px 20px;
        border-bottom: 2px solid #ddd;
        background-color: #f9fbff;
    }
    .sub-header .icon {
        font-size: 40px;
        color: #0b3d91;
        margin-right: 20px;
    }
    .sub-header p {
        margin: 0;
        font-size: 15px;
        color: #333;
        flex: 1;
    }
    .sub-header .single-piece-box {
        border: 2px solid #0b3d91;
        border-radius: 6px;
        padding: 10px 15px;
        text-align: center;
        background-color: #fff;
    }
    .single-piece-box strong { color: #d32f2f; display: block; font-size: 14px;}
    .single-piece-box span { font-size: 12px; color: #555; }

    /* Title for Columns */
    .columns-title {
        text-align: center;
        color: #0b3d91;
        font-weight: bold;
        padding: 15px 0 5px 0;
        letter-spacing: 0.5px;
        font-size: 15px;
    }

    /* Main Columns Wrapper */
    .columns-wrapper {
        display: flex;
        padding: 0 15px 15px 15px;
        gap: 15px;
    }

    /* Column Styles */
    .col {
        flex: 1;
        border-radius: 8px;
        display: flex;
        flex-direction: column;
        overflow: hidden;
        border-width: 2px;
        border-style: solid;
    }
    .col-green { border-color: #388e3c; background-color: #f1f8e9; }
    .col-orange { border-color: #f57c00; background-color: #fff3e0; }
    .col-purple { border-color: #7b1fa2; background-color: #f3e5f5; }
    .col-blue { border-color: #0b3d91; background-color: #e3f2fd; flex: 0.7; }

    .col-header {
        color: white;
        text-align: center;
        padding: 12px 5px;
        font-weight: bold;
    }
    .col-green .col-header { background-color: #388e3c; }
    .col-orange .col-header { background-color: #f57c00; }
    .col-purple .col-header { background-color: #7b1fa2; }
    .col-blue .col-header { background-color: #0b3d91; }

    .col-header span { display: block; font-size: 12px; font-weight: normal; margin-top: 3px;}

    .what-to-do {
        text-align: center;
        font-weight: bold;
        color: #d35400;
        margin: 15px 0 5px 0;
        font-size: 13px;
    }

    .envelope-icon {
        font-size: 50px;
        text-align: center;
        margin: 10px 0;
    }
    .col-green .envelope-icon { color: #388e3c; }
    .col-orange .envelope-icon { color: #f57c00; }
    .col-purple .envelope-icon { color: #7b1fa2; }

    .requirements {
        padding: 0 15px 15px 15px;
        flex-grow: 1;
    }
    .req-title {
        color: #388e3c;
        font-weight: bold;
        font-size: 13px;
        margin-bottom: 10px;
    }
    .col-orange .req-title { color: #f57c00; }
    .col-purple .req-title { color: #7b1fa2; }
    .col-blue .req-title { color: #0b3d91; text-align: center;}

    .req-list {
        list-style: none;
        padding: 0;
        margin: 0;
        font-size: 13px;
        color: #333;
    }
    .req-list li {
        position: relative;
        padding-left: 20px;
        margin-bottom: 8px;
        line-height: 1.4;
    }
    .req-list li::before {
        content: '✔';
        position: absolute;
        left: 0;
        color: #388e3c;
        font-weight: bold;
    }
    .col-orange .req-list li::before { color: #f57c00; }
    .col-purple .req-list li::before { content: '⚠️'; color: #7b1fa2; font-size: 11px; top: 2px;}

    .example-box {
        margin: 10px;
        padding: 10px;
        font-size: 12px;
        border-radius: 4px;
        text-align: center;
    }
    .col-green .example-box { background-color: #c8e6c9; color: #1b5e20; }
    .col-orange .example-box { background-color: #ffe0b2; color: #e65100; }
    .col-purple .example-box { background-color: #e1bee7; color: #4a148c; }

    /* Bottom Boxes */
    .bottom-wrapper {
        display: flex;
        padding: 0 15px 15px 15px;
        gap: 15px;
    }
    .bottom-box {
        flex: 1;
        border: 2px solid #0b3d91;
        border-radius: 8px;
        background-color: #f0f8ff;
        overflow: hidden;
    }
    .bottom-header {
        background-color: #0b3d91;
        color: white;
        text-align: center;
        padding: 10px;
        font-weight: bold;
        font-size: 14px;
    }
    .bottom-content {
        padding: 15px;
        font-size: 13px;
    }
    .bottom-content ul { list-style: none; padding: 0; margin: 0; }
    .bottom-content li { margin-bottom: 8px; padding-left: 20px; position: relative;}
    .bottom-content li::before { content: '✔'; position: absolute; left: 0; color: #0b3d91; font-weight: bold;}
    
    .reminders-list li::before { content: '!'; background: #0b3d91; color: white; border-radius: 50%; width: 14px; height: 14px; display: inline-flex; align-items: center; justify-content: center; font-size: 10px; left: 0; top: 2px;}
</style>
</head>
<body>

<div class="container">
    <!-- Header -->
    <div class="header">
        <h1>First-Class Mail Processing Categories</h1>
        <h2>PRESORTING REQUIREMENTS & DATA QUALIFICATIONS – LETTERS & FLATS</h2>
    </div>

    <!-- Sub Header -->
    <div class="sub-header">
        <div class="icon">🎯</div>
        <p><strong>The Presort Pool:</strong> A mailing must contain a minimum of <strong>500 pieces</strong> to qualify for presort processing. Once the minimum volume is met, the software evaluates each mailpiece for Automation eligibility based on CASS and NCOA (Move Update) data quality.</p>
        <div class="single-piece-box">
            <strong>SINGLE-PIECE</strong>
            <span>Volume &lt; 500 Pieces<br>Paid at Full Commercial Rate</span>
        </div>
    </div>

    <div class="columns-title">PRESORT BY DATA QUALITY & MACHINABILITY LEVEL</div>

    <!-- Main Columns -->
    <div class="columns-wrapper">
        
        <!-- Green Column: Automation -->
        <div class="col col-green">
            <div class="col-header">
                AUTOMATION
                <span>(Highest Discount Tier)</span>
            </div>
            <div class="what-to-do">WHAT IT MEANS</div>
            <div class="envelope-icon">✉️</div>
            <div class="requirements">
                <div class="req-title">REQUIREMENTS</div>
                <ul class="req-list">
                    <li><strong>Barcode:</strong> 11-Digit IMb Required (Full Delivery Point Routing).</li>
                    <li><strong>Printed Address:</strong> 5-Digit or 9-Digit ZIP Code on the mailpiece block.</li>
                    <li><strong>Data:</strong> Must pass CASS & NCOA (Move Update) verification.</li>
                    <li><strong>Physical:</strong> All pieces must be 100% Machinable.</li>
                </ul>
            </div>
            <div class="example-box">
                Sorted into 5-Digit, AADC, or Mixed AADC Trays.
            </div>
        </div>

        <!-- Orange Column: Non-Automation -->
        <div class="col col-orange">
            <div class="col-header">
                NON-AUTOMATION
                <span>(Machinable Presort)</span>
            </div>
            <div class="what-to-do">WHAT IT MEANS</div>
            <div class="envelope-icon">✉️</div>
            <div class="requirements">
                <div class="req-title">REQUIREMENTS</div>
                <ul class="req-list">
                    <li><strong>Barcode:</strong> 5-Digit or 9-Digit IMb (or no barcode).</li>
                    <li><strong>Printed Address:</strong> 5-Digit or 9-Digit ZIP Code printed on block.</li>
                    <li><strong>Data:</strong> Lacks full 11-Digit assignment but meets Presort minimums.</li>
                    <li><strong>Physical:</strong> Must be Machinable.</li>
                </ul>
            </div>
            <div class="example-box">
                Receives a lower discount than Automation rates.
            </div>
        </div>

        <!-- Purple Column: Residual -->
        <div class="col col-purple">
            <div class="col-header">
                RESIDUAL / FALLOUT
                <span>(Data Failures in Presort Pool)</span>
            </div>
            <div class="what-to-do">WHAT IT MEANS</div>
            <div class="envelope-icon">🗂️</div>
            <div class="requirements">
                <div class="req-title">REQUIREMENTS</div>
                <ul class="req-list">
                    <li><strong>Origin:</strong> Mailpieces from the 500+ pool that failed CASS/NCOA.</li>
                    <li><strong>Sortation:</strong> No minimum volume required. Do NOT mix with Presort trays.</li>
                    <li><strong>Letters Pricing:</strong> Flat Rate pricing up to 3.5oz.</li>
                    <li><strong>Flats Pricing:</strong> Paid at Commercial Single-Piece exact weight rates.</li>
                </ul>
            </div>
            <div class="example-box">
                Must be placed in a separate tray labeled "WKG / RESIDUAL".
            </div>
        </div>

        <!-- Blue Column: Container Prep -->
        <div class="col col-blue">
            <div class="col-header">
                TRAY PREPARATION
            </div>
            <div class="requirements" style="text-align: center; padding-top: 20px;">
                <p style="font-size: 13px; color: #333;">Use standardized USPS white trays.</p>
                <div style="background: #ccc; border-radius: 4px 4px 15px 15px; padding: 10px; margin: 15px 0;">
                    <div style="display: flex; gap: 5px; justify-content: center;">
                        <span style="background: #388e3c; color: white; padding: 5px 10px; font-size: 10px; border-radius: 3px;">AUTO</span>
                        <span style="background: #f57c00; color: white; padding: 5px 10px; font-size: 10px; border-radius: 3px;">MACH</span>
                    </div>
                </div>
                <p style="font-size: 12px; color: #d32f2f; font-weight: bold;">Never mix Residual mail inside Automation/Presorted trays!</p>
            </div>
        </div>

    </div>

    <!-- Bottom Boxes -->
    <div class="bottom-wrapper">
        <div class="bottom-box">
            <div class="bottom-header">GENERAL REQUIREMENTS & eDoc</div>
            <div class="bottom-content">
                <ul>
                    <li>All mailpiece processing logic is defined by USPS DMM rules.</li>
                    <li><strong>eDoc Submission:</strong> Mail.xml must correctly flag Residual pieces to prevent PostalOne! validation errors.</li>
                    <li>The 11-digit barcode is strictly for OCR Scanners; the human-readable address block only requires 5 or 9 digits.</li>
                    <li>Failure to properly sequester Residual mail can result in Seamless Acceptance Assessment Penalties.</li>
                </ul>
            </div>
        </div>
        <div class="bottom-box">
            <div class="bottom-header">IMPORTANT REMINDERS</div>
            <div class="bottom-content">
                <ul class="reminders-list">
                    <li><strong>Letters vs. Flats:</strong> Residual pricing is only flat-rated for Letters. Flats fall back to exact Single-Piece rates.</li>
                    <li><strong>Mixed AADC is NOT Residual:</strong> A mailpiece with perfect CASS data but no local matches goes to Mixed AADC (Discounted), NOT Residual.</li>
                    <li><strong>NCOA Impact:</strong> Move Update failures are the primary driver of mail dropping into the Residual category in an automated pipeline.</li>
                </ul>
            </div>
        </div>
    </div>
</div>

</body>
</html>