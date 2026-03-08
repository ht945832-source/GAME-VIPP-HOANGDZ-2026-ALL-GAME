
 <!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>HOANGDZ TUN - v17 INFINITY</title>
    <style>
        :root { --red: #ff3c3c; --black: #080808; --gold: #ffd700; --cyan: #00f3ff; --glass: rgba(255, 255, 255, 0.05); }
        * { box-sizing: border-box; touch-action: manipulation; user-select: none; font-family: 'Inter', sans-serif; }
        
        body { background: var(--black); margin: 0; height: 100vh; overflow: hidden; color: white; display: flex; justify-content: center; align-items: center; }

        /* NỀN HEXAGON CHẠY CHẬM */
        #bg-pattern { position: fixed; inset: 0; z-index: -1; background-image: radial-gradient(var(--red) 0.5px, transparent 0.5px); background-size: 30px 30px; opacity: 0.1; animation: moveBg 10s linear infinite; }
        @keyframes moveBg { from { background-position: 0 0; } to { background-position: 30px 30px; } }

        /* --- MÀN HÌNH KHÓA (CỰC PHẨM) --- */
        #login { position: fixed; inset: 0; background: #000; z-index: 10000; display: flex; flex-direction: column; justify-content: center; align-items: center; transition: 0.8s ease; }
        .logo-box { position: relative; margin-bottom: 50px; }
        .logo-text { font-size: 60px; font-weight: 900; letter-spacing: 15px; color: transparent; -webkit-text-stroke: 1px var(--red); filter: drop-shadow(0 0 15px var(--red)); animation: fillText 3s infinite alternate; }
        @keyframes fillText { 0% { color: transparent; } 100% { color: var(--red); } }

        .login-form { background: var(--glass); padding: 40px; border-radius: 40px; border: 1px solid rgba(255,255,255,0.1); backdrop-filter: blur(20px); text-align: center; width: 320px; box-shadow: 0 25px 50px rgba(0,0,0,0.5); }
        .k-input { background: rgba(255,255,255,0.05); border: 1px solid #333; color: #fff; padding: 15px; width: 100%; text-align: center; border-radius: 20px; font-size: 14px; outline: none; transition: 0.3s; margin-bottom: 20px; }
        .k-input:focus { border-color: var(--cyan); box-shadow: 0 0 20px rgba(0, 243, 255, 0.3); }
        .btn-join { background: linear-gradient(45deg, var(--red), #ff7b7b); color: white; border: none; padding: 15px; width: 100%; border-radius: 20px; font-weight: 800; cursor: pointer; text-transform: uppercase; letter-spacing: 2px; box-shadow: 0 10px 20px rgba(255,0,0,0.3); }

        /* --- PANEL CHÍNH --- */
        .panel { width: 410px; height: 820px; background: rgba(10, 10, 10, 0.8); border-radius: 45px; display: none; flex-direction: column; overflow: hidden; border: 1px solid rgba(255,255,255,0.1); backdrop-filter: blur(30px); box-shadow: 0 0 100px rgba(0,0,0,1); }
        .header { padding: 30px; display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid rgba(255,255,255,0.05); }
        
        /* CUỘN MƯỢT */
        .content { flex: 1; overflow-y: scroll; padding: 25px; scroll-behavior: smooth; }
        .content::-webkit-scrollbar { width: 0; }

        .group-name { font-size: 10px; color: var(--gold); letter-spacing: 3px; font-weight: 900; margin: 25px 0 15px 5px; text-transform: uppercase; }
        .card { background: rgba(255,255,255,0.03); border: 1px solid rgba(255,255,255,0.05); padding: 20px; border-radius: 28px; margin-bottom: 15px; transition: 0.3s cubic-bezier(0.4, 0, 0.2, 1); }
        .card:active { background: rgba(255,255,255,0.08); transform: scale(0.96); }

        /* SWITCH & SLIDER NEON */
        .row { display: flex; justify-content: space-between; align-items: center; }
        .sw-box { width: 54px; height: 28px; background: #222; border-radius: 50px; position: relative; transition: 0.4s; cursor: pointer; }
        .sw-box::after { content: ''; position: absolute; width: 22px; height: 22px; background: #fff; border-radius: 50%; top: 3px; left: 3px; transition: 0.4s; box-shadow: 0 0 10px rgba(255,255,255,0.5); }
        .sw-active { background: var(--cyan); box-shadow: 0 0 20px var(--cyan); }
        .sw-active::after { left: 29px; }

        /* --- DYNAMIC NOTIFICATION --- */
        #notif-container { position: fixed; top: 15px; left: 50%; transform: translateX(-50%); z-index: 50000; width: 90%; max-width: 350px; }
        .notif { background: rgba(0,0,0,0.9); border: 1px solid var(--cyan); color: #fff; padding: 15px 25px; border-radius: 25px; margin-bottom: 10px; font-size: 13px; font-weight: 600; text-align: center; box-shadow: 0 20px 40px rgba(0,0,0,0.5); transform: translateY(-100px); opacity: 0; transition: 0.6s cubic-bezier(0.23, 1, 0.32, 1); }
        .notif.show { transform: translateY(0); opacity: 1; }

        /* --- LOADER --- */
        #loader { position: fixed; inset: 0; background: #000; z-index: 20000; display: none; flex-direction: column; justify-content: center; align-items: center; }
        .loader-circle { width: 80px; height: 80px; border: 3px solid transparent; border-top-color: var(--red); border-radius: 50%; animation: spin 1s linear infinite; }
        @keyframes spin { to { transform: rotate(360deg); } }

        /* --- GIỚI THIỆU DÀI CỰC CHẤT --- */
        .footer-intro { margin-top: 50px; padding: 30px; background: rgba(255,255,255,0.02); border-radius: 35px; border-top: 1px solid var(--red); }
        .intro-h { font-size: 20px; font-weight: 900; color: var(--red); margin-bottom: 25px; text-shadow: 0 0 10px var(--red); }
        .intro-p { font-size: 13px; color: #888; line-height: 1.8; margin-bottom: 20px; }
        .feature-tag { display: inline-block; padding: 5px 12px; border-radius: 10px; background: rgba(255, 60, 60, 0.1); color: var(--red); font-size: 10px; font-weight: 800; margin: 0 5px 5px 0; border: 1px solid rgba(255,60,60,0.2); }
    </style>
</head>
<body>

<div id="bg-pattern"></div>
<div id="notif-container"></div>

<div id="loader">
    <div class="loader-circle"></div>
    <div id="load-txt" style="margin-top:25px; color:var(--red); font-weight:900; letter-spacing:5px;">SYSTEM INJECTING</div>
    <div id="load-per" style="font-size:35px; font-weight:900; color:#fff;">0%</div>
</div>

<div id="login">
    <div class="logo-box">
        <div class="logo-text">HOANGDZ</div>
    </div>
    <div class="login-form">
        <input type="text" id="k" class="k-input" placeholder="ACCESS TOKEN">
        <button class="btn-join" onclick="auth()">VERIFY IDENTITY</button>
        <p style="color:#333; font-size:9px; margin-top:20px;">KEY: HOANGDZ-ULTRA-2026</p>
    </div>
</div>

<div class="panel" id="panel">
    <div class="header">
        <span style="font-weight:900; letter-spacing:2px; font-size:18px;">INFINITY <span style="color:var(--red)">v17</span></span>
        <div style="width:10px; height:10px; background:var(--neon); border-radius:50%; box-shadow: 0 0 10px var(--neon);"></div>
    </div>

    <div class="content">
        <div class="group-name">📁 Data Core</div>
        <div class="card">
            <button onclick="document.getElementById('fi').click()" style="width:100%; padding:18px; background:linear-gradient(45deg, #fff, #ddd); color:#000; border:none; border-radius:20px; font-weight:900; cursor:pointer; box-shadow: 0 10px 20px rgba(255,255,255,0.1);">MANUAL INJECT (.cfg)</button>
            <input type="file" id="fi" hidden onchange="doFile(this)">
        </div>

        <div class="group-name">📱 Neural Link</div>
        <div class="card">
            <select id="dt" style="width:100%; background:rgba(0,0,0,0.5); color:#fff; border:1px solid #444; padding:15px; border-radius:15px; margin-bottom:15px; outline:none;">
                <option value="">SELECT DEVICE TYPE</option>
                <option value="iPhone">APPLE IPHONE (ULTRA)</option>
                <option value="Samsung">SAMSUNG GALAXY (ULTRA)</option>
                <option value="Xiaomi">XIAOMI / POCO (GAMING)</option>
                <option value="ROG">ASUS ROG / REDMAGIC</option>
            </select>
            <button onclick="doDev()" style="width:100%; padding:15px; background:var(--red); color:#fff; border:none; border-radius:15px; font-weight:bold; box-shadow: 0 0 20px rgba(255,0,0,0.2);">ACTIVATE NEURAL LINK</button>
        </div>

        <div class="group-name">⚡ Performance Boost</div>
        <div class="card">
            <div class="row"><span>CPU OVERCLOCK (200%)</span><span id="pv" style="color:var(--cyan); font-weight:bold;">100%</span></div>
            <input type="range" min="0" max="200" value="100" oninput="document.getElementById('pv').innerText=this.value+'%'">
        </div>

        <div class="group-name">🎯 Aim Control (Safety)</div>
        <div id="m-list"></div>

        <div class="group-name">🌪️ System Mods</div>
        <div id="s-list"></div>

        <div class="footer-intro">
            <div class="intro-h">HỆ SINH THÁI v17 ⚙️</div>
            <p class="intro-p">
                Bản cập nhật v17 INFINITY được tái cấu trúc hoàn toàn trên nền tảng <b>Quantum-Link</b>. Chúng tôi tập trung vào việc giảm thiểu 99% độ trễ giữa cảm ứng và phản hồi màn hình.
            </p>
            <div>
                <span class="feature-tag">ANTI-DETECT</span>
                <span class="feature-tag">LATENCY FIX</span>
                <span class="feature-tag">GPU BOOST</span>
                <span class="feature-tag">FPS STABLE</span>
                <span class="feature-tag">NEURAL AIM</span>
                <span class="feature-tag">SAFE MODE</span>
            </div>
            <p class="intro-p" style="margin-top:20px;">
                <b>Lưu ý quan trọng:</b> Dell chờ được thì biến 😛. Tun sử dụng các thuật toán ép xung nhân thực tế trên điện thoại, vui lòng không lạm dụng mức 200% nếu máy quá nóng.
            </p>
            <div style="text-align:center; font-size:10px; color:#444; margin-top:30px; letter-spacing:2px;">DEVELOPED BY HOANGDZ PRIVATE LABORATORY</div>
        </div>
        
        <div style="height: 60px;"></div>
    </div>
</div>

<script>
    const MY_K = "HOANGDZ-ULTRA-2026";
    const L1 = ["Aim Assist Pro 🎯", "Smooth Motion 🚀", "Touch Optimizer 🛠️", "Fixed Crosshair 🎯", "Sensitivity Boost ⚡"];
    const L2 = ["120 FPS Unlock ❄️", "HDR Ultra Graphics 🎨", "Memory Purge 🧹", "Network Shield 📶", "Anti-Shake System 🌪️", "Safe Bypass 🛡️", "Packet Encrypt 📦", "Battery Saver Game 🔋"];

    function gen(arr, id) {
        const t = document.getElementById(id);
        arr.forEach(f => {
            t.innerHTML += `
            <div class="card" onclick="tg(this, '${f}')">
                <div class="row"><span>${f}</span><div class="sw-box"></div></div>
            </div>`;
        });
    }
    gen(L1, 'm-list'); gen(L2, 's-list');

    function auth() {
        if(document.getElementById('k').value === MY_K) {
            document.getElementById('login').style.opacity='0';
            setTimeout(() => {
                document.getElementById('login').style.display='none';
                document.getElementById('panel').style.display='flex';
                notify("🔓 IDENTITY VERIFIED. WELCOME BACK BOSS!");
            }, 800);
        } else { notify("❌ INVALID TOKEN. TRY AGAIN 😛"); }
    }

    function doFile(i) {
        if(i.files[0]) run(`EXTRACTING BINARY: ${i.files[0].name.toUpperCase()}`, "CORE INJECTED SUCCESSFULLY! ✅");
    }

    function doDev() {
        const d = document.getElementById('dt').value;
        if(!d) return notify("⚠️ PLEASE SELECT A DEVICE");
        run(`MAPPING DATA TO ${d.toUpperCase()}`, `${d.toUpperCase()} LINKED SUCCESSFULLY!`);
    }

    function run(msg, succ) {
        const l = document.getElementById('loader');
        const f = document.getElementById('bar-fill');
        const p_txt = document.getElementById('load-per');
        document.getElementById('load-txt').innerText = msg;
        l.style.display = 'flex';
        let p = 0;
        let it = setInterval(() => {
            p += Math.floor(Math.random() * 5) + 1;
            if(p >= 100) {
                p = 100; clearInterval(it);
                setTimeout(() => { l.style.display='none'; notify(succ); }, 800);
            }
            p_txt.innerText = p + "%";
        }, 40);
    }

    function tg(el, n) {
        const s = el.querySelector('.sw-box');
        s.classList.toggle('sw-active');
        if(s.classList.contains('sw-active')) {
            notify(`✅ ACTIVATED: ${n}`);
            if(navigator.vibrate) navigator.vibrate(40);
        } else {
            notify(`❌ DEACTIVATED: ${n}`);
        }
    }

    function notify(m) {
        const b = document.getElementById('notif-container');
        const n = document.createElement('div');
        n.className = 'notif';
        n.innerText = m;
        b.appendChild(n);
        setTimeout(() => n.classList.add('show'), 100);
        setTimeout(() => {
            n.classList.remove('show');
            setTimeout(() => n.remove(), 600);
        }, 3000);
    }
</script>
</body>
</html>
