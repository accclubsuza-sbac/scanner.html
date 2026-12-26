<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#102544">
  <title>SUZA SBAC | Live QR Scanner</title>

  <script src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>

  <style>
    :root {
      --navy: #102544;
      --navy2: #18385f;
      --gold: #d5ad55;
      --bg: #f3f6fa;
      --white: #fff;
      --text: #172b45;
      --muted: #6b7c91;
      --danger: #b42318;
      --success: #16834a;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      background: var(--bg);
      color: var(--text);
      font-family: Arial, sans-serif;
      padding: 20px;
    }

    .container {
      max-width: 520px;
      margin: 25px auto;
      background: var(--white);
      border-radius: 18px;
      overflow: hidden;
      box-shadow: 0 8px 30px rgba(16,37,68,.12);
    }

    .header {
      background: var(--navy);
      color: white;
      text-align: center;
      padding: 25px 18px;
      border-bottom: 4px solid var(--gold);
    }

    .header h2 {
      margin: 0 0 8px;
      font-size: 21px;
    }

    .header p {
      margin: 0;
      font-size: 13px;
      color: #dce5f0;
    }

    .content { padding: 20px; }

    #reader {
      width: 100%;
      overflow: hidden;
      border-radius: 12px;
      background: #101820;
    }

    .message {
      margin-top: 15px;
      padding: 12px;
      border-radius: 9px;
      background: #edf2f7;
      color: var(--text);
      font-size: 14px;
      line-height: 1.5;
      overflow-wrap: anywhere;
    }

    .message.error {
      background: #fff0ef;
      color: var(--danger);
    }

    .message.success {
      background: #eaf8ef;
      color: var(--success);
    }

    button {
      width: 100%;
      border: 0;
      border-radius: 9px;
      padding: 14px;
      font-size: 15px;
      font-weight: bold;
      cursor: pointer;
      margin-top: 12px;
    }

    #startBtn {
      background: var(--navy);
      color: white;
    }

    #stopBtn {
      background: #e8edf3;
      color: var(--navy);
    }

    button:disabled {
      opacity: .5;
      cursor: not-allowed;
    }

    .privacy {
      text-align: center;
      color: var(--muted);
      font-size: 12px;
      line-height: 1.6;
      margin-top: 17px;
    }
  </style>
</head>

<body>
  <main class="container">
    <header class="header">
      <h2>SUZA SBAC</h2>
      <p>Official Live QR Attendance Scanner</p>
    </header>

    <section class="content">
      <div id="reader"></div>

      <div id="message" class="message">
        Ready to scan. Press Start Camera.
      </div>

      <button id="startBtn" type="button">Start Camera</button>
      <button id="stopBtn" type="button" disabled>Stop Camera</button>

      <p class="privacy">
        This scanner reads an opaque QR token only.
        It does not access membership records, accounts or databases.
      </p>
    </section>
  </main>

<script>
(() => {
  "use strict";

  const params = new URLSearchParams(location.search);
  const returnOrigin = params.get("returnOrigin");

  const message = document.getElementById("message");
  const startBtn = document.getElementById("startBtn");
  const stopBtn = document.getElementById("stopBtn");

  let scanner = null;
  let scanning = false;
  let completed = false;

  function showMessage(text, type) {
    message.textContent = text;
    message.className = "message" + (type ? " " + type : "");
  }

  function validReturnOrigin(value) {
    try {
      const url = new URL(value);
      return url.protocol === "https:" &&
        (url.hostname === "script.google.com" ||
         url.hostname.endsWith(".googleusercontent.com"));
    } catch (e) {
      return false;
    }
  }

  function validToken(value) {
    return typeof value === "string" &&
      /^[a-fA-F0-9]{64}$/.test(value.trim());
  }

  async function stopCamera() {
    if (scanner && scanning) {
      try {
        await scanner.stop();
      } catch (e) {
        console.warn("Camera stop:", e);
      }
    }

    scanning = false;
    stopBtn.disabled = true;
    startBtn.disabled = false;
  }

  async function onScanSuccess(decodedText) {
    if (completed) return;

    const token = String(decodedText || "").trim();

    if (!validToken(token)) {
      showMessage(
        "QR detected, but it is not a valid SBAC QR token.",
        "error"
      );
      return;
    }

    if (!window.opener || window.opener.closed) {
      showMessage("The original dashboard is no longer available.", "error");
      return;
    }

    if (!validReturnOrigin(returnOrigin)) {
      showMessage("Invalid dashboard return address.", "error");
      return;
    }

    completed = true;
    showMessage("QR scanned. Sending token to dashboard...", "success");

    await stopCamera();

    try {
      window.opener.postMessage({
        type: "SBAC_QR_SCAN_RESULT",
        token: token
      }, returnOrigin);

      showMessage("Token sent. Closing scanner...", "success");

      setTimeout(() => window.close(), 700);
    } catch (error) {
      completed = false;
      showMessage("Could not send token to dashboard.", "error");
    }
  }

  async function startCamera() {
    if (scanning || completed) return;

    if (!window.isSecureContext || !navigator.mediaDevices?.getUserMedia) {
      showMessage(
        "Camera requires a secure HTTPS connection and browser support.",
        "error"
      );
      return;
    }

    if (!window.opener || window.opener.closed) {
      showMessage("Open this scanner from the SBAC dashboard.", "error");
      return;
    }

    if (!validReturnOrigin(returnOrigin)) {
      showMessage("Invalid dashboard return address.", "error");
      return;
    }

    if (typeof Html5Qrcode === "undefined") {
      showMessage("QR scanning library could not be loaded.", "error");
      return;
    }

    startBtn.disabled = true;
    showMessage("Requesting camera permission...");

    try {
      scanner = new Html5Qrcode("reader");

      await scanner.start(
        { facingMode: "environment" },
        {
          fps: 10,
          qrbox: { width: 250, height: 250 },
          aspectRatio: 1
        },
        onScanSuccess,
        () => {}
      );

      scanning = true;
      stopBtn.disabled = false;
      showMessage("Camera active. Point it at an SBAC QR code.", "success");

    } catch (error) {
      scanner = null;
      scanning = false;
      startBtn.disabled = false;
      stopBtn.disabled = true;

      showMessage(
        "Camera could not start: " +
        (error && error.message ? error.message : String(error)),
        "error"
      );
    }
  }

  startBtn.addEventListener("click", startCamera);

  stopBtn.addEventListener("click", async () => {
    await stopCamera();
    showMessage("Camera stopped.");
  });

  window.addEventListener("beforeunload", () => {
    if (scanner && scanning) scanner.stop().catch(() => {});
  });
})();
</script>
</body>
</html>
