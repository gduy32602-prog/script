// ==UserScript==
// @name         Azlink / Xseo Shortlink Auto-Bypass (Full Build)
// @namespace    https://azlink.io/
// @version      2.0.0
// @description  Tự động hoá toàn bộ shortlink azlink.io: bắt phiên nhiệm vụ, đồng bộ widget Xseo 2 chặng, giải thử thách tương tác, xử lý Turnstile, lấy mã xác nhận, tự điền và mở khoá link đích. Có nút dừng, chống treo, tự phục hồi khi mất nhịp tim.
// @author       quan2111 & penguinchimbe
// @match        *://azlink.io/*
// @match        *://*.azlink.io/*
// @match        *://linkxzx.online/*
// @icon         https://azlink.io/azlink-icon.svg
// @grant        GM_xmlhttpRequest
// @grant        GM_setClipboard
// @grant        GM_notification
// @grant        unsafeWindow
// @connect      *
// @run-at       document-start
// @noframes
// ==/UserScript==

(function () {
    'use strict';

    // =========================================================================
    // 0. HẰNG SỐ
    // =========================================================================
    const SCRIPT_NAME = 'Azlink Bypass';
    const VERSION = '2.0.0';
    const LS_SETTINGS = 'azbp:v2:settings';
    const SS_LAST = 'azbp:v2:last:';

    const DEF = {
        apiHost: 'https://linkxzx.online',
        widgetKeyFallback: 'wk_b03d125c4cce54f208096e53432a0436',
        tickMs: 500,
        heartbeatMs: 1500,
        claimMaxMs: 8 * 60 * 1000,
        claimWaitMinMs: 1200,
        claimWaitMaxMs: 6000,
        turnstileTimeoutMs: 180000,
        submitWatchMs: 90000,
        stallWarnMs: 20000,
        stallAbortMs: 75000,
        maxLogLines: 300,
        destPatterns: [
            /^https:\/\/pub\.cryptolinkforearn\.com\/finish\/\?code=[\w\-]+/i
        ],
        blockedHost: /(^|\.)(azlink\.io|linkxzx\.online|xseo\.[a-z]+|cloudflare\.com|challenges\.cloudflare\.com|google\.com|googleapis\.com|gstatic\.com|facebook\.com|fbcdn\.net|doubleclick\.net|googletagmanager\.com|google-analytics\.com)$/i,
        fatalCodes: [
            'TASK_NOT_ACTIVE',
            'TASK_SESSION_INVALID',
            'WIDGET_SESSION_INVALID',
            'COUNTRY_NOT_ALLOWED',
            'NETWORK_TYPE_DENIED',
            'PRIVATE_MODE_DENIED'
        ]
    };

    // Cấu hình người dùng (lưu localStorage)
    const S = {
        autoStart: true,
        autoSubmit: true,
        autoOpenDest: false,
        autoAdvance: true,
        debug: false
    };
    try {
        const raw = localStorage.getItem(LS_SETTINGS);
        if (raw) Object.assign(S, JSON.parse(raw) || {});
    } catch (e) { /* ignore */ }

    function saveSettings() {
        try { localStorage.setItem(LS_SETTINGS, JSON.stringify(S)); } catch (e) { /* ignore */ }
    }

    // =========================================================================
    // 1. TRẠNG THÁI
    // =========================================================================
    const targetWin = (typeof unsafeWindow !== 'undefined' && unsafeWindow) ? unsafeWindow : window;

    function readAlias() {
        try {
            const m = location.pathname.match(/\/s\/([A-Za-z0-9_\-]+)/);
            return m ? m[1] : '';
        } catch (e) { return ''; }
    }

    const state = {
        alias: readAlias(),
        running: false,
        starting: false,
        claiming: false,
        transitioning: false,
        done: false,

        task: null,
        widgetKey: '',
        apiHost: DEF.apiHost,
        trafficType: 'unknown',
        keyword: '',

        targetUrl: '',
        activeUrl: '',
        stage2Url: '',
        autoFilledUrl: '',
        secondPageMode: 'fixed_url',
        html: '',
        htmlUrl: '',

        stage: 1,
        twoPage: false,
        stage2Started: false,
        extendCount: 0,
        lastExtendFrom: null,
        page1: 90,
        page2: 0,
        total: 90,
        remaining: 90,
        serverRemaining: null,
        stageRemaining: null,
        countdownTarget: 0,
        stageEndTime: 0,

        seq: 0,
        hbInFlight: false,
        lastHbSent: 0,
        lastHbOk: 0,
        lastHbError: '',

        challenge: null,
        challengeSince: 0,
        challengeTries: 0,
        challengeDropCount: 0,
        ignoreChallenge: false,
        scrollY: 1200,

        turnstileRequired: false,
        turnstileSiteKey: '',
        turnstileOrigin: '',
        turnstileToken: '',

        code: '',
        dest: '',
        linksBeforeSubmit: null,

        worker: null,
        fallbackTimer: null,
        submitTimer: null,
        destTimer: null,
        bootTimer: null
    };

    // =========================================================================
    // 2. TIỆN ÍCH
    // =========================================================================
    function msg(e) {
        if (!e) return 'không rõ';
        if (typeof e === 'string') return e;
        return e.message || String(e);
    }

    function num(v) {
        const n = Number(v);
        return Number.isFinite(n) ? n : NaN;
    }

    function clamp(v, lo, hi) { return Math.max(lo, Math.min(hi, v)); }

    function safeUrl(raw, base) {
        try { return new URL(String(raw || '').trim(), base || location.href); } catch (e) { return null; }
    }

    function originOf(u) {
        const p = safeUrl(u);
        return p ? p.origin : location.origin;
    }

    function isHttp(u) {
        const p = safeUrl(u);
        return !!p && /^https?:$/.test(p.protocol);
    }

    function sleep(ms) { return new Promise((r) => setTimeout(r, ms)); }

    function jsonBody(obj) {
        try { return JSON.stringify(obj); } catch (e) { return '{}'; }
    }

    function truncate(s, n) {
        s = String(s == null ? '' : s);
        return s.length > n ? s.slice(0, n) + '…' : s;
    }

    // Tìm object chứa taskId + sessionToken trong cây dữ liệu bất kỳ
    function deepFindTask(root, depth, budget, seen) {
        if (!root || typeof root !== 'object') return null;
        if (depth > 8 || budget.n <= 0) return null;
        if (seen.has(root)) return null;
        seen.add(root);
        budget.n--;

        try {
            const tid = root.taskId !== undefined ? root.taskId : root.task_id;
            const tok = root.sessionToken !== undefined ? root.sessionToken : root.session_token;
            if (typeof tid === 'string' && tid && typeof tok === 'string' && tok) {
                return root;
            }
            const sub = root.task;
            if (sub && typeof sub === 'object') {
                const stid = sub.taskId !== undefined ? sub.taskId : sub.task_id;
                const stok = sub.sessionToken !== undefined ? sub.sessionToken : sub.session_token;
                if (typeof stid === 'string' && stid && typeof stok === 'string' && stok) return sub;
            }
        } catch (e) { /* ignore */ }

        let keys;
        try { keys = Object.keys(root).slice(0, 80); } catch (e) { return null; }
        for (let i = 0; i < keys.length; i++) {
            let v;
            try { v = root[keys[i]]; } catch (e) { continue; }
            if (v && typeof v === 'object') {
                const r = deepFindTask(v, depth + 1, budget, seen);
                if (r) return r;
            }
        }
        return null;
    }

    function findTaskInObject(root) {
        return deepFindTask(root, 0, { n: 8000 }, new WeakSet());
    }

    // Tìm link đích trong response bất kỳ
    const DEST_KEYS = /^(destinationurl|destination_url|targeturl|target_url|finalurl|final_url|redirecturl|redirect_url|desturl|dest_url|unlockedurl|unlocked_url|link)$/i;
    function deepFindDest(root, depth, budget, seen) {
        if (!root || typeof root !== 'object') return '';
        if (depth > 6 || budget.n <= 0) return '';
        if (seen.has(root)) return '';
        seen.add(root);
        budget.n--;

        let keys;
        try { keys = Object.keys(root).slice(0, 60); } catch (e) { return ''; }
        for (let i = 0; i < keys.length; i++) {
            let v;
            try { v = root[keys[i]]; } catch (e) { continue; }
            if (typeof v === 'string') {
                const looksLikeUrl = /^https?:\/\//i.test(v);
                if (looksLikeUrl && DEST_KEYS.test(keys[i])) return v;
            } else if (v && typeof v === 'object') {
                const r = deepFindDest(v, depth + 1, budget, seen);
                if (r) return r;
            }
        }
        return '';
    }

    function findDestInObject(root) {
        return deepFindDest(root, 0, { n: 4000 }, new WeakSet());
    }

    function matchesDestPattern(url) {
        if (!url) return false;
        for (let i = 0; i < DEF.destPatterns.length; i++) {
            if (DEF.destPatterns[i].test(url)) return true;
        }
        return false;
    }

    function isBlockedHost(url) {
        const p = safeUrl(url);
        if (!p) return true;
        return DEF.blockedHost.test(p.hostname);
    }

    // =========================================================================
    // 3. GIAO DIỆN
    // =========================================================================
    const ui = { ready: false };
    let panel = null;
    let mounted = false;
    let logLines = 0;

    const CSS = `
        #az2-panel{position:fixed;right:18px;bottom:18px;width:394px;max-width:calc(100vw - 24px);
            background:#0a0f1a;color:#e6ebf5;border:1px solid #1e293b;border-radius:14px;
            box-shadow:0 18px 44px rgba(0,0,0,.62);font:13px/1.45 ui-sans-serif,system-ui,-apple-system,"Segoe UI",Roboto,Arial,sans-serif;
            z-index:2147483647;overflow:hidden;transition:width .2s ease}
        #az2-panel.min{width:230px}
        #az2-panel.min #az2-body{display:none}
        #az2-head{padding:10px 14px;background:linear-gradient(135deg,#0f172a,#1e1b4b);
            display:flex;align-items:center;justify-content:space-between;gap:8px;border-bottom:1px solid #1e293b;
            cursor:move;user-select:none;touch-action:none}
        #az2-title{display:flex;align-items:center;gap:8px;font-weight:700;font-size:13px;color:#38bdf8}
        #az2-dot{width:8px;height:8px;border-radius:50%;background:#10b981;box-shadow:0 0 8px #10b981;flex:0 0 auto}
        #az2-dot.busy{background:#f59e0b;box-shadow:0 0 8px #f59e0b}
        #az2-dot.err{background:#ef4444;box-shadow:0 0 8px #ef4444}
        #az2-ver{font-size:10px;color:#94a3b8;font-weight:400}
        #az2-head-right{display:flex;gap:2px}
        .az2-icon{background:transparent;border:0;color:#94a3b8;cursor:pointer;font-size:15px;line-height:1;
            padding:3px 6px;border-radius:5px}
        .az2-icon:hover{background:#334155;color:#fff}
        #az2-body{padding:12px 13px 13px;display:flex;flex-direction:column;gap:10px;max-height:calc(100vh - 120px);overflow:auto}
        .az2-row{display:flex;align-items:center;justify-content:space-between;gap:8px;font-size:12px;color:#94a3b8}
        .az2-badge{padding:2px 8px;border-radius:6px;font-size:10.5px;font-weight:700;text-transform:uppercase;letter-spacing:.4px}
        .az2-b-gray{background:#1e293b;color:#94a3b8}
        .az2-b-blue{background:#1e3a8a;color:#93c5fd}
        .az2-b-green{background:#064e3b;color:#6ee7b7}
        .az2-b-purple{background:#581c87;color:#d8b4fe}
        .az2-b-red{background:#450a0a;color:#fca5a5}
        #az2-status{padding:8px 11px;border-radius:8px;font-size:12px;line-height:1.4;background:#1e293b;color:#94a3b8}
        #az2-status.ok{background:#064e3b;color:#34d399}
        #az2-status.err{background:#450a0a;color:#f87171}
        #az2-status.busy{background:#1e3a8a;color:#93c5fd}
        #az2-keyword{display:none;background:#1e293b;padding:6px 10px;border-radius:6px;font-size:12px;color:#38bdf8;word-break:break-word}
        .az2-label{font-size:11.5px;color:#cbd5e1;margin-bottom:4px;display:block}
        .az2-input{width:100%;box-sizing:border-box;background:#0f172a;border:1px solid #334155;color:#f8fafc;
            padding:8px 11px;border-radius:8px;font-size:12.5px;outline:none}
        .az2-input:focus{border-color:#38bdf8}
        .az2-btns{display:flex;gap:7px}
        .az2-btn{border:0;border-radius:8px;padding:9px 12px;font-weight:600;font-size:12.5px;cursor:pointer;
            display:inline-flex;align-items:center;justify-content:center;gap:5px;font-family:inherit}
        .az2-btn:disabled{opacity:.45;cursor:not-allowed}
        .az2-primary{background:linear-gradient(135deg,#0284c7,#2563eb);color:#fff}
        .az2-primary:hover:not(:disabled){filter:brightness(1.08)}
        .az2-danger{background:#7f1d1d;color:#fecaca;border:1px solid #991b1b}
        .az2-secondary{background:#1e293b;color:#cbd5e1;border:1px solid #334155}
        .az2-secondary:hover:not(:disabled){background:#334155;color:#fff}
        #az2-progress{display:none;background:#0f172a;border:1px solid #1e293b;border-radius:8px;padding:9px 10px}
        .az2-track{height:6px;background:#1e293b;border-radius:3px;overflow:hidden;margin-top:6px}
        #az2-fill{height:100%;width:0;background:linear-gradient(90deg,#38bdf8,#10b981);transition:width .25s linear}
        #az2-ts{display:none;background:#0f172a;border:1px solid #f59e0b;border-radius:8px;padding:8px}
        #az2-ts-frame{width:100%;height:78px;border:0;display:block;overflow:hidden}
        .az2-box{display:none;border-radius:8px;padding:9px 10px;text-align:center}
        #az2-code{background:#064e3b;border:1px solid #059669}
        #az2-dest{background:#172554;border:1px solid #3b82f6}
        .az2-monobig{font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-size:21px;font-weight:800;
            letter-spacing:3px;color:#34d399;margin:3px 0;user-select:all}
        .az2-link{display:block;word-break:break-all;font-size:11.5px;color:#93c5fd;text-decoration:underline;margin:5px 0}
        #az2-log{background:#020617;border:1px solid #1e293b;border-radius:7px;padding:7px 8px;
            font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-size:10.5px;line-height:1.5;color:#94a3b8;
            height:96px;overflow:auto;white-space:pre-wrap;word-break:break-word}
        .az2-chk{display:flex;align-items:center;gap:6px;font-size:11.5px;color:#94a3b8;cursor:pointer;user-select:none}
        .az2-chk input{accent-color:#0ea5e9;margin:0}
        .az2-mini{font-size:10.5px;color:#64748b;text-align:center}
        .az2-sep{height:1px;background:#1e293b;margin:1px 0}
    `;

    const HTML = `
        <div id="az2-head">
            <div id="az2-title">
                <span id="az2-dot"></span>
                <span>${SCRIPT_NAME} <span id="az2-ver">v${VERSION}</span></span>
            </div>
            <div id="az2-head-right">
                <button class="az2-icon" id="az2-min" title="Thu nhỏ / mở rộng">−</button>
            </div>
        </div>
        <div id="az2-body">
            <div class="az2-row">
                <span>Shortlink: <b id="az2-alias">—</b></span>
                <span class="az2-badge az2-b-gray" id="az2-badge">đang quét</span>
            </div>

            <div id="az2-keyword"></div>
            <div id="az2-status">Đang nhận diện phiên nhiệm vụ...</div>

            <div>
                <label class="az2-label" for="az2-url">URL website nhiệm vụ</label>
                <input type="text" class="az2-input" id="az2-url" placeholder="Dán link website nhiệm vụ vào đây..." spellcheck="false">
            </div>

            <div class="az2-btns">
                <button class="az2-btn az2-primary" id="az2-start" style="flex:2">▶ Bắt đầu</button>
                <button class="az2-btn az2-danger" id="az2-stop" style="flex:1" disabled>■ Dừng</button>
                <button class="az2-btn az2-secondary" id="az2-change" style="flex:1" title="Đổi nhiệm vụ khác">↻ Đổi</button>
            </div>

            <div id="az2-progress">
                <div class="az2-row" style="color:#e2e8f0;font-weight:700">
                    <span id="az2-stage">Chờ bắt đầu</span>
                    <span id="az2-time">--</span>
                </div>
                <div class="az2-track"><div id="az2-fill"></div></div>
            </div>

            <div id="az2-ts">
                <div style="font-size:11px;color:#fbbf24;font-weight:700;margin-bottom:5px">XÁC MINH CAPTCHA WIDGET</div>
                <div id="az2-ts-wrap"></div>
                <div style="display:flex;gap:6px;margin-top:6px">
                    <input type="text" class="az2-input" id="az2-ts-token" placeholder="Hoặc dán token turnstile vào đây" style="flex:2;font-size:11px;padding:6px 8px">
                    <button class="az2-btn az2-secondary" id="az2-ts-use" style="flex:1;padding:6px;font-size:11px">Dùng</button>
                </div>
            </div>

            <div class="az2-box" id="az2-code">
                <div style="font-size:10.5px;color:#6ee7b7;font-weight:700">MÃ XÁC NHẬN</div>
                <div class="az2-monobig" id="az2-code-text">------</div>
                <button class="az2-btn az2-secondary" id="az2-copy-code" style="width:100%;padding:5px;font-size:11px">📋 Sao chép mã</button>
            </div>

            <div class="az2-box" id="az2-dest">
                <div style="font-size:10.5px;color:#93c5fd;font-weight:700">LINK ĐÍCH ĐÃ MỞ KHOÁ</div>
                <a class="az2-link" id="az2-dest-link" target="_blank" rel="noopener noreferrer"></a>
                <div style="display:flex;gap:6px;margin-top:5px">
                    <button class="az2-btn az2-secondary" id="az2-copy-dest" style="flex:1;padding:5px;font-size:11px">Copy link</button>
                    <button class="az2-btn az2-primary" id="az2-open-dest" style="flex:1;padding:5px;font-size:11px">Mở link</button>
                </div>
            </div>

            <div class="az2-sep"></div>

            <label class="az2-chk"><input type="checkbox" id="az2-c-auto-start"> Tự chạy khi bắt được nhiệm vụ</label>
            <label class="az2-chk"><input type="checkbox" id="az2-c-auto-submit"> Tự nhập mã &amp; bấm xác nhận</label>
            <label class="az2-chk"><input type="checkbox" id="az2-c-auto-open"> Tự mở link đích khi xong</label>

            <div id="az2-log"></div>
            <div class="az2-btns">
                <button class="az2-btn az2-secondary" id="az2-diag" style="flex:1;padding:6px;font-size:11px">🩺 Chẩn đoán</button>
                <button class="az2-btn az2-secondary" id="az2-copy-log" style="flex:1;padding:6px;font-size:11px">Copy log</button>
            </div>
            <div class="az2-mini">Alt+B bắt đầu · Alt+S dừng</div>
        </div>
    `;

    function initUI() {
        if (ui.ready) return;

        try {
            const style = document.createElement('style');
            style.id = 'az2-style';
            style.textContent = CSS;
            (document.head || document.documentElement).appendChild(style);
        } catch (e) { /* ignore */ }

        panel = document.createElement('div');
        panel.id = 'az2-panel';
        panel.innerHTML = HTML;

        const q = (sel) => panel.querySelector(sel);
        ui.panel = panel;
        ui.head = q('#az2-head');
        ui.dot = q('#az2-dot');
        ui.min = q('#az2-min');
        ui.alias = q('#az2-alias');
        ui.badge = q('#az2-badge');
        ui.keyword = q('#az2-keyword');
        ui.status = q('#az2-status');
        ui.url = q('#az2-url');
        ui.start = q('#az2-start');
        ui.stop = q('#az2-stop');
        ui.change = q('#az2-change');
        ui.progress = q('#az2-progress');
        ui.stage = q('#az2-stage');
        ui.time = q('#az2-time');
        ui.fill = q('#az2-fill');
        ui.ts = q('#az2-ts');
        ui.tsWrap = q('#az2-ts-wrap');
        ui.tsToken = q('#az2-ts-token');
        ui.tsUse = q('#az2-ts-use');
        ui.code = q('#az2-code');
        ui.codeText = q('#az2-code-text');
        ui.copyCode = q('#az2-copy-code');
        ui.dest = q('#az2-dest');
        ui.destLink = q('#az2-dest-link');
        ui.copyDest = q('#az2-copy-dest');
        ui.openDest = q('#az2-open-dest');
        ui.cAutoStart = q('#az2-c-auto-start');
        ui.cAutoSubmit = q('#az2-c-auto-submit');
        ui.cAutoOpen = q('#az2-c-auto-open');
        ui.log = q('#az2-log');
        ui.diag = q('#az2-diag');
        ui.copyLog = q('#az2-copy-log');

        ui.alias.textContent = state.alias || '—';
        ui.cAutoStart.checked = !!S.autoStart;
        ui.cAutoSubmit.checked = !!S.autoSubmit;
        ui.cAutoOpen.checked = !!S.autoOpenDest;

        bindUI();
        enableDrag();
        mountUI();
        ui.ready = true;
    }

    function mountUI() {
        if (!panel) return false;
        const host = document.body || document.documentElement;
        if (!host) return false;
        try {
            if (panel.parentNode !== host) host.appendChild(panel);
            mounted = true;
        } catch (e) { /* ignore */ }
        return mounted;
    }

    function bindUI() {
        ui.min.addEventListener('click', () => {
            panel.classList.toggle('min');
            ui.min.textContent = panel.classList.contains('min') ? '+' : '−';
        });

        ui.start.addEventListener('click', () => startRun());
        ui.stop.addEventListener('click', () => stopRun('Bạn đã bấm dừng.'));
        ui.change.addEventListener('click', changeTask);

        ui.copyCode.addEventListener('click', () => {
            if (!state.code) return;
            copyText(state.code);
            log('Đã copy mã xác nhận.');
        });

        ui.copyDest.addEventListener('click', () => {
            if (!state.dest) return;
            copyText(state.dest);
            log('Đã copy link đích.');
        });

        ui.openDest.addEventListener('click', () => {
            if (state.dest) window.open(state.dest, '_blank', 'noopener');
        });

        ui.cAutoStart.addEventListener('change', () => { S.autoStart = ui.cAutoStart.checked; saveSettings(); });
        ui.cAutoSubmit.addEventListener('change', () => { S.autoSubmit = ui.cAutoSubmit.checked; saveSettings(); });
        ui.cAutoOpen.addEventListener('change', () => { S.autoOpenDest = ui.cAutoOpen.checked; saveSettings(); });

        ui.url.addEventListener('keydown', (e) => {
            if (e.key === 'Enter') startRun();
        });

        ui.tsUse.addEventListener('click', () => {
            const t = (ui.tsToken.value || '').trim();
            if (t.length < 10) { log('Token quá ngắn, kiểm tra lại.'); return; }
            state.turnstileToken = t;
            log('Đã nhận token turnstile thủ công.');
        });

        ui.diag.addEventListener('click', runDiagnostics);

        ui.copyLog.addEventListener('click', () => {
            copyText(ui.log.textContent || '');
            log('Đã copy toàn bộ log.');
        });

        document.addEventListener('keydown', (e) => {
            if (!e.altKey) return;
            const k = (e.key || '').toLowerCase();
            if (k === 'b') { e.preventDefault(); startRun(); }
            if (k === 's') { e.preventDefault(); stopRun('Bạn đã bấm dừng.'); }
        });
    }

    function enableDrag() {
        let dragging = false, sx = 0, sy = 0, ox = 0, oy = 0;

        ui.head.addEventListener('pointerdown', (e) => {
            if (e.target && e.target.closest && e.target.closest('button')) return;
            const r = panel.getBoundingClientRect();
            dragging = true;
            sx = e.clientX; sy = e.clientY;
            ox = r.left; oy = r.top;
            panel.style.right = 'auto';
            panel.style.bottom = 'auto';
            panel.style.left = ox + 'px';
            panel.style.top = oy + 'px';
            try { ui.head.setPointerCapture(e.pointerId); } catch (err) { /* ignore */ }
        });

        ui.head.addEventListener('pointermove', (e) => {
            if (!dragging) return;
            const w = panel.offsetWidth || 394;
            const h = 44;
            const nx = clamp(ox + (e.clientX - sx), 4, Math.max(4, window.innerWidth - w - 4));
            const ny = clamp(oy + (e.clientY - sy), 4, Math.max(4, window.innerHeight - h - 4));
            panel.style.left = nx + 'px';
            panel.style.top = ny + 'px';
        });

        const endDrag = () => { dragging = false; };
        ui.head.addEventListener('pointerup', endDrag);
        ui.head.addEventListener('pointercancel', endDrag);
    }

    function log(text) {
        const line = '[' + new Date().toLocaleTimeString() + '] ' + text;
        try {
            if (ui.log) {
                ui.log.textContent += line + '\n';
                logLines++;
                if (logLines > DEF.maxLogLines) {
                    const parts = ui.log.textContent.split('\n');
                    ui.log.textContent = parts.slice(-DEF.maxLogLines).join('\n');
                    logLines = DEF.maxLogLines;
                }
                ui.log.scrollTop = ui.log.scrollHeight;
            }
        } catch (e) { /* ignore */ }
        try { console.log('[' + SCRIPT_NAME + '] ' + text); } catch (e) { /* ignore */ }
    }

    function setStatus(text, tone) {
        if (!ui.ready) return;
        ui.status.textContent = text;
        ui.status.className = tone || '';
    }

    function setDot(kind) {
        if (!ui.ready) return;
        ui.dot.className = kind === 'busy' ? 'busy' : (kind === 'err' ? 'err' : '');
    }

    function setBadge(text, cls) {
        if (!ui.ready) return;
        ui.badge.textContent = text;
        ui.badge.className = 'az2-badge ' + (cls || 'az2-b-gray');
    }

    function updateProgress() {
        if (!ui.ready) return;
        ui.time.textContent = state.remaining > 0 ? state.remaining + 's' : '0s';
        const denom = Math.max(1, state.total || 1);
        const pct = clamp(Math.round(((denom - state.remaining) / denom) * 100), 0, 100);
        ui.fill.style.width = pct + '%';
        const label = state.twoPage ? ('Trang ' + state.stage + '/2') : 'Trang 1/1';
        ui.stage.textContent = label + ' · còn ' + Math.max(0, state.remaining) + 's';
    }

    function showCode(code) {
        if (!ui.ready) return;
        state.code = code;
        ui.codeText.textContent = code;
        ui.code.style.display = 'block';
    }

    function showDest(url) {
        if (!ui.ready) return;
        state.dest = url;
        ui.destLink.href = url;
        ui.destLink.textContent = url;
        ui.dest.style.display = 'block';
    }

    function copyText(text) {
        try {
            if (typeof GM_setClipboard === 'function') { GM_setClipboard(text); return; }
        } catch (e) { /* ignore */ }
        try {
            if (navigator.clipboard && navigator.clipboard.writeText) { navigator.clipboard.writeText(text); return; }
        } catch (e) { /* ignore */ }
        try {
            const ta = document.createElement('textarea');
            ta.value = text;
            document.body.appendChild(ta);
            ta.select();
            document.execCommand('copy');
            document.body.removeChild(ta);
        } catch (e) { /* ignore */ }
    }

    function notify(title, text) {
        try {
            if (typeof GM_notification === 'function') {
                GM_notification({ title: title, text: text, timeout: 6000 });
            }
        } catch (e) { /* ignore */ }
    }

    // =========================================================================
    // 4. TẦNG MẠNG
    // =========================================================================
    function request(method, url, opts) {
        const o = opts || {};
        const headers = Object.assign({}, o.headers || {});
        const body = o.json !== undefined ? jsonBody(o.json) : (o.body || null);
        if (o.json !== undefined) headers['Content-Type'] = 'application/json';
        const timeout = o.timeout || 20000;

        const parse = (status, text) => {
            let data = null;
            if (text) { try { data = JSON.parse(text); } catch (e) { data = null; } }
            return { ok: status >= 200 && status < 300, status: status, data: data, raw: text || '' };
        };

        return new Promise((resolve) => {
            let settled = false;
            const done = (r) => { if (!settled) { settled = true; resolve(r); } };

            const viaFetch = () => {
                const f = targetWin && typeof targetWin.fetch === 'function' ? targetWin.fetch : null;
                if (!f) {
                    done({ ok: false, status: 0, data: null, raw: '', error: 'no-transport' });
                    return;
                }
                const timer = setTimeout(() => done({ ok: false, status: 0, data: null, raw: '', error: 'timeout' }), timeout);
                try {
                    f.call(targetWin, url, {
                        method: method.toUpperCase(),
                        headers: headers,
                        body: body === null ? undefined : body,
                        credentials: 'include',
                        cache: 'no-store'
                    }).then((res) => res.text().then((text) => {
                        clearTimeout(timer);
                        done(parse(res.status, text));
                    })).catch((err) => {
                        clearTimeout(timer);
                        done({ ok: false, status: 0, data: null, raw: '', error: msg(err) });
                    });
                } catch (e) {
                    clearTimeout(timer);
                    done({ ok: false, status: 0, data: null, raw: '', error: msg(e) });
                }
            };

            if (typeof GM_xmlhttpRequest === 'function') {
                const send = (hdrs) => GM_xmlhttpRequest({
                    method: method.toUpperCase(),
                    url: url,
                    headers: hdrs,
                    data: body === null ? undefined : body,
                    timeout: timeout,
                    onload: (res) => done(parse(res.status, res.responseText)),
                    onerror: viaFetch,
                    ontimeout: viaFetch
                });

                try {
                    send(headers);
                    return;
                } catch (e) {
                    const safe = {};
                    Object.keys(headers).forEach((k) => {
                        if (!/^(origin|referer)$/i.test(k)) safe[k] = headers[k];
                    });
                    try {
                        send(safe);
                        return;
                    } catch (e2) {
                        log('Không gửi được request, thử fetch: ' + msg(e2));
                    }
                }
            }

            viaFetch();
        });
    }

    // =========================================================================
    // 5. BẮT GÓI MẠNG CỦA TRANG
    // =========================================================================
    const TAP_URL = /(\/open|\/change|\/submit|\/report|\/verify|\/complete|\/finish|\/claim|\/code|\/go\/)/i;

    function tapResponse(url, text) {
        if (!text || typeof text !== 'string') return;
        let data = null;
        try { data = JSON.parse(text); } catch (e) { return; }

        try {
            if (data && typeof data === 'object') {
                if (/\/open|\/change|\/code|\/claim|\/verify|\/complete|\/finish/i.test(url)) {
                    const t = findTaskInObject(data);
                    if (t) onTaskFound(t, 'network');
                }
                const d = findDestInObject(data);
                if (d) onDestFound(d, 'network');
            }
        } catch (e) { /* ignore */ }
    }

    function installTaps() {
        try {
            const w = targetWin;
            const nativeFetch = w.fetch;
            if (typeof nativeFetch === 'function' && !nativeFetch.__az2patched) {
                const patched = function () {
                    const args = Array.prototype.slice.call(arguments);
                    return nativeFetch.apply(this, args).then((res) => {
                        try {
                            const u = typeof args[0] === 'string' ? args[0] : (args[0] && args[0].url);
                            if (u && TAP_URL.test(u) && res && typeof res.clone === 'function') {
                                res.clone().text().then((text) => tapResponse(u, text)).catch(() => {});
                            }
                        } catch (e) { /* ignore */ }
                        return res;
                    });
                };
                patched.__az2patched = true;
                try { w.fetch = patched; } catch (e) { /* ignore */ }
            }
        } catch (e) { /* ignore */ }

        try {
            const w = targetWin;
            const XHR = w.XMLHttpRequest;
            if (XHR && XHR.prototype && !XHR.prototype.__az2patched) {
                const origOpen = XHR.prototype.open;
                const origSend = XHR.prototype.send;

                XHR.prototype.open = function (method, url) {
                    try { this.__az2url = typeof url === 'string' ? url : String(url || ''); } catch (e) { /* ignore */ }
                    return origOpen.apply(this, arguments);
                };

                XHR.prototype.send = function () {
                    const self = this;
                    try {
                        self.addEventListener('load', function () {
                            try {
                                const u = self.__az2url || '';
                                if (u && TAP_URL.test(u) && self.responseType !== 'blob' && self.responseType !== 'arraybuffer') {
                                    tapResponse(u, self.responseText);
                                }
                            } catch (e) { /* ignore */ }
                        });
                    } catch (e) { /* ignore */ }
                    return origSend.apply(this, arguments);
                };
                XHR.prototype.__az2patched = true;
            }
        } catch (e) { /* ignore */ }
    }

    // =========================================================================
    // 6. NHẬN DIỆN NHIỆM VỤ / WIDGET
    // =========================================================================
    function onTaskFound(task, source) {
        if (!task || typeof task !== 'object') return;
        const taskId = task.taskId !== undefined ? task.taskId : task.task_id;
        const sessionToken = task.sessionToken !== undefined ? task.sessionToken : task.session_token;
        if (!taskId || !sessionToken) return;

        task = Object.assign({}, task, { taskId: String(taskId), sessionToken: String(sessionToken) });
        if (state.task && state.task.taskId === task.taskId && state.task.sessionToken === task.sessionToken) return;

        state.task = task;
        const ins = task.instructions || {};
        state.trafficType = ins.trafficType || task.trafficType || state.trafficType || 'unknown';
        state.keyword = ins.keyword || state.keyword || '';
        if (ins.targetSecondaryUrl) state.stage2Url = ins.targetSecondaryUrl;
        if (ins.widgetKey) state.widgetKey = ins.widgetKey;

        log('Bắt được nhiệm vụ (' + source + '): loại=' + String(state.trafficType).toUpperCase() + ', taskId=' + truncate(task.taskId, 12) + '…');
        setBadge(String(state.trafficType).toUpperCase(), badgeClass(state.trafficType));
        setStatus('Đã nhận nhiệm vụ (' + String(state.trafficType).toUpperCase() + '). Sẵn sàng.', '');

        if (state.trafficType === 'search' && state.keyword && ui.ready) {
            ui.keyword.textContent = 'Từ khóa: "' + state.keyword + '"';
            ui.keyword.style.display = 'block';
        }

        let autoUrl = ins.directTargetUrl || ins.visitUrl || ins.targetUrl || ins.websiteUrl || '';
        if (!isHttp(autoUrl) || /(^|\.)azlink\.io$/i.test((safeUrl(autoUrl) || {}).hostname || '')) autoUrl = '';
        if (autoUrl && ui.ready) {
            const current = (ui.url.value || '').trim();
            if (!current || current === state.autoFilledUrl) {
                ui.url.value = autoUrl;
                state.autoFilledUrl = autoUrl;
            }
        }

        if (S.autoStart && !state.running && !state.starting && autoUrl) {
            setTimeout(() => { if (!state.running && !state.starting) startRun(); }, 700);
        }
    }

    function badgeClass(type) {
        if (type === 'direct') return 'az2-b-blue';
        if (type === 'search') return 'az2-b-green';
        if (type === 'social') return 'az2-b-purple';
        return 'az2-b-gray';
    }

    function scanReactFiber() {
        try {
            const doc = (targetWin && targetWin.document) ? targetWin.document : document;
            const nodes = [
                doc.getElementById('confirm-code'),
                doc.querySelector('input[inputmode="numeric"]'),
                doc.querySelector('main'),
                doc.getElementById('root'),
                doc.getElementById('__next'),
                doc.body
            ].filter(Boolean);

            for (let i = 0; i < nodes.length; i++) {
                const el = nodes[i];
                let keys = [];
                try { keys = Object.keys(el); } catch (e) { continue; }
                const fiberKey = keys.find((k) => k.indexOf('__reactFiber$') === 0 || k.indexOf('__reactInternalInstance$') === 0);
                if (!fiberKey) continue;

                let curr = null;
                try { curr = el[fiberKey]; } catch (e) { continue; }
                let depth = 0;
                while (curr && depth < 80) {
                    try {
                        let hook = curr.memoizedState;
                        let guard = 0;
                        while (hook && guard < 40) {
                            const s = hook.memoizedState;
                            if (s && typeof s === 'object' && typeof s.taskId === 'string' && s.taskId && typeof s.sessionToken === 'string') {
                                return s;
                            }
                            hook = hook.next;
                            guard++;
                        }
                        const p = curr.memoizedProps;
                        if (p && typeof p === 'object') {
                            if (p.taskId && p.sessionToken) return p;
                            if (p.task && p.task.taskId && p.task.sessionToken) return p.task;
                        }
                    } catch (e) { /* ignore */ }
                    curr = curr.return;
                    depth++;
                }
            }
        } catch (e) { /* ignore */ }
        return null;
    }

    function scanGlobals() {
        const names = ['__NEXT_DATA__', '__INITIAL_STATE__', '__PRELOADED_STATE__', '__APP_DATA__', '__APOLLO_STATE__', '__NUXT__', '__STORE__'];
        for (let i = 0; i < names.length; i++) {
            try {
                const v = targetWin[names[i]] || window[names[i]];
                if (v) {
                    const t = findTaskInObject(v);
                    if (t) return t;
                }
            } catch (e) { /* ignore */ }
        }
        return null;
    }

    function scanStorage() {
        const stores = [];
        try { stores.push(targetWin.sessionStorage); } catch (e) { /* ignore */ }
        try { stores.push(targetWin.localStorage); } catch (e) { /* ignore */ }

        for (let s = 0; s < stores.length; s++) {
            const st = stores[s];
            if (!st) continue;
            try {
                for (let i = 0; i < st.length && i < 120; i++) {
                    const k = st.key(i);
                    const v = st.getItem(k);
                    if (!v || v.length > 200000) continue;
                    if (!/session_?token/i.test(v)) continue;
                    try {
                        const parsed = JSON.parse(v);
                        const t = findTaskInObject(parsed);
                        if (t) return t;
                    } catch (e) { /* ignore */ }
                }
            } catch (e) { /* ignore */ }
        }
        return null;
    }

    function scanHtml() {
        try {
            const scripts = document.querySelectorAll('script');
            for (let i = 0; i < scripts.length; i++) {
                const t = scripts[i].textContent || '';
                if (!/session[_-]?token/i.test(t)) continue;

                const m1 = t.match(/"task[_-]?[Ii]d"\s*:\s*"([A-Za-z0-9_\-]+)"[\s\S]{0,600}?"session[_-]?[Tt]oken"\s*:\s*"([A-Za-z0-9_\-\.]+)"/);
                if (m1) return { taskId: m1[1], sessionToken: m1[2] };

                const m2 = t.match(/"session[_-]?[Tt]oken"\s*:\s*"([A-Za-z0-9_\-\.]+)"[\s\S]{0,600}?"task[_-]?[Ii]d"\s*:\s*"([A-Za-z0-9_\-]+)"/);
                if (m2) return { taskId: m2[2], sessionToken: m2[1] };
            }
        } catch (e) { /* ignore */ }
        return null;
    }

    async function discoverTask(timeoutMs) {
        const deadline = Date.now() + (timeoutMs || 0);
        let clicked = false;

        do {
            if (state.task) return state.task;

            let t = null;
            try { t = scanReactFiber(); } catch (e) { /* ignore */ }
            if (!t) { try { t = scanGlobals(); } catch (e) { /* ignore */ } }
            if (!t) { try { t = scanStorage(); } catch (e) { /* ignore */ } }
            if (!t) { try { t = scanHtml(); } catch (e) { /* ignore */ } }
            if (t) { onTaskFound(t, 'page-scan'); return t; }

            if (!clicked && S.autoAdvance) {
                clicked = true;
                clickPageButton(['Tiếp tục', 'Bắt đầu', 'Lấy link', 'Nhận nhiệm vụ', 'Bắt đầu nhiệm vụ']);
            }

            await sleep(400);
        } while (Date.now() < deadline);

        return state.task;
    }

    function clickPageButton(labels) {
        try {
            const buttons = Array.prototype.slice.call(document.querySelectorAll('button, a[role="button"], [role="button"]'));
            for (let i = 0; i < buttons.length; i++) {
                const b = buttons[i];
                if (panel && panel.contains(b)) continue;
                const text = (b.textContent || '').trim().toLowerCase();
                if (!text) continue;
                if (b.disabled || b.getAttribute('aria-disabled') === 'true') continue;
                for (let j = 0; j < labels.length; j++) {
                    if (text.indexOf(labels[j].toLowerCase()) !== -1) {
                        log('Bấm nút trên trang: "' + truncate(b.textContent.trim(), 30) + '"');
                        b.click();
                        return true;
                    }
                }
            }
        } catch (e) { /* ignore */ }
        return false;
    }

    function parseWidgetFromHtml(html, baseUrl) {
        let key = '';
        let host = '';
        if (!html) return { widgetKey: '', apiHost: '' };

        try {
            const keyRe = /data-key=["']([A-Za-z0-9_\-]{8,})["']/gi;
            let m;
            while ((m = keyRe.exec(html)) !== null) {
                if (/^(wk_|sk_)/.test(m[1])) { key = m[1]; break; }
            }
            if (!key) {
                const m2 = html.match(/["']widgetKey["']\s*:\s*["']([A-Za-z0-9_\-]{8,})["']/i);
                if (m2) key = m2[1];
            }
            if (!key) {
                const m3 = html.match(/\b((?:wk|sk)_[a-f0-9]{16,})\b/i);
                if (m3) key = m3[1];
            }

            const hostMatch = html.match(/data-api=["'](https?:\/\/[^"']+)["']/i) ||
                html.match(/["']apiHost["']\s*:\s*["'](https?:\/\/[^"']+)["']/i);
            if (hostMatch) host = hostMatch[1];
        } catch (e) { /* ignore */ }

        return { widgetKey: key, apiHost: host ? originOf(host) : '' };
    }

    async function fetchTaskPageHtml(url) {
        if (state.html && state.htmlUrl === url) return state.html;
        const res = await request('GET', url, {
            headers: {
                'Accept': 'text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8'
            },
            timeout: 20000
        });
        if (!res.ok || !res.raw) throw new Error('Không tải được trang nhiệm vụ (HTTP ' + res.status + ')');
        state.html = res.raw;
        state.htmlUrl = url;
        return res.raw;
    }

    async function ensureWidgetKey(url) {
        let key = state.task && state.task.instructions ? (state.task.instructions.widgetKey || '') : '';
        if (!key && state.task && state.task.widgetKey) key = state.task.widgetKey;
        let host = '';

        // 1) API public/go của chính azlink (same-origin)
        if (!key && state.task && state.task.sessionToken) {
            try {
                const r = await request('GET', location.origin + '/api/v1/public/go/' + encodeURIComponent(state.task.sessionToken), { timeout: 12000 });
                if (r.ok && r.data) {
                    const camp = r.data.campaign || r.data.instructions || {};
                    if (camp.widgetKey) key = camp.widgetKey;
                    if (camp.targetSecondaryUrl) state.stage2Url = camp.targetSecondaryUrl;
                }
            } catch (e) { /* ignore */ }
        }

        // 2) HTML trang nhiệm vụ
        try {
            const html = await fetchTaskPageHtml(url);
            const parsed = parseWidgetFromHtml(html, url);
            if (!key && parsed.widgetKey) key = parsed.widgetKey;
            if (parsed.apiHost) host = parsed.apiHost;
            if (!state.stage2Url) {
                const picked = pickInternalLink(html, url);
                if (picked) { state.stage2Url = picked; log('Dự phòng Trang 2: ' + truncate(picked, 60)); }
            }
        } catch (e) {
            log('Không tải được HTML trang nhiệm vụ: ' + msg(e));
        }

        state.widgetKey = key || DEF.widgetKeyFallback;
        state.apiHost = host || DEF.apiHost;

        if (!key) log('Không tìm thấy widget key, dùng key dự phòng.');
        log('Widget: key=' + truncate(state.widgetKey, 14) + '…, host=' + state.apiHost);
    }

    function pickInternalLink(html, baseUrl) {
        if (!html) return '';
        try {
            const base = safeUrl(baseUrl);
            if (!base) return '';
            const re = /<a\b[^>]*href=["']([^"'#]+)["']/gi;
            let m;
            const found = [];
            while ((m = re.exec(html)) !== null) {
                const href = m[1].trim();
                if (!href || /^(javascript|mailto|tel|data):/i.test(href)) continue;
                const u = safeUrl(href, base.href);
                if (!u || u.origin !== base.origin) continue;
                if (/\.(css|js|png|jpe?g|gif|svg|webp|ico|pdf|zip|rar|mp4|mp3|woff2?)$/i.test(u.pathname)) continue;
                if (/\/(wp-admin|wp-login|wp-json|feed|xmlrpc|cdn-cgi|login|logout|register|cart|checkout)/i.test(u.pathname)) continue;
                if (u.pathname === base.pathname) continue;
                found.push(u.href);
            }
            if (!found.length) return '';
            found.sort((a, b) => {
                try { return new URL(b).pathname.length - new URL(a).pathname.length; } catch (e) { return 0; }
            });
            return found[0];
        } catch (e) {
            return '';
        }
    }

    async function resolveStage2Url() {
        if (state.stage2Url) return state.stage2Url;
        if (state.task) {
            const ins = state.task.instructions || {};
            if (ins.targetSecondaryUrl) { state.stage2Url = ins.targetSecondaryUrl; return state.stage2Url; }
            if (state.task.targetSecondaryUrl) { state.stage2Url = state.task.targetSecondaryUrl; return state.stage2Url; }
        }
        try {
            const html = state.html || await fetchTaskPageHtml(state.targetUrl);
            const picked = pickInternalLink(html, state.targetUrl);
            if (picked) { state.stage2Url = picked; return picked; }
        } catch (e) { /* ignore */ }

        const u = safeUrl(state.targetUrl);
        if (u) {
            u.searchParams.set('page', '2');
            state.stage2Url = u.toString();
        } else {
            state.stage2Url = state.targetUrl;
        }
        return state.stage2Url;
    }

    // =========================================================================
    // 7. API WIDGET XSEO
    // =========================================================================
    function widgetUrl(path) {
        const base = String(state.apiHost || DEF.apiHost).replace(/\/+$/, '');
        return base + '/api/v1/widget/' + encodeURIComponent(state.widgetKey) + path;
    }

    function widgetHeaders(activeUrl) {
        const ref = activeUrl || state.activeUrl || state.targetUrl || location.href;
        return { 'Origin': originOf(ref), 'Referer': ref };
    }

    async function loadWidgetConfig(url) {
        try {
            const res = await request('GET', widgetUrl('/config'), {
                headers: widgetHeaders(url),
                timeout: 12000
            });
            if (res.ok && res.data) {
                state.turnstileRequired = !!res.data.turnstileRequired;
                state.turnstileSiteKey = String(res.data.turnstileSiteKey || '');
                state.turnstileOrigin = originOf(String(res.data.turnstileOrigin || state.apiHost));
                log('Cấu hình widget: turnstile=' + (state.turnstileRequired ? 'BẬT' : 'tắt'));
            }
        } catch (e) {
            log('Bỏ qua lỗi cấu hình widget: ' + msg(e));
        }
    }

    async function startStage(stage, pageUrl, referrer) {
        state.stage = stage;
        state.activeUrl = pageUrl;

        await request('POST', widgetUrl('/context'), {
            headers: widgetHeaders(pageUrl),
            json: { sessionToken: state.task.sessionToken, url: pageUrl },
            timeout: 15000
        }).catch(() => null);

        const res = await request('POST', widgetUrl('/start'), {
            headers: widgetHeaders(pageUrl),
            json: {
                sessionToken: state.task.sessionToken,
                taskId: state.task.taskId,
                url: pageUrl,
                entryReferrer: referrer || 'https://www.google.com/'
            },
            timeout: 20000
        });

        if (!res.ok || !res.data) {
            const code = res.data && res.data.code;
            const text = (res.data && (res.data.message || res.data.error)) || ('HTTP ' + res.status);
            throw new Error(text + (code ? ' [' + code + ']' : ''));
        }

        applyTiming(res.data, stage);
        return res.data;
    }

    function applyTiming(data, stage) {
        const ins = (state.task && state.task.instructions) ? state.task.instructions : {};

        const p1 = num(data.page1Seconds !== undefined ? data.page1Seconds : ins.page1Seconds);
        const p2 = num(data.page2Seconds !== undefined ? data.page2Seconds : ins.page2Seconds);

        state.page1 = Number.isFinite(p1) && p1 > 0 ? p1 : 90;
        state.page2 = Number.isFinite(p2) && p2 >= 0 ? p2 : 0;
        state.twoPage = !!(data.hasPage2 || state.page2 > 0);
        state.secondPageMode = data.secondPageMode || state.secondPageMode || 'fixed_url';

        if (data.targetSecondaryUrl) state.stage2Url = data.targetSecondaryUrl;

        const srvStage = num(data.currentStage);
        if (state.stage2Started && stage === 2) {
            state.stage = 2;
        } else if (Number.isFinite(srvStage) && srvStage >= 1) {
            state.stage = srvStage;
        } else {
            state.stage = stage || 1;
        }

        const lastSeq = num(data.lastHeartbeatSeq);
        if (Number.isFinite(lastSeq)) state.seq = Math.max(state.seq, lastSeq);

        state.total = state.twoPage ? (state.page1 + state.page2) : state.page1;

        let remaining = num(data.remaining !== undefined ? data.remaining : data.remainingSeconds);
        if (!Number.isFinite(remaining) || remaining <= 0) {
            remaining = (state.stage2Started || stage === 2) ? (state.page2 || 30) : state.total;
        }
        state.remaining = remaining;
        state.serverRemaining = Number.isFinite(remaining) ? remaining : null;
        state.countdownTarget = Date.now() + remaining * 1000;

        let stageRem = num(
            data.stageRemainingSeconds !== undefined ? data.stageRemainingSeconds :
                (state.stage === 2 ? data.stage2RemainingSeconds : data.stage1RemainingSeconds)
        );
        if (!Number.isFinite(stageRem)) stageRem = state.stage === 2 ? state.page2 : state.page1;
        state.stageRemaining = stageRem;
        state.stageEndTime = Date.now() + Math.max(0, stageRem) * 1000;

        log('Thời gian: tổng ' + state.total + 's (T1=' + state.page1 + 's' +
            (state.twoPage ? ', T2=' + state.page2 + 's, mode=' + state.secondPageMode : '') +
            '), chặng hiện tại=' + state.stage + ', còn ' + stageRem + 's');

        if (ui.ready) {
            ui.progress.style.display = 'block';
            updateProgress();
        }
    }

    function buildHeartbeatPayload() {
        let interaction = 'page_active';
        let challengeNonce;
        let trusted = false;

        if (state.challenge) {
            const type = String(state.challenge.type || state.challenge.challengeType || state.challenge.pausedReason || 'scroll_up');
            challengeNonce = state.challenge.nonce || state.challenge.challengeNonce || undefined;
            interaction = type;
            trusted = true;
            simulateInteraction(type);
        } else {
            state.scrollY = clamp(state.scrollY + (Math.random() > 0.5 ? 37 : -29), 200, 9000);
        }

        return {
            taskId: state.task.taskId,
            sessionToken: state.task.sessionToken,
            seq: state.seq,
            currentUrl: state.activeUrl || state.targetUrl,
            challengeNonce: challengeNonce,
            visible: true,
            page: state.stage,
            scrollY: Math.round(state.scrollY),
            interaction: interaction,
            trusted: trusted,
            trustedEventCount: 15,
            dwellInterrupted: false
        };
    }

    function simulateInteraction(type) {
        const t = String(type).toLowerCase();
        try {
            if (t.indexOf('scroll') !== -1) {
                const dir = t.indexOf('up') !== -1 ? -1 : 1;
                state.scrollY = clamp(state.scrollY + dir * 280, 120, 9000);
                try { window.scrollTo({ top: state.scrollY, behavior: 'smooth' }); } catch (e) { window.scrollTo(0, state.scrollY); }
                try {
                    window.dispatchEvent(new Event('scroll', { bubbles: true }));
                    document.dispatchEvent(new Event('scroll', { bubbles: true }));
                } catch (e) { /* ignore */ }
            } else if (t.indexOf('mouse') !== -1 || t.indexOf('hover') !== -1) {
                const ev = new MouseEvent('mousemove', {
                    bubbles: true, cancelable: true,
                    clientX: Math.floor(Math.random() * Math.max(200, window.innerWidth - 40)) + 20,
                    clientY: Math.floor(Math.random() * Math.max(200, window.innerHeight - 40)) + 20
                });
                document.dispatchEvent(ev);
            } else if (t.indexOf('click') !== -1) {
                const ev = new MouseEvent('click', { bubbles: true, cancelable: true, clientX: 40, clientY: 40 });
                (document.body || document.documentElement).dispatchEvent(ev);
            } else if (t.indexOf('key') !== -1) {
                const ev = new KeyboardEvent('keydown', { bubbles: true, cancelable: true, key: 'a' });
                document.dispatchEvent(ev);
                document.dispatchEvent(new KeyboardEvent('keyup', { bubbles: true, cancelable: true, key: 'a' }));
            } else if (t.indexOf('resize') !== -1) {
                window.dispatchEvent(new Event('resize'));
            }
        } catch (e) { /* ignore */ }
    }

    function handleHeartbeat(data) {
        if (!data || typeof data !== 'object') return;

        if (data.targetSecondaryUrl && !state.stage2Url) state.stage2Url = data.targetSecondaryUrl;
        if (data.secondPageMode) state.secondPageMode = data.secondPageMode;

        const stageRem = num(
            data.stageRemainingSeconds !== undefined ? data.stageRemainingSeconds :
                (state.stage === 2 ? data.stage2RemainingSeconds : data.stage1RemainingSeconds)
        );
        if (Number.isFinite(stageRem)) {
            state.stageRemaining = Math.max(0, stageRem);
            if (state.stage === 1 && state.twoPage) {
                state.stageEndTime = Date.now() + state.stageRemaining * 1000;
            }
        }

        const totalRem = num(data.remaining !== undefined ? data.remaining : (data.remainingSeconds !== undefined ? data.remainingSeconds : data.secondsRemaining));
        if (Number.isFinite(totalRem)) {
            state.serverRemaining = Math.max(0, totalRem);
            const clientLeft = Math.ceil(Math.max(0, state.countdownTarget - Date.now()) / 1000);
            if (Math.abs(totalRem - clientLeft) >= 3) {
                state.countdownTarget = Date.now() + totalRem * 1000;
                state.remaining = totalRem;
            }
        }

        const ch = data.activeChallenge || data.challenge ||
            (Array.isArray(data.challenges) ? data.challenges.filter((c) => c && !c.passed && (c.stage === undefined || Number(c.stage) === state.stage))[0] : null);

        if (data.timerPaused && ch && !state.ignoreChallenge) {
            if (!state.challenge || state.challenge.nonce !== ch.nonce) {
                state.challengeSince = Date.now();
                state.challengeTries = 0;
                log('Gặp thử thách [' + (ch.type || ch.challengeType || '?') + '], đang tự giải...');
            }
            state.challenge = ch;
            state.challengeTries++;
        } else if (!data.timerPaused) {
            if (state.challenge) log('Đã vượt thử thách.');
            state.challenge = null;
            state.challengeTries = 0;
        }

        const srvStage = num(data.currentStage);
        if (Number.isFinite(srvStage) && srvStage === 2 && state.stage === 1 && state.twoPage && !state.transitioning) {
            transitionToStage2();
        }
    }

    async function sendHeartbeat(isSeqRetry) {
        if (state.hbInFlight || !state.widgetKey || !state.task) return;
        state.hbInFlight = true;

        try {
            const payload = buildHeartbeatPayload();
            payload.seq = state.seq + 1;

            const res = await request('POST', widgetUrl('/heartbeat'), {
                headers: widgetHeaders(state.activeUrl),
                json: payload,
                timeout: 15000
            });

            const code = res.data && res.data.code;

            if (!res.ok && (code === 'INVALID_HEARTBEAT_SEQ' || res.status === 409)) {
                const details = (res.data && (res.data.details || res.data)) || {};
                let serverSeq = num(details.serverSeq !== undefined ? details.serverSeq : details.lastHeartbeatSeq);
                if (!Number.isFinite(serverSeq) && Number.isFinite(num(details.expectedSeq))) serverSeq = num(details.expectedSeq) - 1;
                if (Number.isFinite(serverSeq) && serverSeq >= 0) state.seq = serverSeq;
                log('Lệch số nhịp tim, đồng bộ lại seq=' + state.seq);
                if (!isSeqRetry) {
                    state.hbInFlight = false;
                    return sendHeartbeat(true);
                }
                return;
            }

            if (!res.ok) {
                state.lastHbError = code || ('HTTP ' + res.status);
                if (code && DEF.fatalCodes.indexOf(code) !== -1) {
                    fail('Phiên bị máy chủ dừng: ' + ((res.data && res.data.message) || code));
                    return;
                }
                if (res.error) log('Nhịp tim lỗi mạng: ' + res.error);
                return;
            }

            state.lastHbOk = Date.now();
            state.lastHbError = '';
            state.seq = payload.seq;
            handleHeartbeat(res.data);
        } catch (e) {
            state.lastHbError = msg(e);
        } finally {
            state.hbInFlight = false;
        }
    }

    // =========================================================================
    // 8. VÒNG CHẠY & CHUYỂN CHẶNG
    // =========================================================================
    async function startRun() {
        if (state.running || state.starting) return;

        mountUI();
        if (!ui.ready) { log('Giao diện chưa sẵn sàng, thử lại sau 1 giây.'); setTimeout(startRun, 1000); return; }

        state.starting = true;
        ui.start.disabled = true;
        state.done = false;
        setDot('busy');
        setStatus('Đang chuẩn bị phiên...', 'busy');

        try {
            let url = (ui.url.value || '').trim();
            if (!url && state.task) {
                const ins = state.task.instructions || {};
                url = ins.directTargetUrl || ins.visitUrl || '';
                if (url) ui.url.value = url;
            }
            if (!url) {
                url = window.prompt('Nhập URL website nhiệm vụ (trang bạn cần ở lại):', '') || '';
                url = url.trim();
                if (url) ui.url.value = url;
            }
            if (!isHttp(url)) {
                fail('URL nhiệm vụ không hợp lệ. Dán link http(s) của website nhiệm vụ vào ô trên.');
                return;
            }

            resetRun();
            state.targetUrl = url;

            if (!state.task) await discoverTask(2500);
            if (!state.task || !state.task.sessionToken) {
                fail('Chưa bắt được phiên nhiệm vụ. Bấm "Tiếp tục" trên trang rồi thử lại, hoặc bấm ↻ Đổi.');
                return;
            }

            await ensureWidgetKey(url);
            await loadWidgetConfig(url);
            await startStage(1, url, 'https://www.google.com/');

            state.running = true;
            state.lastHbOk = Date.now();
            state.lastHbSent = 0;
            startTicker();
            ui.stop.disabled = false;
            setDot('busy');
            setStatus('Đang giữ phiên chặng 1...', 'busy');
            log('Bắt đầu chạy.');
        } catch (e) {
            fail('Không khởi động được: ' + msg(e));
        } finally {
            state.starting = false;
            if (!state.running) ui.start.disabled = false;
        }
    }

    function resetRun() {
        stopTicker();
        clearSubmitWatcher();
        clearDestWatcher();

        state.claiming = false;
        state.transitioning = false;
        state.done = false;
        state.stage = 1;
        state.twoPage = false;
        state.stage2Started = false;
        state.extendCount = 0;
        state.lastExtendFrom = null;
        state.remaining = state.page1;
        state.serverRemaining = null;
        state.stageRemaining = null;
        state.countdownTarget = 0;
        state.stageEndTime = 0;
        state.seq = 0;
        state.hbInFlight = false;
        state.lastHbOk = 0;
        state.lastHbSent = 0;
        state.lastHbError = '';
        state.challenge = null;
        state.challengeSince = 0;
        state.challengeTries = 0;
        state.challengeDropCount = 0;
        state.ignoreChallenge = false;
        state.turnstileToken = '';
        state.linksBeforeSubmit = null;
        state.code = '';
        state.dest = '';

        if (ui.ready) {
            ui.ts.style.display = 'none';
            ui.tsWrap.innerHTML = '';
            ui.code.style.display = 'none';
            ui.dest.style.display = 'none';
            ui.codeText.textContent = '------';
            ui.destLink.textContent = '';
            ui.destLink.removeAttribute('href');
            ui.progress.style.display = 'none';
            ui.fill.style.width = '0%';
            ui.stage.textContent = 'Chờ bắt đầu';
            ui.time.textContent = '--';
        }
    }

    function stopRun(reason) {
        stopTicker();
        clearSubmitWatcher();
        clearDestWatcher();
        state.running = false;
        state.claiming = false;
        state.challenge = null;
        if (ui.ready) {
            ui.start.disabled = false;
            ui.stop.disabled = true;
            setDot('');
        }
        setStatus(reason || 'Đã dừng.', '');
        log('Dừng: ' + (reason || 'theo yêu cầu'));
    }

    function fail(reason) {
        state.running = false;
        state.claiming = false;
        stopTicker();
        if (ui.ready) {
            ui.start.disabled = false;
            ui.stop.disabled = true;
            setDot('err');
        }
        setStatus(reason, 'err');
        log('LỖI: ' + reason);
    }

    function startTicker() {
        stopTicker();
        try {
            const code = 'let id=null;self.onmessage=function(e){if(e.data==="start"){if(id)clearInterval(id);id=setInterval(function(){self.postMessage("tick")},' + DEF.tickMs + ')}else if(e.data==="stop"){if(id)clearInterval(id);id=null}};';
            const blobUrl = URL.createObjectURL(new Blob([code], { type: 'application/javascript' }));
            state.worker = new Worker(blobUrl);
            URL.revokeObjectURL(blobUrl);
            state.worker.onmessage = () => { tick().catch((e) => log('Lỗi vòng chạy: ' + msg(e))); };
            state.worker.postMessage('start');
        } catch (e) {
            state.worker = null;
            state.fallbackTimer = setInterval(() => { tick().catch((e) => log('Lỗi vòng chạy: ' + msg(e))); }, DEF.tickMs);
        }
    }

    function stopTicker() {
        try {
            if (state.worker) {
                state.worker.postMessage('stop');
                state.worker.terminate();
            }
        } catch (e) { /* ignore */ }
        state.worker = null;
        if (state.fallbackTimer) {
            clearInterval(state.fallbackTimer);
            state.fallbackTimer = null;
        }
    }

    async function tick() {
        if (!state.running || state.done) return;

        const left = Math.max(0, Math.ceil((state.countdownTarget - Date.now()) / 1000));
        state.remaining = left;
        if (state.stage2Started && state.stage === 1) state.stage = 2;
        updateProgress();

        if (state.lastHbOk && Date.now() - state.lastHbOk > DEF.stallAbortMs) {
            fail('Mất nhịp tim quá lâu (' + Math.round((Date.now() - state.lastHbOk) / 1000) + 's). Bấm Bắt đầu để chạy lại.');
            return;
        }

        if (!state.transitioning && !state.claiming) {
            if (state.challenge && state.challengeSince && Date.now() - state.challengeSince > 90000) {
                state.challengeDropCount++;
                log('Thử thách kẹt quá lâu, bỏ qua để chạy tiếp (' + state.challengeDropCount + '/3).');
                state.challenge = null;
                state.challengeSince = 0;
                state.challengeTries = 0;
                if (state.challengeDropCount >= 3) {
                    state.ignoreChallenge = true;
                    log('Đã bỏ qua thử thách 3 lần, chuyển sang lấy mã trực tiếp.');
                }
            }

            if (state.twoPage && state.stage === 1 && !state.challenge && state.stageEndTime > 0 && Date.now() >= state.stageEndTime) {
                await transitionToStage2();
                return;
            }

            if (left <= 0 && !state.challenge) {
                if (state.twoPage && state.stage === 1) {
                    await transitionToStage2();
                    return;
                }
                if (typeof state.serverRemaining === 'number' && state.serverRemaining > 2 &&
                    state.extendCount < 5 && state.serverRemaining !== state.lastExtendFrom) {
                    state.extendCount++;
                    state.lastExtendFrom = state.serverRemaining;
                    state.countdownTarget = Date.now() + state.serverRemaining * 1000;
                    log('Máy chủ báo còn ' + state.serverRemaining + 's, chờ thêm (lần ' + state.extendCount + ').');
                    return;
                }
                await claimCode();
                return;
            }
        }

        if (!state.hbInFlight && Date.now() - state.lastHbSent >= DEF.heartbeatMs) {
            state.lastHbSent = Date.now();
            sendHeartbeat();
        }
    }

    async function transitionToStage2() {
        if (state.transitioning || state.stage2Started) return;
        state.transitioning = true;
        state.stage2Started = true;

        try {
            const next = await resolveStage2Url();
            log('Chặng 1 xong, chuyển sang chặng 2: ' + truncate(next, 70));
            setStatus('Đang chuyển sang Trang 2...', 'busy');

            try {
                await startStage(2, next, state.targetUrl);
            } catch (e) {
                log('Không khởi tạo lại được chặng 2 (' + msg(e) + '), tiếp tục bằng nhịp tim dự phòng.');
                state.stage = 2;
                state.activeUrl = next || state.targetUrl;
                state.twoPage = true;
                state.page2 = state.page2 || 30;
                state.remaining = state.page2;
                state.countdownTarget = Date.now() + state.page2 * 1000;
                state.stageEndTime = Date.now() + state.page2 * 1000;
            }

            state.challenge = null;
            state.lastHbOk = Date.now();
            state.lastHbSent = 0;
            updateProgress();
            setStatus('Đang giữ phiên chặng 2...', 'busy');
        } catch (e) {
            fail('Lỗi chuyển chặng 2: ' + msg(e));
        } finally {
            state.transitioning = false;
        }
    }

    // =========================================================================
    // 9. LẤY MÃ
    // =========================================================================
    async function claimCode() {
        if (state.claiming || state.code) return;
        state.claiming = true;
        const deadline = Date.now() + DEF.claimMaxMs;
        let attempt = 0;
        let tsWarned = false;

        setStatus('Hết giờ, đang xin mã xác nhận...', 'busy');

        while (Date.now() < deadline && !state.done) {
            attempt++;
            try {
                if (state.turnstileRequired && !state.turnstileToken) {
                    if (!state.turnstileSiteKey) {
                        if (!tsWarned) {
                            tsWarned = true;
                            log('Không có site key CAPTCHA, thử lấy mã không kèm token.');
                        }
                    } else {
                        const token = await getTurnstileToken();
                        if (!token) {
                            log('Chưa có token CAPTCHA, thử lại...');
                            await sleep(1500);
                            continue;
                        }
                    }
                }

                const res = await request('POST', widgetUrl('/code'), {
                    headers: widgetHeaders(state.activeUrl),
                    json: {
                        taskId: state.task.taskId,
                        sessionToken: state.task.sessionToken,
                        turnstileToken: state.turnstileToken || undefined
                    },
                    timeout: 20000
                });

                if (res.ok && res.data && res.data.code) {
                    onCodeReceived(String(res.data.code).trim());
                    state.claiming = false;
                    return;
                }

                const text = (res.data && (res.data.message || res.data.error)) || '';
                if (/captcha|turnstile/i.test(text)) {
                    state.turnstileRequired = true;
                    state.turnstileToken = '';
                    log('Máy chủ yêu cầu CAPTCHA.');
                    continue;
                }

                if (res.status === 429) {
                    log('Bị giới hạn tần suất, chờ thêm...');
                    await sleep(3000);
                    continue;
                }

                setStatus('Đang đồng bộ thời gian (lần ' + attempt + ')...', 'busy');
                log('Máy chủ: "' + (text || 'chưa đủ thời gian') + '" — gửi thêm nhịp tim.');

                await sendHeartbeat();

                let waitMs = DEF.claimWaitMinMs;
                if (typeof state.serverRemaining === 'number' && state.serverRemaining > 0) {
                    waitMs = clamp(state.serverRemaining * 1000, DEF.claimWaitMinMs, DEF.claimWaitMaxMs);
                }
                await sleep(waitMs);
            } catch (e) {
                log('Lỗi khi xin mã: ' + msg(e));
                await sleep(1500);
            }
        }

        state.claiming = false;
        if (!state.code) {
            fail('Không lấy được mã sau nhiều lần thử. Bấm Bắt đầu để chạy lại.');
        }
    }

    function onCodeReceived(code) {
        state.code = code;
        state.done = true;
        state.running = false;
        stopTicker();
        showCode(code);
        setDot('');
        setStatus('THÀNH CÔNG: đã lấy được mã ' + code, 'ok');
        setBadge('XONG', 'az2-b-green');
        log('ĐÃ LẤY MÃ: ' + code);
        copyText(code);
        notify('Azlink Bypass', 'Đã lấy mã: ' + code);

        if (ui.ready) { ui.start.disabled = false; ui.stop.disabled = true; }

        persistLast();
        if (S.autoSubmit) fillAndSubmit(code);
    }

    // =========================================================================
    // 10. TURNSTILE
    // =========================================================================
    function getTurnstileToken() {
        return new Promise((resolve) => {
            if (state.turnstileToken) { resolve(state.turnstileToken); return; }
            if (!state.turnstileSiteKey || !state.turnstileOrigin) { resolve(''); return; }

            mountUI();
            if (!ui.ready) { resolve(''); return; }

            ui.ts.style.display = 'block';
            ui.tsWrap.innerHTML = '';

            const iframe = document.createElement('iframe');
            iframe.id = 'az2-ts-frame';
            iframe.src = state.turnstileOrigin + '/widget-turnstile.html?sitekey=' + encodeURIComponent(state.turnstileSiteKey);
            iframe.setAttribute('scrolling', 'no');
            iframe.setAttribute('referrerpolicy', 'strict-origin');
            ui.tsWrap.appendChild(iframe);

            let finished = false;
            let pollTimer = null;
            let killTimer = null;

            function finish(token) {
                if (finished) return;
                finished = true;
                clearInterval(pollTimer);
                clearTimeout(killTimer);
                window.removeEventListener('message', onMsg);
                if (token) {
                    state.turnstileToken = token;
                    ui.ts.style.display = 'none';
                    log('Đã nhận token CAPTCHA.');
                }
                resolve(token || '');
            }

            function onMsg(ev) {
                try {
                    if (ev.origin !== state.turnstileOrigin) return;
                    const d = ev.data || {};
                    if (typeof d === 'string' && d.length > 20 && !/\s/.test(d)) { finish(d); return; }
                    if (d && typeof d === 'object' && d.token) { finish(String(d.token)); }
                } catch (e) { /* ignore */ }
            }

            window.addEventListener('message', onMsg);

            // người dùng có thể dán token thủ công
            pollTimer = setInterval(() => {
                const t = (ui.tsToken.value || '').trim();
                if (t.length > 20) finish(t);
            }, 1000);

            killTimer = setTimeout(() => {
                if (finished) return;
                finish('');
                setStatus('Hết thời gian chờ CAPTCHA. Tích ô xác minh rồi bấm Bắt đầu lại.', 'err');
            }, DEF.turnstileTimeoutMs);
        });
    }

    // =========================================================================
    // 11. TỰ ĐIỀN MÃ & BẤM XÁC NHẬN
    // =========================================================================
    function findCodeInput() {
        const sels = [
            '#confirm-code',
            'input#code',
            'input[name="code"]',
            'input[name*="code" i]',
            'input[id*="code" i]',
            'input[inputmode="numeric"]',
            'input[maxlength="6"]',
            'input[placeholder*="mã" i]',
            'input[placeholder*="code" i]',
            'input[type="tel"]'
        ];
        let fallback = null;
        for (let i = 0; i < sels.length; i++) {
            let el = null;
            try { el = document.querySelector(sels[i]); } catch (e) { el = null; }
            if (!el || (panel && panel.contains(el))) continue;
            if (el.offsetParent !== null) return el;
            if (!fallback) fallback = el;
        }
        return fallback;
    }

    function findConfirmButton() {
        const words = ['xác nhận mã', 'xác nhận', 'xác minh', 'gửi mã', 'mở khóa', 'hoàn tất', 'tiếp tục'];
        const nodes = Array.prototype.slice.call(document.querySelectorAll('button, input[type="submit"], [role="button"]'));
        for (let w = 0; w < words.length; w++) {
            for (let i = 0; i < nodes.length; i++) {
                const b = nodes[i];
                if (panel && panel.contains(b)) continue;
                const text = ((b.textContent || b.value || '') + '').trim().toLowerCase();
                if (!text) continue;
                if (text.indexOf(words[w]) === -1) continue;
                if (b.offsetParent === null) continue;
                return b;
            }
        }
        return null;
    }

    function setInputValue(input, value) {
        try {
            const proto = Object.getPrototypeOf(input);
            const desc = Object.getOwnPropertyDescriptor(proto, 'value') || Object.getOwnPropertyDescriptor(window.HTMLInputElement.prototype, 'value');
            if (desc && desc.set) desc.set.call(input, value);
            else input.value = value;
        } catch (e) { input.value = value; }

        try {
            const tracker = input._valueTracker;
            if (tracker && typeof tracker.setValue === 'function') tracker.setValue('');
        } catch (e) { /* ignore */ }

        ['input', 'change', 'keyup', 'blur'].forEach((type) => {
            try { input.dispatchEvent(new Event(type, { bubbles: true })); } catch (e) { /* ignore */ }
        });
    }

    function fillAndSubmit(code) {
        clearSubmitWatcher();
        const started = Date.now();
        let warnedNoInput = false;

        state.submitTimer = setInterval(() => {
            const input = findCodeInput();
            if (input && input.value !== code) {
                setInputValue(input, code);
                log('Đã điền mã vào ô xác nhận.');
            }
            if (!input && !warnedNoInput && Date.now() - started > 6000) {
                warnedNoInput = true;
                log('Không thấy ô nhập mã trên trang — bạn tự nhập mã đang hiện trong bảng giúp mình.');
            }

            const btn = findConfirmButton();
            if (btn && !btn.disabled) {
                clearSubmitWatcher();
                log('Bấm nút xác nhận...');
                snapshotLinks();
                try { btn.click(); } catch (e) { /* ignore */ }
                setTimeout(() => {
                    if (findCodeInput() && findCodeInput().value === code) {
                        const inp = findCodeInput();
                        try {
                            inp.dispatchEvent(new KeyboardEvent('keydown', { bubbles: true, cancelable: true, key: 'Enter', code: 'Enter', keyCode: 13 }));
                            inp.dispatchEvent(new KeyboardEvent('keyup', { bubbles: true, cancelable: true, key: 'Enter', code: 'Enter', keyCode: 13 }));
                        } catch (e) { /* ignore */ }
                    }
                }, 800);
                watchDest(45000);
                return;
            }

            if (Date.now() - started > DEF.submitWatchMs) {
                clearSubmitWatcher();
                log('Không tìm thấy nút xác nhận khả dụng. Bạn hãy tự bấm xác nhận.');
            }
        }, 600);

        // điền ngay lần đầu
        const input = findCodeInput();
        if (input) setInputValue(input, code);
    }

    function clearSubmitWatcher() {
        if (state.submitTimer) {
            clearInterval(state.submitTimer);
            state.submitTimer = null;
        }
    }

    // =========================================================================
    // 12. LINK ĐÍCH
    // =========================================================================
    function snapshotLinks() {
        const set = new Set();
        try {
            const as = document.querySelectorAll('a[href]');
            for (let i = 0; i < as.length; i++) {
                const h = as[i].href;
                if (h) set.add(h);
            }
        } catch (e) { /* ignore */ }
        state.linksBeforeSubmit = set;
    }

    function pickDestFromDom() {
        const anchors = [];
        try {
            const as = document.querySelectorAll('a[href]');
            for (let i = 0; i < as.length; i++) anchors.push(as[i].href);
        } catch (e) { /* ignore */ }

        for (let i = 0; i < anchors.length; i++) {
            if (matchesDestPattern(anchors[i])) return anchors[i];
        }

        const before = state.linksBeforeSubmit;
        for (let i = 0; i < anchors.length; i++) {
            const h = anchors[i];
            if (!isHttp(h)) continue;
            if (isBlockedHost(h)) continue;
            if (before && before.has(h)) continue;
            return h;
        }
        return '';
    }

    function onDestFound(url, source) {
        if (!url || !isHttp(url)) return;
        if (isBlockedHost(url) && !matchesDestPattern(url)) return;
        if (state.dest) {
            if (state.dest === url) return;
            if (matchesDestPattern(state.dest) || !matchesDestPattern(url)) return;
        }

        state.dest = url;
        showDest(url);
        if (state.code) {
            state.done = true;
            setStatus('HOÀN TẤT: đã mở khoá link đích.', 'ok');
            setBadge('XONG', 'az2-b-green');
        } else {
            setStatus('Đã thấy link đích, vẫn đang chờ mã xác nhận...', 'busy');
        }
        log('LINK ĐÍCH (' + source + '): ' + url);
        copyText(url);
        notify('Azlink Bypass', 'Đã lấy được link đích.');
        persistLast();

        if (S.autoOpenDest) {
            setTimeout(() => { try { window.open(url, '_blank', 'noopener'); } catch (e) { /* ignore */ } }, 400);
        }
    }

    function watchDest(durationMs) {
        clearDestWatcher();
        const started = Date.now();
        state.destTimer = setInterval(() => {
            if (state.dest) { clearDestWatcher(); return; }
            const fromDom = pickDestFromDom();
            if (fromDom) { onDestFound(fromDom, 'dom'); clearDestWatcher(); return; }
            if (Date.now() - started > durationMs) clearDestWatcher();
        }, 800);
    }

    function clearDestWatcher() {
        if (state.destTimer) {
            clearInterval(state.destTimer);
            state.destTimer = null;
        }
    }

    // =========================================================================
    // 13. LƯU / KHÔI PHỤC PHIÊN
    // =========================================================================
    function persistLast() {
        try {
            if (!state.alias) return;
            sessionStorage.setItem(SS_LAST + state.alias, JSON.stringify({
                code: state.code,
                dest: state.dest,
                at: Date.now()
            }));
        } catch (e) { /* ignore */ }
    }

    function restoreLast() {
        try {
            if (!state.alias) return;
            const raw = sessionStorage.getItem(SS_LAST + state.alias);
            if (!raw) return;
            const d = JSON.parse(raw) || {};
            if (!d.at || Date.now() - d.at > 15 * 60 * 1000) return;
            if (d.code) { showCode(d.code); log('Khôi phục mã của lần chạy trước: ' + d.code); }
            if (d.dest) { showDest(d.dest); log('Khôi phục link đích của lần chạy trước.'); }
        } catch (e) { /* ignore */ }
    }

    // =========================================================================
    // 14. ĐỔI NHIỆM VỤ / CHUYỂN TRANG SPA
    // =========================================================================
    function changeTask() {
        const labels = ['Đổi nhiệm vụ', 'Đổi link', 'Nhiệm vụ khác', 'Làm lại', 'Thử lại'];
        stopRun('Đang đổi nhiệm vụ...');
        state.task = null;
        state.code = '';
        state.dest = '';
        if (ui.ready) {
            ui.code.style.display = 'none';
            ui.dest.style.display = 'none';
            ui.codeText.textContent = '------';
            ui.url.value = '';
        }

        if (clickPageButton(labels)) {
            log('Đã yêu cầu đổi nhiệm vụ trên trang.');
            setTimeout(() => discoverTask(6000), 800);
        } else {
            log('Không thấy nút đổi nhiệm vụ trên trang, thử tải lại...');
            try { location.reload(); } catch (e) { /* ignore */ }
        }
    }

    function watchSpaNavigation() {
        const onNav = () => {
            const a = readAlias();
            if (a !== state.alias) {
                log('Chuyển shortlink: ' + (state.alias || '—') + ' → ' + (a || '—'));
                state.alias = a;
                state.task = null;
                state.code = '';
                state.dest = '';
                stopRun('Đã chuyển sang link khác, dừng phiên cũ.');
                if (ui.ready) {
                    ui.alias.textContent = a || '—';
                    ui.code.style.display = 'none';
                    ui.dest.style.display = 'none';
                    ui.url.value = '';
                    setBadge('đang quét', 'az2-b-gray');
                }
                setTimeout(() => { discoverTask(8000); restoreLast(); }, 600);
            }
        };

        try {
            const push = history.pushState;
            const rep = history.replaceState;
            history.pushState = function () { const r = push.apply(this, arguments); onNav(); return r; };
            history.replaceState = function () { const r = rep.apply(this, arguments); onNav(); return r; };
            window.addEventListener('popstate', onNav);
        } catch (e) { /* ignore */ }
    }

    // =========================================================================
    // 15. CHẨN ĐOÁN
    // =========================================================================
    function runDiagnostics() {
        mountUI();
        log('=== CHẨN ĐOÁN ===');
        log('Alias: ' + (state.alias || '(không có)'));
        log('Trang: ' + location.origin);
        log('GM_xmlhttpRequest: ' + (typeof GM_xmlhttpRequest === 'function' ? 'CÓ' : 'KHÔNG'));
        log('GM_setClipboard: ' + (typeof GM_setClipboard === 'function' ? 'CÓ' : 'KHÔNG'));
        log('Worker: ' + (state.worker ? 'CÓ' : 'tắt/dự phòng'));
        log('Task: ' + (state.task ? (state.task.taskId + ' / ' + truncate(state.task.sessionToken, 10) + '…') : 'chưa bắt được'));
        log('Widget key: ' + (state.widgetKey || '(chưa có)'));
        log('API host: ' + state.apiHost);
        log('Trạng thái: chạy=' + state.running + ', chặng=' + state.stage + ', 2 trang=' + state.twoPage);
        log('Nhịp tim: seq=' + state.seq + ', lỗi gần nhất=' + (state.lastHbError || 'không'));

        const input = findCodeInput();
        const btn = findConfirmButton();
        log('Ô nhập mã: ' + (input ? 'tìm thấy' : 'KHÔNG thấy'));
        log('Nút xác nhận: ' + (btn ? '"' + truncate((btn.textContent || btn.value || '').trim(), 24) + '"' : 'KHÔNG thấy'));

        if (!state.task) {
            const t = scanReactFiber() || scanGlobals() || scanHtml();
            log('Quét lại task: ' + (t ? 'thấy' : 'không thấy'));
        }
        log('=== HẾT ===');
        setStatus('Đã chạy chẩn đoán, xem log bên dưới.', '');
    }

    // =========================================================================
    // 16. KHỞI ĐỘNG
    // =========================================================================
    function boot() {
        initUI();

        try {
            Object.defineProperty(document, 'hidden', { get: () => false, configurable: true });
            Object.defineProperty(document, 'visibilityState', { get: () => 'visible', configurable: true });
            document.addEventListener('visibilitychange', (e) => e.stopImmediatePropagation(), true);
        } catch (e) { /* ignore */ }

        installTaps();
        watchSpaNavigation();
        restoreLast();

        if (document.body) mountUI();
        else document.addEventListener('DOMContentLoaded', mountUI, { once: true });

        // quét nhiệm vụ định kỳ cho tới khi bắt được
        let tries = 0;
        state.bootTimer = setInterval(() => {
            tries++;
            if (!state.task) {
                const t = scanReactFiber() || scanGlobals();
                if (t) onTaskFound(t, 'auto-scan');
                else if (S.autoAdvance && tries % 3 === 0) clickPageButton(['Tiếp tục', 'Bắt đầu', 'Lấy link']);
            }
            if (state.task || tries > 120) {
                clearInterval(state.bootTimer);
                state.bootTimer = null;
            }
        }, 1000);

        log('Khởi tạo v' + VERSION + ' — alias: ' + (state.alias || 'chưa có'));
        setStatus('Đang nhận diện phiên nhiệm vụ...', '');
    }

    boot();
})();
