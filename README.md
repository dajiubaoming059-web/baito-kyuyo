[index.html](https://github.com/user-attachments/files/29326438/index.html)
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>バイト給与計算</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@tabler/icons-webfont@latest/tabler-icons.min.css">
<style>
:root{
  --bg:#ffffff;--bg2:#f7f7f5;--bg3:#efefeb;
  --text:#1a1a1a;--text2:#666;--text3:#999;
  --border:rgba(0,0,0,0.12);--border2:rgba(0,0,0,0.25);
  --danger:#dc2626;--danger-bg:#fef2f2;
  --warning:#d97706;--warning-bg:#fffbeb;
  --success:#059669;--success-bg:#ecfdf5;
  --info:#2563eb;--info-bg:#eff6ff;
  --green:#1D9E75;--green-dark:#0F6E56;
  --r:12px;--r2:8px;
}
@media(prefers-color-scheme:dark){:root{
  --bg:#1c1c1e;--bg2:#2c2c2e;--bg3:#3a3a3c;
  --text:#f2f2f7;--text2:#aeaeb2;--text3:#636366;
  --border:rgba(255,255,255,0.12);--border2:rgba(255,255,255,0.25);
  --danger:#ff6b6b;--danger-bg:#3d1515;
  --warning:#fbbf24;--warning-bg:#3d2800;
  --success:#34d399;--success-bg:#0d2d1f;
  --info:#60a5fa;--info-bg:#0d1f3d;
}}
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;background:var(--bg2);color:var(--text);font-size:15px;line-height:1.6;min-height:100vh}
.wrap{max-width:740px;margin:0 auto;padding:1.5rem 1rem;display:flex;flex-direction:column;gap:1rem}
.card{background:var(--bg);border:0.5px solid var(--border);border-radius:var(--r);padding:1.25rem}
.sec{font-size:14px;font-weight:500;color:var(--text2);margin-bottom:1rem}
label{font-size:13px;color:var(--text2);display:block;margin-bottom:4px}
input,select{width:100%;padding:8px 10px;border:0.5px solid var(--border);border-radius:var(--r2);background:var(--bg);color:var(--text);font-size:14px;outline:none;transition:border-color .15s}
input:focus,select:focus{border-color:var(--green)}
button{padding:7px 14px;border:0.5px solid var(--border);border-radius:var(--r2);background:var(--bg);color:var(--text);font-size:13px;cursor:pointer;display:inline-flex;align-items:center;gap:6px;transition:background .15s,border-color .15s;white-space:nowrap}
button:hover{background:var(--bg2);border-color:var(--border2)}
button:active{transform:scale(.98)}
.btn-green{background:var(--green);color:#fff;border-color:var(--green)}
.btn-green:hover{background:var(--green-dark);border-color:var(--green-dark)}
.btn-google{background:#fff;color:#3c4043;border:1px solid #dadce0;font-weight:500}
.btn-google:hover{background:#f8f9fa}
.btn-ghost{border:none;color:var(--danger);padding:6px 8px;background:transparent}
.btn-ghost:hover{background:var(--danger-bg)}
.g2{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.g3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:12px}
@media(max-width:520px){.g2,.g3{grid-template-columns:1fr}}
.metric{background:var(--bg2);border-radius:var(--r2);padding:1rem}
.metric-label{font-size:13px;color:var(--text2);margin-bottom:4px}
.metric-val{font-size:22px;font-weight:500}
.badge{display:inline-flex;align-items:center;gap:3px;font-size:11px;padding:2px 8px;border-radius:4px;font-weight:500}
.bd{background:var(--danger-bg);color:var(--danger)}
.bw{background:var(--warning-bg);color:var(--warning)}
.bs{background:var(--success-bg);color:var(--success)}
.row{display:flex;justify-content:space-between;align-items:baseline;padding:7px 0;border-bottom:0.5px solid var(--border);font-size:14px}
.row:last-child{border-bottom:none}
table{width:100%;border-collapse:collapse;font-size:13px}
th{text-align:left;padding:6px 8px;font-weight:500;color:var(--text2);border-bottom:0.5px solid var(--border)}
td{padding:8px;border-bottom:0.5px solid var(--border)}
tr:last-child td{border-bottom:none}
details summary{font-size:13px;color:var(--text2);cursor:pointer;list-style:none;user-select:none}
details summary::before{content:"▶ ";font-size:10px}
details[open] summary::before{content:"▼ ";font-size:10px}
.prog-track{background:var(--bg3);border-radius:5px;height:10px;overflow:hidden;margin:10px 0 4px}
.prog-bar{height:100%;border-radius:5px;transition:width .4s,background .4s;background:var(--green)}
.separator{border:none;border-top:0.5px solid var(--border);margin:.25rem 0}
#netSection{display:none}
.alert-card{border:2px solid var(--danger)}
</style>
</head>
<body>
<div class="wrap">

<!-- ヘッダー -->
<div class="card" style="display:flex;align-items:center;justify-content:space-between;padding:1rem 1.25rem">
  <div style="display:flex;align-items:center;gap:10px">
    <i class="ti ti-currency-yen" style="font-size:24px;color:var(--green)"></i>
    <h1 style="font-size:20px;font-weight:500">バイト給与計算</h1>
  </div>
  <span style="font-size:12px;color:var(--text3)">概算値・参考用</span>
</div>

<!-- Googleカレンダー連携 -->
<div class="card">
  <div style="display:flex;align-items:center;gap:8px;margin-bottom:1rem">
    <i class="ti ti-brand-google" style="font-size:18px;color:var(--text2)"></i>
    <p class="sec" style="margin:0">Googleカレンダー連携</p>
  </div>

  <!-- クライアントID設定 -->
  <details id="setupDetails">
    <summary style="font-weight:500;color:var(--text)">① Google Cloud のクライアントIDを設定する</summary>
    <div style="margin-top:12px;display:flex;flex-direction:column;gap:10px">
      <div style="background:var(--info-bg);border-radius:var(--r2);padding:12px;font-size:13px;color:var(--info)">
        Google Calendar APIを使うには、無料のGoogle Cloudアカウントでクライアントを登録する必要があります。
      </div>
      <div style="display:flex;gap:8px">
        <input type="text" id="clientIdInput" placeholder="xxxxxxxxxx.apps.googleusercontent.com" style="flex:1">
        <button class="btn-green" onclick="saveClientId()"><i class="ti ti-check"></i>保存</button>
      </div>
      <details>
        <summary>クライアントIDの取得手順</summary>
        <ol style="font-size:13px;color:var(--text2);margin:10px 0 0;padding-left:1.25rem;line-height:2.2">
          <li><a href="https://console.cloud.google.com/" target="_blank" style="color:var(--green)">Google Cloud Console</a> でプロジェクトを作成</li>
          <li>「APIとサービス」→「ライブラリ」→「Google Calendar API」を有効化</li>
          <li>「認証情報」→「認証情報を作成」→「OAuthクライアントID」</li>
          <li>アプリの種類:「ウェブアプリケーション」</li>
          <li>「承認済みJavaScriptオリジン」にこのファイルを開いているURL（またはfile://）を追加</li>
          <li>作成されたクライアントIDをコピーして上に貼り付け</li>
        </ol>
      </details>
    </div>
  </details>

  <hr class="separator" style="margin:1rem 0">

  <!-- ログイン・取得 -->
  <div id="gcalArea">
    <div style="display:flex;align-items:center;gap:8px;flex-wrap:wrap;margin-bottom:10px">
      <button class="btn-google" id="loginBtn" onclick="signIn()">
        <svg width="18" height="18" viewBox="0 0 24 24" aria-hidden="true"><path fill="#4285F4" d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z"/><path fill="#34A853" d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z"/><path fill="#FBBC05" d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l2.85-2.22.81-.62z"/><path fill="#EA4335" d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z"/></svg>
        Googleでログイン
      </button>
      <button id="logoutBtn" onclick="signOut()" style="display:none;font-size:13px;color:var(--text2)">
        <i class="ti ti-logout"></i>ログアウト
      </button>
      <span id="loginStatus" style="font-size:13px;color:var(--text2)"></span>
    </div>
    <div id="fetchArea" style="display:none">
      <div style="display:flex;gap:8px;flex-wrap:wrap;align-items:flex-end">
        <div style="flex:1;min-width:130px">
          <label>イベント名フィルター</label>
          <input type="text" id="gcalKeyword" placeholder="例：バイト（空欄で全件）">
        </div>
        <div>
          <label>開始月</label>
          <input type="month" id="gcalFrom" style="width:148px">
        </div>
        <div>
          <label>終了月</label>
          <input type="month" id="gcalTo" style="width:148px">
        </div>
        <button class="btn-green" onclick="fetchEvents()">
          <i class="ti ti-calendar-down"></i>シフトを取得
        </button>
      </div>
      <p id="gcalStatus" style="margin:8px 0 0;font-size:13px;color:var(--text2)"></p>
    </div>
  </div>

  <hr class="separator" style="margin:1rem 0">

  <!-- ICS フォールバック -->
  <div>
    <p style="font-size:13px;color:var(--text2);margin-bottom:10px">② または ICSファイルから読み込む（ログイン不要）</p>
    <div style="display:flex;gap:8px;flex-wrap:wrap;align-items:center">
      <input type="text" id="icsKeyword" placeholder="イベント名フィルター（例：バイト）" style="flex:1;min-width:130px">
      <label style="display:inline-flex;align-items:center;gap:6px;padding:7px 14px;border:0.5px solid var(--border);border-radius:var(--r2);cursor:pointer;font-size:13px;white-space:nowrap">
        <i class="ti ti-file-import"></i>ICSを読み込む
        <input type="file" accept=".ics" style="display:none" onchange="loadICS(this)">
      </label>
    </div>
    <p id="icsStatus" style="margin:8px 0 0;font-size:13px;color:var(--text2)"></p>
    <details style="margin-top:10px">
      <summary>GoogleカレンダーのICSエクスポート手順</summary>
      <ol style="font-size:13px;color:var(--text2);margin:10px 0 0;padding-left:1.25rem;line-height:2.2">
        <li>Googleカレンダーを開き、右上の設定（歯車）→「設定」</li>
        <li>左メニューでカレンダーを選択 →「カレンダーのエクスポート」</li>
        <li>ZIPを解凍し、ICSファイルを上に読み込む</li>
      </ol>
    </details>
  </div>
</div>

<!-- 基本設定 -->
<div class="card">
  <p class="sec">基本設定</p>
  <div class="g2">
    <div>
      <label>時給（円）</label>
      <input type="number" id="hourlyRate" value="1100" min="1" oninput="calculate()">
    </div>
    <div>
      <label>深夜割増率（22〜5時）</label>
      <select id="nightRate" onchange="calculate()">
        <option value="1.25" selected>25%割増（法定）</option>
        <option value="1.35">35%割増</option>
        <option value="1.5">50%割増</option>
        <option value="1.0">割増なし</option>
      </select>
    </div>
  </div>
</div>

<!-- 扶養の壁 -->
<div class="card">
  <p class="sec">扶養の壁設定</p>
  <div class="g2">
    <div>
      <label>扶養の壁の種類</label>
      <select id="wallType" onchange="calculate()">
        <option value="1030000">103万円（所得税・配偶者控除）</option>
        <option value="1060000">106万円（社会保険・大企業）</option>
        <option value="1300000" selected>130万円（社会保険の扶養）</option>
        <option value="1500000">150万円（配偶者特別控除満額）</option>
      </select>
    </div>
    <div>
      <label>このシフト以外の今年の収入（円）</label>
      <input type="number" id="prevEarnings" value="0" min="0" oninput="calculate()">
    </div>
  </div>
</div>

<!-- シフト一覧 -->
<div class="card">
  <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:1rem">
    <p class="sec" style="margin:0">シフト一覧</p>
    <div style="display:flex;gap:8px;align-items:center">
      <button id="bulkDeleteBtn" onclick="bulkDelete()" style="display:none;color:var(--danger);border-color:var(--danger)">
        <i class="ti ti-trash"></i><span id="bulkDeleteLabel">削除</span>
      </button>
      <button onclick="toggleSelectAll()" id="selectAllBtn" style="display:none;font-size:13px">全選択</button>
      <button onclick="toggleSelectMode()" id="selectModeBtn" style="font-size:13px"><i class="ti ti-checkbox"></i>選択</button>
      <button onclick="addShift()"><i class="ti ti-plus"></i>追加</button>
    </div>
  </div>
  <div id="shiftList"></div>
</div>

<!-- 月別サマリー -->
<div class="card">
  <p class="sec">月別サマリー</p>
  <div id="monthlyTable"></div>
</div>

<!-- 扶養の壁進捗 -->
<div class="card">
  <div style="display:flex;justify-content:space-between;align-items:baseline;margin-bottom:12px">
    <p class="sec" style="margin:0">扶養の壁まであといくら</p>
    <span id="wallLabel" style="font-size:13px;color:var(--text2)">130万円の壁</span>
  </div>
  <div style="display:flex;justify-content:space-between;align-items:baseline;margin-bottom:8px">
    <div>
      <p style="font-size:13px;color:var(--text2);margin-bottom:2px">年間累計収入</p>
      <p id="annualTotal" style="font-size:24px;font-weight:500">¥0</p>
    </div>
    <div style="text-align:right">
      <p style="font-size:13px;color:var(--text2);margin-bottom:2px">あと稼げる金額</p>
      <p id="remaining" style="font-size:20px;font-weight:500">—</p>
    </div>
  </div>
  <div class="prog-track">
    <div id="progressBar" class="prog-bar" style="width:0%"></div>
  </div>
  <div style="display:flex;justify-content:space-between;font-size:12px;color:var(--text3)">
    <span>¥0</span><span id="wallAmountLabel">¥1,300,000</span>
  </div>
</div>

<!-- 実質手取り（壁超過時のみ表示） -->
<div id="netSection" class="card alert-card">
  <div style="display:flex;align-items:center;gap:8px;margin-bottom:1rem">
    <i class="ti ti-alert-triangle" style="font-size:18px;color:var(--danger)"></i>
    <p id="netTitle" class="sec" style="margin:0;color:var(--danger)">扶養の壁を超えました — 実質手取り試算</p>
  </div>
  <div class="g2" id="netGrid"></div>
</div>

<!-- 合計 -->
<div class="card" style="display:flex;justify-content:space-between;align-items:center">
  <div>
    <p style="font-size:13px;color:var(--text2);margin-bottom:2px">年間給与合計（額面）</p>
    <p id="totalDisplay" style="font-size:32px;font-weight:500">¥0</p>
  </div>
  <p style="font-size:11px;color:var(--text3);max-width:180px;text-align:right;line-height:1.5">※ 概算値です。正確な金額は税理士等にご確認ください</p>
</div>

<!-- フッター -->
<div style="text-align:center;padding:1.5rem 0 2rem;font-size:13px;color:var(--text2)">
  <a href="https://docs.google.com/forms/d/e/1FAIpQLSeIDljOBG1IuANt2zJeMmIFuQ26n0L75N-zosTVu_4Xgz8vkA/viewform?usp=header" target="_blank" style="display:inline-flex;align-items:center;gap:6px;padding:10px 20px;background:var(--bg);border:0.5px solid var(--border);border-radius:var(--r2);color:var(--text2);text-decoration:none;transition:background .15s">
    <i class="ti ti-mail" style="font-size:16px"></i>お問い合わせ
  </a>
</div>

</div><!-- /wrap -->

<!-- Google APIs -->
<script src="https://apis.google.com/js/api.js" async defer></script>
<script src="https://accounts.google.com/gsi/client" async defer></script>

<script>
// ===== Google Calendar =====
let tokenClient = null, gapiReady = false, accessToken = null;
const SCOPES = 'https://www.googleapis.com/auth/calendar.readonly';

function getClientId(){ return localStorage.getItem('gcal_client_id') || ''; }

function saveClientId(){
  const id = document.getElementById('clientIdInput').value.trim();
  if(!id){ alert('クライアントIDを入力してください'); return; }
  localStorage.setItem('gcal_client_id', id);
  document.getElementById('loginStatus').textContent = 'クライアントID保存済み';
  initGapi();
}

function initGapi(){
  const clientId = getClientId();
  if(!clientId) return;
  document.getElementById('clientIdInput').value = clientId;

  if(typeof gapi !== 'undefined'){
    gapi.load('client', async () => {
      try {
        await gapi.client.init({
          discoveryDocs:['https://www.googleapis.com/discovery/v1/apis/calendar/v3/rest']
        });
        gapiReady = true;
      } catch(e){ console.warn('gapi init error', e); }
    });
  }

  if(typeof google !== 'undefined' && google.accounts){
    tokenClient = google.accounts.oauth2.initTokenClient({
      client_id: clientId,
      scope: SCOPES,
      callback: onToken
    });
  } else {
    // GIS not yet loaded — retry
    setTimeout(initGapi, 1000);
  }
}

function onToken(resp){
  if(resp.error){ console.error(resp); return; }
  accessToken = resp.access_token;
  document.getElementById('loginBtn').style.display = 'none';
  document.getElementById('logoutBtn').style.display = 'inline-flex';
  document.getElementById('loginStatus').textContent = 'ログイン済み ✓';
  document.getElementById('fetchArea').style.display = 'block';
}

function signIn(){
  if(!tokenClient){
    if(!getClientId()){ alert('先にクライアントIDを保存してください'); return; }
    initGapi();
    setTimeout(signIn, 1200);
    return;
  }
  tokenClient.requestAccessToken({ prompt: '' });
}

function signOut(){
  if(accessToken) google.accounts.oauth2.revoke(accessToken, ()=>{});
  accessToken = null;
  document.getElementById('loginBtn').style.display = 'inline-flex';
  document.getElementById('logoutBtn').style.display = 'none';
  document.getElementById('loginStatus').textContent = '';
  document.getElementById('fetchArea').style.display = 'none';
}

async function fetchEvents(){
  if(!accessToken){ alert('先にGoogleでログインしてください'); return; }
  if(!gapiReady){ alert('API初期化中です。少し待ってから再試行してください'); return; }
  const from = document.getElementById('gcalFrom').value;
  const to   = document.getElementById('gcalTo').value;
  const keyword = document.getElementById('gcalKeyword').value.trim();
  if(!from || !to){ alert('開始月と終了月を選択してください'); return; }
  if(from > to){ alert('開始月は終了月より前にしてください'); return; }
  const [fy,fm] = from.split('-');
  const [ty,tm] = to.split('-');
  const timeMin = new Date(+fy, +fm-1, 1).toISOString();
  const timeMax = new Date(+ty, +tm, 0, 23, 59, 59).toISOString();
  const statusEl = document.getElementById('gcalStatus');
  statusEl.textContent = '取得中...';
  try {
    let pageToken = undefined, added = 0;
    do {
      const params = {
        calendarId: 'primary', timeMin, timeMax,
        singleEvents: true, orderBy: 'startTime', maxResults: 500
      };
      if(pageToken) params.pageToken = pageToken;
      const resp = await gapi.client.calendar.events.list(params);
      const events = resp.result.items || [];
      for(const ev of events){
        if(!ev.start.dateTime || !ev.end.dateTime) continue;
        if(keyword && !(ev.summary||'').toLowerCase().includes(keyword.toLowerCase())) continue;
        shifts.push({
          id: shiftIdCounter++,
          date: ev.start.dateTime.slice(0,10),
          start: ev.start.dateTime.slice(11,16),
          end: ev.end.dateTime.slice(11,16)
        });
        added++;
      }
      pageToken = resp.result.nextPageToken;
    } while(pageToken);
    statusEl.textContent = added > 0 ? `${added}件のシフトを取得しました` : 'シフトが見つかりませんでした（フィルターを確認してください）';
    renderShifts(); calculate();
  } catch(e){
    statusEl.textContent = 'エラー: ' + (e.message || JSON.stringify(e));
  }
}

// ===== ICS =====
function unfoldICS(t){ return t.replace(/\r\n/g,'\n').replace(/\r/g,'\n').replace(/\n[ \t]/g,''); }
function parseDT(v){
  if(!v) return null;
  v = v.trim().replace('Z','');
  if(v.includes('T')) return { date:v.slice(0,4)+'-'+v.slice(4,6)+'-'+v.slice(6,8), time:v.slice(9,11)+':'+v.slice(11,13) };
  return { date:v.slice(0,4)+'-'+v.slice(4,6)+'-'+v.slice(6,8), time:null };
}
function parseICS(text, kw){
  text = unfoldICS(text);
  const evs=[], lines=text.split('\n');
  let inE=false, e={};
  for(const l of lines){
    const t=l.trim();
    if(t==='BEGIN:VEVENT'){ inE=true; e={}; }
    else if(t==='END:VEVENT'){
      if(inE){ if(!kw||(e.summary&&e.summary.toLowerCase().includes(kw.toLowerCase()))) evs.push(e); inE=false; }
    } else if(inE){
      const ci=t.indexOf(':'); if(ci<0) continue;
      const key=t.slice(0,ci).split(';')[0].toUpperCase(), val=t.slice(ci+1);
      if(key==='DTSTART') e.start=parseDT(val);
      else if(key==='DTEND') e.end=parseDT(val);
      else if(key==='SUMMARY') e.summary=val;
    }
  }
  return evs;
}
function loadICS(input){
  const file=input.files[0]; if(!file) return;
  const reader=new FileReader();
  reader.onload=function(ev){
    const kw=document.getElementById('icsKeyword').value.trim();
    const events=parseICS(ev.target.result, kw);
    let added=0;
    for(const e of events){
      if(e.start&&e.end&&e.start.time&&e.end.time){
        shifts.push({id:shiftIdCounter++,date:e.start.date,start:e.start.time,end:e.end.time}); added++;
      }
    }
    document.getElementById('icsStatus').textContent =
      added>0 ? `${added}件のシフトを読み込みました` : 'シフトが見つかりませんでした';
    renderShifts(); calculate(); input.value='';
  };
  reader.readAsText(file);
}

// ===== Shifts =====
let shifts=[], shiftIdCounter=0, selectMode=false, selected=new Set();

function addShift(date,start,end){
  shifts.push({id:shiftIdCounter++,date:date||new Date().toISOString().slice(0,10),start:start||'10:00',end:end||'15:00'});
  renderShifts(); calculate();
}
function removeShift(id){ shifts=shifts.filter(s=>s.id!==id); selected.delete(id); renderShifts(); calculate(); }
function updateShift(id,field,value){ const s=shifts.find(s=>s.id===id); if(s){s[field]=value; calculate();} }

function toggleSelectMode(){
  selectMode=!selectMode;
  selected.clear();
  document.getElementById('selectModeBtn').textContent=selectMode?'キャンセル':'選択';
  document.getElementById('selectAllBtn').style.display=selectMode?'inline-flex':'none';
  document.getElementById('bulkDeleteBtn').style.display='none';
  renderShifts();
}

function toggleSelectAll(){
  if(selected.size===shifts.length){ selected.clear(); }
  else { shifts.forEach(s=>selected.add(s.id)); }
  updateBulkDeleteBtn();
  renderShifts();
}

function toggleSelect(id){
  if(selected.has(id)) selected.delete(id); else selected.add(id);
  updateBulkDeleteBtn();
  renderShifts();
}

function updateBulkDeleteBtn(){
  const btn=document.getElementById('bulkDeleteBtn');
  if(selected.size>0){
    btn.style.display='inline-flex';
    document.getElementById('bulkDeleteLabel').textContent=`${selected.size}件削除`;
  } else {
    btn.style.display='none';
  }
  document.getElementById('selectAllBtn').textContent=selected.size===shifts.length?'全解除':'全選択';
}

function bulkDelete(){
  if(!confirm(`選択した${selected.size}件のシフトを削除しますか？`)) return;
  shifts=shifts.filter(s=>!selected.has(s.id));
  selected.clear();
  selectMode=false;
  document.getElementById('selectModeBtn').textContent='選択';
  document.getElementById('selectAllBtn').style.display='none';
  document.getElementById('bulkDeleteBtn').style.display='none';
  renderShifts(); calculate();
}

function renderShifts(){
  const list=document.getElementById('shiftList');
  if(shifts.length===0){
    list.innerHTML='<p style="font-size:14px;color:var(--text2);text-align:center;padding:1rem 0">「追加」ボタンまたはGoogleカレンダー/ICSでシフトを登録してください</p>';
    document.getElementById('selectModeBtn').style.display='none';
    return;
  }
  document.getElementById('selectModeBtn').style.display='inline-flex';
  const sorted=[...shifts].sort((a,b)=>(a.date+a.start).localeCompare(b.date+b.start));
  list.innerHTML=sorted.map(s=>{
    const chk=selectMode?`<input type="checkbox" ${selected.has(s.id)?'checked':''} onchange="toggleSelect(${s.id})" style="width:18px;height:18px;cursor:pointer;accent-color:var(--green)">`:
      `<button class="btn-ghost" onclick="removeShift(${s.id})" aria-label="削除"><i class="ti ti-trash"></i></button>`;
    const st=shiftStats(s);
    const brkLabel=st.brk>0?`<span style="font-size:11px;color:var(--text2);margin-left:4px">休憩${st.brk}分 / 実働${(st.dur/60).toFixed(1)}h</span>`:'';
    return`<div style="margin-bottom:10px">
      <div style="display:grid;grid-template-columns:${selectMode?'20px ':''} 1fr 95px 95px 38px;gap:8px;align-items:end">
        ${selectMode?`<div style="padding-bottom:8px">${chk}</div>`:''}
        <div><label>日付</label><input type="date" value="${s.date}" onchange="updateShift(${s.id},'date',this.value)"></div>
        <div><label>開始</label><input type="time" value="${s.start}" onchange="updateShift(${s.id},'start',this.value)"></div>
        <div><label>終了</label><input type="time" value="${s.end}" onchange="updateShift(${s.id},'end',this.value)"></div>
        ${selectMode?'':`<button class="btn-ghost" onclick="removeShift(${s.id})" aria-label="削除"><i class="ti ti-trash"></i></button>`}
      </div>
      ${brkLabel?`<div style="padding-left:${selectMode?'26px':'0'}">${brkLabel}</div>`:''}
    </div>`;
  }).join('');
}

// ===== 計算 =====
function toMin(t){ const[h,m]=t.split(':').map(Number); return h*60+m; }
function breakMin(dur){ return dur>480?60:dur>360?45:0; }
function nightMin(sm,dur){
  const em=sm+dur; let n=0;
  const o1=Math.max(sm,0),e1=Math.min(em,300); if(e1>o1)n+=e1-o1;
  const o2=Math.max(sm,1320),e2=Math.min(em,1740); if(e2>o2)n+=e2-o2;
  return n;
}
function shiftStats(s){
  let sm=toMin(s.start),em=toMin(s.end);
  if(em<=sm)em+=1440;
  const raw=em-sm;
  const brk=breakMin(raw);
  const dur=raw-brk;
  const night=nightMin(sm,dur);
  return{dur,night,brk};
}

function calcNet(gross,wall){
  const taxable=Math.max(0,gross-1030000);
  const incomeTax=taxable<=1950000?taxable*0.05:taxable*0.1-97500;
  const localTax=Math.max(0,gross-550000-430000)*0.1;
  if(wall===1030000){
    return{incomeTax,localTax,si:0,siLabel:null,net:gross-incomeTax-localTax,below:1030000};
  }
  if(wall===1060000){
    const si=gross*0.1415;
    return{incomeTax,localTax,si,siLabel:'社会保険料（健保＋厚年）',net:gross-incomeTax-localTax-si,below:1060000};
  }
  if(wall===1300000){
    const si=204000+Math.max(0,(gross-430000)*0.09+30000);
    return{incomeTax,localTax,si,siLabel:'社会保険料（国年＋国保）',net:gross-incomeTax-localTax-si,below:1300000-(1300000-1030000)*0.05};
  }
  if(wall===1500000){
    return{incomeTax,localTax,si:0,siLabel:null,net:gross-incomeTax-localTax,below:1500000-(1500000-1030000)*0.05};
  }
}

function fmt(n){ return '¥'+Math.round(n).toLocaleString(); }

function calculate(){
  const rate=parseFloat(document.getElementById('hourlyRate').value)||0;
  const nr=parseFloat(document.getElementById('nightRate').value)||1.25;
  const wall=parseInt(document.getElementById('wallType').value)||1300000;
  const prev=parseFloat(document.getElementById('prevEarnings').value)||0;
  const wallNames={1030000:'103万円の壁',1060000:'106万円の壁',1300000:'130万円の壁',1500000:'150万円の壁'};

  const months={}; let totalPay=0;
  for(const s of shifts){
    const mo=s.date.slice(0,7);
    if(!months[mo])months[mo]={dur:0,night:0,count:0,pay:0};
    const{dur,night}=shiftStats(s);
    const pay=(dur-night)/60*rate+night/60*rate*nr;
    months[mo].dur+=dur; months[mo].night+=night; months[mo].count++; months[mo].pay+=pay;
    totalPay+=pay;
  }

  // 月別テーブル
  const mkeys=Object.keys(months).sort();
  const tbl=document.getElementById('monthlyTable');
  if(mkeys.length===0){
    tbl.innerHTML='<p style="font-size:14px;color:var(--text2);text-align:center;padding:.5rem 0">シフトを入力すると月別の集計が表示されます</p>';
  } else {
    const totalDur=Object.values(months).reduce((s,d)=>s+d.dur,0);
    const totalNight=Object.values(months).reduce((s,d)=>s+d.night,0);
    const totalCount=Object.values(months).reduce((s,d)=>s+d.count,0);
    let cumPay=0;
    tbl.innerHTML=`<div style="overflow-x:auto"><table>
      <thead><tr>
        <th>月</th>
        <th style="text-align:right">合計時間</th>
        <th style="text-align:right">深夜</th>
        <th style="text-align:right">回数</th>
        <th style="text-align:right">月給与</th>
        <th style="text-align:right">累計給与</th>
        <th style="text-align:center">状態</th>
      </tr></thead><tbody>
      ${mkeys.map(m=>{
        const d=months[m],h=d.dur/60,nh=d.night/60;
        const over=h>=120,near=h>=100&&h<120;
        const[y,mo]=m.split('-');
        cumPay+=d.pay;
        const badge=over?`<span class="badge bd"><i class="ti ti-alert-triangle" style="font-size:11px"></i>120h超</span>`
          :near?`<span class="badge bw">あと${Math.ceil(120-h)}h</span>`:'';
        return`<tr>
          <td>${y}年${parseInt(mo)}月</td>
          <td style="text-align:right;color:${over?'var(--danger)':'inherit'};font-weight:${over?'500':'400'}">${h.toFixed(1)}h</td>
          <td style="text-align:right;color:var(--text2)">${nh.toFixed(1)}h</td>
          <td style="text-align:right">${d.count}回</td>
          <td style="text-align:right">${fmt(d.pay)}</td>
          <td style="text-align:right;color:var(--text2)">${fmt(cumPay)}</td>
          <td style="text-align:center">${badge}</td>
        </tr>`;
      }).join('')}
      </tbody>
      <tfoot><tr style="border-top:1.5px solid var(--border);font-weight:500;background:var(--bg2)">
        <td style="padding:8px">合計</td>
        <td style="text-align:right;padding:8px">${(totalDur/60).toFixed(1)}h</td>
        <td style="text-align:right;padding:8px;color:var(--text2)">${(totalNight/60).toFixed(1)}h</td>
        <td style="text-align:right;padding:8px">${totalCount}回</td>
        <td style="text-align:right;padding:8px">${fmt(totalPay)}</td>
        <td style="text-align:right;padding:8px">—</td>
        <td></td>
      </tr></tfoot>
      </table></div>`;
  }

  // 年間
  const annual=prev+totalPay;
  const rem=wall-annual;
  const pct=Math.min(annual/wall*100,100);
  const bar=document.getElementById('progressBar');
  bar.style.width=pct.toFixed(1)+'%';
  bar.style.background=pct>=100?'#dc2626':pct>=80?'#d97706':getComputedStyle(document.documentElement).getPropertyValue('--green').trim()||'#1D9E75';

  document.getElementById('wallLabel').textContent=wallNames[wall];
  document.getElementById('annualTotal').textContent=fmt(annual);
  document.getElementById('wallAmountLabel').textContent='¥'+wall.toLocaleString();
  document.getElementById('totalDisplay').textContent=fmt(annual);

  const remEl=document.getElementById('remaining');
  if(rem>0){
    remEl.textContent=fmt(rem);
    remEl.style.color='inherit';
    document.getElementById('netSection').style.display='none';
  } else {
    remEl.textContent='壁を超過';
    remEl.style.color='var(--danger)';

    // 実質手取り
    const net=calcNet(annual,wall);
    if(net){
      document.getElementById('netSection').style.display='block';
      document.getElementById('netTitle').textContent=wallNames[wall]+'を超えました — 実質手取り試算';

      let rows=`
        <div class="row"><span style="color:var(--text2)">年間収入（額面）</span><span>${fmt(annual)}</span></div>
        <div class="row"><span style="color:var(--text2)">所得税</span><span style="color:var(--danger)">−${fmt(net.incomeTax)}</span></div>
        <div class="row"><span style="color:var(--text2)">住民税（概算）</span><span style="color:var(--danger)">−${fmt(net.localTax)}</span></div>`;
      if(net.siLabel&&net.si>0)
        rows+=`<div class="row"><span style="color:var(--text2)">${net.siLabel}</span><span style="color:var(--danger)">−${fmt(net.si)}</span></div>`;
      rows+=`<div style="display:flex;justify-content:space-between;align-items:baseline;padding:10px 0 0;font-size:16px;font-weight:500">
        <span>実質手取り</span>
        <span style="color:${net.net<net.below?'var(--danger)':'var(--success)'}">${fmt(net.net)}</span>
      </div>
      <p style="margin-top:8px;font-size:11px;color:var(--text3)">※ 地域・会社・家族構成により異なります</p>`;

      const loss=net.below-net.net;
      const comp=`<div style="background:var(--bg2);border-radius:var(--r2);padding:1rem">
        <p style="font-size:13px;font-weight:500;color:var(--text2);margin-bottom:12px">壁以下に抑えた場合との比較</p>
        <div style="margin-bottom:8px">
          <p style="font-size:12px;color:var(--text2);margin-bottom:2px">壁以下の手取り（参考）</p>
          <p style="font-size:20px;font-weight:500;color:var(--success)">${fmt(net.below)}</p>
        </div>
        <div style="margin-bottom:14px">
          <p style="font-size:12px;color:var(--text2);margin-bottom:2px">壁を超えた現在の実質手取り</p>
          <p style="font-size:20px;font-weight:500;color:${loss>0?'var(--danger)':'var(--success)'}">${fmt(net.net)}</p>
        </div>
        <div style="padding:10px 12px;background:${loss>0?'var(--danger-bg)':'var(--success-bg)'};border-radius:var(--r2)">
          <p style="font-size:13px;font-weight:500;color:${loss>0?'var(--danger)':'var(--success)'}">
            ${loss>0
              ?`${fmt(loss)} の損 — 壁を超えたことで手取りが減っています`
              :`${fmt(-loss)} の得 — 壁を超えても手取りは増えています`}
          </p>
        </div>
      </div>`;

      document.getElementById('netGrid').innerHTML=`<div style="font-size:14px">${rows}</div>${comp}`;
    }
  }
}

// ===== Init =====
window.addEventListener('load', ()=>{
  const now=new Date();
  const ym=now.getFullYear()+'-'+String(now.getMonth()+1).padStart(2,'0');
  document.getElementById('gcalFrom').value=ym;
  document.getElementById('gcalTo').value=ym;
  const saved=getClientId();
  if(saved){
    document.getElementById('clientIdInput').value=saved;
    setTimeout(initGapi, 500);
  }
  renderShifts();
  calculate();
});
</script>
</body>
</html>
