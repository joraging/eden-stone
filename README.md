<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>에덴부족 올인원 통합 계산기</title>
<style>
:root {
  --bg-page: #f4f4f5;
  --bg-card: #ffffff;
  --bg-sec: #fafafa;
  --bg-tab: #e4e4e7;
  --bg-tab-act: #ffffff;
  --bg-input: #ffffff;
  --bg-res: #f4f4f5;
  --bg-subcard: #ffffff;
  --border: #e4e4e7;
  --border-in: #d4d4d8;
  --text-main: #18181b;
  --text-sub: #71717a;
  --danger: #dc2626;
  --th-bg: #e4e4e7;
  --shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.06);
}
body.dark {
  --bg-page: #09090b;
  --bg-card: #18181b;
  --bg-sec: #222226;
  --bg-tab: #121215;
  --bg-tab-act: #27272a;
  --bg-input: #141417;
  --bg-res: #27272a;
  --bg-subcard: #18181b;
  --border: #2e2e33;
  --border-in: #3f3f46;
  --text-main: #f4f4f5;
  --text-sub: #a1a1aa;
  --danger: #f87171;
  --th-bg: #323238;
  --shadow: 0 10px 30px -5px rgba(0, 0, 0, 0.5);
}
body {
  font-family: 'Malgun Gothic', -apple-system, BlinkMacSystemFont, sans-serif;
  background: var(--bg-page);
  color: var(--text-main);
  padding: 16px;
  display: flex;
  justify-content: center;
  margin: 0;
  transition: background 0.2s, color 0.2s;
}
.box {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: 16px;
  padding: 24px 20px;
  width: 100%;
  max-width: 530px;
  box-shadow: var(--shadow);
  box-sizing: border-box;
  position: relative;
}
.theme-btn {
  position: absolute;
  top: 16px;
  right: 16px;
  background: var(--bg-sec);
  color: var(--text-main);
  border: 1px solid var(--border-in);
  border-radius: 20px;
  padding: 6px 13px;
  font-size: 13px;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.15s;
}
.theme-btn:hover { opacity: 0.85; }
h2 {
  text-align: center;
  color: var(--text-main);
  margin: 12px 0 16px;
  font-size: 23px;
  font-weight: 800;
  letter-spacing: -0.3px;
  line-height: 1.35;
}
.credit {
  display: block;
  font-size: 13px;
  font-weight: 500;
  color: var(--text-sub);
  margin-top: 4px;
}
.tabs {
  display: flex;
  gap: 5px;
  background: var(--bg-tab);
  padding: 5px;
  border-radius: 12px;
  margin-bottom: 12px;
}
.tab-btn {
  flex: 1;
  padding: 11px 4px;
  border: none;
  border-radius: 9px;
  font-size: 15.5px;
  font-weight: 700;
  cursor: pointer;
  background: transparent;
  color: var(--text-sub);
  transition: all 0.15s ease;
}
.tab-btn:hover { color: var(--text-main); }
.tab-btn.active {
  background: var(--bg-tab-act);
  color: var(--text-main);
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.12);
}
.reset-bar {
  display: flex;
  justify-content: flex-end;
  margin-bottom: 9px;
}
.reset-btn {
  background: var(--bg-sec);
  color: var(--text-sub);
  border: 1px solid var(--border-in);
  border-radius: 7px;
  padding: 6px 11px;
  font-size: 13.5px;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.15s;
}
.reset-btn:hover {
  color: var(--text-main);
  border-color: var(--text-main);
}
.tab-content { display: none; }
.tab-content.active { display: block; }
.section {
  background: var(--bg-sec);
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 15px;
  margin-bottom: 12px;
}
.sec-title {
  font-weight: 700;
  color: var(--text-main);
  margin-bottom: 11px;
  font-size: 16.5px;
}
.row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
  font-size: 15.5px;
  color: var(--text-main);
  gap: 6px;
}
.row:last-child { margin-bottom: 0; }
.grp { display: flex; align-items: center; gap: 6px; white-space: nowrap; }
.num-in {
  width: 78px;
  padding: 7px 8px;
  border: 1px solid var(--border-in);
  background: var(--bg-input);
  border-radius: 7px;
  text-align: right;
  font-size: 16px;
  font-weight: 600;
  color: var(--text-main);
}
.num-in:focus { outline: none; border-color: var(--text-main); }
.e-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 6px;
  text-align: center;
  font-size: 13px;
  font-weight: 600;
  color: var(--text-sub);
  margin-top: 8px;
}
.e-grid .num-in { width: 82%; text-align: center; margin-top: 4px; }
.res-box {
  background: var(--bg-res);
  border: 1px solid var(--border-in);
  border-radius: 12px;
  padding: 17px;
  margin-top: 12px;
  color: var(--text-main);
}
.res-spd { padding: 13px; margin-top: 10px; }
.res-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
  font-size: 15.5px;
}
.res-row:last-child { margin-bottom: 0; }
.res-big { font-size: 21px; font-weight: 800; color: var(--text-main); }
.spd-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
.spd-card {
  background: var(--bg-sec);
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 14px;
}
.spd-card-title {
  font-size: 16px;
  font-weight: 700;
  color: var(--text-main);
  margin-bottom: 10px;
  text-align: center;
}
.g-box {
  background: var(--bg-subcard);
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 11px;
  margin-top: 12px;
}
.g-title {
  font-size: 14px;
  font-weight: 700;
  color: var(--text-main);
  margin-bottom: 8px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.g-select {
  background: var(--bg-sec);
  color: var(--text-main);
  border: 1px solid var(--border-in);
  border-radius: 6px;
  padding: 4px 8px;
  font-size: 12.5px;
  font-weight: 700;
}
.g-table { width: 100%; border-collapse: collapse; font-size: 13.5px; text-align: center; }
.g-table th {
  background: var(--th-bg);
  color: var(--text-main);
  padding: 6px 4px;
  font-weight: 700;
  border-bottom: 1px solid var(--border);
}
.g-table td {
  padding: 5px 4px;
  border-bottom: 1px solid var(--border);
  color: var(--text-main);
  font-weight: 500;
}
.g-table tr:last-child td { border-bottom: none; }
.warn { color: var(--danger) !important; font-weight: 700 !important; }
.chk-lbl { display: flex; align-items: center; gap: 7px; font-size: 15.5px; cursor: pointer; color: var(--text-main); }
.chk-lbl input { width: 18px; height: 18px; }
.note { font-size: 13.5px; color: var(--text-sub); margin-top: 12px; line-height: 1.5; text-align: center; }

#tab-dmg .section { padding: 13px; margin-bottom: 10px; }
#tab-dmg .sec-title { font-size: 14.5px; margin-bottom: 9px; }
#tab-dmg .row { font-size: 14px; margin-bottom: 8px; }
#tab-dmg .num-in { width: 68px; padding: 5px 7px; font-size: 14px; }
#tab-dmg .res-box { padding: 14px; }
#tab-dmg .res-row { font-size: 14px; margin-bottom: 6px; }
#tab-dmg .res-big { font-size: 18.5px; }
#tab-dmg .note { font-size: 12px; }
</style>
</head>
<body>
<div class="box">
<button type="button" id="themeBtn" class="theme-btn" onclick="toggleTheme()">🌙 다크모드</button>
<h2>🌿 에덴 올인원 계산기<span class="credit">by 윤꼬미</span></h2>

<div class="tabs">
  <button type="button" id="btn-evd" class="tab-btn active" onclick="openTab('evd')">🎯 회피 · 명중</button>
  <button type="button" id="btn-spd" class="tab-btn" onclick="openTab('spd')">⚡ 역순 비교</button>
  <button type="button" id="btn-dmg" class="tab-btn" onclick="openTab('dmg')">⚔️ 데미지 · 가드</button>
</div>

<div class="reset-bar">
  <button type="button" class="reset-btn" onclick="resetCurrentTab()">↺ 현재 탭 초기화</button>
</div>

<!-- 1. 회피율 & 명중률 탭 -->
<div id="tab-evd" class="tab-content active">
  <div class="section">
    <div class="sec-title">🏹 공격자 설정</div>
    <div class="row"><label for="atkDex">공격자 순발력</label><input type="number" class="num-in" id="atkDex" value="0" min="0" oninput="calculateDodge()"></div>
    <div class="row"><label for="atkHitBonus">공격자 명중률 보정 (%)</label><input type="number" class="num-in" id="atkHitBonus" value="0" step="0.1" oninput="calculateDodge()"></div>
    <div class="row"><label class="chk-lbl"><input type="checkbox" id="isBow" onchange="calculateDodge()"> 활 무기 공격 (명중률 추가 -20%)</label></div>
  </div>
  <div class="section">
    <div class="sec-title">🛡️ 방어자 설정</div>
    <div class="row"><label for="defDex">방어자 순발력</label><input type="number" class="num-in" id="defDex" value="0" min="0" oninput="calculateDodge()"></div>
    <div class="row"><label for="defDodgeBonus">방어자 회피율 보정 (%)</label><input type="number" class="num-in" id="defDodgeBonus" value="0" step="0.1" oninput="calculateDodge()"></div>
  </div>
  <div class="res-box">
    <div class="res-row"><span>기본 회피율 (5%~75% 보정):</span><span id="baseDodge" style="font-weight:700;">0.00%</span></div>
    <hr style="border:none;border-top:1px dashed var(--border-in);margin:10px 0;">
    <div class="res-row"><span>최종 방어자 회피율:</span><span class="res-big" id="finalDodge">0.00%</span></div>
    <div class="res-row"><span>최종 공격자 명중률:</span><span class="res-big" id="finalHit">0.00%</span></div>
  </div>
  <div class="note">순발력 차이에 따른 기본 회피율(5%~75% 제한)에 보정치 및 활(-20%)을 반영합니다.</div>
</div>

<!-- 2. 역순 비교 계산기 탭 -->
<div id="tab-spd" class="tab-content">
  <div class="spd-grid">
    <div class="spd-card">
      <div class="spd-card-title">대상 A 순발력</div>
      <div class="row"><label>기준 순발</label><input type="number" class="num-in" id="s_agi1" value="0" oninput="calcSpd()"></div>
      <div class="res-box res-spd">
        <div class="res-row"><span>상향(+20):</span><b id="s_up1">0</b></div>
        <div class="res-row"><span>하향(×0.9):</span><b id="s_dn1">0</b></div>
        <div class="res-row"><span>변동 범위:</span><b id="s_rng1">0 ~ 0</b></div>
      </div>
    </div>
    <div class="spd-card">
      <div class="spd-card-title">대상 B 순발력</div>
      <div class="row"><label>기준 순발</label><input type="number" class="num-in" id="s_agi2" value="0" oninput="calcSpd()"></div>
      <div class="res-box res-spd">
        <div class="res-row"><span>상향(+20):</span><b id="s_up2">0</b></div>
        <div class="res-row"><span>하향(×0.9):</span><b id="s_dn2">0</b></div>
        <div class="res-row"><span>변동 범위:</span><b id="s_rng2">0 ~ 0</b></div>
      </div>
    </div>
  </div>
  <div class="note">기준 순발 입력 시 상향(순발+20)과 하향((순발+20)×0.9) 역순 구간을 나란히 비교합니다.</div>
</div>

<!-- 3. 데미지 & 가드 계산기 탭 -->
<div id="tab-dmg" class="tab-content">
  <div class="section">
    <div class="sec-title">⚔️ 공격자 (캐릭터 / 페트)</div>
    <div class="row"><label>상태창 공격력 / 레벨</label><div class="grp">공 <input type="number" class="num-in" id="d_atk" value="0" oninput="calcDmg()"> Lv <input type="number" class="num-in" id="d_atkLv" value="0" oninput="calcDmg()"></div></div>
    <div class="e-grid">
      <div>지(땅)<br><input type="number" class="num-in" id="d_aE" value="0" min="0" max="10" oninput="calcDmg()"></div>
      <div>수(물)<br><input type="number" class="num-in" id="d_aW" value="0" min="0" max="10" oninput="calcDmg()"></div>
      <div>화(불)<br><input type="number" class="num-in" id="d_aF" value="0" min="0" max="10" oninput="calcDmg()"></div>
      <div>풍(바람)<br><input type="number" class="num-in" id="d_aA" value="0" min="0" max="10" oninput="calcDmg()"></div>
    </div>
  </div>
  <div class="section">
    <div class="sec-title">🛡️ 방어자 (대상)</div>
    <div class="row"><label>상태창 방어력 / 레벨</label><div class="grp">방 <input type="number" class="num-in" id="d_def" value="0" oninput="calcDmg()"> Lv <input type="number" class="num-in" id="d_defLv" value="0" oninput="calcDmg()"></div></div>
    <div class="e-grid">
      <div>지(땅)<br><input type="number" class="num-in" id="d_dE" value="0" min="0" max="10" oninput="calcDmg()"></div>
      <div>수(물)<br><input type="number" class="num-in" id="d_dW" value="0" min="0" max="10" oninput="calcDmg()"></div>
      <div>화(불)<br><input type="number" class="num-in" id="d_dF" value="0" min="0" max="10" oninput="calcDmg()"></div>
      <div>풍(바람)<br><input type="number" class="num-in" id="d_dA" value="0" min="0" max="10" oninput="calcDmg()"></div>
    </div>
  </div>
  <div class="section">
    <div class="sec-title">⚙️ 세부 보정 설정</div>
    <div class="row"><label>방어 계수 / 스킬 배율</label><div class="grp">방계수 <input type="number" class="num-in" id="d_defRatio" value="0.75" step="0.05" oninput="calcDmg()"> 배율 <input type="number" class="num-in" id="d_skillMult" value="1.0" step="0.1" oninput="calcDmg()"></div></div>
    <div class="row"><label>서버 피해량 보정 (-17% = 0.83)</label><input type="number" class="num-in" id="d_dmgRate" value="0.83" step="0.01" oninput="calcDmg()"></div>
  </div>
  <div class="res-box">
    <div class="res-row"><span>속성 상성 배율:</span><span id="d_elemRes" style="font-weight:700;">1.00배 (0.0%)</span></div>
    <div class="res-row"><span>기대 기본 데미지 (보정 적용):</span><span id="d_baseDmg" style="font-weight:700;">0</span></div>
    <hr style="border:none;border-top:1px dashed var(--border-in);margin:9px 0;">
    <div class="res-row"><span>일반 공격 (노크리):</span><span class="res-big" id="d_normDmg">0 ~ 0</span></div>
    <div class="res-row"><span>크리티컬 공격:</span><span class="res-big" id="d_critDmg">0 ~ 0</span></div>
    <div class="g-box">
      <div class="g-title"><span>🛡️ 가드 시 확률별 피해량</span><select id="d_guardTarget" class="g-select" onchange="calcDmg()"><option value="norm">일반 공격 기준</option><option value="crit">크리티컬 기준</option></select></div>
      <table class="g-table"><thead><tr><th>확률</th><th>피해 비율</th><th>예상 피해량 (최소~최대)</th></tr></thead><tbody id="d_guardBody"></tbody></table>
    </div>
  </div>
  <div class="note">속성 칸은 0~10 입력 (모두 0이면 무상성) / 최종 피해량 0.83(-17%) 및 난수(15/16~17/16) 반영</div>
</div>
</div>

<script>
var currentTab = 'evd';

function valOf(id) { return parseFloat(document.getElementById(id).value) || 0; }

function toggleTheme() {
  var isDark = document.body.classList.toggle('dark');
  document.getElementById('themeBtn').innerText = isDark ? '☀️ 모노톤' : '🌙 다크모드';
  try { localStorage.setItem('eden_calc_theme', isDark ? 'dark' : 'mono'); } catch (e) {}
}

(function initTheme() {
  try {
    if (localStorage.getItem('eden_calc_theme') === 'dark') {
      document.body.classList.add('dark');
      document.getElementById('themeBtn').innerText = '☀️ 모노톤';
    }
  } catch (e) {}
})();

function openTab(t) {
  currentTab = t;
  ['evd', 'spd', 'dmg'].forEach(function(k) {
    document.getElementById('tab-' + k).classList.toggle('active', k === t);
    document.getElementById('btn-' + k).classList.toggle('active', k === t);
  });
}

function resetCurrentTab() {
  if (currentTab === 'evd') {
    document.getElementById('atkDex').value = 0;
    document.getElementById('atkHitBonus').value = 0;
    document.getElementById('isBow').checked = false;
    document.getElementById('defDex').value = 0;
    document.getElementById('defDodgeBonus').value = 0;
    calculateDodge();
  } else if (currentTab === 'spd') {
    document.getElementById('s_agi1').value = 0;
    document.getElementById('s_agi2').value = 0;
    calcSpd();
  } else if (currentTab === 'dmg') {
    document.getElementById('d_atk').value = 0;
    document.getElementById('d_atkLv').value = 0;
    ['d_aE', 'd_aW', 'd_aF', 'd_aA', 'd_dE', 'd_dW', 'd_dF', 'd_dA'].forEach(function(id) {
      document.getElementById(id).value = 0;
    });
    document.getElementById('d_def').value = 0;
    document.getElementById('d_defLv').value = 0;
    document.getElementById('d_defRatio').value = 0.75;
    document.getElementById('d_skillMult').value = 1.0;
    document.getElementById('d_dmgRate').value = 0.83;
    document.getElementById('d_guardTarget').value = 'norm';
    calcDmg();
  }
}

function calculateDodge() {
  const atkDex = parseFloat(document.getElementById('atkDex').value) || 0;
  const defDex = parseFloat(document.getElementById('defDex').value) || 0;
  const atkHitBonus = parseFloat(document.getElementById('atkHitBonus').value) || 0;
  const defDodgeBonus = parseFloat(document.getElementById('defDodgeBonus').value) || 0;
  const isBow = document.getElementById('isBow').checked;

  if (atkDex <= 0 || defDex <= 0) {
    document.getElementById('baseDodge').innerText = '0.00%';
    document.getElementById('finalDodge').innerText = '0.00%';
    document.getElementById('finalHit').innerText = '0.00%';
    return;
  }

  const diff = Math.abs(defDex - atkDex);
  let rawBaseDodge = Math.sqrt(diff / 200) * (defDex / atkDex) * 100;
  let baseDodge = Math.min(75, Math.max(5, rawBaseDodge));
  const bowPenalty = isBow ? 20 : 0;

  let finalDodge = baseDodge + defDodgeBonus - atkHitBonus + bowPenalty;
  finalDodge = Math.min(100, Math.max(0, finalDodge));
  let finalHit = 100 - finalDodge;

  document.getElementById('baseDodge').innerText = baseDodge.toFixed(2) + '%';
  document.getElementById('finalDodge').innerText = finalDodge.toFixed(2) + '%';
  document.getElementById('finalHit').innerText = finalHit.toFixed(2) + '%';
}

function calcSpd() {
  [1, 2].forEach(function(n) {
    var base = valOf('s_agi' + n);
    if (base <= 0) {
      document.getElementById('s_up' + n).innerText = '0';
      document.getElementById('s_dn' + n).innerText = '0';
      document.getElementById('s_rng' + n).innerText = '0 ~ 0';
      return;
    }
    var up = Math.round((base + 20) * 100) / 100;
    var dn = Math.round(((base + 20) * 0.9) * 100) / 100;
    document.getElementById('s_up' + n).innerText = up;
    document.getElementById('s_dn' + n).innerText = dn;
    document.getElementById('s_rng' + n).innerText = dn + ' ~ ' + up;
  });
}

function getElemMult(aE, aW, aF, aA, dE, dW, dF, dA) {
  var p = ((aE * dW - dE * aW) + (aW * dF - dW * aF) + (aF * dA - dF * aA) + (aA * dE - dA * aE)) * 0.5;
  return { mult: 1 + p / 100, pct: p };
}

function calcDmg() {
  var atk = valOf('d_atk'), atkLv = valOf('d_atkLv'), def = valOf('d_def'), defLv = valOf('d_defLv');
  var defRatio = valOf('d_defRatio') || 0.75, skillMult = valOf('d_skillMult') || 1.0, dmgRate = valOf('d_dmgRate') || 0.83;
  var em = getElemMult(valOf('d_aE'), valOf('d_aW'), valOf('d_aF'), valOf('d_aA'), valOf('d_dE'), valOf('d_dW'), valOf('d_dF'), valOf('d_dA'));
  document.getElementById('d_elemRes').innerText = em.mult.toFixed(2) + '배 (' + (em.pct > 0 ? '+' : '') + em.pct.toFixed(1) + '%)';

  if (atk <= 0) {
    document.getElementById('d_baseDmg').innerText = '0';
    document.getElementById('d_normDmg').innerText = '0 ~ 0';
    document.getElementById('d_critDmg').innerText = '0 ~ 0';
    var tbodyEmpty = document.getElementById('d_guardBody'); tbodyEmpty.innerHTML = '';
    [['25%','MISS',false],['25%','10%',false],['20%','20%',false],['15%','30%',false],['10%','40%',false],['5%','50%',true]].forEach(function(r){
      tbodyEmpty.innerHTML += '<tr><td>' + r[0] + '</td><td>' + r[1] + '</td><td' + (r[2] ? ' class="warn"' : '') + '>0</td></tr>';
    });
    return;
  }

  var safeAtkLv = atkLv || 1, safeDefLv = defLv || 1;
  var effAtk = atk * skillMult, realDef = def * defRatio, base = 0;
  if (realDef > effAtk) base = 1;
  else if (effAtk < realDef * (8 / 7)) base = (effAtk / 32) * dmgRate;
  else base = (effAtk - realDef) * 2 * dmgRate;
  var adj = base * em.mult;
  var minD = Math.max(1, Math.floor(adj * 15 / 16)), maxD = Math.max(1, Math.floor(adj * 17 / 16));
  var critB = def * (safeAtkLv / safeDefLv) * 0.5 * dmgRate;
  var minC = Math.max(1, Math.floor(minD + critB)), maxC = Math.max(1, Math.floor(maxD + critB));
  document.getElementById('d_baseDmg').innerText = Math.max(1, Math.round(adj));
  document.getElementById('d_normDmg').innerText = minD + ' ~ ' + maxD;
  document.getElementById('d_critDmg').innerText = minC + ' ~ ' + maxC;
  var isC = document.getElementById('d_guardTarget').value === 'crit', tMin = isC ? minC : minD, tMax = isC ? maxC : maxD;
  var tbody = document.getElementById('d_guardBody'); tbody.innerHTML = '';
  function addGuardRow(prob, label, rate, isWarn) {
    var txt = 'MISS (0)';
    if (rate > 0) {
      var g1 = Math.max(1, Math.floor(tMin * rate)), g2 = Math.max(1, Math.floor(tMax * rate));
      txt = (g1 === g2) ? String(g1) : (g1 + ' ~ ' + g2);
    }
    tbody.innerHTML += '<tr><td>' + prob + '</td><td>' + label + '</td><td' + (isWarn ? ' class="warn"' : '') + '>' + txt + '</td></tr>';
  }
  addGuardRow('25%', 'MISS', 0, false); addGuardRow('25%', '10%', 0.10, false); addGuardRow('20%', '20%', 0.20, false);
  addGuardRow('15%', '30%', 0.30, false); addGuardRow('10%', '40%', 0.40, false); addGuardRow('5%', '50%', 0.50, true);
}

calculateDodge();
calcSpd();
calcDmg();
</script>
</body>
</html>
