<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate" />
  <title>Yılbaşı Hediye Çekilişi</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      background: radial-gradient(circle at top center, #13383e 0%, #071318 65%, #040b0e 100%);
      color: #f8fafc;
      min-height: 100vh;
    }
    .font-serif-title { font-family: 'Playfair Display', serif; }
    .glass-card {
      background: rgba(14, 31, 38, 0.92);
      backdrop-filter: blur(12px);
      border: 1px solid rgba(245, 158, 11, 0.25);
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.55);
    }
    .snowflake {
      position: fixed;
      top: -10px;
      color: rgba(255, 255, 255, 0.45);
      user-select: none;
      pointer-events: none;
      z-index: 1;
      animation: fall linear infinite;
    }
    @keyframes fall {
      0% { transform: translateY(-10vh) rotate(0deg); }
      100% { transform: translateY(110vh) rotate(360deg); }
    }
  </style>
</head>
<body class="relative antialiased selection:bg-amber-500 selection:text-slate-950">

  <div id="snow-container" aria-hidden="true"></div>

  <header class="relative z-10 max-w-2xl mx-auto pt-8 pb-4 px-4 text-center">
    <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-amber-500/10 border border-amber-400/30 text-amber-300 text-xs font-semibold tracking-wide mb-3">
      <span>🎄</span> YILBAŞI HEDİYE ÇEKİLİŞİ
    </div>
    <h1 class="font-serif-title text-3xl sm:text-4xl font-bold text-white">
      Yeni Yıl Sürpriz Eşleşmesi
    </h1>
    <p id="header-subtitle" class="text-slate-300 text-sm mt-2 max-w-md mx-auto">
      Tek ortak grup linki ve kişiye özel PIN şifresiyle tamamen gizli çekiliş.
    </p>
  </header>

  <main class="relative z-10 max-w-2xl mx-auto px-4 pb-16">

    <!-- 1. KURULUM EKRANI -->
    <section id="setup-view" class="glass-card rounded-2xl p-6 sm:p-8 space-y-6">
      <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
        <div>
          <label class="block text-xs font-semibold uppercase tracking-wider text-amber-300 mb-1.5">
            Çekiliş Başlığı
          </label>
          <input id="draw-title" type="text" value="Yılbaşı Çekilişi"
            class="w-full rounded-xl bg-slate-900 border border-slate-700 px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-amber-400" />
        </div>
        <div>
          <label class="block text-xs font-semibold uppercase tracking-wider text-amber-300 mb-1.5">
            Bütçe & Tarih Notu
          </label>
          <input id="draw-budget" type="text" value="Maksimum 500 TL • 31 Aralık"
            class="w-full rounded-xl bg-slate-900 border border-slate-700 px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-amber-400" />
        </div>
      </div>

      <!-- Katılımcı Listesi -->
      <div>
        <div class="flex items-center justify-between mb-2.5">
          <label class="text-xs font-semibold uppercase tracking-wider text-amber-300">
            Katılımcılar (<span id="participant-count">3</span> Kişi)
          </label>
          <button type="button" onclick="toggleBulkBox()" class="text-xs text-amber-300 hover:underline font-medium cursor-pointer">
            📋 Toplu İsim Yapıştır
          </button>
        </div>

        <div id="bulk-box" class="hidden mb-3 p-3.5 rounded-xl bg-slate-900 border border-slate-700 space-y-2">
          <p class="text-xs text-slate-300">İsimleri her satıra bir kişi gelecek şekilde alt alta yapıştırın:</p>
          <textarea id="bulk-textarea" rows="4"
            class="w-full rounded-lg bg-slate-950 border border-slate-700 p-2.5 text-sm text-white focus:outline-none focus:border-amber-400"
            placeholder="Ahmet&#10;Ayşe&#10;Mehmet&#10;Zeynep"></textarea>
          <button type="button" onclick="applyBulkNames()"
            class="px-4 py-1.5 rounded-lg bg-amber-500 text-slate-950 text-xs font-bold hover:bg-amber-400 cursor-pointer">
            Listeye Aktar
          </button>
        </div>

        <div id="participants-list" class="space-y-2.5"></div>

        <button type="button" onclick="addParticipant()"
          class="mt-3 w-full py-2.5 px-4 rounded-xl border border-dashed border-amber-400/50 bg-amber-500/10 hover:bg-amber-500/20 text-amber-300 text-sm font-semibold transition flex items-center justify-center gap-2 cursor-pointer">
          <span class="text-lg leading-none">+</span> Kişi Ekle
        </button>
      </div>

      <!-- Kısıtlama Kuralları -->
      <div class="pt-2 border-t border-slate-800">
        <button type="button" onclick="toggleRulesPanel()"
          class="text-xs font-semibold text-slate-300 hover:text-amber-300 flex items-center gap-1.5 cursor-pointer">
          <span>⚙️</span> Birbirine Çıkmaması Gereken Kişileri Ekle (İsteğe Bağlı)
        </button>
        <div id="rules-panel" class="hidden mt-3 p-4 rounded-xl bg-slate-900/80 border border-slate-800 space-y-3">
          <p class="text-xs text-slate-400">Seçilen iki kişi birbirine çıkmaz:</p>
          <div class="flex flex-col sm:flex-row gap-2">
            <select id="rule-person-a" class="flex-1 rounded-lg bg-slate-800 border border-slate-700 px-3 py-2 text-xs text-white"></select>
            <span class="self-center text-xs text-slate-400">ile</span>
            <select id="rule-person-b" class="flex-1 rounded-lg bg-slate-800 border border-slate-700 px-3 py-2 text-xs text-white"></select>
            <button type="button" onclick="addRestriction()"
              class="px-3.5 py-2 rounded-lg bg-amber-500 text-slate-950 font-semibold text-xs hover:bg-amber-400 cursor-pointer">
              Kural Ekle
            </button>
          </div>
          <div id="rules-list" class="flex flex-wrap gap-2"></div>
        </div>
      </div>

      <div id="setup-error" class="hidden rounded-xl bg-rose-500/15 border border-rose-500/40 px-4 py-3 text-xs text-rose-200"></div>

      <button type="button" onclick="generateGroupDraw()"
        class="w-full py-3.5 px-6 rounded-xl bg-gradient-to-r from-amber-500 to-yellow-500 hover:from-amber-400 hover:to-yellow-400 text-slate-950 font-bold text-base shadow-lg transition cursor-pointer">
        🎁 Çekilişi Yap ve Grup Linkini Oluştur
      </button>
    </section>

    <!-- 2. YÖNETİCİ DAĞITIM EKRANI (TEK GRUP LİNKİ + KİŞİSEL PIN'LER) -->
    <section id="links-view" class="hidden glass-card rounded-2xl p-6 sm:p-8 space-y-6">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 pb-4 border-b border-slate-800">
        <div>
          <span class="inline-block px-2.5 py-0.5 rounded-md bg-emerald-500/15 border border-emerald-500/30 text-emerald-300 text-xs font-semibold mb-1">
            ✓ Eşleşmeler Gizli & PIN Korumalı Hazır
          </span>
          <h2 id="result-draw-title" class="font-serif-title text-2xl font-bold text-white"></h2>
          <p id="result-draw-budget" class="text-xs text-amber-300 mt-0.5"></p>
        </div>
        <button type="button" onclick="resetToSetup()"
          class="self-start sm:self-center px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-xs text-slate-300 border border-slate-700 cursor-pointer">
          Yeni Çekiliş Yap
        </button>
      </div>

      <!-- Adım 1: Ortak Grup Linki -->
      <div class="p-4 rounded-2xl bg-amber-500/10 border border-amber-400/35 space-y-3">
        <div class="text-xs font-bold uppercase tracking-wider text-amber-300">
          1. Adım: Ortak Çekiliş Linkini WhatsApp Grubuna Atın
        </div>
        <p class="text-xs text-slate-300 leading-relaxed">
          Herkes bu <strong>tek linke</strong> tıklayıp listeden kendi adını seçecek ve kendi PIN şifresini girecek. Sizin bile kimin kime çıktığını görmeniz mümkün değildir.
        </p>
        <div class="flex flex-col sm:flex-row gap-2">
          <button type="button" id="copy-group-link-btn" onclick="copyGroupLink()"
            class="flex-1 py-2.5 px-4 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-600 text-xs sm:text-sm font-semibold text-amber-300 cursor-pointer">
            📋 Grup Linkini Kopyala
          </button>
          <a id="share-group-wa-btn" href="#" target="_blank" rel="noopener noreferrer"
            class="flex-1 py-2.5 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-center text-xs sm:text-sm font-semibold text-white">
            📲 Gruba WhatsApp'tan Gönder
          </a>
        </div>
      </div>

      <!-- Adım 2: Kişisel PIN Kodları -->
      <div class="space-y-3">
        <div class="text-xs font-bold uppercase tracking-wider text-amber-300">
          2. Adım: Herkese Özel 4 Haneli PIN Kodunu İletin
        </div>
        <div id="participant-pins-container" class="space-y-2.5"></div>
      </div>
    </section>

    <!-- 3. KATILIMCI ORTAK GİRİŞ & PIN DOĞRULAMA EKRANI -->
    <section id="participant-view" class="hidden glass-card rounded-2xl p-6 sm:p-8 space-y-6">
      <div class="text-center space-y-2">
        <span class="inline-block px-3 py-1 rounded-full bg-emerald-500/15 border border-emerald-500/30 text-emerald-300 text-xs font-semibold">
          🎅 Yılbaşı Çekilişi Katılımcı Ekranı
        </span>
        <h2 id="group-view-title" class="font-serif-title text-2xl sm:text-3xl font-bold text-white"></h2>
        <p id="group-view-meta" class="text-xs sm:text-sm text-amber-300"></p>
      </div>

      <!-- Adım A: İsim Seçimi ve PIN Girişi -->
      <div id="pin-login-box" class="p-6 rounded-2xl bg-slate-900 border border-amber-500/30 space-y-4">
        <div>
          <label class="block text-xs font-semibold uppercase tracking-wider text-slate-300 mb-1.5">
            1. Listeden Kendi Adını Seç
          </label>
          <select id="participant-select"
            class="w-full rounded-xl bg-slate-950 border border-slate-700 px-3.5 py-3 text-sm text-white focus:outline-none focus:border-amber-400">
          </select>
        </div>

        <div>
          <label class="block text-xs font-semibold uppercase tracking-wider text-slate-300 mb-1.5">
            2. Sana Gönderilen 4 Haneli PIN Şifreni Gir
          </label>
          <input id="pin-input" type="tel" maxlength="4" inputmode="numeric" pattern="[0-9]*"
            placeholder="Örn: 4829"
            class="w-full rounded-xl bg-slate-950 border border-slate-700 px-3.5 py-3 text-center text-xl tracking-[0.4em] font-bold text-amber-300 focus:outline-none focus:border-amber-400" />
        </div>

        <div id="pin-error" class="hidden rounded-xl bg-rose-500/15 border border-rose-500/40 px-4 py-2.5 text-xs text-rose-200 text-center">
          PIN kodu hatalı! Lütfen sana gönderilen 4 haneli şifreyi kontrol et.
        </div>

        <button type="button" onclick="unlockMatchWithPin()"
          class="w-full py-3.5 px-6 rounded-xl bg-gradient-to-r from-amber-500 to-yellow-500 hover:from-amber-400 hover:to-yellow-400 text-slate-950 font-bold text-sm sm:text-base shadow-lg cursor-pointer">
          🔓 Zarfımı Aç ve Eşleşmemi Gör
        </button>
      </div>

      <!-- Adım B: PIN Doğrulandıktan Sonra Açılan Sonuç -->
      <div id="match-revealed-box" class="hidden space-y-5">
        <div class="p-6 rounded-2xl bg-gradient-to-b from-amber-500/20 to-slate-900 border border-amber-400/40 text-center space-y-2">
          <p class="text-xs uppercase tracking-widest text-amber-300 font-semibold">
            Merhaba <span id="revealed-giver-name"></span>, Hediye Alacağın Kişi:
          </p>
          <div id="revealed-target-name" class="font-serif-title text-3xl sm:text-4xl font-bold text-white py-2"></div>
          <p class="text-xs text-slate-300">Sürprizin bozulmaması için kimseye söyleme! 🤫</p>
        </div>

        <!-- Hediye İpucu / İstek Notu -->
        <div class="p-5 rounded-2xl bg-slate-900 border border-slate-800 space-y-3">
          <div class="flex items-center justify-between">
            <h3 class="text-sm font-bold text-amber-300">📝 Senin Hediye İpucun</h3>
            <span id="note-saved-badge" class="hidden text-xs text-emerald-400 font-medium">✓ Kopyalandı</span>
          </div>
          <p class="text-xs text-slate-400">
            Sana hediye alacak kişiye fikir vermek istersen aşağıya ipucunu yazıp WhatsApp grubuna gönderebilirsin:
          </p>
          <textarea id="my-gift-note" rows="3"
            class="w-full rounded-xl bg-slate-950 border border-slate-700 px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-amber-400"
            placeholder="Örn: Kahve kupalarını çok severim, M beden giyiyorum, kitaplara bayılırım..."></textarea>
          <div class="flex flex-col sm:flex-row gap-2">
            <button type="button" onclick="copyMyNote()"
              class="flex-1 py-2.5 px-4 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-amber-300 text-xs sm:text-sm font-semibold cursor-pointer">
              📋 İpucumu Kopyala
            </button>
            <button type="button" onclick="shareNoteWa()"
              class="flex-1 py-2.5 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs sm:text-sm font-semibold cursor-pointer">
              📲 WhatsApp Grubunda Paylaş
            </button>
          </div>
        </div>

        <button type="button" onclick="lockBackToPin()"
          class="w-full py-2.5 px-4 rounded-xl bg-slate-800/80 hover:bg-slate-800 text-xs text-slate-300 border border-slate-700 cursor-pointer">
          🔒 Ekranı Kilitle / Farklı Kişi Olarak Giriş Yap
        </button>
      </div>

      <div class="pt-2 text-center">
        <a href="#" onclick="goHome(event)" class="text-xs text-slate-400 hover:text-amber-300 underline">
          Yeni çekiliş oluşturmak için tıklayın
        </a>
      </div>
    </section>

  </main>

  <script>
    // Kar Efekti
    (function () {
      var container = document.getElementById('snow-container');
      var flakes = ['❄', '❅', '❆', '•'];
      for (var i = 0; i < 22; i++) {
        var span = document.createElement('span');
        span.className = 'snowflake';
        span.textContent = flakes[i % flakes.length];
        span.style.left = Math.random() * 100 + 'vw';
        span.style.fontSize = (Math.random() * 12 + 10) + 'px';
        span.style.animationDuration = (Math.random() * 8 + 7) + 's';
        span.style.animationDelay = (Math.random() * 6) + 's';
        container.appendChild(span);
      }
    })();

    var participants = ['', '', ''];
    var restrictions = [];
    var generatedGroupUrl = '';
    var loadedGroupData = null;

    // --- SAF HEX KODLAMA & XOR ŞİFRELEME (PIN İLE) ---
    function textToBytes(str) {
      return new TextEncoder().encode(str);
    }

    function bytesToText(bytes) {
      return new TextDecoder().decode(bytes);
    }

    function bytesToHex(bytes) {
      var hex = '';
      for (var i = 0; i < bytes.length; i++) {
        hex += bytes[i].toString(16).padStart(2, '0');
      }
      return hex;
    }

    function hexToBytes(hexStr) {
      var clean = (hexStr || '').replace(/[^0-9a-fA-F]/g, '');
      if (!clean || clean.length % 2 !== 0) return null;
      var bytes = new Uint8Array(clean.length / 2);
      for (var i = 0; i < clean.length; i += 2) {
        bytes[i / 2] = parseInt(clean.substr(i, 2), 16);
      }
      return bytes;
    }

    function xorWithPin(dataBytes, pinStr) {
      var keyBytes = textToBytes('YB2027_' + pinStr);
      var out = new Uint8Array(dataBytes.length);
      for (var i = 0; i < dataBytes.length; i++) {
        out[i] = dataBytes[i] ^ keyBytes[i % keyBytes.length];
      }
      return out;
    }

    function encryptTargetForPin(targetName, pinStr) {
      var payload = JSON.stringify({ ok: 1, r: targetName });
      var encrypted = xorWithPin(textToBytes(payload), pinStr);
      return bytesToHex(encrypted);
    }

    function decryptTargetWithPin(cipherHex, pinStr) {
      try {
        var cipherBytes = hexToBytes(cipherHex);
        if (!cipherBytes) return null;
        var plainBytes = xorWithPin(cipherBytes, pinStr);
        var parsed = JSON.parse(bytesToText(plainBytes));
        if (parsed && parsed.ok === 1 && parsed.r) {
          return parsed.r;
        }
        return null;
      } catch (e) {
        return null;
      }
    }

    function encodeGroupPayload(obj) {
      return bytesToHex(textToBytes(JSON.stringify(obj)));
    }

    function decodeGroupPayload(hexStr) {
      try {
        var b = hexToBytes(hexStr);
        if (!b) return null;
        return JSON.parse(bytesToText(b));
      } catch (e) {
        return null;
      }
    }

    function renderParticipants() {
      var listEl = document.getElementById('participants-list');
      var countEl = document.getElementById('participant-count');
      listEl.innerHTML = '';
      countEl.textContent = participants.length;

      for (var i = 0; i < participants.length; i++) {
        (function (idx) {
          var row = document.createElement('div');
          row.className = 'flex items-center gap-2';

          var badge = document.createElement('span');
          badge.className = 'w-7 h-7 rounded-lg bg-slate-800 border border-slate-700 text-xs font-bold text-amber-300 flex items-center justify-center shrink-0';
          badge.textContent = idx + 1;

          var input = document.createElement('input');
          input.type = 'text';
          input.value = participants[idx];
          input.placeholder = (idx + 1) + '. Katılımcı Adı';
          input.className = 'flex-1 rounded-xl bg-slate-900 border border-slate-700 px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-amber-400';
          input.oninput = function (e) {
            participants[idx] = e.target.value;
            updateRuleSelectors();
          };

          row.appendChild(badge);
          row.appendChild(input);

          if (participants.length > 3) {
            var delBtn = document.createElement('button');
            delBtn.type = 'button';
            delBtn.className = 'w-9 h-9 rounded-xl bg-rose-500/15 hover:bg-rose-500/30 border border-rose-500/30 text-rose-300 text-sm flex items-center justify-center shrink-0 cursor-pointer';
            delBtn.textContent = '✕';
            delBtn.onclick = function () {
              removeParticipant(idx);
            };
            row.appendChild(delBtn);
          }

          listEl.appendChild(row);
        })(i);
      }
      updateRuleSelectors();
    }

    function addParticipant() {
      participants.push('');
      renderParticipants();
      var inputs = document.getElementById('participants-list').querySelectorAll('input');
      if (inputs.length > 0) inputs[inputs.length - 1].focus();
    }

    function removeParticipant(idx) {
      if (participants.length <= 3) return;
      participants.splice(idx, 1);
      restrictions = restrictions
        .filter(function (r) { return r.a !== idx && r.b !== idx; })
        .map(function (r) {
          return {
            a: r.a > idx ? r.a - 1 : r.a,
            b: r.b > idx ? r.b - 1 : r.b
          };
        });
      renderParticipants();
      renderRules();
    }

    function toggleBulkBox() {
      document.getElementById('bulk-box').classList.toggle('hidden');
    }

    function applyBulkNames() {
      var raw = document.getElementById('bulk-textarea').value;
      var lines = raw.split(/\r?\n/).map(function (s) { return s.trim(); }).filter(function (s) { return s.length > 0; });
      if (lines.length === 0) return;
      while (lines.length < 3) lines.push('');
      participants = lines;
      restrictions = [];
      renderParticipants();
      renderRules();
      document.getElementById('bulk-box').classList.add('hidden');
    }

    function toggleRulesPanel() {
      document.getElementById('rules-panel').classList.toggle('hidden');
      updateRuleSelectors();
    }

    function updateRuleSelectors() {
      var selA = document.getElementById('rule-person-a');
      var selB = document.getElementById('rule-person-b');
      var prevA = selA.value;
      var prevB = selB.value;
      var html = '';
      for (var i = 0; i < participants.length; i++) {
        var label = participants[i].trim() || ((i + 1) + '. Katılımcı');
        html += '<option value="' + i + '">' + label + '</option>';
      }
      selA.innerHTML = html;
      selB.innerHTML = html;
      if (prevA && Number(prevA) < participants.length) selA.value = prevA;
      if (prevB && Number(prevB) < participants.length) selB.value = prevB;
      else if (participants.length > 1) selB.value = '1';
    }

    function addRestriction() {
      var a = Number(document.getElementById('rule-person-a').value);
      var b = Number(document.getElementById('rule-person-b').value);
      if (a === b) return;
      var exists = restrictions.some(function (r) {
        return (r.a === a && r.b === b) || (r.a === b && r.b === a);
      });
      if (!exists) {
        restrictions.push({ a: a, b: b });
        renderRules();
      }
    }

    function renderRules() {
      var listEl = document.getElementById('rules-list');
      listEl.innerHTML = '';
      restrictions.forEach(function (r, idx) {
        var nameA = (participants[r.a] || '').trim() || ((r.a + 1) + '. Kişi');
        var nameB = (participants[r.b] || '').trim() || ((r.b + 1) + '. Kişi');
        var tag = document.createElement('span');
        tag.className = 'inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg bg-slate-800 border border-slate-700 text-xs text-slate-200';
        tag.innerHTML = '<span>' + nameA + ' ↔ ' + nameB + '</span>';
        var rm = document.createElement('button');
        rm.type = 'button';
        rm.className = 'text-rose-400 hover:text-rose-300 font-bold ml-1 cursor-pointer';
        rm.textContent = '×';
        rm.onclick = function () {
          restrictions.splice(idx, 1);
          renderRules();
        };
        tag.appendChild(rm);
        listEl.appendChild(tag);
      });
    }

    function solveDerangement(n, blockedSet) {
      var assigned = new Array(n).fill(-1);
      var used = new Array(n).fill(false);

      function backtrack(pos) {
        if (pos === n) return true;
        var candidates = [];
        for (var target = 0; target < n; target++) {
          if (target === pos || used[target]) continue;
          if (blockedSet.has(pos + '-' + target)) continue;
          candidates.push(target);
        }
        for (var i = candidates.length - 1; i > 0; i--) {
          var j = Math.floor(Math.random() * (i + 1));
          var tmp = candidates[i];
          candidates[i] = candidates[j];
          candidates[j] = tmp;
        }
        for (var k = 0; k < candidates.length; k++) {
          var t = candidates[k];
          assigned[pos] = t;
          used[t] = true;
          if (backtrack(pos + 1)) return true;
          used[t] = false;
          assigned[pos] = -1;
        }
        return false;
      }

      return backtrack(0) ? assigned : null;
    }

    function getBaseUrl() {
      return window.location.href.split('#')[0].split('?')[0];
    }

    function showError(msg) {
      var errEl = document.getElementById('setup-error');
      errEl.textContent = msg;
      errEl.classList.remove('hidden');
    }

    function generateRandomPin() {
      return String(Math.floor(1000 + Math.random() * 9000));
    }

    function generateGroupDraw() {
      document.getElementById('setup-error').classList.add('hidden');
      var cleaned = participants.map(function (p) { return p.trim(); });

      if (cleaned.length < 3) {
        showError('Çekiliş için en az 3 katılımcı eklemelisiniz.');
        return;
      }
      if (cleaned.some(function (n) { return !n; })) {
        showError('Lütfen tüm katılımcı kutucuklarını doldurun veya boş satırları silin.');
        return;
      }
      var uniqueSet = new Set(cleaned.map(function (n) { return n.toLocaleLowerCase('tr-TR'); }));
      if (uniqueSet.size !== cleaned.length) {
        showError('Aynı isimden birden fazla var. Lütfen isimleri ayırt edici yazın.');
        return;
      }

      var blockedSet = new Set();
      restrictions.forEach(function (r) {
        blockedSet.add(r.a + '-' + r.b);
        blockedSet.add(r.b + '-' + r.a);
      });

      var matches = solveDerangement(cleaned.length, blockedSet);
      if (!matches) {
        showError('Eklediğiniz kısıtlama kuralları ile geçerli bir eşleşme bulunamadı.');
        return;
      }

      var title = document.getElementById('draw-title').value.trim() || 'Yılbaşı Hediye Çekilişi';
      var budget = document.getElementById('draw-budget').value.trim();
      var baseUrl = getBaseUrl();

      // Her katılımcı için rastgele 4 haneli PIN ve şifreli eşleşme bloğu üret
      var adminPinList = [];
      var encodedEntries = cleaned.map(function (giverName, idx) {
        var receiverName = cleaned[matches[idx]];
        var pin = generateRandomPin();
        var cipher = encryptTargetForPin(receiverName, pin);
        adminPinList.push({ name: giverName, pin: pin });
        return { n: giverName, e: cipher };
      });

      var groupPayload = encodeGroupPayload({
        t: title,
        b: budget,
        p: encodedEntries
      });

      generatedGroupUrl = baseUrl + '#g=' + groupPayload;

      document.getElementById('setup-view').classList.add('hidden');
      document.getElementById('links-view').classList.remove('hidden');
      document.getElementById('result-draw-title').textContent = title;
      document.getElementById('result-draw-budget').textContent = budget || 'Bütçe belirtilmedi';

      var groupWaText = generatedGroupUrl + '\n\n🎄 *' + title + '* başladı!\nYukarıdaki ortak linke tıklayın, listeden kendi adınızı seçip size özel gönderdiğim 4 haneli PIN şifrenizi girerek kime hediye alacağınızı öğrenin!';
      var groupWaBtn = document.getElementById('share-group-wa-btn');
      groupWaBtn.href = 'https://api.whatsapp.com/send?text=' + encodeURIComponent(groupWaText);

      var container = document.getElementById('participant-pins-container');
      container.innerHTML = '';

      adminPinList.forEach(function (item) {
        var card = document.createElement('div');
        card.className = 'p-3.5 rounded-xl bg-slate-900 border border-slate-800 flex items-center justify-between gap-3';

        var info = document.createElement('div');
        info.innerHTML = '<div class="font-bold text-white text-sm sm:text-base">' + item.name + '</div>' +
                         '<div class="text-xs text-slate-400">Kişisel PIN: <span class="font-mono font-bold text-amber-300 text-sm tracking-widest">' + item.pin + '</span></div>';

        var waPinBtn = document.createElement('a');
        var pinMsg = '🎅 Merhaba *' + item.name + '*!\n"' + title + '" için senin gizli giriş PIN şifren: *' + item.pin + '*\n\nGruptaki çekiliş linkine girip kendi adını seçerek bu şifreyle zarfını açabilirsin. (Kimseyle paylaşma!)';
        waPinBtn.href = 'https://api.whatsapp.com/send?text=' + encodeURIComponent(pinMsg);
        waPinBtn.target = '_blank';
        waPinBtn.rel = 'noopener noreferrer';
        waPinBtn.className = 'px-3.5 py-2 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-xs font-semibold text-white shrink-0';
        waPinBtn.textContent = '📲 PIN Gönder';

        card.appendChild(info);
        card.appendChild(waPinBtn);
        container.appendChild(card);
      });
    }

    function copyGroupLink() {
      var btn = document.getElementById('copy-group-link-btn');
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(generatedGroupUrl).then(function () {
          btn.textContent = '✓ Grup Linki Kopyalandı!';
          setTimeout(function () { btn.textContent = '📋 Grup Linkini Kopyala'; }, 2200);
        }).catch(function () {
          prompt('Grup linkini kopyalayın:', generatedGroupUrl);
        });
      } else {
        prompt('Grup linkini kopyalayın:', generatedGroupUrl);
      }
    }

    function resetToSetup() {
      document.getElementById('links-view').classList.add('hidden');
      document.getElementById('setup-view').classList.remove('hidden');
    }

    // --- ORTAK GRUP LİNKİ AÇILDIĞINDA (#g=...) ---
    function checkIncomingGroupLink() {
      var fullUrl = window.location.href;
      var match = fullUrl.match(/[#?&]g=([0-9a-fA-F]+)/);
      if (!match) return false;

      var data = decodeGroupPayload(match[1]);
      if (!data || !Array.isArray(data.p) || data.p.length < 3) return false;

      loadedGroupData = data;
      document.getElementById('setup-view').classList.add('hidden');
      document.getElementById('links-view').classList.add('hidden');
      document.getElementById('participant-view').classList.remove('hidden');

      document.getElementById('group-view-title').textContent = data.t || 'Yılbaşı Hediye Çekilişi';
      document.getElementById('group-view-meta').textContent = data.b ? ('📌 ' + data.b) : 'Adını seç ve PIN kodunu gir';

      var sel = document.getElementById('participant-select');
      sel.innerHTML = '';
      data.p.forEach(function (entry, idx) {
        var opt = document.createElement('option');
        opt.value = idx;
        opt.textContent = entry.n;
        sel.appendChild(opt);
      });

      return true;
    }

    function unlockMatchWithPin() {
      if (!loadedGroupData) return;
      var errEl = document.getElementById('pin-error');
      errEl.classList.add('hidden');

      var idx = Number(document.getElementById('participant-select').value);
      var pin = document.getElementById('pin-input').value.trim();

      if (pin.length !== 4) {
        errEl.textContent = 'Lütfen 4 haneli PIN şifreni eksiksiz gir.';
        errEl.classList.remove('hidden');
        return;
      }

      var entry = loadedGroupData.p[idx];
      var targetName = decryptTargetWithPin(entry.e, pin);

      if (!targetName) {
        errEl.textContent = 'PIN kodu hatalı! Lütfen sana gönderilen 4 haneli şifreyi kontrol et.';
        errEl.classList.remove('hidden');
        return;
      }

      document.getElementById('pin-login-box').classList.add('hidden');
      document.getElementById('match-revealed-box').classList.remove('hidden');
      document.getElementById('revealed-giver-name').textContent = entry.n;
      document.getElementById('revealed-target-name').textContent = targetName;

      var noteKey = 'yb_note_' + loadedGroupData.t + '_' + entry.n;
      document.getElementById('my-gift-note').value = localStorage.getItem(noteKey) || '';
    }

    function lockBackToPin() {
      document.getElementById('pin-input').value = '';
      document.getElementById('pin-error').classList.add('hidden');
      document.getElementById('match-revealed-box').classList.add('hidden');
      document.getElementById('pin-login-box').classList.remove('hidden');
    }

    function copyMyNote() {
      var idx = Number(document.getElementById('participant-select').value);
      var giverName = loadedGroupData.p[idx].n;
      var noteText = document.getElementById('my-gift-note').value.trim();
      if (!noteText) {
        alert('Önce kutucuğa hediye ipucu veya notunuzu yazın.');
        return;
      }
      localStorage.setItem('yb_note_' + loadedGroupData.t + '_' + giverName, noteText);
      var formatted = '🎁 ' + giverName + ' (Hediye İpucu): "' + noteText + '"';
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(formatted).then(function () {
          var badge = document.getElementById('note-saved-badge');
          badge.classList.remove('hidden');
          setTimeout(function () { badge.classList.add('hidden'); }, 2200);
        });
      }
    }

    function shareNoteWa() {
      var idx = Number(document.getElementById('participant-select').value);
      var giverName = loadedGroupData.p[idx].n;
      var noteText = document.getElementById('my-gift-note').value.trim();
      if (!noteText) {
        alert('Önce kutucuğa hediye ipucu veya notunuzu yazın.');
        return;
      }
      localStorage.setItem('yb_note_' + loadedGroupData.t + '_' + giverName, noteText);
      var msg = '🎁 *' + giverName + '* yılbaşı çekilişi için hediye ipucu bıraktı:\n\n"' + noteText + '"';
      window.open('https://api.whatsapp.com/send?text=' + encodeURIComponent(msg), '_blank', 'noopener,noreferrer');
    }

    function goHome(e) {
      e.preventDefault();
      window.location.href = getBaseUrl();
    }

    if (!checkIncomingGroupLink()) {
      renderParticipants();
    }
    window.addEventListener('hashchange', checkIncomingGroupLink);
  </script>
</body>
</html>

