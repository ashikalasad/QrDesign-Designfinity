
<!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>QrDesign</title>

  <!-- Tailwind CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- QR Code Styling Library -->
  <script src="https://cdn.jsdelivr.net/npm/qr-code-styling@1.5.0/lib/qr-code-styling.js"></script>

  <!-- jsPDF for PDF export -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
</head>

<body class="min-h-screen bg-[#042E2C] text-[#E3B872] flex flex-col items-center">
  <!-- Header -->
  <header class="flex items-center space-x-3 mt-6">
     <h1 class="text-4xl font-extrabold tracking-widest">QrDesign-Designfinity</h1>  
  </header>

  <!-- Main -->
  <main class="flex flex-col md:flex-row w-full max-w-6xl mt-8 px-4">
    <!-- Left: Controls -->
    <div class="w-full md:w-1/2 bg-[#063A38] p-6 rounded-2xl shadow-lg">
      <h2 class="text-2xl font-semibold mb-4 text-center">Premium QR Code Generator</h2>

      <label class="block mb-1 font-semibold">Type:</label>
      <select id="qrType" class="w-full p-2 rounded bg-[#042E2C] text-[#E3B872] mb-3">
        <option value="text">Text</option>
        <option value="link">Link</option>
        <option value="wifi">WiFi</option>
        <option value="vcard">vCard</option>
        <option value="whatsapp">WhatsApp</option>
      </select>

      <div id="inputFields"></div>

      <label class="block mt-3 mb-1 font-semibold">QR Color:</label>
      <input type="color" id="qrColor" value="#000000" class="w-full mb-3">

      <label class="block mb-1 font-semibold">Dot Style:</label>
      <select id="dotStyle" class="w-full p-2 rounded bg-[#042E2C] text-[#E3B872] mb-3">
        <option value="square">Square</option>
        <option value="dots">Dots</option>
        <option value="rounded">Rounded</option>
      </select>

      <label class="block mb-1 font-semibold">Corner Style:</label>
      <select id="cornerStyle" class="w-full p-2 rounded bg-[#042E2C] text-[#E3B872] mb-3">
        <option value="square">Square</option>
        <option value="rounded">Rounded</option>
      </select>

      <label class="block mb-1 font-semibold">Frame Style:</label>
      <select id="frameStyle" class="w-full p-2 rounded bg-[#042E2C] text-[#E3B872] mb-3">
        <option value="none">None</option>
        <option value="simple">Simple Border</option>
        <option value="dotted">Dotted Border</option>
        <option value="gradient">Gradient Border</option>
      </select>

      <label class="block mb-1 font-semibold">QR Size (px):</label>
      <input type="number" id="qrSize" value="256" class="w-full p-2 rounded bg-[#042E2C] text-[#E3B872] mb-3">

      <label class="block mb-1 font-semibold">Logo Upload:</label>
      <input type="file" id="logoUpload" accept="image/*" class="w-full mb-3">

      <label class="block mb-1 font-semibold">Logo Size (%):</label>
      <input type="range" id="logoSize" min="10" max="50" value="25" class="w-full mb-3">
    </div>

    <!-- Right: Preview -->
    <div class="w-full md:w-1/2 flex flex-col items-center justify-center mt-8 md:mt-0">
      <div id="qrcode" class="bg-white p-4 rounded-xl"></div>

      <div class="flex space-x-3 mt-4">
        <button onclick="downloadQR('png')" class="bg-[#E3B872] text-[#042E2C] px-3 py-2 rounded">PNG</button>
        <button onclick="downloadQR('svg')" class="bg-[#E3B872] text-[#042E2C] px-3 py-2 rounded">SVG</button>
        <button onclick="downloadQR('pdf')" class="bg-[#E3B872] text-[#042E2C] px-3 py-2 rounded">PDF</button>
      </div>

      <p class="mt-5 text-sm opacity-80">Powered By: Ashik Al Asad</p>
    </div>
  </main>

<script>
  const inputFields = document.getElementById("inputFields");
  const qrcodeContainer = document.getElementById("qrcode");
  let qrCode = null;

  document.getElementById("qrType").addEventListener("change", updateInputFields);

  function updateInputFields() {
    const type = document.getElementById("qrType").value;
    let html = "";

    if (type === "text") html = `<textarea id="qrText" class="w-full p-2 rounded bg-[#042E2C] text-[#E3B872]" placeholder="Enter text"></textarea>`;
    else if (type === "link") html = `<input id="qrText" class="w-full p-2 rounded bg-[#042E2C] text-[#E3B872]" placeholder="https://example.com">`;
    else if (type === "wifi") html = `
      <input id="wifiSsid" class="w-full p-2 rounded bg-[#042E2C] text-[#E3B872]" placeholder="Network SSID" />
      <select id="wifiEnc" class="w-full p-2 rounded bg-[#042E2C] text-[#E3B872]">
        <option value="WPA">WPA/WPA2</option>
        <option value="WEP">WEP</option>
        <option value="nopass">No Password (Open)</option>
      </select>
      <input id="wifiPassword" class="w-full p-2 rounded bg-[#042E2C] text-[#E3B872]" placeholder="Password" />
      <label class="flex items-center gap-2 mt-2">
        <input type="checkbox" id="wifiHidden" class="w-4 h-4" />
        <span>Hidden Network</span>
      </label>
    `;
    else if (type === "vcard") html = `
      <div class="grid grid-cols-2 gap-2">
        <input id="fn" class="p-2 rounded bg-[#042E2C] text-[#E3B872]" placeholder="Full Name" />
        <input id="org" class="p-2 rounded bg-[#042E2C] text-[#E3B872]" placeholder="Organization" />
        <input id="title" class="p-2 rounded bg-[#042E2C] text-[#E3B872]" placeholder="Title" />
        <input id="tel" class="p-2 rounded bg-[#042E2C] text-[#E3B872]" placeholder="Phone" />
        <input id="email" class="p-2 rounded bg-[#042E2C] text-[#E3B872]" placeholder="Email" />
        <input id="adr" class="p-2 rounded bg-[#042E2C] text-[#E3B872]" placeholder="Address" />
        <input id="urlV" class="col-span-2 p-2 rounded bg-[#042E2C] text-[#E3B872]" placeholder="Website (optional)" />
      </div>
      <div id="vcardPreview" class="mt-4 p-3 bg-[#063A38] rounded-xl text-sm border border-[#E3B872]/30"></div>
    `;
    else if (type === "whatsapp") html = `
      <input id="waNumber" class="w-full p-2 rounded bg-[#042E2C] text-[#E3B872] mb-2" placeholder="WhatsApp Number (with country code)">
      <textarea id="waMessage" class="w-full p-2 rounded bg-[#042E2C] text-[#E3B872]" placeholder="Message"></textarea>
    `;

    inputFields.innerHTML = html;
    generateQR();

    document.querySelectorAll("input, select, textarea").forEach(el => {
      el.addEventListener("input", generateQR);
      el.addEventListener("change", generateQR);
    });
  }

  async function generateQR() {
    qrcodeContainer.innerHTML = "";

    const type = document.getElementById("qrType").value;
    const color = document.getElementById("qrColor").value;
    const size = parseInt(document.getElementById("qrSize").value);
    const frame = document.getElementById("frameStyle").value;
    const dotStyle = document.getElementById("dotStyle").value;
    const corner = document.getElementById("cornerStyle").value;
    const logoFile = document.getElementById("logoUpload").files[0];
    const logoSizePercent = parseInt(document.getElementById("logoSize").value);

    let data = "";

    if (type === "text" || type === "link") data = document.getElementById("qrText")?.value || "";
    else if (type === "wifi") {
      const ssid = document.getElementById("wifiSsid")?.value || "";
      const pass = document.getElementById("wifiPassword")?.value || "";
      const enc = document.getElementById("wifiEnc")?.value || "WPA";
      const hidden = document.getElementById("wifiHidden")?.checked ? "true" : "false";
      data = `WIFI:T:${enc};S:${ssid};P:${pass};H:${hidden};;`;
    } 
    else if (type === "vcard") {
      const fn = document.getElementById("fn")?.value || "";
      const org = document.getElementById("org")?.value || "";
      const title = document.getElementById("title")?.value || "";
      const tel = document.getElementById("tel")?.value || "";
      const email = document.getElementById("email")?.value || "";
      const adr = document.getElementById("adr")?.value || "";
      const url = document.getElementById("urlV")?.value || "";

      // Generate vCard text
      data = `BEGIN:VCARD\nVERSION:3.0\nFN:${fn}\nORG:${org}\nTITLE:${title}\nTEL:${tel}\nEMAIL:${email}\nADR:${adr}\nURL:${url}\nEND:VCARD`;

      // 🪄 Live Preview
      const preview = document.getElementById("vcardPreview");
      if (preview) {
        preview.innerHTML = `
          <p><b>${fn}</b> — ${title}</p>
          <p>${org}</p>
          <p>📞 ${tel}</p>
          <p>✉️ ${email}</p>
          <p>🏠 ${adr}</p>
          <p>🌐 ${url}</p>
        `;
      }
    } 
    else if (type === "whatsapp") {
      const num = document.getElementById("waNumber")?.value || "";
      const msg = encodeURIComponent(document.getElementById("waMessage")?.value || "");
      data = `https://wa.me/${num}?text=${msg}`;
    }

    let logoUrl = "";
    if (logoFile) logoUrl = URL.createObjectURL(logoFile);

    qrCode = new QRCodeStyling({
      width: size,
      height: size,
      type: "canvas",
      data: data || " ",
      image: logoUrl || undefined,
      dotsOptions: { color: color, type: dotStyle },
      cornersSquareOptions: { type: corner, color: color },
      imageOptions: { crossOrigin: "anonymous", margin: 2, imageSize: logoSizePercent / 100 },
      backgroundOptions: { color: "#ffffff" }
    });

    qrcodeContainer.style.border = "none";
    qrcodeContainer.style.padding = "10px";

    if (frame !== "none") {
      if (frame === "simple") qrcodeContainer.style.border = `5px solid ${color}`;
      else if (frame === "dotted") qrcodeContainer.style.border = `5px dotted ${color}`;
      else if (frame === "gradient") qrcodeContainer.style.borderImage = `linear-gradient(45deg, ${color}, #ffffff) 1`;
    }

    qrCode.append(qrcodeContainer);
  }
</script>
</body>
</html>
