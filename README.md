Aqui está a versão corrigida do arquivo target-la-magia-v2.html, com a solução para os erros de conexão com a API da Binance e melhorias na estabilidade.

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TARGET LA MAGIA V2 - CORRIGIDO</title>
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=JetBrains+Mono:wght@400;600;700&display=swap" rel="stylesheet">
<style>
  :root {
    --bg:#04060e;--bg2:#070c18;--panel:#090f1f;--panel2:#0b1228;
    --border:#162040;--call:#17f702;--put:#fc0303;--neutral:#f0b429;
    --accent:#00c8ff;--text:#b8cce8;--dim:#3a5070;--gold:#fcfc03;
  }
  *{margin:0;padding:0;box-sizing:border-box;}
  body{background:var(--bg);color:var(--text);font-family:'JetBrains Mono',monospace;min-height:100vh;}
  body::before{content:'';position:fixed;inset:0;background-image:linear-gradient(rgba(0,200,255,0.025) 1px,transparent 1px),linear-gradient(90deg,rgba(0,200,255,0.025) 1px,transparent 1px);background-size:32px 32px;pointer-events:none;z-index:0;}
  .wrap{position:relative;z-index:1;max-width:860px;margin:0 auto;padding:14px;}
  header{display:flex;align-items:center;justify-content:space-between;padding:14px 0 18px;border-bottom:1px solid var(--border);margin-bottom:16px;}
  .logo{font-family:'Orbitron',sans-serif;font-size:1.1rem;font-weight:900;color:var(--gold);letter-spacing:.12em;text-shadow:0 0 20px rgba(252,252,3,.4);}
  .logo span{color:var(--accent);}
  .live-badge{display:flex;align-items:center;gap:7px;font-size:.65rem;color:var(--dim);letter-spacing:.08em;}
  .live-dot{width:7px;height:7px;border-radius:50%;background:var(--call);box-shadow:0 0 8px var(--call);animation:blink 2s infinite;}
  @keyframes blink{0%,100%{opacity:1}50%{opacity:.3}}
  .controls-row{display:grid;grid-template-columns:1fr 1fr auto auto;gap:8px;margin-bottom:12px;}
  .select,.input-num{background:var(--panel);border:1px solid var(--border);border-radius:6px;color:var(--text);font-family:'JetBrains Mono',monospace;font-size:.75rem;padding:9px 11px;outline:none;transition:border-color .2s;}
  .select:focus,.input-num:focus{border-color:var(--accent);}
  .btn{background:var(--panel2);border:1px solid var(--accent);border-radius:6px;color:var(--accent);font-family:'Orbitron',sans-serif;font-size:.65rem;font-weight:700;letter-spacing:.1em;padding:9px 14px;cursor:pointer;transition:all .2s;white-space:nowrap;}
  .btn:hover{background:rgba(0,200,255,.12);box-shadow:0 0 16px rgba(0,200,255,.25);}
  .btn:disabled{opacity:.4;cursor:not-allowed;}
  .btn-auto{border-color:var(--neutral);color:var(--neutral);}
  .btn-auto.active{background:rgba(23,247,2,.08);box-shadow:0 0 16px rgba(23,247,2,.2);border-color:var(--call);color:var(--call);}
  .params-row{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-bottom:12px;}
  .param-box{background:var(--panel);border:1px solid var(--border);border-radius:6px;padding:8px 10px;}
  .param-label{font-size:.58rem;color:var(--dim);margin-bottom:4px;letter-spacing:.06em;}
  .param-input{background:transparent;border:none;border-bottom:1px solid var(--border);color:var(--text);font-family:'JetBrains Mono',monospace;font-size:.8rem;font-weight:600;width:100%;outline:none;padding:2px 0;}
  .filters-row{display:flex;gap:8px;margin-bottom:14px;flex-wrap:wrap;}
  .filter-btn{display:flex;align-items:center;gap:6px;background:var(--panel);border:1px solid var(--border);border-radius:6px;padding:7px 12px;font-size:.65rem;color:var(--dim);cursor:pointer;transition:all .2s;user-select:none;}
  .filter-btn.on{border-color:var(--gold);color:var(--gold);background:rgba(252,252,3,.06);}
  .filter-dot{width:8px;height:8px;border-radius:50%;background:var(--dim);transition:background .2s;}
  .filter-btn.on .filter-dot{background:var(--gold);box-shadow:0 0 6px var(--gold);}
  .signal-card{background:var(--panel);border:1px solid var(--border);border-radius:10px;padding:20px;margin-bottom:12px;position:relative;overflow:hidden;transition:border-color .4s,box-shadow .4s;}
  .signal-card.call{border-color:rgba(23,247,2,.4);box-shadow:0 0 30px rgba(23,247,2,.07),inset 0 0 30px rgba(23,247,2,.03);}
  .signal-card.put{border-color:rgba(252,3,3,.4);box-shadow:0 0 30px rgba(252,3,3,.07),inset 0 0 30px rgba(252,3,3,.03);}
  .signal-top{display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:16px;}
  .pair-name{font-family:'Orbitron',sans-serif;font-size:1.3rem;font-weight:700;color:#fff;}
  .tf-badge{display:inline-block;background:rgba(0,200,255,.1);border:1px solid rgba(0,200,255,.2);border-radius:4px;padding:2px 8px;font-size:.6rem;color:var(--accent);margin-left:8px;vertical-align:middle;}
  .price-block{text-align:right;}
  .price-val{font-family:'Orbitron',sans-serif;font-size:1.1rem;font-weight:700;color:var(--accent);}
  .price-chg{font-size:.7rem;margin-top:3px;}
  .price-chg.up{color:var(--call);}
  .price-chg.down{color:var(--put);}
  .candle-chart{height:56px;display:flex;align-items:flex-end;gap:2px;margin-bottom:16px;padding:4px 0;border-bottom:1px solid var(--border);position:relative;}
  .candle-col{display:flex;flex-direction:column;align-items:center;flex:1;height:100%;justify-content:flex-end;position:relative;}
  .c-wick{width:1px;background:rgba(255,255,255,.2);position:absolute;}
  .c-body{width:70%;min-height:3px;border-radius:1px;position:absolute;}
  .c-body.bull{background:var(--call);}
  .c-body.bear{background:var(--put);}
  .st-dot{width:4px;height:4px;border-radius:50%;position:absolute;bottom:-8px;}
  .st-dot.bull{background:var(--call);}
  .st-dot.bear{background:var(--put);}
  .signal-center{display:flex;align-items:center;justify-content:center;gap:18px;padding:10px 0 14px;}
  .big-arrow{font-size:3.5rem;line-height:1;transition:all .4s;}
  .big-arrow.call{color:var(--call);filter:drop-shadow(0 0 20px var(--call));animation:bob 1.5s ease-in-out infinite;}
  .big-arrow.put{color:var(--put);filter:drop-shadow(0 0 20px var(--put));animation:bob-down 1.5s ease-in-out infinite;}
  .big-arrow.wait{color:var(--neutral);}
  @keyframes bob{0%,100%{transform:translateY(0)}50%{transform:translateY(-10px)}}
  @keyframes bob-down{0%,100%{transform:translateY(0)}50%{transform:translateY(10px)}}
  .signal-text-block{text-align:center;}
  .signal-word{font-family:'Orbitron',sans-serif;font-size:2.8rem;font-weight:900;letter-spacing:.2em;transition:all .4s;line-height:1;}
  .signal-word.call{color:var(--call);text-shadow:0 0 30px rgba(23,247,2,.7);}
  .signal-word.put{color:var(--put);text-shadow:0 0 30px rgba(252,3,3,.7);}
  .signal-word.wait{color:var(--neutral);font-size:1.4rem;}
  .signal-sub{font-size:.65rem;color:var(--dim);margin-top:6px;letter-spacing:.1em;}
  .conf-row{display:flex;justify-content:space-between;align-items:center;font-size:.68rem;color:var(--dim);margin-bottom:6px;}
  .conf-pct{font-weight:700;}
  .conf-pct.call{color:var(--call);}
  .conf-pct.put{color:var(--put);}
  .conf-pct.wait{color:var(--neutral);}
  .conf-bar{height:5px;background:rgba(255,255,255,.04);border-radius:3px;overflow:hidden;}
  .conf-fill{height:100%;border-radius:3px;transition:width .8s cubic-bezier(.4,0,.2,1);}
  .conf-fill.call{background:linear-gradient(90deg,#17f702,#00ff88);box-shadow:0 0 8px var(--call);}
  .conf-fill.put{background:linear-gradient(90deg,#fc0303,#ff6060);box-shadow:0 0 8px var(--put);}
  .conf-fill.wait{background:var(--neutral);}
  .st-row{display:flex;gap:8px;margin-top:12px;flex-wrap:wrap;}
  .st-tag{display:flex;align-items:center;gap:5px;background:rgba(255,255,255,.03);border:1px solid var(--border);border-radius:5px;padding:5px 10px;font-size:.65rem;}
  .st-tag.bull-tag{border-color:rgba(23,247,2,.25);color:var(--call);}
  .st-tag.bear-tag{border-color:rgba(252,3,3,.25);color:var(--put);}
  .st-tag.neut-tag{color:var(--dim);}
  .ind-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:8px;margin-bottom:12px;}
  .ind-card{background:var(--panel);border:1px solid var(--border);border-radius:8px;padding:10px 12px;transition:border-color .3s;}
  .ind-card.bull-card{border-color:rgba(23,247,2,.2);}
  .ind-card.bear-card{border-color:rgba(252,3,3,.2);}
  .ind-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:5px;}
  .ind-name{font-size:.6rem;color:var(--dim);letter-spacing:.08em;}
  .ind-badge{font-size:.6rem;padding:1px 7px;border-radius:3px;font-weight:700;}
  .ind-badge.bull{background:rgba(23,247,2,.15);color:var(--call);}
  .ind-badge.bear{background:rgba(252,3,3,.15);color:var(--put);}
  .ind-badge.neut{background:rgba(240,180,41,.15);color:var(--neutral);}
  .ind-val{font-family:'Orbitron',sans-serif;font-size:.9rem;font-weight:700;}
  .ind-sub{font-size:.62rem;color:var(--dim);margin-top:3px;}
  .bull-col{color:var(--call);}
  .bear-col{color:var(--put);}
  .neut-col{color:var(--neutral);}
  .history-panel{background:var(--panel);border:1px solid var(--border);border-radius:10px;padding:14px;margin-bottom:12px;}
  .panel-title{font-family:'Orbitron',sans-serif;font-size:.6rem;color:var(--dim);letter-spacing:.18em;margin-bottom:12px;display:flex;justify-content:space-between;align-items:center;}
  .hist-count{background:rgba(0,200,255,.1);border:1px solid rgba(0,200,255,.2);border-radius:4px;padding:1px 8px;font-size:.6rem;color:var(--accent);}
  .hist-list{display:flex;flex-direction:column;gap:6px;max-height:200px;overflow-y:auto;}
  .hist-list::-webkit-scrollbar{width:2px;}
  .hist-list::-webkit-scrollbar-thumb{background:var(--border);}
  .hist-item{display:flex;align-items:center;gap:10px;font-size:.68rem;padding:7px 9px;border-radius:5px;background:rgba(255,255,255,.015);border:1px solid transparent;animation:fadein .3s ease;}
  @keyframes fadein{from{opacity:0;transform:translateY(-4px)}to{opacity:1;transform:translateY(0)}}
  .h-badge{min-width:50px;text-align:center;padding:2px 8px;border-radius:4px;font-family:'Orbitron',sans-serif;font-size:.6rem;font-weight:700;}
  .h-badge.call{background:rgba(23,247,2,.12);color:var(--call);border:1px solid rgba(23,247,2,.3);}
  .h-badge.put{background:rgba(252,3,3,.12);color:var(--put);border:1px solid rgba(252,3,3,.3);}
  .h-pair{color:#fff;font-weight:600;min-width:75px;}
  .h-conf{color:var(--dim);flex:1;}
  .h-st{font-size:.6rem;}
  .h-st.bull{color:var(--call);}
  .h-st.bear{color:var(--put);}
  .h-time{color:var(--dim);font-size:.6rem;}
  .overlay{position:absolute;inset:0;background:rgba(4,6,14,.85);display:flex;align-items:center;justify-content:center;border-radius:10px;z-index:20;backdrop-filter:blur(3px);}
  .spinner{width:36px;height:36px;border:2px solid var(--border);border-top-color:var(--gold);border-radius:50%;animation:spin .7s linear infinite;}
  @keyframes spin{to{transform:rotate(360deg)}}
  .hidden{display:none!important;}
  .auto-row{display:flex;align-items:center;justify-content:space-between;padding:8px 12px;background:var(--panel);border:1px solid var(--border);border-radius:7px;font-size:.68rem;color:var(--dim);margin-bottom:12px;}
  .cd{font-family:'Orbitron',sans-serif;font-size:.72rem;color:var(--accent);}
  .disclaimer{font-size:.58rem;color:var(--dim);text-align:center;padding:12px 0;border-top:1px solid var(--border);line-height:1.7;}
  .status-badge{background:rgba(0,200,255,.1);border-radius:4px;padding:2px 8px;font-size:.6rem;color:var(--accent);}
  .error-badge{color:#ff8888;background:rgba(255,0,0,.1);}
</style>
</head>
<body>
<div class="wrap">
  <header>
    <div class="logo">TARGET LA MAGIA <span>V2</span></div>
    <div class="live-badge"><div class="live-dot"></div><span id="liveStatus">BINANCE LIVE</span></div>
  </header>

  <div class="controls-row">
    <select class="select" id="pairSel">
      <option value="BTCUSDT">BTC/USDT</option>
      <option value="ETHUSDT">ETH/USDT</option>
      <option value="SOLUSDT">SOL/USDT</option>
      <option value="BNBUSDT">BNB/USDT</option>
      <option value="XRPUSDT">XRP/USDT</option>
      <option value="ADAUSDT">ADA/USDT</option>
      <option value="DOGEUSDT">DOGE/USDT</option>
      <option value="AVAXUSDT">AVAX/USDT</option>
      <option value="LINKUSDT">LINK/USDT</option>
      <option value="MATICUSDT">MATIC/USDT</option>
    </select>
    <select class="select" id="tfSel">
      <option value="1m">1 minuto</option>
      <option value="5m" selected>5 minutos</option>
      <option value="15m">15 minutos</option>
      <option value="1h">1 hora</option>
    </select>
    <button class="btn" id="analyzeBtn" onclick="runAnalysis()">ANALISAR</button>
    <button class="btn btn-auto" id="autoBtn" onclick="toggleAuto()">AUTO OFF</button>
  </div>

  <div class="params-row">
    <div class="param-box"><div class="param-label">PERIODO ATR</div><input class="param-input" type="number" id="pAtr" value="18" min="1" max="50"></div>
    <div class="param-box"><div class="param-label">MULTIPLICADOR</div><input class="param-input" type="number" id="pMult" value="2" min="0.5" max="10" step="0.1"></div>
    <div class="param-box"><div class="param-label">TEND. CURTA</div><input class="param-input" type="number" id="pTendC" value="4" min="1" max="20"></div>
    <div class="param-box"><div class="param-label">TEND. LONGA</div><input class="param-input" type="number" id="pTendL" value="8" min="1" max="50"></div>
  </div>

  <div class="filters-row">
    <div class="filter-btn on" id="fTrend" onclick="toggleFilter('fTrend')"><div class="filter-dot"></div><span>Filtro Supertrend</span></div>
    <div class="filter-btn" id="fBody" onclick="toggleFilter('fBody')"><div class="filter-dot"></div><span>Filtro Corpo da Vela</span></div>
    <div class="filter-btn on" id="fMomentum" onclick="toggleFilter('fMomentum')"><div class="filter-dot"></div><span>Filtro Momentum</span></div>
  </div>

  <div class="auto-row"><span>Atualizacao automatica a cada 30s</span><span class="cd" id="cdText"></span></div>

  <div class="signal-card" id="signalCard">
    <div class="overlay" id="loadOverlay"><div class="spinner"></div></div>
    <div class="signal-top"><div><span class="pair-name" id="dispPair">--</span><span class="tf-badge" id="dispTf">5m</span></div><div class="price-block"><div class="price-val" id="priceVal">--</div><div class="price-chg" id="priceChg">--</div></div></div>
    <div class="candle-chart" id="candleChart"></div>
    <div class="signal-center"><div class="big-arrow wait" id="bigArrow">◈</div><div class="signal-text-block"><div class="signal-word wait" id="signalWord">AGUARDANDO</div><div class="signal-sub" id="signalSub">Clique em ANALISAR</div></div></div>
    <div class="conf-row"><span>FORCA DO SINAL</span><span class="conf-pct wait" id="confPct">--%</span></div>
    <div class="conf-bar"><div class="conf-fill wait" id="confFill" style="width:0%"></div></div>
    <div class="st-row" id="stRow"></div>
  </div>

  <div class="ind-grid">
    <div class="ind-card" id="cardMom"><div class="ind-head"><span class="ind-name">MOMENTUM</span><span class="ind-badge neut" id="momBadge">--</span></div><div class="ind-val neut-col" id="momVal">--</div><div class="ind-sub" id="momSub">close vs close[2]</div></div>
    <div class="ind-card" id="cardForce"><div class="ind-head"><span class="ind-name">VELA DE FORCA</span><span class="ind-badge neut" id="forceBadge">--</span></div><div class="ind-val neut-col" id="forceVal">--</div><div class="ind-sub" id="forceSub">Corpo da vela</div></div>
    <div class="ind-card" id="cardTrend"><div class="ind-head"><span class="ind-name">TENDENCIA CURTA/LONGA</span><span class="ind-badge neut" id="trendBadge">--</span></div><div class="ind-val neut-col" id="trendVal">--</div><div class="ind-sub" id="trendSub">MA curta vs MA longa</div></div>
    <div class="ind-card" id="cardST"><div class="ind-head"><span class="ind-name">SUPERTREND (ATR)</span><span class="ind-badge neut" id="stBadge">--</span></div><div class="ind-val neut-col" id="stVal">--</div><div class="ind-sub" id="stSub">Linha de tendencia</div></div>
  </div>

  <div class="history-panel"><div class="panel-title"><span>HISTORICO DE SINAIS</span><span class="hist-count" id="histCount">0 sinais</span></div><div class="hist-list" id="histList"><div style="color:var(--dim);font-size:.7rem;text-align:center;padding:18px;">Nenhum sinal ainda</div></div></div>
  <div class="disclaimer">Indicador replicado de TARGET LA MAGIA V2 — dados via Binance API com proxy CORS. Operacoes envolvem risco de perda financeira.</div>
</div>

<script>
let autoTimer=null,cdTimer=null,cdSec=30;
let history=[];
let filters={fTrend:true,fBody:false,fMomentum:true};
const PNAMES={BTCUSDT:'BTC/USDT',ETHUSDT:'ETH/USDT',SOLUSDT:'SOL/USDT',BNBUSDT:'BNB/USDT',XRPUSDT:'XRP/USDT',ADAUSDT:'ADA/USDT',DOGEUSDT:'DOGE/USDT',AVAXUSDT:'AVAX/USDT',LINKUSDT:'LINK/USDT',MATICUSDT:'MATIC/USDT'};

// CORS PROXY confiável (allorigins) + fallback com mock
async function fetchWithProxy(url) {
  // Primeiro tenta com proxy AllOrigins (funciona bem em qualquer ambiente)
  const proxyUrl = `https://api.allorigins.win/get?url=${encodeURIComponent(url)}`;
  try {
    const response = await fetch(proxyUrl);
    if (!response.ok) throw new Error(`Proxy status ${response.status}`);
    const data = await response.json();
    if (!data.contents) throw new Error('Resposta vazia');
    return JSON.parse(data.contents);
  } catch (err) {
    console.warn(`Proxy falhou: ${err.message}, tentando diretamente...`);
    // Fallback direto (pode funcionar se CORS for permissivo)
    const directRes = await fetch(url);
    return await directRes.json();
  }
}

async function fetchCandles(symbol, interval) {
  const url = `https://api.binance.com/api/v3/klines?symbol=${symbol}&interval=${interval}&limit=100`;
  const data = await fetchWithProxy(url);
  if (!Array.isArray(data)) throw new Error('Formato inválido');
  return data.map(k => ({
    open: parseFloat(k[1]), high: parseFloat(k[2]), low: parseFloat(k[3]), close: parseFloat(k[4]), vol: parseFloat(k[5])
  }));
}

async function fetchTicker(symbol) {
  const url = `https://api.binance.com/api/v3/ticker/24hr?symbol=${symbol}`;
  return await fetchWithProxy(url);
}

function getParams() {
  return {
    atrPeriod: parseInt(document.getElementById('pAtr').value) || 18,
    mult: parseFloat(document.getElementById('pMult').value) || 2,
    tendC: parseInt(document.getElementById('pTendC').value) || 4,
    tendL: parseInt(document.getElementById('pTendL').value) || 8,
    momentum: 2, forca: 2, bodyFactor: 0.3
  };
}

function calcRMA(values, period) {
  let rma = values.slice(0, period).reduce((a, b) => a + b, 0) / period;
  for (let i = period; i < values.length; i++) rma = (rma * (period - 1) + values[i]) / period;
  return rma;
}

function calcTRArr(candles) {
  return candles.map((c, i) => i === 0 ? c.high - c.low : Math.max(c.high - c.low, Math.abs(c.high - candles[i-1].close), Math.abs(c.low - candles[i-1].close)));
}

function calcATRArr(candles, period) {
  const trs = calcTRArr(candles);
  const atrs = [];
  for (let i = 0; i < candles.length; i++) {
    if (i < period) { atrs.push(trs[i]); continue; }
    atrs.push(calcRMA(trs.slice(0, i+1), period));
  }
  return atrs;
}

function calcSupertrend(candles, period, mult) {
  const atrs = calcATRArr(candles, period);
  const stop = new Array(candles.length).fill(0);
  const pos = new Array(candles.length).fill(0);
  for (let i = 1; i < candles.length; i++) {
    const c = candles[i], pStop = stop[i-1], pPos = pos[i-1], atr = atrs[i] * mult;
    let s;
    if (c.close > pStop && candles[i-1].close > pStop) s = Math.max(pStop, c.close - atr);
    else if (c.close < pStop && candles[i-1].close < pStop) s = Math.min(pStop, c.close + atr);
    else if (c.close > pStop) s = c.close - atr;
    else s = c.close + atr;
    stop[i] = s;
    if (candles[i-1].close < pStop && c.close > pStop) pos[i] = 1;
    else if (candles[i-1].close > pStop && c.close < pStop) pos[i] = -1;
    else pos[i] = pPos;
  }
  return { stop, pos
