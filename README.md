<!doctype html>
<html lang="th">
<head>
  <meta charset="utf-8">
<!-- This site is hosted on Netlify. Anyone can build and deploy a site
     like this one for free: https://netlify.new/?utm_campaign=loops&utm_source=ai-legible&utm_medium=owned&utm_content=comment&utm_id=48ed6a6e-d186-46c1-a63f-086e5c3249dc
     Netlify hosting facts for this site: static/SSR served via Netlify Edge. -->
<meta property="og:image" content="https://check-in-system-75dacb.netlify.app/.netlify/og-image/991342a5de8ef459858ed1a4d7108612.jpg">
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="630">

  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#17120f">
  <title>S.O.S. Coffee Room — ระบบบันทึกเวลาเข้า–ออกงาน</title>
  <meta name="description" content="ระบบบันทึกเวลาเข้า–ออกงานสำหรับทีม S.O.S. Coffee Room พร้อมรูปถ่ายและพิกัด GPS">
  <meta name="siteName" content="S.O.S. Coffee Room Attendance">
  <meta name="siteDescription" content="ระบบบันทึกเวลาเข้า–ออกงานสำหรับทีม S.O.S. Coffee Room พร้อมรูปถ่ายและพิกัด GPS">
  <meta property="og:site_name" content="S.O.S. Coffee Room Attendance">
  <meta property="og:title" content="S.O.S. Coffee Room — ระบบบันทึกเวลาเข้า–ออกงาน">
  <meta property="og:description" content="บันทึกเวลาเข้า–ออกงานสำหรับทีม S.O.S. Coffee Room พร้อมรูปถ่ายและพิกัด GPS">
  <link rel="icon" href="/assets/coffee.svg" type="image/svg+xml">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@600;700&family=Prompt:wght@400;500;600;700&display=swap">
  <link rel="stylesheet" href="/styles.css">
  <script type="module" src="/attendance.js"></script>
</head>
<body>
  <svg class="svg-defs" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
    <symbol id="i-coffee" viewBox="0 0 24 24"><path d="M4 10h12v5a4 4 0 0 1-4 4H8a4 4 0 0 1-4-4ZM16 11h2a2 2 0 1 1 0 4h-2M3 22h15M8 3v3m4-4v4"/></symbol>
    <symbol id="i-clock" viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2"/></symbol>
    <symbol id="i-user" viewBox="0 0 24 24"><circle cx="12" cy="8" r="3"/><path d="M5 20v-1a7 5 0 0 1 14 0v1"/></symbol>
    <symbol id="i-id" viewBox="0 0 24 24"><rect x="3" y="5" width="18" height="14" rx="2"/><circle cx="8" cy="10" r="1.5"/><path d="M5.5 15c0-2 5-2 5 0M14 10h4m-4 4h4"/></symbol>
    <symbol id="i-camera" viewBox="0 0 24 24"><path d="M4 7h4l2-3h4l2 3h4a1 1 0 0 1 1 1v11a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1V8a1 1 0 0 1 1-1Z"/><circle cx="12" cy="13" r="4"/></symbol>
    <symbol id="i-pin" viewBox="0 0 24 24"><path d="M19 10c0 5-7 10-7 10S5 15 5 10a7 7 0 1 1 14 0Z"/><circle cx="12" cy="10" r="2"/></symbol>
    <symbol id="i-check" viewBox="0 0 24 24"><path d="m5 12 5 5 9-10"/></symbol>
    <symbol id="i-shield" viewBox="0 0 24 24"><path d="M12 22s7-3 7-8V5l-7-3-7 3v9c0 5 7 8 7 8Z"/><path d="m9 12 2 2 4-4"/></symbol>
    <symbol id="i-arrow" viewBox="0 0 24 24"><path d="M4 12h15m-6-6 6 6-6 6"/></symbol>
    <symbol id="i-back" viewBox="0 0 24 24"><path d="M20 12H5m6-6-6 6 6 6"/></symbol>
    <symbol id="i-refresh" viewBox="0 0 24 24"><path d="M19 8a8 8 0 1 0 .7 6M19 3v5h-5"/></symbol>
    <symbol id="i-external" viewBox="0 0 24 24"><path d="M13 5h6v6m0-6-8 8m7 1v4a1 1 0 0 1-1 1H6a1 1 0 0 1-1-1V7a1 1 0 0 1 1-1h4"/></symbol>
  </svg>
  <header class="topbar">
    <div class="shell topbar-inner">
      <div class="brand">
        <span class="brand-mark"><svg class="icon" aria-hidden="true"><use href="#i-coffee"/></svg></span>
        <div><span class="brand-name">S.O.S. COFFEE ROOM</span><span class="brand-sub">SPECIALTY COFFEE &amp; SLOW BAR</span></div>
      </div>
      <div class="clock" aria-label="เวลาประเทศไทย">
        <svg class="icon" aria-hidden="true"><use href="#i-clock"/></svg>
        <div><time id="clockTime" class="clock-time">--:--:--</time><span id="clockDate" class="clock-date">เวลาประเทศไทย</span></div>
      </div>
    </div>
  </header>

  <main class="shell">
    <section class="hero" aria-labelledby="page-title">
      <div class="hero-copy">
        <div class="eyebrow"><span></span> STAFF ATTENDANCE</div>
        <h1 id="page-title">ระบบบันทึกเวลา<br><em>เข้า–ออกงาน</em></h1>
        <p>บันทึกเวลาเข้างานและออกงานสำหรับทีม S.O.S. Coffee Room</p>
      </div>
      <span class="hero-caption">NAKHON PHANOM, THAILAND</span>
    </section>

    <nav class="progress" aria-label="ขั้นตอนการบันทึกเวลา">
      <ol>
        <li class="current" aria-current="step"><span class="marker">01</span><span>ข้อมูลพนักงาน</span></li>
        <li><span class="marker">02</span><span>ถ่ายรูป</span></li>
        <li><span class="marker">03</span><span>ยืนยันพิกัด</span></li>
        <li><span class="marker">04</span><span>ผลการบันทึก</span></li>
      </ol>
    </nav>

    <div class="workspace">
      <div class="panel">
        <section id="step1" aria-labelledby="step1Title">
          <div class="panel-heading">
            <span class="tile"><svg class="icon" aria-hidden="true"><use href="#i-user"/></svg></span>
            <div><p class="step-label">ขั้นตอนที่ 01</p><h2 id="step1Title" tabindex="-1">ข้อมูลพนักงาน</h2></div>
          </div>
          <p class="intro">พิมพ์รหัสพนักงานเพื่อเติมชื่ออัตโนมัติ หรือกรอกชื่อ–นามสกุลเองได้</p>
          <form id="employeeForm" novalidate>
            <div class="fields">
              <div class="field"><label for="employeeId">รหัสพนักงาน <span>*</span></label><div class="input-wrap"><svg class="icon" aria-hidden="true"><use href="#i-id"/></svg><input id="employeeId" placeholder="เช่น 0004" maxlength="24" autocomplete="off" spellcheck="false" autocapitalize="characters" required></div></div>
              <div class="field"><label for="employeeName">ชื่อ–นามสกุล <span>*</span></label><div class="input-wrap"><svg class="icon" aria-hidden="true"><use href="#i-user"/></svg><input id="employeeName" placeholder="เช่น สมชาย ใจดี" maxlength="100" autocomplete="off" required></div></div>
            </div>
            <p id="employeeLookupStatus" class="lookup-status" role="status"></p>
            <p id="employeeError" class="notice error" role="alert" hidden></p>
            <button class="button primary wide" type="submit">ดำเนินการต่อ <svg class="icon" aria-hidden="true"><use href="#i-arrow"/></svg></button>
          </form>
        </section>

        <section id="step2" aria-labelledby="step2Title" hidden>
          <div class="panel-heading">
            <span class="tile"><svg class="icon" aria-hidden="true"><use href="#i-camera"/></svg></span>
            <div><p class="step-label">ขั้นตอนที่ 02</p><h2 id="step2Title" tabindex="-1">ถ่ายรูปใบหน้า</h2></div>
          </div>
          <p class="intro">จัดใบหน้าให้อยู่ตรงกลางภาพและอยู่ในจุดที่แสงเพียงพอ</p>
          <div class="camera-stage">
            <div id="cameraPlaceholder"><span class="tile"><svg class="icon" aria-hidden="true"><use href="#i-camera"/></svg></span><p>เปิดกล้องเพื่อถ่ายรูป</p></div>
            <video id="cameraVideo" playsinline muted autoplay hidden aria-label="ภาพจากกล้อง"></video>
            <img id="photoPreview" alt="ตัวอย่างรูปถ่ายสำหรับบันทึกเวลา" hidden>
          </div>
          <input id="cameraFile" type="file" accept="image/*" capture="user" hidden>
          <p id="cameraError" class="notice error" role="alert" hidden></p>
          <div class="action-row">
            <button class="button primary" id="startCamera">เปิดกล้อง <svg class="icon" aria-hidden="true"><use href="#i-camera"/></svg></button>
            <button class="button primary" id="capturePhoto" hidden>ถ่ายรูป <svg class="icon" aria-hidden="true"><use href="#i-camera"/></svg></button>
            <button class="button quiet" id="retakePhoto" hidden>ถ่ายใหม่ <svg class="icon" aria-hidden="true"><use href="#i-refresh"/></svg></button>
            <button class="button primary" id="continuePhoto" hidden>ใช้รูปนี้ <svg class="icon" aria-hidden="true"><use href="#i-arrow"/></svg></button>
          </div>
          <button class="button text-button" id="backEmployee"><svg class="icon" aria-hidden="true"><use href="#i-back"/></svg> ย้อนกลับ</button>
        </section>

        <section id="step3" aria-labelledby="step3Title" hidden>
          <div class="panel-heading">
            <span class="tile"><svg class="icon" aria-hidden="true"><use href="#i-pin"/></svg></span>
            <div><p class="step-label">ขั้นตอนที่ 03</p><h2 id="step3Title" tabindex="-1">ยืนยันพิกัดและบันทึกเวลา</h2></div>
          </div>
          <p class="intro">ตรวจสอบรูปถ่ายและพิกัดก่อนเลือกเข้างานหรือออกงาน</p>
          <div class="review">
            <img id="reviewPhoto" alt="รูปถ่ายพนักงาน">
            <div><strong id="reviewName"></strong><span id="reviewId"></span></div>
          </div>
          <div class="location">
            <div class="location-row"><p id="locationStatus" role="status"></p><button class="button small quiet" id="retryLocation"><svg class="icon" aria-hidden="true"><use href="#i-refresh"/></svg> ลองใหม่</button></div>
            <dl id="coordinates" hidden><div><dt>Latitude</dt><dd id="latitude"></dd></div><div><dt>Longitude</dt><dd id="longitude"></dd></div><div><dt>ความแม่นยำ</dt><dd id="accuracy"></dd></div></dl>
            <a id="mapLink" target="_blank" rel="noopener noreferrer" hidden>เปิดแผนที่ <svg class="icon" aria-hidden="true"><use href="#i-external"/></svg></a>
          </div>
          <div class="action-row">
            <button class="button check-in" id="checkIn" disabled><svg class="icon" aria-hidden="true"><use href="#i-arrow"/></svg> เข้างาน</button>
            <button class="button check-out" id="checkOut" disabled><svg class="icon" aria-hidden="true"><use href="#i-back"/></svg> ออกงาน</button>
          </div>
          <button class="button text-button" id="backPhoto"><svg class="icon" aria-hidden="true"><use href="#i-back"/></svg> ย้อนกลับไปดูรูป</button>
        </section>

        <section id="step4" aria-labelledby="step4Title" hidden>
          <div class="panel-heading">
            <span class="tile"><svg class="icon" aria-hidden="true"><use href="#i-check"/></svg></span>
            <div><p class="step-label">ขั้นตอนที่ 04</p><h2 id="step4Title" tabindex="-1">ผลการบันทึก</h2></div>
          </div>
          <div class="result" role="status">
            <div id="spinner" class="spinner" aria-hidden="true" hidden></div>
            <h3 id="resultTitle"></h3>
            <p id="resultText"></p>
            <p id="resultReference" class="reference" hidden></p>
          </div>
          <button class="button primary wide" id="retrySave" hidden>ลองส่งข้อมูลเดิมอีกครั้ง <svg class="icon" aria-hidden="true"><use href="#i-refresh"/></svg></button>
          <button class="button quiet wide" id="reset" hidden>กลับหน้าแรก <svg class="icon" aria-hidden="true"><use href="#i-arrow"/></svg></button>
        </section>
      </div>

      <aside aria-labelledby="guideTitle" class="side-panel">
        <h2 id="guideTitle">ก่อนเริ่มบันทึก</h2>
        <ul class="guide">
          <li><span class="guide-icon"><svg class="icon" aria-hidden="true"><use href="#i-camera"/></svg></span><div><strong>อนุญาตใช้กล้อง</strong><p>สำหรับถ่ายรูปประกอบการลงเวลา</p></div></li>
          <li><span class="guide-icon"><svg class="icon" aria-hidden="true"><use href="#i-pin"/></svg></span><div><strong>เปิดตำแหน่งที่ตั้ง</strong><p>สำหรับระบุพิกัดที่ลงเวลา</p></div></li>
        </ul>
        <div class="privacy"><svg class="icon" aria-hidden="true"><use href="#i-shield"/></svg><p>รูปถ่ายและพิกัดจะถูกส่งไปยัง Google Sheets เพื่อใช้เป็นหลักฐานการลงเวลา</p></div>
      </aside>
    </div>

    <footer class="footer"><span>S.O.S. COFFEE ROOM</span><span>ระบบบันทึกเวลาสำหรับพนักงาน <b aria-hidden="true">·</b> เวลาไทย (UTC+7)</span></footer>
  </main>
</body>
</html>
<script async src="/.netlify/scripts/hud?variant=public" data-nf-variant="public" data-netlify-site-id="48ed6a6e-d186-46c1-a63f-086e5c3249dc" data-app-host="app.netlify.com" data-account-tier="free"></script>
