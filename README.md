<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>게임 통합 계산기 (회피율 · 역순)</title>
<style>
  * { box-sizing: border-box; font-family: 'Malgun Gothic', '맑은 고딕', sans-serif; }
  body { background-color: #f0f2f5; display: flex; justify-content: center; align-items: center; min-height: 100vh; margin: 0; padding: 20px; }
  .calculator-card { background: #ffffff; width: 100%; max-width: 480px; border-radius: 16px; box-shadow: 0 8px 24px rgba(0, 0, 0, 0.08); padding: 28px; }
  .tab-menu { display: flex; background-color: #f1f5f9; padding: 5px; border-radius: 12px; margin-bottom: 24px; gap: 5px; }
  .tab-btn { flex: 1; padding: 10px 12px; border: none; background: transparent; border-radius: 8px; font-size: 14px; font-weight: bold; color: #64748b; cursor: pointer; transition: all 0.2s; }
  .tab-btn.active { background-color: #ffffff; color: #2563eb; box-shadow: 0 2px 6px rgba(0, 0, 0, 0.06); }
  .tab-content { display: none; }
  .tab-content.active { display: block; }
  h2 { margin: 0 0 8px 0; font-size: 21px; color: #1a1a1a; text-align: center; line-height: 1.35; }
  .credit { display: block; font-size: 12px; font-weight: normal; color: #888888; margin-top: 4px; }
  p.subtitle { margin: 0 0 22px 0; font-size: 13px; color: #666; text-align: center; }
  .input-group { margin-bottom: 16px; }
  .input-group label { display: block; font-size: 13px; font-weight: bold; color: #333; margin-bottom: 6px; }
  .input-wrapper { display: flex; gap: 6px; }
  .input-group input[type="number"] { width: 100%; padding: 10px 12px; font-size: 15px; border: 1.5px solid #dce0e6; border-radius: 8px; transition: border-color 0.2s; }
  .input-group input[type="number"]:focus { outline: none; border-color: #4a6cf7; }
  button.reset-btn { padding: 0 12px; background-color: #e5e7eb; color: #374151; border: none; border-radius: 8px; font-weight: bold; font-size: 13px; cursor: pointer; white-space: nowrap; transition: background-color 0.2s; }
  button.reset-btn:hover { background-color: #d1d5db; }
  .row { display: flex; gap: 12px; }
  .row .input-group { flex: 1; }
  .checkbox-group { display: flex; align-items: center; background: #f8f9fa; padding: 12px; border-radius: 8px; margin-bottom: 24px; cursor: pointer; border: 1px solid #e9ecef; }
  .checkbox-group input { width: 18px; height: 18px; margin-right: 10px; cursor: pointer; }
  .checkbox-group span { font-size: 14px; color: #333; font-weight: bold; }
  .result-box { background: #f4f7ff; border: 1.5px solid #d6e2ff; border-radius: 12px; padding: 18px; }
  .result-item { display: flex; justify-content: space-between; align-items: center; margin-bottom: 12px; }
  .result-item:last-child { margin-bottom: 0; padding-top: 12px; border-top: 1px dashed #c2d4ff; }
  .result-label { font-size: 14px; color: #444; }
  .result-value { font-size: 18px; font-weight: bold; color: #1a1a1a; }
  .highlight-blue { font-size: 21px; color: #2563eb; }
  .highlight-red { font-size: 20px; color: #e11d48; }
  .badge { font-size: 11px; background: #dbeafe; color: #1e40af; padding: 2px 6px; border-radius: 4px; margin-left: 6px; vertical-align: middle; }
  .speed-compare-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
  .speed-card { background: #f4f7ff; border: 1.5px solid #d6e2ff; border-radius: 12px; padding: 14px; }
  .speed-card-title { font-size: 13px; font-weight: bold; color: #1e40af; text-align: center; padding-bottom: 8px; margin-bottom: 10px; border-bottom: 1px solid #d6e2ff; }
  .speed-card .result-item { margin-bottom: 8px; }
  .speed-card .result-label { font-size: 12px; }
  .speed-card .result-value { font-size: 15px; }
  .speed-card .result-item:last-child { flex-direction: column; align-items: center; gap: 4px; padding-top: 10px; }
  .speed-card .highlight-blue { font-size: 17px; }
</style>
</head>
<body>
<div class="calculator-card">
  <div class="tab-menu">
    <button class="tab-btn active" onclick="openTab('dodgeTab', this)">🎯 회피율 · 명중률</button>
    <button class="tab-btn" onclick="openTab('speedTab', this)">⚡ 역순 계산기</button>
  </div>
  <div id="dodgeTab" class="tab-content active">
    <h2>🌿에덴🌿<br>회피율 · 명중률 계산기<span class="credit">by 윤꼬미</span></h2>
    <p class="subtitle">수치를 입력하면 실시간으로 확률이 계산됩니다.</p>
    <div class="row">
      <div class="input-group"><label for="atkDex">공격자 순발력</label><input type="number" id="atkDex" value="240" min="1" oninput="calculateDodge()"></div>
      <div class="input-group"><label for="defDex">방어자 순발력</label><input type="number" id="defDex" value="100" min="1" oninput="calculateDodge()"></div>
    </div>
    <div class="row">
      <div class="input-group"><label for="atkHitBonus">공격자 명중률 보정 (%)</label><input type="number" id="atkHitBonus" value="0" step="0.1" oninput="calculateDodge()"></div>
      <div class="input-group"><label for="defDodgeBonus">방어자 회피율 보정 (%)</label><input type="number" id="defDodgeBonus" value="0" step="0.1" oninput="calculateDodge()"></div>
    </div>
    <label class="checkbox-group"><input type="checkbox" id="isBow" onchange="calculateDodge()"><span>🏹 활 무기 공격 (명중률 추가 -20% 감소)</span></label>
    <div class="result-box">
      <div class="result-item"><span class="result-label">기본 회피율 <span class="badge">5%~75% 보정</span></span><span class="result-value" id="baseDodge">34.86%</span></div>
      <div class="result-item"><span class="result-label"><strong>최종 방어자 회피율</strong></span><span class="result-value highlight-blue" id="finalDodge">34.86%</span></div>
      <div class="result-item"><span class="result-label"><strong>최종 공격자 명중률</strong></span><span class="result-value highlight-red" id="finalHit">65.14%</span></div>
    </div>
  </div>
  <div id="speedTab" class="tab-content">
    <h2>🌿에덴🌿<br>역순 계산기<span class="credit">by 윤꼬미</span></h2>
    <p class="subtitle">두 대상의 기본 순발력을 입력해 한눈에 비교하세요.</p>
    <div class="row">
      <div class="input-group"><label for="baseSpeed1">대상 ① 기본순</label><div class="input-wrapper"><input type="number" id="baseSpeed1" placeholder="숫자 입력" oninput="calculateSpeed(1)"><button class="reset-btn" onclick="resetSpeed(1)">초기화</button></div></div>
      <div class="input-group"><label for="baseSpeed2">대상 ② 기본순</label><div class="input-wrapper"><input type="number" id="baseSpeed2" placeholder="숫자 입력" oninput="calculateSpeed(2)"><button class="reset-btn" onclick="resetSpeed(2)">초기화</button></div></div>
    </div>
    <div class="speed-compare-grid">
      <div class="speed-card">
        <div class="speed-card-title">대상 ① 결과</div>
        <div class="result-item"><span class="result-label">위 (+20)</span><span class="result-value" id="upResult1">0</span></div>
        <div class="result-item"><span class="result-label">아래 ((+20)×0.9)</span><span class="result-value" id="downResult1">0</span></div>
        <div class="result-item"><span class="result-label"><strong>총 역순 범위</strong></span><span class="result-value highlight-blue" id="rangeResult1">0</span></div>
      </div>
      <div class="speed-card">
        <div class="speed-card-title">대상 ② 결과</div>
        <div class="result-item"><span class="result-label">위 (+20)</span><span class="result-value" id="upResult2">0</span></div>
        <div class="result-item"><span class="result-label">아래 ((+20)×0.9)</span><span class="result-value" id="downResult2">0</span></div>
        <div class="result-item"><span class="result-label"><strong>총 역순 범위</strong></span><span class="result-value highlight-blue" id="rangeResult2">0</span></div>
      </div>
    </div>
  </div>
</div>

<script>
  function openTab(tabId, btnElement) {
    document.querySelectorAll('.tab-content').forEach(c => c.classList.remove('active'));
    document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
    document.getElementById(tabId).classList.add('active');
    btnElement.classList.add('active');
  }
  function calculateDodge() {
    const atkDex = parseFloat(document.getElementById('atkDex').value) || 0;
    const defDex = parseFloat(document.getElementById('defDex').value) || 0;
    const atkHitBonus = parseFloat(document.getElementById('atkHitBonus').value) || 0;
    const defDodgeBonus = parseFloat(document.getElementById('defDodgeBonus').value) || 0;
    const isBow = document.getElementById('isBow').checked;
    if (atkDex <= 0 || defDex <= 0) {
      ['baseDodge', 'finalDodge', 'finalHit'].forEach(id => document.getElementById(id).innerText = '0.00%');
      return;
    }
    const diff = Math.abs(defDex - atkDex);
    const baseDodge = Math.min(75, Math.max(5, Math.sqrt(diff / 200) * (defDex / atkDex) * 100));
    const finalDodge = Math.min(100, Math.max(0, baseDodge + defDodgeBonus - atkHitBonus + (isBow ? 20 : 0)));
    document.getElementById('baseDodge').innerText = baseDodge.toFixed(2) + '%';
    document.getElementById('finalDodge').innerText = finalDodge.toFixed(2) + '%';
    document.getElementById('finalHit').innerText = (100 - finalDodge).toFixed(2) + '%';
  }
  function calculateSpeed(num) {
    const inputVal = document.getElementById('baseSpeed' + num).value;
    const base = parseFloat(inputVal);
    const upEl = document.getElementById('upResult' + num);
    const downEl = document.getElementById('downResult' + num);
    const rangeEl = document.getElementById('rangeResult' + num);
    if (inputVal === '' || isNaN(base) || base === 0) {
      upEl.textContent = downEl.textContent = rangeEl.textContent = '0';
      return;
    }
    const up = Math.round((base + 20) * 100) / 100;
    const down = Math.round(((base + 20) * 0.9) * 100) / 100;
    upEl.textContent = up;
    downEl.textContent = down;
    rangeEl.textContent = `${down} ~ ${up}`;
  }
  function resetSpeed(num) {
    const el = document.getElementById('baseSpeed' + num);
    el.value = '';
    calculateSpeed(num);
    el.focus();
  }
  calculateDodge();
</script>
</body>
</html>
