<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Sentinel Simulation Hub - Real Road Routing</title>

  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" />
  <link rel="stylesheet" href="https://unpkg.com/leaflet/dist/leaflet.css" />

  <style>
    :root {
      --bg: #0a0e17;
      --panel: rgba(20, 26, 38, 0.96);
      --primary: #19c2ff;
      --accent: #2ecc71;
      --text: #ffffff;
      --muted: rgba(255,255,255,0.68);
      --warning: #ffa500;
      --danger: #ff4b2b;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: "Kanit", sans-serif;
    }

    html, body {
      height: 100%;
      overflow: hidden;
      background: var(--bg);
      color: var(--text);
    }

    .app {
      display: flex;
      width: 100%;
      height: 100vh;
    }

    .sidebar {
      width: 74px;
      background: rgba(0,0,0,0.6);
      border-right: 1px solid rgba(255,255,255,0.08);
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 16px;
      padding: 14px 0;
    }

    .nav-item {
      width: 46px;
      height: 46px;
      border-radius: 14px;
      display: flex;
      align-items: center;
      justify-content: center;
      color: rgba(255,255,255,0.76);
      cursor: pointer;
      transition: 0.25s;
    }

    .nav-item.active,
    .nav-item:hover {
      background: var(--accent);
      color: #000;
      box-shadow: 0 0 18px rgba(46, 204, 113, 0.35);
    }

    .main-content {
      flex: 1;
      display: grid;
      grid-template-columns: 1fr 340px;
      gap: 18px;
      padding: 16px;
      min-width: 0;
    }

    .viewport-container {
      position: relative;
      min-width: 0;
      overflow: hidden;
      border-radius: 28px;
      border: 1px solid rgba(255,255,255,0.08);
      box-shadow: 0 0 40px rgba(0,0,0,0.35);
      background: #08111f;
    }

    #map {
      width: 100%;
      height: 100%;
      min-height: calc(100vh - 32px);
    }

    .map-overlay-center {
      position: absolute;
      inset: 0;
      z-index: 450;
      display: flex;
      align-items: center;
      justify-content: center;
      pointer-events: none;
      text-align: center;
    }

    .center-box {
      background: rgba(10, 14, 23, 0.3);
      border: 1px solid rgba(255,255,255,0.08);
      backdrop-filter: blur(5px);
      padding: 18px 24px;
      border-radius: 18px;
    }

    .center-box h2 {
      font-size: 30px;
      color: var(--primary);
      letter-spacing: 2px;
      text-shadow: 0 0 14px rgba(25, 194, 255, 0.4);
    }

    .center-box p {
      margin-top: 6px;
      color: rgba(255,255,255,0.78);
      font-size: 15px;
    }

    .map-controls {
      position: absolute;
      left: 18px;
      bottom: 18px;
      z-index: 500;
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
    }

    .ctrl-btn {
      border: 1px solid rgba(255,255,255,0.12);
      background: rgba(15, 20, 32, 0.84);
      color: white;
      padding: 10px 14px;
      border-radius: 12px;
      cursor: pointer;
      transition: 0.25s;
      backdrop-filter: blur(4px);
      font-size: 13px;
    }

    .ctrl-btn:hover {
      background: rgba(25, 194, 255, 0.18);
      transform: translateY(-1px);
    }

    .control-panel {
      background: var(--panel);
      border-radius: 24px;
      border: 1px solid rgba(255,255,255,0.08);
      padding: 18px;
      display: flex;
      flex-direction: column;
      gap: 14px;
      overflow-y: auto;
    }

    .control-panel h2 {
      color: var(--accent);
      font-size: 28px;
    }

    .feature-box {
      background: rgba(255,255,255,0.03);
      border-left: 4px solid var(--accent);
      border-radius: 16px;
      padding: 16px;
    }

    .feature-box h4 {
      font-size: 15px;
      margin-bottom: 8px;
      color: var(--accent);
      text-transform: uppercase;
    }

    .feature-box p {
      color: var(--muted);
      font-size: 13px;
      line-height: 1.5;
      margin-bottom: 10px;
    }

    input[type="range"] {
      width: 100%;
      accent-color: var(--accent);
      margin: 10px 0;
    }

    select {
      width: 100%;
      background: #111827;
      color: #fff;
      border: 1px solid #333;
      border-radius: 10px;
      padding: 10px;
      margin-bottom: 10px;
      outline: none;
    }

    .btn-action {
      width: 100%;
      background: linear-gradient(45deg, var(--primary), var(--accent));
      color: #000;
      border: none;
      font-weight: 700;
      padding: 13px;
      border-radius: 12px;
      cursor: pointer;
      transition: 0.25s;
    }

    .btn-action:hover {
      transform: scale(1.02);
      box-shadow: 0 0 18px rgba(46,204,113,0.28);
    }

    .water-meter {
      height: 10px;
      background: #222;
      border-radius: 999px;
      overflow: hidden;
      margin-top: 8px;
    }

    .water-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, #19c2ff, #2ecc71);
      transition: 0.25s;
    }

    .status-row {
      display: flex;
      justify-content: space-between;
      margin-top: 6px;
      font-size: 13px;
    }

    .route-info {
      font-size: 13px;
      color: var(--muted);
      line-height: 1.55;
      white-space: pre-line;
    }

    .step-list {
      margin-top: 8px;
      max-height: 190px;
      overflow-y: auto;
      padding-right: 4px;
    }

    .step-item {
      background: rgba(255,255,255,0.035);
      border-radius: 10px;
      padding: 8px 10px;
      margin-bottom: 8px;
      font-size: 12px;
      line-height: 1.45;
      color: #e8f0ff;
    }

    .leaflet-popup-content-wrapper,
    .leaflet-popup-tip {
      background: #101826;
      color: white;
    }

    .leaflet-control-attribution {
      font-size: 10px;
    }

    @media (max-width: 1100px) {
      .main-content {
        grid-template-columns: 1fr;
      }

      .control-panel {
        max-height: 40vh;
      }

      #map {
        min-height: 58vh;
      }
    }
  </style>
</head>
<body>
  <div class="app">
    <nav class="sidebar">
      <div class="nav-item" onclick="goToHub()" title="กลับหน้าหลัก"><i class="fas fa-house"></i></div>
      <div class="nav-item" onclick="goToMap()" title="ไปยังแผนที่"><i class="fas fa-map-location-dot"></i></div>
      <div class="nav-item" onclick="goToAnalysis()" title="ไปยังหน้าวิเคราะห์"><i class="fas fa-chart-pie"></i></div>
      <div class="nav-item active" onclick="startFullSimulation(); setActiveIcon(this)" title="เริ่มจำลอง"><i class="fas fa-flask"></i></div>
    </nav>

    <div class="main-content">
      <div class="viewport-container">
        <div id="map"></div>

        <div class="map-overlay-center">
          <div class="center-box">
            <h2 id="status-text">READY TO SIMULATE</h2>
            <p id="sub-status">Thailand Real Road Routing Demo</p>
          </div>
        </div>

        <div class="map-controls">
          <button class="ctrl-btn" onclick="toggleFloodLayer()">
            <i class="fas fa-water"></i> Flood Layer
          </button>
          <button class="ctrl-btn" onclick="calculateRoute()">
            <i class="fas fa-route"></i> Safe Road Route
          </button>
          <button class="ctrl-btn" onclick="resetMapView()">
            <i class="fas fa-rotate-left"></i> Reset View
          </button>
        </div>
      </div>

      <div class="control-panel">
        <h2>SIMULATION</h2>

        <div class="feature-box">
          <h4>Province Selector</h4>
          <p>เลือกจังหวัดเพื่อให้ระบบแสดงเส้นทางอพยพบนถนนจริงไปยังจุดปลอดภัยตัวอย่าง</p>
          <select id="provinceSelect"></select>
        </div>

        <div class="feature-box">
          <h4>Flood Time-Lapse</h4>
          <p>จำลองระดับน้ำ 0 - 5 เมตร เพื่อขยายขอบเขตพื้นที่เสี่ยงบนแผนที่</p>
          <input type="range" id="waterLevel" min="0" max="500" value="0" oninput="runSim()" />
          <div class="water-meter">
            <div id="water-fill" class="water-fill"></div>
          </div>
          <div class="status-row">
            <span>Level: <span id="level-val">0.0</span> m</span>
            <span id="risk-msg" style="color:#2ecc71;">NORMAL</span>
          </div>
        </div>

        <div class="feature-box" style="border-left-color: var(--primary);">
          <h4>Real Road Route</h4>
          <p>เส้นทางนี้จะวิ่งตามถนนจริง ไม่ลากเส้นตรงแล้ว</p>
          <button class="btn-action" onclick="calculateRoute()">CALCULATE SAFE ROUTE</button>
          <div id="routeInfo" class="route-info" style="margin-top:10px;">ยังไม่มีการคำนวณเส้นทาง</div>
        </div>

        <div class="feature-box" style="border-left-color:#ffa500;">
          <h4>Route Steps</h4>
          <p>แสดงคำอธิบายแต่ละช่วงทางแบบคร่าว ๆ จากระบบ route engine</p>
          <div id="stepsContainer" class="step-list"></div>
        </div>

        <button class="btn-action" onclick="startFullSimulation()">RUN FULL SIMULATION</button>
      </div>
    </div>
  </div>

  <script src="https://unpkg.com/leaflet/dist/leaflet.js"></script>

  <script>
    let map;
    let floodCircle = null;
    let floodLayerVisible = false;
    let routeLine = null;
    let simulationInterval = null;
    let startMarker = null;
    let safeMarker = null;

    const provinces = {
      "กรุงเทพมหานคร": { center: [13.7563, 100.5018], safe: [13.7990, 100.5740], flood: [13.7440, 100.5160], zoom: 11 },
      "กระบี่": { center: [8.0863, 98.9063], safe: [8.1200, 98.9500], flood: [8.0700, 98.9000], zoom: 11 },
      "กาญจนบุรี": { center: [14.0227, 99.5328], safe: [14.0500, 99.5800], flood: [14.0100, 99.5200], zoom: 11 },
      "กาฬสินธุ์": { center: [16.4322,103.5061], safe: [16.4700, 103.5500], flood: [16.4200, 103.5000], zoom: 11 },
      "กำแพงเพชร": { center: [16.4828, 99.5227], safe: [16.5200, 99.5600], flood: [16.4700, 99.5100], zoom: 11 },
      "ขอนแก่น": { center: [16.4419, 102.8350], safe: [16.4750, 102.8800], flood: [16.4300, 102.8400], zoom: 11 },
      "จันทบุรี": { center: [12.6112, 102.1038], safe: [12.6400, 102.1500], flood: [12.6000, 102.0900], zoom: 11 },
      "ฉะเชิงเทรา": { center: [13.6904, 101.0779], safe: [13.7300, 101.1200], flood: [13.6800, 101.0700], zoom: 11 },
      "ชลบุรี": { center: [13.3611, 100.9847], safe: [13.3900, 101.0300], flood: [13.3500, 100.9800], zoom: 11 },
      "ชัยนาท": { center: [15.1851, 100.1251], safe: [15.2200, 100.1700], flood: [15.1700, 100.1100], zoom: 11 },
      "ชัยภูมิ": { center: [15.8068, 102.0315], safe: [15.8400, 102.0800], flood: [15.7900, 102.0200], zoom: 11 },
      "ชุมพร": { center: [10.4930, 99.1800], safe: [10.5300, 99.2200], flood: [10.4800, 99.1700], zoom: 11 },
      "เชียงราย": { center: [19.9105, 99.8406], safe: [19.9500, 99.8900], flood: [19.9000, 99.8300], zoom: 11 },
      "เชียงใหม่": { center: [18.7883, 98.9853], safe: [18.8200, 99.0300], flood: [18.7800, 98.9900], zoom: 11 },
      "ตรัง": { center: [7.5563, 99.6114], safe: [7.5900, 99.6500], flood: [7.5400, 99.6000], zoom: 11 },
      "ตราด": { center: [12.2428, 102.5175], safe: [12.2800, 102.5600], flood: [12.2300, 102.5100], zoom: 11 },
      "ตาก": { center: [16.8839, 99.1258], safe: [16.9200, 99.1700], flood: [16.8700, 99.1100], zoom: 11 },
      "นครนายก": { center: [14.2046, 101.2120], safe: [14.2400, 101.2600], flood: [14.1900, 101.2000], zoom: 11 },
      "นครปฐม": { center: [13.8199, 100.0622], safe: [13.8600, 100.1100], flood: [13.8100, 100.0500], zoom: 11 },
      "นครพนม": { center: [17.3920, 104.7696], safe: [17.4300, 104.8100], flood: [17.3800, 104.7600], zoom: 11 },
      "นครราชสีมา": { center: [14.9799, 102.0977], safe: [15.0200, 102.1500], flood: [14.9700, 102.0900], zoom: 11 },
      "นครศรีธรรมราช": { center: [8.4304, 99.9631], safe: [8.4700, 100.0100], flood: [8.4200, 99.9500], zoom: 11 },
      "นครสวรรค์": { center: [15.6930, 100.1226], safe: [15.7300, 100.1700], flood: [15.6800, 100.1100], zoom: 11 },
      "นนทบุรี": { center: [13.8591, 100.5217], safe: [13.9000, 100.5700], flood: [13.8500, 100.5100], zoom: 11 },
      "นราธิวาส": { center: [6.4264, 101.8253], safe: [6.4600, 101.8700], flood: [6.4100, 101.8100], zoom: 11 },
      "น่าน": { center: [18.7838, 100.7789], safe: [18.8200, 100.8300], flood: [18.7700, 100.7700], zoom: 11 },
      "บึงกาฬ": { center: [18.3609, 103.6464], safe: [18.4000, 103.6900], flood: [18.3500, 103.6400], zoom: 11 },
      "บุรีรัมย์": { center: [14.9930, 103.1029], safe: [15.0300, 103.1500], flood: [14.9800, 103.0900], zoom: 11 },
      "ปทุมธานี": { center: [14.0208, 100.5250], safe: [14.0600, 100.5700], flood: [14.0100, 100.5100], zoom: 11 },
      "ประจวบคีรีขันธ์": { center: [11.8124, 99.7973], safe: [11.8500, 99.8400], flood: [11.8000, 99.7900], zoom: 11 },
      "ปราจีนบุรี": { center: [14.0509, 101.3727], safe: [14.0900, 101.4200], flood: [14.0400, 101.3600], zoom: 11 },
      "ปัตตานี": { center: [6.8695, 101.2505], safe: [6.9000, 101.2900], flood: [6.8600, 101.2400], zoom: 11 },
      "พระนครศรีอยุธยา": { center: [14.3532, 100.5689], safe: [14.3900, 100.6200], flood: [14.3400, 100.5600], zoom: 11 },
      "พะเยา": { center: [19.1665, 99.9026], safe: [19.2000, 99.9500], flood: [19.1500, 99.8900], zoom: 11 },
      "พังงา": { center: [8.4501, 98.5255], safe: [8.4900, 98.5700], flood: [8.4400, 98.5100], zoom: 11 },
      "พัทลุง": { center: [7.6167, 100.0740], safe: [7.6500, 100.1200], flood: [7.6000, 100.0600], zoom: 11 },
      "พิจิตร": { center: [16.4418, 100.3488], safe: [16.4800, 100.3900], flood: [16.4300, 100.3400], zoom: 11 },
      "พิษณุโลก": { center: [16.8211, 100.2659], safe: [16.8600, 100.3100], flood: [16.8100, 100.2500], zoom: 11 },
      "เพชรบุรี": { center: [13.1111, 99.9391], safe: [13.1500, 99.9800], flood: [13.1000, 99.9300], zoom: 11 },
      "เพชรบูรณ์": { center: [16.4190, 101.1606], safe: [16.4600, 101.2100], flood: [16.4100, 101.1500], zoom: 11 },
      "แพร่": { center: [18.1446, 100.1403], safe: [18.1800, 100.1900], flood: [18.1300, 100.1300], zoom: 11 },
      "ภูเก็ต": { center: [7.8804, 98.3923], safe: [7.9200, 98.4400], flood: [7.8700, 98.3800], zoom: 11 },
      "มหาสารคาม": { center: [16.1851, 103.3026], safe: [16.2200, 103.3500], flood: [16.1700, 103.2900], zoom: 11 },
      "มุกดาหาร": { center: [16.5424, 104.7209], safe: [16.5800, 104.7700], flood: [16.5300, 104.7100], zoom: 11 },
      "แม่ฮ่องสอน": { center: [19.3020, 97.9654], safe: [19.3400, 98.0100], flood: [19.2900, 97.9500], zoom: 11 },
      "ยโสธร": { center: [15.7941, 104.1451], safe: [15.8300, 104.1900], flood: [15.7800, 104.1300], zoom: 11 },
      "ยะลา": { center: [6.5411, 101.2804], safe: [6.5800, 101.3300], flood: [6.5300, 101.2700], zoom: 11 },
      "ร้อยเอ็ด": { center: [16.0538, 103.6520], safe: [16.0900, 103.7000], flood: [16.0400, 103.6400], zoom: 11 },
      "ระนอง": { center: [9.9529, 98.6085], safe: [9.9900, 98.6500], flood: [9.9400, 98.6000], zoom: 11 },
      "ระยอง": { center: [12.6814, 101.2816], safe: [12.7200, 101.3300], flood: [12.6700, 101.2700], zoom: 11 },
      "ราชบุรี": { center: [13.5283, 99.8134], safe: [13.5700, 99.8600], flood: [13.5200, 99.8000], zoom: 11 },
      "ลพบุรี": { center: [14.7995, 100.6534], safe: [14.8400, 100.7000], flood: [14.7900, 100.6400], zoom: 11 },
      "ลำปาง": { center: [18.2888, 99.4908], safe: [18.3300, 99.5400], flood: [18.2800, 99.4800], zoom: 11 },
      "ลำพูน": { center: [18.5743, 99.0087], safe: [18.6100, 99.0500], flood: [18.5600, 98.9900], zoom: 11 },
      "เลย": { center: [17.4860, 101.7223], safe: [17.5200, 101.7700], flood: [17.4700, 101.7100], zoom: 11 },
      "ศรีสะเกษ": { center: [15.1186, 104.3220], safe: [15.1600, 104.3700], flood: [15.1100, 104.3100], zoom: 11 },
      "สกลนคร": { center: [17.1546, 104.1348], safe: [17.1900, 104.1800], flood: [17.1400, 104.1200], zoom: 11 },
      "สงขลา": { center: [7.1897, 100.5951], safe: [7.2300, 100.6400], flood: [7.1800, 100.5800], zoom: 11 },
      "สตูล": { center: [6.6238, 100.0674], safe: [6.6600, 100.1100], flood: [6.6100, 100.0500], zoom: 11 },
      "สมุทรปราการ": { center: [13.5991, 100.5998], safe: [13.6400, 100.6500], flood: [13.5900, 100.5900], zoom: 11 },
      "สมุทรสงคราม": { center: [13.4140, 100.0023], safe: [13.4500, 100.0500], flood: [13.4000, 99.9900], zoom: 11 },
      "สมุทรสาคร": { center: [13.5475, 100.2744], safe: [13.5900, 100.3200], flood: [13.5400, 100.2600], zoom: 11 },
      "สระแก้ว": { center: [13.8240, 102.0646], safe: [13.8600, 102.1100], flood: [13.8100, 102.0500], zoom: 11 },
      "สระบุรี": { center: [14.5289, 100.9101], safe: [14.5700, 100.9600], flood: [14.5200, 100.9000], zoom: 11 },
      "สิงห์บุรี": { center: [14.8878, 100.4046], safe: [14.9200, 100.4500], flood: [14.8700, 100.3900], zoom: 11 },
      "สุโขทัย": { center: [17.0061, 99.8230], safe: [17.0400, 99.8700], flood: [16.9900, 99.8100], zoom: 11 },
      "สุพรรณบุรี": { center: [14.4745, 100.1177], safe: [14.5100, 100.1600], flood: [14.4600, 100.1000], zoom: 11 },
      "สุราษฎร์ธานี": { center: [9.1382, 99.3215], safe: [9.1800, 99.3700], flood: [9.1200, 99.3100], zoom: 11 },
      "สุรินทร์": { center: [14.8820, 103.4937], safe: [14.9200, 103.5400], flood: [14.8700, 103.4800], zoom: 11 },
      "หนองคาย": { center: [17.8783, 102.7413], safe: [17.9200, 102.7900], flood: [17.8600, 102.7300], zoom: 11 },
      "หนองบัวลำภู": { center: [17.2042, 102.4260], safe: [17.2400, 102.4700], flood: [17.1900, 102.4100], zoom: 11 },
      "อ่างทอง": { center: [14.5896, 100.4550], safe: [14.6200, 100.5000], flood: [14.5700, 100.4400], zoom: 11 },
      "อุดรธานี": { center: [17.4138, 102.7870], safe: [17.4500, 102.8400], flood: [17.4000, 102.7700], zoom: 11 },
      "อุตรดิตถ์": { center: [17.6201, 100.0993], safe: [17.6600, 100.1500], flood: [17.6100, 100.0900], zoom: 11 },
      "อุทัยธานี": { center: [15.3794, 100.0246], safe: [15.4200, 100.0700], flood: [15.3700, 100.0100], zoom: 11 },
      "อุบลราชธานี": { center: [15.2447, 104.8473], safe: [15.2900, 104.9000], flood: [15.2300, 104.8300], zoom: 11 },
      "อำนาจเจริญ": { center: [15.8657, 104.6258], safe: [15.9000, 104.6700], flood: [15.8500, 104.6100], zoom: 11 }
    };

    function populateProvinceSelect() {
      const select = document.getElementById("provinceSelect");
      const names = Object.keys(provinces).sort((a, b) => a.localeCompare(b, "th"));
      names.forEach(name => {
        const option = document.createElement("option");
        option.value = name;
        option.textContent = name;
        select.appendChild(option);
      });
      select.value = "กรุงเทพมหานคร";
      select.addEventListener("change", onProvinceChange);
    }

    function initMap() {
      map = L.map("map", { zoomControl: true }).setView([15.87, 100.9925], 6);

      L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", {
        maxZoom: 19,
        attribution: "&copy; OpenStreetMap contributors"
      }).addTo(map);

      onProvinceChange();
    }

    function getSelectedProvinceName() {
      return document.getElementById("provinceSelect").value;
    }

    function getSelectedProvinceData() {
      return provinces[getSelectedProvinceName()];
    }

    function onProvinceChange() {
      const data = getSelectedProvinceData();
      clearRoute();
      clearFloodOnly();
      map.flyTo(data.center, data.zoom);
      addProvinceMarkers();
      updateRouteInfo("เลือกจังหวัดแล้ว กด CALCULATE SAFE ROUTE เพื่อคำนวณเส้นทางถนนจริง");
      clearSteps();
      document.getElementById("status-text").innerText = "READY TO SIMULATE";
      document.getElementById("status-text").style.color = "#19c2ff";
      document.getElementById("sub-status").innerText = getSelectedProvinceName() + " Real Road Routing Demo";
      }

    function addProvinceMarkers() {
      const data = getSelectedProvinceData();

      if (startMarker) map.removeLayer(startMarker);
      if (safeMarker) map.removeLayer(safeMarker);

      startMarker = L.marker(data.center).addTo(map).bindPopup("จุดเริ่มต้น: " + getSelectedProvinceName());
      safeMarker = L.marker(data.safe).addTo(map).bindPopup("จุดปลอดภัยตัวอย่าง");
    }

    function clearRoute() {
      if (routeLine) {
        map.removeLayer(routeLine);
        routeLine = null;
      }
      if (startMarker) {
        map.removeLayer(startMarker);
        startMarker = null;
      }
      if (safeMarker) {
        map.removeLayer(safeMarker);
        safeMarker = null;
      }
    }

    function clearFloodOnly() {
      if (floodCircle) {
        map.removeLayer(floodCircle);
        floodCircle = null;
      }
      floodLayerVisible = false;
    }

    function resetMapView() {
      clearRoute();
      clearFloodOnly();
      clearSteps();
      document.getElementById("waterLevel").value = 0;
      runSim();
      updateRouteInfo("รีเซ็ตแล้ว");
      document.getElementById("status-text").innerText = "READY TO SIMULATE";
      document.getElementById("status-text").style.color = "#19c2ff";
      document.getElementById("sub-status").innerText = "Thailand Real Road Routing Demo";
      map.flyTo([15.87, 100.9925], 6);
      setTimeout(() => onProvinceChange(), 600);
    }

    function runSim() {
      const val = Number(document.getElementById("waterLevel").value);
      const meters = (val / 100).toFixed(1);

      document.getElementById("level-val").innerText = meters;
      document.getElementById("water-fill").style.width = (val / 5) + "%";

      const statusText = document.getElementById("status-text");
      const riskMsg = document.getElementById("risk-msg");

      if (meters > 3.0) {
        statusText.innerText = "CRITICAL FLOODING";
        statusText.style.color = "#ff4b2b";
        riskMsg.innerText = "DANGER";
        riskMsg.style.color = "#ff4b2b";
      } else if (meters > 1.5) {
        statusText.innerText = "FLOOD WARNING";
        statusText.style.color = "#ffa500";
        riskMsg.innerText = "WARNING";
        riskMsg.style.color = "#ffa500";
      } else {
        statusText.innerText = "READY TO SIMULATE";
        statusText.style.color = "#19c2ff";
        riskMsg.innerText = "NORMAL";
        riskMsg.style.color = "#2ecc71";
      }

      if (floodCircle && floodLayerVisible) {
        floodCircle.setRadius(val * 10 + 200);
      }
    }

    function toggleFloodLayer() {
      const data = getSelectedProvinceData();
      const val = Number(document.getElementById("waterLevel").value);

      if (!floodLayerVisible) {
        floodCircle = L.circle(data.flood, {
          radius: val * 10 + 200,
          color: "#19c2ff",
          weight: 2,
          fillColor: "#19c2ff",
          fillOpacity: 0.22
        }).addTo(map);
        floodLayerVisible = true;
        map.flyTo(data.flood, data.zoom);
      } else {
        clearFloodOnly();
      }
    }

    function updateRouteInfo(text) {
      document.getElementById("routeInfo").innerText = text;
    }

    function clearSteps() {
      document.getElementById("stepsContainer").innerHTML = "";
    }

    function renderSteps(steps) {
      const container = document.getElementById("stepsContainer");
      container.innerHTML = "";

      if (!steps || !steps.length) {
        container.innerHTML = '<div class="step-item">ไม่มีรายละเอียดช่วงทาง</div>';
        return;
      }

      steps.slice(0, 12).forEach((step, index) => {
        const distanceKm = (step.distance / 1000).toFixed(2);
        const name = step.name && step.name.trim() ? step.name : "ถนน/ทางเชื่อม";
        const maneuver = step.maneuver?.instruction || step.maneuver?.type || "เดินทางต่อ";
        const div = document.createElement("div");
        div.className = "step-item";
        div.textContent = (index + 1) + ". " + maneuver + " • " + name + " • " + distanceKm + " km";
        container.appendChild(div);
      });
    }

    async function calculateRoute() {
      const provinceName = getSelectedProvinceName();
      const data = getSelectedProvinceData();

      clearRoute();
      addProvinceMarkers();
      clearSteps();

      updateRouteInfo("กำลังคำนวณเส้นทางถนนจริง...");

      const startLat = data.center[0];
      const startLng = data.center[1];
      const safeLat = data.safe[0];
      const safeLng = data.safe[1];

      const url = `https://router.project-osrm.org/route/v1/driving/${startLng},${startLat};${safeLng},${safeLat}?overview=full&geometries=geojson&steps=true`;
      try {
        const response = await fetch(url);
        const result = await response.json();

        if (!result.routes || !result.routes.length) {
          updateRouteInfo("ไม่พบเส้นทางถนนสำหรับจังหวัดนี้");
          return;
        }

        const route = result.routes[0];
        const coords = route.geometry.coordinates.map(coord => [coord[1], coord[0]]);

        routeLine = L.polyline(coords, {
          color: "#2ecc71",
          weight: 6,
          opacity: 0.9
        }).addTo(map);

        map.fitBounds(routeLine.getBounds(), { padding: [40, 40] });

        const distanceKm = (route.distance / 1000).toFixed(2);
        const durationMin = Math.ceil(route.duration / 60);

        updateRouteInfo(
          `จังหวัด: ${provinceName}
ระยะทางถนนจริง: ${distanceKm} km
เวลาประมาณ: ${durationMin} นาที
ปลายทาง: จุดปลอดภัยตัวอย่าง`
        );

        const steps = route.legs?.[0]?.steps || [];
        renderSteps(steps);

        startMarker.bindPopup("จุดเริ่มต้น: " + provinceName).openPopup();
        safeMarker.bindPopup("จุดปลอดภัยตัวอย่าง").openPopup();

      } catch (error) {
        console.error(error);
        updateRouteInfo("เกิดข้อผิดพลาดในการดึงเส้นทาง อาจเป็นเพราะอินเทอร์เน็ตหรือ route service ไม่ตอบสนอง");
      }
    }

    function startFullSimulation() {
      clearInterval(simulationInterval);
      document.getElementById("waterLevel").value = 0;
      runSim();

      const data = getSelectedProvinceData();
      map.flyTo(data.center, data.zoom);

      if (!floodLayerVisible) {
        toggleFloodLayer();
      }

      let i = 0;
      simulationInterval = setInterval(async () => {
        i += 10;
        document.getElementById("waterLevel").value = i;
        runSim();

        if (i >= 400) {
          clearInterval(simulationInterval);
          await calculateRoute();
        }
      }, 150);
    }

    function setActiveIcon(el) {
      document.querySelectorAll('.nav-item').forEach(item => item.classList.remove('active'));
      el.classList.add('active');
    }

    function goToHub() {
      location.href = 'น้ำท่วม1.html';
    }

    function goToMap() {
      location.href = 'map.html';
    }

    function goToAnalysis() {
      location.href = 'analysis.html';
    }

    populateProvinceSelect();
    initMap();
    runSim();
  </script>
</body>
</html>
