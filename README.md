<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<title>TIKI TANKS TCG — CORE ARCHIVES v3.2.1 | Kaldora Overworld & Final Exam</title>
<style>
  :root {
    --bg: #111114;
    --panel: #18181f;
    --panel2: #22222d;
    --purple: #51228A;
    --purple-hi: #7c3aed;
    --silver: #C4C7D0;
    --silver-dim: #858a9e;
    --gold: #eab308;
    --crimson: #ef4444;
    --cyan: #06b6d4;
    --emerald: #10b981;
    --border: rgba(196, 199, 208, 0.16);
    --fac-zero: #a855f7;
    --fac-elite: #06b6d4;
    --fac-anvil: #f97316;
    --fac-outlaws: #ef4444;
    --fac-eclipse: #14b8a6;
    --fac-vance: #ef4444;
    --fac-universal: #eab308;
    --font: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
    --mono: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
    --safe-top: env(safe-area-inset-top, 0px);
    --safe-bot: env(safe-area-inset-bottom, 0px);
  }
  * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
  html, body {
    background: var(--bg); color: var(--silver); font-family: var(--font);
    height: 100dvh; width: 100vw; overflow: hidden; user-select: none; touch-action: manipulation;
  }
  ::-webkit-scrollbar { width: 5px; height: 5px; }
  ::-webkit-scrollbar-track { background: #0c0c10; }
  ::-webkit-scrollbar-thumb { background: var(--purple); border-radius: 3px; }

  @keyframes pulseGold { 0%,100%{box-shadow:0 0 8px rgba(234,179,8,0.45)} 50%{box-shadow:0 0 22px rgba(234,179,8,0.9),0 0 30px rgba(124,58,237,0.75)} }
  @keyframes pulseTarget { 0%,100%{box-shadow:0 0 0 2px var(--cyan),0 0 12px var(--cyan)} 50%{box-shadow:0 0 0 3px #fff,0 0 22px var(--cyan)} }
  @keyframes shimmer { 0%{background-position:-200% 0} 100%{background-position:200% 0} }
  @keyframes dmgFloat { 0%{transform:translate(-50%,0) scale(0.9);opacity:1} 100%{transform:translate(-50%,-42px) scale(1.15);opacity:0} }
  @keyframes nodePulse { 0%,100%{opacity:0.45;transform:scale(1)} 50%{opacity:0.95;transform:scale(1.16)} }

  .app { display: flex; flex-direction: column; height: 100dvh; width: 100vw; padding-top: var(--safe-top); padding-bottom: var(--safe-bot); }

  /* HEADER */
  .topbar {
    display: flex; align-items: center; justify-content: space-between; gap: 8px;
    padding: 6px 10px; background: linear-gradient(90deg, #0b0b10, #20103a, #0b0b10);
    border-bottom: 1.5px solid rgba(124,58,237,0.55); flex-shrink: 0; z-index: 60;
  }
  .brand { display: flex; align-items: center; gap: 8px; flex-shrink: 0; cursor: pointer; }
  .crown-badge {
    width: 34px; height: 34px; border-radius: 9px; display: grid; place-items: center;
    background: linear-gradient(135deg, var(--gold), var(--purple-hi), var(--purple));
    box-shadow: 0 0 14px rgba(234,179,8,0.45); border: 1px solid rgba(255,255,255,0.28);
  }
  .brand-title { font-size: 12.5px; font-weight: 900; color: #fff; letter-spacing: 0.7px; line-height: 1.1; }
  .brand-sub { font-size: 8.5px; color: var(--gold); font-weight: 800; letter-spacing: 0.7px; }

  .nav { display: flex; gap: 4px; overflow-x: auto; scrollbar-width: none; }
  .nav::-webkit-scrollbar { display: none; }
  .nav-btn {
    min-height: 34px; padding: 5px 9px; border-radius: 8px; border: 1px solid var(--border);
    background: rgba(255,255,255,0.04); color: var(--silver); font-size: 10px; font-weight: 800;
    cursor: pointer; white-space: nowrap; transition: 0.14s;
  }
  .nav-btn:hover { border-color: var(--cyan); color: #fff; }
  .nav-btn.active { background: linear-gradient(135deg, var(--purple-hi), var(--purple)); border-color: var(--gold); color: #fff; }

  .hud-right { display: flex; align-items: center; gap: 5px; flex-shrink: 0; }
  .pill {
    display: inline-flex; align-items: center; gap: 4px; padding: 3px 8px; border-radius: 999px;
    font-size: 9.5px; font-weight: 800; border: 1px solid var(--border); background: rgba(255,255,255,0.05); color: #fff; white-space: nowrap;
  }
  .pill.gold { background: rgba(234,179,8,0.14); border-color: rgba(234,179,8,0.55); color: var(--gold); font-family: var(--mono); }
  .pill.story { border-color: rgba(124,58,237,0.7); color: #d8b4fe; background: rgba(81,34,138,0.28); }
  .pill.story.inter { border-color: var(--crimson); color: #fca5a5; background: rgba(239,68,68,0.22); animation: pulseGold 1.6s infinite; }
  .pill.story.free { border-color: var(--emerald); color: #6ee7b7; background: rgba(16,185,129,0.16); }
  .pill.art { border-color: rgba(234,179,8,0.6); color: var(--gold); cursor: pointer; }
  .pill.art.live { border-color: rgba(16,185,129,0.65); color: var(--emerald); background: rgba(16,185,129,0.14); }
  .icon-btn {
    width: 32px; height: 32px; border-radius: 999px; border: 1px solid var(--border);
    background: rgba(255,255,255,0.06); color: #fff; display: grid; place-items: center; cursor: pointer; font-size: 14px;
  }
  .icon-btn:hover { border-color: var(--gold); }

  .main { flex: 1; position: relative; overflow: hidden; }
  .view { display: none; height: 100%; width: 100%; overflow-y: auto; padding: 12px; }
  .view.active { display: block; }
  .view.bleed { padding: 0; overflow: hidden; }

  /* COMMON */
  .wrap { max-width: 1180px; margin: 0 auto; display: flex; flex-direction: column; gap: 12px; }
  .panel { background: var(--panel); border: 1px solid var(--border); border-radius: 12px; padding: 12px; }
  .panel-title { font-size: 12px; font-weight: 900; color: #fff; letter-spacing: 0.6px; text-transform: uppercase; margin-bottom: 10px; display: flex; justify-content: space-between; align-items: center; gap: 8px; flex-wrap: wrap; }
  .btn {
    display: inline-flex; align-items: center; justify-content: center; gap: 5px;
    min-height: 36px; padding: 6px 12px; border-radius: 9px; border: 1px solid var(--border);
    background: var(--panel2); color: #fff; font-weight: 800; font-size: 11px; cursor: pointer; transition: 0.14s;
  }
  .btn:hover:not(:disabled) { border-color: var(--cyan); }
  .btn:active:not(:disabled) { transform: scale(0.97); }
  .btn:disabled { opacity: 0.35; cursor: not-allowed; }
  .btn-purple { background: linear-gradient(135deg, var(--purple-hi), var(--purple)); border-color: #c084fc; }
  .btn-gold { background: linear-gradient(135deg, #eab308, #b45309); border-color: #fde047; color: #111; }
  .btn-cyan { background: linear-gradient(135deg, #06b6d4, #0e7490); border-color: #67e8f9; }
  .btn-crimson { background: linear-gradient(135deg, #ef4444, #991b1b); border-color: #fca5a5; }
  .btn-emerald { background: linear-gradient(135deg, #10b981, #047857); border-color: #6ee7b7; color: #052e16; }
  .btn-sm { min-height: 28px; padding: 4px 8px; font-size: 10px; }

  .chips { display: flex; gap: 6px; flex-wrap: wrap; margin-bottom: 10px; }
  .chip {
    padding: 5px 10px; border-radius: 999px; border: 1px solid var(--border); background: rgba(255,255,255,0.04);
    color: var(--silver); font-size: 10.5px; font-weight: 800; cursor: pointer; transition: 0.14s;
  }
  .chip:hover { border-color: var(--cyan); color: #fff; }
  .chip.active { background: linear-gradient(135deg, var(--purple-hi), var(--purple)); border-color: var(--gold); color: #fff; }

  /* INTERACTIVE KALDORA OVERWORLD CITY MAP */
  .map-stage {
    position: relative; width: 100%; border-radius: 14px; overflow: hidden;
    border: 1.5px solid rgba(124,58,237,0.55); background: radial-gradient(circle at 50% 42%, #1d1233, #0b0b12 78%);
    box-shadow: 0 12px 40px rgba(0,0,0,0.75);
  }
  .map-svg { width: 100%; height: auto; display: block; min-height: 360px; max-height: 540px; }
  .map-node { cursor: pointer; transition: transform 0.15s; transform-box: fill-box; transform-origin: center; }
  .map-node:hover { transform: scale(1.08); }
  .map-ring { animation: nodePulse 2.4s ease-in-out infinite; transform-box: fill-box; transform-origin: center; }

  .loc-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(230px, 1fr)); gap: 9px; }
  .loc-card {
    background: var(--panel2); border: 1.5px solid var(--border); border-radius: 11px; padding: 10px;
    display: flex; flex-direction: column; gap: 5px; cursor: pointer; transition: 0.14s;
  }
  .loc-card:hover { border-color: var(--cyan); transform: translateY(-2px); }
  .loc-card.cleared { border-color: rgba(16,185,129,0.55); }
  .loc-card.boss { border-color: rgba(239,68,68,0.65); background: linear-gradient(145deg, rgba(239,68,68,0.14), #1c1824); }

  /* OPERATOR & DISTRICT CARDS */
  .op-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(255px, 1fr)); gap: 10px; }
  .op-card { background: var(--panel2); border: 1.5px solid var(--border); border-radius: 12px; padding: 11px; display: flex; flex-direction: column; gap: 8px; }
  .op-card.vance { border-color: var(--crimson); background: linear-gradient(160deg, rgba(239,68,68,0.16), #181820 55%, rgba(81,34,138,0.24)); }
  .op-tiers { display: grid; grid-template-columns: repeat(3, 1fr); gap: 5px; }

  .badge-strip { display: flex; gap: 6px; flex-wrap: wrap; }
  .story-badge {
    padding: 4px 9px; border-radius: 8px; border: 1px solid var(--border); background: rgba(255,255,255,0.03);
    font-size: 10px; font-weight: 900; color: var(--silver-dim); display: inline-flex; align-items: center; gap: 4px;
  }
  .story-badge.won { border-color: var(--emerald); color: #6ee7b7; background: rgba(16,185,129,0.12); }

  /* 5:7 TCG CARD FRAME */
  .card {
    position: relative; width: var(--cw, 92px); aspect-ratio: 5 / 7; border-radius: 8px;
    border: 2px solid var(--c-accent, var(--gold)); background: #101018; overflow: hidden;
    cursor: pointer; flex-shrink: 0; box-shadow: 0 4px 14px rgba(0,0,0,0.75); transition: transform 0.14s, box-shadow 0.14s;
  }
  .card:hover { transform: translateY(-3px) scale(1.03); z-index: 10; }
  .card.def-pos { transform: rotate(90deg) scale(0.82); }
  .card.sz-board { --cw: 68px; border-radius: 6px; }
  .card.sz-back { --cw: 48px; border-radius: 5px; }
  .card.sz-lg { --cw: 196px; border-radius: 10px; border-width: 2.5px; }
  .card.sz-binder { --cw: 126px; border-radius: 9px; }
  .card.unowned { filter: grayscale(1) brightness(0.38); border-color: rgba(196,199,208,0.22); }
  .card.foil::after {
    content: ""; position: absolute; inset: 0; pointer-events: none; z-index: 6;
    background: linear-gradient(115deg, transparent 20%, rgba(255,255,255,0.24) 45%, rgba(234,179,8,0.26) 52%, transparent 78%);
    background-size: 250% 100%; animation: shimmer 3.2s linear infinite;
  }
  .card img.card-img { width: 100%; height: 100%; object-fit: cover; display: block; }
  .card-art {
    width: 100%; height: 100%; display: flex; flex-direction: column;
    background: radial-gradient(circle at 50% 35%, color-mix(in srgb, var(--c-accent, #7c3aed) 30%, #151522), #0a0a11 86%);
  }
  .ca-top {
    padding: 2px 4px; background: rgba(0,0,0,0.88); border-bottom: 1px solid var(--c-accent, var(--purple-hi));
    display: flex; justify-content: space-between; align-items: center; font-size: 6.5px; font-weight: 900; color: var(--c-accent, var(--cyan));
  }
  .ca-en { background: var(--purple); color: #fff; padding: 0 3.5px; border-radius: 3px; font-family: var(--mono); }
  .ca-mid { flex: 1; display: flex; flex-direction: column; align-items: center; justify-content: center; padding: 3px; text-align: center; gap: 2px; }
  .ca-svg { width: 38px; height: 38px; }
  .card.sz-lg .ca-svg { width: 76px; height: 76px; }
  .ca-op { font-size: 6px; font-weight: 800; color: var(--gold); letter-spacing: 0.4px; text-transform: uppercase; }
  .card.sz-lg .ca-op { font-size: 9px; }
  .ca-bot { padding: 3px 4px; background: rgba(8,8,14,0.95); border-top: 1px solid rgba(255,255,255,0.14); }
  .ca-name { font-size: 7.5px; font-weight: 900; color: #fff; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  .card.sz-lg .ca-name { font-size: 12px; }
  .ca-stats { display: flex; justify-content: space-between; font-family: var(--mono); font-size: 7.5px; font-weight: 900; margin-top: 1px; }
  .card.sz-lg .ca-stats { font-size: 12px; }
  .ca-sub { font-size: 6px; color: var(--silver-dim); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  .card-back {
    width: 100%; height: 100%; background: radial-gradient(circle at 50% 45%, #51228A, #180c2c 70%, #09090e);
    display: flex; flex-direction: column; align-items: center; justify-content: center;
  }
  .card-badges { position: absolute; top: 2px; left: 2px; right: 2px; display: flex; flex-wrap: wrap; gap: 2px; pointer-events: none; z-index: 7; }
  .c-badge { font-size: 6px; font-weight: 900; padding: 1px 3px; border-radius: 3px; background: rgba(0,0,0,0.9); border: 1px solid var(--cyan); color: var(--cyan); }
  .c-badge.lock { border-color: var(--crimson); color: #fca5a5; }
  .c-badge.neg { border-color: var(--gold); color: var(--gold); }
  .c-badge.norec { border-color: var(--crimson); color: #fff; background: #991b1b; }
  .stat-pill {
    position: absolute; bottom: 2px; left: 2px; right: 2px; z-index: 7; pointer-events: none;
    background: rgba(8,8,14,0.92); border: 1px solid var(--emerald); border-radius: 4px;
    font-family: var(--mono); font-size: 7.5px; font-weight: 900; color: var(--emerald); text-align: center;
  }

  /* DUEL ARENA */
  .duel-layout { display: grid; grid-template-columns: 1fr 290px; height: 100%; width: 100%; overflow: hidden; }
  .duel-layout.log-off { grid-template-columns: 1fr 0px; }
  .arena-col { display: flex; flex-direction: column; height: 100%; overflow: hidden; background: radial-gradient(circle at 50% 48%, #1e1132, #0c0c12 78%); position: relative; }
  .hud-bar { display: flex; align-items: center; justify-content: space-between; gap: 6px; padding: 5px 10px; background: rgba(12,12,18,0.95); border-bottom: 1px solid var(--border); flex-shrink: 0; flex-wrap: wrap; }
  .vit-box { min-width: 100px; }
  .vit-val { font-family: var(--mono); font-size: 13.5px; font-weight: 900; color: var(--emerald); line-height: 1.1; }
  .vit-val.low { color: var(--crimson); }
  .vit-bar { height: 5px; background: rgba(255,255,255,0.12); border-radius: 99px; overflow: hidden; margin-top: 2px; }
  .vit-fill { height: 100%; background: linear-gradient(90deg, var(--emerald), var(--cyan)); transition: width 0.25s; }
  .vit-fill.low { background: linear-gradient(90deg, var(--crimson), #f97316); }

  .board { flex: 1; display: flex; flex-direction: column; justify-content: space-evenly; padding: 4px 8px; gap: 3px; overflow: hidden; }
  .row-grid { display: grid; grid-template-columns: 64px 1fr 64px; gap: 5px; align-items: center; }
  .slots-4 { display: grid; grid-template-columns: repeat(4, 1fr); gap: 5px; justify-items: center; }
  .slot { width: 70px; aspect-ratio: 5 / 7; border-radius: 7px; border: 1px dashed rgba(196,199,208,0.22); background: rgba(255,255,255,0.02); display: flex; align-items: center; justify-content: center; position: relative; }
  .slot.back { width: 50px; border-color: rgba(6,182,212,0.28); }
  .slot.targetable { border: 2px solid var(--cyan); background: rgba(6,182,212,0.16); animation: pulseTarget 1s infinite; cursor: pointer; }
  .slot.zone-locked { border: 2px solid var(--crimson); background: repeating-linear-gradient(45deg, rgba(239,68,68,0.22), rgba(239,68,68,0.22) 6px, rgba(17,17,20,0.85) 6px, rgba(17,17,20,0.85) 12px); }
  .lock-overlay { display: flex; flex-direction: column; align-items: center; justify-content: center; text-align: center; color: #fca5a5; font-size: 7.5px; font-weight: 900; padding: 2px; }
  .slot-tag { font-size: 8px; font-weight: 800; color: rgba(196,199,208,0.3); pointer-events: none; }
  .side-box { height: 54px; width: 62px; border-radius: 7px; border: 1px solid var(--border); background: rgba(14,14,22,0.92); display: flex; flex-direction: column; align-items: center; justify-content: center; font-size: 7px; font-weight: 800; text-align: center; cursor: pointer; padding: 2px; }
  .side-box.boss { border: 1px dashed rgba(239,68,68,0.55); color: rgba(248,113,113,0.88); cursor: default; }
  .side-box.banish { border-color: rgba(168,85,247,0.6); color: #d8b4fe; }
  .side-box .num { font-family: var(--mono); font-size: 11.5px; color: #fff; }
  .center-strip { display: flex; align-items: center; justify-content: space-between; gap: 6px; padding: 4px 8px; flex-wrap: wrap; background: linear-gradient(90deg, rgba(81,34,138,0.34), rgba(6,182,212,0.12), rgba(81,34,138,0.34)); border: 1px solid rgba(124,58,237,0.5); border-radius: 8px; }
  .field-zone { display: flex; align-items: center; gap: 6px; padding: 4px 9px; border-radius: 8px; border: 1.5px dashed rgba(124,58,237,0.75); background: rgba(14,14,22,0.9); cursor: pointer; min-height: 32px; }
  .field-zone.active { border-style: solid; border-color: var(--gold); background: rgba(81,34,138,0.45); }
  .hand-dock { background: rgba(10,10,16,0.96); border-top: 1px solid rgba(124,58,237,0.45); padding: 5px 8px 6px; flex-shrink: 0; }
  .hand-tray { display: flex; gap: 7px; overflow-x: auto; padding: 4px 2px; min-height: 126px; align-items: center; }

  .resp-bar {
    display: none; align-items: center; justify-content: space-between; gap: 8px; flex-wrap: wrap;
    padding: 6px 10px; background: linear-gradient(90deg, rgba(239,68,68,0.22), rgba(81,34,138,0.45));
    border-top: 1.5px solid var(--gold); border-bottom: 1.5px solid var(--gold); flex-shrink: 0;
  }
  .resp-bar.open { display: flex; }
  .timer-track { width: 100%; height: 5px; background: rgba(255,255,255,0.12); border-radius: 99px; overflow: hidden; margin-top: 4px; }
  .timer-fill { height: 100%; background: linear-gradient(90deg, var(--cyan), var(--gold)); transition: width 0.1s linear; }

  .log-col { background: var(--panel); border-left: 1px solid var(--border); display: flex; flex-direction: column; height: 100%; overflow: hidden; }
  .log-feed { flex: 1; overflow-y: auto; padding: 8px; display: flex; flex-direction: column; gap: 4px; font-size: 10.5px; line-height: 1.36; }
  .log-item { padding: 5px 7px; border-radius: 6px; background: rgba(255,255,255,0.03); border-left: 3px solid var(--purple-hi); }
  .log-item.dmg { border-left-color: var(--crimson); color: #fecaca; }
  .log-item.sys { border-left-color: var(--cyan); color: #cffafe; }
  .log-item.eff { border-left-color: var(--gold); color: #fef3c7; }

  .target-banner { display: none; position: absolute; top: 48px; left: 50%; transform: translateX(-50%); z-index: 40; background: rgba(6,182,212,0.24); border: 2px solid var(--cyan); backdrop-filter: blur(6px); padding: 6px 14px; border-radius: 999px; align-items: center; gap: 10px; font-size: 11px; font-weight: 900; color: #fff; }
  .target-banner.open { display: flex; }
  .dmg-pop {
    position: absolute; left: 50%; top: 45%; z-index: 90; pointer-events: none;
    font-family: var(--mono); font-size: 22px; font-weight: 900; color: #f87171;
    text-shadow: 0 2px 12px #000; animation: dmgFloat 0.9s ease-out forwards;
  }

  /* BINDER & PACKS */
  .binder-page { display: grid; grid-template-columns: repeat(auto-fill, minmax(146px, 1fr)); gap: 10px; padding: 10px; background: #13131b; border: 1px solid var(--border); border-radius: 12px; }
  @media (max-width: 560px) { .binder-page { grid-template-columns: repeat(2, 1fr); gap: 8px; } .card.sz-binder { --cw: 106px; } }
  .binder-cell { background: rgba(255,255,255,0.025); border: 1px solid var(--border); border-radius: 10px; padding: 8px; display: flex; flex-direction: column; align-items: center; gap: 5px; cursor: pointer; }
  .binder-cell:hover { border-color: var(--gold); }

  .pack-overlay {
    display: none; position: fixed; inset: 0; background: radial-gradient(circle at 50% 40%, #2a114d, #0b0914 70%);
    z-index: 220; flex-direction: column; align-items: center; justify-content: center; padding: 16px; overflow-y: auto;
  }
  .pack-overlay.open { display: flex; }
  .foil-pack {
    width: 220px; height: 325px; border-radius: 12px; border: 2px solid var(--gold);
    background: linear-gradient(145deg, #2b1055, #51228A 40%, #160c28 75%, #3b1769);
    box-shadow: 0 20px 56px rgba(0,0,0,0.85), 0 0 32px rgba(124,58,237,0.65);
    display: flex; flex-direction: column; align-items: center; justify-content: space-between; overflow: hidden; cursor: pointer;
  }
  .crimp { width: 100%; height: 18px; background: repeating-linear-gradient(90deg, #b88a28 0px, #eab308 4px, #6e4e10 4px, #6e4e10 7px); }
  .pack-grid { display: flex; flex-wrap: wrap; gap: 10px; justify-content: center; max-width: 820px; margin: 12px 0; }
  .flip-slot { width: 112px; aspect-ratio: 5 / 7; perspective: 900px; cursor: pointer; }
  .flip-inner { position: relative; width: 100%; height: 100%; transform-style: preserve-3d; transition: transform 0.5s; }
  .flip-slot.flipped .flip-inner { transform: rotateY(180deg); }
  .flip-face { position: absolute; inset: 0; backface-visibility: hidden; border-radius: 8px; overflow: hidden; }
  .flip-front { transform: rotateY(180deg); }
  .flip-front .card { width: 100%; height: 100%; }

  /* MODALS */
  .modal-bg { display: none; position: fixed; inset: 0; background: rgba(6,6,12,0.84); backdrop-filter: blur(4px); z-index: 200; align-items: center; justify-content: center; padding: 12px; }
  .modal-bg.open { display: flex; }
  .modal-box { background: var(--panel); border: 1.5px solid var(--purple-hi); border-radius: 14px; width: min(96vw, 840px); max-height: 90dvh; overflow-y: auto; padding: 16px; box-shadow: 0 20px 60px rgba(0,0,0,0.9); }
  .modal-head { display: flex; justify-content: space-between; align-items: center; gap: 8px; padding-bottom: 10px; margin-bottom: 12px; border-bottom: 1px solid var(--border); }

  .toast { position: fixed; top: 54px; right: 12px; background: #1d1430; border: 1px solid var(--gold); color: #fff; padding: 8px 14px; border-radius: 9px; font-size: 11px; font-weight: 800; z-index: 300; opacity: 0; pointer-events: none; transition: opacity 0.2s; }
  .toast.show { opacity: 1; }
  .mat-item { display: flex; align-items: center; gap: 8px; padding: 7px 9px; border-radius: 8px; border: 1.5px solid var(--border); background: var(--panel2); cursor: pointer; }
  .mat-item.picked { border-color: var(--gold); background: rgba(234,179,8,0.16); }

  @media (max-width: 860px) {
    .duel-layout { grid-template-columns: 1fr; }
    .log-col { display: none; }
    .brand-sub { display: none; }
    .slot { width: 58px; } .card.sz-board { --cw: 54px; }
    .slot.back { width: 44px; } .card.sz-back { --cw: 40px; }
    .card { --cw: 76px; }
  }
</style>
</head>
<body>
<div class="app">
  <!-- TOP HUD -->
  <header class="topbar">
    <div class="brand" onclick="App.go('overworld')" title="Return to Kaldora Overworld Map">
      <div class="crown-badge">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none">
          <path d="M2 18L4 7L9 11L12 4L15 11L20 7L22 18H2Z" fill="#111114" stroke="#FFF" stroke-width="1.6" stroke-linejoin="round"/>
          <circle cx="12" cy="14" r="2" fill="#eab308"/>
        </svg>
      </div>
      <div>
        <div class="brand-title">CORE ARCHIVES v3.2.1</div>
        <div class="brand-sub">2 FAR GONE STUDIOS • KALDORA HUB</div>
      </div>
    </div>
    <nav class="nav">
      <button class="nav-btn active" data-view="overworld">🗺️ KALDORA MAP</button>
      <button class="nav-btn" data-view="sector8">🛡️ SECTOR 8 HQ</button>
      <button class="nav-btn" data-view="spire">🎖️ VANCE SPIRE</button>
      <button class="nav-btn" data-view="market">🛒 NEON MARKET</button>
      <button class="nav-btn" data-view="kiosk">🛠️ ARCHIVE KIOSK</button>
      <button class="nav-btn" data-view="gate">🚪 STORY GATE</button>
      <button class="nav-btn" data-view="duel">⚔️ DUEL ARENA</button>
    </nav>
    <div class="hud-right">
      <span id="story-pill" class="pill story">STORY · CAP 30</span>
      <span id="art-pill" class="pill art" onclick="App.go('kiosk','binder')">🎨 ART: 0/25 LIVE</span>
      <span class="pill gold">👑 <span id="hud-credits">1,500</span> Cr</span>
      <button class="icon-btn" title="Settings & Rules" onclick="Settings.open()">⚙️</button>
    </div>
  </header>

  <div id="toast" class="toast"></div>

  <main class="main">
    <!-- ==================== HOME: KALDORA OVERWORLD CITY MAP ==================== -->
    <section id="view-overworld" class="view active">
      <div class="wrap">
        <div class="panel" style="padding:10px;border-color:var(--purple-hi)">
          <div class="panel-title" style="margin-bottom:8px">
            <span>🗺️ KALDORA OVERWORLD — 9 CANONICAL DISTRICTS &amp; TERMINALS</span>
            <span id="map-status" class="pill" style="border-color:var(--cyan);color:var(--cyan)">Tap any glowing district node to enter</span>
          </div>
          <div class="map-stage">
            <svg id="kaldora-svg" class="map-svg" viewBox="0 0 1000 500" preserveAspectRatio="xMidYMid meet"></svg>
          </div>
        </div>
        <div class="panel">
          <div class="panel-title"><span>📍 QUICK-JUMP DISTRICT DIRECTORY</span><span id="ow-badges-cnt" class="pill gold">Badges: 0/5</span></div>
          <div id="ow-loc-grid" class="loc-grid"></div>
        </div>
      </div>
    </section>

    <!-- ==================== 1. SECTOR 8 — RUST-LANES (HQ & ROTATION HUB) ==================== -->
    <section id="view-sector8" class="view">
      <div class="wrap">
        <div class="panel" style="border-color:var(--fac-zero)">
          <div class="panel-title">
            <span>🛡️ SECTOR 8 — RUST-LANES (SQUAD ZERO HQ &amp; OPERATOR DUEL HUB)</span>
            <button class="btn btn-sm" onclick="App.go('overworld')">🗺️ BACK TO MAP</button>
          </div>
          <div style="display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap;margin-bottom:10px">
            <div id="s8-stats" style="font-size:12px;color:#fff"></div>
            <div style="display:flex;gap:6px;flex-wrap:wrap">
              <button class="btn btn-sm btn-purple" onclick="Duel.launch('zero_mirror','standard',false)">🛡️ PRACTICE VS SQUAD ZERO MIRROR</button>
              <button class="btn btn-sm btn-cyan" onclick="App.go('kiosk','decks')">🛠️ EDIT ACTIVE DECK</button>
            </div>
          </div>
          <div id="s8-badges" class="badge-strip"></div>
        </div>

        <div class="panel">
          <div class="panel-title">
            <div style="display:flex;gap:6px;align-items:center">
              <button id="s8-tab-rot" class="chip active" style="margin:0" onclick="Sector8.setTab('rot')">🔄 OPERATOR DUEL ROTATION</button>
              <button id="s8-tab-ros" class="chip" style="margin:0" onclick="Sector8.setTab('ros')">📋 DIRECT CHARACTER ROSTER</button>
            </div>
            <button class="btn btn-sm btn-cyan" onclick="Sector8.cycleRotation()">🔄 CYCLE ROTATION</button>
          </div>
          <div id="s8-body" class="op-grid"></div>
        </div>
      </div>
    </section>

    <!-- ==================== 2–5. DISTRICT ARENA VIEW (KADE, GORO, ROXY, TRIXIE) ==================== -->
    <section id="view-district" class="view">
      <div class="wrap" id="district-body"></div>
    </section>

    <!-- ==================== 6. ACADEMY SPIRE — DIRECTOR VANCE'S BASE ==================== -->
    <section id="view-spire" class="view">
      <div class="wrap" id="spire-body"></div>
    </section>

    <!-- ==================== 7. NEON MARKET — VAL GRAVES' SHOP & SECRET SHOP ==================== -->
    <section id="view-market" class="view">
      <div class="wrap">
        <div class="panel" style="border-color:var(--gold);background:linear-gradient(135deg,#24123d,#161620);display:flex;gap:14px;align-items:center;flex-wrap:wrap">
          <div style="width:54px;height:54px;border-radius:12px;border:2px solid var(--gold);background:#1b122b;display:grid;place-items:center;font-size:26px;flex-shrink:0">🎖️</div>
          <div style="flex:1;min-width:220px">
            <strong style="color:var(--gold);font-size:13.5px">NEON MARKET — VAL GRAVES' BOOSTER SHOP TERMINAL</strong>
            <div style="font-size:12px;color:#fff;margin-top:3px">“If you don’t understand what you’re holding, you have no business deploying it. Clear Director Vance’s Final Exam to unlock the Secret Card Shop.”</div>
          </div>
          <button class="btn btn-sm" onclick="App.go('overworld')">🗺️ MAP</button>
        </div>
        <div class="chips">
          <button id="mk-tab-main" class="chip active" onclick="Market.setTab('main')">📦 VAL GRAVES' MAIN TERMINAL (BP01)</button>
          <button id="mk-tab-secret" class="chip" onclick="Market.setTab('secret')">🔐 SECRET CARD SHOP (POST-VANCE)</button>
        </div>
        <div id="market-packs" style="display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:12px"></div>
      </div>
    </section>

    <!-- ==================== 8. CORE ARCHIVE KIOSK — DECK BUILDER & CARD BINDER ==================== -->
    <section id="view-kiosk" class="view">
      <div class="wrap">
        <div class="panel" style="padding:10px">
          <div style="display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap">
            <div style="display:flex;gap:6px;flex-wrap:wrap">
              <button id="kk-tab-decks" class="chip active" style="margin:0" onclick="Kiosk.setTab('decks')">🛠️ DECK BUILDER</button>
              <button id="kk-tab-binder" class="chip" style="margin:0" onclick="Kiosk.setTab('binder')">🃏 CARD BINDER / ART VAULT</button>
            </div>
            <button class="btn btn-sm" onclick="App.go('overworld')">🗺️ BACK TO MAP</button>
          </div>
        </div>

        <div id="kiosk-decks">
          <div class="panel" style="margin-bottom:12px">
            <div class="panel-title">
              <span>🛠️ DECK BUILDER — <span id="db-cap-lbl">CAP 20–30</span></span>
              <span id="db-status" class="pill" style="border-color:var(--emerald);color:var(--emerald)">20 / 30 LEGAL</span>
            </div>
            <div id="db-breakdown" style="font-size:11px;color:var(--silver-dim);margin-bottom:8px"></div>
            <div style="display:flex;gap:6px;flex-wrap:wrap">
              <button class="btn btn-sm btn-purple" onclick="DeckMgr.loadPreset('ZERO20')">🛡️ Founding Squad Zero (20)</button>
              <button class="btn btn-sm btn-gold" onclick="DeckMgr.loadPreset('BP01_24')">📦 BP01 Tech Showcase (24)</button>
              <button class="btn btn-sm btn-cyan" onclick="DeckMgr.loadPreset('ELITE20')">💠 Team Elite (20)</button>
              <button id="btn-preset-40" class="btn btn-sm btn-crimson" onclick="DeckMgr.loadPreset('RITUAL40')">👑 Auto-Build 40-Card Deck</button>
              <button class="btn btn-sm btn-emerald" onclick="DeckMgr.saveDeck()">💾 SAVE ACTIVE DECK</button>
            </div>
          </div>
          <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:12px">
            <div class="panel"><div class="panel-title"><span>ACTIVE DECK (Tap to Remove)</span></div><div id="db-active" style="display:flex;flex-wrap:wrap;gap:7px"></div></div>
            <div class="panel"><div class="panel-title"><span>OWNED COLLECTION (Tap to Add · Max 3)</span></div><div id="db-pool" style="display:flex;flex-wrap:wrap;gap:7px"></div></div>
          </div>
        </div>

        <div id="kiosk-binder" style="display:none">
          <div class="panel">
            <div class="panel-title">
              <span>🃏 CARD BINDER / ART VAULT — SEASON 1 CANON</span>
              <span id="binder-stat" class="pill" style="border-color:var(--cyan);color:var(--cyan)">Owned: 0</span>
            </div>
            <div id="binder-chips" class="chips"></div>
            <div id="binder-page" class="binder-page"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== 9. ARC ONE STORY GATE (BOOK 2 SEAL) ==================== -->
    <section id="view-gate" class="view">
      <div class="wrap" id="gate-body"></div>
    </section>

    <!-- ==================== DUEL ARENA (MIRRORED BATTLEFIELD v2.0) ==================== -->
    <section id="view-duel" class="view bleed">
      <div id="duel-empty" style="height:100%;display:flex;align-items:center;justify-content:center;padding:16px">
        <div class="panel" style="max-width:460px;text-align:center;border-color:var(--purple-hi)">
          <div style="font-size:34px;margin-bottom:8px">⚔️</div>
          <strong style="color:#fff;font-size:15px">NO ACTIVE DUEL</strong>
          <p style="font-size:12px;color:var(--silver-dim);margin:8px 0 14px">Visit any district on the Kaldora Overworld Map to challenge an Operator or enter Director Vance’s Final Exam.</p>
          <button class="btn btn-gold" onclick="App.go('overworld')">🗺️ OPEN KALDORA MAP</button>
        </div>
      </div>

      <div id="duel-active" class="duel-layout" style="display:none">
        <div class="arena-col" id="arena-col">
          <div id="target-banner" class="target-banner">
            <span id="target-txt">SELECT TARGET</span>
            <button class="btn btn-crimson btn-sm" onclick="Duel.cancelTarget()">CANCEL</button>
          </div>
          <div class="hud-bar">
            <div style="display:flex;align-items:center;gap:8px;flex-wrap:wrap">
              <div class="vit-box">
                <div id="opp-lbl" style="font-size:9.5px;font-weight:900;color:var(--cyan)">OPPONENT</div>
                <div id="opp-vit" class="vit-val">8000</div>
                <div class="vit-bar"><div id="opp-vit-bar" class="vit-fill" style="width:100%"></div></div>
              </div>
              <span id="opp-en" class="pill" style="color:var(--cyan);border-color:var(--cyan)">⚡ 1/10</span>
              <span id="opp-hd-pill" class="pill">✋ 5</span>
              <span id="gy-lock-pill" class="pill" style="display:none;border-color:var(--crimson);color:#fca5a5;background:rgba(239,68,68,0.2)">🔇 GY LOCKED</span>
              <span id="wards-pill" class="pill" style="display:none;border-color:var(--gold);color:var(--gold)">👁️ WARDS WATCHING</span>
            </div>
            <div style="display:flex;align-items:center;gap:5px">
              <span id="phase-pill" class="pill" style="border-color:var(--gold);color:var(--gold)">T1 • MAIN PHASE</span>
              <button class="btn btn-sm" onclick="Duel.toggleLog()">📜</button>
              <button class="btn btn-crimson btn-sm" onclick="Duel.forfeit()">🏳️</button>
            </div>
          </div>

          <div class="board">
            <div class="row-grid">
              <div class="side-box boss">🔒 BOOK 2<br>SYNCHRO/<br>FUSION</div>
              <div class="slots-4" id="opp-back"></div>
              <div style="display:flex;flex-direction:column;gap:3px">
                <div class="side-box" style="height:26px" onclick="Duel.openZone('opp','gy')">GY <span class="num" id="opp-gy-cnt">0</span></div>
                <div class="side-box banish" style="height:26px" onclick="Duel.openZone('opp','banish')">BAN <span class="num" id="opp-ban-cnt">0</span></div>
              </div>
            </div>
            <div class="row-grid">
              <div class="side-box" style="cursor:default">OPP DK<div class="num" id="opp-dk-cnt">15</div></div>
              <div class="slots-4" id="opp-front"></div>
              <div class="side-box" style="cursor:default">OPP HD<div class="num" id="opp-hd-cnt">5</div></div>
            </div>
            <div class="center-strip">
              <div id="shared-field" class="field-zone" onclick="Duel.onClickField()">
                <span>🌐</span>
                <div>
                  <div style="font-size:7px;font-weight:900;color:var(--cyan)">SHARED FIELD</div>
                  <div id="shared-field-name" style="font-size:9.5px;font-weight:900;color:#fff">EMPTY</div>
                </div>
              </div>
              <div style="display:flex;gap:5px;flex-wrap:wrap">
                <button id="btn-next-phase" class="btn btn-cyan btn-sm" onclick="Duel.nextPhase()">⚔️ BATTLE</button>
                <button id="btn-end-turn" class="btn btn-purple btn-sm" onclick="Duel.endPlayerTurn()">⏭️ END TURN</button>
              </div>
            </div>
            <div class="row-grid">
              <div class="side-box" style="cursor:default;border-color:var(--purple-hi)">DEPLOY<div class="num" id="plr-dep">1/1</div></div>
              <div class="slots-4" id="plr-front"></div>
              <div class="side-box" style="cursor:default">DECK<div class="num" id="plr-dk-cnt">15</div></div>
            </div>
            <div class="row-grid">
              <div class="side-box boss">🔒 BOOK 2<br>SEALED</div>
              <div class="slots-4" id="plr-back"></div>
              <div style="display:flex;flex-direction:column;gap:3px">
                <div class="side-box" style="height:26px" onclick="Duel.openZone('plr','gy')">GY <span class="num" id="plr-gy-cnt">0</span></div>
                <div class="side-box banish" style="height:26px" onclick="Duel.openZone('plr','banish')">BAN <span class="num" id="plr-ban-cnt">0</span></div>
              </div>
            </div>
          </div>

          <div id="resp-bar" class="resp-bar">
            <div style="flex:1;min-width:190px">
              <div style="display:flex;align-items:center;gap:8px;flex-wrap:wrap">
                <span class="pill" style="border-color:var(--gold);color:var(--gold)">⚡ RESPONSE WINDOW</span>
                <strong id="resp-clock" style="font-family:var(--mono);color:var(--gold);font-size:13px">10.0s</strong>
                <span id="resp-summary" style="font-size:11px;font-weight:800;color:#fff"></span>
              </div>
              <div class="timer-track"><div id="resp-fill" class="timer-fill" style="width:100%"></div></div>
            </div>
            <div id="resp-btns" style="display:flex;gap:6px;flex-wrap:wrap"></div>
          </div>

          <div class="hand-dock">
            <div style="display:flex;align-items:center;justify-content:space-between;gap:8px;margin-bottom:3px">
              <div style="display:flex;align-items:center;gap:8px">
                <div class="vit-box">
                  <div id="plr-lbl" style="font-size:9.5px;font-weight:900;color:var(--gold)">YOU</div>
                  <div id="plr-vit" class="vit-val">8000</div>
                  <div class="vit-bar"><div id="plr-vit-bar" class="vit-fill" style="width:100%"></div></div>
                </div>
                <span id="plr-en" class="pill" style="color:var(--cyan);border-color:var(--cyan)">⚡ 1/10</span>
              </div>
              <span style="font-size:10px;color:var(--silver-dim)">Tap any card to inspect / deploy / activate</span>
            </div>
            <div id="plr-hand" class="hand-tray"></div>
          </div>
        </div>

        <aside class="log-col">
          <div style="padding:8px 10px;border-bottom:1px solid var(--border);font-size:11px;font-weight:900;color:#fff;display:flex;justify-content:space-between">
            <span>📜 DUEL LOG</span><span style="color:var(--emerald)">LIVE</span>
          </div>
          <div id="duel-log" class="log-feed"></div>
        </aside>
      </div>
    </section>
  </main>
</div>

<!-- GENERAL MODAL -->
<div id="modal-bg" class="modal-bg" onclick="if(event.target===this && !UI.locked) UI.closeModal()">
  <div class="modal-box">
    <div class="modal-head">
      <strong id="modal-title" style="color:#fff;font-size:14px">MODAL</strong>
      <button id="modal-close" class="btn btn-sm" onclick="UI.closeModal()">✕ CLOSE</button>
    </div>
    <div id="modal-body"></div>
  </div>
</div>

<!-- 3D FOIL PACK CEREMONY -->
<div id="pack-overlay" class="pack-overlay">
  <div id="pack-s1" style="display:flex;flex-direction:column;align-items:center;gap:14px">
    <div class="foil-pack" onclick="Market.ripOpen()">
      <div class="crimp"></div>
      <div style="text-align:center;padding:12px">
        <div style="font-size:10px;color:var(--cyan);font-weight:900;letter-spacing:1.4px">BOOSTER PACK</div>
        <div id="pack-name" style="font-size:19px;font-weight:900;color:#fff;margin:8px 0">BP01</div>
        <div style="font-size:36px;margin:8px 0">👑</div>
        <div style="font-size:10px;color:var(--gold);font-weight:800">5 FOIL CARDS</div>
      </div>
      <div class="crimp"></div>
    </div>
    <div style="display:flex;gap:8px">
      <button class="btn btn-gold" onclick="Market.ripOpen()">✂️ TEAR PACK OPEN</button>
      <button class="btn btn-crimson" onclick="Market.closePack()">✕ CANCEL</button>
    </div>
  </div>
  <div id="pack-s2" style="display:none;flex-direction:column;align-items:center;width:100%">
    <strong id="pack-cnt" style="color:#fff;font-size:15px">0 / 5 REVEALED</strong>
    <div id="pack-grid" class="pack-grid"></div>
    <div style="display:flex;gap:8px;flex-wrap:wrap;justify-content:center">
      <button class="btn btn-cyan" onclick="Market.flipAll()">⚡ REVEAL ALL</button>
      <button class="btn btn-emerald" onclick="Market.closePack()">✅ COLLECT TO BINDER</button>
    </div>
  </div>
</div>

<script>
/* ============================================================================
   1. 25 HARDWIRED CARD ARTWORKS — DUAL-HOST ZERO-CORS FALLBACK
   ============================================================================ */
const ART_PRIMARY = 'https://unrivaled-lollipop-997077.netlify.app/cards/';
const ART_BACKUP  = 'https://WildeHoppsAdventures.github.io/tiki-tanks-card-host/cards/';
const LIVE_25_IDS = [
  'TT-001','TT-002','TT-003','TT-101','TT-102','TT-103','TT-104',
  'TT-201','TT-202','TT-203','TT-205','TT-301','TT-302','TT-401','TT-402',
  'TT-BP01-001','TT-BP01-002','TT-BP01-003','TT-BP01-004','TT-BP01-005',
  'TT-BP01-006','TT-BP01-007','TT-BP01-008','TT-BP01-009','TT-BP01-010'
];
const LIVE_25_SET = new Set(LIVE_25_IDS);

const ArtTracker = {
  loaded: {},
  onLoad(id) {
    if (!this.loaded[id] && LIVE_25_SET.has(id)) {
      this.loaded[id] = true;
      const n = Object.keys(this.loaded).length;
      const pill = document.getElementById('art-pill');
      if (pill) { pill.textContent = `🎨 ART: ${n}/25 LIVE`; pill.classList.toggle('live', n === 25); }
    }
  },
  onError(img, id) {
    if (!img.dataset.triedBackup) {
      img.dataset.triedBackup = '1';
      img.src = ART_BACKUP + id + '.jpg';
    } else {
      img.style.display = 'none';
      if (img.nextElementSibling) img.nextElementSibling.style.display = 'flex';
    }
  }
};

/* ============================================================================
   2. COMPLETE SEASON 1 CARD DATABASE (VERBATIM CANON)
   ============================================================================ */
const FACTIONS = {
  ZERO:      { id:'ZERO', name:'Squad Zero', color:'#a855f7', icon:'🛡️' },
  ELITE:     { id:'ELITE', name:'Team Elite', color:'#06b6d4', icon:'💠' },
  ANVIL:     { id:'ANVIL', name:'Team Anvil', color:'#f97316', icon:'🔥' },
  OUTLAWS:   { id:'OUTLAWS', name:'Team Outlaws', color:'#ef4444', icon:'🏴‍☠️' },
  ECLIPSE:   { id:'ECLIPSE', name:'Team Eclipse', color:'#14b8a6', icon:'🌘' },
  VANCE:     { id:'VANCE', name:'Director Vance', color:'#ef4444', icon:'🎖️' },
  UNIVERSAL: { id:'UNIVERSAL', name:'BP01 Universal', color:'#eab308', icon:'👑' }
};

const CARDS = {
  // === DIRECTOR VANCE — MILITARY & STAGE 2 RITUAL ===
  'VAN-001': { id:'VAN-001', name:'Academy Training Drone', faction:'VANCE', military:true, type:'Core', atk:1000, def:1000, cost:1, sac:0, rarity:'C', desc:'Vanilla Military Core (1 EN · 0 Sacrifices). Tier-1 Military enabler and Hybrid Summoning sacrifice material.' },
  'VAN-002': { id:'VAN-002', name:'Interceptor Sentinel', faction:'VANCE', military:true, type:'Core', atk:1700, def:1700, cost:2, sac:0, rarity:'R', desc:'Hybrid Summon: 2 EN · 0 Sacrifices. Coordinated Targeting [0 EN]: OPT when another Military Core you control declares an attack, the attacked opposing Core loses 300 ATK until End Phase.' },
  'VAN-003': { id:'VAN-003', name:'Elite Sentinel', faction:'VANCE', military:true, type:'Core', atk:2000, def:1900, cost:1, sac:1, sacMil:true, rarity:'SR', desc:'Hybrid Summon: 1 EN · 1 Military Core Sacrifice. Military Reinforcement: +300 ATK while controlling face-up Interceptor Sentinel. Tactical Suppression [0 EN]: OPT while controlling face-up Interceptor Sentinel, negate 1 face-up card on field until End Phase.' },
  'VAN-004': { id:'VAN-004', name:'Hunter-Class Executioner', faction:'VANCE', military:true, type:'Core', atk:2200, def:2000, cost:2, sac:1, rarity:'SR', desc:'Hybrid Summon: 2 EN · 1 Core Sacrifice. Execution Zone: OPT on battle destruction, lock that opposing Core zone while this specific copy stays face-up; unlocks on leaving field.' },
  'VAN-005': { id:'VAN-005', name:'Gen-4 Suppression Unit', faction:'VANCE', military:true, type:'Core', atk:2600, def:2400, cost:2, sac:2, rarity:'UR', desc:'Hybrid Summon: 2 EN · 2 Core Sacrifices. Rotary Suppression Barrage [2 EN, OPT Main Phase]: Up to 3 opposing Cores lose 400 ATK until End Phase. Suppression Lock: Affected Cores cannot activate Core Effects while Gen-4 stays face-up.' },
  'VAN-006': { id:'VAN-006', name:'Null-Vanguard', faction:'VANCE', military:false, ritual:true, type:'Core', subtype:'Ritual Core', atk:3000, def:2800, cost:0, rarity:'UR', desc:'Strict Ritual Core (NOT a Military Core). Must be Ritual Summoned by Project Override. APEX Override: On Ritual Summon, negate 1 field card until End Phase. Execution Protocol: Banish opposing Cores destroyed by battle. No Recovery: Opposing Cores banished by its effects cannot be recovered while face-up.' },
  'VAN-101': { id:'VAN-101', name:'Emergency Lockdown', faction:'VANCE', type:'Counter', cost:0, rarity:'R', desc:'When an opposing Core declares an attack: Negate that attack. If you control a Military Core, the attacking Core permanently loses 400 ATK.' },
  'VAN-102': { id:'VAN-102', name:'Target Elimination', faction:'VANCE', type:'Counter', cost:0, rarity:'SR', targets:true, desc:'When an opposing Core activates its Core Effect: Target that card; negate that effect, and if you control a face-up Military Core, banish it. (Targets so Squad Zero Last-Second Evasion TT-103 can chain!)' },
  'VAN-201': { id:'VAN-201', name:'Tactical Requisition', faction:'VANCE', type:'Tact Support', subtype:'Continuous', cost:0, rarity:'SR', desc:'Continuous: OPT add 1 Military Core from your Deck, GY, or Banish Zone to your hand.' },
  'VAN-202': { id:'VAN-202', name:'Classified Reassignment', faction:'VANCE', type:'Tact Support', subtype:'Continuous', cost:0, rarity:'SR', desc:'Continuous: OPT banish 1 Military Core from your GY; 1 opposing Core loses 500 ATK until End Phase. If that specific banished Core is added to a hand or Special Deployed from Banish Zone, Draw 1.' },
  'VAN-203': { id:'VAN-203', name:'APEX Authorization', faction:'VANCE', ritual:true, type:'Tact Support', subtype:'Continuous', cost:0, rarity:'UR', desc:'Continuous: OPT add 1 Project Override from your Deck, GY, or Banish Zone to your hand.' },
  'VAN-204': { id:'VAN-204', name:'Project Override', faction:'VANCE', ritual:true, type:'Tact Support', subtype:'Ritual', cost:2, rarity:'UR', desc:'Ritual Tact Support (2 EN): Use 3 Cores from hand, field, or GY (up to 1 opposing field Core; hand/field→GY, GY→Banish) to Ritual Summon Null-Vanguard. Override Recovery: Add 1 card from your own Banish Zone to hand, then shuffle Project Override into Deck.' },
  'VAN-301': { id:'VAN-301', name:'Military Command Center', faction:'VANCE', type:'Field', cost:0, rarity:'UR', desc:'Military Reinforcement: Military Cores +300 ATK/+300 DEF. Tactical Destruction: OPT when a Military Core attacks, destroy 1 opposing Tact Support or Counter on field.' },

  // === ALL 10 VERIFIED BP01 UNIVERSAL CARDS ===
  'TT-BP01-001': { id:'TT-BP01-001', bp01:true, name:'Ward-Rat', faction:'UNIVERSAL', type:'Counter', subtype:'Hand Trap', cost:0, rarity:'R', desc:'When your opponent activates a card or effect that would destroy a Core you control: You can discard this card from your hand; negate that effect.' },
  'TT-BP01-002': { id:'TT-BP01-002', bp01:true, name:'The Wards Are Watching', faction:'UNIVERSAL', type:'Counter', subtype:'Hand Trap', cost:0, rarity:'SR', desc:'During your opponent\'s turn: You can discard this card from your hand. For the rest of this turn, each time your opponent deploys a Core, draw 1 card.' },
  'TT-BP01-003': { id:'TT-BP01-003', bp01:true, name:"Kaldora's Pride", faction:'UNIVERSAL', type:'Tact Support', cost:0, rarity:'SR', desc:'Draw 1 card, then if you control a Team Elite Core, negate the effects of 1 card on the field until the end of this turn.' },
  'TT-BP01-004': { id:'TT-BP01-004', bp01:true, name:'Dead Zone', faction:'UNIVERSAL', type:'Counter', subtype:'Quick-Play', cost:0, rarity:'UR', desc:'When your opponent activates a Core Effect: Negate that effect until the end of this turn. If this card was Set before this turn, you can also negate the effects of 1 other card on the field until the end of this turn. You can activate this card from your hand while you control no cards.' },
  'TT-BP01-005': { id:'TT-BP01-005', bp01:true, name:'Forced Equilibrium', faction:'UNIVERSAL', type:'Counter', cost:0, rarity:'R', desc:'At the end of your opponent\'s Battle Phase, if your opponent controls more Cores than you, your opponent must send Cores from their field to the Graveyard until both players control the same number of Cores.' },
  'TT-BP01-006': { id:'TT-BP01-006', bp01:true, name:"Graves' Lesson", faction:'UNIVERSAL', type:'Tact Support', cost:0, rarity:'SR', desc:'Target 1 Core in your Graveyard; Deploy it to your field. If that Core was destroyed during this turn: Draw 1 card. (You can only activate 1 \'Graves\' Lesson\' per turn.)' },
  'TT-BP01-007': { id:'TT-BP01-007', bp01:true, name:'Rebound Protocol', faction:'UNIVERSAL', type:'Counter', cost:0, rarity:'C', desc:'When your opponent declares an attack with a Core: Destroy all Cores your opponent controls in Attack Position.' },
  'TT-BP01-008': { id:'TT-BP01-008', bp01:true, name:'Grave Silence', faction:'UNIVERSAL', type:'Tact Support', subtype:'Quick-Play', cost:0, rarity:'SR', desc:'When your opponent activates a card or effect that would Deploy a Core from the Graveyard: Negate that effect, and if you do, neither player can activate cards or effects in the Graveyard for the rest of this turn.' },
  'TT-BP01-009': { id:'TT-BP01-009', bp01:true, name:'Energy Drain', faction:'UNIVERSAL', type:'Tact Support', cost:0, rarity:'C', desc:'While your opponent controls a Core: Reduce your opponent\'s Energy Pool by up to 2, and add the amount actually removed to your Energy Pool. (You can only activate 1 \'Energy Drain\' per turn.)' },
  'TT-BP01-010': { id:'TT-BP01-010', bp01:true, name:'Blackout Protocol', faction:'UNIVERSAL', type:'Tact Support', cost:0, rarity:'UR', desc:'Destroy all unprotected Cores on both sides of the battlefield.' },

  // === SQUAD ZERO ===
  'TT-001': { id:'TT-001', name:'Juggernaut', faction:'ZERO', type:'Core', atk:1400, def:1600, cost:1, rarity:'UR', desc:'Squad Zero Synergy: +400 ATK for each other Squad Zero Core you control. Dark Slash (2 EN): Destroy 1 opposing Core; cannot attack next turn.' },
  'TT-002': { id:'TT-002', name:'Scrap', faction:'ZERO', type:'Core', atk:1000, def:1600, cost:1, rarity:'SR', desc:'Magnetic Grapple (2 EN, OPT): Return 1 opposing Core to hand, and draw 1 card.' },
  'TT-003': { id:'TT-003', name:'Ravage', faction:'ZERO', type:'Core', atk:1200, def:800, cost:1, rarity:'SR', desc:"Predator's Instinct: If Ravage destroys an opposing Core by battle, gain +1 EN. Phantom Pounce (2 EN): +400 ATK until End Phase." },
  'TT-101': { id:'TT-101', name:'Formation Guard', faction:'ZERO', type:'Counter', cost:0, rarity:'C', desc:'When opponent attacks: Change 1 opposing Attack Position Core to face-up Defense Position.' },
  'TT-102': { id:'TT-102', name:'Scrap-Lane Snare', faction:'ZERO', type:'Counter', cost:0, rarity:'R', desc:'While controlling a Squad Zero Core: Target 1 opposing Core; -500 DEF and cannot attack next turn.' },
  'TT-103': { id:'TT-103', name:'Last-Second Evasion', faction:'ZERO', type:'Counter', cost:0, rarity:'R', desc:'While controlling a Squad Zero Core, when opponent activates an effect targeting a Squad Zero Core you control (including Target Elimination): Negate that activation.' },
  'TT-104': { id:'TT-104', name:'Zero Reversal', faction:'ZERO', type:'Counter', cost:0, rarity:'SR', desc:'When opponent\'s Core attacks a Squad Zero Core: Negate the attack and deal that attacker\'s ATK as damage to opponent.' },
  'TT-201': { id:'TT-201', name:'Squad Synchronization', faction:'ZERO', type:'Tact Support', cost:0, rarity:'R', desc:'If you control 2+ Squad Zero Cores: One gains +400 ATK and another gains +400 DEF until End Phase.' },
  'TT-202': { id:'TT-202', name:'Scrap Recovery', faction:'ZERO', type:'Tact Support', cost:0, rarity:'C', desc:'Return 1 Squad Zero Core from your Graveyard to your hand.' },
  'TT-203': { id:'TT-203', name:'Emergency Energy Reserve', faction:'ZERO', type:'Tact Support', subtype:'Quick-Play', cost:0, rarity:'R', desc:'Gain +1 Energy immediately.' },
  'TT-205': { id:'TT-205', name:'Rapid Reposition', faction:'ZERO', type:'Tact Support', subtype:'Quick-Play', cost:0, rarity:'C', desc:'Change 1 Squad Zero Core between Attack Position and Defense Position.' },
  'TT-301': { id:'TT-301', name:'Rust-Lane Territory', faction:'ZERO', type:'Field', cost:0, rarity:'SR', desc:'Squad Zero Cores gain +200 ATK/+200 DEF. When a Squad Zero Core is deployed, gain +1 Energy.' },
  'TT-302': { id:'TT-302', name:'Squad Zero: Last Stand', faction:'ZERO', type:'Field', cost:0, rarity:'UR', desc:'Squad Zero Cores gain +300 ATK/+300 DEF; once per turn protect 1 Squad Zero Core from destruction.' },
  'TT-401': { id:'TT-401', name:'Mira: Scrap', faction:'ZERO', type:'Operator', cost:0, rarity:'SR', desc:'Operator Support: Scrap gains +300 DEF; OPT reduce 1 opposing Core DEF by 500.' },
  'TT-402': { id:'TT-402', name:'Zara: Rapid Assault', faction:'ZERO', type:'Operator', cost:0, rarity:'SR', desc:'Operator Support: Ravage gains +300 ATK.' },

  // === TEAM ELITE ===
  'TT-004': { id:'TT-004', name:'Aegis', faction:'ELITE', type:'Core', atk:1600, def:1400, cost:1, rarity:'UR', desc:'2 EN Precision Strike: +400 ATK until End Phase.' },
  'TT-005': { id:'TT-005', name:'Orion', faction:'ELITE', type:'Core', atk:1500, def:1200, cost:1, rarity:'SR', desc:'2 EN Sky Dominance: Deal 600 direct Vitality damage.' },
  'TT-006': { id:'TT-006', name:'Bulwark', faction:'ELITE', type:'Core', atk:1400, def:2000, cost:1, rarity:'SR', desc:'2 EN Field Purge: Destroy 1 opposing Core with <=1400 ATK.' },
  'TT-106': { id:'TT-106', name:'Precision Intercept', faction:'ELITE', type:'Counter', cost:0, rarity:'R', desc:'When opponent attacks: Negate attack & attacker loses 400 ATK.' },
  'TT-107': { id:'TT-107', name:'Elite Retaliation', faction:'ELITE', type:'Counter', cost:0, rarity:'R', desc:'When an Elite Core is destroyed: Deal 600 damage & draw 1.' },
  'TT-108': { id:'TT-108', name:'Tactical Scan', faction:'ELITE', type:'Counter', cost:0, rarity:'C', desc:'Gain +1 Energy and draw 1 card when opponent deploys.' },
  'TT-109': { id:'TT-109', name:'Formation Collapse', faction:'ELITE', type:'Counter', cost:0, rarity:'SR', desc:'When opponent activates a Core Effect: Negate that activation.' },
  'TT-110': { id:'TT-110', name:'Last Command', faction:'ELITE', type:'Counter', cost:0, rarity:'R', desc:'When an Elite Core would be destroyed: Prevent it & +300 ATK.' },
  'TT-206': { id:'TT-206', name:'Combat Analysis', faction:'ELITE', type:'Tact Support', cost:0, rarity:'R', desc:'Add 1 Team Elite Core from your Deck to your hand.' },
  'TT-207': { id:'TT-207', name:'Elite Reinforcement', faction:'ELITE', type:'Tact Support', cost:0, rarity:'R', desc:'Special Deploy 1 Team Elite Core from your hand.' },
  'TT-208': { id:'TT-208', name:'Energy Optimization', faction:'ELITE', type:'Tact Support', cost:0, rarity:'C', desc:'Gain +2 Energy.' },
  'TT-209': { id:'TT-209', name:'Targeting Solution', faction:'ELITE', type:'Tact Support', cost:0, rarity:'C', desc:'1 opposing Core loses 500 ATK/DEF until End Phase.' },
  'TT-210': { id:'TT-210', name:'Command Override', faction:'ELITE', type:'Tact Support', cost:0, rarity:'SR', desc:'Negate 1 opposing Core\'s effects until End Phase.' },
  'TT-303': { id:'TT-303', name:'Elite Training Grounds', faction:'ELITE', type:'Field', cost:0, rarity:'SR', desc:'All Team Elite Cores gain +300 ATK and +300 DEF.' },
  'TT-304': { id:'TT-304', name:'Battlefield Supremacy', faction:'ELITE', type:'Field', cost:0, rarity:'UR', desc:'All Team Elite Cores gain +200 ATK.' },

  // === TEAM ANVIL ===
  'AN-001': { id:'AN-001', name:'Forge', faction:'ANVIL', type:'Core', atk:1600, def:1600, cost:1, rarity:'UR', desc:'Passive: Permanently gains +300 ATK each time it destroys a Core by battle.' },
  'AN-002': { id:'AN-002', name:'Piston', faction:'ANVIL', type:'Core', atk:1400, def:1500, cost:1, rarity:'SR', desc:'2 EN Overdrive Slam: Deal 500 burn damage.' },
  'AN-003': { id:'AN-003', name:'Crucible', faction:'ANVIL', type:'Core', atk:1500, def:1400, cost:1, rarity:'SR', desc:'2 EN Meltdown Purge: Destroy 1 opposing Backrow card & draw 1.' },
  'AN-C01': { id:'AN-C01', name:'Furnace Ambush', faction:'ANVIL', type:'Counter', cost:0, rarity:'R', desc:'When opponent attacks: Deal 500 burn & attacker loses 400 ATK.' },
  'AN-C02': { id:'AN-C02', name:'Shockwave Reversal', faction:'ANVIL', type:'Counter', cost:0, rarity:'R', desc:'When opponent activates a Core Effect: Negate & deal 400 burn.' },
  'AN-C03': { id:'AN-C03', name:'Overpressure', faction:'ANVIL', type:'Counter', subtype:'Continuous', cost:0, rarity:'SR', desc:'Continuous: Deal 500 burn whenever opponent deploys a Core.' },
  'AN-C04': { id:'AN-C04', name:'Meltdown Trigger', faction:'ANVIL', type:'Counter', cost:0, rarity:'R', desc:'When opponent attacks: Deal 400 burn.' },
  'AN-C05': { id:'AN-C05', name:'Heavy Impact', faction:'ANVIL', type:'Counter', cost:0, rarity:'C', desc:'When an Anvil Core destroys a Core by battle: Deal 600 burn.' },
  'AN-T01': { id:'AN-T01', name:'Furnace Ignition', faction:'ANVIL', type:'Tact Support', subtype:'Continuous', cost:0, rarity:'SR', desc:'Continuous: Deal 200 burn each time a card goes to opponent\'s GY.' },
  'AN-T02': { id:'AN-T02', name:'Hydraulic Overdrive', faction:'ANVIL', type:'Tact Support', cost:0, rarity:'C', desc:'1 Anvil Core gains +500 ATK until End Phase.' },
  'AN-T03': { id:'AN-T03', name:'Meltdown Assault', faction:'ANVIL', type:'Tact Support', cost:0, rarity:'C', desc:'Deal 500 burn & reduce 1 opposing Core DEF by 400.' },
  'AN-T04': { id:'AN-T04', name:'Scrap-Fed Furnace', faction:'ANVIL', type:'Tact Support', subtype:'Continuous', cost:0, rarity:'SR', desc:'Continuous: Gain +1 additional Energy at the start of your turns.' },
  'AN-T05': { id:'AN-T05', name:'Total Meltdown', faction:'ANVIL', type:'Tact Support', cost:0, rarity:'UR', desc:'1 Anvil Core gains +800 ATK until End Phase & deal 500 burn.' },
  'AN-F01': { id:'AN-F01', name:'Furnace Block', faction:'ANVIL', type:'Field', cost:0, rarity:'SR', desc:'Anvil Cores gain +200 ATK/+300 DEF.' },
  'AN-F02': { id:'AN-F02', name:'Ironworks District', faction:'ANVIL', type:'Field', cost:0, rarity:'SR', desc:'Anvil Cores gain +300 ATK.' },

  // === TEAM OUTLAWS ===
  'OL-001': { id:'OL-001', name:'Ripper', faction:'OUTLAWS', type:'Core', atk:1500, def:1100, cost:1, rarity:'UR', desc:'Chain Snatch (2 EN, OPT): Disrupt 1 opposing Core.' },
  'OL-002': { id:'OL-002', name:'Wraith', faction:'OUTLAWS', type:'Core', atk:1300, def:1300, cost:1, rarity:'SR', desc:'Phantom Access (2 EN, OPT): Negate 1 opposing Core until End Phase.' },
  'OL-003': { id:'OL-003', name:'Rook', faction:'OUTLAWS', type:'Core', atk:1400, def:1600, cost:1, rarity:'SR', desc:'Lockdown Claim: Protects stolen Cores.' },
  'OL-C01': { id:'OL-C01', name:'Cut the Leash', faction:'OUTLAWS', type:'Counter', cost:0, rarity:'R', desc:'Negate an opposing Core Effect.' },
  'OL-C02': { id:'OL-C02', name:'Dead Signal', faction:'OUTLAWS', type:'Counter', subtype:'Continuous', cost:0, rarity:'SR', desc:'Negate triggering opposing Core Effect.' },
  'OL-C03': { id:'OL-C03', name:'Stolen Property', faction:'OUTLAWS', type:'Counter', cost:0, rarity:'SR', desc:'When opponent attacks: Negate attack and deal 400 burn.' },
  'OL-C04': { id:'OL-C04', name:'Hostile Acquisition', faction:'OUTLAWS', type:'Counter', cost:0, rarity:'R', desc:'When opponent deploys a Core: Draw 1 card.' },
  'OL-C05': { id:'OL-C05', name:'Open Book', faction:'OUTLAWS', type:'Counter', cost:0, rarity:'C', desc:'Gain +1 Energy when opponent activates a Core Effect.' },
  'OL-T01': { id:'OL-T01', name:'Borrowed Fire', faction:'OUTLAWS', type:'Tact Support', cost:0, rarity:'R', desc:'1 Outlaw Core gains +500 ATK until End Phase.' },
  'OL-T02': { id:'OL-T02', name:'Forced Position', faction:'OUTLAWS', type:'Tact Support', cost:0, rarity:'R', desc:'Switch 1 opposing Core\'s battle position.' },
  'OL-T03': { id:'OL-T03', name:'Salvage the Spoils', faction:'OUTLAWS', type:'Tact Support', subtype:'Quick-Play', cost:0, rarity:'R', desc:'Draw 1 card if opponent controls more Cores.' },
  'OL-T04': { id:'OL-T04', name:'No Takebacks', faction:'OUTLAWS', type:'Tact Support', subtype:'Continuous', cost:0, rarity:'SR', desc:'Continuous: Deal 200 burn when opponent activates a Core Effect.' },
  'OL-T05': { id:'OL-T05', name:'Puppet Master', faction:'OUTLAWS', type:'Tact Support', cost:0, rarity:'SR', desc:'1 Core you control gains +600 ATK until End Phase.' },
  'OL-F01': { id:'OL-F01', name:'Scrap-Lane Ambush', faction:'OUTLAWS', type:'Field', cost:0, rarity:'UR', desc:'Outlaw Cores gain +300 ATK.' },
  'OL-F02': { id:'OL-F02', name:"Dead Man's Territory", faction:'OUTLAWS', type:'Field', cost:0, rarity:'SR', desc:'Outlaw Cores gain +200 ATK/+200 DEF.' },

  // === TEAM ECLIPSE ===
  'EC-001': { id:'EC-001', name:'Oberon', faction:'ECLIPSE', type:'Core', atk:1500, def:1500, cost:1, rarity:'SR', desc:'On Deploy: Send 1 Eclipse card from Deck to GY.' },
  'EC-002': { id:'EC-002', name:'Hazard', faction:'ECLIPSE', type:'Core', atk:1400, def:1200, cost:1, rarity:'SR', desc:'2 EN Toxic Interference: Reduce 1 opposing Core\'s ATK by 500.' },
  'EC-003': { id:'EC-003', name:'Jinx', faction:'ECLIPSE', type:'Core', atk:1200, def:1500, cost:1, rarity:'UR', desc:'2 EN Chaos Dominion (if 3+ Eclipse in GY): Destroy 1 opposing Core.' },
  'EC-C01': { id:'EC-C01', name:'Shadow Intercept', faction:'ECLIPSE', type:'Counter', cost:0, rarity:'R', desc:'When opponent deploys a Core: Reduce its ATK by 500.' },
  'EC-C02': { id:'EC-C02', name:'Graveyard Reversal', faction:'ECLIPSE', type:'Counter', cost:0, rarity:'R', desc:'When opponent activates a Core Effect: Negate it.' },
  'EC-C03': { id:'EC-C03', name:'Forced Evolution', faction:'ECLIPSE', type:'Counter', cost:0, rarity:'SR', desc:'When opponent attacks: Attacker loses 600 ATK.' },
  'EC-C04': { id:'EC-C04', name:'Gravebound Ambush', faction:'UNIVERSAL', type:'Counter', cost:0, rarity:'UR', desc:'When opponent deploys a Core while you have 3+ cards in GY: Revive 1 Core from GY in DEF.' },
  'EC-C05': { id:'EC-C05', name:'Eclipse Veil', faction:'ECLIPSE', type:'Counter', cost:0, rarity:'R', desc:'When opponent attacks: Negate the attack.' },
  'EC-T01': { id:'EC-T01', name:'Eclipse Reclamation', faction:'ECLIPSE', type:'Tact Support', cost:0, rarity:'R', desc:'Add 1 Eclipse Core from your GY to your hand.' },
  'EC-T02': { id:'EC-T02', name:'Dark Conversion', faction:'ECLIPSE', type:'Tact Support', subtype:'Quick-Play', cost:0, rarity:'R', desc:'Draw 1 card.' },
  'EC-T03': { id:'EC-T03', name:'Eclipse Ascension', faction:'ECLIPSE', type:'Tact Support', cost:0, rarity:'SR', desc:'1 Eclipse Core gains +600 ATK (+800 if 3+ Eclipse in GY).' },
  'EC-T04': { id:'EC-T04', name:'Shadow Exchange', faction:'ECLIPSE', type:'Tact Support', cost:0, rarity:'SR', desc:'Special Deploy 1 Eclipse Core from your GY.' },
  'EC-T05': { id:'EC-T05', name:'Eclipse Overdrive', faction:'ECLIPSE', type:'Tact Support', cost:0, rarity:'R', desc:'Special Deploy 1 Eclipse Core from your hand.' },
  'EC-F01': { id:'EC-F01', name:'Eclipse Nexus', faction:'ECLIPSE', type:'Field', cost:0, rarity:'SR', desc:'Eclipse Cores gain +200 ATK/+200 DEF.' },
  'EC-F02': { id:'EC-F02', name:'Eclipse Dominion', faction:'ECLIPSE', type:'Field', cost:0, rarity:'UR', desc:'Eclipse Cores gain +300 ATK.' }
};

const ALL_CARD_IDS = Object.keys(CARDS);
const BP01_IDS = ALL_CARD_IDS.filter(id => CARDS[id].bp01);

/* ============================================================================
   3. ALL 15 LOCKED SEASON 1 OPERATOR DECKS + 9 KALDORA LOCATIONS
   ============================================================================ */
function expand(map) {
  const out = [];
  Object.entries(map).forEach(([id, q]) => { for (let i = 0; i < q; i++) out.push(id); });
  return out;
}

const VANCE_STAGE1_35 = expand({
  'VAN-001':3,'VAN-002':3,'VAN-003':3,'VAN-004':3,'VAN-005':2,
  'VAN-101':2,'VAN-102':2,'VAN-201':3,'VAN-202':2,'VAN-301':2,
  'TT-BP01-001':1,'TT-BP01-002':1,'TT-BP01-003':1,'TT-BP01-004':1,'TT-BP01-005':1,
  'TT-BP01-006':1,'TT-BP01-007':1,'TT-BP01-008':1,'TT-BP01-009':1,'TT-BP01-010':1
});
const VANCE_STAGE2_40 = [...VANCE_STAGE1_35, 'VAN-006','VAN-006','VAN-204','VAN-204','VAN-203'];
const VANCE_EXPERT_40 = expand({
  'VAN-001':3,'VAN-002':3,'VAN-003':3,'VAN-004':3,'VAN-005':2,'VAN-006':2,
  'VAN-101':2,'VAN-102':3,'VAN-201':3,'VAN-202':2,'VAN-204':3,'VAN-203':2,'VAN-301':3,
  'TT-BP01-001':1,'TT-BP01-002':1,'TT-BP01-004':1,'TT-BP01-006':1,'TT-BP01-007':1,'TT-BP01-009':1
});

const OPERATORS = {
  kade: {
    id:'kade', name:'Kade', faction:'ELITE', icon:'💠', color:'#06b6d4',
    district:'Kaldora Proving Arena', lore:'The gleaming Academy proving grounds where Team Elite enforces precision strikes and Energy efficiency.',
    title:'Team Elite Captain', personality:'Expert AI: Precision strikes & defensive negation.',
    decks: {
      standard: expand({'TT-004':3,'TT-005':2,'TT-006':3,'TT-106':1,'TT-107':1,'TT-108':1,'TT-109':1,'TT-110':1,'TT-206':1,'TT-207':1,'TT-208':1,'TT-209':1,'TT-210':1,'TT-303':1,'TT-304':1}),
      advanced: expand({'TT-004':3,'TT-005':3,'TT-006':3,'TT-106':1,'TT-107':2,'TT-108':1,'TT-109':2,'TT-110':1,'TT-206':2,'TT-207':2,'TT-208':1,'TT-209':1,'TT-210':1,'TT-303':1,'TT-304':1,'TT-BP01-003':2,'TT-BP01-004':1,'TT-BP01-001':1,'TT-BP01-009':1}),
      expert:   expand({'TT-004':3,'TT-005':3,'TT-006':3,'TT-106':2,'TT-107':3,'TT-108':1,'TT-109':3,'TT-110':2,'TT-206':3,'TT-207':2,'TT-208':1,'TT-209':1,'TT-210':2,'TT-303':2,'TT-304':1,'TT-BP01-003':3,'TT-BP01-004':2,'TT-BP01-001':1,'TT-BP01-009':1,'TT-BP01-007':1})
    }
  },
  goro: {
    id:'goro', name:'Goro', faction:'ANVIL', icon:'🔥', color:'#f97316',
    district:'Foundry District', lore:'Smelting towers and heavy hydraulic presses where Team Anvil grinds challengers down with relentless burn.',
    title:'Team Anvil Forge Lead', personality:'Expert AI: Relentless board & burn/effect damage pressure.',
    decks: {
      standard: expand({'AN-001':3,'AN-002':3,'AN-003':2,'AN-C01':1,'AN-C02':1,'AN-C03':1,'AN-C04':1,'AN-C05':1,'AN-T01':1,'AN-T02':1,'AN-T03':1,'AN-T04':1,'AN-T05':1,'AN-F01':1,'AN-F02':1}),
      advanced: expand({'AN-001':3,'AN-002':3,'AN-003':3,'AN-C01':2,'AN-C02':1,'AN-C03':2,'AN-C04':1,'AN-C05':1,'AN-T01':2,'AN-T02':1,'AN-T03':1,'AN-T04':1,'AN-T05':2,'AN-F01':2,'AN-F02':1,'TT-BP01-001':1,'TT-BP01-006':1,'TT-BP01-007':1,'TT-BP01-009':1}),
      expert:   expand({'AN-001':3,'AN-002':3,'AN-003':3,'AN-C01':3,'AN-C02':2,'AN-C03':2,'AN-C04':2,'AN-C05':2,'AN-T01':3,'AN-T02':2,'AN-T03':2,'AN-T04':1,'AN-T05':2,'AN-F01':2,'AN-F02':1,'TT-BP01-001':2,'TT-BP01-006':2,'TT-BP01-007':1,'TT-BP01-004':1,'TT-BP01-010':1})
    }
  },
  roxy: {
    id:'roxy', name:'Roxy', faction:'OUTLAWS', icon:'🏴‍☠️', color:'#ef4444',
    district:'Scrap-Lane Alley', lore:'Neon-lit backstreets where Team Outlaws turns exposed Cores and stolen tech against overconfident duelists.',
    title:'Team Outlaws Ace', personality:'Expert AI: Hijack control & hand/board disruption.',
    decks: {
      standard: expand({'OL-001':3,'OL-002':3,'OL-003':2,'OL-C01':1,'OL-C02':1,'OL-C03':1,'OL-C04':1,'OL-C05':1,'OL-T01':1,'OL-T02':1,'OL-T03':1,'OL-T04':1,'OL-T05':1,'OL-F01':1,'OL-F02':1}),
      advanced: expand({'OL-001':3,'OL-002':3,'OL-003':3,'OL-C01':2,'OL-C02':2,'OL-C03':1,'OL-C04':1,'OL-C05':1,'OL-T01':1,'OL-T02':1,'OL-T03':2,'OL-T04':1,'OL-T05':2,'OL-F01':1,'OL-F02':1,'TT-BP01-002':1,'TT-BP01-004':1,'TT-BP01-005':1,'TT-BP01-009':1,'TT-BP01-008':1}),
      expert:   expand({'OL-001':3,'OL-002':3,'OL-003':3,'OL-C01':3,'OL-C02':2,'OL-C03':2,'OL-C04':2,'OL-C05':2,'OL-T01':2,'OL-T02':2,'OL-T03':2,'OL-T04':2,'OL-T05':2,'OL-F01':2,'OL-F02':1,'TT-BP01-002':2,'TT-BP01-004':2,'TT-BP01-005':1,'TT-BP01-009':1,'TT-BP01-008':1})
    }
  },
  trixie: {
    id:'trixie', name:'Trixie', faction:'ECLIPSE', icon:'🌘', color:'#14b8a6',
    district:'Eclipse Observatory', lore:'A shadowy research dome overlooking Kaldora where Team Eclipse weaponizes Graveyard recursion and attrition.',
    title:'Team Eclipse Tactician', personality:'Expert AI: Graveyard loops & layered attrition threats.',
    decks: {
      standard: expand({'EC-001':3,'EC-002':3,'EC-003':2,'EC-C01':1,'EC-C02':1,'EC-C03':1,'EC-C04':1,'EC-C05':1,'EC-T01':1,'EC-T02':1,'EC-T03':1,'EC-T04':1,'EC-T05':1,'EC-F01':1,'EC-F02':1}),
      advanced: expand({'EC-001':3,'EC-002':3,'EC-003':3,'EC-C01':2,'EC-C02':2,'EC-C03':1,'EC-C04':1,'EC-C05':1,'EC-T01':2,'EC-T02':1,'EC-T03':2,'EC-T04':1,'EC-T05':1,'EC-F01':1,'EC-F02':1,'TT-BP01-006':2,'TT-BP01-001':1,'TT-BP01-004':1,'TT-BP01-010':1}),
      expert:   expand({'EC-001':3,'EC-002':3,'EC-003':3,'EC-C01':2,'EC-C02':3,'EC-C03':2,'EC-C04':2,'EC-C05':2,'EC-T01':3,'EC-T02':2,'EC-T03':2,'EC-T04':2,'EC-T05':1,'EC-F01':2,'EC-F02':1,'TT-BP01-006':3,'TT-BP01-001':1,'TT-BP01-004':1,'TT-BP01-010':1,'TT-BP01-002':1})
    }
  },
  vance: {
    id:'vance', name:'Director Vance', faction:'VANCE', icon:'🎖️', color:'#ef4444',
    district:"Academy Spire — Vance's Base", lore:'The apex command tower of Kaldora Academy. Two-stage Final Exam Gauntlet: Last Exams (35) → Project Override (40).',
    title:'Kaldora Academy Director', personality:'Expert AI: Military Command Center + Project Override Rituals.',
    decks: { standard: VANCE_STAGE1_35, advanced: VANCE_STAGE2_40, expert: VANCE_EXPERT_40 }
  },
  zero_mirror: {
    id:'zero_mirror', name:'Squad Zero Mirror', faction:'ZERO', icon:'🛡️', color:'#a855f7',
    district:'Sector 8 — Rust-Lanes', lore:'Practice simulation against your own Founding Squad Zero formation.',
    title:'Training Spar', personality:'Balanced Squad Zero formation.',
    decks: {
      standard: expand({'TT-001':3,'TT-002':3,'TT-003':3,'TT-101':1,'TT-102':1,'TT-103':2,'TT-104':1,'TT-201':1,'TT-202':1,'TT-203':1,'TT-205':1,'TT-301':1,'TT-302':1}),
      advanced: expand({'TT-001':3,'TT-002':3,'TT-003':3,'TT-101':1,'TT-102':1,'TT-103':2,'TT-104':1,'TT-201':1,'TT-202':1,'TT-203':1,'TT-205':1,'TT-301':1,'TT-302':1}),
      expert:   expand({'TT-001':3,'TT-002':3,'TT-003':3,'TT-101':1,'TT-102':1,'TT-103':2,'TT-104':1,'TT-201':1,'TT-202':1,'TT-203':1,'TT-205':1,'TT-301':1,'TT-302':1})
    }
  }
};

const PLAYER_PRESETS = {
  ZERO20: [...OPERATORS.zero_mirror.decks.standard],
  BP01_24: expand({'TT-001':3,'TT-002':2,'TT-003':3,'TT-103':2,'TT-104':1,'TT-202':1,'TT-301':1,'TT-302':1,'TT-BP01-001':1,'TT-BP01-002':1,'TT-BP01-003':1,'TT-BP01-004':1,'TT-BP01-005':1,'TT-BP01-006':1,'TT-BP01-007':1,'TT-BP01-008':1,'TT-BP01-009':1,'TT-BP01-010':1}),
  ELITE20: [...OPERATORS.kade.decks.standard],
  RITUAL40: expand({
    'TT-001':3,'TT-002':3,'TT-003':3,'TT-004':3,'TT-005':2,'TT-006':2,
    'VAN-006':2,'VAN-204':2,'VAN-203':1,
    'TT-103':2,'TT-104':2,'TT-201':2,'TT-202':2,'TT-203':2,'TT-301':1,'TT-302':1,
    'TT-BP01-001':1,'TT-BP01-002':1,'TT-BP01-003':1,'TT-BP01-004':1,'TT-BP01-006':1,'TT-BP01-007':1,'TT-BP01-009':1
  })
};

const MAP_LOCATIONS = [
  { id:'sector8',  x:200, y:365, icon:'🛡️', name:'1. Sector 8 — Rust-Lanes', sub:'Squad Zero HQ & Duel Rotation', color:'#a855f7', go:()=>App.go('sector8') },
  { id:'kade',     x:440, y:350, icon:'💠', name:'2. Kaldora Proving Arena', sub:'Kade • Team Elite', color:'#06b6d4', go:()=>App.openDistrict('kade') },
  { id:'goro',     x:740, y:375, icon:'🔥', name:'3. Foundry District', sub:'Goro • Team Anvil', color:'#f97316', go:()=>App.openDistrict('goro') },
  { id:'roxy',     x:770, y:190, icon:'🏴‍☠️', name:'4. Scrap-Lane Alley', sub:'Roxy • Team Outlaws', color:'#ef4444', go:()=>App.openDistrict('roxy') },
  { id:'trixie',   x:515, y:160, icon:'🌘', name:'5. Eclipse Observatory', sub:'Trixie • Team Eclipse', color:'#14b8a6', go:()=>App.openDistrict('trixie') },
  { id:'spire',    x:500, y:62,  icon:'🎖️', name:"6. Academy Spire (Vance)", sub:'Final Exam Gauntlet (35→40)', color:'#ef4444', go:()=>App.go('spire'), boss:true },
  { id:'market',   x:200, y:205, icon:'🛒', name:"7. Neon Market (Graves)", sub:'BP01 & Secret Card Shop', color:'#eab308', go:()=>App.go('market') },
  { id:'kiosk',    x:335, y:265, icon:'🛠️', name:'8. Core Archive Kiosk', sub:'Deck Builder & Art Vault', color:'#7c3aed', go:()=>App.go('kiosk') },
  { id:'gate',     x:880, y:85,  icon:'🚪', name:'9. Arc One Story Gate', sub:'Book 2 / Season 2 Seal', color:'#eab308', go:()=>App.go('gate') }
];

/* ============================================================================
   4. PERSISTENT SAVE STATE
   ============================================================================ */
const Save = {
  KEY: 'tikiTanksCoreArchives_v321',
  d: null,
  defaults() {
    const col = {};
    ALL_CARD_IDS.forEach(id => col[id] = 0);
    PLAYER_PRESETS.ZERO20.forEach(id => col[id] = Math.min(3, (col[id]||0) + 1));
    LIVE_25_IDS.forEach(id => { if (col[id] < 1) col[id] = 1; });
    return {
      credits: 1500, wins: 0, losses: 0,
      defeated: [], gauntletStage: 0, freeBattle: false, sandbox: false,
      rotation: [], activeDeck: [...PLAYER_PRESETS.ZERO20], collection: col
    };
  },
  init() {
    try {
      const raw = JSON.parse(localStorage.getItem(this.KEY) || 'null');
      this.d = raw && raw.collection ? { ...this.defaults(), ...raw } : this.defaults();
    } catch(e) { this.d = this.defaults(); }
    this.syncHUD();
  },
  save() { try { localStorage.setItem(this.KEY, JSON.stringify(this.d)); } catch(e) {} this.syncHUD(); },
  addCard(id, qty = 1) { if (!CARDS[id]) return; this.d.collection[id] = (this.d.collection[id]||0) + qty; this.save(); },
  deckCap() { return (this.d.freeBattle || this.d.sandbox || this.d.gauntletStage === 1) ? 40 : 30; },
  deckMin() { return this.d.gauntletStage === 1 ? 40 : 20; },
  ritualsAllowed() { return this.d.freeBattle || this.d.sandbox || this.d.gauntletStage === 1; },
  vanceUnlocked() { return this.d.sandbox || this.d.freeBattle || ['kade','goro','roxy','trixie'].every(id => this.d.defeated.includes(id)); },
  opUnlocked(id) { return this.d.sandbox || (id === 'vance' ? this.d.freeBattle : this.d.defeated.includes(id)); },
  syncHUD() {
    document.getElementById('hud-credits').textContent = (this.d.credits || 0).toLocaleString();
    const sp = document.getElementById('story-pill');
    sp.classList.remove('inter','free');
    if (this.d.freeBattle || this.d.sandbox) { sp.textContent = 'FREE BATTLE · CAP 40'; sp.classList.add('free'); }
    else if (this.d.gauntletStage === 1) { sp.textContent = 'INTERMISSION · BUILD 40'; sp.classList.add('inter'); }
    else { sp.textContent = 'STORY · CAP 30'; }
  }
};

/* ============================================================================
   5. UI & CARD RENDERER
   ============================================================================ */
const UI = {
  t: null, locked: false,
  toast(msg) {
    const el = document.getElementById('toast'); el.textContent = msg; el.classList.add('show');
    clearTimeout(this.t); this.t = setTimeout(() => el.classList.remove('show'), 2600);
  },
  openModal(title, html, locked = false) {
    this.locked = locked;
    document.getElementById('modal-title').textContent = title;
    document.getElementById('modal-body').innerHTML = html;
    document.getElementById('modal-close').style.display = locked ? 'none' : 'inline-flex';
    document.getElementById('modal-bg').classList.add('open');
  },
  closeModal() { this.locked = false; document.getElementById('modal-bg').classList.remove('open'); }
};

function cardSVG(c, color) {
  if (c.type === 'Core') return `<svg class="ca-svg" viewBox="0 0 80 80"><polygon points="40,6 70,24 64,62 40,74 16,62 10,24" fill="#141420" stroke="${color}" stroke-width="3"/><polygon points="40,18 58,30 52,54 28,54 22,30" fill="${color}" opacity="0.32"/><circle cx="40" cy="40" r="9" fill="${color}" stroke="#fff" stroke-width="2"/></svg>`;
  if (c.type === 'Field') return `<svg class="ca-svg" viewBox="0 0 80 80"><circle cx="40" cy="40" r="28" fill="${color}" opacity="0.18" stroke="${color}" stroke-width="2.5"/><ellipse cx="40" cy="40" rx="28" ry="10" fill="none" stroke="#fff" stroke-width="1.6"/></svg>`;
  return `<svg class="ca-svg" viewBox="0 0 80 80"><polygon points="40,8 72,40 40,72 8,40" fill="${color}" opacity="0.22" stroke="${color}" stroke-width="2.5"/><circle cx="40" cy="40" r="11" fill="none" stroke="#fff" stroke-width="2"/></svg>`;
}

function renderCard(cardId, opts = {}) {
  const c = CARDS[cardId]; if (!c) return '';
  const fac = FACTIONS[c.faction] || FACTIONS.UNIVERSAL;
  const cls = ['card', opts.sz ? `sz-${opts.sz}` : '', opts.defPos ? 'def-pos' : '', opts.unowned ? 'unowned' : '', opts.foil ? 'foil' : ''].filter(Boolean).join(' ');
  if (opts.faceDown) {
    return `<div class="${cls}" style="--c-accent:#7c3aed" ${opts.attrs||''}><div class="card-back"><div style="font-weight:900;color:var(--gold);font-size:12px">TT</div><div style="font-size:6.5px;color:var(--cyan)">SET</div></div></div>`;
  }
  const hasLive = LIVE_25_SET.has(cardId);
  const atk = opts.atk !== undefined ? opts.atk : c.atk;
  const def = opts.def !== undefined ? opts.def : c.def;
  const mod = c.type === 'Core' && (atk !== c.atk || def !== c.def);
  const costTxt = c.sac ? `${c.cost}E/${c.sac}S` : `${c.cost}E`;
  return `<div class="${cls}" style="--c-accent:${fac.color}" ${opts.attrs||''}>
    ${hasLive ? `<img class="card-img" src="${ART_PRIMARY}${cardId}.jpg" alt="${c.name}" referrerpolicy="no-referrer" loading="eager" onload="ArtTracker.onLoad('${cardId}')" onerror="ArtTracker.onError(this,'${cardId}')">` : ''}
    <div class="card-art" style="display:${hasLive?'none':'flex'}">
      <div class="ca-top"><span>${c.type.slice(0,6).toUpperCase()}</span><span class="ca-en">${costTxt}</span></div>
      <div class="ca-mid">${cardSVG(c, fac.color)}<div class="ca-op">${fac.icon} ${c.subtype||fac.name}</div></div>
      <div class="ca-bot">
        <div class="ca-name">${c.name}</div>
        ${c.type === 'Core' ? `<div class="ca-stats"><span style="color:var(--gold)">${atk}</span><span style="color:var(--cyan)">${def}</span></div>` : `<div class="ca-sub">${c.rarity||'C'} • ${c.type}</div>`}
      </div>
    </div>
    ${opts.badges ? `<div class="card-badges">${opts.badges}</div>` : ''}
    ${mod ? `<div class="stat-pill">${atk}/${def}</div>` : ''}
  </div>`;
}

/* ============================================================================
   6. OVERWORLD MAP & ALL 9 LOCATIONS
   ============================================================================ */
const Overworld = {
  render() {
    const svg = document.getElementById('kaldora-svg');
    const links = [
      ['sector8','kade'],['kade','goro'],['goro','roxy'],['roxy','trixie'],
      ['trixie','spire'],['spire','gate'],['sector8','market'],['market','kiosk'],
      ['kiosk','kade'],['kiosk','trixie']
    ];
    const byId = Object.fromEntries(MAP_LOCATIONS.map(l => [l.id, l]));
    let html = `<defs>
      <pattern id="grid" width="40" height="40" patternUnits="userSpaceOnUse">
        <path d="M 40 0 L 0 0 0 40" fill="none" stroke="rgba(124,58,237,0.14)" stroke-width="1"/>
      </pattern>
    </defs><rect width="1000" height="500" fill="url(#grid)"/>`;
    links.forEach(([a, b]) => {
      const p1 = byId[a], p2 = byId[b];
      html += `<line x1="${p1.x}" y1="${p1.y}" x2="${p2.x}" y2="${p2.y}" stroke="rgba(6,182,212,0.32)" stroke-width="2.5" stroke-dasharray="6 5"/>`;
    });
    MAP_LOCATIONS.forEach(loc => {
      const done = (['kade','goro','roxy','trixie'].includes(loc.id) && Save.d.defeated.includes(loc.id)) || (loc.id==='spire' && Save.d.freeBattle);
      html += `<g class="map-node" onclick="Overworld.click('${loc.id}')">
        <circle class="map-ring" cx="${loc.x}" cy="${loc.y}" r="${loc.boss?30:24}" fill="none" stroke="${loc.color}" stroke-width="2" opacity="0.55"/>
        <circle cx="${loc.x}" cy="${loc.y}" r="${loc.boss?24:19}" fill="#141422" stroke="${done?'#10b981':loc.color}" stroke-width="2.5"/>
        <text x="${loc.x}" y="${loc.y+6}" text-anchor="middle" font-size="17">${loc.icon}</text>
        <rect x="${loc.x-78}" y="${loc.y+25}" width="156" height="20" rx="6" fill="rgba(14,14,22,0.9)" stroke="${loc.color}" stroke-width="1"/>
        <text x="${loc.x}" y="${loc.y+38}" text-anchor="middle" fill="#fff" font-size="9.5" font-weight="900">${loc.name}</text>
      </g>`;
    });
    svg.innerHTML = html;

    const badges = Save.d.defeated.length + (Save.d.freeBattle ? 1 : 0);
    document.getElementById('ow-badges-cnt').textContent = `Badges: ${badges}/5`;
    document.getElementById('ow-loc-grid').innerHTML = MAP_LOCATIONS.map(loc => {
      const done = (['kade','goro','roxy','trixie'].includes(loc.id) && Save.d.defeated.includes(loc.id)) || (loc.id==='spire' && Save.d.freeBattle);
      return `<div class="loc-card ${done?'cleared':''} ${loc.boss?'boss':''}" onclick="Overworld.click('${loc.id}')">
        <div style="display:flex;justify-content:space-between;align-items:center">
          <strong style="color:${loc.color};font-size:12px">${loc.icon} ${loc.name}</strong>
          ${done ? '<span class="pill" style="border-color:var(--emerald);color:#6ee7b7">✓</span>' : ''}
        </div>
        <div style="font-size:10.5px;color:var(--silver-dim)">${loc.sub}</div>
      </div>`;
    }).join('');
  },
  click(id) {
    const loc = MAP_LOCATIONS.find(l => l.id === id);
    if (loc) loc.go();
  }
};

const Sector8 = {
  tab: 'rot',
  setTab(t) { this.tab = t; this.render(); },
  cycleRotation() {
    const pool = ['kade','goro','roxy','trixie','vance'].filter(id => Save.opUnlocked(id));
    if (!pool.length) { Save.d.rotation = []; Save.save(); this.render(); return; }
    Save.d.rotation = [...pool].sort(() => Math.random() - 0.5).slice(0, Math.min(3, pool.length));
    Save.save(); this.render();
  },
  render() {
    document.getElementById('s8-tab-rot').classList.toggle('active', this.tab === 'rot');
    document.getElementById('s8-tab-ros').classList.toggle('active', this.tab === 'ros');
    document.getElementById('s8-stats').innerHTML = `<strong>Active Deck:</strong> ${Save.d.activeDeck.length} cards (Cap ${Save.deckMin()}–${Save.deckCap()}) · <strong>Record:</strong> ${Save.d.wins}W–${Save.d.losses}L · <strong>Crowns:</strong> ${Save.d.credits.toLocaleString()} Cr`;
    const badgeIds = ['kade','goro','roxy','trixie','vance'];
    document.getElementById('s8-badges').innerHTML = badgeIds.map(id => {
      const op = OPERATORS[id], won = id === 'vance' ? Save.d.freeBattle : Save.d.defeated.includes(id);
      return `<span class="story-badge ${won?'won':''}">${op.icon} ${op.name} ${won?'✓':''}</span>`;
    }).join('');

    const body = document.getElementById('s8-body');
    if (this.tab === 'rot') {
      const unl = ['kade','goro','roxy','trixie','vance'].filter(id => Save.opUnlocked(id));
      if (!Save.d.rotation.length && unl.length) Save.d.rotation = unl.slice(0, Math.min(3, unl.length));
      body.innerHTML = Save.d.rotation.length ? Save.d.rotation.map(id => this.renderOpCard(OPERATORS[id])).join('') :
        `<div style="font-size:12px;color:var(--silver-dim)">Defeat Kade in the Kaldora Proving Arena to begin populating the Operator Duel Rotation Board (zero random NPCs).</div>`;
    } else {
      body.innerHTML = ['kade','goro','roxy','trixie','vance'].map(id => this.renderOpCard(OPERATORS[id])).join('');
    }
  },
  renderOpCard(op) {
    const unl = Save.opUnlocked(op.id);
    return `<div class="op-card ${op.id==='vance'?'vance':''}">
      <div style="display:flex;justify-content:space-between;align-items:center">
        <strong style="color:${op.color};font-size:13px">${op.icon} ${op.name}</strong>
        <span class="pill" style="color:${unl?'#6ee7b7':'var(--silver-dim)'}">${unl?'UNLOCKED':'LOCKED'}</span>
      </div>
      <div style="font-size:10.5px;color:var(--silver-dim)">${op.title} — ${op.personality}</div>
      <div class="op-tiers">
        <button class="btn btn-sm" ${unl?'':'disabled'} onclick="Duel.launch('${op.id}','standard',false)">STD (${op.decks.standard.length})<br>250 Cr</button>
        <button class="btn btn-sm btn-cyan" ${unl?'':'disabled'} onclick="Duel.launch('${op.id}','advanced',false)">ADV (${op.decks.advanced.length})<br>450 Cr</button>
        <button class="btn btn-sm btn-purple" ${unl?'':'disabled'} onclick="Duel.launch('${op.id}','expert',false)">EXP (${op.decks.expert.length})<br>750 Cr</button>
      </div>
    </div>`;
  }
};

const Spire = {
  render() {
    const unl = Save.vanceUnlocked();
    const inter = Save.d.gauntletStage === 1 && !Save.d.freeBattle;
    const deckLen = Save.d.activeDeck.length;
    document.getElementById('spire-body').innerHTML = `
      <div class="panel" style="border-color:var(--crimson);background:linear-gradient(135deg,rgba(239,68,68,0.16),#18181f 55%,rgba(81,34,138,0.22))">
        <div class="panel-title">
          <span style="color:#fca5a5">🎖️ ACADEMY SPIRE — DIRECTOR VANCE'S FINAL EXAM GAUNTLET</span>
          <button class="btn btn-sm" onclick="App.go('overworld')">🗺️ BACK TO MAP</button>
        </div>
        <p style="font-size:12px;color:#e5e7eb;line-height:1.5;margin-bottom:10px">
          <strong>Forbidden Memories–Style Back-to-Back Gauntlet:</strong> Defeat Director Vance's <strong>Stage 1 (35-card The Last Exams, Rituals locked)</strong>, then immediately construct a <strong>40-card deck</strong> and defeat <strong>Stage 2 (40-card Project Override / Null-Vanguard)</strong>. Losing Stage 2 resets the entire run to Stage 1 until Arc One is cleared!
        </p>
        <div style="display:flex;gap:8px;flex-wrap:wrap;align-items:center">
          ${inter ? `
            <button class="btn btn-gold" onclick="Spire.autoBuild40()">⚡ AUTO-BUILD 40-CARD GAUNTLET DECK</button>
            <button class="btn btn-cyan" onclick="App.go('kiosk','decks')">🛠️ DECK BUILDER (${deckLen}/40)</button>
            <button class="btn btn-crimson" ${deckLen===40?'':'disabled'} onclick="Duel.launch('vance','advanced',true,2)">🔥 LAUNCH STAGE 2: PROJECT OVERRIDE (40)</button>
          ` : `
            <button class="btn btn-crimson" ${unl?'':'disabled'} onclick="Duel.launch('vance','standard',true,1)">🔥 LAUNCH STAGE 1: THE LAST EXAMS (35)</button>
            ${!unl ? `<span style="font-size:11px;color:var(--silver-dim)">Defeat Kade, Goro, Roxy, and Trixie in Story Mode (or enable Sandbox in ⚙️ Settings).</span>` : ''}
          `}
          <button class="btn btn-sm btn-purple" onclick="App.go('market','secret')">🔐 SECRET CARD SHOP</button>
        </div>
      </div>
      <div class="panel">
        <div class="panel-title"><span>🎖️ POST-STORY VANCE REMATCH ROSTER</span><span class="pill">${Save.d.freeBattle||Save.d.sandbox?'UNLOCKED':'CLEAR GAUNTLET TO UNLOCK'}</span></div>
        ${Sector8.renderOpCard(OPERATORS.vance)}
      </div>
    `;
  },
  autoBuild40() {
    PLAYER_PRESETS.RITUAL40.forEach(id => {
      const need = PLAYER_PRESETS.RITUAL40.filter(x => x === id).length;
      if ((Save.d.collection[id]||0) < need) Save.d.collection[id] = need;
    });
    Save.d.activeDeck = [...PLAYER_PRESETS.RITUAL40];
    Save.save(); UI.toast('⚡ Auto-built 40-Card Gauntlet Deck with Project Override & Null-Vanguard!');
    this.render(); DeckMgr.render();
  }
};

const Gate = {
  render() {
    const caps = ['kade','goro','roxy','trixie'];
    document.getElementById('gate-body').innerHTML = `
      <div class="panel" style="border-color:var(--gold)">
        <div class="panel-title"><span>🚪 ARC ONE STORY GATE — CAMPAIGN COMPLETION</span><button class="btn btn-sm" onclick="App.go('overworld')">🗺️ MAP</button></div>
        <div class="badge-strip" style="margin-bottom:12px">
          ${caps.map(id => `<span class="story-badge ${Save.d.defeated.includes(id)?'won':''}">${OPERATORS[id].icon} ${OPERATORS[id].name} ${Save.d.defeated.includes(id)?'✓ CLEARED':'PENDING'}</span>`).join('')}
          <span class="story-badge ${Save.d.freeBattle?'won':''}">🎖️ Director Vance Final Exam ${Save.d.freeBattle?'✓ CLEARED':'PENDING'}</span>
        </div>
        <div style="background:#12121a;border:1.5px dashed var(--crimson);border-radius:12px;padding:14px">
          <strong style="color:#fca5a5;font-size:14px">🔒 BOOK 2 / SEASON 2 SEALED GATE</strong>
          <p style="font-size:12px;color:var(--silver);margin-top:6px;line-height:1.5">
            Reserved for the Season 2 Expansion: <strong>New Operators &amp; Archetypes</strong>, the <strong>Synchro / Fusion Deck Upgrade</strong>, and activation of the sealed <strong>Boss Zone</strong> on the Mirrored Battlefield.
          </p>
        </div>
      </div>
    `;
  }
};

/* ============================================================================
   7. NEON MARKET (VAL GRAVES' BP01 + SECRET CARD SHOP + PACK PREVIEW)
   ============================================================================ */
const Market = {
  tab: 'main', pulls: [], flipped: 0,
  setTab(t) { this.tab = t; this.render(); },
  packs() {
    const secret = Save.d.freeBattle || Save.d.sandbox;
    return [
      { id:'BP01', tab:'main', name:'BP01: Kaldora: Pride & Prejudice', cost:1000, locked:false, desc:'5 Cards per Pack. Features all 10 verified Universal BP01 cards (0 EN) with holographic flip-reveal.', pool: BP01_IDS },
      { id:'OVERRIDE', tab:'secret', name:'Project Override Secret Pack', cost:1200, locked:!secret, desc:'5 Cards per Pack. Military Cores, Military Counters/Supports, Military Command Center, Project Override, APEX Authorization & Null-Vanguard.', pool: ALL_CARD_IDS.filter(id => CARDS[id].faction === 'VANCE') },
      { id:'ELITE_SEC', tab:'secret', name:'Team Elite Secret Pack', cost:1200, locked:!secret, desc:'5 Cards per Pack. Team Elite archetype Cores, Counters, Supports, Fields & Kaldora\'s Pride.', pool: [...ALL_CARD_IDS.filter(id => CARDS[id].faction === 'ELITE'), 'TT-BP01-003', 'TT-BP01-004'] }
    ];
  },
  render() {
    document.getElementById('mk-tab-main').classList.toggle('active', this.tab === 'main');
    document.getElementById('mk-tab-secret').classList.toggle('active', this.tab === 'secret');
    const list = this.packs().filter(p => p.tab === this.tab);
    document.getElementById('market-packs').innerHTML = list.map(p => p.locked ? `
      <div class="panel" style="border-color:rgba(239,68,68,0.45);opacity:0.8">
        <div class="panel-title" style="color:#fca5a5"><span>🔒 ${p.name}</span><span>👑 ${p.cost} Cr</span></div>
        <p style="font-size:12px;color:var(--silver-dim)">${p.desc}<br><br><em>Clear Director Vance's Final Exam Gauntlet (or enable Sandbox in ⚙️ Settings) to unlock.</em></p>
      </div>` : `
      <div class="panel" style="border-color:var(--purple-hi)">
        <div class="panel-title"><span>💎 ${p.name}</span><span class="pill gold">👑 ${p.cost} Cr</span></div>
        <p style="font-size:12px;color:var(--silver);margin-bottom:12px">${p.desc}</p>
        <div style="display:flex;gap:8px;flex-wrap:wrap">
          <button class="btn btn-gold" onclick="Market.buy('${p.id}')">🔥 BUY 5-CARD PACK (${p.cost} Cr)</button>
          <button class="btn btn-cyan" onclick="Market.preview('${p.id}')">👁️ PACK PREVIEW</button>
        </div>
      </div>`).join('');
  },
  preview(id) {
    const p = this.packs().find(x => x.id === id); if (!p) return;
    UI.openModal(`PACK PREVIEW — ${p.name}`, `
      <p style="font-size:11.5px;color:var(--cyan);margin-bottom:10px">Drop Rates: Common 60% • Rare 25% • Super Rare 12% • Ultra Rare 3% (${p.pool.length} cards in pool)</p>
      <div style="display:flex;flex-wrap:wrap;gap:8px;justify-content:center">${p.pool.map(cid => renderCard(cid, { attrs:`onclick="Binder.detail('${cid}')"` })).join('')}</div>
    `);
  },
  buy(id) {
    const p = this.packs().find(x => x.id === id); if (!p || p.locked) return;
    if (Save.d.credits < p.cost) { UI.toast('Not enough Kaldoran Crowns! (Use ⚙️ +3,000 Test Crowns)'); return; }
    Save.d.credits -= p.cost; Save.save();
    this.pulls = []; this.flipped = 0;
    for (let i = 0; i < 5; i++) {
      const cid = p.pool[Math.floor(Math.random() * p.pool.length)];
      Save.addCard(cid, 1); this.pulls.push({ cid, flipped: false });
    }
    document.getElementById('pack-name').textContent = p.name;
    document.getElementById('pack-s1').style.display = 'flex';
    document.getElementById('pack-s2').style.display = 'none';
    document.getElementById('pack-overlay').classList.add('open');
  },
  ripOpen() { document.getElementById('pack-s1').style.display = 'none'; document.getElementById('pack-s2').style.display = 'flex'; this.renderPulls(); },
  renderPulls() {
    document.getElementById('pack-cnt').textContent = `${this.flipped} / ${this.pulls.length} REVEALED`;
    document.getElementById('pack-grid').innerHTML = this.pulls.map((p, i) => `
      <div class="flip-slot ${p.flipped?'flipped':''}" onclick="Market.flip(${i})">
        <div class="flip-inner">
          <div class="flip-face card-back" style="border:2px solid var(--gold)"><div style="font-size:20px">👑</div><div style="font-size:10px;color:var(--gold);font-weight:900">#${i+1}</div></div>
          <div class="flip-face flip-front">${renderCard(p.cid, { foil:true })}</div>
        </div>
      </div>`).join('');
  },
  flip(i) { if (!this.pulls[i].flipped) { this.pulls[i].flipped = true; this.flipped++; this.renderPulls(); } else Binder.detail(this.pulls[i].cid); },
  flipAll() { this.pulls.forEach(p => p.flipped = true); this.flipped = this.pulls.length; this.renderPulls(); },
  closePack() { document.getElementById('pack-overlay').classList.remove('open'); Binder.render(); DeckMgr.render(); }
};

/* ============================================================================
   8. CORE ARCHIVE KIOSK (DECK BUILDER & CARD BINDER)
   ============================================================================ */
const Kiosk = {
  tab: 'decks',
  setTab(t) {
    this.tab = t;
    document.getElementById('kk-tab-decks').classList.toggle('active', t === 'decks');
    document.getElementById('kk-tab-binder').classList.toggle('active', t === 'binder');
    document.getElementById('kiosk-decks').style.display = t === 'decks' ? 'block' : 'none';
    document.getElementById('kiosk-binder').style.display = t === 'binder' ? 'block' : 'none';
    if (t === 'decks') DeckMgr.render(); else Binder.render();
  }
};

const Binder = {
  filter: 'LIVE25',
  chips: [
    { k:'ALL', lbl:'All' },
    { k:'LIVE25', lbl:'✨ 25 Live Art' },
    { k:'BP01', lbl:'📦 BP01 Verified (10)' },
    { k:'VANCE', lbl:'⚔️ Vance Military & Ritual' },
    { k:'ZERO', lbl:'Squad Zero' },
    { k:'ELITE', lbl:'Team Elite' },
    { k:'ANVIL', lbl:'Team Anvil' },
    { k:'OUTLAWS', lbl:'Team Outlaws' },
    { k:'ECLIPSE', lbl:'Team Eclipse' }
  ],
  setFilter(k) { this.filter = k; this.render(); },
  render() {
    document.getElementById('binder-chips').innerHTML = this.chips.map(ch =>
      `<button class="chip ${this.filter===ch.k?'active':''}" onclick="Binder.setFilter('${ch.k}')">${ch.lbl}</button>`
    ).join('');
    const owned = ALL_CARD_IDS.filter(id => (Save.d.collection[id]||0) > 0).length;
    document.getElementById('binder-stat').textContent = `Owned: ${owned}/${ALL_CARD_IDS.length}`;
    const list = ALL_CARD_IDS.filter(id => {
      const c = CARDS[id];
      if (this.filter === 'ALL') return true;
      if (this.filter === 'LIVE25') return LIVE_25_SET.has(id);
      if (this.filter === 'BP01') return !!c.bp01;
      return c.faction === this.filter;
    });
    document.getElementById('binder-page').innerHTML = list.map(id => {
      const c = CARDS[id], ow = Save.d.collection[id] || 0;
      return `<div class="binder-cell" onclick="Binder.detail('${id}')">
        ${renderCard(id, { sz:'binder', unowned: ow <= 0 })}
        <div style="text-align:center;font-size:10.5px;font-weight:900;color:#fff">${c.name}</div>
        <div style="font-size:9.5px;color:${ow>0?'var(--emerald)':'var(--silver-dim)'}">${ow>0?`Owned ×${ow}`:'Unowned'} • ${c.id}</div>
      </div>`;
    }).join('');
  },
  detail(id) {
    const c = CARDS[id], ow = Save.d.collection[id] || 0;
    UI.openModal(`${c.name} (${c.id})`, `
      <div style="display:flex;gap:14px;flex-wrap:wrap">
        ${renderCard(id, { sz:'lg', foil:true })}
        <div style="flex:1;min-width:210px;display:flex;flex-direction:column;gap:8px">
          <div style="font-size:11px;color:var(--cyan)">${FACTIONS[c.faction].name} • ${c.type}${c.subtype?' / '+c.subtype:''} • Cost: ${c.cost} EN${c.sac?` · ${c.sac} Sacrifice(s)`:''} • Owned: ×${ow}</div>
          ${c.type==='Core'?`<div style="font-family:var(--mono);font-size:13.5px;font-weight:900"><span style="color:var(--gold)">ATK ${c.atk}</span> | <span style="color:var(--cyan)">DEF ${c.def}</span></div>`:''}
          <div style="background:#101018;border:1px solid var(--border);border-radius:8px;padding:10px;font-size:12px;line-height:1.45;color:#fff">${c.desc}</div>
        </div>
      </div>
    `);
  }
};

const DeckMgr = {
  working: [],
  render() {
    if (!this.working.length) this.working = [...Save.d.activeDeck];
    const cap = Save.deckCap(), min = Save.deckMin(), ok = this.working.length >= min && this.working.length <= cap;
    document.getElementById('db-cap-lbl').textContent = `CAP ${min}–${cap} (${Save.d.freeBattle||Save.d.sandbox?'FREE BATTLE':Save.d.gauntletStage===1?'GAUNTLET INTERMISSION':'STORY MODE'})`;
    const st = document.getElementById('db-status');
    st.textContent = `${this.working.length} / ${cap} — ${ok?'LEGAL':`NEED ${min}–${cap}`}`;
    st.style.color = ok ? 'var(--emerald)' : 'var(--crimson)';
    const cnt = t => this.working.filter(id => CARDS[id].type === t).length;
    document.getElementById('db-breakdown').textContent = `Cores: ${cnt('Core')} · Counters: ${cnt('Counter')} · Tact Supports: ${cnt('Tact Support')} · Fields: ${cnt('Field')}`;
    document.getElementById('btn-preset-40').disabled = !Save.ritualsAllowed();
    document.getElementById('db-active').innerHTML = this.working.map((id, i) => renderCard(id, { attrs:`onclick="DeckMgr.remove(${i})"` })).join('');
    document.getElementById('db-pool').innerHTML = ALL_CARD_IDS.filter(id => (Save.d.collection[id]||0) > 0 && (!CARDS[id].ritual || Save.ritualsAllowed())).map(id => {
      const inD = this.working.filter(x => x === id).length, max = Math.min(3, Save.d.collection[id]);
      return `<div>${renderCard(id, { attrs:`onclick="DeckMgr.add('${id}')"` })}<div style="text-align:center;font-size:9.5px;color:var(--cyan);font-weight:800">${inD}/${max}</div></div>`;
    }).join('');
  },
  loadPreset(k) {
    const list = PLAYER_PRESETS[k]; if (!list) return;
    list.forEach(id => { const need = list.filter(x => x === id).length; if ((Save.d.collection[id]||0) < need) Save.d.collection[id] = need; });
    this.working = [...list]; Save.d.activeDeck = [...list]; Save.save(); this.render(); UI.toast(`Loaded preset (${list.length} cards)!`);
  },
  add(id) {
    if (this.working.length >= Save.deckCap()) { UI.toast(`Deck cap is ${Save.deckCap()}!`); return; }
    if (this.working.filter(x => x === id).length >= Math.min(3, Save.d.collection[id]||0)) { UI.toast('Max 3 copies reached!'); return; }
    this.working.push(id); this.render();
  },
  remove(i) { this.working.splice(i, 1); this.render(); },
  saveDeck() {
    const cap = Save.deckCap(), min = Save.deckMin();
    if (this.working.length < min || this.working.length > cap) { UI.toast(`Deck must be ${min}–${cap} cards!`); return; }
    Save.d.activeDeck = [...this.working]; Save.save(); UI.toast('Active Deck saved!');
  }
};

/* ============================================================================
   9. MIRRORED BATTLEFIELD v2.0 DUEL ENGINE
   ============================================================================ */
const Duel = {
  s: null, uid: 1, targetMode: null, respTimer: null, respRes: null, respData: null,

  mkInst(cardId, owner) {
    return {
      uid: this.uid++, cardId, owner, controller: owner, pos: 'ATK', faceDown: false,
      deployedTurn: 0, turnSet: 0, destroyedTurn: -1, hasAttacked: false, cannotAttackUntilTurn: 0,
      atkMod: 0, defMod: 0, permAtkMod: 0, negatedUntilEnd: false,
      optUsed: false, opt2Used: false, suppressionSourceUid: null,
      reassignmentTracked: false, noRecoveryByUid: null
    };
  },
  shuffle(a) { const r=[...a]; for(let i=r.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[r[i],r[j]]=[r[j],r[i]];} return r; },

  launch(opId, tier, isGauntlet = false, gauntletStage = 0) {
    const cap = Save.deckCap(), min = Save.deckMin();
    if (Save.d.activeDeck.length < min || Save.d.activeDeck.length > cap) {
      UI.toast(`Active deck must be ${min}–${cap} cards (currently ${Save.d.activeDeck.length})!`);
      App.go('kiosk','decks'); return;
    }
    this.clearResp(); this.cancelTarget(true);
    const op = OPERATORS[opId], oppDeck = [...op.decks[tier]];
    const mkP = (side, name, deckIds) => ({
      side, name, vit: 8000, en: 1, deployed: false,
      gravesLessonUsed: false, energyDrainUsed: false, wardsWatching: false,
      deck: this.shuffle(deckIds).map(id => this.mkInst(id, side)),
      hand: [], front: [null,null,null,null], back: [null,null,null,null],
      gy: [], banish: [], lockedZones: {}
    });
    this.s = {
      over: false, turn: 1, active: 'plr', phase: 'MAIN PHASE',
      opId, tier, isGauntlet, gauntletStage, sharedField: null, gyLocked: false,
      plr: mkP('plr', 'YOU', Save.d.activeDeck),
      opp: mkP('opp', `${op.name} (${tier.toUpperCase()})`, oppDeck)
    };
    for (let i = 0; i < 5; i++) { this.draw('plr', true); this.draw('opp', true); }
    document.getElementById('duel-empty').style.display = 'none';
    document.getElementById('duel-active').style.display = 'grid';
    document.getElementById('duel-log').innerHTML = '';
    App.go('duel');
    this.log(`Duel started vs ${op.name} [${tier.toUpperCase()} · ${oppDeck.length} cards]. Turn 1 skips Battle Phase.`, 'sys');
    this.render();
  },

  forfeit() { if (this.s && !this.s.over) this.finish('opp'); },
  toggleLog() { document.getElementById('duel-active').classList.toggle('log-off'); },
  log(msg, cls = '') {
    const f = document.getElementById('duel-log'); if (!f) return;
    const d = document.createElement('div'); d.className = `log-item ${cls}`; d.textContent = `[T${this.s?.turn||1}] ${msg}`; f.prepend(d);
  },
  popDmg(txt) {
    const col = document.getElementById('arena-col'); if (!col) return;
    const el = document.createElement('div'); el.className = 'dmg-pop'; el.textContent = txt;
    col.appendChild(el); setTimeout(() => el.remove(), 920);
  },
  draw(side, silent = false) {
    const p = this.s[side]; if (!p.deck.length) return null;
    const c = p.deck.pop(); p.hand.push(c);
    if (!silent) this.log(`${p.name} drew 1 card.`, 'sys');
    return c;
  },
  addEn(side, amt) { const p = this.s[side]; p.en = Math.max(0, Math.min(10, p.en + amt)); },
  damage(side, amt, tag = '') {
    if (amt <= 0 || this.s.over) return;
    const p = this.s[side]; p.vit = Math.max(0, p.vit - amt);
    this.popDmg(`-${amt}`);
    this.log(`${p.name} takes ${amt} damage ${tag} (${p.vit} VIT).`, 'dmg');
    if (p.vit <= 0) this.finish(side === 'opp' ? 'plr' : 'opp');
  },

  sendToGY(ownerSide, inst, wasDestroyed = false) {
    inst.faceDown = false; inst.atkMod = 0; inst.defMod = 0; inst.permAtkMod = 0;
    inst.negatedUntilEnd = false; inst.suppressionSourceUid = null;
    if (wasDestroyed) inst.destroyedTurn = this.s.turn;
    this.s[ownerSide].gy.push(inst);
    const oppSide = ownerSide === 'plr' ? 'opp' : 'plr';
    if (this.s[oppSide].back.some(b => b && !b.faceDown && b.cardId === 'AN-T01')) this.damage(ownerSide, 200, '[Furnace Ignition]');
  },
  banishCard(ownerSide, inst, noRecoveryUid = null) {
    inst.faceDown = false; inst.atkMod = 0; inst.defMod = 0; inst.permAtkMod = 0;
    inst.negatedUntilEnd = false; inst.suppressionSourceUid = null;
    inst.noRecoveryByUid = noRecoveryUid;
    this.s[ownerSide].banish.push(inst);
    this.log(`${CARDS[inst.cardId].name} banished -> ${this.s[ownerSide].name} Banish Zone${noRecoveryUid?' [NO RECOVERY]':''}.`, 'eff');
  },
  isNoRecoveryActive(inst) {
    if (!inst.noRecoveryByUid) return false;
    return ['plr','opp'].some(s => this.s[s].front.some(f => f && !f.faceDown && f.uid === inst.noRecoveryByUid));
  },
  onCoreLeave(side, inst) {
    const opp = this.s[side === 'plr' ? 'opp' : 'plr'];
    Object.keys(opp.lockedZones).forEach(z => { if (opp.lockedZones[z] === inst.uid) { delete opp.lockedZones[z]; this.log(`Execution Zone F${Number(z)+1} unlocked!`, 'sys'); } });
    opp.front.forEach(c => { if (c && c.suppressionSourceUid === inst.uid) c.suppressionSourceUid = null; });
  },
  triggerReassignmentDraw(side, recoveredInst) {
    if (!recoveredInst.reassignmentTracked) return;
    recoveredInst.reassignmentTracked = false;
    if (this.s[side].back.some(b => b && !b.faceDown && b.cardId === 'VAN-202')) {
      this.draw(side); this.log(`[CLASSIFIED REASSIGNMENT] Banished ${CARDS[recoveredInst.cardId].name} recovered -> Draw 1!`, 'eff');
    }
  },

  getStats(side, inst) {
    if (!inst) return { atk: 0, def: 0 };
    const c = CARDS[inst.cardId], p = this.s[side];
    let atk = (c.atk || 0) + inst.atkMod + inst.permAtkMod, def = (c.def || 0) + inst.defMod;
    if (!inst.negatedUntilEnd) {
      if (c.id === 'TT-001') atk += p.front.filter(x => x && !x.faceDown && x.uid !== inst.uid && CARDS[x.cardId].faction === 'ZERO').length * 400;
      if (c.id === 'VAN-003' && p.front.some(x => x && !x.faceDown && x.cardId === 'VAN-002')) atk += 300;
      const fid = this.s.sharedField?.inst.cardId;
      if (fid === 'VAN-301' && c.military) { atk += 300; def += 300; }
      if (fid === 'TT-301' && c.faction === 'ZERO') { atk += 200; def += 200; }
      if (fid === 'TT-302' && c.faction === 'ZERO') { atk += 300; def += 300; }
      if (fid === 'TT-303' && c.faction === 'ELITE') { atk += 300; def += 300; }
      if (fid === 'TT-304' && c.faction === 'ELITE') atk += 200;
      if (fid === 'AN-F01' && c.faction === 'ANVIL') { atk += 200; def += 300; }
      if (fid === 'AN-F02' && c.faction === 'ANVIL') atk += 300;
      if (fid === 'OL-F01' && c.faction === 'OUTLAWS') atk += 300;
      if (fid === 'OL-F02' && c.faction === 'OUTLAWS') { atk += 200; def += 200; }
      if (fid === 'EC-F01' && c.faction === 'ECLIPSE') { atk += 200; def += 200; }
      if (fid === 'EC-F02' && c.faction === 'ECLIPSE') atk += 300;
    }
    return { atk: Math.max(0, atk), def: Math.max(0, def) };
  },
  findOpenSlot(side) {
    const p = this.s[side];
    for (let i = 0; i < 4; i++) { if (!p.front[i] && !p.lockedZones[i]) return i; }
    return -1;
  },
  async destroyCore(side, idx, banishedByUid = null) {
    const p = this.s[side], inst = p.front[idx]; if (!inst) return false;
    const c = CARDS[inst.cardId];
    if (this.s.sharedField?.inst.cardId === 'TT-302' && c.faction === 'ZERO' && !this.s.sharedField.optUsed) {
      this.s.sharedField.optUsed = true; this.log(`[LAST STAND] Protected ${c.name} from destruction!`, 'eff'); return false;
    }
    p.front[idx] = null; this.onCoreLeave(side, inst);
    if (banishedByUid) this.banishCard(inst.owner, inst, banishedByUid);
    else { this.sendToGY(inst.owner, inst, true); this.log(`${c.name} destroyed -> ${this.s[inst.owner].name} GY.`, 'dmg'); }
    return true;
  },

  clearResp() {
    if (this.respTimer) { clearInterval(this.respTimer); this.respTimer = null; }
    document.getElementById('resp-bar').classList.remove('open');
  },
  getPlayerResponses(ev) {
    const p = this.s.plr, out = [];
    const controlsNone = !p.front.some(Boolean) && !p.back.some(Boolean);
    const hasSZ = p.front.some(x => x && !x.faceDown && CARDS[x.cardId].faction === 'ZERO');
    p.hand.forEach((inst, idx) => {
      const id = inst.cardId;
      if (ev.type === 'DESTROY_EFFECT' && id === 'TT-BP01-001') out.push({ z:'hand', idx, inst, lbl:'Ward-Rat (Hand)' });
      if (ev.type === 'OPP_DEPLOY' && id === 'TT-BP01-002') out.push({ z:'hand', idx, inst, lbl:'Wards Watching (Hand)' });
      if (ev.type === 'OPP_CORE_EFF' && id === 'TT-BP01-004' && controlsNone) out.push({ z:'hand', idx, inst, lbl:'Dead Zone (Hand)' });
      if (ev.type === 'OPP_GY_DEPLOY' && id === 'TT-BP01-008') out.push({ z:'hand', idx, inst, lbl:'Grave Silence (Hand)' });
    });
    p.back.forEach((inst, idx) => {
      if (!inst || !inst.faceDown) return;
      const id = inst.cardId;
      if (ev.type === 'OPP_ATTACK' && ['VAN-101','TT-101','TT-104','TT-106','AN-C01','TT-BP01-007'].includes(id)) out.push({ z:'back', idx, inst, lbl: CARDS[id].name });
      if (ev.type === 'OPP_CORE_EFF' && ['VAN-102','TT-BP01-004','TT-109','OL-C01','EC-C02'].includes(id)) out.push({ z:'back', idx, inst, lbl: CARDS[id].name });
      if (ev.type === 'TARGET_SZ_CORE' && id === 'TT-103' && hasSZ) out.push({ z:'back', idx, inst, lbl: 'Last-Second Evasion!' });
      if (ev.type === 'OPP_GY_DEPLOY' && id === 'TT-BP01-008') out.push({ z:'back', idx, inst, lbl: 'Grave Silence' });
      if (ev.type === 'END_OPP_BP' && id === 'TT-BP01-005' && this.s.opp.front.filter(Boolean).length > p.front.filter(Boolean).length) out.push({ z:'back', idx, inst, lbl: 'Forced Equilibrium' });
    });
    return out;
  },
  promptResp(ev) {
    if (this.s.over) return Promise.resolve(null);
    const legal = this.getPlayerResponses(ev); if (!legal.length) return Promise.resolve(null);
    return new Promise(res => {
      this.clearResp(); this.respRes = res; this.respData = legal;
      document.getElementById('resp-summary').textContent = ev.summary;
      document.getElementById('resp-btns').innerHTML = [
        ...legal.map((it, i) => `<button class="btn btn-sm btn-gold" onclick="Duel.pickResp(${i})">⚡ ${it.lbl}</button>`),
        `<button class="btn btn-sm" onclick="Duel.resolveResp(null)">PASS</button>`
      ].join('');
      document.getElementById('resp-bar').classList.add('open');
      let ticks = 100;
      this.respTimer = setInterval(() => {
        ticks--;
        document.getElementById('resp-clock').textContent = (ticks/10).toFixed(1) + 's';
        document.getElementById('resp-fill').style.width = ticks + '%';
        if (ticks <= 0) this.resolveResp(null);
      }, 100);
    });
  },
  pickResp(i) {
    const it = this.respData[i]; if (!it) { this.resolveResp(null); return; }
    const p = this.s.plr;
    if (it.z === 'hand') { p.hand.splice(it.idx, 1); this.sendToGY('plr', it.inst); }
    else { p.back[it.idx] = null; this.sendToGY('plr', it.inst); }
    this.resolveResp(it);
  },
  resolveResp(choice) { this.clearResp(); const f = this.respRes; this.respRes = null; this.respData = null; if (f) f(choice); this.render(); },

  inspect(zone, idx, side = 'plr') {
    if (this.s.over) return;
    if (this.targetMode && side === 'opp' && zone === 'front') { const f = this.targetMode; this.cancelTarget(true); f(idx); return; }
    const p = this.s[side], inst = zone==='hand' ? p.hand[idx] : zone==='front' ? p.front[idx] : p.back[idx];
    if (!inst) return;
    if (side === 'opp' && inst.faceDown) { UI.toast('Face-down card.'); return; }
    const c = CARDS[inst.cardId], st = zone==='front' ? this.getStats(side, inst) : { atk:c.atk, def:c.def }, my = this.s.active==='plr' && side==='plr';
    let btns = '';
    if (my && zone === 'hand' && this.s.phase === 'MAIN PHASE') {
      if (c.type === 'Core' && !c.ritual) {
        const sacNeed = c.sac || 0;
        const validSacs = p.front.filter(x => x && (!c.sacMil || CARDS[x.cardId].military)).length;
        const can = p.en >= c.cost && !p.deployed && (this.findOpenSlot('plr') !== -1 || sacNeed > 0) && validSacs >= sacNeed;
        btns += `<button class="btn btn-purple" ${can?'':'disabled'} onclick="Duel.beginDeploy('plr',${idx},'ATK')">⚡ DEPLOY ATK (${c.cost} EN${sacNeed?` · ${sacNeed} SAC`:''})</button>`;
        btns += `<button class="btn btn-cyan" ${can?'':'disabled'} onclick="Duel.beginDeploy('plr',${idx},'DEF')">🛡️ DEPLOY DEF</button>`;
      } else if (c.id === 'VAN-204') {
        const hasNV = p.hand.some(x => x.cardId === 'VAN-006');
        const totalMats = p.hand.filter(x => CARDS[x.cardId].type === 'Core' && x.cardId !== 'VAN-006').length + p.front.filter(Boolean).length + p.gy.filter(x => CARDS[x.cardId].type === 'Core').length + (this.s.opp.front.some(Boolean) ? 1 : 0);
        btns += `<button class="btn btn-crimson" ${p.en>=2 && hasNV && totalMats>=3?'':'disabled'} onclick="Duel.openRitualModal(${idx})">🔥 RITUAL SUMMON NULL-VANGUARD (2 EN)</button>`;
      } else if (c.type === 'Field') btns += `<button class="btn btn-gold" onclick="Duel.playField('plr',${idx})">🌐 ACTIVATE FIELD (0 EN)</button>`;
      else if (c.type === 'Tact Support') {
        if (c.id !== 'TT-BP01-008') btns += `<button class="btn btn-purple" onclick="Duel.playTact('plr',${idx})">✨ ACTIVATE (0 EN)</button>`;
        if (c.subtype === 'Quick-Play') btns += `<button class="btn" ${p.back.some(x=>x===null)?'':'disabled'} onclick="Duel.setBack('plr',${idx})">🔽 SET FACE-DOWN</button>`;
      } else if (c.type === 'Counter') btns += `<button class="btn btn-cyan" ${p.back.some(x=>x===null)?'':'disabled'} onclick="Duel.setBack('plr',${idx})">🔽 SET COUNTER (0 EN)</button>`;
    }
    if (my && zone === 'back' && !inst.faceDown && this.s.phase === 'MAIN PHASE' && !inst.optUsed) {
      if (c.id === 'VAN-201') btns += `<button class="btn btn-gold" onclick="Duel.useRequisition(${idx})">📦 TACTICAL REQUISITION (OPT)</button>`;
      if (c.id === 'VAN-202') btns += `<button class="btn btn-crimson" onclick="Duel.useReassignment(${idx})">🕶️ CLASSIFIED REASSIGNMENT (OPT)</button>`;
      if (c.id === 'VAN-203') btns += `<button class="btn btn-purple" onclick="Duel.useApexAuth(${idx})">🔑 APEX AUTHORIZATION (OPT)</button>`;
    }
    if (my && zone === 'front' && !inst.faceDown) {
      if (this.s.phase === 'MAIN PHASE' && !inst.negatedUntilEnd && !inst.suppressionSourceUid && !inst.optUsed) {
        if (c.id === 'VAN-003' && p.front.some(x => x && !x.faceDown && x.cardId === 'VAN-002')) btns += `<button class="btn btn-cyan" onclick="Duel.useCoreEff(${idx})">⚡ TACTICAL SUPPRESSION (0 EN)</button>`;
        else if (['VAN-005','TT-001','TT-002','TT-003','TT-004','TT-005','TT-006','AN-002','AN-003','OL-001','OL-002','EC-002','EC-003'].includes(c.id) && p.en >= 2) {
          btns += `<button class="btn btn-gold" onclick="Duel.useCoreEff(${idx})">⚡ CORE EFFECT (2 EN)</button>`;
        }
      }
      if (this.s.phase === 'BATTLE PHASE' && inst.pos === 'ATK' && !inst.hasAttacked && this.s.turn >= inst.cannotAttackUntilTurn) {
        btns += `<button class="btn btn-crimson" onclick="Duel.beginAttack(${idx})">⚔️ ATTACK</button>`;
      }
    }
    UI.openModal(`${c.name} (${c.type})`, `
      <div style="display:flex;gap:14px;flex-wrap:wrap;align-items:flex-start">
        ${renderCard(c.id, { sz:'lg', foil:true, atk:st.atk, def:st.def })}
        <div style="flex:1;min-width:210px;display:flex;flex-direction:column;gap:8px">
          <div style="font-size:11px;color:var(--cyan)">${c.id} • ${FACTIONS[c.faction].name} • Cost: ${c.cost} EN${c.sac?` · ${c.sac} Sac`:''}</div>
          ${c.type==='Core'?`<div style="font-family:var(--mono);font-size:14px;font-weight:900"><span style="color:var(--gold)">ATK ${st.atk}</span> | <span style="color:var(--cyan)">DEF ${st.def}</span></div>`:''}
          <div style="background:#101018;border:1px solid var(--border);border-radius:8px;padding:9px;font-size:12px;line-height:1.45;color:#fff">${c.desc}</div>
          <div style="display:flex;flex-wrap:wrap;gap:7px">${btns || '<span style="font-size:11px;color:var(--silver-dim)">No actions available right now.</span>'}</div>
        </div>
      </div>
    `);
  },

  beginDeploy(side, handIdx, pos) {
    const p = this.s[side], inst = p.hand[handIdx], c = CARDS[inst.cardId];
    if (!c.sac) { this.finishDeploy(side, handIdx, pos, []); return; }
    this._sacPicks = [];
    const renderSac = () => {
      const html = p.front.map((f, i) => {
        if (!f || (c.sacMil && !CARDS[f.cardId].military)) return '';
        const picked = this._sacPicks.includes(i);
        return `<div class="mat-item ${picked?'picked':''}" onclick="Duel.toggleSac(${i},${c.sac})"><strong>F${i+1}: ${CARDS[f.cardId].name}</strong><span style="margin-left:auto;color:var(--gold)">${picked?'✓':'SELECT'}</span></div>`;
      }).join('');
      UI.openModal(`HYBRID SUMMON — SELECT ${c.sac} SACRIFICE(S)`, `
        <p style="font-size:12px;margin-bottom:10px">Choose ${c.sac} ${c.sacMil?'Military ':''}Core(s) (${this._sacPicks.length}/${c.sac}):</p>
        <div style="display:flex;flex-direction:column;gap:6px;margin-bottom:12px">${html}</div>
        <button class="btn btn-gold" ${this._sacPicks.length===c.sac?'':'disabled'} onclick="Duel.finishDeploy('plr',${handIdx},'${pos}',Duel._sacPicks)">⚡ CONFIRM HYBRID SUMMON</button>
      `);
    };
    this._renderSac = renderSac; renderSac();
  },
  toggleSac(slotIdx, max) {
    const k = this._sacPicks.indexOf(slotIdx);
    if (k !== -1) this._sacPicks.splice(k, 1);
    else if (this._sacPicks.length < max) this._sacPicks.push(slotIdx);
    this._renderSac();
  },
  finishDeploy(side, handIdx, pos, sacSlots) {
    const p = this.s[side], inst = p.hand.splice(handIdx, 1)[0], c = CARDS[inst.cardId];
    sacSlots.forEach(si => { const s = p.front[si]; if (s) { p.front[si] = null; this.onCoreLeave(side, s); this.sendToGY(s.owner, s); } });
    const slot = this.findOpenSlot(side);
    if (slot === -1) { p.hand.push(inst); UI.toast('No unlocked Frontrow slot!'); return; }
    p.en -= c.cost; p.deployed = true; inst.pos = pos; inst.faceDown = false; inst.deployedTurn = this.s.turn; p.front[slot] = inst;
    UI.closeModal();
    this.log(`${p.name} Deployed ${c.name} (${pos})${sacSlots.length?` [Hybrid: ${sacSlots.length} Sac]`:''}.`, 'sys');
    const oppSide = side === 'plr' ? 'opp' : 'plr';
    if (this.s[oppSide].wardsWatching) { this.draw(oppSide); this.log(`[THE WARDS ARE WATCHING] ${this.s[oppSide].name} drew 1!`, 'eff'); }
    if (this.s.sharedField?.inst.cardId === 'TT-301' && c.faction === 'ZERO') this.addEn(side, 1);
    if (this.s[oppSide].back.some(b => b && !b.faceDown && b.cardId === 'AN-C03')) this.damage(side, 500, '[Overpressure]');
    if (c.id === 'EC-001') { const di = p.deck.findIndex(x => CARDS[x.cardId].faction === 'ECLIPSE'); if (di !== -1) this.sendToGY(side, p.deck.splice(di, 1)[0]); }
    this.render();
  },

  openRitualModal(handIdx) {
    const p = this.s.plr, opp = this.s.opp, mats = [];
    p.hand.forEach((x, i) => { if (CARDS[x.cardId].type === 'Core' && x.cardId !== 'VAN-006') mats.push({ z:'hand', inst:x, lbl:`Hand: ${CARDS[x.cardId].name} (→GY)` }); });
    p.front.forEach((x, i) => { if (x) mats.push({ z:'front', inst:x, lbl:`Your F${i+1}: ${CARDS[x.cardId].name} (→GY)` }); });
    p.gy.forEach((x, i) => { if (CARDS[x.cardId].type === 'Core') mats.push({ z:'gy', inst:x, lbl:`Your GY: ${CARDS[x.cardId].name} (→BANISH)` }); });
    opp.front.forEach((x, i) => { if (x) mats.push({ z:'opp', inst:x, lbl:`⚡ OPP F${i+1}: ${CARDS[x.cardId].name} (Max 1 Opp)` }); });
    this._ritPicks = []; this._ritMats = mats;
    const drawM = () => {
      UI.openModal('🔥 PROJECT OVERRIDE — SELECT 3 RITUAL MATERIALS', `
        <p style="font-size:12px;margin-bottom:8px">Pick 3 Cores (${this._ritPicks.length}/3; up to 1 opposing field Core).</p>
        <div style="display:flex;flex-direction:column;gap:5px;max-height:46dvh;overflow-y:auto;margin-bottom:10px">
          ${mats.map((m, idx) => `<div class="mat-item ${this._ritPicks.includes(idx)?'picked':''}" onclick="Duel.toggleRit(${idx})"><span>${m.lbl}</span><strong style="margin-left:auto;color:var(--gold)">${this._ritPicks.includes(idx)?'✓':''}</strong></div>`).join('')}
        </div>
        <button class="btn btn-crimson" ${this._ritPicks.length===3?'':'disabled'} onclick="Duel.execRitual(${handIdx})">👑 RITUAL SUMMON NULL-VANGUARD (2 EN)</button>
      `);
    };
    this._drawRit = drawM; drawM();
  },
  toggleRit(idx) {
    const k = this._ritPicks.indexOf(idx);
    if (k !== -1) this._ritPicks.splice(k, 1);
    else {
      if (this._ritPicks.length >= 3) return;
      if (this._ritMats[idx].z === 'opp' && this._ritPicks.some(p => this._ritMats[p].z === 'opp')) { UI.toast('Max 1 opposing Core material!'); return; }
      this._ritPicks.push(idx);
    }
    this._drawRit();
  },
  execRitual(handIdx) {
    const p = this.s.plr, opp = this.s.opp, chosen = this._ritPicks.map(i => this._ritMats[i]), ritCard = p.hand[handIdx];
    p.en -= 2;
    chosen.forEach(m => {
      if (m.z === 'hand') { const i = p.hand.findIndex(x => x.uid === m.inst.uid); if (i !== -1) this.sendToGY('plr', p.hand.splice(i, 1)[0]); }
      else if (m.z === 'front') { const i = p.front.findIndex(x => x && x.uid === m.inst.uid); if (i !== -1) { this.onCoreLeave('plr', p.front[i]); this.sendToGY('plr', p.front[i]); p.front[i] = null; } }
      else if (m.z === 'gy') { const i = p.gy.findIndex(x => x.uid === m.inst.uid); if (i !== -1) this.banishCard('plr', p.gy.splice(i, 1)[0]); }
      else if (m.z === 'opp') { const i = opp.front.findIndex(x => x && x.uid === m.inst.uid); if (i !== -1) { this.onCoreLeave('opp', opp.front[i]); this.sendToGY('opp', opp.front[i]); opp.front[i] = null; } }
    });
    const ri = p.hand.findIndex(x => x.uid === ritCard.uid); if (ri !== -1) p.hand.splice(ri, 1);
    const nvi = p.hand.findIndex(x => x.cardId === 'VAN-006'), slot = this.findOpenSlot('plr');
    if (nvi !== -1 && slot !== -1) {
      const nv = p.hand.splice(nvi, 1)[0]; nv.pos = 'ATK'; nv.deployedTurn = this.s.turn; p.front[slot] = nv;
      this.log(`👑 [PROJECT OVERRIDE] Ritual Summoned NULL-VANGUARD (3000/2800)!`, 'eff');
      const negT = opp.front.find(Boolean);
      if (negT) { negT.negatedUntilEnd = true; this.log(`[APEX OVERRIDE] Negated ${CARDS[negT.cardId].name}!`, 'eff'); }
    }
    if (p.banish.length) { const rec = p.banish.pop(); p.hand.push(rec); this.log(`[OVERRIDE RECOVERY] Recovered ${CARDS[rec.cardId].name}!`, 'eff'); this.triggerReassignmentDraw('plr', rec); }
    p.deck.push(ritCard); p.deck = this.shuffle(p.deck);
    UI.closeModal(); this.render();
  },

  useRequisition(backIdx) {
    const p = this.s.plr, b = p.back[backIdx]; if (!b || b.optUsed) return;
    let pick = null, from = '';
    const bi = p.banish.findIndex(x => CARDS[x.cardId].military && !this.isNoRecoveryActive(x));
    if (bi !== -1) { pick = p.banish.splice(bi, 1)[0]; from = 'Banish Zone'; }
    else {
      const di = p.deck.findIndex(x => CARDS[x.cardId].military);
      if (di !== -1) { pick = p.deck.splice(di, 1)[0]; p.deck = this.shuffle(p.deck); from = 'Deck'; }
      else { const gi = p.gy.findIndex(x => CARDS[x.cardId].military); if (gi !== -1) { pick = p.gy.splice(gi, 1)[0]; from = 'GY'; } }
    }
    if (!pick) { UI.toast('No recoverable Military Core found.'); return; }
    b.optUsed = true; p.hand.push(pick); UI.closeModal();
    this.log(`[TACTICAL REQUISITION] Added ${CARDS[pick.cardId].name} from ${from}!`, 'eff');
    if (from === 'Banish Zone') this.triggerReassignmentDraw('plr', pick);
    this.render();
  },
  useReassignment(backIdx) {
    const p = this.s.plr, b = p.back[backIdx]; if (!b || b.optUsed) return;
    const gi = p.gy.findIndex(x => CARDS[x.cardId].military), oc = this.s.opp.front.find(Boolean);
    if (gi === -1 || !oc) { UI.toast('Need a Military Core in GY and an opposing Core!'); return; }
    b.optUsed = true; const ban = p.gy.splice(gi, 1)[0]; ban.reassignmentTracked = true;
    this.banishCard('plr', ban); oc.atkMod -= 500; UI.closeModal();
    this.log(`[CLASSIFIED REASSIGNMENT] Banished ${CARDS[ban.cardId].name} -> -500 ATK!`, 'eff'); this.render();
  },
  useApexAuth(backIdx) {
    const p = this.s.plr, b = p.back[backIdx]; if (!b || b.optUsed) return;
    let pick = null;
    for (const z of ['deck','gy','banish']) {
      const i = p[z].findIndex(x => x.cardId === 'VAN-204');
      if (i !== -1) { pick = p[z].splice(i, 1)[0]; if (z==='deck') p.deck = this.shuffle(p.deck); break; }
    }
    if (!pick) { UI.toast('No Project Override found.'); return; }
    b.optUsed = true; p.hand.push(pick); UI.closeModal();
    this.log(`[APEX AUTHORIZATION] Retrieved Project Override!`, 'eff'); this.render();
  },

  async useCoreEff(idx) {
    const p = this.s.plr, opp = this.s.opp, inst = p.front[idx], c = CARDS[inst.cardId];
    p.en -= (c.id === 'VAN-003' ? 0 : 2); inst.optUsed = true; UI.closeModal();
    const teIdx = opp.back.findIndex(b => b && b.faceDown && b.cardId === 'VAN-102');
    if (teIdx !== -1 && opp.front.some(x => x && !x.faceDown && CARDS[x.cardId].military)) {
      const te = opp.back[teIdx]; opp.back[teIdx] = null; this.sendToGY('opp', te);
      this.log(`AI activates Target Elimination targeting ${c.name}!`, 'dmg');
      if (c.faction === 'ZERO') {
        const lse = await this.promptResp({ type:'TARGET_SZ_CORE', summary:`Target Elimination targets ${c.name}! Chain Last-Second Evasion?` });
        if (lse) this.log(`[LAST-SECOND EVASION] Negated Target Elimination!`, 'eff');
        else { p.front[idx] = null; this.onCoreLeave('plr', inst); this.banishCard('plr', inst); this.render(); return; }
      } else { p.front[idx] = null; this.onCoreLeave('plr', inst); this.banishCard('plr', inst); this.render(); return; }
    }
    if (c.id === 'VAN-003') { const t = opp.front.find(Boolean); if (t) t.negatedUntilEnd = true; }
    else if (c.id === 'VAN-005') {
      let cnt = 0; opp.front.forEach(t => { if (t && cnt < 3) { t.atkMod -= 400; t.suppressionSourceUid = inst.uid; cnt++; } });
      this.log(`[GEN-4 BARRAGE] ${cnt} opposing Cores -400 ATK & SUPPRESSED!`, 'eff');
    } else if (c.id === 'TT-001' || c.id === 'TT-006' || c.id === 'EC-003') {
      const oi = opp.front.findIndex(Boolean); if (oi !== -1) { if (c.id==='TT-001') inst.cannotAttackUntilTurn = this.s.turn + 2; await this.destroyCore('opp', oi); }
    } else if (c.id === 'TT-002') {
      const oi = opp.front.findIndex(Boolean); if (oi !== -1) { const b = opp.front[oi]; opp.front[oi] = null; this.onCoreLeave('opp', b); opp.hand.push(b); this.draw('plr'); }
    } else if (c.id === 'TT-003' || c.id === 'TT-004') inst.atkMod += 400;
    else if (c.id === 'TT-005') this.damage('opp', 600, '[Orion]');
    else if (c.id === 'AN-002') this.damage('opp', 500, '[Piston]');
    else if (c.id === 'AN-003') { const bi = opp.back.findIndex(Boolean); if (bi !== -1) { this.sendToGY('opp', opp.back[bi]); opp.back[bi] = null; } this.draw('plr'); }
    else if (c.id === 'OL-002') { const t = opp.front.find(Boolean); if (t) t.negatedUntilEnd = true; }
    else if (c.id === 'EC-002') { const t = opp.front.find(Boolean); if (t) t.atkMod -= 500; }
    this.render();
  },

  playField(side, handIdx) {
    const p = this.s[side], inst = p.hand.splice(handIdx, 1)[0];
    if (this.s.sharedField) this.sendToGY(this.s.sharedField.owner, this.s.sharedField.inst);
    this.s.sharedField = { inst, owner: side, optUsed: false }; UI.closeModal();
    this.log(`🌐 ${p.name} activated Field: ${CARDS[inst.cardId].name}!`, 'eff'); this.render();
  },
  onClickField() {
    if (!this.s.sharedField) { UI.toast('Shared Field empty.'); return; }
    const c = CARDS[this.s.sharedField.inst.cardId];
    UI.openModal(`SHARED FIELD — ${c.name}`, `<div style="display:flex;gap:12px;flex-wrap:wrap">${renderCard(c.id,{sz:'lg',foil:true})}<div style="flex:1;min-width:200px;font-size:12px;line-height:1.5">${c.desc}</div></div>`);
  },
  setBack(side, handIdx) {
    const p = this.s[side], slot = p.back.findIndex(x => x === null); if (slot === -1) return;
    const inst = p.hand.splice(handIdx, 1)[0]; inst.faceDown = true; inst.turnSet = this.s.turn; p.back[slot] = inst;
    UI.closeModal(); this.log(`${p.name} set 1 card in Backrow.`, 'sys'); this.render();
  },

  async playTact(side, handIdx) {
    const p = this.s[side], oppSide = side==='plr'?'opp':'plr', opp = this.s[oppSide], inst = p.hand[handIdx], c = CARDS[inst.cardId];
    if (c.subtype === 'Continuous') {
      const s = p.back.findIndex(x => x === null); if (s === -1) return;
      p.hand.splice(handIdx, 1); inst.faceDown = false; p.back[s] = inst; UI.closeModal(); this.log(`${p.name} placed ${c.name} face-up.`, 'eff'); this.render(); return;
    }
    if (c.id === 'TT-BP01-003') {
      p.hand.splice(handIdx, 1); this.sendToGY(side, inst); UI.closeModal(); this.draw(side);
      if (p.front.some(x => x && CARDS[x.cardId].faction === 'ELITE')) { const oc = opp.front.find(Boolean); if (oc) oc.negatedUntilEnd = true; }
      this.render(); return;
    }
    if (c.id === 'TT-BP01-006') {
      if (this.s.gyLocked || p.gravesLessonUsed) { if (side==='plr') UI.toast('Cannot activate Graves\' Lesson right now.'); return; }
      const gi = p.gy.findIndex(x => CARDS[x.cardId].type === 'Core'), slot = this.findOpenSlot(side);
      if (gi === -1 || slot === -1) { if (side==='plr') UI.toast('Need Core in GY & open Frontrow slot.'); return; }
      p.hand.splice(handIdx, 1); p.gravesLessonUsed = true; this.sendToGY(side, inst); UI.closeModal();
      if (side === 'opp') {
        const gs = await this.promptResp({ type:'OPP_GY_DEPLOY', summary:`${p.name} activated Graves' Lesson!` });
        if (gs?.inst.cardId === 'TT-BP01-008') { this.s.gyLocked = true; this.log(`[GRAVE SILENCE] Negated & locked GYs!`, 'eff'); this.render(); return; }
      }
      const rev = p.gy.splice(gi, 1)[0]; rev.pos = 'ATK'; rev.deployedTurn = this.s.turn; p.front[slot] = rev;
      if (rev.destroyedTurn === this.s.turn) this.draw(side);
      this.render(); return;
    }
    if (c.id === 'TT-BP01-009') {
      if (p.energyDrainUsed || !opp.front.some(Boolean)) { if (side==='plr') UI.toast('Need opposing Core & Hard OPT.'); return; }
      p.hand.splice(handIdx, 1); p.energyDrainUsed = true; this.sendToGY(side, inst); UI.closeModal();
      const amt = Math.min(2, opp.en); this.addEn(oppSide, -amt); this.addEn(side, amt);
      this.log(`[ENERGY DRAIN] Siphoned ${amt} EN!`, 'eff'); this.render(); return;
    }
    if (c.id === 'TT-BP01-010') {
      p.hand.splice(handIdx, 1); this.sendToGY(side, inst); UI.closeModal();
      if (side === 'opp' && this.s.plr.front.some(Boolean)) {
        const wr = await this.promptResp({ type:'DESTROY_EFFECT', summary:`${p.name} activated Blackout Protocol!` });
        if (wr?.inst.cardId === 'TT-BP01-001') { this.log(`[WARD-RAT] Negated Blackout Protocol!`, 'eff'); this.render(); return; }
      }
      for (let k=0;k<4;k++) { if (p.front[k]) await this.destroyCore(side, k); }
      for (let k=0;k<4;k++) { if (opp.front[k]) await this.destroyCore(oppSide, k); }
      this.render(); return;
    }
    let ok = true;
    if (c.id === 'TT-203') this.addEn(side, 1);
    else if (c.id === 'TT-208') this.addEn(side, 2);
    else if (c.id === 'TT-201') { const sz = p.front.filter(x => x && CARDS[x.cardId].faction === 'ZERO'); if (sz.length < 2) ok = false; else { sz[0].atkMod += 400; sz[1].defMod += 400; } }
    else if (c.id === 'TT-202' || c.id === 'EC-T01') { const gi = p.gy.findIndex(x => CARDS[x.cardId].type === 'Core'); if (gi === -1 || this.s.gyLocked) ok = false; else p.hand.push(p.gy.splice(gi, 1)[0]); }
    else if (c.id === 'TT-205') { const mc = p.front.find(Boolean); if (!mc) ok = false; else mc.pos = mc.pos==='ATK'?'DEF':'ATK'; }
    else if (c.id === 'TT-206') { const di = p.deck.findIndex(x => CARDS[x.cardId].faction === 'ELITE' && CARDS[x.cardId].type === 'Core'); if (di === -1) ok = false; else { p.hand.push(p.deck.splice(di, 1)[0]); p.deck = this.shuffle(p.deck); } }
    else if (c.id === 'TT-209') { const oc = opp.front.find(Boolean); if (!oc) ok = false; else { oc.atkMod -= 500; oc.defMod -= 500; } }
    else if (c.id === 'TT-210') { const oc = opp.front.find(Boolean); if (!oc) ok = false; else oc.negatedUntilEnd = true; }
    else if (c.id === 'AN-T02' || c.id === 'AN-T05') { const ac = p.front.find(Boolean); if (!ac) ok = false; else { ac.atkMod += (c.id==='AN-T05'?800:500); if (c.id==='AN-T05') this.damage(oppSide, 500, '[Total Meltdown]'); } }
    else if (c.id === 'AN-T03') this.damage(oppSide, 500, '[Meltdown Assault]');
    else if (c.id === 'OL-T01' || c.id === 'OL-T05' || c.id === 'EC-T03') { const mc = p.front.find(Boolean); if (!mc) ok = false; else mc.atkMod += 600; }
    else if (c.id === 'EC-T02') this.draw(side);
    else if (c.id === 'EC-T04') { const gi = p.gy.findIndex(x => CARDS[x.cardId].type === 'Core'), sl = this.findOpenSlot(side); if (gi===-1||sl===-1||this.s.gyLocked) ok = false; else { const r = p.gy.splice(gi, 1)[0]; r.pos='ATK'; p.front[sl]=r; } }
    else ok = false;

    if (!ok) { if (side==='plr') UI.toast('Conditions not met.'); return; }
    p.hand.splice(handIdx, 1); this.sendToGY(side, inst); UI.closeModal(); this.log(`${p.name} activated ${c.name}!`, 'eff'); this.render();
  },

  beginTarget(msg, fn) { this.targetMode = fn; document.getElementById('target-txt').textContent = msg; document.getElementById('target-banner').classList.add('open'); this.render(); },
  cancelTarget(silent = false) { this.targetMode = null; document.getElementById('target-banner').classList.remove('open'); if (!silent && this.s) this.render(); },
  beginAttack(i) { UI.closeModal(); if (!this.s.opp.front.some(Boolean)) { this.resolveAttack('plr', i, -1); return; } this.beginTarget('PICK OPPOSING CORE TO ATTACK', oi => this.resolveAttack('plr', i, oi)); },

  async resolveAttack(atkSide, atkIdx, defIdx) {
    const defSide = atkSide==='plr'?'opp':'plr', atk = this.s[atkSide].front[atkIdx]; if (!atk || this.s.over) return;
    atk.hasAttacked = true; const aC = CARDS[atk.cardId];
    if (aC.military && this.s.sharedField?.inst.cardId === 'VAN-301' && this.s.sharedField.owner === atkSide && !this.s.sharedField.optUsed) {
      const bi = this.s[defSide].back.findIndex(Boolean);
      if (bi !== -1) { this.s.sharedField.optUsed = true; this.sendToGY(defSide, this.s[defSide].back[bi]); this.s[defSide].back[bi] = null; this.log(`[TACTICAL DESTRUCTION] Command Center popped Backrow!`, 'eff'); }
    }
    if (aC.military && defIdx !== -1 && this.s[defSide].front[defIdx]) {
      const inter = this.s[atkSide].front.find(x => x && !x.faceDown && x.uid !== atk.uid && x.cardId === 'VAN-002' && !x.optUsed);
      if (inter) { inter.optUsed = true; this.s[defSide].front[defIdx].atkMod -= 300; }
    }
    if (atkSide === 'plr') {
      const elIdx = this.s.opp.back.findIndex(b => b && b.faceDown && b.cardId === 'VAN-101');
      if (elIdx !== -1) {
        this.sendToGY('opp', this.s.opp.back[elIdx]); this.s.opp.back[elIdx] = null;
        if (this.s.opp.front.some(x => x && CARDS[x.cardId].military)) atk.permAtkMod -= 400;
        this.log(`[EMERGENCY LOCKDOWN] Negated attack (-400 permanent ATK)!`, 'dmg'); this.render(); return;
      }
    }
    const aSt = this.getStats(atkSide, atk);
    if (defIdx === -1) this.damage(defSide, aSt.atk, `(${aC.name} Direct)`);
    else {
      const def = this.s[defSide].front[defIdx]; if (!def) return;
      const dSt = this.getStats(defSide, def); let killed = false;
      const banishBy = aC.id === 'VAN-006' ? atk.uid : null;
      if (def.pos === 'ATK') {
        if (aSt.atk > dSt.atk) { killed = await this.destroyCore(defSide, defIdx, banishBy); this.damage(defSide, aSt.atk - dSt.atk, '(Battle)'); }
        else if (aSt.atk < dSt.atk) { await this.destroyCore(atkSide, atkIdx); this.damage(atkSide, dSt.atk - aSt.atk, '(Counter)'); }
        else { await this.destroyCore(defSide, defIdx, banishBy); await this.destroyCore(atkSide, atkIdx); }
      } else {
        if (aSt.atk > dSt.def) killed = await this.destroyCore(defSide, defIdx, banishBy);
        else if (aSt.atk < dSt.def) this.damage(atkSide, dSt.def - aSt.atk, '[RECOIL]');
      }
      if (killed) {
        if (aC.id === 'AN-001') atk.permAtkMod += 300;
        if (aC.id === 'TT-003') this.addEn(atkSide, 1);
        if (aC.id === 'VAN-004' && !atk.opt2Used && this.s[atkSide].front[atkIdx]) {
          atk.opt2Used = true; this.s[defSide].lockedZones[defIdx] = atk.uid;
          this.log(`[EXECUTION ZONE] Locked ${this.s[defSide].name}'s F${defIdx+1}!`, 'dmg');
        }
      }
    }
    this.render();
  },

  nextPhase() {
    if (this.s.active !== 'plr' || this.s.over) return;
    if (this.s.phase === 'MAIN PHASE') { if (this.s.turn === 1) { UI.toast('Turn 1 player skips Battle Phase!'); return; } this.s.phase = 'BATTLE PHASE'; this.render(); }
    else this.endPlayerTurn();
  },
  cleanupTurn(side) {
    const p = this.s[side]; p.deployed = false; p.gravesLessonUsed = false; p.energyDrainUsed = false;
    this.s.plr.wardsWatching = false; this.s.opp.wardsWatching = false; this.s.gyLocked = false;
    p.front.forEach(c => { if (c) { c.hasAttacked=false; c.atkMod=0; c.defMod=0; c.negatedUntilEnd=false; c.optUsed=false; c.opt2Used=false; } });
    p.back.forEach(b => { if (b) b.optUsed = false; });
    if (this.s.sharedField) this.s.sharedField.optUsed = false;
  },
  endPlayerTurn() {
    if (this.s.active !== 'plr' || this.s.over) return;
    this.cancelTarget(true); this.cleanupTurn('plr');
    this.s.turn++; this.s.active = 'opp'; this.s.phase = 'MAIN PHASE';
    this.addEn('opp', 1 + (this.s.opp.back.some(b => b && !b.faceDown && b.cardId==='AN-T04') ? 1 : 0));
    this.draw('opp'); this.log(`--- TURN ${this.s.turn}: ${this.s.opp.name} ---`, 'sys'); this.render();
    setTimeout(() => this.runAI(), 520);
  },

  async runAI() {
    if (this.s.over) return;
    const opp = this.s.opp, tier = this.s.tier;
    const fi = opp.hand.findIndex(x => CARDS[x.cardId].type === 'Field');
    if (fi !== -1) this.playField('opp', fi);
    for (let i = opp.hand.length - 1; i >= 0; i--) {
      if (CARDS[opp.hand[i].cardId].subtype === 'Continuous' && opp.back.some(x => x === null)) await this.playTact('opp', i);
    }
    opp.back.forEach(b => {
      if (!b || b.faceDown || b.optUsed) return;
      if (b.cardId === 'VAN-202' && opp.gy.some(x => CARDS[x.cardId].military) && this.s.plr.front.some(Boolean)) {
        b.optUsed = true; const gi = opp.gy.findIndex(x => CARDS[x.cardId].military);
        const ban = opp.gy.splice(gi, 1)[0]; ban.reassignmentTracked = true; this.banishCard('opp', ban);
        const t = this.s.plr.front.find(Boolean); if (t) t.atkMod -= 500;
      }
      if (b.cardId === 'VAN-201') {
        const idxB = opp.banish.findIndex(x => CARDS[x.cardId].military && !this.isNoRecoveryActive(x));
        if (idxB !== -1) { b.optUsed = true; const rec = opp.banish.splice(idxB, 1)[0]; opp.hand.push(rec); this.triggerReassignmentDraw('opp', rec); }
        else { const idxD = opp.deck.findIndex(x => CARDS[x.cardId].military); if (idxD !== -1) { b.optUsed = true; opp.hand.push(opp.deck.splice(idxD, 1)[0]); opp.deck = this.shuffle(opp.deck); } }
      }
      if (b.cardId === 'VAN-203') {
        const idxD = opp.deck.findIndex(x => x.cardId === 'VAN-204');
        if (idxD !== -1) { b.optUsed = true; opp.hand.push(opp.deck.splice(idxD, 1)[0]); opp.deck = this.shuffle(opp.deck); }
      }
    });
    for (let i = opp.hand.length - 1; i >= 0; i--) {
      if (this.s.over) return;
      const c = CARDS[opp.hand[i].cardId];
      if (c.type === 'Tact Support' && c.subtype !== 'Quick-Play' && c.subtype !== 'Continuous' && c.id !== 'VAN-204') {
        if (c.id === 'TT-BP01-010' && opp.front.filter(Boolean).length >= this.s.plr.front.filter(Boolean).length) continue;
        await this.playTact('opp', i);
      }
    }
    const poIdx = opp.hand.findIndex(x => x.cardId === 'VAN-204'), nvIdx = opp.hand.findIndex(x => x.cardId === 'VAN-006');
    if (poIdx !== -1 && nvIdx !== -1 && opp.en >= 2 && this.findOpenSlot('opp') !== -1) {
      const ownPool = [
        ...opp.gy.filter(x => CARDS[x.cardId].type === 'Core').map(x => ({ z:'gy', inst:x })),
        ...opp.hand.filter(x => CARDS[x.cardId].type === 'Core' && x.cardId !== 'VAN-006').map(x => ({ z:'hand', inst:x })),
        ...opp.front.filter(Boolean).map(x => ({ z:'front', inst:x }))
      ];
      const plrBest = this.s.plr.front.map((x, i) => ({ x, i })).filter(o => o.x).sort((a,b) => this.getStats('plr', b.x).atk - this.getStats('plr', a.x).atk)[0];
      if (ownPool.length + (plrBest ? 1 : 0) >= 3) {
        opp.en -= 2; const rit = opp.hand.splice(poIdx, 1)[0]; let need = 3;
        if (plrBest) { this.onCoreLeave('plr', plrBest.x); this.sendToGY('plr', plrBest.x); this.s.plr.front[plrBest.i] = null; need--; }
        for (let k = 0; k < need; k++) {
          const m = ownPool[k];
          if (m.z === 'gy') { const i = opp.gy.findIndex(x => x.uid === m.inst.uid); if (i !== -1) this.banishCard('opp', opp.gy.splice(i, 1)[0]); }
          else if (m.z === 'hand') { const i = opp.hand.findIndex(x => x.uid === m.inst.uid); if (i !== -1) this.sendToGY('opp', opp.hand.splice(i, 1)[0]); }
          else if (m.z === 'front') { const i = opp.front.findIndex(x => x && x.uid === m.inst.uid); if (i !== -1) { this.onCoreLeave('opp', opp.front[i]); this.sendToGY('opp', opp.front[i]); opp.front[i] = null; } }
        }
        const nvi = opp.hand.findIndex(x => x.cardId === 'VAN-006'), sl = this.findOpenSlot('opp');
        if (nvi !== -1 && sl !== -1) {
          const nv = opp.hand.splice(nvi, 1)[0]; nv.pos = 'ATK'; nv.deployedTurn = this.s.turn; opp.front[sl] = nv;
          this.log(`👑 [AI PROJECT OVERRIDE] Vance Ritual Summoned NULL-VANGUARD!`, 'dmg');
          const nt = this.s.plr.front.find(Boolean); if (nt) nt.negatedUntilEnd = true;
        }
        if (opp.banish.length) { const rec = opp.banish.pop(); opp.hand.push(rec); this.triggerReassignmentDraw('opp', rec); }
        opp.deck.push(rit); opp.deck = this.shuffle(opp.deck);
      }
    }
    if (!opp.deployed) {
      const deployable = opp.hand.map((x, i) => ({ x, i, c: CARDS[x.cardId] })).filter(o => {
        if (o.c.type !== 'Core' || o.c.ritual) return false;
        const sac = o.c.sac || 0;
        const validS = opp.front.filter(f => f && (!o.c.sacMil || CARDS[f.cardId].military)).length;
        return opp.en >= o.c.cost && validS >= sac && (this.findOpenSlot('opp') !== -1 || sac > 0);
      }).sort((a, b) => b.c.atk - a.c.atk);
      if (deployable.length) {
        const pick = deployable[0], sacNeed = pick.c.sac || 0, sacSlots = [];
        if (sacNeed > 0) opp.front.map((f, i) => ({ f, i })).filter(o => o.f && (!pick.c.sacMil || CARDS[o.f.cardId].military)).sort((a, b) => CARDS[a.f.cardId].atk - CARDS[b.f.cardId].atk).slice(0, sacNeed).forEach(o => sacSlots.push(o.i));
        const r = await this.promptResp({ type:'OPP_DEPLOY', summary:`${opp.name} deploys ${pick.c.name}!` });
        if (r?.inst.cardId === 'TT-BP01-002') this.s.plr.wardsWatching = true;
        this.finishDeploy('opp', pick.i, 'ATK', sacSlots);
      }
    }
    for (let i = 0; i < 4; i++) {
      const inst = opp.front[i]; if (!inst || inst.negatedUntilEnd || inst.optUsed) continue;
      if (inst.cardId === 'VAN-005' && opp.en >= 2 && this.s.plr.front.some(Boolean)) {
        const r = await this.promptResp({ type:'OPP_CORE_EFF', summary:`Gen-4 Suppression Unit activates Barrage & Lock!` });
        opp.en -= 2; inst.optUsed = true;
        if (r?.inst.cardId === 'TT-BP01-004' || r?.inst.cardId === 'VAN-102' || r?.inst.cardId === 'TT-109') inst.negatedUntilEnd = true;
        else { this.s.plr.front.forEach(t => { if (t) { t.atkMod -= 400; t.suppressionSourceUid = inst.uid; } }); this.log(`[AI GEN-4] Your Cores -400 ATK & SUPPRESSED!`, 'dmg'); }
      }
    }
    const cnti = opp.hand.findIndex(x => CARDS[x.cardId].type === 'Counter');
    if (cnti !== -1 && opp.back.some(x => x === null)) this.setBack('opp', cnti);
    if (this.s.turn > 1 && !this.s.over) {
      this.s.phase = 'BATTLE PHASE'; this.render();
      const order = opp.front.map((x, i) => ({ x, i })).filter(o => o.x && o.x.pos === 'ATK' && !o.x.hasAttacked && this.s.turn >= o.x.cannotAttackUntilTurn);
      if (tier === 'expert' && this.s.plr.back.some(Boolean)) order.sort((a, b) => this.getStats('opp', a.x).atk - this.getStats('opp', b.x).atk);
      else order.sort((a, b) => this.getStats('opp', b.x).atk - this.getStats('opp', a.x).atk);

      for (const { x: atk, i } of order) {
        if (this.s.over || !opp.front[i]) break;
        const aAtk = this.getStats('opp', atk).atk;
        let ti = -1;
        if (this.s.plr.front.some(Boolean)) {
          ti = this.s.plr.front.findIndex(t => t && aAtk >= (t.pos==='ATK' ? this.getStats('plr', t).atk : this.getStats('plr', t).def));
          if (ti === -1) continue;
        }
        const r = await this.promptResp({ type:'OPP_ATTACK', summary:`${CARDS[atk.cardId].name} (${aAtk} ATK) attacks!` });
        if (r) {
          const rid = r.inst.cardId;
          if (rid === 'TT-BP01-007') { for (let k=0;k<4;k++) { if (opp.front[k]?.pos==='ATK') await this.destroyCore('opp', k); } break; }
          if (rid === 'TT-104') { this.damage('opp', aAtk, '[Zero Reversal]'); continue; }
          if (rid === 'VAN-101') { atk.permAtkMod -= 400; continue; }
          if (rid === 'TT-101') { atk.pos = 'DEF'; continue; }
          if (rid === 'TT-106') { atk.atkMod -= 400; continue; }
        }
        await this.resolveAttack('opp', i, ti);
      }
      if (!this.s.over) {
        const fe = await this.promptResp({ type:'END_OPP_BP', summary:'End of Opponent Battle Phase — Forced Equilibrium!' });
        if (fe?.inst.cardId === 'TT-BP01-005') {
          const myCnt = this.s.plr.front.filter(Boolean).length;
          while (opp.front.filter(Boolean).length > myCnt) {
            const idx = opp.front.findIndex(Boolean);
            this.onCoreLeave('opp', opp.front[idx]); this.sendToGY('opp', opp.front[idx]); opp.front[idx] = null;
          }
        }
      }
    }
    if (this.s.over) return;
    this.cleanupTurn('opp'); this.s.turn++; this.s.active = 'plr'; this.s.phase = 'MAIN PHASE';
    this.addEn('plr', 1 + (this.s.plr.back.some(b => b && !b.faceDown && b.cardId==='AN-T04') ? 1 : 0));
    this.draw('plr'); this.log(`--- TURN ${this.s.turn}: YOUR TURN ---`, 'sys'); this.render();
  },

  openZone(side, zone) {
    const p = this.s[side], list = p[zone];
    UI.openModal(`${p.name} — ${zone==='gy'?'GRAVEYARD':'BANISH ZONE'} (${list.length})`,
      list.length ? `<div style="display:flex;flex-wrap:wrap;gap:8px">${list.map(x => renderCard(x.cardId, { badges: zone==='banish' && this.isNoRecoveryActive(x) ? '<span class="c-badge norec">🚫 NO RECOVERY</span>' : '' })).join('')}</div>` : '<span style="color:var(--silver-dim)">Empty.</span>'
    );
  },

  finish(winner) {
    if (this.s.over) return;
    this.s.over = true; this.clearResp();
    const { opId, tier, isGauntlet, gauntletStage } = this.s;
    const rewardCr = tier === 'expert' ? 750 : tier === 'advanced' ? 450 : 250;
    const op = OPERATORS[opId];

    if (winner === 'plr') {
      Save.d.wins++; Save.d.credits += rewardCr;
      if (['kade','goro','roxy','trixie'].includes(opId) && !Save.d.defeated.includes(opId)) Save.d.defeated.push(opId);
      const dropPool = op.decks[tier], drop = dropPool[Math.floor(Math.random() * dropPool.length)];
      Save.addCard(drop, 1);

      if (isGauntlet && gauntletStage === 1) {
        Save.d.gauntletStage = 1;
        Save.addCard('VAN-204', 2); Save.addCard('VAN-006', 2); Save.addCard('VAN-203', 1);
        Save.save();
        UI.openModal('🏆 STAGE 1 CLEARED — GAUNTLET INTERMISSION!', `
          <div style="display:flex;flex-direction:column;gap:10px">
            <strong style="color:var(--gold);font-size:15px">DIRECTOR VANCE: THE LAST EXAMS (35) DEFEATED!</strong>
            <div style="background:#12121a;border:1px solid var(--crimson);border-radius:9px;padding:10px;font-size:12px;line-height:1.45">
              <strong>🔥 RITUAL SUMMONING TUTORIAL UNLOCKED:</strong><br>
              You received <strong>2× Project Override</strong>, <strong>2× Null-Vanguard</strong>, and <strong>1× APEX Authorization</strong>.<br>
              Your deck cap is raised to <strong>40 cards</strong>. Build a 40-card deck and defeat <strong>Stage 2: Project Override</strong>.<br>
              <em>Warning: Losing Stage 2 resets the entire gauntlet back to Stage 1!</em>
            </div>
            <div style="display:flex;gap:8px;flex-wrap:wrap">
              <button class="btn btn-gold" onclick="UI.closeModal();Spire.autoBuild40();App.go('spire')">⚡ AUTO-BUILD 40 &amp; ENTER SPIRE</button>
              <button class="btn btn-cyan" onclick="UI.closeModal();App.go('kiosk','decks')">🛠️ DECK BUILDER</button>
            </div>
          </div>
        `, true);
        return;
      }
      if (isGauntlet && gauntletStage === 2) {
        Save.d.gauntletStage = 0; Save.d.freeBattle = true; Save.save();
        UI.openModal('👑 ARC ONE COMPLETE — DIRECTOR VANCE DEFEATED!', `
          <div style="text-align:center;display:flex;flex-direction:column;align-items:center;gap:10px">
            <strong style="color:var(--emerald);font-size:18px">FINAL EXAMINATION PASSED!</strong>
            <p style="font-size:12px">Permanent Unlocks: <strong>Free Battle Mode</strong> · <strong>40-Card Deck Cap</strong> · <strong>Vance 3-Tier Roster</strong> · <strong>Secret Card Shop</strong>!</p>
            <button class="btn btn-gold" onclick="UI.closeModal();App.go('overworld')">🗺️ RETURN TO KALDORA</button>
          </div>
        `);
        return;
      }
      Save.save(); Sector8.cycleRotation();
      UI.openModal('🏆 VICTORY — SPOILS OF BATTLE', `
        <div style="text-align:center;display:flex;flex-direction:column;align-items:center;gap:10px">
          <strong style="color:var(--emerald);font-size:17px">DEFEATED ${op.name.toUpperCase()} (${tier.toUpperCase()})!</strong>
          <span class="pill gold">+${rewardCr} Cr · +1 CARD DROP: ${CARDS[drop].name}</span>
          ${renderCard(drop, { sz:'lg', foil:true })}
          <div style="display:flex;gap:8px"><button class="btn btn-gold" onclick="UI.closeModal();Duel.launch('${opId}','${tier}',false)">🔁 REMATCH</button><button class="btn btn-cyan" onclick="UI.closeModal();App.go('overworld')">🗺️ MAP</button></div>
        </div>
      `);
    } else {
      Save.d.losses++; Save.d.credits += 75;
      if (isGauntlet && gauntletStage === 2 && !Save.d.freeBattle) {
        Save.d.gauntletStage = 0;
        if (Save.d.activeDeck.length > 30) Save.d.activeDeck = [...PLAYER_PRESETS.ZERO20];
        Save.save();
        UI.openModal('💀 GAUNTLET FAILED — RESET TO STAGE 1', `
          <div style="text-align:center;display:flex;flex-direction:column;align-items:center;gap:10px">
            <strong style="color:var(--crimson);font-size:17px">DIRECTOR VANCE: PROJECT OVERRIDE PREVAILED</strong>
            <p style="font-size:12px">Your gauntlet run resets back to <strong>Stage 1 (The Last Exams · Cap 30)</strong>.</p>
            <button class="btn btn-crimson" onclick="UI.closeModal();App.go('spire')">🎖️ RETURN TO SPIRE</button>
          </div>
        `, true);
        return;
      }
      Save.save();
      UI.openModal('💀 DEFEAT', `
        <div style="text-align:center;display:flex;flex-direction:column;align-items:center;gap:10px">
          <strong style="color:var(--crimson);font-size:17px">${op.name.toUpperCase()} WON</strong>
          <span class="pill gold">+75 Cr</span>
          <div style="display:flex;gap:8px"><button class="btn btn-gold" onclick="UI.closeModal();Duel.launch('${opId}','${tier}',${isGauntlet},${gauntletStage})">🔁 RETRY</button><button class="btn btn-cyan" onclick="UI.closeModal();App.go('overworld')">🗺️ MAP</button></div>
        </div>
      `);
    }
  },

  render() {
    if (!this.s) return;
    const { plr, opp, sharedField } = this.s;
    document.getElementById('opp-lbl').textContent = opp.name;
    document.getElementById('opp-vit').textContent = opp.vit;
    document.getElementById('opp-vit-bar').style.width = (opp.vit/80) + '%';
    document.getElementById('opp-en').textContent = `⚡ ${opp.en}/10`;
    document.getElementById('opp-hd-pill').textContent = `✋ ${opp.hand.length}`;
    document.getElementById('gy-lock-pill').style.display = this.s.gyLocked ? 'inline-flex' : 'none';
    document.getElementById('wards-pill').style.display = plr.wardsWatching ? 'inline-flex' : 'none';
    document.getElementById('opp-dk-cnt').textContent = opp.deck.length;
    document.getElementById('opp-hd-cnt').textContent = opp.hand.length;
    document.getElementById('opp-gy-cnt').textContent = opp.gy.length;
    document.getElementById('opp-ban-cnt').textContent = opp.banish.length;

    document.getElementById('plr-lbl').textContent = plr.name;
    document.getElementById('plr-vit').textContent = plr.vit;
    document.getElementById('plr-vit').className = `vit-val ${plr.vit<=3000?'low':''}`;
    document.getElementById('plr-vit-bar').style.width = (plr.vit/80) + '%';
    document.getElementById('plr-vit-bar').className = `vit-fill ${plr.vit<=3000?'low':''}`;
    document.getElementById('plr-en').textContent = `⚡ ${plr.en}/10`;
    document.getElementById('plr-dk-cnt').textContent = plr.deck.length;
    document.getElementById('plr-gy-cnt').textContent = plr.gy.length;
    document.getElementById('plr-ban-cnt').textContent = plr.banish.length;
    document.getElementById('plr-dep').textContent = plr.deployed ? '0/1' : '1/1';
    document.getElementById('phase-pill').textContent = `T${this.s.turn} • ${this.s.phase}`;
    document.getElementById('shared-field').className = `field-zone ${sharedField?'active':''}`;
    document.getElementById('shared-field-name').textContent = sharedField ? CARDS[sharedField.inst.cardId].name : 'EMPTY';

    const mkB = inst => [inst.suppressionSourceUid ? '<span class="c-badge lock">🔒 SUPPRESSED</span>' : '', inst.negatedUntilEnd ? '<span class="c-badge neg">NEG</span>' : ''].join('');
    const isT = !!this.targetMode;
    const renderFront = (p, side) => p.front.map((inst, i) => {
      if (p.lockedZones[i]) return `<div class="slot zone-locked"><div class="lock-overlay"><span style="font-size:16px">🔒</span>EXECUTION<br>ZONE</div></div>`;
      if (!inst) return `<div class="slot"><span class="slot-tag">F${i+1}</span></div>`;
      const st = this.getStats(side, inst);
      return `<div class="slot ${side==='opp'&&isT?'targetable':''}" onclick="Duel.inspect('front',${i},'${side}')">${renderCard(inst.cardId,{sz:'board',defPos:inst.pos==='DEF',atk:st.atk,def:st.def,badges:mkB(inst)})}</div>`;
    }).join('');
    document.getElementById('opp-front').innerHTML = renderFront(opp, 'opp');
    document.getElementById('plr-front').innerHTML = renderFront(plr, 'plr');
    document.getElementById('opp-back').innerHTML = opp.back.map((inst, i) => `<div class="slot back">${inst?renderCard(inst.cardId,{sz:'back',faceDown:inst.faceDown}):`<span class="slot-tag">B${i+1}</span>`}</div>`).join('');
    document.getElementById('plr-back').innerHTML = plr.back.map((inst, i) => `<div class="slot back" onclick="Duel.inspect('back',${i},'plr')">${inst?renderCard(inst.cardId,{sz:'back',faceDown:inst.faceDown}):`<span class="slot-tag">B${i+1}</span>`}</div>`).join('');
    document.getElementById('plr-hand').innerHTML = plr.hand.map((inst, i) => renderCard(inst.cardId, { attrs:`onclick="Duel.inspect('hand',${i},'plr')"` })).join('');
  }
};

/* ============================================================================
   10. SETTINGS MODAL & APP ROUTER
   ============================================================================ */
const Settings = {
  open() {
    UI.openModal('⚙️ SETTINGS, SANDBOX & RULES REFERENCE', `
      <div style="display:flex;flex-direction:column;gap:12px">
        <div style="display:flex;gap:8px;flex-wrap:wrap">
          <button class="btn btn-gold" onclick="Save.d.credits+=3000;Save.save();UI.toast('✦ +3,000 Test Crowns!');Settings.open()">👑 +3,000 TEST CROWNS</button>
          <button class="btn btn-purple" onclick="Settings.toggleSandbox()">${Save.d.sandbox?'🔒 DISABLE SANDBOX':'🔓 SANDBOX: UNLOCK ALL DISTRICTS, SECRET SHOP & FREE BATTLE'}</button>
          <button class="btn btn-crimson" onclick="Settings.resetSave()">🔄 RESET SAVE</button>
        </div>
        <div style="background:#12121a;border:1px solid var(--border);border-radius:10px;padding:10px;font-size:11.5px;line-height:1.5;color:var(--silver)">
          <strong style="color:var(--gold)">CORE RULESET v1.0 &amp; VANCE GAUNTLET REFERENCE</strong><br>
          • 8,000 Vitality each · +1 Energy/turn (max 10 carry-over) · 1 draw/turn · 1 Shared Field Zone.<br>
          • <strong>Hybrid Summoning:</strong> Drone (1 EN/0 Sac) · Interceptor (2 EN/0 Sac) · Elite Sentinel (1 EN/1 Military Sac) · Executioner (2 EN/1 Sac) · Gen-4 (2 EN/2 Sac).<br>
          • <strong>Project Override (2 EN):</strong> 3 Core materials (hand/field→GY, GY→Banish, up to 1 opposing Core) to Ritual Summon Null-Vanguard (strict Ritual Core, NOT Military).<br>
          • <strong>Final Exam Gauntlet:</strong> Win Stage 1 (35) &amp; Stage 2 (40) back-to-back. Losing Stage 2 resets to Stage 1 until Arc One is cleared.
        </div>
      </div>
    `);
  },
  toggleSandbox() {
    Save.d.sandbox = !Save.d.sandbox;
    if (Save.d.sandbox) ALL_CARD_IDS.forEach(id => { if ((Save.d.collection[id]||0) < 3) Save.d.collection[id] = 3; });
    Save.save(); UI.closeModal(); App.refresh();
    UI.toast(Save.d.sandbox ? '🔓 Sandbox Mode ON!' : 'Sandbox Mode OFF.');
  },
  resetSave() {
    Save.d = Save.defaults(); Save.save(); DeckMgr.working = [...Save.d.activeDeck];
    UI.closeModal(); App.go('overworld'); UI.toast('Save data reset!');
  }
};

const App = {
  init() {
    Save.init();
    document.querySelectorAll('.nav-btn').forEach(b => b.onclick = () => this.go(b.dataset.view));
    // Pre-warm all 25 live artworks in background so ART: 25/25 LIVE updates immediately
    LIVE_25_IDS.forEach(id => {
      const im = new Image(); im.referrerPolicy = 'no-referrer';
      im.onload = () => ArtTracker.onLoad(id);
      im.onerror = () => { const b = new Image(); b.referrerPolicy = 'no-referrer'; b.onload = () => ArtTracker.onLoad(id); b.src = ART_BACKUP + id + '.jpg'; };
      im.src = ART_PRIMARY + id + '.jpg';
    });
    this.refresh();
  },
  go(view, subTab) {
    document.querySelectorAll('.nav-btn').forEach(b => b.classList.toggle('active', b.dataset.view === view));
    document.querySelectorAll('.view').forEach(s => s.classList.toggle('active', s.id === `view-${view}`));
    if (view === 'overworld') Overworld.render();
    if (view === 'sector8') Sector8.render();
    if (view === 'spire') Spire.render();
    if (view === 'gate') Gate.render();
    if (view === 'market') { if (subTab) Market.tab = subTab; Market.render(); }
    if (view === 'kiosk') { Kiosk.setTab(subTab || Kiosk.tab); }
  },
  openDistrict(opId) {
    const op = OPERATORS[opId], won = Save.d.defeated.includes(opId), unl = Save.opUnlocked(opId);
    document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
    document.querySelectorAll('.view').forEach(s => s.classList.toggle('active', s.id === 'view-district'));
    document.getElementById('district-body').innerHTML = `
      <div class="panel" style="border-color:${op.color}">
        <div class="panel-title">
          <span style="color:${op.color}">${op.icon} ${op.district.toUpperCase()} — ${op.name.toUpperCase()}</span>
          <button class="btn btn-sm" onclick="App.go('overworld')">🗺️ BACK TO MAP</button>
        </div>
        <p style="font-size:12px;color:#e5e7eb;line-height:1.5;margin-bottom:8px">${op.lore}</p>
        <div style="font-size:11.5px;color:var(--cyan);margin-bottom:12px"><strong>${op.title}:</strong> ${op.personality}</div>
        <div style="display:flex;gap:8px;flex-wrap:wrap;margin-bottom:12px">
          <button class="btn btn-gold" onclick="Duel.launch('${op.id}','standard',false)">⚔️ ${won?'STORY REMATCH (20 · 250 Cr)':'STORY MODE BATTLE (20 · 250 Cr)'}</button>
          <button class="btn btn-cyan" ${unl?'':'disabled'} onclick="Duel.launch('${op.id}','advanced',false)">⚔️ ADVANCED (30 · 450 Cr)</button>
          <button class="btn btn-purple" ${unl?'':'disabled'} onclick="Duel.launch('${op.id}','expert',false)">⚔️ EXPERT (40 · 750 Cr)</button>
        </div>
        <div style="font-size:10.5px;color:var(--silver-dim)">${unl?'All 3 Fair-Play AI tiers unlocked!':'Defeat this Operator in Story Mode to unlock Advanced (30) and Expert (40) tiers.'}</div>
      </div>
    `;
  },
  refresh() { Overworld.render(); Sector8.render(); Spire.render(); Market.render(); Gate.render(); DeckMgr.render(); Binder.render(); }
};

window.onload = () => App.init();
</script>
</body>
</html>