<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>Produsis IA - Petroval Longaví</title>
  <link rel="manifest" href="./manifest.json">
  <link rel="icon" type="image/png" href="./icon-192.png">
  <meta name="theme-color" content="#1B3B2B">
  <style>
    :root {
      --primary: #1B3B2B;
      --primary-light: #2D5A43;
      --accent: #E67E22;
      --bg: #F4F6F4;
      --surface: #FFFFFF;
      --text: #2C3E50;
      --text-muted: #7F8C8D;
      --border: #D5DBDB;
      --online: #27AE60;
      --offline: #C0392B;
      --tag-current: #27AE60;
      --tag-hist: #D35400;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body { background-color: var(--bg); color: var(--text); display: flex; flex-direction: column; height: 100vh; overflow: hidden; }

    header {
      background-color: var(--primary);
      color: #FFF;
      padding: 10px 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      box-shadow: 0 2px 6px rgba(0,0,0,0.15);
      z-index: 10;
    }

    .brand-container { display: flex; align-items: center; gap: 10px; }
    .brand-logo { height: 38px; width: auto; border-radius: 4px; background: #FFF; padding: 2px 4px; }
    .header-title { font-size: 1.05rem; font-weight: 700; letter-spacing: 0.3px; line-height: 1.2; }
    .header-sub { font-size: 0.72rem; opacity: 0.85; }

    .status-badge {
      display: flex;
      align-items: center;
      gap: 6px;
      font-size: 0.75rem;
      background: rgba(255,255,255,0.15);
      padding: 4px 8px;
      border-radius: 12px;
      font-weight: 600;
    }

    .status-dot { width: 8px; height: 8px; border-radius: 50%; background-color: var(--online); }
    .status-dot.offline { background-color: var(--offline); }

    .sync-bar {
      background-color: #EAECEE;
      padding: 8px 14px;
      display: flex;
      flex-direction: column;
      gap: 6px;
      font-size: 0.75rem;
      border-bottom: 1px solid var(--border);
    }

    .sync-controls { display: flex; justify-content: space-between; align-items: center; }

    .sync-btn {
      background-color: var(--accent);
      color: #FFF;
      border: none;
      padding: 5px 12px;
      border-radius: 14px;
      font-weight: 700;
      cursor: pointer;
    }
    .sync-btn:disabled { opacity: 0.6; cursor: not-allowed; }

    .progress-container { width: 100%; height: 6px; background-color: #BDC3C7; border-radius: 3px; overflow: hidden; display: none; }
    .progress-bar { height: 100%; width: 0%; background-color: var(--primary); transition: width 0.3s ease; }

    #chat-container { flex: 1; overflow-y: auto; padding: 14px; display: flex; flex-direction: column; gap: 12px; }

    .message { max-width: 96%; padding: 12px 14px; border-radius: 12px; font-size: 0.88rem; line-height: 1.4; animation: fadeIn 0.2s ease-in-out; }
    .message.user { align-self: flex-end; background-color: var(--primary-light); color: #FFF; border-bottom-right-radius: 2px; }
    .message.assistant { align-self: flex-start; background-color: var(--surface); color: var(--text); border: 1px solid var(--border); border-bottom-left-radius: 2px; box-shadow: 0 1px 3px rgba(0,0,0,0.05); }

    .badge-season {
      display: inline-block;
      padding: 3px 8px;
      border-radius: 6px;
      font-size: 0.75rem;
      font-weight: 700;
      margin-bottom: 6px;
    }
    .badge-current { background-color: #E8F8F5; color: var(--tag-current); border: 1px solid var(--tag-current); }
    .badge-hist { background-color: #FBEEE6; color: var(--tag-hist); border: 1px solid var(--tag-hist); }

    /* Ficha de Trazabilidad Estructurada */
    .trace-card {
      border: 1px solid var(--border);
      border-radius: 8px;
      background: #FFFFFF;
      overflow: hidden;
      margin-top: 8px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.06);
    }

    .trace-header {
      background-color: var(--primary);
      color: #FFF;
      padding: 8px 12px;
      font-weight: 700;
      font-size: 0.85rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .trace-section-title {
      background-color: #EAEDED;
      color: #1B3B2B;
      padding: 6px 10px;
      font-weight: 700;
      font-size: 0.78rem;
      border-top: 1px solid var(--border);
      border-bottom: 1px solid var(--border);
    }

    .trace-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.78rem;
    }

    .trace-table td {
      padding: 6px 8px;
      border-bottom: 1px solid #F0F2F2;
      vertical-align: top;
    }

    .trace-table td.label-col {
      width: 38%;
      color: var(--text-muted);
      font-weight: 600;
      background-color: #FAFAFA;
      border-right: 1px solid #ECECEC;
    }

    .trace-table td.val-col {
      width: 62%;
      color: var(--text);
    }

    .trace-callout {
      background-color: #FEF9E7;
      border-left: 4px solid var(--accent);
      padding: 8px 10px;
      font-size: 0.76rem;
      color: #7D6608;
      line-height: 1.35;
    }

    .data-table { width: 100%; border-collapse: collapse; margin-top: 8px; font-size: 0.78rem; }
    .data-table th, .data-table td { border: 1px solid var(--border); padding: 5px 6px; text-align: left; }
    .data-table th { background-color: #EAEDED; font-weight: 600; }

    .btn-action {
      background-color: #2C3E50;
      color: #FFF;
      border: none;
      padding: 6px 10px;
      border-radius: 6px;
      font-size: 0.75rem;
      font-weight: 600;
      margin-top: 6px;
      margin-right: 4px;
      cursor: pointer;
      display: inline-block;
    }

    #input-container { background-color: var(--surface); border-top: 1px solid var(--border); padding: 10px 12px; display: flex; gap: 8px; align-items: center; }
    #query-input { flex: 1; padding: 12px 14px; border: 1px solid var(--border); border-radius: 24px; font-size: 0.95rem; outline: none; }
    #query-input:focus { border-color: var(--primary); }

    .btn-send { background-color: var(--primary); color: #FFF; border: none; width: 44px; height: 44px; border-radius: 50%; display: flex; align-items: center; justify-content: center; cursor: pointer; }

    @keyframes fadeIn { from { opacity: 0; transform: translateY(4px); } to { opacity: 1; transform: translateY(0); } }
  </style>
</head>
<body>

  <header>
    <div class="brand-container">
      <img src="./Petroval_logo.png" alt="Petroval Logo" class="brand-logo" onerror="this.style.display='none'">
      <div>
        <div class="header-title">Produsis IA</div>
        <div class="header-sub" id="header-sync-info">Iniciando sistema...</div>
      </div>
    </div>
    <div class="status-badge">
      <div class="status-dot" id="status-indicator"></div>
      <span id="status-text">Online</span>
    </div>
  </header>

  <div class="sync-bar">
    <div class="sync-controls">
      <span id="status-summary">Estado: Local listo</span>
      <button class="sync-btn" id="btn-sync" onclick="startSyncProcess()">🔄 Sincronizar</button>
    </div>
    <div class="progress-container" id="progress-container">
      <div class="progress-bar" id="progress-bar"></div>
    </div>
  </div>

  <main id="chat-container">
    <div class="message assistant">
      👋 Hola Mario. Motor de trazabilidad y auditoría de <strong>Produsis</strong> conectado.<br><br>
      Puedes consultar libremente:<br>
      • <strong>Trazabilidad integral:</strong> <em>"trazabilidad 4756"</em>, <em>"folio 110950"</em> o <em>"lote 6295"</em>.<br>
      • <strong>Tarjas o Folios:</strong> <em>"tarja 3591"</em>, <em>"folio 110079"</em>, <em>"tarja 12313"</em>.<br>
      • <strong>Especies o Líneas:</strong> <em>"hongo"</em>, <em>"espárrago"</em>, <em>"arándano"</em>, <em>"frambuesa"</em>.<br>
      • <strong>Fechas operativas:</strong> <em>"procesos dia 13-11-26"</em>, <em>"ingresos 25-sep-2026"</em>.
    </div>
  </main>

  <form id="input-container" onsubmit="handleUserSubmit(event)">
    <input type="text" id="query-input" placeholder="Pregunta sobre folios, tarjas, lotes o trazabilidad..." autocomplete="off">
    <button type="submit" class="btn-send">➔</button>
  </form>

  <script>
    const APPS_SCRIPT_URL = "https://script.google.com/macros/s/AKfycbyHX3UGj22K8SkT-hqibWx33pbn4Ydp_4SwcLaCOqTdSts1CbXB6831GlxcIeqW4pE/exec";

    let localDatabase = {
      actual: { label: "Temporada Actual", ingresos: [], procesos: [] },
      t2025:  { label: "Temporada 2025-2026", ingresos: [], procesos: [] },
      t2024:  { label: "Temporada 2024-2025", ingresos: [], procesos: [] },
      lastSync: null
    };

    // ========================================================================
    // ALMACENAMIENTO INDUSTRIAL CON INDEXEDDB
    // ========================================================================
    const DB_NAME = "ProdusisDB_Audit";
    const DB_VERSION = 3;
    const STORE_NAME = "seasons";

    function openIndexedDB() {
      return new Promise((resolve, reject) => {
        const req = indexedDB.open(DB_NAME, DB_VERSION);
        req.onupgradeneeded = (e) => {
          const db = e.target.result;
          if (!db.objectStoreNames.contains(STORE_NAME)) {
            db.createObjectStore(STORE_NAME, { keyPath: "seasonKey" });
          }
        };
        req.onsuccess = () => resolve(req.result);
        req.onerror = () => reject(req.error);
      });
    }

    async function saveSeasonToIDB(seasonKey, dataObj) {
      const db = await openIndexedDB();
      return new Promise((resolve, reject) => {
        const tx = db.transaction(STORE_NAME, "readwrite");
        const store = tx.objectStore(STORE_NAME);
        store.put({ seasonKey: seasonKey, data: dataObj, updatedAt: new Date().toISOString() });
        tx.oncomplete = () => resolve();
        tx.onerror = () => reject(tx.error);
      });
    }

    async function getSeasonFromIDB(seasonKey) {
      const db = await openIndexedDB();
      return new Promise((resolve, reject) => {
        const tx = db.transaction(STORE_NAME, "readonly");
        const store = tx.objectStore(STORE_NAME);
        const req = store.get(seasonKey);
        req.onsuccess = () => resolve(req.result ? req.result.data : null);
        req.onerror = () => reject(req.error);
      });
    }

    window.addEventListener('DOMContentLoaded', async () => {
      if ('serviceWorker' in navigator) {
        navigator.serviceWorker.register('./sw.js').catch(console.error);
      }
      initNetworkStatus();
      await loadAllFromIndexedDB();
    });

    function initNetworkStatus() {
      const updateStatus = () => {
        const dot = document.getElementById('status-indicator');
        const text = document.getElementById('status-text');
        if (navigator.onLine) {
          dot.classList.remove('offline');
          text.textContent = 'Online';
        } else {
          dot.classList.add('offline');
          text.textContent = 'Offline';
        }
      };
      window.addEventListener('online', updateStatus);
      window.addEventListener('offline', updateStatus);
      updateStatus();
    }

    async function loadAllFromIndexedDB() {
      const summary = document.getElementById('status-summary');
      try {
        const actualData = await getSeasonFromIDB("actual");
        const t2025Data  = await getSeasonFromIDB("t2025");
        const t2024Data  = await getSeasonFromIDB("t2024");

        let count = 0;
        if (actualData) { localDatabase.actual = actualData; count++; }
        if (t2025Data)  { localDatabase.t2025 = t2025Data; count++; }
        if (t2024Data)  { localDatabase.t2024 = t2024Data; count++; }

        if (count > 0) {
          summary.textContent = `Actual: ${localDatabase.actual.ingresos.length} ing. / ${localDatabase.actual.procesos.length} proc.`;
          document.getElementById('header-sync-info').textContent = 'Base relacional activa';
        } else {
          summary.textContent = 'Base vacía. Pulsa Sincronizar.';
          if (navigator.onLine) startSyncProcess();
        }
      } catch (e) {
        console.error("Error leyendo IndexedDB:", e);
      }
    }

    async function startSyncProcess() {
      if (!navigator.onLine) {
        alert("Sin conexión. Operando en modo Offline.");
        return;
      }

      const btn = document.getElementById('btn-sync');
      const summary = document.getElementById('status-summary');
      const progressContainer = document.getElementById('progress-container');
      const progressBar = document.getElementById('progress-bar');

      btn.disabled = true;
      progressContainer.style.display = 'block';
      progressBar.style.width = '10%';

      try {
        summary.textContent = 'Descargando Temporada Actual...';
        const dataActual = await fetchSeasonData('actual');
        localDatabase.actual = dataActual;
        await saveSeasonToIDB('actual', dataActual);
        progressBar.style.width = '40%';

        // Descarga histórica (se ejecuta una única vez)
        const has2025 = await getSeasonFromIDB('t2025');
        if (!has2025 || !has2025.ingresos.length) {
          summary.textContent = 'Descargando Histórico 2025-2026...';
          const data2025 = await fetchSeasonData('t2025');
          localDatabase.t2025 = data2025;
          await saveSeasonToIDB('t2025', data2025);
        }
        progressBar.style.width = '75%';

        const has2024 = await getSeasonFromIDB('t2024');
        if (!has2024 || !has2024.ingresos.length) {
          summary.textContent = 'Descargando Histórico 2024-2025...';
          const data2024 = await fetchSeasonData('t2024');
          localDatabase.t2024 = data2024;
          await saveSeasonToIDB('t2024', data2024);
        }
        progressBar.style.width = '100%';

        const hora = new Date().toLocaleTimeString('es-CL', { hour: '2-digit', minute: '2-digit' });
        summary.textContent = `Actualizado a las ${hora}`;
        document.getElementById('header-sync-info').textContent = `Actual: ${localDatabase.actual.ingresos.length} ing. / ${localDatabase.actual.procesos.length} proc.`;

        addAssistantMessage(`✅ <strong>Sincronización completa:</strong><br>• Produsis Actual: ${localDatabase.actual.ingresos.length} ingresos y ${localDatabase.actual.procesos.length} procesos listos para trazabilidad auditada.`);

        setTimeout(() => {
          progressContainer.style.display = 'none';
          progressBar.style.width = '0%';
        }, 1200);

      } catch (err) {
        summary.textContent = 'Error en descarga';
        progressContainer.style.display = 'none';
        addAssistantMessage(`⚠️ Error en la descarga: ${err.message}.`);
      } finally {
        btn.disabled = false;
      }
    }

    async function fetchSeasonData(temporadaKey) {
      const res = await fetch(`${APPS_SCRIPT_URL}?temporada=${temporadaKey}`);
      if (!res.ok) throw new Error("Fallo en la comunicación con el servidor");
      const json = await res.json();
      if (json.status !== "success") throw new Error(json.message || "Error al procesar hoja");
      return json.data;
    }

    // ========================================================================
    // PARSEADOR INTELIGENTE DE GLOSAS DE PROCESO
    // ========================================================================
    function parseGlosa(obs) {
      if (!obs) return {};
      const res = {};
      
      const clientMatch = obs.match(/CLIENTE\s*[:\.]?\s*([^,;:\n]+?)(?=\s+(?:LOTE|ID|F\.?V|FV|FECHA)|$)/i);
      if (clientMatch) res.cliente = clientMatch[1].trim();

      const loteMatch = obs.match(/LOTE\s*[:\.]?\s*([A-Za-z0-9\-\s]+?)(?=\s+(?:F[\.\/]?V|ID|FECHA|CP|$))/i);
      if (loteMatch) res.lote = loteMatch[1].trim();

      const fvMatch = obs.match(/F[\.\/]?V[\.\/:]?\s*(\d{1,2}[-\/]\d{1,2}[-\/]\d{2,4})/i);
      if (fvMatch) res.fv = fvMatch[1].trim();

      const idMatch = obs.match(/ID\s*[\.:]?\s*(\d{4,5})/i);
      if (idMatch) res.idIngreso = idMatch[1].trim();

      return res;
    }

    // ========================================================================
    // MOTOR DE CONSULTAS Y TRAZABILIDAD
    // ========================================================================
    function handleUserSubmit(e) {
      e.preventDefault();
      const input = document.getElementById('query-input');
      const text = input.value.trim();
      if (!text) return;

      addUserMessage(text);
      input.value = "";

      setTimeout(() => {
        const html = processUnifiedQuery(text);
        addAssistantMessage(html);
      }, 30);
    }

    function processUnifiedQuery(rawQuery) {
      const q = normalizeText(rawQuery);

      if (q.length < 2 || ['hola', 'buen', 'dias', 'tardes', 'ver', 'ayuda'].includes(q)) {
        return "Escribe un número de folio, tarja, lote, productor, cultivo o fecha (ej. <em>trazabilidad 4756</em>, <em>folio 110950</em>, <em>tarja 3591</em>, <em>lote 6295</em>, <em>hongo</em>).";
      }

      // CASO A: SOLICITUD DE TRAZABILIDAD O RECONOCIMIENTO DE NÚMERO DIRECTO
      if (q.includes("traza") || q.includes("origen") || q.includes("destino")) {
        const numMatch = q.match(/\b\d{1,7}\b/);
        if (numMatch) {
          return buildAuditTraceabilityCard('actual', numMatch[0]);
        }
      }

      // CASO B: CONSULTA POR FECHA OPERATIVA
      const parsedDate = parseDateFromQuery(q);
      if (parsedDate) {
        return handleDateSearch('actual', parsedDate, q, rawQuery);
      }

      // CASO C: BÚSQUEDA POR NÚMERO (Tarja, Folio o ID)
      const numMatch = q.match(/\b\d{1,7}\b/);
      if (numMatch) {
        const num = numMatch[0];
        const resId = searchByIdentifier('actual', num, q);
        if (resId) return resId;
      }

      // CASO D: BÚSQUEDA SEMÁNTICA AMPLIA (Lote, Productor, Cultivo, Cliente)
      const resText = searchByKeywords('actual', q);
      if (resText) {
        return `<span class="badge-season badge-current">🟢 Temporada Actual</span><br>` + resText;
      }

      // CASO E: HISTÓRICO BAJO DEMANDA
      const pideHistorico = q.includes("historico") || q.includes("2024") || q.includes("2025") || q.includes("antiguo");
      if (pideHistorico) {
        return searchAcrossHistory(q, rawQuery);
      }

      return `ℹ️ No se encontraron registros de <strong>"${rawQuery}"</strong> en la <strong>Temporada Actual</strong>.<br><br>
              <button class="btn-action" onclick="runHistoricalSearchButton('${rawQuery}')">
                🔍 Buscar "${rawQuery}" en Histórico (2024-2026)
              </button>`;
    }

    function searchByIdentifier(seasonKey, num, fullQuery) {
      const season = localDatabase[seasonKey];
      if (!season) return null;

      const esTarja = fullQuery.includes("tarja");
      const esFolio = fullQuery.includes("folio");

      // Buscar en Procesos
      let procMatches = [];
      if (esTarja) {
        procMatches = season.procesos.filter(p => p.tarja === num);
      } else if (esFolio) {
        procMatches = season.procesos.filter(p => p.fol === num);
      } else {
        procMatches = season.procesos.filter(p => p.fol === num || p.tarja === num || p.idp === num);
      }

      // Buscar en Ingresos (por ID de Ingreso, Tarjas de recepción o Folios de ingreso)
      let ingMatches = [];
      if (!esFolio) {
        ingMatches = season.ingresos.filter(i => 
          i.id === num || 
          (i.tarjas && i.tarjas.includes(num)) || 
          (i.folios && i.folios.includes(num)) ||
          i.cod.includes(num)
        );
      }

      if (procMatches.length > 0 || ingMatches.length > 0) {
        const badgeClass = seasonKey === 'actual' ? 'badge-current' : 'badge-hist';
        let html = `<span class="badge-season ${badgeClass}">${season.label}</span><br>`;
        html += `Coincidencia para identificador <strong>${num}</strong>:<br>`;

        if (procMatches.length > 0) {
          html += renderProcesosTable(procMatches.slice(0, 5));
          const p = procMatches[0];
          html += `<button class="btn-action" onclick="triggerTraceability('${p.tarja || p.fol}')">🔗 Generar Ficha de Trazabilidad Completa</button>`;
        }
        if (ingMatches.length > 0) {
          html += renderIngresosTable(ingMatches.slice(0, 5));
          const ing = ingMatches[0];
          html += `<button class="btn-action" onclick="triggerTraceability('${ing.id}')">🔗 Generar Ficha de Trazabilidad hacia Proceso</button>`;
        }
        return html;
      }
      return null;
    }

    function searchByKeywords(seasonKey, q) {
      const season = localDatabase[seasonKey];
      if (!season) return null;

      const stopWords = ['dia', 'los', 'las', 'del', 'para', 'con', 'buscar', 'procesos', 'ingresos', 'folio', 'tarja', 'lote'];
      const tokens = q.split(" ").filter(t => t.length >= 2 && !stopWords.includes(t));
      if (!tokens.length) return null;

      const procMatches = season.procesos.filter(p => {
        const text = normalizeText(`${p.lin} ${p.subp} ${p.et} ${p.obs} ${p.env} ${p.tarja} ${p.fol}`);
        return tokens.every(tok => text.includes(tok));
      });

      const ingMatches = season.ingresos.filter(i => {
        const text = normalizeText(`${i.prod} ${i.mp} ${i.var} ${i.obs} ${i.cod} ${i.env} ${i.id}`);
        return tokens.every(tok => text.includes(tok));
      });

      if (procMatches.length === 0 && ingMatches.length === 0) return null;

      let html = "";
      if (procMatches.length > 0) {
        const totalKg = procMatches.reduce((acc, c) => acc + (c.neto || 0), 0);
        html += `<strong>Procesos / Tarjas (${procMatches.length}):</strong> ${formatNumber(totalKg)} kg netos<br>`;
        html += renderProcesosTable(procMatches.slice(0, 5));
      }
      if (ingMatches.length > 0) {
        const totalKg = ingMatches.reduce((acc, c) => acc + (c.neto || 0), 0);
        html += `<br><strong>Recepciones / Ingresos (${ingMatches.length}):</strong> ${formatNumber(totalKg)} kg netos<br>`;
        html += renderIngresosTable(ingMatches.slice(0, 5));
      }
      return html;
    }

    // ========================================================================
    // GENERADOR DE FICHA DE AUDITORÍA DE TRAZABILIDAD INDUSTRIAL
    // ========================================================================
    function triggerTraceability(num) {
      addUserMessage("Trazabilidad: " + num);
      setTimeout(() => {
        const html = buildAuditTraceabilityCard('actual', num);
        addAssistantMessage(html);
      }, 30);
    }

    function buildAuditTraceabilityCard(seasonKey, id) {
      const season = localDatabase[seasonKey];
      if (!season) return `No hay datos cargados para ${seasonKey}.`;

      // 1. Caso A: Localizado desde Proceso (Salida hacia Materia Prima)
      const proc = season.procesos.find(p => p.tarja === id || p.fol === id);
      if (proc) {
        const glosa = parseGlosa(proc.obs);

        // Vínculo relacional hacia Ingresos por idIngreso extraído o por idproceso
        let ingVinculado = null;
        if (glosa.idIngreso) {
          ingVinculado = season.ingresos.find(i => i.id === glosa.idIngreso);
        }
        if (!ingVinculado) {
          ingVinculado = season.ingresos.find(i => i.idp === proc.idp || (proc.obs && proc.obs.includes(i.id)));
        }

        let html = `<div class="trace-card">
          <div class="trace-header">
            <span>📋 FICHA DE TRAZABILIDAD INDUSTRIAL</span>
            <span>PETROVAL LTDA.</span>
          </div>`;

        // ETAPA 1: RECEPCIÓN DE MATERIA PRIMA
        html += `<div class="trace-section-title">1. RECEPCIÓN EN PLANTA / HUERTO</div>`;
        if (ingVinculado) {
          const foliosIngTxt = ingVinculado.folios && ingVinculado.folios.length ? ingVinculado.folios.join(", ") : "S/F";
          const tarjasIngTxt = ingVinculado.tarjas && ingVinculado.tarjas.length ? ingVinculado.tarjas.join(", ") : "S/T";
          
          html += `<table class="trace-table">
            <tr><td class="label-col">Folio de Ingreso</td><td class="val-col"><strong>${foliosIngTxt}</strong></td></tr>
            <tr><td class="label-col">Tarja de Recepción</td><td class="val-col"><strong>${tarjasIngTxt}</strong></td></tr>
            <tr><td class="label-col">ID Ingreso (idingreso)</td><td class="val-col"><code>${ingVinculado.id}</code></td></tr>
            <tr><td class="label-col">Productor</td><td class="val-col"><strong>${ingVinculado.prod}</strong></td></tr>
            <tr><td class="label-col">Fecha de Recepción</td><td class="val-col">${ingVinculado.fec}</td></tr>
            <tr><td class="label-col">Materia Prima / Variedad</td><td class="val-col">${ingVinculado.mp} (${ingVinculado.var || 'S/Inf'})</td></tr>
            <tr><td class="label-col">Formato y Kilos Recibidos</td><td class="val-col"><strong>${formatNumber(ingVinculado.neto)} kg netos</strong> (${ingVinculado.cant} bultos en ${ingVinculado.env})<br><span style="color:#7F8C8D; font-size:0.72rem;">Bruto: ${formatNumber(ingVinculado.pBruto)} kg | Pallet: ${formatNumber(ingVinculado.pPallet)} kg</span></td></tr>
            <tr><td class="label-col">Código Interno / Obs.</td><td class="val-col">${ingVinculado.cod || 'S/C'} | <em>${ingVinculado.obs || 'S/Obs'}</em></td></tr>
          </table>`;
        } else {
          html += `<div style="padding:10px; font-size:0.78rem; color:#7F8C8D;">
            <em>Origen huerto vinculado a orden general ID Proceso <code>${proc.idp}</code> sin lote individual desglosado en glosa.</em>
          </div>`;
        }

        // ETAPA 2: ENVASADO Y SALIDA A CÁMARA
        html += `<div class="trace-section-title">2. ENVASADO Y SALIDA A CÁMARA (-18°C)</div>
        <table class="trace-table">
          <tr><td class="label-col">Orden de Proceso (idp)</td><td class="val-col"><code>${proc.idp}</code></td></tr>
          <tr><td class="label-col">Línea de Proceso</td><td class="val-col"><strong>${proc.lin}</strong></td></tr>
          <tr><td class="label-col">Etapa Productiva</td><td class="val-col">${proc.et}</td></tr>
          <tr><td class="label-col">Fecha y Hora Envasado</td><td class="val-col">${proc.fec} ${proc.hora ? 'a las ' + proc.hora + ' hrs' : ''}</td></tr>
          <tr><td class="label-col">Folio de Proceso</td><td class="val-col"><strong>${proc.fol}</strong></td></tr>
          <tr><td class="label-col">Tarja de Proceso Final</td><td class="val-col"><strong>${proc.tarja || '-'}</strong></td></tr>
          <tr><td class="label-col">Producto Terminado</td><td class="val-col"><strong>${proc.subp}</strong></td></tr>
          <tr><td class="label-col">Envase y Formato</td><td class="val-col">${proc.env}</td></tr>
          <tr><td class="label-col">Cantidad y Kilos Netos</td><td class="val-col"><strong>${proc.cant} bultos | ${formatNumber(proc.neto)} kg netos</strong></td></tr>
          <tr><td class="label-col">Glosa Original Produsis</td><td class="val-col"><code style="font-size:0.72rem;">${proc.obs || 'Sin glosa'}</code></td></tr>
        </table>`;

        // DESGLOSE COMERCIAL DE GLOSA
        if (glosa.cliente || glosa.lote || glosa.fv) {
          html += `<div class="trace-section-title">3. DESTINO COMERCIAL / ESPECIFICACIÓN CLIENTE</div>
          <table class="trace-table">
            <tr><td class="label-col">Cliente Asignado</td><td class="val-col"><strong>${glosa.cliente || 'S/Inf'}</strong></td></tr>
            <tr><td class="label-col">Lote Comercial</td><td class="val-col"><strong>${glosa.lote || 'S/Inf'}</strong></td></tr>
            <tr><td class="label-col">Fecha de Vencimiento (F.V.)</td><td class="val-col"><strong>${glosa.fv || 'S/Inf'}</strong></td></tr>
          </table>`;
        }

        html += `<div class="trace-callout">
          📌 <strong>Nota de Calidad e Inocuidad:</strong> Los registros operativos de piso (monitoreo de blancher, túnel IQF y planillas POE) corresponden a controles físicos archivados en planta Longaví.
        </div></div>`;

        return html;
      }

      // 2. Caso B: Localizado desde Ingreso (Huerto hacia Procesos)
      const ing = season.ingresos.find(i => 
        i.id === id || 
        (i.tarjas && i.tarjas.includes(id)) || 
        (i.folios && i.folios.includes(id))
      );

      if (ing) {
        let html = `<div class="trace-card">
          <div class="trace-header">
            <span>📋 FICHA DE TRAZABILIDAD (DESDE HUERTO)</span>
            <span>PETROVAL LTDA.</span>
          </div>`;

        html += `<div class="trace-section-title">1. RECEPCIÓN DE MATERIA PRIMA</div>
        <table class="trace-table">
          <tr><td class="label-col">ID Ingreso (idingreso)</td><td class="val-col"><code>${ing.id}</code></td></tr>
          <tr><td class="label-col">Productor</td><td class="val-col"><strong>${ing.prod}</strong></td></tr>
          <tr><td class="label-col">Fecha de Recepción</td><td class="val-col">${ing.fec}</td></tr>
          <tr><td class="label-col">Folios de Ingreso</td><td class="val-col">${ing.folios && ing.folios.length ? ing.folios.join(", ") : 'S/F'}</td></tr>
          <tr><td class="label-col">Tarjas de Huerto</td><td class="val-col">${ing.tarjas && ing.tarjas.length ? ing.tarjas.join(", ") : 'S/T'}</td></tr>
          <tr><td class="label-col">Materia Prima / Variedad</td><td class="val-col">${ing.mp} (${ing.var || 'S/Inf'})</td></tr>
          <tr><td class="label-col">Kilos Netos Recibidos</td><td class="val-col"><strong>${formatNumber(ing.neto)} kg</strong> (${ing.cant} bultos en ${ing.env})</td></tr>
          <tr><td class="label-col">Código Interno / Obs.</td><td class="val-col">${ing.cod || 'S/C'} | <em>${ing.obs || 'Ninguna'}</em></td></tr>
        </table>`;

        // Buscar procesos resultantes
        const procesosHijos = season.procesos.filter(p => p.idp === ing.idp || (p.obs && p.obs.includes(ing.id)));
        html += `<div class="trace-section-title">2. PRODUCTOS Y TARJAS GENERADAS EN PROCESO</div>`;
        if (procesosHijos.length > 0) {
          const totSalida = procesosHijos.reduce((acc, c) => acc + (c.neto || 0), 0);
          html += renderProcesosTable(procesosHijos);
          html += `<div style="padding:8px 10px; font-size:0.78rem; background:#E8F8F5; color:#117A65; font-weight:700;">
            Total Producto Terminado / Salida: ${formatNumber(totSalida)} kg netos (${procesosHijos.length} tarjas generadas)
          </div>`;
        } else {
          html += `<div style="padding:10px; font-size:0.78rem; color:#7F8C8D;">
            <em>Fruta asignada a proceso <code>ID ${ing.idp}</code> (en cámara o pendiente de envasado final).</em>
          </div>`;
        }

        html += `</div>`;
        return html;
      }

      return `❌ No se encontró ningún registro para el identificador <strong>${id}</strong>.`;
    }

    // Funciones de Fechas
    function parseDateFromQuery(q) {
      const meses = {
        ene: "01", feb: "02", mar: "03", abr: "04", may: "05", jun: "06",
        jul: "07", ago: "08", sep: "09", sept: "09", oct: "10", nov: "11", dic: "12",
        enero: "01", febrero: "02", marzo: "03", abril: "04", mayo: "05", junio: "06",
        julio: "07", agosto: "08", septiembre: "09", octubre: "10", noviembre: "11", diciembre: "12"
      };

      const matchNum = q.match(/(\d{1,2})[-/](\d{1,2})[-/](\d{2,4})/);
      if (matchNum) {
        let y = matchNum[3].length === 2 ? "20" + matchNum[3] : matchNum[3];
        return `${("0" + matchNum[1]).slice(-2)}/${("0" + matchNum[2]).slice(-2)}/${y}`;
      }

      const matchTxt = q.match(/(\d{1,2})\s*(?:de|[-/])?\s*([a-z]{3,10})\s*(?:de|[-/])?\s*(\d{2,4})?/);
      if (matchTxt && meses[matchTxt[2]]) {
        let y = matchTxt[3] || "2026";
        if (y.length === 2) y = "20" + y;
        return `${("0" + matchTxt[1]).slice(-2)}/${meses[matchTxt[2]]}/${y}`;
      }
      return null;
    }

    function handleDateSearch(seasonKey, dateStr, q, rawQuery) {
      const season = localDatabase[seasonKey];
      if (!season) return null;

      const soloProc = q.includes("proceso");
      const soloIng  = q.includes("ingreso") || q.includes("recepcion");

      const procList = season.procesos.filter(p => p.fec === dateStr);
      const ingList  = season.ingresos.filter(i => i.fec === dateStr);

      if (procList.length === 0 && ingList.length === 0) {
        return `ℹ️ No se registraron actividades para el <strong>${dateStr}</strong> en la <strong>Temporada Actual</strong>.<br><br>
                <button class="btn-action" onclick="runHistoricalSearchButton('${rawQuery}')">
                  🔍 Buscar fecha en Histórico
                </button>`;
      }

      let html = `<span class="badge-season badge-current">🟢 ${season.label}</span><br>`;
      html += `Resumen operativo para el <strong>${dateStr}</strong>:<br>`;

      if (!soloIng && procList.length > 0) {
        const kg = procList.reduce((acc, c) => acc + (c.neto || 0), 0);
        html += `<br><strong>Procesos (${procList.length} tarjas):</strong> ${formatNumber(kg)} kg netos<br>`;
        html += renderProcesosTable(procList.slice(0, 5));
      }

      if (!soloProc && ingList.length > 0) {
        const kg = ingList.reduce((acc, c) => acc + (c.neto || 0), 0);
        html += `<br><strong>Recepciones (${ingList.length} lotes):</strong> ${formatNumber(kg)} kg netos<br>`;
        html += renderIngresosTable(ingList.slice(0, 5));
      }

      return html;
    }

    function runHistoricalSearchButton(rawQuery) {
      addUserMessage("Buscar en histórico: " + rawQuery);
      setTimeout(() => {
        const qNorm = normalizeText(rawQuery);
        const res2025 = searchByKeywords('t2025', qNorm) || searchByIdentifier('t2025', qNorm.match(/\b\d+\b/)?.[0] || "", qNorm);
        if (res2025) {
          addAssistantMessage(`<span class="badge-season badge-hist">🟠 Temporada 2025-2026</span><br>` + res2025);
          return;
        }

        const res2024 = searchByKeywords('t2024', qNorm) || searchByIdentifier('t2024', qNorm.match(/\b\d+\b/)?.[0] || "", qNorm);
        if (res2024) {
          addAssistantMessage(`<span class="badge-season badge-hist">🟠 Temporada 2024-2025</span><br>` + res2024);
          return;
        }

        addAssistantMessage(`❌ No se encontró ningún registro para <strong>"${rawQuery}"</strong> en los archivos históricos (2024 a 2026).`);
      }, 30);
    }

    // Tablas Resumidas
    function renderIngresosTable(items) {
      let html = '<table class="data-table"><thead><tr><th>ID</th><th>Fecha</th><th>Productor</th><th>Materia Prima</th><th>Kg Neto</th></tr></thead><tbody>';
      items.forEach(it => {
        html += `<tr><td>${it.id}</td><td>${it.fec}</td><td>${it.prod}</td><td>${it.mp} ${it.var}</td><td>${formatNumber(it.neto)}</td></tr>`;
      });
      html += '</tbody></table>';
      return html;
    }

    function renderProcesosTable(items) {
      let html = '<table class="data-table"><thead><tr><th>Folio</th><th>Tarja</th><th>Línea</th><th>Subproducto</th><th>Kg Neto</th></tr></thead><tbody>';
      items.forEach(it => {
        html += `<tr><td>${it.fol}</td><td>${it.tarja || '-'}</td><td>${it.lin}</td><td>${it.subp}</td><td>${formatNumber(it.neto)}</td></tr>`;
      });
      html += '</tbody></table>';
      return html;
    }

    function normalizeText(str) {
      return String(str || "").toLowerCase().normalize("NFD").replace(/[\u0300-\u036f]/g, "").trim();
    }

    function formatNumber(num) {
      if (!num || isNaN(num)) return "0";
      return Number(num).toLocaleString('es-CL', { maximumFractionDigits: 1 });
    }

    function addUserMessage(msg) {
      const container = document.getElementById('chat-container');
      const div = document.createElement('div');
      div.className = 'message user';
      div.textContent = msg;
      container.appendChild(div);
      container.scrollTop = container.scrollHeight;
    }

    function addAssistantMessage(html) {
      const container = document.getElementById('chat-container');
      const div = document.createElement('div');
      div.className = 'message assistant';
      div.innerHTML = html;
      container.appendChild(div);
      container.scrollTop = container.scrollHeight;
    }
  </script>
</body>
</html>
