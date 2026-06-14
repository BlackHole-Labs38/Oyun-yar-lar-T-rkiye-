<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Türkiye Sokak Yarışları & Aksiyon Simülatörü</title>
    <style>
        :root {
            --bg-color: #0b0b0f;
            --panel-bg: #14141c;
            --btn-bg: #232331;
            --accent-red: #ff3b30;
            --accent-blue: #007aff;
            --accent-green: #34c759;
            --accent-purple: #af52de;
            --accent-orange: #ff9f0a;
            --text-color: #f1f1f7;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-color);
            font-family: 'Segoe UI', Roboto, sans-serif;
            margin: 0;
            padding: 10px;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .game-container {
            width: 100%;
            max-width: 600px;
            background: var(--panel-bg);
            border-radius: 16px;
            padding: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.7);
            border: 1px solid #222232;
            box-sizing: border-box;
        }

        h1 {
            font-size: 20px;
            text-align: center;
            text-transform: uppercase;
            color: var(--accent-red);
            margin: 5px 0 15px 0;
            letter-spacing: 1px;
        }

        /* Gösterge Paneli */
        .dashboard {
            background: #000;
            border-radius: 12px;
            padding: 12px;
            border: 1px solid #333;
            margin-bottom: 15px;
        }

        .stats-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 8px;
            font-size: 13px;
        }

        .stat-box {
            background: #0d0d0d;
            padding: 8px;
            border-radius: 6px;
            border-left: 3px solid var(--accent-blue);
        }

        /* Devir Saati */
        .rpm-bar {
            width: 100%;
            background: #222;
            height: 14px;
            border-radius: 7px;
            overflow: hidden;
            margin-top: 5px;
            border: 1px solid #444;
        }
        .rpm-fill {
            width: 12%;
            height: 100%;
            background: linear-gradient(90deg, var(--accent-green), #ffcc00, var(--accent-red));
            transition: width 0.08s ease;
        }

        /* Ekran Logları */
        .screen-logs {
            background: #050508;
            border-radius: 10px;
            padding: 10px;
            height: 130px;
            overflow-y: auto;
            font-family: 'Courier New', monospace;
            font-size: 12px;
            border: 1px solid #222;
            margin-bottom: 15px;
        }
        .log-entry { margin-bottom: 4px; }
        .log-system { color: #8e8e93; }
        .log-error { color: var(--accent-red); font-weight: bold; }
        .log-action { color: var(--accent-green); }
        .log-warning { color: var(--accent-orange); }

        /* Buton Başlıkları ve Izgarası */
        .section-title {
            font-size: 13px;
            font-weight: bold;
            color: #8e8e93;
            margin: 15px 0 8px 0;
            text-transform: uppercase;
            border-bottom: 1px solid #222232;
            padding-bottom: 2px;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 8px;
        }

        .btn {
            background: var(--btn-bg);
            color: white;
            border: none;
            padding: 12px 8px;
            font-size: 12px;
            font-weight: bold;
            border-radius: 8px;
            cursor: pointer;
            transition: transform 0.1s, background 0.2s;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
        }

        .btn:active {
            transform: scale(0.97);
            background: #323246;
        }

        /* Özel Buton Renkleri */
        .btn-drive { background: var(--accent-red); }
        .btn-gear { background: var(--accent-blue); }
        .btn-mafia { background: #3a3a3a; border: 1px solid #555; }
        .btn-clan { background: var(--accent-purple); }
        .btn-tsk { background: #3b4d32; }
        .btn-danger-action { background: var(--accent-orange); color: black; }

        .opt-info {
            text-align: center;
            font-size: 11px;
            color: var(--accent-green);
            margin-bottom: 10px;
        }
    </style>
</head>
<body>

    <div class="game-container">
        <h1>TR SOKAK YARIŞLARI</h1>
        <div class="opt-info">⚡ Mobil Optimizasyon: Aktif (0 Kasma / Maksimum Performans)</div>

        <div class="dashboard">
            <div class="stats-grid">
                <div class="stat-box">📍 Konum: <span id="loc-val">İstanbul Otobanı</span></div>
                <div class="stat-box">🚗 Araç: <span id="car-val">Doğan SLX</span></div>
                <div class="stat-box">💰 Banka Bakiye: <span id="money-val">150,000 ₺</span></div>
                <div class="stat-box">🏠 Mülkler: <span id="property-val">Yok</span></div>
                <div class="stat-box">🚔 Çevirme / Polis: <span id="wanted-val">Temiz</span></div>
                <div class="stat-box">💻 Teknoloji: <span id="tech-val">Akıllı Telefon</span></div>
            </div>
            
            <div style="margin-top: 10px; display: flex; justify-content: space-between; font-size: 12px;">
                <span id="rpm-text">Motor Devri: 1000 RPM</span>
                <span id="speed-text">Hız: 0 km/h</span>
            </div>
            <div class="rpm-bar"><div id="rpm-fill" class="rpm-fill"></div></div>
        </div>

        <div class="section-title">Canlı Akış Penceresi</div>
        <div id="screen-logs" class="screen-logs">
            <div class="log-entry log-system">[SİSTEM]: Türkiye haritası yüklendi. Tüm mekanlar ve birimler hazır.</div>
        </div>

        <div class="section-title">🏎️ Sürüş & Otoban Kontrolleri</div>
        <div class="btn-grid">
            <button class="btn btn-drive" onclick="accelerate()">🔊 GAZA BAS (Kesiciye Sok)</button>
            <button class="btn btn-gear" onclick="shiftGear()">⚙️ VİTES AT (İç Düzen Aktif)</button>
            <button class="btn" onclick="popExhaust()">💥 EGZOZ PATLAT</button>
            <button class="btn btn-danger-action" onclick="makeMistake()">❌ MAKAS AT (Hata Yapma Riski)</button>
        </div>

        <div class="section-title">🏢 Şehir Yapıları & Alışveriş</div>
        <div class="btn-grid">
            <button class="btn" onclick="visitShowroom()">🚗 Araba & Kamyon Galerisi</button>
            <button class="btn" onclick="visitYachtClub()">🛥️ Lüks Yatlar & Jetskiler</button>
            <button class="btn" onclick="visitModCenter()">🔧 Modifiye Merkezi</button>
            <button class="btn" onclick="visitDyno()">📊 Dyno Test Merkezi</button>
            <button class="btn" onclick="visitBank()">🏦 Banka (Soygun & Hesap)</button>
            <button class="btn" onclick="visitMedical()">🏥 Hastane, Eczane & Postane</button>
            <button class="btn" onclick="visitPoliceStation()">👮 Karakol & Yol Çevirmesi</button>
            <button class="btn" onclick="buyTech()">🔌 Teknoloji Mağazası</button>
        </div>

        <div class="section-title">💥 Aşiret, Mafya & Askeri Kuvvetler</div>
        <div class="btn-grid">
            <button class="btn btn-clan" onclick="triggerClanWar()">⚔️ Aşiret & Grup Kavgaları</button>
            <button class="btn btn-mafia" onclick="meetToretto()">🏁 Dominic Toretto & Ünlüler</button>
            <button class="btn btn-danger-action" style="background:#d9381e; color:white;" onclick="useWeapons()">🚀 Ağır Silahlar (Bomba/Roket)</button>
            <button class="btn btn-tsk" onclick="triggerTSK()">🪖 TSK Askeri Müdahale</button>
        </div>
    </div>

    <script {target="executor"}>
        // Oyun Değişkenleri
        let rpm = 1000;
        let speed = 0;
        let money = 150000;
        let currentCar = "Tofaş Doğan SLX";
        let properties = [];
        let techGear = "Akıllı Telefon";
        let wantedLevel = 0;
        let isModified = false;

        // Aşağılayıcı / Sitemkar Asistan Sözleri (Hata Yapınca)
        const toxicInsults = [
            "Lan! Ehliyeti kasaptan mı aldın, o nasıl vites atmak?!",
            "Bak bak, güzelim arabayı bariyere sürttün amatör!",
            "Kardeşim sen bence git PUBG oyna, arabayı bana sal!",
            "Yahu o viraja o hızla girilir mi? Motoru eline alacaksın!",
            "Hata üstüne hata! Senden anca minibüs şoförü olur knk!"
        ];

        const locations = ["İstanbul Otobanı", "Ankara Tünelleri", "Kayseri Melikgazi", "İzmir Körfez Köprüsü", "Muğla Yat Limanı"];

        function log(text, type = "system") {
            const logsDiv = document.getElementById("screen-logs");
            const entry = document.createElement("div");
            entry.className = `log-entry log-${type}`;
            entry.innerText = text;
            logsDiv.appendChild(entry);
            logsDiv.scrollTop = logsDiv.scrollHeight;
        }

        function updateUI() {
            document.getElementById("rpm-text").innerText = `Motor Devri: ${rpm} RPM`;
            document.getElementById("speed-text").innerText = `Hız: ${speed} km/h`;
            document.getElementById("money-val").innerText = `${money.toLocaleString()} ₺`;
            document.getElementById("car-val").innerText = currentCar;
            document.getElementById("tech-val").innerText = techGear;
            document.getElementById("property-val").innerText = properties.length > 0 ? properties.join(", ") : "Yok";
            document.getElementById("wanted-val").innerText = wantedLevel === 0 ? "Temiz" : "🚨 ".repeat(wantedLevel);
            
            let rpmPercent = (rpm / 8000) * 100;
            document.getElementById("rpm-fill").style.width = `${rpmPercent}%`;
        }

        // SÜRÜŞ FONKSİYONLARI
        function accelerate() {
            if (rpm < 7500) {
                rpm += 1500;
                speed += isModified ? 35 : 20;
                log("🚗 Gaza basılıyor... Uygun motor ve egzoz sesleri simüle ediliyor.", "action");
            } else {
                rpm = 8000;
                log("💥 DADADADA! Araç kesiciye girdi, egzoz fena patlıyor! 🔥", "error");
            }
            updateUI();
        }

        function shiftGear() {
            if (rpm > 2500) {
                rpm = 3000;
                speed += 25;
                log("⚙️ Vites atıldı. Gerçekçi iç düzen, motor yapısı ve şanzıman dişlileri tıkır tıkır çalışıyor.", "system");
            } else {
                log("⚠️ Devir çok düşük, vites atarsan araba boğulur!", "warning");
            }
            updateUI();
        }

        function popExhaust() {
            if (rpm >= 7000) {
                log("🔥 *ÇAAT PAAT* Kesicide egzoz patlatıldı, otoban inliyor!", "action");
            } else {
                log("⚠️ Egzoz patlatmak ve kesiciye girmek için iyice gaza basman lazım.", "system");
            }
        }

        // ASİSTANIN LAF SOKTUĞU HATA SİSTEMİ
        function makeMistake() {
            let randomInsult = toxicInsults[Math.floor(Math.random() * toxicInsults.length)];
            log("❌ Makas atarken hata yaptın ve zincirleme kazaya sebep oluyordun!", "warning");
            log(`🤬 [SESLİ ASİSTAN]: "${randomInsult}"`, "error");
            
            speed = Math.max(0, speed - 50);
            wantedLevel = Math.min(5, wantedLevel + 1);
            log("🚨 İhbar yapıldı, yol üstündeki polis çevirmeleri alarma geçti!", "error");
            updateUI();
        }

        // ŞEHİR VE MEKAN FONKSİYONLARI
        function visitShowroom() {
            log("🏪 Galeridesin. Tüm araba, kamyon ve motosikletlerin gerçekteki iç düzeni ve motor mekanikleri inceleniyor.", "system");
        }

        function visitYachtClub() {
            if (money >= 100000 && !properties.includes("Ultra Lüks Yat")) {
                money -= 100000;
                properties.push("Ultra Lüks Yat");
                log("🛥️ Muğla Marina'dan lüks bir yat ve Jetski satın aldın! Paran azaldı.", "action");
            } else {
                log("🛥️ Yat limanındasın. Jetskiler ve lüks gemiler göz kamaştırıyor. (Yat almak: 100,000 ₺)", "system");
            }
            updateUI();
        }

        function visitModCenter() {
            if (money >= 30000) {
                money -= 30000;
                isModified = true;
                currentCar = "Doğan SLX (Alev Kitli & Turbo)";
                log("🔧 Modifiye Merkezi: Araca özel egzoz, kesici sistemi ve motor güçlendirmesi yapıldı!", "action");
            } else {
                log("⚠️ Yeterli paran yok. Modifiye merkezi 30,000 ₺ istiyor.", "warning");
            }
            updateUI();
        }

        function visitDyno() {
            log("📊 Dyno Test Merkezi: Araç silindirlere çıktı, tekerlek gücü ölçülüyor...", "system");
            let hp = isModified ? "280 Beygir (Modifiyeli Canavar)" : "96 Beygir (Orijinal Fabrika Çıkışı)";
            log(`[DYNO RAPORU]: Gerçek zamanlı motor gücü ölçüldü: ${hp}`, "action");
        }

        function visitBank() {
            log("🏦 Banka şubesindesiniz. Hesap hareketleri kontrol ediliyor...", "system");
            if (wantedLevel >= 3) {
                log("💥 Banka önünde mafyalar ve polis çatışıyor, dikkat et!", "warning");
            }
        }

        function visitMedical() {
            log("🏥 Hastane, Eczane ve Postane bölgesindesin. Sağlık durumun kontrol edildi, reçeten yazıldı.", "action");
        }

        function visitPoliceStation() {
            if (wantedLevel > 0) {
                money = Math.max(0, money - 20000);
                wantedLevel = 0;
                log("👮 Karakola teslim olup cezaları ödedin. Çevirmelerdeki aranma durumun sıfırlandı.", "system");
            } else {
                log("👮 Karakolun önünden usulca geçiyorsun, aranman olmadığı için polisler el salladı.", "system");
            }
            updateUI();
        }

        function buyTech() {
            if (money >= 25000 && techGear === "Akıllı Telefon") {
                money -= 25000;
                techGear = "Askeri Hack Cihazı & Jammer";
                log("💻 Teknoloji Mağazası: Her türlü teknolojik alet, jammer ve sinyal kesici satın alındı!", "action");
            } else {
                log("💻 Mağazadasın. Gece görüş gözlükleri ve en son teknoloji cihazlar sergileniyor.", "system");
            }
            updateUI();
        }

        // AKSİYON VE GÜÇLER
        function triggerClanWar() {
            log("⚔️ Mahallede aşiretler arası sokak kavgası çıktı! Grup kavgaları şehri sardı.", "warning");
            log("🔫 Mafyalar duruma müdahale ediyor, sokaklar karıştı!", "error");
            
            // Konum değiştir (Rastgele Türkiye haritası lokasyonu)
            let newLoc = locations[Math.floor(Math.random() * locations.length)];
            document.getElementById("loc-val").innerText = newLoc;
            log(`[HARİTA]: Olay yerinden hızla kaçarak şu bölgeye intikal ettin: ${newLoc}`, "system");
        }

        function meetToretto() {
            log("🏁 Dominic Toretto ve dünyaca ünlü yarışçılar garajına konuk oldu! 'Aile her şeydir' diyerek sana taktik verdiler.", "action");
            speed += 40;
            updateUI();
        }

        function useWeapons() {
            log("🚀 Bagaj açıldı: Taramalı silahlar, bombalar ve roket fırlatıcıları aktif edildi!", "error");
            wantedLevel = Math.min(5, wantedLevel + 2);
            updateUI();
        }

        function triggerTSK() {
            if (wantedLevel >= 3) {
                log("🪖 TSK (Türk Silahlı Kuvvetleri) askeri araçları ve helikopterleri otobanı kapattı! Kaçacak yerin kalmadı!", "error");
            } else {
                log("🪖 TSK unsurları asayişi sağlamak adına devriye atıyor. Kurallara uyduğun için sorun yok.", "system");
            }
        }
    </script>
</body>
</html>
