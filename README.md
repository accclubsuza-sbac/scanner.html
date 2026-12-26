
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>SUZA SBAC | Secure QR Scanner</title>
  <script src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>
  <style>
    body{margin:0;padding:22px;font-family:Arial,sans-serif;background:#f3f6fa;color:#24364b}
    .card{max-width:560px;margin:25px auto;background:#fff;padding:24px;border-radius:14px;border:1px solid #e1e7ef;box-shadow:0 8px 28px #10254412}
    h2{color:#102544;margin-top:0}
    p{font-size:14px;line-height:1.6}
    button{border:0;border-radius:8px;padding:12px 16px;margin:5px 4px 5px 0;background:#102544;color:#fff;font-weight:bold;cursor:pointer}
    button.secondary{background:#d6ad45;color:#102544}
    button:disabled{opacity:.5;cursor:not-allowed}
    #reader{width:100%;margin-top:18px}
    #message{padding:12px;border-radius:8px;background:#eef3f8;min-height:24px;white-space:pre-wrap;overflow-wrap:anywhere}
    input[type=file]{display:block;margin:12px 0}
    .small{font-size:12px;color:#68788c}
  </style>
</head>
<body>
  <main class="card">
    <h2>SUZA SBAC — Permanent QR Scanner</h2>
    <p>Use this page to scan a permanent SBAC member QR code. Only the opaque QR token will be returned to the authorized SBAC dashboard.</p>

    <div id="message" aria-live="polite">Preparing secure scanner…</div>

    <p>
      <button id="startBtn" type="button">Start Camera</button>
      <button id="stopBtn" class="secondary" type="button" disabled>Stop Camera</button>
    </p>

    <div id="reader"></div>

    <hr>

    <label for="qrPhoto"><b>Scan QR from a photo</b></label>
    <input id="qrPhoto" type="file" accept="image/*">
    <button id="photoBtn" type="button" class="secondary">Scan Photo</button>

    <p class="small">This page does not access the SBAC database and does not receive your dashboard login session.</p>
  </main>

<script>
(function(){
  "use strict";

  const GITHUB_ORIGIN = "https://accclubsuza-sbac.github.io";
  const params = new URLSearchParams(location.search);
  const nonce = params.get("nonce") || "";
  const returnOrigin = params.get("returnOrigin") || "";

  const message = document.getElementById("message");
  const startBtn = document.getElementById("startBtn");
  const stopBtn = document.getElementById("stopBtn");
  const photoBtn = document.getElementById("photoBtn");
  const photoInput = document.getElementById("qrPhoto");

  let scanner = null;
  let sending = false;

  function setMessage(text){
    message.textContent = text;
  }

  function validReturnOrigin(value){
    try{
      const u = new URL(value);
      if(u.protocol !== "https:") return false;

      return (
        u.hostname === "script.google.com" ||
        u.hostname.endsWith(".googleusercontent.com")
      );
    }catch(e){
      return false;
    }
  }

  function validToken(value){
    return /^[a-f0-9]{64}$/i.test(String(value || "").trim());
  }

  function sendToken(raw){
    if(sending) return;

    const qrToken = String(raw || "").trim();

    if(!validToken(qrToken)){
      setMessage("QR format is not recognized. Scan an official SBAC permanent QR.");
      return;
    }

    if(!window.opener || window.opener.closed){
      setMessage("The SBAC dashboard window is unavailable. Close this page and start the scanner from the dashboard again.");
      return;
    }

    if(!nonce || !validReturnOrigin(returnOrigin)){
      setMessage("The scanner launch could not be authenticated. Reopen it from the official SBAC dashboard.");
      return;
    }

    sending = true;
    setMessage("QR scanned. Returning the token to the SBAC dashboard…");

    try{
      window.opener.postMessage({
        type: "SBAC_QR_SCAN_RESULT",
        nonce: nonce,
        qrToken: qrToken
      }, returnOrigin);

      stopCamera().finally(function(){
        setTimeout(function(){
          window.close();
          setMessage("Token sent. You may close this tab if it remains open.");
        }, 350);
      });
    }catch(e){
      sending = false;
      setMessage("Unable to return the QR token to the dashboard.");
    }
  }

  async function stopCamera(){
    if(!scanner) return;

    const current = scanner;
    scanner = null;

    try{
      if(current.isScanning) await current.stop();
      await current.clear();
    }catch(e){
      console.warn("SBAC scanner stop:", e);
    }

    stopBtn.disabled = true;
  }

  async function startCamera(){
    if(scanner) await stopCamera();

    if(!window.isSecureContext){
      setMessage("Camera access requires HTTPS.");
      return;
    }

    if(!window.Html5Qrcode){
      setMessage("QR library did not load. Check your internet connection and reload this page.");
      return;
    }

    try{
      scanner = new Html5Qrcode("reader");
      setMessage("Requesting camera permission…");

      await scanner.start(
        {facingMode:"environment"},
        {
          fps:10,
          qrbox:{width:250,height:250},
          aspectRatio:1
        },
        function(decodedText){
          sendToken(decodedText);
        },
        function(){
          // Ignore normal frames without a QR code.
        }
      );

      stopBtn.disabled = false;
      setMessage("Camera active. Point it at an SBAC permanent QR code.");
    }catch(e){
      scanner = null;
      console.error(e);
      setMessage("Unable to start camera: " + (e.message || String(e)));
    }
  }

  async function scanPhoto(){
    const file = photoInput.files && photoInput.files[0];

    if(!file){
      setMessage("Choose a QR photo first.");
      return;
    }

    if(!window.Html5Qrcode){
      setMessage("QR library is unavailable. Reload the page.");
      return;
    }

    try{
      if(scanner) await stopCamera();

      scanner = new Html5Qrcode("reader");
      setMessage("Reading QR photo…");

      const decoded = await scanner.scanFile(file, true);
      sendToken(decoded);
    }catch(e){
      console.error(e);
      setMessage("Could not read a valid QR code from this photo.");
      if(scanner) await stopCamera();
    }
  }

  startBtn.addEventListener("click", startCamera);
  stopBtn.addEventListener("click", function(){
    stopCamera();
    setMessage("Camera stopped.");
  });
  photoBtn.addEventListener("click", scanPhoto);

  if(!nonce || !validReturnOrigin(returnOrigin)){
    startBtn.disabled = true;
    photoBtn.disabled = true;
    setMessage("Open this scanner from the official SBAC dashboard. Direct access is not authorized.");
  }else if(!window.opener){
    startBtn.disabled = true;
    photoBtn.disabled = true;
    setMessage("No dashboard connection was detected. Close this tab and reopen the scanner from the dashboard.");
  }else{
    setMessage("Scanner ready. Start the camera when you are ready.");
  }

  window.addEventListener("beforeunload", function(){
    if(scanner && scanner.isScanning){
      scanner.stop().catch(function(){});
    }
  });
})();
</script>
</body>
</html>
