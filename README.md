<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>🏒 Cat Hockey MEGA</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Russo+One&display=swap');
:root{
  --bg-grad:linear-gradient(135deg,#0f0c29,#302b63,#24243e);
  --bg-solid:#1a1a2e;--text:#fff;--text-dim:#ccc;
  --box-bg:rgba(255,255,255,0.06);--box-border:rgba(255,255,255,0.12);
  --input-bg:rgba(0,0,0,0.35);--rink-ice:#d8eef8;--rink-lines:#4488cc55;
  --rink-border:#334;--hud-bg:rgba(0,0,0,0.82);
  --accent:#ff6b6b;--accent2:#ee5a24;
}
.light-theme{
  --bg-grad:linear-gradient(135deg,#e0eafc,#cfdef3);--bg-solid:#f0f4f8;
  --text:#111;--text-dim:#555;--box-bg:rgba(255,255,255,0.75);
  --box-border:rgba(0,0,0,0.12);--input-bg:rgba(255,255,255,0.92);
  --rink-ice:#fff;--rink-lines:#4488ccaa;--rink-border:#99a;
  --hud-bg:rgba(255,255,255,0.92);
}
.neon-theme{
  --bg-grad:linear-gradient(135deg,#000,#001a00,#000);--bg-solid:#000;
  --text:#0f0;--text-dim:#0a0;--box-bg:rgba(0,255,0,0.05);
  --box-border:rgba(0,255,0,0.2);--input-bg:rgba(0,0,0,0.6);
  --rink-ice:#001800;--rink-lines:#00ff0033;--rink-border:#0f0;
  --hud-bg:rgba(0,10,0,0.9);--accent:#0f0;--accent2:#0a0;
}
.blood-theme{
  --bg-grad:linear-gradient(135deg,#1a0000,#3a0000,#1a0000);--bg-solid:#100000;
  --text:#ff4444;--text-dim:#aa3333;--box-bg:rgba(255,0,0,0.06);
  --box-border:rgba(255,0,0,0.2);--input-bg:rgba(0,0,0,0.5);
  --rink-ice:#1a0505;--rink-lines:#ff000033;--rink-border:#800;
  --hud-bg:rgba(10,0,0,0.9);--accent:#f44;--accent2:#a00;
}
.galaxy-theme{
  --bg-grad:linear-gradient(135deg,#020014,#0a0028,#14003a);--bg-solid:#040010;
  --text:#e0c0ff;--text-dim:#a080cc;--box-bg:rgba(160,80,255,0.07);
  --box-border:rgba(160,80,255,0.2);--input-bg:rgba(0,0,0,0.5);
  --rink-ice:#050015;--rink-lines:#8800ff33;--rink-border:#a0f;
  --hud-bg:rgba(5,0,20,0.9);--accent:#bb44ff;--accent2:#8800cc;
}
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent;}
body{background:var(--bg-solid);color:var(--text);font-family:'Russo One',sans-serif;overflow:hidden;width:100vw;height:100vh;user-select:none;touch-action:none;}
.scr{display:none;position:absolute;inset:0;flex-direction:column;align-items:center;justify-content:center;background:var(--bg-grad);overflow-y:auto;}
.scr.on{display:flex}
h1.tt{font-size:clamp(1.8em,5vw,3em);margin-bottom:4px;text-shadow:0 0 30px var(--accent);color:var(--text);letter-spacing:.05em}
.sub{font-size:.9em;color:var(--text-dim);margin-bottom:18px}
.bx{background:var(--box-bg);border:1px solid var(--box-border);border-radius:20px;padding:26px;text-align:center;backdrop-filter:blur(14px);max-width:460px;width:94%;box-shadow:0 12px 40px rgba(0,0,0,0.4);}
.bx h2{margin-bottom:14px;font-size:1.35em;color:var(--text)}
.bx input[type=text],.bx input[type=password]{width:100%;padding:11px 14px;border:2px solid #555;border-radius:11px;background:var(--input-bg);color:var(--text);font-size:.95em;font-family:'Russo One';outline:none;margin-bottom:11px;transition:.2s}
.bx input:focus{border-color:var(--accent)}
.cats-wrap{display:flex;gap:10px;margin:10px 0;overflow-x:auto;padding-bottom:8px}
.cats-wrap::-webkit-scrollbar{height:5px}
.cats-wrap::-webkit-scrollbar-thumb{background:var(--accent);opacity:.5;border-radius:3px}
.co{flex-shrink:0;width:78px;cursor:pointer;border:3px solid transparent;border-radius:13px;padding:4px;transition:.2s}
.co:hover{border-color:var(--accent);opacity:.85;transform:scale(1.06)}
.co.sel{border-color:var(--accent);background:rgba(255,107,107,.12)}
.co canvas{width:64px;height:64px;border-radius:50%;display:block;margin:0 auto}
.co .cn{text-align:center;margin-top:3px;font-size:.68em;color:var(--text-dim)}
.btn{width:100%;padding:12px;border:2px solid rgba(255,107,107,.4);border-radius:12px;background:rgba(255,107,107,.1);color:var(--text);font-size:1em;font-family:'Russo One';cursor:pointer;transition:.2s;margin-top:4px}
.btn:hover,.btn:active{background:rgba(255,107,107,.3);border-color:var(--accent)}
.btn.red{border-color:#f44;background:rgba(255,50,50,.1)}
.btn.red:hover{background:rgba(255,50,50,.3)}
.btn.green{border-color:#4f4;background:rgba(50,255,50,.08)}
.btn.green:hover{background:rgba(50,255,50,.22)}
.btn.gold{border-color:#fc0;background:rgba(255,200,0,.08)}
.btn.gold:hover{background:rgba(255,200,0,.22)}
.err{color:#f55;font-size:.82em;margin:5px 0;min-height:16px;font-weight:bold}
.link{color:var(--accent);cursor:pointer;font-size:.82em;margin-top:7px;display:inline-block}

/* MAIN MENU BUTTONS */
.menu-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;width:100%;max-width:400px;margin-top:12px}
.menu-big{grid-column:span 2;padding:18px;border:2px solid rgba(255,107,107,.5);border-radius:16px;background:linear-gradient(135deg,rgba(255,107,107,.15),rgba(238,90,36,.08));color:var(--text);font-size:1.15em;font-family:'Russo One';cursor:pointer;transition:.25s;text-align:center;display:flex;align-items:center;justify-content:center;gap:10px}
.menu-big:hover{background:linear-gradient(135deg,rgba(255,107,107,.3),rgba(238,90,36,.2));border-color:var(--accent);transform:scale(1.02);box-shadow:0 6px 24px rgba(255,107,107,.25)}
.menu-small{padding:15px 10px;border:2px solid var(--box-border);border-radius:14px;background:var(--box-bg);color:var(--text);font-size:.88em;font-family:'Russo One';cursor:pointer;transition:.2s;text-align:center;display:flex;flex-direction:column;align-items:center;gap:5px}
.menu-small:hover{border-color:var(--accent);background:rgba(255,107,107,.08);transform:translateY(-2px)}
.menu-small .ms-icon{font-size:1.8em}
.menu-small.ranked{border-color:var(--accent);color:var(--accent)}
.menu-small:disabled{opacity:.35;pointer-events:none}

.mb{width:310px;padding:13px 18px;border:2px solid var(--box-border);border-radius:12px;background:var(--box-bg);color:var(--text);font-size:1em;font-family:'Russo One';cursor:pointer;transition:.2s;margin:4px 0;text-align:left}
.mb:hover,.mb:active{border-color:var(--accent);transform:translateX(7px);background:rgba(255,107,107,.06)}
.mb.ex:hover{border-color:#f33}
.mb.ranked{border-color:var(--accent);color:var(--accent)}
.mb:disabled{opacity:.35;pointer-events:none}

.mpi{display:flex;align-items:center;gap:10px;margin:6px 0;color:var(--text)}
.mpi canvas{width:48px;height:48px;border-radius:50%;border:2px solid var(--accent);background:#000;box-shadow:0 0 12px rgba(255,107,107,.3)}
.elo-b{background:linear-gradient(90deg,var(--accent),var(--accent2));color:#fff;padding:5px 18px;border-radius:13px;font-size:.95em;margin-bottom:4px;display:inline-block;box-shadow:0 2px 10px rgba(255,107,107,.3)}
.sp{width:40px;height:40px;border:4px solid #444;border-top-color:var(--accent);border-radius:50%;animation:sp .6s linear infinite;margin:12px auto}
@keyframes sp{to{transform:rotate(360deg)}}
.mm{font-size:.88em;color:var(--text-dim);margin:8px 0}
.hist-list{max-height:260px;overflow-y:auto;margin:8px 0;text-align:left}
.hist-item{background:var(--box-bg);border:1px solid var(--box-border);border-radius:9px;padding:9px 12px;margin-bottom:6px;font-size:.78em;display:flex;justify-content:space-between;align-items:center;color:var(--text)}
.hi-res{font-size:1.1em;font-weight:bold}.hi-res.w{color:#5f5}.hi-res.l{color:#f55}
.hi-date{font-size:.67em;color:var(--text-dim);margin-top:3px}
.hi-elo.up{color:#5f5}.hi-elo.dn{color:#f55}

/* GAME HUD */
#gameScr{background:var(--bg-solid)!important;overflow:hidden;}
.hud{position:absolute;top:8px;left:50%;transform:translateX(-50%);display:flex;align-items:center;gap:12px;background:var(--hud-bg);padding:5px 16px;border-radius:22px;border:2px solid rgba(255,107,107,.3);z-index:10;white-space:nowrap;box-shadow:0 4px 20px rgba(0,0,0,.5)}
.hud .ps{display:flex;align-items:center;gap:7px}
.hud .ps canvas{width:26px;height:26px;border-radius:50%;background:#000}
.hud .ps .nm{font-size:.72em;color:var(--text);display:block}
.hud .ps .el{font-size:.6em;color:var(--accent);display:block;margin-top:-2px}
.hud .ps .sc{font-size:1.3em;color:var(--text);font-weight:bold;margin:0 4px}
.ri{position:absolute;top:54px;left:50%;transform:translateX(-50%);font-size:.75em;color:var(--text-dim);z-index:10;white-space:nowrap}

/* TIMER — левый верхний угол */
.timer{position:absolute;top:10px;left:12px;font-size:1em;color:#f90;z-index:10;background:var(--hud-bg);padding:6px 14px;border-radius:12px;border:1.5px solid rgba(255,153,0,.4);display:flex;align-items:center;gap:5px}
.timer-icon{font-size:1em}

.ping{position:absolute;top:52px;left:12px;font-size:.72em;color:#4c4;z-index:10;background:var(--hud-bg);padding:3px 8px;border-radius:6px}

/* Пауза — красивая кнопка */
.pause-btn{position:absolute;top:10px;right:12px;background:var(--hud-bg);border:1.5px solid var(--box-border);color:var(--text);width:38px;height:38px;border-radius:10px;cursor:pointer;font-size:1.1em;z-index:10;display:flex;align-items:center;justify-content:center;transition:.2s}
.pause-btn:hover{border-color:var(--accent);background:rgba(255,107,107,.1)}
.pause-icon{display:flex;align-items:center;gap:3px}
.pause-bar{width:4px;height:16px;background:var(--text);border-radius:2px}

.mobile-pause-btn{
  position:absolute;top:10px;right:12px;
  background:rgba(0,0,0,.65);border:1.5px solid #555;color:#fff;
  width:38px;height:38px;border-radius:10px;cursor:pointer;font-size:1.1em;z-index:20;display:none;
  align-items:center;justify-content:center;
}

/* PAUSE MENU */
.pause-menu{display:none;position:absolute;inset:0;background:rgba(0,0,0,.88);z-index:30;flex-direction:column;align-items:center;justify-content:center;backdrop-filter:blur(8px)}
.pause-menu.on{display:flex}
.pause-menu h2{font-size:2em;margin-bottom:20px;color:var(--text);text-shadow:0 0 20px var(--accent)}
.pause-btn-row{display:flex;flex-direction:column;gap:9px;width:260px}
.pbtn{padding:14px 22px;border:2px solid var(--box-border);border-radius:13px;background:var(--box-bg);color:var(--text);font-family:'Russo One';font-size:1em;cursor:pointer;transition:.2s;text-align:center;width:100%}
.pbtn:hover{border-color:var(--accent);background:rgba(255,107,107,.1);transform:scale(1.03)}
.pbtn.pbtn-primary{border-color:var(--accent);background:rgba(255,107,107,.15);font-size:1.1em}
.pbtn.pbtn-danger{border-color:#f44;color:#f55}
.pbtn.pbtn-danger:hover{background:rgba(255,50,50,.2)}

.go{display:none;position:absolute;inset:0;background:rgba(0,0,0,.7);z-index:20;flex-direction:column;align-items:center;justify-content:center}
.go.on{display:flex}
.go h1{font-size:clamp(2.5em,8vw,5em);color:var(--accent);animation:gp .45s alternate infinite;text-shadow:0 0 30px var(--accent)}
@keyframes gp{to{transform:scale(1.12)}}
.wc{text-align:center;color:var(--text)}
.wc h1{font-size:clamp(1.5em,4vw,2.4em)}
.wc canvas{width:80px;height:80px;border-radius:50%;margin:8px;border:3px solid var(--accent);background:#000;box-shadow:0 0 20px rgba(255,107,107,.4)}
.elo-c.up{color:#5f5}.elo-c.dn{color:#f55}

/* COMBO */
#combo-display{
  position:absolute;top:72px;left:50%;transform:translateX(-50%);
  z-index:18;pointer-events:none;text-align:center;
  font-size:1.2em;font-weight:bold;opacity:0;transition:opacity .25s;
}
#combo-display.show{opacity:1}
#combo-display .combo-num{font-size:2em;color:#fc0;text-shadow:0 0 20px #fc0;display:block}
#combo-display .combo-lbl{font-size:.7em;color:#fa0;letter-spacing:.1em}

/* STREAKS */
#streak-bar{position:absolute;bottom:88px;left:50%;transform:translateX(-50%);z-index:14;display:flex;gap:5px;pointer-events:none}
.streak-pip{width:14px;height:14px;border-radius:50%;background:#333;border:1px solid #555;transition:.3s}
.streak-pip.on{background:var(--accent);box-shadow:0 0 8px var(--accent);border-color:var(--accent)}

/* ABILITY BAR */
.ability-bar{
  position:absolute;bottom:14px;left:50%;transform:translateX(-50%);
  display:flex;gap:7px;z-index:15;
  background:rgba(0,0,0,0.65);padding:7px 11px;border-radius:16px;
  border:1px solid rgba(255,255,255,0.1);
}
.ab-slot{
  width:56px;height:56px;border-radius:12px;border:2px solid #444;background:#0a0a0a;
  display:flex;flex-direction:column;align-items:center;justify-content:center;
  cursor:pointer;position:relative;transition:.15s;font-size:22px;
}
.ab-slot:hover{border-color:#fff5;transform:scale(1.06)}
.ab-slot.has-ability{border-color:rgba(255,107,107,.6)}
.ab-slot.ready{border-color:#5f5;box-shadow:0 0 10px #5f5a;animation:abReady 1.8s ease-in-out infinite}
@keyframes abReady{0%,100%{box-shadow:0 0 8px #5f58}50%{box-shadow:0 0 18px #5f5e}}
.ab-slot.active-glow{border-color:#fc0!important;box-shadow:0 0 20px #fc09!important;animation:none}
.ab-slot.charged{border-color:#ff0!important;box-shadow:0 0 14px #ff08;animation:chargedPulse .8s ease-in-out infinite}
@keyframes chargedPulse{0%,100%{box-shadow:0 0 10px #ff08}50%{box-shadow:0 0 22px #ff0c}}
.ab-slot .ab-cd{
  position:absolute;inset:0;background:rgba(0,0,0,.78);border-radius:10px;
  display:flex;align-items:center;justify-content:center;font-size:1em;color:#bbb;pointer-events:none;
}
.ab-slot .ab-key{position:absolute;bottom:2px;right:4px;font-size:.52em;color:#666;pointer-events:none}
.ab-slot .ab-name{
  position:absolute;bottom:calc(100%+8px);left:50%;transform:translateX(-50%);
  background:#000d;color:#fff;font-size:.6em;padding:4px 8px;border-radius:7px;
  white-space:nowrap;pointer-events:none;display:none;border:1px solid #fff2;
}
.ab-slot:hover .ab-name{display:block}

/* "Заряжен" индикатор суперудара */
.supershot-ready-hint{
  position:absolute;bottom:80px;left:50%;transform:translateX(-50%);
  background:rgba(255,200,0,.15);border:2px solid #fc0;border-radius:12px;
  padding:6px 18px;font-size:.85em;color:#fc0;z-index:16;pointer-events:none;
  white-space:nowrap;animation:chargedPulse .8s infinite;display:none;
}
.supershot-ready-hint.show{display:block}

/* MOBILE */
.mobile-abilities{position:absolute;bottom:90px;right:12px;z-index:16;display:none;flex-direction:column;gap:6px}
.mob-ab-btn{
  width:56px;height:56px;border-radius:12px;
  background:rgba(0,0,0,.55);border:2px solid #555;color:#fff;font-size:22px;
  display:flex;align-items:center;justify-content:center;cursor:pointer;position:relative;
}
.mob-ab-btn.ready{border-color:#5f5;box-shadow:0 0 8px #5f5a}
.mob-ab-btn.cooldown{opacity:.5}
.mob-ab-btn.charged{border-color:#ff0;box-shadow:0 0 12px #ff08}
.mob-ab-cd{position:absolute;font-size:.58em;bottom:2px;right:3px;color:#aaa}
.touch-indicator{
  position:absolute;pointer-events:none;z-index:14;width:42px;height:42px;border-radius:50%;
  border:2px solid rgba(255,107,107,.5);background:rgba(255,107,107,.1);
  transform:translate(-50%,-50%);display:none;animation:tPulse 1s infinite;
}
.touch-indicator.on{display:block}
@keyframes tPulse{0%,100%{transform:translate(-50%,-50%) scale(1);opacity:.8}50%{transform:translate(-50%,-50%) scale(1.4);opacity:.25}}

/* EFFECTS */
.effect-overlay{position:absolute;inset:0;pointer-events:none;z-index:18;opacity:0}
.effect-overlay.flash{animation:ef1 .32s forwards}
@keyframes ef1{0%{opacity:.7;background:#fff}100%{opacity:0;background:#fff}}
.effect-overlay.freeze-flash{animation:ef2 .42s forwards}
@keyframes ef2{0%{opacity:.6;background:#88f}100%{opacity:0;background:#88f}}
.effect-overlay.fire-flash{animation:ef3 .35s forwards}
@keyframes ef3{0%{opacity:.55;background:#f80}100%{opacity:0;background:#f80}}
.effect-overlay.purple-flash{animation:ef4 .38s forwards}
@keyframes ef4{0%{opacity:.5;background:#a0f}100%{opacity:0;background:#a0f}}

.notif{
  position:absolute;top:68px;left:50%;transform:translateX(-50%);
  background:rgba(0,0,0,.88);color:#fff;padding:7px 18px;border-radius:13px;font-size:.88em;
  z-index:26;pointer-events:none;opacity:0;transition:opacity .28s;
  border:1px solid rgba(255,255,255,.15);white-space:nowrap;
}
.notif.show{opacity:1}

/* SHOP */
.shop-grid{display:grid;grid-template-columns:1fr 1fr;gap:9px;max-height:360px;overflow-y:auto;padding:2px;margin-bottom:10px}
.shop-grid::-webkit-scrollbar{width:4px}
.shop-grid::-webkit-scrollbar-thumb{background:var(--accent);opacity:.4;border-radius:3px}
.shop-item{
  background:var(--box-bg);border:2px solid var(--box-border);border-radius:13px;padding:10px 8px;
  cursor:pointer;transition:.18s;display:flex;flex-direction:column;align-items:center;gap:3px;position:relative;
}
.shop-item:hover:not(.owned):not(.equipped){border-color:rgba(255,107,107,.5);transform:scale(1.03)}
.shop-item.owned{border-color:rgba(50,255,50,.4);background:rgba(50,255,50,.04)}
.shop-item.equipped{border-color:#5f5;background:rgba(50,255,50,.1);box-shadow:0 0 10px rgba(80,255,80,.2)}
.shop-item .si-icon{font-size:26px}
.shop-item .si-name{font-size:.72em;text-align:center;color:var(--text);font-weight:bold}
.shop-item .si-cost{font-size:.68em;color:var(--accent);margin-top:1px}
.shop-item .si-desc{font-size:.58em;color:var(--text-dim);text-align:center;line-height:1.3}
.shop-item .si-cd{font-size:.58em;color:#88f;margin-top:1px}
.shop-item .si-badge{position:absolute;top:4px;right:5px;font-size:.57em;padding:2px 5px;border-radius:5px;background:#333;color:#aaa}
.shop-item.owned .si-badge{background:#1a3a1a;color:#5f5}
.shop-item.equipped .si-badge{background:#1a4a1a;color:#4f4}
.shop-tabs{display:flex;gap:5px;margin-bottom:10px;flex-wrap:wrap}
.shop-tab{flex:1;min-width:60px;padding:6px 4px;border-radius:9px;background:var(--box-bg);border:2px solid var(--box-border);color:var(--text);cursor:pointer;font-family:'Russo One';font-size:.72em;transition:.2s;text-align:center}
.shop-tab.active{border-color:var(--accent);background:rgba(255,107,107,.1);color:var(--accent)}

/* MODAL */
.modal-overlay{display:none;position:fixed;inset:0;background:rgba(0,0,0,.75);backdrop-filter:blur(8px);z-index:100;align-items:center;justify-content:center}
.modal-overlay.on{display:flex}
.modal-box{background:var(--box-bg);border:2px solid var(--box-border);border-radius:22px;padding:28px 22px;text-align:center;backdrop-filter:blur(16px);max-width:400px;width:90%;box-shadow:0 20px 60px rgba(0,0,0,.6);animation:mPop .28s ease}
@keyframes mPop{from{transform:scale(.82);opacity:0}to{transform:scale(1);opacity:1}}
.modal-box h2{margin-bottom:10px;font-size:1.3em;color:var(--text)}
.mode-btn{width:100%;padding:15px;border:2px solid var(--box-border);border-radius:13px;background:var(--box-bg);color:var(--text);font-size:.95em;font-family:'Russo One';cursor:pointer;transition:.2s;margin:5px 0;text-align:left;display:flex;align-items:center;gap:12px}
.mode-btn:hover{border-color:var(--accent);transform:scale(1.02);background:rgba(255,107,107,.07)}
.mode-btn .mode-icon{font-size:1.8em}
.mode-btn .mode-info{flex:1}
.mode-btn .mode-name{font-size:.95em;display:block}
.mode-btn .mode-desc{font-size:.65em;color:var(--text-dim);display:block;margin-top:2px;font-family:sans-serif}
.modal-close{margin-top:10px;padding:9px 22px;border:2px solid #555;border-radius:9px;background:transparent;color:var(--text-dim);font-family:'Russo One';font-size:.85em;cursor:pointer;transition:.2s}
.modal-close:hover{border-color:#f55;color:#f55}

/* ARENA PICKER */
.arena-wrap{display:flex;gap:10px;margin:10px 0;overflow-x:auto;padding-bottom:6px}
.arena-opt{flex-shrink:0;width:90px;cursor:pointer;border:3px solid transparent;border-radius:12px;padding:5px;transition:.2s;text-align:center;background:var(--box-bg)}
.arena-opt:hover{border-color:rgba(255,107,107,.5)}
.arena-opt.sel{border-color:var(--accent)}
.arena-opt .a-prev{width:80px;height:46px;border-radius:7px;margin-bottom:4px}
.arena-opt .a-name{font-size:.62em;color:var(--text-dim)}

/* LEVEL BADGE */
.level-badge{
  display:inline-flex;align-items:center;gap:5px;
  background:linear-gradient(90deg,#6a3de8,#a855f7);
  color:#fff;padding:3px 12px;border-radius:10px;font-size:.78em;margin-bottom:4px;
}

/* SETTINGS */
.settings-row{display:flex;align-items:center;justify-content:space-between;padding:12px 16px;background:var(--box-bg);border:1px solid var(--box-border);border-radius:12px;margin-bottom:8px}
.settings-row label{font-size:.9em;color:var(--text)}
.settings-row input[type=range]{width:120px;accent-color:var(--accent)}
.theme-grid{display:grid;grid-template-columns:repeat(5,1fr);gap:8px;margin:10px 0}
.theme-btn{padding:8px 4px;border:2px solid var(--box-border);border-radius:10px;cursor:pointer;font-size:.65em;text-align:center;font-family:'Russo One';background:var(--box-bg);color:var(--text);transition:.2s}
.theme-btn:hover{border-color:var(--accent)}
.theme-btn.active{border-color:var(--accent);background:rgba(255,107,107,.12)}

/* PROFILE */
.profile-wrap{max-width:480px;width:94%}
.profile-header{display:flex;align-items:center;gap:18px;margin-bottom:16px;background:var(--box-bg);border:1px solid var(--box-border);border-radius:16px;padding:18px}
.profile-av{width:80px;height:80px;border-radius:50%;border:3px solid var(--accent);box-shadow:0 0 20px rgba(255,107,107,.3)}
.profile-info{flex:1;text-align:left}
.profile-name{font-size:1.3em;color:var(--text);display:block}
.profile-tabs{display:flex;gap:6px;margin-bottom:12px;flex-wrap:wrap}
.profile-tab{flex:1;min-width:80px;padding:8px;border:2px solid var(--box-border);border-radius:10px;background:var(--box-bg);color:var(--text);font-family:'Russo One';font-size:.75em;cursor:pointer;transition:.2s;text-align:center}
.profile-tab.active{border-color:var(--accent);background:rgba(255,107,107,.1);color:var(--accent)}
.profile-panel{display:none}.profile-panel.on{display:block}

/* SKIN SELECTOR */
.skin-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin:10px 0;max-height:300px;overflow-y:auto}
.skin-item{cursor:pointer;border:3px solid transparent;border-radius:12px;padding:5px;transition:.2s;text-align:center;background:var(--box-bg)}
.skin-item:hover{border-color:rgba(255,107,107,.5);transform:scale(1.05)}
.skin-item.sel{border-color:var(--accent);background:rgba(255,107,107,.1)}
.skin-item canvas{width:56px;height:56px;border-radius:50%;display:block;margin:0 auto}
.skin-item .sk-name{font-size:.6em;color:var(--text-dim);margin-top:3px}
.skin-item .sk-locked{font-size:.6em;color:#f90;margin-top:3px}

/* BATTLEPASS */
.bp-track{display:flex;gap:0;overflow-x:auto;padding:10px 0;position:relative}
.bp-track::-webkit-scrollbar{height:5px}
.bp-track::-webkit-scrollbar-thumb{background:var(--accent);border-radius:3px}
.bp-line{position:absolute;top:50%;left:0;right:0;height:3px;background:#333;z-index:0;transform:translateY(-50%)}
.bp-line-fill{position:absolute;top:50%;left:0;height:3px;background:var(--accent);z-index:1;transform:translateY(-50%);transition:width .5s}
.bp-tier{flex-shrink:0;width:68px;text-align:center;position:relative;z-index:2}
.bp-reward{width:52px;height:52px;border-radius:12px;border:2px solid #444;background:#111;display:flex;align-items:center;justify-content:center;font-size:1.5em;margin:0 auto;transition:.2s;cursor:pointer}
.bp-reward.earned{border-color:#fc0;background:rgba(255,200,0,.12);box-shadow:0 0 10px rgba(255,200,0,.3)}
.bp-reward.claimed{border-color:#5f5;background:rgba(50,255,50,.1)}
.bp-tier .bp-lvl{font-size:.6em;color:var(--text-dim);margin-top:4px}
.bp-tier .bp-label{font-size:.55em;color:var(--text-dim)}

/* EDITOR */
.col-picker{display:flex;justify-content:space-between;align-items:center;margin-bottom:10px;background:var(--box-bg);padding:8px 12px;border-radius:9px;color:var(--text)}
.col-picker input[type="color"]{width:40px;height:28px;border:none;border-radius:5px;cursor:pointer;background:transparent}
.shape-picker{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:10px}
.shape-btn{padding:7px 12px;border:2px solid var(--box-border);border-radius:9px;background:var(--box-bg);color:var(--text);font-family:'Russo One';font-size:.72em;cursor:pointer;transition:.2s}
.shape-btn:hover,.shape-btn.active{border-color:var(--accent);background:rgba(255,107,107,.1)}

/* MATCHMAKING */
.peer-status{margin:8px 0;padding:10px;background:var(--box-bg);border-radius:12px;font-size:.8em;color:var(--text-dim);text-align:left}
.peer-item{display:flex;align-items:center;gap:8px;padding:5px 0;border-bottom:1px solid var(--box-border)}
.peer-item:last-child{border-bottom:none}
.peer-dot{width:8px;height:8px;border-radius:50%;background:#5f5}
</style>
</head>
<body>

<!-- AUTH -->
<div id="authScr" class="scr on">
<h1 class="tt">🏒 CAT HOCKEY</h1>
<p class="sub">MEGA Edition · Вход / Регистрация</p>
<div class="bx" id="loginBox">
<h2>🔐 Вход</h2>
<input type=text id="logNick" placeholder="Никнейм" maxlength=16 autocomplete=off>
<input type=password id="logPass" placeholder="Пароль" maxlength=32 autocomplete=off>
<div class="err" id="logErr"></div>
<button class="btn" onclick="doLogin()">Войти</button>
<div class="link" onclick="toggleAuth()">Нет аккаунта? Создать →</div>
</div>
<div class="bx" id="regBox" style="display:none">
<h2>✨ Создать аккаунт</h2>
<input type=text id="regNick" placeholder="Никнейм" maxlength=16 autocomplete=off>
<input type=password id="regPass" placeholder="Мин. 4 символа" maxlength=32 autocomplete=off>
<label style="font-size:.82em;color:var(--text-dim);text-align:left;display:block;margin-bottom:4px">Выбери кота:</label>
<div class="cats-wrap">
  <div class="co sel" data-c="orange" onclick="selC(this)"><canvas id="cp1" width=64 height=64></canvas><div class="cn">Апельсин</div></div>
  <div class="co" data-c="fat" onclick="selC(this)"><canvas id="cp2" width=64 height=64></canvas><div class="cn">Пухляш</div></div>
  <div class="co" data-c="pop" onclick="selC(this)"><canvas id="cp3" width=64 height=64></canvas><div class="cn">Pop Cat</div></div>
  <div class="co" data-c="maxwell" onclick="selC(this)"><canvas id="cp4" width=64 height=64></canvas><div class="cn">Maxwell</div></div>
  <div class="co" data-c="cry" onclick="selC(this)"><canvas id="cp5" width=64 height=64></canvas><div class="cn">Плачущий</div></div>
</div>
<div class="err" id="regErr"></div>
<button class="btn" onclick="doRegister()">Зарегистрироваться</button>
<div class="link" onclick="toggleAuth()">← Уже есть аккаунт</div>
</div>
</div>

<!-- MAIN MENU -->
<div id="menuScr" class="scr">
<h1 class="tt">🏒 CAT HOCKEY</h1>
<div class="mpi"><canvas id="mAv" width=48 height=48></canvas><div><span id="mNm" style="font-size:1.1em">Игрок</span></div></div>
<div class="level-badge">⭐ Ур. <span id="mLvl">1</span> · <span id="mLvlName">Новичок</span></div>
<div class="elo-b">🏆 <span id="mElo">0</span> ELO</div>

<div class="menu-grid">
  <!-- Кнопка ИГРАТЬ — большая -->
  <button class="menu-big" onclick="openModeModal()">
    🏒 <span>ИГРАТЬ</span>
  </button>

  <button class="menu-small" onclick="showS('shopScr');renderShop()">
    <span class="ms-icon">🛒</span>
    <span>Магазин</span>
  </button>
  <button class="menu-small" onclick="openProfileScr()">
    <span class="ms-icon">👤</span>
    <span>Профиль</span>
  </button>
  <button class="menu-small" onclick="openSettings()">
    <span class="ms-icon">⚙️</span>
    <span>Настройки</span>
  </button>
  <button class="menu-small" onclick="openFriends()">
    <span class="ms-icon">🤝</span>
    <span>Друзья</span>
  </button>
  <button class="menu-small" onclick="openEloTop()">
    <span class="ms-icon">🏆</span>
    <span>Топ ELO</span>
  </button>
  <button class="menu-small" onclick="doLogout()">
    <span class="ms-icon">🔓</span>
    <span>Выйти</span>
  </button>
</div>
<div id="eloReqText" style="font-size:.76em;color:var(--text-dim);margin-top:8px"></div>
</div>

<!-- MODE MODAL (ИГРАТЬ) -->
<div class="modal-overlay" id="modeModal">
<div class="modal-box">
<h2>🎮 Выбор режима</h2>
<p style="font-size:.78em;color:var(--text-dim);margin-bottom:14px">Как хочешь сыграть?</p>
<button class="mode-btn" onclick="openSubMode('single')">
  <span class="mode-icon">🤖</span>
  <span class="mode-info">
    <span class="mode-name">Игра с ботом</span>
    <span class="mode-desc">Тренируйся, зарабатывай ELO · до +50</span>
  </span>
</button>
<button class="mode-btn" id="onlineBtn" onclick="openSubMode('online')">
  <span class="mode-icon">🌐</span>
  <span class="mode-info">
    <span class="mode-name">Рейтинговая игра</span>
    <span class="mode-desc" id="modeOnlineDesc">Нужно 200 ELO</span>
  </span>
</button>
<button class="modal-close" onclick="closeModeModal()">✕ Отмена</button>
</div>
</div>

<!-- SUB MODE MODAL (классика/способности) -->
<div class="modal-overlay" id="subModeModal">
<div class="modal-box">
<h2 id="subModeTitle">⚙️ Режим игры</h2>
<button class="mode-btn" onclick="selectMode(false)">
  <span class="mode-icon">🏒</span>
  <span class="mode-info">
    <span class="mode-name">Классический</span>
    <span class="mode-desc">Чистый хоккей. Только скилл!</span>
  </span>
</button>
<button class="mode-btn" onclick="selectMode(true)">
  <span class="mode-icon">🔥</span>
  <span class="mode-info">
    <span class="mode-name">Со способностями</span>
    <span class="mode-desc">Магия, взрывы, телепорты!</span>
  </span>
</button>
<button class="modal-close" onclick="closeSubModal()">← Назад</button>
</div>
</div>

<!-- SETTINGS -->
<div id="settingsScr" class="scr">
<div class="bx" style="max-width:440px">
<h2>⚙️ Настройки</h2>

<div class="settings-row">
  <label>🔊 Громкость</label>
  <input type=range min=0 max=100 id="volSlider" oninput="onVolumeChange(this.value)">
</div>

<div style="margin:14px 0 8px;font-size:.85em;color:var(--text-dim);text-align:left">🎨 Тема интерфейса</div>
<div class="theme-grid">
  <button class="theme-btn active" id="th0" onclick="setTheme(0)">🌙 Тёмная</button>
  <button class="theme-btn" id="th1" onclick="setTheme(1)">☀️ Светлая</button>
  <button class="theme-btn" id="th2" onclick="setTheme(2)">💚 Неон</button>
  <button class="theme-btn" id="th3" onclick="setTheme(3)">🩸 Кровь</button>
  <button class="theme-btn" id="th4" onclick="setTheme(4)">🔮 Галактика</button>
</div>

<div style="margin:14px 0 8px;font-size:.85em;color:var(--text-dim);text-align:left">🏟️ Тема арены</div>
<div class="arena-wrap" id="arenaWrap"></div>
<button class="btn green" onclick="saveArena()">✅ Применить арену</button>

<button class="btn red" style="margin-top:12px" onclick="closeSettings()">← Назад</button>
</div>
</div>

<!-- PROFILE -->
<div id="profileScr" class="scr">
<div class="profile-wrap">
  <div class="profile-header">
    <canvas id="profAv" class="profile-av" width=80 height=80></canvas>
    <div class="profile-info">
      <span class="profile-name" id="profName">Игрок</span>
      <div class="level-badge" style="margin-top:4px">⭐ Ур. <span id="profLvl">1</span> · <span id="profLvlName">Новичок</span></div>
      <div class="elo-b" style="margin-top:4px;font-size:.82em">🏆 <span id="profElo">0</span> ELO</div>
    </div>
  </div>

  <div class="profile-tabs">
    <button class="profile-tab active" onclick="profTab('skins')">🎨 Скины</button>
    <button class="profile-tab" onclick="profTab('bp')">🎫 Батлпасс</button>
    <button class="profile-tab" onclick="profTab('history')">📜 История</button>
  </div>

  <!-- СКИНЫ -->
  <div class="profile-panel bx on" id="panel-skins">
    <h2 style="font-size:1em;margin-bottom:10px">Выбери скин</h2>
    <div class="skin-grid" id="skinGrid"></div>
    <button class="btn green" onclick="applySkin()">✅ Применить</button>
  </div>

  <!-- БАТЛПАСС -->
  <div class="profile-panel bx" id="panel-bp">
    <h2 style="font-size:1em;margin-bottom:6px">🎫 Батлпасс</h2>
    <div style="font-size:.78em;color:var(--text-dim);margin-bottom:10px">Играй и получай награды! Уровень = BP XP / 100 · Макс. уровень: 20</div>
    <div id="bpContent"></div>
  </div>

  <!-- ИСТОРИЯ -->
  <div class="profile-panel bx" id="panel-history">
    <h2 style="font-size:1em;margin-bottom:10px">История матчей</h2>
    <div class="hist-list" id="profHistList"><div>Загрузка...</div></div>
  </div>

  <button class="btn red" style="margin-top:8px" onclick="showS('menuScr')">← Назад</button>
</div>
</div>

<!-- SHOP -->
<div id="shopScr" class="scr">
<div class="bx" style="max-width:520px">
<h2>🛒 Магазин способностей</h2>
<div style="margin-bottom:8px;font-size:.82em;color:var(--text-dim)">Баланс: <span id="shopElo" style="color:var(--accent);font-size:1.1em;font-weight:bold"></span> ELO</div>
<div class="shop-tabs">
  <button class="shop-tab active" onclick="setShopTab('atk')">⚔️ Атака</button>
  <button class="shop-tab" onclick="setShopTab('def')">🛡️ Защита</button>
  <button class="shop-tab" onclick="setShopTab('mov')">💨 Движение</button>
  <button class="shop-tab" onclick="setShopTab('spec')">🌟 Особые</button>
  <button class="shop-tab" onclick="setShopTab('ult')">👑 Ульты</button>
</div>
<div class="shop-grid" id="shopGrid"></div>
<div style="display:flex;gap:7px">
  <button class="btn" onclick="showS('menuScr')">← Назад</button>
  <button class="btn green" onclick="saveEquipped()">💾 Сохранить слоты</button>
</div>
<div class="err" id="shopErr" style="margin-top:5px"></div>
</div>
</div>

<!-- FRIENDS -->
<div id="friendsScr" class="scr">
<div class="bx" style="max-width:520px">
<h2>🤝 Друзья и приглашения</h2>
<div style="font-size:.76em;color:var(--text-dim);margin-bottom:8px">Твой ID: <b id="myPlayerId" style="color:var(--accent)"></b></div>
<input type=text id="friendIdInput" placeholder="ID друга (например CAT-1234AB)" maxlength=20 autocomplete=off>
<button class="btn" onclick="addFriendById()">➕ Добавить в друзья</button>
<div class="err" id="friendErr"></div>
<div style="margin-top:10px;text-align:left;font-size:.85em;color:var(--text-dim)">Список друзей:</div>
<div class="hist-list" id="friendsList"></div>
<div style="margin-top:10px;text-align:left;font-size:.85em;color:var(--text-dim)">Входящие приглашения:</div>
<div class="hist-list" id="inviteList"></div>
<button class="btn red" onclick="showS('menuScr')">← Назад</button>
</div>
</div>

<!-- ELO TOP -->
<div id="eloTopScr" class="scr">
<div class="bx" style="max-width:520px">
<h2>🏆 Топ по ELO</h2>
<div class="hist-list" id="eloTopList"><div>Загрузка...</div></div>
<button class="btn red" onclick="showS('menuScr')">← Назад</button>
</div>
</div>

<!-- MATCH -->
<div id="matchScr" class="scr">
<div class="bx">
<h2>🔍 Поиск игры</h2>
<div class="sp"></div>
<div class="mm" id="mmsg">Связь...</div>
<div id="matchModeTag" style="margin-top:6px;font-size:.8em;color:var(--accent)"></div>
<button class="btn gold" style="margin-top:8px" onclick="openEloTop()">🏆 Открыть топ ELO</button>
<div class="peer-status" id="peerStatus" style="display:none">
  <div style="margin-bottom:6px;font-size:.82em;color:var(--text)">Найдены игроки:</div>
  <div id="peerList"></div>
</div>
<button class="btn red" style="margin-top:14px" onclick="cancelMatch()">❌ Отмена</button>
</div>
</div>

<!-- GAME -->
<div id="gameScr" class="scr">
  <canvas id="gc"></canvas>
  <canvas id="fxc" style="position:absolute;inset:0;pointer-events:none;z-index:9"></canvas>
  <div class="timer" id="timerD"><span class="timer-icon">⏱</span><span id="timerTxt">10:00</span></div>
  <div class="ping" id="pingD" style="display:none">Ping: 0ms</div>
  <button class="pause-btn" id="pauseBtn" onclick="togglePause()" title="Пауза">
    <div class="pause-icon"><div class="pause-bar"></div><div class="pause-bar"></div></div>
  </button>
  <button class="mobile-pause-btn" id="mobilePauseBtn" onclick="togglePause()">
    <div class="pause-icon"><div class="pause-bar"></div><div class="pause-bar"></div></div>
  </button>
  <div class="hud">
    <div class="ps">
      <canvas id="ha1" width=26 height=26></canvas>
      <div><span class="nm" id="hn1">P1</span><span class="el" id="he1">0 ELO</span></div>
      <span class="sc" id="hs1">0</span>
    </div>
    <span style="font-size:.8em;opacity:.5;margin:0 2px">VS</span>
    <div class="ps">
      <span class="sc" id="hs2">0</span>
      <div><span class="nm" id="hn2">P2</span><span class="el" id="he2">0 ELO</span></div>
      <canvas id="ha2" width=26 height=26></canvas>
    </div>
  </div>
  <div class="ri" id="hri">Игра до 5 голов!</div>
  <div id="combo-display"><span class="combo-num" id="combo-num">x2</span><span class="combo-lbl">COMBO!</span></div>
  <div id="streak-bar"></div>
  <div class="supershot-ready-hint" id="ssHint">💥 СУПЕРУДАР ЗАРЯЖЕН — беги к шайбе!</div>
  <div class="ability-bar" id="abilityBar"></div>
  <div class="mobile-abilities" id="mobileAbilities"></div>
  <div class="touch-indicator" id="touchIndicator"></div>
  <div class="pause-menu" id="pauseMenu">
    <h2>⏸ ПАУЗА</h2>
    <div class="pause-btn-row">
      <button class="pbtn pbtn-primary" onclick="togglePause()">▶️ Продолжить</button>
      <button class="pbtn" onclick="openPauseSettings()">⚙️ Настройки</button>
      <button class="pbtn pbtn-danger" onclick="doSurrender()">🏳️ Сдаться</button>
    </div>
  </div>
  <div class="go" id="govl"><h1 id="gscr">ГОЛ!</h1></div>
  <div class="effect-overlay" id="effectOverlay"></div>
  <div class="notif" id="notif"></div>
</div>

<!-- WIN -->
<div id="winScr" class="scr">
<div class="wc">
<h1 id="wTi" style="color:var(--accent)">МАТЧ ЗАВЕРШЕН</h1>
<canvas id="wAv" width=84 height=84></canvas>
<div id="wNm" style="font-size:1.2em;margin:4px 0"></div>
<div id="wSc" style="font-size:1.6em;margin:4px 0;color:var(--accent)">0-0</div>
<div class="elo-c" id="wEl" style="margin-bottom:8px"></div>
<div id="wStats" style="font-size:.78em;color:var(--text-dim);margin-bottom:10px"></div>
<button class="mb" onclick="toMenu()">🏠 В меню</button>
</div>
</div>

<script>
// ════════════════════════════════════════════════════════
//  CONFIG
// ════════════════════════════════════════════════════════
const $ = id => document.getElementById(id);
// ⚠️ ЗАМЕНИ ТОКЕН ЗДЕСЬ на свой новый GitHub Personal Access Token
const TK = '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';
const REPO = 'A5Br0/cathockey';
const HDR = {'Authorization':'token '+TK,'Accept':'application/vnd.github.v3+json','Content-Type':'application/json'};
const MAX=5, TIME_LIMIT=600, MIN_ELO=200;
const LEVEL_NAMES=['Новичок','Игрок','Любитель','Профи','Эксперт','Мастер','Легенда','Бог'];
const LEVEL_THRESHOLDS=[0,100,250,500,900,1500,2500,4000];

const IS_MOBILE=/Android|webOS|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(navigator.userAgent)||(navigator.maxTouchPoints>1&&window.innerWidth<900);

let P={nick:'',cat:'orange',elo:0,bpXp:0,playerId:'',friends:[],invites:[],vol:70,ownedAbilities:[],equippedAbilities:['','','',''],arena:'classic',theme:0,bpClaimed:[]};
let localAuth=null, useAbilitiesMode=true;
let currentTheme=0, arenaChoice='classic';
let settingsBackTarget='menuScr';
const THEMES=['','light-theme','neon-theme','blood-theme','galaxy-theme'];
const THEME_NAMES=['🌙 Тёмная','☀️ Светлая','💚 Неон','🩸 Кровь','🔮 Галактика'];

function ensurePlayerId(){if(!P.playerId)P.playerId='CAT-'+Math.random().toString(36).slice(2,8).toUpperCase()}
function userPayload(passHash=localAuth?.passHash){return{passHash:passHash||'',cat:P.cat||'orange',elo:P.elo||0,bpXp:P.bpXp||0,playerId:P.playerId||'',friends:P.friends||[],invites:P.invites||[],vol:P.vol??70,theme:P.theme??0,ownedAbilities:P.ownedAbilities||[],equippedAbilities:P.equippedAbilities||['','','',''],arena:P.arena||'classic',bpClaimed:P.bpClaimed||[],unlockedSkins:P.unlockedSkins||[],created:Date.now()}}
async function persistUser(){
  if(!P.nick||!localAuth?.passHash)return;
  const payload=userPayload();
  // Сохраняем локально немедленно
  shadowSaveUser(P.nick,localAuth.passHash,payload);
  accountsSaveUser(P.nick,localAuth.passHash,payload);
  
  // Пробуем сохранить на сервер (GitHub)
  try{
    await saveUser(P.nick,payload);
  }catch(e){console.warn('Sync failed',e)}
}
function shadowGet(){try{return JSON.parse(localStorage.getItem('ch_shadow')||'{}')}catch(e){return {}}}
function shadowSet(v){localStorage.setItem('ch_shadow',JSON.stringify(v))}
function shadowSaveUser(nick,passHash,data){
  const sh=shadowGet();
  sh[(nick||'').toLowerCase()]={nick,passHash,data,updated:Date.now()};
  shadowSet(sh);
}
function shadowFindUser(nick){
  const sh=shadowGet();
  return sh[(nick||'').toLowerCase()]||null;
}
function accountsGet(){try{return JSON.parse(localStorage.getItem('ch_accounts')||'{}')}catch(e){return {}}}
function accountsSet(v){localStorage.setItem('ch_accounts',JSON.stringify(v))}
function accountsSaveUser(nick,passHash,data){
  const a=accountsGet();
  a[(nick||'').toLowerCase()]={nick,passHash,data,updated:Date.now()};
  accountsSet(a);
}
function accountsFindUser(nick){const a=accountsGet();return a[(nick||'').toLowerCase()]||null}

function setTheme(t){
  document.body.classList.remove(...THEMES.filter(Boolean));
  currentTheme=t;P.theme=t;saveLocal();
  if(THEMES[t])document.body.classList.add(THEMES[t]);
  document.querySelectorAll('.theme-btn').forEach((b,i)=>b.classList.toggle('active',i===t));
  persistUser();
}
function onVolumeChange(v){P.vol=+v;saveLocal();persistUser()}

// ════════════════════════════════════════════════════════
//  LEVEL SYSTEM
// ════════════════════════════════════════════════════════
function getLevel(elo){let lv=0;for(let i=0;i<LEVEL_THRESHOLDS.length;i++)if(elo>=LEVEL_THRESHOLDS[i])lv=i;return{lv:lv+1,name:LEVEL_NAMES[Math.min(lv,LEVEL_NAMES.length-1)]}}
function updateLevelUI(){const{lv,name}=getLevel(P.elo);$('mLvl').textContent=lv;$('mLvlName').textContent=name}

// ════════════════════════════════════════════════════════
//  ARENA THEMES
// ════════════════════════════════════════════════════════
const ARENAS={
  classic:{name:'Классика',ice:'#d8eef8',lines:'#4488cc55',border:'#334',goal1:'#ff3333',goal2:'#3355ff',center:'#cc4444',accent:'#4466cc'},
  night:  {name:'Ночной',ice:'#0a0a1a',lines:'#4488ff22',border:'#00f',goal1:'#ff0066',goal2:'#00ffcc',center:'#0066ff',accent:'#0044ff'},
  fire:   {name:'Огненный',ice:'#1a0500',lines:'#ff440033',border:'#f60',goal1:'#ff2200',goal2:'#ff8800',center:'#ff4400',accent:'#ff6600'},
  neon:   {name:'Неон',ice:'#050510',lines:'#00ff8833',border:'#0f0',goal1:'#ff00ff',goal2:'#00ffff',center:'#00ff88',accent:'#00ffaa'},
  snow:   {name:'Снег',ice:'#f0f8ff',lines:'#aabbdd55',border:'#99b',goal1:'#cc4466',goal2:'#4466cc',center:'#6688aa',accent:'#5577bb'},
  galaxy: {name:'Галактика',ice:'#080012',lines:'#8800ff33',border:'#a0f',goal1:'#ff44aa',goal2:'#44aaff',center:'#8844ff',accent:'#aa55ff'},
};
let selectedArena='classic';
function openSettings(from='menuScr'){settingsBackTarget=from;showS('settingsScr');$('volSlider').value=P.vol??70;renderArenaWrap();document.querySelectorAll('.theme-btn').forEach((b,i)=>b.classList.toggle('active',i===currentTheme))}
function renderArenaWrap(){
  const w=$('arenaWrap');w.innerHTML='';
  Object.entries(ARENAS).forEach(([k,a])=>{
    const d=document.createElement('div');
    d.className='arena-opt'+(k===selectedArena?' sel':'');
    const c=document.createElement('canvas');c.className='a-prev';c.width=80;c.height=46;
    const cx2=c.getContext('2d');cx2.fillStyle=a.ice;cx2.fillRect(0,0,80,46);
    cx2.strokeStyle=a.goal1;cx2.lineWidth=2;cx2.strokeRect(0,10,5,26);
    cx2.strokeStyle=a.goal2;cx2.strokeRect(75,10,5,26);
    cx2.strokeStyle=a.center;cx2.lineWidth=1;cx2.beginPath();cx2.moveTo(40,0);cx2.lineTo(40,46);cx2.stroke();
    cx2.beginPath();cx2.arc(40,23,10,0,Math.PI*2);cx2.stroke();
    d.appendChild(c);
    const n=document.createElement('div');n.className='a-name';n.textContent=a.name;d.appendChild(n);
    d.onclick=()=>{selectedArena=k;renderArenaWrap()};
    w.appendChild(d);
  });
}
function closeSettings(){
  if(settingsBackTarget==='gamePause'){
    showS('gameScr');
    G.pause=true;
    $('pauseMenu').classList.add('on');
    return;
  }
  showS('menuScr');
}
function saveArena(){P.arena=arenaChoice=selectedArena;saveLocal();closeSettings()}

// ════════════════════════════════════════════════════════
//  BATTLEPASS
// ════════════════════════════════════════════════════════
const BP_REWARDS=[
  {lv:1,icon:'🧤',name:'Перчатки',type:'cosmetic'},
  {lv:2,icon:'💰',name:'+50 ELO',type:'elo',val:50},
  {lv:3,icon:'🐱',name:'Скин Призрак',type:'skin',val:'ghost_skin'},
  {lv:4,icon:'💰',name:'+100 ELO',type:'elo',val:100},
  {lv:5,icon:'🌟',name:'Скин Звезда',type:'skin',val:'star_skin'},
  {lv:6,icon:'💥',name:'Способность Хаос',type:'ability',val:'chaos'},
  {lv:7,icon:'💰',name:'+200 ELO',type:'elo',val:200},
  {lv:8,icon:'🔮',name:'Скин Магия',type:'skin',val:'magic_skin'},
  {lv:9,icon:'💰',name:'+300 ELO',type:'elo',val:300},
  {lv:10,icon:'👑',name:'Скин Король',type:'skin',val:'king_skin'},
  {lv:11,icon:'⚡',name:'Способность Молния',type:'ability',val:'dash'},
  {lv:12,icon:'💰',name:'+400 ELO',type:'elo',val:400},
  {lv:13,icon:'🧊',name:'Способность Заморозка',type:'ability',val:'freeze'},
  {lv:14,icon:'🏒',name:'Способность Суперудар',type:'ability',val:'supershot'},
  {lv:15,icon:'💰',name:'+500 ELO',type:'elo',val:500},
  {lv:16,icon:'🌀',name:'Способность Телепорт',type:'ability',val:'teleport'},
  {lv:17,icon:'💰',name:'+600 ELO',type:'elo',val:600},
  {lv:18,icon:'🛡️',name:'Способность Щит+',type:'ability',val:'shield'},
  {lv:19,icon:'💰',name:'+800 ELO',type:'elo',val:800},
  {lv:20,icon:'🏆',name:'Способность Таймварп',type:'ability',val:'timewarp'},
];
function getBpLevel(){return Math.min(20,Math.floor((P.bpXp||0)/100))}
function renderBP(){
  const bpLv=getBpLevel();
  const frac=Math.min(1,((P.bpXp||0)%100)/100);
  let html=`<div style="margin-bottom:10px;font-size:.82em;color:var(--text-dim)">Твой уровень BP: <b style="color:var(--accent)">${bpLv}</b> / 20 &nbsp;·&nbsp; ${P.bpXp||0} BP XP</div>`;
  html+=`<div style="position:relative;margin-bottom:16px">
  <div style="height:6px;background:#333;border-radius:3px"><div style="height:6px;background:var(--accent);border-radius:3px;width:${frac*100}%;transition:width .5s"></div></div>
  </div>`;
  html+=`<div style="display:flex;gap:6px;overflow-x:auto;padding-bottom:8px">`;
  BP_REWARDS.forEach(r=>{
    const earned=bpLv>=r.lv;
    const claimed=(P.bpClaimed||[]).includes(r.lv);
    let cls=claimed?'bp-reward claimed':earned?'bp-reward earned':'bp-reward';
    let btn=earned&&!claimed?`onclick="claimBP(${r.lv})"style="cursor:pointer"`:' ';
    html+=`<div style="flex-shrink:0;width:68px;text-align:center">
      <div class="${cls}" ${btn} title="${r.name}">${r.icon}</div>
      <div style="font-size:.55em;color:var(--text-dim);margin-top:3px">Ур.${r.lv}</div>
      <div style="font-size:.52em;color:${earned?'#5f5':'#666'};margin-top:1px">${r.name}</div>
    </div>`;
  });
  html+=`</div>`;
  $('bpContent').innerHTML=html;
}
function claimBP(lv){
  const r=BP_REWARDS.find(x=>x.lv===lv);if(!r)return;
  if(!P.bpClaimed)P.bpClaimed=[];
  if(P.bpClaimed.includes(lv))return;
  P.bpClaimed.push(lv);
  if(r.type==='elo'){P.elo+=r.val;updateLevelUI()}
  if(r.type==='skin'&&!P.unlockedSkins)P.unlockedSkins=[];
  if(r.type==='skin')P.unlockedSkins.push(r.val);
  if(r.type==='ability'&&!P.ownedAbilities.includes(r.val))P.ownedAbilities.push(r.val);
  saveLocal();
  persistUser();
  renderBP();
  showNotif('🎁 Получено: '+r.name);
}

// ════════════════════════════════════════════════════════
//  SKINS
// ════════════════════════════════════════════════════════
const PRESET_SKINS=[
  {id:'orange',name:'Апельсин',img:'orange',free:true},
  {id:'fat',name:'Пухляш',img:'fat',free:true},
  {id:'pop',name:'Pop Cat',img:'pop',free:true},
  {id:'maxwell',name:'Maxwell',img:'maxwell',free:true},
  {id:'cry',name:'Плачущий',img:'cry',free:true},
  {id:'ghost_skin',name:'Призрак',gen:{b:'#aaaaff',e:'#ffffff',d:'#6666cc'},bp:3},
  {id:'star_skin',name:'Звезда',gen:{b:'#ffdd00',e:'#ff8800',d:'#cc6600'},bp:5},
  {id:'magic_skin',name:'Магия',gen:{b:'#cc44ff',e:'#00ffcc',d:'#6600aa'},bp:8},
  {id:'king_skin',name:'Король',gen:{b:'#ffd700',e:'#ff4444',d:'#aa0000'},bp:10},
  {id:'ice_skin',name:'Лёд',gen:{b:'#aaddff',e:'#0088ff',d:'#004488'}},
  {id:'fire_skin',name:'Огонь',gen:{b:'#ff4400',e:'#ffcc00',d:'#880000'}},
  {id:'dark_skin',name:'Тёмный',gen:{b:'#222244',e:'#8888ff',d:'#111122'}},
];
let selectedSkinId='orange';
function isSkinUnlocked(s){
  if(s.free)return true;
  if(s.bp&&getBpLevel()>=s.bp)return true;
  if(P.unlockedSkins&&P.unlockedSkins.includes(s.id))return true;
  return false;
}
function renderSkinGrid(){
  const g=$('skinGrid');
  g.innerHTML=PRESET_SKINS.map(s=>{
    const unlocked=isSkinUnlocked(s);
    const isSelected=selectedSkinId===s.id;
    const id=`sc_${s.id}`;
    return`<div class="skin-item${isSelected?' sel':''}" onclick="selectSkinItem('${s.id}')">
      <canvas id="${id}" width=56 height=56></canvas>
      <div class="sk-name">${s.name}</div>
      ${!unlocked?`<div class="sk-locked">🔒 BP ${s.bp}</div>`:''}
    </div>`;
  }).join('');
  // Draw canvases
  setTimeout(()=>{
    PRESET_SKINS.forEach(s=>{
      const c=document.getElementById(`sc_${s.id}`);
      if(!c)return;
      const img=s.img?IMGS[s.img]:cI(s.gen);
      if(img&&img.complete)dC(c,img);
      else if(img)img.onload=()=>dC(c,img);
    });
  },50);
}
function selectSkinItem(id){
  selectedSkinId=id;
  renderSkinGrid();
}
function applySkin(){
  const s=PRESET_SKINS.find(x=>x.id===selectedSkinId);
  if(!s)return;
  if(!isSkinUnlocked(s)){showNotif('🔒 Скин заблокирован!');return}
  P.cat=s.img?s.img:s.gen;
  saveLocal();
  const i=cI(P.cat);if(i.complete)dC($('mAv'),i);else i.onload=()=>dC($('mAv'),i);
  if(i.complete)dC($('profAv'),i);else i.onload=()=>dC($('profAv'),i);
  persistUser();
  showNotif('✅ Скин применён: '+s.name);
}

// ════════════════════════════════════════════════════════
//  PROFILE
// ════════════════════════════════════════════════════════
let currentProfTab='skins';
function profTab(t){
  currentProfTab=t;
  document.querySelectorAll('.profile-tab').forEach((b,i)=>b.classList.toggle('active',['skins','bp','history'][i]===t));
  document.querySelectorAll('.profile-panel').forEach(p=>p.classList.remove('on'));
  $('panel-'+t).classList.add('on');
  if(t==='skins'){selectedSkinId=typeof P.cat==='string'?P.cat:'custom';renderSkinGrid()}
  if(t==='bp')renderBP();
  if(t==='history')loadProfHistory();
}
async function loadProfHistory(){
  $('profHistList').innerHTML='<div>Загрузка...</div>';
  const h=await getHistory(P.nick);
  if(!h.length){$('profHistList').innerHTML='<div style="color:var(--text-dim)">Нет матчей</div>';return}
  $('profHistList').innerHTML=h.map(h=>{const w=h.myScore>h.oppScore;const d=new Date(h.date);return`<div class="hist-item"><div><div class="hi-res ${w?'w':'l'}">${w?'ПОБЕДА':'ПОРАЖЕНИЕ'}</div><div>vs ${h.opp} (${h.mode})</div><div class="hi-date">${d.toLocaleDateString('ru')}</div></div><div><div>${h.myScore}-${h.oppScore}</div><div class="hi-elo ${h.elo>0?'up':'dn'}">${h.elo>0?'+':''}${h.elo}</div></div></div>`}).join('');
}
function openProfileScr(){
  $('profName').textContent=P.nick;
  const{lv,name}=getLevel(P.elo);$('profLvl').textContent=lv;$('profLvlName').textContent=name;
  $('profElo').textContent=P.elo;
  const i=cI(P.cat);if(i.complete)dC($('profAv'),i);else i.onload=()=>dC($('profAv'),i);
  profTab('skins');
  showS('profileScr');
}

// ════════════════════════════════════════════════════════
//  FRIENDS / INVITES / ELO TOP
// ════════════════════════════════════════════════════════
function openFriends(){
  ensurePlayerId();
  $('myPlayerId').textContent=P.playerId;
  renderFriends();
  showS('friendsScr');
}
function renderFriends(){
  const fl=$('friendsList');
  if(!P.friends?.length)fl.innerHTML='<div style="color:var(--text-dim)">Нет друзей</div>';
  else fl.innerHTML=P.friends.map((f,idx)=>{
    const safeNick=f.nick.replace(/'/g,"\\'");
    return`<div class="hist-item"><div><b>${f.nick}</b><div class="hi-date">${f.playerId||'—'}</div></div><div style="display:flex;gap:5px"><button class="btn green" style="width:auto;padding:6px 10px;margin:0" onclick="sendLobbyInvite('${safeNick}')">📨</button><button class="btn red" style="width:auto;padding:6px 10px;margin:0" onclick="removeFriend(${idx})">✕</button></div></div>`;
  }).join('');
  const il=$('inviteList');
  const active=(P.invites||[]).filter(i=>Date.now()-i.ts<180000);
  if(!active.length)il.innerHTML='<div style="color:var(--text-dim)">Нет приглашений</div>';
  else il.innerHTML=active.map((i,idx)=>`<div class="hist-item"><div><b>${i.from}</b><div class="hi-date">${new Date(i.ts).toLocaleTimeString('ru-RU')}</div></div><button class="btn green" style="width:auto;padding:6px 10px;margin:0" onclick="acceptInvite(${idx})">✅ Принять</button></div>`).join('');
}
function removeFriend(idx){
  if(!P.friends||idx<0||idx>=P.friends.length)return;
  const name=P.friends[idx].nick;
  P.friends.splice(idx,1);
  saveLocal();persistUser();renderFriends();
  showNotif('Удалён из друзей: '+name);
}
async function listAllUsernames(forceScan=false){
  // Сначала пробуем индекс (быстрый путь)
  if(!forceScan){
    try{
      const idx=await repoGet('users/_index.json');
      if(idx&&Array.isArray(idx.json)&&idx.json.length>0){
        return{names:idx.json,ok:true,fromIndex:true};
      }
    }catch(e){}
  }
  // Фоллбек: сканируем директорию
  let page=1,names=[],ok=false;
  while(page<20){
    const r=await ghFetch(`${REPO_API}/users?per_page=100&page=${page}`,{headers:HDR,cache:'no-store'});
    if(!r.ok)break;
    ok=true;
    const files=await r.json();
    const chunk=files.filter(f=>f.name.endsWith('.json')&&f.name!=='_index.json'&&f.name!=='.gitkeep').map(f=>{
      const base=f.name.replace('.json','');
      try{return decodeURIComponent(base)}catch(e){return base}
    });
    names=names.concat(chunk);
    if(files.length<100)break;
    page++;
  }
  return{names,ok,fromIndex:false};
}
async function addFriendById(){
  const raw=$('friendIdInput').value.trim();
  $('friendErr').textContent='';
  if(!raw)return $('friendErr').textContent='Введи ник или ID';
  if(!P.friends)P.friends=[];

  const isId=raw.toUpperCase().startsWith('CAT-');

  $('friendErr').textContent='Поиск...';

  if(!isId){
    // --- Поиск по нику ---
    // Шаг 1: прямой запрос к файлу (пробуем как написано и lowercase)
    const attempts=[raw, raw.toLowerCase()];
    for(const attempt of attempts){
      const u=await getUser(attempt);
      if(u){
        const nick=u.nick||attempt;
        if(nick.toLowerCase()===P.nick.toLowerCase())return $('friendErr').textContent='Нельзя добавить себя';
        if(!P.friends.find(f=>f.nick.toLowerCase()===nick.toLowerCase()))
          P.friends.push({nick,playerId:u.playerId||'—'});
        saveLocal();persistUser();renderFriends();
        $('friendIdInput').value='';$('friendErr').textContent='';
        return showNotif('🤝 '+nick+' добавлен!');
      }
    }
    // Шаг 2: сканирование директории
    $('friendErr').textContent='Сканирование...';
    const scan=await listAllUsernames(true);
    if(!scan.ok)return $('friendErr').textContent='Ошибка GitHub API. Попробуй позже.';
    const match=scan.names.find(n=>n.toLowerCase()===raw.toLowerCase());
    if(!match)return $('friendErr').textContent='Игрок "'+raw+'" не найден';
    if(match.toLowerCase()===P.nick.toLowerCase())return $('friendErr').textContent='Нельзя добавить себя';
    const u=await getUser(match);
    if(!u)return $('friendErr').textContent='Ошибка загрузки профиля игрока';
    if(!P.friends.find(f=>f.nick.toLowerCase()===match.toLowerCase()))
      P.friends.push({nick:match,playerId:u.playerId||'—'});
    saveLocal();persistUser();renderFriends();
    $('friendIdInput').value='';$('friendErr').textContent='';
    return showNotif('🤝 '+match+' добавлен!');
  }

  // --- Поиск по CAT-ID ---
  const fid=raw.toUpperCase();
  if(fid===P.playerId)return $('friendErr').textContent='Это твой ID';
  const scan=await listAllUsernames(true);
  if(!scan.ok)return $('friendErr').textContent='Ошибка GitHub API. Попробуй позже.';
  for(const nick of scan.names){
    const u=await getUser(nick);
    if(u?.playerId===fid){
      if(!P.friends.find(f=>f.playerId===fid))
        P.friends.push({nick,playerId:fid});
      saveLocal();persistUser();renderFriends();
      $('friendIdInput').value='';$('friendErr').textContent='';
      return showNotif('🤝 '+nick+' добавлен!');
    }
  }
  $('friendErr').textContent='Игрок с ID "'+fid+'" не найден';
}
async function sendLobbyInvite(friendNick){
  if(!await initDB())return showNotif('Ошибка сервера');
  const sessionId='inv'+Date.now().toString(36)+Math.random().toString(36).slice(2,5);
  const lobbyFile=`lobby_${sessionId}.json`;
  const myTs=Date.now();
  await lobbyPut(lobbyFile,{sessionId,p:{nick:P.nick,cat:P.cat,elo:P.elo},abilities:useAbilitiesMode,ts:myTs,privateFor:friendNick});
  const u=await getUser(friendNick);
  if(!u)return showNotif('Друг не найден');
  const invites=(u.invites||[]).filter(i=>Date.now()-i.ts<180000);
  invites.unshift({from:P.nick,lobbyFile,sessionId,abilities:useAbilitiesMode,ts:Date.now()});
  await saveUser(friendNick,{...u,invites});
  showNotif('📨 Приглашение отправлено');
}
function acceptInvite(idx){
  const active=(P.invites||[]).filter(i=>Date.now()-i.ts<180000);
  const inv=active[idx];if(!inv)return;
  P.invites=(P.invites||[]).filter(i=>i!==inv);saveLocal();persistUser();
  showS('menuScr');
  goMatch(inv);
}
async function openEloTop(){
  showS('eloTopScr');
  $('eloTopList').innerHTML='<div>Загрузка...</div>';
  const listed=await listAllUsernames();
  if(!listed.ok){$('eloTopList').innerHTML='<div>Ошибка сети/лимит GitHub</div>';return}
  if(!listed.names.length){$('eloTopList').innerHTML='<div>Нет данных игроков</div>';return}
  
  // Вместо последовательных getUser, используем более быстрый метод (если есть индекс)
  // Но так как индекса нет, оптимизируем текущий процесс
  const users=[];
  const promises=listed.names.slice(0,50).map(async nick=>{
    const u=await getUser(nick);
    if(u) return {nick,elo:u.elo||0};
    return null;
  });
  
  const results=await Promise.all(promises);
  results.forEach(u=>{if(u)users.push(u)});

  if(!users.find(u=>u.nick===P.nick))users.push({nick:P.nick,elo:P.elo||0});
  users.sort((a,b)=>b.elo-a.elo);
  $('eloTopList').innerHTML=users.slice(0,50).map((u,i)=>`<div class="hist-item"><div>#${i+1} <b>${u.nick}</b></div><div class="elo-b" style="margin:0;padding:2px 8px;font-size:.75em">${u.elo} ELO</div></div>`).join('')||'<div>Пусто</div>';
}

// ════════════════════════════════════════════════════════
//  PARTICLES
// ════════════════════════════════════════════════════════
let particles=[];
let fxCanvas,fxCtx;
function initFX(){fxCanvas=$('fxc');fxCtx=fxCanvas.getContext('2d');fxCanvas.width=innerWidth;fxCanvas.height=innerHeight}
function spawnParticles(x,y,color,count=18,speed=180,size=5,life=0.6){for(let i=0;i<count;i++){const a=Math.random()*Math.PI*2,s=speed*(0.4+Math.random()*0.9);particles.push({x,y,vx:Math.cos(a)*s,vy:Math.sin(a)*s,life,maxLife:life,size:size*(0.5+Math.random()),color})}}
function spawnGoalParticles(side){const w=cv?cv.width:innerWidth,h=cv?cv.height:innerHeight;const x=side===1?w:0,y=h/2;const col=side===1?'#5f5':'#f55';for(let i=0;i<60;i++){const a=Math.random()*Math.PI*2,s=200+Math.random()*400;particles.push({x,y,vx:Math.cos(a)*s,vy:Math.sin(a)*s,life:1.2,maxLife:1.2,size:4+Math.random()*8,color:col,gravity:200})}}
function spawnTrail(x,y,col){particles.push({x,y,vx:(Math.random()-.5)*30,vy:(Math.random()-.5)*30,life:.3,maxLife:.3,size:4+Math.random()*3,color:col,trail:true})}
function updateFX(dt){
  if(!fxCanvas||!fxCtx)return;
  fxCanvas.width=cv?cv.width:innerWidth;fxCanvas.height=cv?cv.height:innerHeight;
  fxCtx.clearRect(0,0,fxCanvas.width,fxCanvas.height);
  particles=particles.filter(p=>{
    p.life-=dt;if(p.life<=0)return false;
    p.x+=p.vx*dt;p.y+=p.vy*dt;
    if(p.gravity)p.vy+=p.gravity*dt;
    if(!p.trail){p.vx*=0.92;p.vy*=0.92;}
    const alpha=p.life/p.maxLife;
    fxCtx.save();fxCtx.globalAlpha=alpha*(p.trail?0.5:0.85);
    fxCtx.fillStyle=p.color;fxCtx.beginPath();fxCtx.arc(p.x,p.y,p.size,0,Math.PI*2);fxCtx.fill();
    fxCtx.restore();return true;
  });
}

// ════════════════════════════════════════════════════════
//  COMBO SYSTEM
// ════════════════════════════════════════════════════════
let comboCount=0,comboTimer=0,goalStreak=0;
function addCombo(){comboCount++;comboTimer=3.5;$('combo-num').textContent='x'+comboCount;$('combo-display').classList.add('show');if(comboCount>=3)playCombo(comboCount);updateStreakBar()}
function resetCombo(){comboCount=0;comboTimer=0;$('combo-display').classList.remove('show')}
function updateCombo(dt){if(comboTimer>0){comboTimer-=dt;if(comboTimer<=0)resetCombo()}}
function updateStreakBar(){const bar=$('streak-bar');bar.innerHTML='';for(let i=0;i<5;i++){const d=document.createElement('div');d.className='streak-pip'+(i<goalStreak?' on':'');bar.appendChild(d)}}

// ════════════════════════════════════════════════════════
//  AUDIO — приятные синтезированные звуки
// ════════════════════════════════════════════════════════
let ac=null;
function ia(){try{if(!ac)ac=new(window.AudioContext||window.webkitAudioContext)()}catch(e){}}
function vol(){return((P.vol??70)/100)*.3}

// Базовый тон с огибающей
function sn(f,d,t='sine',v=1){
  if(!ac||(P.vol??70)===0)return;
  try{
    const o=ac.createOscillator(),g=ac.createGain();
    o.type=t;o.frequency.value=f;
    g.gain.setValueAtTime(vol()*v,ac.currentTime);
    g.gain.exponentialRampToValueAtTime(.001,ac.currentTime+d);
    o.connect(g);g.connect(ac.destination);o.start();o.stop(ac.currentTime+d);
  }catch(e){}
}

// Приятный удар шайбой — короткий "тюк" с гармониками
function playHitSound(){
  if(!ac||(P.vol??70)===0)return;
  try{
    const now=ac.currentTime;
    // Основной тон
    const o=ac.createOscillator(),g=ac.createGain();
    o.type='sine';o.frequency.setValueAtTime(380,now);o.frequency.exponentialRampToValueAtTime(120,now+.07);
    g.gain.setValueAtTime(vol()*.7,now);g.gain.exponentialRampToValueAtTime(.001,now+.09);
    o.connect(g);g.connect(ac.destination);o.start(now);o.stop(now+.1);
    // Щелчок
    const o2=ac.createOscillator(),g2=ac.createGain();
    o2.type='triangle';o2.frequency.value=900;
    g2.gain.setValueAtTime(vol()*.35,now);g2.gain.exponentialRampToValueAtTime(.001,now+.04);
    o2.connect(g2);g2.connect(ac.destination);o2.start(now);o2.stop(now+.05);
  }catch(e){}
}

// Приятный гол — восходящая фанфара
function playGoalSound(){
  if(!ac||(P.vol??70)===0)return;
  try{
    const now=ac.currentTime;
    const notes=[523,659,784,1047];
    notes.forEach((f,i)=>{
      const o=ac.createOscillator(),g=ac.createGain();
      o.type='sine';o.frequency.value=f;
      const t=now+i*.12;
      g.gain.setValueAtTime(0,t);g.gain.linearRampToValueAtTime(vol()*.6,t+.04);
      g.gain.exponentialRampToValueAtTime(.001,t+.28);
      o.connect(g);g.connect(ac.destination);o.start(t);o.stop(t+.3);
      // Добавляем квинту
      const o2=ac.createOscillator(),g2=ac.createGain();
      o2.type='triangle';o2.frequency.value=f*1.5;
      g2.gain.setValueAtTime(0,t);g2.gain.linearRampToValueAtTime(vol()*.18,t+.04);
      g2.gain.exponentialRampToValueAtTime(.001,t+.22);
      o2.connect(g2);g2.connect(ac.destination);o2.start(t);o2.stop(t+.25);
    });
  }catch(e){}
}

// Стена/отскок
function playWallSound(){
  if(!ac||(P.vol??70)===0)return;
  try{
    const now=ac.currentTime;
    const o=ac.createOscillator(),g=ac.createGain();
    o.type='sine';o.frequency.setValueAtTime(260,now);o.frequency.exponentialRampToValueAtTime(100,now+.06);
    g.gain.setValueAtTime(vol()*.45,now);g.gain.exponentialRampToValueAtTime(.001,now+.07);
    o.connect(g);g.connect(ac.destination);o.start(now);o.stop(now+.08);
  }catch(e){}
}

// Приятный звук заморозки — снежинка
function playFreezeSound(){
  if(!ac||(P.vol??70)===0)return;
  try{
    const now=ac.currentTime;
    for(let i=0;i<5;i++){
      const o=ac.createOscillator(),g=ac.createGain();
      o.type='sine';o.frequency.value=1200+i*300+Math.random()*200;
      const t=now+i*.04;
      g.gain.setValueAtTime(0,t);g.gain.linearRampToValueAtTime(vol()*.22,t+.02);
      g.gain.exponentialRampToValueAtTime(.001,t+.18);
      o.connect(g);g.connect(ac.destination);o.start(t);o.stop(t+.2);
    }
  }catch(e){}
}

// Телепорт/блинк — whoosh
function playBlink(){
  if(!ac||(P.vol??70)===0)return;
  try{
    const now=ac.currentTime;
    const o=ac.createOscillator(),g=ac.createGain();
    o.type='sine';o.frequency.setValueAtTime(200,now);o.frequency.exponentialRampToValueAtTime(1800,now+.15);
    g.gain.setValueAtTime(vol()*.4,now);g.gain.exponentialRampToValueAtTime(.001,now+.18);
    o.connect(g);g.connect(ac.destination);o.start(now);o.stop(now+.2);
  }catch(e){}
}

// Суперудар — мощный аккорд
function playSuperShot(){
  if(!ac||(P.vol??70)===0)return;
  try{
    const now=ac.currentTime;
    [110,220,330,440].forEach((f,i)=>{
      const o=ac.createOscillator(),g=ac.createGain();
      o.type='sawtooth';o.frequency.value=f;
      g.gain.setValueAtTime(vol()*.28,now);g.gain.exponentialRampToValueAtTime(.001,now+.35);
      o.connect(g);g.connect(ac.destination);o.start(now);o.stop(now+.4);
    });
  }catch(e){}
}

// Турбо / ускорение
function playSpeedBoost(){
  if(!ac||(P.vol??70)===0)return;
  try{
    const now=ac.currentTime;
    const o=ac.createOscillator(),g=ac.createGain();
    o.type='sawtooth';o.frequency.setValueAtTime(300,now);o.frequency.exponentialRampToValueAtTime(800,now+.12);
    g.gain.setValueAtTime(vol()*.35,now);g.gain.exponentialRampToValueAtTime(.001,now+.15);
    o.connect(g);g.connect(ac.destination);o.start(now);o.stop(now+.18);
  }catch(e){}
}

// Ульта — эпичный звук
function playUlt(){
  if(!ac||(P.vol??70)===0)return;
  try{
    const now=ac.currentTime;
    [55,110,165,220,330].forEach((f,i)=>{
      const o=ac.createOscillator(),g=ac.createGain();
      o.type=i%2?'sawtooth':'square';o.frequency.value=f;
      const t=now+i*.05;
      g.gain.setValueAtTime(0,t);g.gain.linearRampToValueAtTime(vol()*.25,t+.04);
      g.gain.exponentialRampToValueAtTime(.001,t+.5);
      o.connect(g);g.connect(ac.destination);o.start(t);o.stop(t+.55);
    });
  }catch(e){}
}

// Щит
function playShield(){
  if(!ac||(P.vol??70)===0)return;
  try{
    const now=ac.currentTime;
    const o=ac.createOscillator(),g=ac.createGain();
    o.type='triangle';o.frequency.setValueAtTime(600,now);o.frequency.exponentialRampToValueAtTime(300,now+.2);
    g.gain.setValueAtTime(vol()*.4,now);g.gain.exponentialRampToValueAtTime(.001,now+.22);
    o.connect(g);g.connect(ac.destination);o.start(now);o.stop(now+.25);
    // Высокая нотка сверху
    const o2=ac.createOscillator(),g2=ac.createGain();
    o2.type='sine';o2.frequency.value=1200;
    g2.gain.setValueAtTime(vol()*.2,now);g2.gain.exponentialRampToValueAtTime(.001,now+.1);
    o2.connect(g2);g2.connect(ac.destination);o2.start(now);o2.stop(now+.12);
  }catch(e){}
}

// Комбо
function playCombo(count){
  if(!ac||(P.vol??70)===0)return;
  const f=440+count*55;
  try{
    const now=ac.currentTime;
    const o=ac.createOscillator(),g=ac.createGain();
    o.type='sine';o.frequency.value=f;
    g.gain.setValueAtTime(vol()*.35,now);g.gain.exponentialRampToValueAtTime(.001,now+.18);
    o.connect(g);g.connect(ac.destination);o.start(now);o.stop(now+.2);
  }catch(e){}
}

function playAbilitySound(type){
  if(type==='atk')sn(520,.12,'triangle',.45);
  else if(type==='def')playShield();
  else if(type==='mov')playBlink();
  else if(type==='spec')sn(460,.14,'triangle',.45);
  else if(type==='ult')playUlt();
  else sn(440,.1,'sine',.3);
}

// ════════════════════════════════════════════════════════
//  SVG CATS
// ════════════════════════════════════════════════════════
const SV1=`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 200"><defs><radialGradient id="a" cx="50%" cy="45%"><stop offset="0%" stop-color="#FFB347"/><stop offset="100%" stop-color="#FF8C00"/></radialGradient></defs><circle cx="100" cy="100" r="95" fill="url(#a)"/><ellipse cx="100" cy="88" rx="58" ry="48" fill="#C8C8C8"/><circle cx="78" cy="80" r="15" fill="#fff"/><circle cx="122" cy="80" r="15" fill="#fff"/><circle cx="80" cy="81" r="9" fill="#6B3A0A"/><circle cx="124" cy="81" r="9" fill="#6B3A0A"/><circle cx="82" cy="78" r="3.5" fill="#fff"/><circle cx="126" cy="78" r="3.5" fill="#fff"/><ellipse cx="100" cy="96" rx="7" ry="5" fill="#FFB6C1"/><path d="M92 101Q100 109 108 101" stroke="#888" stroke-width="2" fill="none"/></svg>`;
const SV2=`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 200"><defs><radialGradient id="b" cx="50%" cy="50%"><stop offset="0%" stop-color="#FAF0E6"/><stop offset="100%" stop-color="#DDD"/></radialGradient></defs><ellipse cx="100" cy="112" rx="88" ry="82" fill="url(#b)"/><ellipse cx="100" cy="55" rx="52" ry="42" fill="#FAF0E6"/><path d="M58 22L53 55L73 50Z" fill="#3D2B1F"/><path d="M142 22L147 55L127 50Z" fill="#3D2B1F"/><circle cx="80" cy="48" r="17" fill="#fff"/><circle cx="120" cy="48" r="17" fill="#fff"/><circle cx="82" cy="47" r="12" fill="#556B2F"/><circle cx="122" cy="47" r="12" fill="#556B2F"/><circle cx="79" cy="46" r="9" fill="#111"/><circle cx="119" cy="46" r="9" fill="#111"/><ellipse cx="100" cy="62" rx="6" ry="4" fill="#FFB6C1"/></svg>`;
const SV3=`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 200"><circle cx="100" cy="100" r="95" fill="#FFE4B5"/><path d="M40 30 L60 70 L30 80 Z" fill="#DEB887"/><path d="M160 30 L140 70 L170 80 Z" fill="#DEB887"/><circle cx="70" cy="80" r="12" fill="#000"/><circle cx="130" cy="80" r="12" fill="#000"/><ellipse cx="100" cy="130" rx="30" ry="40" fill="#500"/><ellipse cx="100" cy="140" rx="20" ry="25" fill="#A00"/></svg>`;
const SV4=`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 200"><circle cx="100" cy="100" r="95" fill="#fff"/><path d="M5 100 A95 95 0 0 1 195 100 C180 120 160 80 100 80 C40 80 20 120 5 100 Z" fill="#222"/><path d="M20 20 L50 60 L20 80 Z" fill="#222"/><path d="M180 20 L150 60 L180 80 Z" fill="#222"/><ellipse cx="65" cy="100" rx="15" ry="12" fill="#000"/><ellipse cx="135" cy="100" rx="15" ry="12" fill="#000"/><ellipse cx="65" cy="100" rx="4" ry="10" fill="#fff"/><ellipse cx="135" cy="100" rx="4" ry="10" fill="#fff"/><polygon points="95,120 105,120 100,125" fill="#FFB6C1"/></svg>`;
const SV5=`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 200"><circle cx="100" cy="100" r="95" fill="#E6E6FA"/><path d="M30 40 L60 80 L20 90 Z" fill="#D8BFD8"/><path d="M170 40 L140 80 L180 90 Z" fill="#D8BFD8"/><circle cx="65" cy="90" r="22" fill="#000"/><circle cx="135" cy="90" r="22" fill="#000"/><circle cx="60" cy="85" r="8" fill="#fff"/><circle cx="130" cy="85" r="8" fill="#fff"/><polygon points="96,115 104,115 100,122" fill="#FFB6C1"/></svg>`;

function GEN_CUST(b,e,d,shape){
  if(shape==='fat'){
    return`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 200"><ellipse cx="100" cy="112" rx="88" ry="82" fill="${b}"/><ellipse cx="100" cy="55" rx="52" ry="42" fill="${b}"/><path d="M58 22L53 55L73 50Z" fill="${d}"/><path d="M142 22L147 55L127 50Z" fill="${d}"/><circle cx="80" cy="48" r="17" fill="#fff"/><circle cx="120" cy="48" r="17" fill="#fff"/><circle cx="82" cy="47" r="12" fill="${e}"/><circle cx="122" cy="47" r="12" fill="${e}"/><circle cx="79" cy="46" r="9" fill="#111"/><circle cx="119" cy="46" r="9" fill="#111"/><ellipse cx="100" cy="62" rx="6" ry="4" fill="#FFB6C1"/></svg>`;
  }
  if(shape==='pop'){
    return`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 200"><circle cx="100" cy="100" r="95" fill="${b}"/><path d="M40 30 L60 70 L30 80 Z" fill="${d}"/><path d="M160 30 L140 70 L170 80 Z" fill="${d}"/><circle cx="70" cy="80" r="12" fill="${e}"/><circle cx="130" cy="80" r="12" fill="${e}"/><ellipse cx="100" cy="130" rx="30" ry="40" fill="${d}50"/><ellipse cx="100" cy="140" rx="20" ry="25" fill="${d}"/></svg>`;
  }
  // default orange shape
  return`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 200"><circle cx="100" cy="100" r="95" fill="${b}"/><path d="M30 50 L50 10 L80 30 Z" fill="${d}"/><path d="M170 50 L150 10 L120 30 Z" fill="${d}"/><ellipse cx="100" cy="90" rx="55" ry="45" fill="#fff" opacity=".28"/><circle cx="75" cy="85" r="14" fill="#fff"/><circle cx="125" cy="85" r="14" fill="#fff"/><circle cx="77" cy="85" r="8" fill="${e}"/><circle cx="127" cy="85" r="8" fill="${e}"/><ellipse cx="100" cy="100" rx="7" ry="5" fill="#FFB6C1"/></svg>`;
}

const IMGS={orange:new Image(),fat:new Image(),pop:new Image(),maxwell:new Image(),cry:new Image()};
IMGS.orange.src='data:image/svg+xml;base64,'+btoa(SV1);IMGS.fat.src='data:image/svg+xml;base64,'+btoa(SV2);
IMGS.pop.src='data:image/svg+xml;base64,'+btoa(SV3);IMGS.maxwell.src='data:image/svg+xml;base64,'+btoa(SV4);
IMGS.cry.src='data:image/svg+xml;base64,'+btoa(SV5);
const CC={};
function cI(t){
  if(!t)return IMGS.orange;
  if(typeof t==='string')return IMGS[t]||IMGS.orange;
  if(typeof t==='object'&&t.b){
    const k=t.b+t.e+t.d+(t.shape||'');
    if(CC[k])return CC[k];
    const i=new Image();i.src='data:image/svg+xml;base64,'+btoa(GEN_CUST(t.b,t.e,t.d,t.shape||'orange'));CC[k]=i;return i;
  }
  return IMGS.orange;
}
function dC(cv,im){if(!cv||!im)return;const c=cv.getContext('2d'),w=cv.width;c.clearRect(0,0,w,w);c.save();c.beginPath();c.arc(w/2,w/2,w/2,0,Math.PI*2);c.clip();try{c.drawImage(im,0,0,w,w)}catch(e){}c.restore()}

// ════════════════════════════════════════════════════════
//  DB (GitHub Repo)
// ════════════════════════════════════════════════════════
async function hashPw(pw){const buf=await crypto.subtle.digest('SHA-256',new TextEncoder().encode(pw));return Array.from(new Uint8Array(buf)).map(b=>b.toString(16).padStart(2,'0')).join('')}
const REPO_API=`https://api.github.com/repos/${REPO}/contents`;
async function ghFetch(url,opts={}){
  const r=await fetch(url,opts);
  return r;
}
async function repoGet(path){try{const r=await ghFetch(`${REPO_API}/${path}?t=${Date.now()}`,{headers:{...HDR,'Cache-Control':'no-cache'},cache:'no-store'});if(!r.ok)return null;const d=await r.json();return{json:JSON.parse(atob(d.content.replace(/\n/g,''))),sha:d.sha}}catch(e){return null}}
async function repoPut(path,obj,sha=null){try{const body={message:`upd ${path}`,content:btoa(unescape(encodeURIComponent(JSON.stringify(obj))))};if(sha)body.sha=sha;const r=await fetch(`${REPO_API}/${path}`,{method:'PUT',headers:HDR,body:JSON.stringify(body)});return r.ok}catch(e){return false}}
async function initDB(){try{
  if(!TK||TK==='YOUR_GITHUB_TOKEN_HERE'){console.error('❌ GitHub токен не вставлен! Замени YOUR_GITHUB_TOKEN_HERE в коде.');return false;}
  const r=await ghFetch(`https://api.github.com/repos/${REPO}`,{headers:HDR});
  if(r.status===401||r.status===403){console.error('❌ GitHub токен невалидный или истёк! Обнови TK в коде.');return false;}
  if(!r.ok)return false;const c=await ghFetch(`${REPO_API}/users/.gitkeep`,{headers:HDR,cache:'no-store'});if(c.status===404)await fetch(`${REPO_API}/users/.gitkeep`,{method:'PUT',headers:HDR,body:JSON.stringify({message:'init',content:btoa('k')})});return true}catch(e){return false}}
function userPath(n){return `users/${encodeURIComponent(n)}.json`}
function historyPath(n){return `history/${encodeURIComponent(n)}.json`}
async function getUser(n){const r=await repoGet(userPath(n));if(!r)return null;if(!r.json.nick)r.json.nick=n;return r.json}
async function saveUser(n,d){const p=userPath(n);const e=await repoGet(p);const ok=await repoPut(p,d,e?e.sha:null);if(ok)updateUsersIndex(n);return ok}
async function getHistory(n){const r=await repoGet(historyPath(n));return r?r.json:[]}
async function saveHistory(n,h){const p=historyPath(n);const e=await repoGet(p);await repoPut(p,h,e?e.sha:null)}
async function getUserServerState(nick){
  try{
    const r=await fetch(`${REPO_API}/${userPath(nick)}?t=${Date.now()}`,{headers:{...HDR,'Cache-Control':'no-cache'},cache:'no-store'});
    if(r.status===404){
      // Файл не найден — аккаунт точно удалён (токен работает, репо доступен)
      return{status:'missing'};
    }
    if(r.status===401||r.status===403){
      // Токен недействителен — считаем как network чтобы не пустить через кэш
      console.warn('GitHub auth error',r.status);
      return{status:'auth_error'};
    }
    if(!r.ok)return{status:'network'};
    const d=await r.json();
    const user=JSON.parse(atob(d.content.replace(/\n/g,'')));
    return{status:'ok',nick,user};
  }catch(e){
    return{status:'network'};
  }
}
async function findUserByNick(n){
  const direct=await getUserServerState(n);
  if(direct.status==='ok')return{nick:direct.nick,user:direct.user};
  if(direct.status==='network')return{error:'network'};
  if(direct.status==='auth_error')return{error:'network'}; // токен невалидный — не можем проверить

  const listed=await listAllUsernames();
  if(!listed.ok)return{error:'network'};

  let match=listed.names.find(x=>x.toLowerCase()===n.toLowerCase());

  // Если индекс устарел, пробуем полноценно просканировать users/
  if(!match&&listed.fromIndex){
    const scanned=await listAllUsernames(true);
    if(!scanned.ok)return{error:'network'};
    match=scanned.names.find(x=>x.toLowerCase()===n.toLowerCase());
  }

  if(!match)return null;
  const resolved=await getUserServerState(match);
  if(resolved.status==='network')return{error:'network'};
  if(resolved.status!=='ok')return null;
  return{nick:resolved.nick,user:resolved.user};
}

async function recoverUserByHints(inputNick,localNick=''){
  const variants=[inputNick,localNick,inputNick?.toLowerCase(),localNick?.toLowerCase()].filter(Boolean);
  const uniq=[...new Set(variants)];
  for(const nick of uniq){
    const r=await getUserServerState(nick);
    if(r.status==='ok')return{nick:r.nick,user:r.user};
    if(r.status==='network')return{error:'network'};
  }
  return null;
}

// Обновляет глобальный индекс пользователей на GitHub
async function updateUsersIndex(nick){
  try{
    const idxPath='users/_index.json';
    const existing=await repoGet(idxPath);
    let idx=existing?existing.json:[];
    if(!Array.isArray(idx))idx=[];
    const nl=nick.toLowerCase();
    if(!idx.find(n=>n.toLowerCase()===nl)){
      idx.push(nick);
      await repoPut(idxPath,idx,existing?existing.sha:null);
    }
  }catch(e){console.warn('Index update failed',e)}
}

// ════════════════════════════════════════════════════════
//  ACCOUNT
// ════════════════════════════════════════════════════════
function saveLocal(){localStorage.setItem('ch_auth',JSON.stringify(localAuth))}
function loadLocal(){
  try{
    localAuth=JSON.parse(localStorage.getItem('ch_auth'));
    return!!localAuth;
  }catch(e){return false}
}
function applyServerProfile(n,u){
  P.nick=n;
  P.cat=u.cat||'orange';
  P.elo=u.elo||0;
  P.bpXp=u.bpXp||0;
  P.ownedAbilities=u.ownedAbilities||[];
  P.equippedAbilities=u.equippedAbilities||['','','',''];
  P.arena=u.arena||'classic';
  P.bpClaimed=u.bpClaimed||[];
  P.unlockedSkins=u.unlockedSkins||[];
  P.playerId=u.playerId||P.playerId||'';
  P.friends=u.friends||[];
  P.invites=u.invites||[];
  P.vol=u.vol??P.vol??70;
  P.theme=u.theme??P.theme??0;
  ensurePlayerId();
}
async function syncLatestData(){
  if(!P.nick||!localAuth?.passHash)return;
  const server=await getUserServerState(P.nick);

  if(server.status==='network')return; // тихо игнорируем сетевые ошибки
  if(server.status==='auth_error'){
    // Токен недействителен — не трогаем сессию, просто пропускаем синхронизацию
    console.warn('Sync skipped: GitHub auth error');
    return;
  }

  if(server.status==='missing'){
    // Аккаунт удалён — выход
    if(window._syncInterval){clearInterval(window._syncInterval);window._syncInterval=null;}
    // Чистим кэши
    const shadow=shadowGet();delete shadow[(P.nick||'').toLowerCase()];shadowSet(shadow);
    const acc=accountsGet();delete acc[(P.nick||'').toLowerCase()];accountsSet(acc);
    doLogout();
    alert('⚠️ Ваш аккаунт был удалён. Выполнен выход.');
    return;
  }

  const u=server.user;
  if(u.passHash!==localAuth.passHash){
    // Пароль изменился — сессия устарела
    if(window._syncInterval){clearInterval(window._syncInterval);window._syncInterval=null;}
    doLogout();
    showNotif('⚠️ Сессия устарела. Войдите снова.');
    return;
  }

  applyServerProfile(server.nick,u);
  shadowSaveUser(server.nick,localAuth.passHash,{...u,passHash:localAuth.passHash});
  accountsSaveUser(server.nick,localAuth.passHash,{...u,passHash:localAuth.passHash});
  saveLocal();

  // Обновляем UI меню если он видим
  try{
    if($('mElo'))$('mElo').textContent=P.elo;
    if($('mNm'))$('mNm').textContent=P.nick;
    updateLevelUI();
    updateOnlineStatus();
    const i=cI(P.cat);if(i&&i.complete)dC($('mAv'),i);else if(i)i.onload=()=>dC($('mAv'),i);
  }catch(e){}
}
function updateOnlineStatus(){
  const o=$('onlineBtn');
  if(P.elo<MIN_ELO){
    o.style.opacity='.5';o.style.pointerEvents='none';
    $('modeOnlineDesc').textContent=`Нужно ${MIN_ELO} ELO (ещё ${MIN_ELO-P.elo})`;
    $('eloReqText').textContent=`🔒 Ещё ${MIN_ELO-P.elo} ELO для онлайна`;
  }else{
    o.style.opacity='';o.style.pointerEvents='';
    $('modeOnlineDesc').textContent='Рейтинговый матч · подбор по ELO';
    $('eloReqText').textContent='';
  }
}
function showS(id){document.querySelectorAll('.scr').forEach(s=>s.classList.remove('on'));$(id).classList.add('on')}
function selC(e){document.querySelectorAll('.co').forEach(c=>c.classList.remove('sel'));e.classList.add('sel');P.cat=e.dataset.c}
function toggleAuth(){$('loginBox').style.display=$('loginBox').style.display==='none'?'':'none';$('regBox').style.display=$('regBox').style.display==='none'?'':'none'}
async function doRegister(){
  ia();const n=$('regNick').value.trim(),p=$('regPass').value;
  $('regErr').textContent='';
  if(!n)return $('regErr').textContent='Введи ник!';
  if(n.length<2)return $('regErr').textContent='Ник мин. 2 символа!';
  if(!/^[a-zA-Zа-яА-ЯёЁ0-9_\- ]+$/.test(n))return $('regErr').textContent='Ник: только буквы, цифры, _ - пробел';
  if(p.length<4)return $('regErr').textContent='Пароль мин 4!';
  $('regErr').textContent='Подключение...';
  if(!await initDB())return $('regErr').textContent='Нет связи с GitHub. Проверь токен или интернет.';
  $('regErr').textContent='Проверка...';
  const existing=await findUserByNick(n);
  if(existing?.error==='network')return $('regErr').textContent='Ошибка сети/лимит GitHub';
  if(existing)return $('regErr').textContent='Ник занят!';
  $('regErr').textContent='Создание...';
  const h=await hashPw(p);
  P.nick=n;P.elo=0;P.bpXp=0;P.ownedAbilities=[];P.equippedAbilities=['','','',''];P.bpClaimed=[];P.unlockedSkins=[];P.friends=[];P.invites=[];ensurePlayerId();
  const regPayload=userPayload(h);
  if(!await saveUser(n,regPayload))return $('regErr').textContent='Ошибка записи!';
  shadowSaveUser(n,h,regPayload);
  accountsSaveUser(n,h,regPayload);
  localAuth={nick:n,passHash:h};saveLocal();initMenu();
}
async function doLogin(){
  ia();const n=$('logNick').value.trim(),p=$('logPass').value;
  $('logErr').textContent='';
  if(!n||!p)return $('logErr').textContent='Заполни поля!';
  $('logErr').textContent='Вход...';
  const h=await hashPw(p);

  // Сначала проверяем доступность сервера
  const dbOk=await initDB();

  if(!dbOk){
    // Сервер недоступен — разрешаем только офлайн-вход из кэша
    const sh=shadowFindUser(n);
    if(!sh)return $('logErr').textContent='Нет связи с GitHub. Проверь токен или интернет.';
    if(sh.passHash!==h)return $('logErr').textContent='Неверный пароль!';
    applyServerProfile(sh.nick,sh.data);
    localAuth={nick:sh.nick,passHash:h};saveLocal();initMenu();
    showNotif('⚠️ Офлайн-профиль (GitHub временно недоступен)');
    return;
  }

  // Сервер доступен — проверяем только на сервере, кэш НЕ используем
  $('logErr').textContent='Проверка на сервере...';
  const serverState=await getUserServerState(n);

  if(serverState.status==='network'){
    // Сеть пропала в процессе — кэш как запасной
    const sh=shadowFindUser(n);
    if(!sh)return $('logErr').textContent='Ошибка сети. Попробуй ещё раз.';
    if(sh.passHash!==h)return $('logErr').textContent='Неверный пароль!';
    applyServerProfile(sh.nick,sh.data);
    localAuth={nick:sh.nick,passHash:h};saveLocal();initMenu();
    showNotif('⚠️ Офлайн-профиль (GitHub временно недоступен)');
    return;
  }

  if(serverState.status==='auth_error'){
    // Токен GitHub недействителен — нельзя пускать через кэш
    return $('logErr').textContent='Ошибка авторизации сервера. Обратитесь к администратору.';
  }

  if(serverState.status==='missing'){
    // Аккаунт не найден на сервере — удалён
    // Чистим кэш чтобы нельзя было войти офлайн
    const shadow=shadowGet();delete shadow[(n||'').toLowerCase()];shadowSet(shadow);
    const acc=accountsGet();delete acc[(n||'').toLowerCase()];accountsSet(acc);
    localStorage.removeItem('ch_auth');
    return $('logErr').textContent='Аккаунт не найден (удалён или не существует)';
  }

  // Аккаунт найден на сервере
  const u=serverState.user;
  if(u.passHash!==h)return $('logErr').textContent='Неверный пароль!';
  await updateUsersIndex(serverState.nick);
  shadowSaveUser(serverState.nick,h,u);accountsSaveUser(serverState.nick,h,u);
  applyServerProfile(serverState.nick,u);
  localAuth={nick:serverState.nick,passHash:h};saveLocal();initMenu();
}
function doLogout(){
  if(window._syncInterval){clearInterval(window._syncInterval);window._syncInterval=null;}
  localAuth=null;localStorage.removeItem('ch_auth');
  P={nick:'',cat:'orange',elo:0,bpXp:0,playerId:'',friends:[],invites:[],vol:70,ownedAbilities:[],equippedAbilities:['','','',''],arena:'classic',theme:0,bpClaimed:[],unlockedSkins:[]};
  showS('authScr');
}
async function addMatch(o,ms,os,ec,m){let h=await getHistory(P.nick);h.unshift({opp:o,myScore:ms,oppScore:os,elo:ec,mode:m,date:Date.now()});if(h.length>50)h=h.slice(0,50);await saveHistory(P.nick,h)}
function initMenu(){
  $('mNm').textContent=P.nick;$('mElo').textContent=P.elo;updateLevelUI();
  ensurePlayerId();
  const i=cI(P.cat);if(i.complete)dC($('mAv'),i);else i.onload=()=>dC($('mAv'),i);
  updateOnlineStatus();showS('menuScr');selectedArena=P.arena||'classic';
  if(P.theme)setTheme(P.theme);
  
  // Синхронизация с GitHub при входе
  syncLatestData();

  // Периодическая фоновая синхронизация с GitHub
  if(window._syncInterval)clearInterval(window._syncInterval);
  window._syncInterval=setInterval(()=>{
    if(G.run)return; // не мешаем игре
    syncLatestData();
  }, 30000);
}

// ════════════════════════════════════════════════════════
//  ABILITIES (25 штук!)
// ════════════════════════════════════════════════════════
// Суперудар: заряжает шайбу, потом нужно подойти и ударить физически
let superChargeActive=false,superChargePower=0;

function _hit(me,power){
  const dx=G.pk.x-me.x,dy=G.pk.y-me.y,d=Math.hypot(dx,dy)||1;
  if(d<PR+PKR+80){G.pk.vx=dx/d*power;G.pk.vy=dy/d*power;}
  else{const ml=Math.hypot(me._dx,me._dy)||1;G.pk.vx=me._dx/ml*power;G.pk.vy=me._dy/ml*power;}
}

const ABILITIES={
supershot:{id:'supershot',name:'Суперудар',icon:'💥',cat:'atk',cost:80,cd:10,desc:'Заряжает суперудар — подбеги к шайбе!',
  use(me){
    superChargeActive=true;superChargePower=1800;me._superCharge=true;
    spawnParticles(me.x,me.y,'#ffcc00',16,100,5,.4);
    showEffect('flash');showNotif('💥 Суперудар заряжен! Беги к шайбе!');
    playSuperShot();
    $('ssHint').classList.add('show');
  }},

slapshot:{id:'slapshot',name:'Слэп-шот',icon:'🏒',cat:'atk',cost:60,cd:7,desc:'Удар с импульсом движения',
  use(me){_hit(me,1350);G.pk.vx+=me._dx*200;G.pk.vy+=me._dy*200;spawnParticles(G.pk.x,G.pk.y,'#ff8800',14,180,5,.4);showEffect('flash');showNotif('🏒 Слэп-шот!');playHitSound()}},

spin:{id:'spin',name:'Вращение',icon:'🌀',cat:'atk',cost:100,cd:11,desc:'Шайба по кривой спирали',
  use(me){const dx=G.pk.x-me.x,dy=G.pk.y-me.y,d=Math.hypot(dx,dy)||1;G.pk.vx=dx/d*1000+(-dy/d)*700;G.pk.vy=dy/d*1000+(dx/d)*700;spawnParticles(G.pk.x,G.pk.y,'#00ccff',18,160,5,.5);showEffect('flash');showNotif('🌀 Вращение!');sn(550,.25,'sine')}},

curve:{id:'curve',name:'Кривой',icon:'🎯',cat:'atk',cost:120,cd:10,desc:'Шайба летит с кривизной',
  use(me){_hit(me,1150);const dx=G.pk.x-me.x,dy=G.pk.y-me.y,d=Math.hypot(dx,dy)||1;G.pk._curve={vx:-dy/d*350,vy:dx/d*350,t:1.3};spawnParticles(G.pk.x,G.pk.y,'#ff44ff',16,140,4,.5);showEffect('flash');showNotif('🎯 Кривой!');sn(480,.2,'triangle')}},

snipe:{id:'snipe',name:'Снайпер',icon:'🎰',cat:'atk',cost:140,cd:14,desc:'Шайба прямо в ворота',
  use(me){const w=cv.width,h=cv.height,isP1=me===G.p1;const gx=isP1?w:0,gy=h/2;const dx=gx-G.pk.x,dy=gy-G.pk.y,d=Math.hypot(dx,dy)||1;G.pk.vx=dx/d*1600;G.pk.vy=dy/d*1600;spawnParticles(G.pk.x,G.pk.y,'#ff0',24,260,6,.55);showEffect('flash');showNotif('🎰 СНАЙПЕР!');playSuperShot()}},

multishot:{id:'multishot',name:'Дубль',icon:'🔱',cat:'atk',cost:180,cd:16,desc:'Два удара: сейчас и через 0.4с',
  use(me){_hit(me,1050);playHitSound();setTimeout(()=>{if(G.run){_hit(me,1050);playHitSound()}},400);spawnParticles(G.pk.x,G.pk.y,'#ff66ff',20,180,5,.5);showEffect('flash');showNotif('🔱 ДУБЛЬ!')}},

shield:{id:'shield',name:'Щит',icon:'🛡️',cat:'def',cost:80,cd:13,desc:'Удар отскакивает сильнее 3с',
  use(me){me._shield=3;spawnParticles(me.x,me.y,'#44ccff',20,100,6,.6);showEffect('freeze-flash');showNotif('🛡️ Щит!');playShield()}},

wall:{id:'wall',name:'Стена',icon:'🧱',cat:'def',cost:100,cd:16,desc:'Невидимая стена 2с',
  use(me){me._wall=2;spawnParticles(me.x,me.y,'#888',16,80,5,.5);showNotif('🧱 Стена!');sn(180,.25,'square')}},

magnet:{id:'magnet',name:'Магнит',icon:'🧲',cat:'def',cost:90,cd:12,desc:'Тянет шайбу к себе',
  use(me){const dx=G.pk.x-me.x,dy=G.pk.y-me.y,d=Math.hypot(dx,dy)||1;G.pk.vx-=dx/d*600;G.pk.vy-=dy/d*600;spawnParticles(me.x,me.y,'#ff44ff',14,100,5,.5);showNotif('🧲 Магнит!');sn(260,.22,'sine')}},

freeze:{id:'freeze',name:'Заморозка',icon:'❄️',cat:'def',cost:150,cd:18,desc:'Замораживает шайбу 1.8с',
  use(me){G.pk._frozen=1.8;G.pk.vx=0;G.pk.vy=0;spawnParticles(G.pk.x,G.pk.y,'#aaddff',28,120,6,.8);showEffect('freeze-flash');showNotif('❄️ Заморозка!');playFreezeSound()}},

reflect:{id:'reflect',name:'Отражение',icon:'🪞',cat:'def',cost:110,cd:13,desc:'Шайба летит обратно',
  use(me){G.pk.vx*=-1.4;G.pk.vy*=-1.4;spawnParticles(G.pk.x,G.pk.y,'#ccffff',16,140,5,.4);showNotif('🪞 Отражение!');sn(770,.15,'sine')}},

repulse:{id:'repulse',name:'Взрыв',icon:'💣',cat:'def',cost:130,cd:14,desc:'Взрыв отталкивает шайбу',
  use(me){const dx=G.pk.x-me.x,dy=G.pk.y-me.y,d=Math.hypot(dx,dy)||1;G.pk.vx+=dx/d*1400;G.pk.vy+=dy/d*1400;spawnParticles(me.x,me.y,'#ff4400',30,280,7,.5);showEffect('fire-flash');showNotif('💣 ВЗРЫВ!');playUlt()}},

dash:{id:'dash',name:'Рывок',icon:'⚡',cat:'mov',cost:70,cd:5,desc:'Мгновенный рывок вперёд',
  use(me){const dl=Math.hypot(me._dx,me._dy)||1;me.x+=me._dx/dl*220;me.y+=me._dy/dl*220;spawnParticles(me.x,me.y,'#44aaff',14,160,4,.35);showNotif('⚡ Рывок!');playSpeedBoost()}},

blink:{id:'blink',name:'Блинк',icon:'✨',cat:'mov',cost:120,cd:10,desc:'Телепорт к шайбе',
  use(me){const dx=G.pk.x-me.x,dy=G.pk.y-me.y,d=Math.hypot(dx,dy)||1;const s=Math.max(0,d-(PR+PKR+10));me.x+=dx/d*s*.92;me.y+=dy/d*s*.92;spawnParticles(me.x,me.y,'#ffffaa',20,140,5,.45);showEffect('flash');showNotif('✨ Блинк!');playBlink()}},

speed:{id:'speed',name:'Турбо',icon:'🚀',cat:'mov',cost:80,cd:11,desc:'x2 скорость на 3с',
  use(me){me._speedBoost=3;spawnParticles(me.x,me.y,'#ff8800',16,120,5,.4);showNotif('🚀 Турбо!');playSpeedBoost()}},

ghost:{id:'ghost',name:'Призрак',icon:'👻',cat:'mov',cost:140,cd:15,desc:'Проходишь сквозь шайбу 2с',
  use(me){me._ghost=2;spawnParticles(me.x,me.y,'#aaaaff',16,80,5,.5);showNotif('👻 Призрак!');sn(440,.2,'sine')}},

slide:{id:'slide',name:'Подкат',icon:'🛹',cat:'mov',cost:90,cd:8,desc:'Скольжение с инерцией',
  use(me){const dl=Math.hypot(me._dx,me._dy)||1;me._slide={vx:me._dx/dl*600,vy:me._dy/dl*600,t:.6};spawnParticles(me.x,me.y,'#88ff88',12,100,4,.4);showNotif('🛹 Подкат!');sn(300,.15,'square')}},

backtrack:{id:'backtrack',name:'Отпрыжок',icon:'🔙',cat:'mov',cost:100,cd:8,desc:'Рывок от шайбы назад',
  use(me){const dx=me.x-G.pk.x,dy=me.y-G.pk.y,d=Math.hypot(dx,dy)||1;me.x+=dx/d*240;me.y+=dy/d*240;spawnParticles(me.x,me.y,'#ffaa44',12,100,4,.35);showNotif('🔙 Отпрыжок!');sn(330,.1,'square')}},

timewarp:{id:'timewarp',name:'Замедление',icon:'⏳',cat:'spec',cost:200,cd:22,desc:'Шайба медленнее 2.5с',
  use(me){G.pk._slow=2.5;spawnParticles(G.pk.x,G.pk.y,'#88ffcc',24,80,5,.7);showEffect('freeze-flash');showNotif('⏳ Замедление!');playFreezeSound()}},

gravity:{id:'gravity',name:'Гравитация',icon:'🌍',cat:'spec',cost:180,cd:18,desc:'Шайба летит в центр',
  use(me){const cx2=cv.width/2,cy2=cv.height/2,dx=cx2-G.pk.x,dy=cy2-G.pk.y,d=Math.hypot(dx,dy)||1;G.pk.vx+=dx/d*800;G.pk.vy+=dy/d*800;spawnParticles(cv.width/2,cv.height/2,'#88aaff',20,100,5,.6);showNotif('🌍 Гравитация!');sn(110,.3,'sine')}},

phantom:{id:'phantom',name:'Фантом',icon:'👁️',cat:'spec',cost:250,cd:24,desc:'Создаёт фантомную шайбу',
  use(me){G._phantom={x:G.pk.x,y:G.pk.y,vx:G.pk.vx*.7,vy:G.pk.vy*.7,t:2.5};spawnParticles(G.pk.x,G.pk.y,'#cc88ff',18,120,5,.5);showNotif('👁️ Фантом!');sn(770,.2,'triangle')}},

powerup:{id:'powerup',name:'Форсаж',icon:'🔥',cat:'spec',cost:160,cd:22,desc:'Атаки +50% на 4с',
  use(me){me._powerup=4;spawnParticles(me.x,me.y,'#ff6600',20,140,6,.5);showEffect('fire-flash');showNotif('🔥 ФОРСАЖ!');playSpeedBoost()}},

chaos:{id:'chaos',name:'Хаос',icon:'🎲',cat:'spec',cost:130,cd:12,desc:'Случайная мощная способность',
  use(me){const pool=['slapshot','spin','freeze','repulse','snipe','reflect'];const ab=ABILITIES[pool[Math.floor(Math.random()*pool.length)]];ab.use(me);showNotif('🎲 ХАОС: '+ab.name+'!')}},

ultrashot:{id:'ultrashot',name:'Ультраудар',icon:'🌟',cat:'ult',cost:350,cd:30,desc:'МОЩНЕЙШИЙ удар в 3x',
  use(me){_hit(me,2400);spawnParticles(G.pk.x,G.pk.y,'#fff',40,350,9,.7);showEffect('flash');showNotif('🌟 УЛЬТРАУДАР!!!');playUlt()}},

timebomb:{id:'timebomb',name:'Бомба',icon:'💢',cat:'ult',cost:400,cd:35,desc:'Шайба взрывается через 1с',
  use(me){G.pk._bomb=1.2;spawnParticles(G.pk.x,G.pk.y,'#ff4400',20,80,5,.5);showNotif('💢 БОМБА!');sn(180,.3,'square')}},
};
const ABILITY_KEYS=['KeyQ','KeyE','KeyR','KeyF'],SLOT_COUNT=4;
let abilityCooldowns=[0,0,0,0];

// ════════════════════════════════════════════════════════
//  SHOP
// ════════════════════════════════════════════════════════
let currentShopTab='atk';
function setShopTab(t){currentShopTab=t;document.querySelectorAll('.shop-tab').forEach((b,i)=>{b.classList.toggle('active',['atk','def','mov','spec','ult'][i]===t)});renderShop()}
function renderShop(){
  $('shopElo').textContent=P.elo;
  $('shopGrid').innerHTML=Object.values(ABILITIES).filter(a=>a.cat===currentShopTab).map(a=>{
    const o=P.ownedAbilities.includes(a.id),e=P.equippedAbilities.includes(a.id);
    return`<div class="shop-item ${o?'owned':''} ${e?'equipped':''}" onclick="shopAction('${a.id}')">
      <div class="si-badge">${o?(e?'СЛОТ':'✔'):'🔒'}</div>
      <div class="si-icon">${a.icon}</div><div class="si-name">${a.name}</div>
      <div class="si-desc">${a.desc}</div>
      <div class="si-cd">⏱ ${a.cd}с</div>
      <div class="si-cost">${o?'Куплено':'💰'+a.cost+' ELO'}</div>
    </div>`;
  }).join('');
}
function shopAction(id){
  const a=ABILITIES[id];if(!a)return;
  $('shopErr').textContent='';
  if(!P.ownedAbilities.includes(id)){
    if(P.elo<a.cost){$('shopErr').textContent=`Не хватает ${a.cost-P.elo} ELO!`;return}
    if(!confirm(`Купить "${a.name}" за ${a.cost} ELO?`))return;
    P.elo-=a.cost;P.ownedAbilities.push(id);saveLocal();
    persistUser();
    renderShop();$('mElo').textContent=P.elo;updateLevelUI();return;
  }
  const ai=P.equippedAbilities.indexOf(id);
  if(ai>=0){P.equippedAbilities[ai]='';saveLocal();renderShop();return}
  const fs=P.equippedAbilities.indexOf('');
  if(fs<0){$('shopErr').textContent='Все слоты заняты!';return}
  P.equippedAbilities[fs]=id;saveLocal();renderShop();
}
async function saveEquipped(){
  await persistUser();
  $('shopErr').textContent='';showS('menuScr');
}

// ════════════════════════════════════════════════════════
//  MODE MODAL
// ════════════════════════════════════════════════════════
let pendingGameType='single';
function openModeModal(){$('modeModal').classList.add('on');updateOnlineStatus()}
function closeModeModal(){$('modeModal').classList.remove('on')}
function openSubMode(type){
  if(type==='online'&&P.elo<MIN_ELO){showNotif('🔒 Нужно '+MIN_ELO+' ELO!');return}
  pendingGameType=type;
  $('subModeTitle').textContent=type==='single'?'🤖 Игра с ботом':'🌐 Рейтинговая';
  $('modeModal').classList.remove('on');
  $('subModeModal').classList.add('on');
}
function closeSubModal(){$('subModeModal').classList.remove('on');$('modeModal').classList.add('on')}
document.addEventListener('click',e=>{if(e.target.id==='modeModal')closeModeModal();if(e.target.id==='subModeModal')closeSubModal()});
function selectMode(wa){
  $('subModeModal').classList.remove('on');
  useAbilitiesMode=wa;
  if(pendingGameType==='single')goSingle(wa);else goMatch();
}

// ════════════════════════════════════════════════════════
//  NETWORK v2 — клиенты сами находят друг друга
//  Один из них становится хостом (меньший timestamp)
// ════════════════════════════════════════════════════════
let matchPoll=null;
let netState={sessionId:'',hostFile:'',guestFile:'',lobbyFile:'',isHost:false,pollTimer:null,sendTimer:null,lastSentTs:0,pendingEvent:null,alive:false,missedPings:0,hostSha:'',guestSha:'',pingTs:0};

async function lobbyGet(f){return repoGet(`lobby/${f}`)}
async function lobbyPut(f,o,s=null){return repoPut(`lobby/${f}`,o,s)}
async function lobbyDel(f){try{const e=await lobbyGet(f);if(e)await lobbyPut(f,{deleted:true,t:Date.now()},e.sha)}catch(e){}}

// Найти совместимое открытое лобби (не своё, не устаревшее, не занятое)
async function findOpenLobby(maxEloGap=200){
  try{
    const r=await fetch(`${REPO_API}/lobby`,{headers:HDR,cache:'no-store'});
    if(!r.ok)return null;
    const files=await r.json();
    // Сортируем по дате создания — самые свежие первые
    const lobbies=files.filter(f=>f.name.startsWith('lobby_')).sort((a,b)=>b.name.localeCompare(a.name));
    for(const f of lobbies){
      const res=await lobbyGet(f.name);
      if(!res)continue;
      const d=res.json;
      if(d.deleted||Date.now()-d.ts>30000)continue;
      if(d.p?.nick===P.nick)continue; // Наше же лобби
      if(d.joined||d.guest)continue; // Уже занято
      if(d.privateFor&&d.privateFor!==P.nick)continue;
      if(d.abilities!==useAbilitiesMode)continue;
      const theirElo=d.p?.elo||0;
      if(Math.abs((P.elo||0)-theirElo)>maxEloGap)continue;
      return{id:f.name,data:d,sha:res.sha};
    }
    return null;
  }catch(e){return null}
}

async function goMatch(invite=null){
  showS('matchScr');
  $('mmsg').textContent='Подключение к серверу...';
  $('matchModeTag').textContent=useAbilitiesMode?'🔥 Со способностями':'🏒 Классический';
  $('peerStatus').style.display='none';
  netState.alive=true;

  if(!await initDB()){$('mmsg').textContent='Ошибка подключения!';return}

  // Создаём папку lobby если нет
  const lc=await fetch(`${REPO_API}/lobby/.gitkeep`,{headers:HDR,cache:'no-store'});
  if(lc.status===404)await fetch(`${REPO_API}/lobby/.gitkeep`,{method:'PUT',headers:HDR,body:JSON.stringify({message:'init',content:btoa('k')})});

  $('mmsg').textContent='Поиск игроков...';

  // Публикуем своё лобби
  const myTs=Date.now();
  netState.sessionId=(invite?.sessionId)||('m'+myTs.toString(36)+Math.random().toString(36).slice(2,5));
  netState.lobbyFile=`lobby_${netState.sessionId}.json`;
  netState.hostFile=`host_${netState.sessionId}.json`;
  netState.guestFile=`guest_${netState.sessionId}.json`;
  const lobbyTarget=invite?.lobbyFile||netState.lobbyFile;
  if(!invite)await lobbyPut(lobbyTarget,{sessionId:netState.sessionId,p:{nick:P.nick,cat:P.cat,elo:P.elo},abilities:useAbilitiesMode,ts:myTs});
  const searchStarted=Date.now();

  $('mmsg').innerHTML='Ожидание...<br><small style="color:#aaa">Комната создана</small>';

  // Периодически ищем ДРУГИЕ лобби и своё
  let searchAttempt=0;
  matchPoll=setInterval(async()=>{
    if(!netState.alive){clearInterval(matchPoll);return}
    searchAttempt++;

    try{
      if(invite){
        const hostLobby=await lobbyGet(lobbyTarget);
        if(!hostLobby){$('mmsg').textContent='Лобби приглашения недоступно';return}
        const d=hostLobby.json;
        if(d.joined&&d.guest){$('mmsg').textContent='Лобби уже занято';return}
        clearInterval(matchPoll);
        netState.isHost=false;G.host=false;G.mode='network';
        netState.sessionId=d.sessionId;
        netState.hostFile=`host_${d.sessionId}.json`;
        netState.guestFile=`guest_${d.sessionId}.json`;
        G.p1.nick=d.p.nick;G.p1.cat=d.p.cat;G.p1.elo=d.p.elo;
        G.p2.nick=P.nick;G.p2.cat=P.cat;G.p2.elo=P.elo;
        await lobbyPut(netState.guestFile,{nick:P.nick,cat:P.cat,elo:P.elo,t:Date.now()});
        await lobbyPut(lobbyTarget,{...d,guest:{nick:P.nick,cat:P.cat,elo:P.elo},guestFile:netState.guestFile,joined:Date.now()},hostLobby.sha);
        $('mmsg').textContent='Приглашение принято, подключаемся...';
        setTimeout(()=>launchGame(),300);
        return;
      }
      // Проверяем: нашёл ли нас кто-то?
      const myLobby=await lobbyGet(lobbyTarget);
      if(myLobby){
        const d=myLobby.json;
        if(d.joined&&d.guest){
          // Нас нашли! Мы хост
          clearInterval(matchPoll);
          netState.isHost=true;G.host=true;G.mode='network';
          G.p1.nick=P.nick;G.p1.cat=P.cat;G.p1.elo=P.elo;
          G.p2.nick=d.guest.nick;G.p2.cat=d.guest.cat;G.p2.elo=d.guest.elo;
          // Показать что нашли
          $('peerStatus').style.display='block';
          $('peerList').innerHTML=`<div class="peer-item"><div class="peer-dot"></div><span>${d.guest.nick} (${d.guest.elo} ELO)</span></div>`;
          $('mmsg').textContent='Игрок найден! Запуск...';
          await lobbyDel(netState.lobbyFile);
          setTimeout(()=>launchGame(),300);
          return;
        }
        // Обновляем timestamp чтобы не истечь
        if(searchAttempt%2===0){await lobbyPut(lobbyTarget,{...d,ts:Date.now()},myLobby.sha)}
      }

      // Ищем другое открытое лобби — только если наш ts БОЛЬШЕ (мы зашли позже = мы гость)
      if(!invite&&searchAttempt%2===0){
        const waited=(Date.now()-searchStarted)/1000;
        const otherLobby=await findOpenLobby(Math.min(800,120+Math.floor(waited/4)*70));
        if(otherLobby){
          // Кто зашёл раньше — тот хост.
          const theirTs=otherLobby.data.ts||0;
          if(theirTs>=myTs){
            // Они зашли позже или одновременно — пусть они становятся гостями, мы ждём
          } else {
            clearInterval(matchPoll);
            netState.isHost=false;G.host=false;G.mode='network';
            const d=otherLobby.data;
            netState.sessionId=d.sessionId;
            netState.hostFile=`host_${d.sessionId}.json`;
            netState.guestFile=`guest_${d.sessionId}.json`;

            G.p1.nick=d.p.nick;G.p1.cat=d.p.cat;G.p1.elo=d.p.elo;
            G.p2.nick=P.nick;G.p2.cat=P.cat;G.p2.elo=P.elo;

            $('peerStatus').style.display='block';
            $('peerList').innerHTML=`<div class="peer-item"><div class="peer-dot"></div><span>${d.p.nick} (${d.p.elo} ELO)</span></div>`;
            $('mmsg').textContent='Подключение к хосту...';

            // Записываем себя в лобби хоста атомарно
            await lobbyPut(netState.guestFile,{nick:P.nick,cat:P.cat,elo:P.elo,t:Date.now()});
            const fl=await lobbyGet(otherLobby.id);
            if(!fl){$('mmsg').textContent='Лобби исчезло!';clearInterval(matchPoll);return}
            // Проверяем что лобби ещё не занято
            if(fl.json.joined||fl.json.guest){$('mmsg').textContent='Лобби занято, ищем другое...';return}
            await lobbyPut(otherLobby.id,{...fl.json,guest:{nick:P.nick,cat:P.cat,elo:P.elo},guestFile:netState.guestFile,joined:Date.now()},fl.sha);

            await lobbyDel(netState.lobbyFile);
            $('mmsg').textContent='Соединение установлено!';
            setTimeout(()=>launchGame(),300);
          }
        }
      }
    }catch(e){console.log('matchpoll err',e)}
  },450);
}

async function cancelMatch(){
  netState.alive=false;
  if(matchPoll)clearInterval(matchPoll);
  if(netState.lobbyFile)lobbyDel(netState.lobbyFile);
  showS('menuScr');
}

// ════════════════════════════════════════════════════════
//  GAME ENGINE
// ════════════════════════════════════════════════════════
let cv,cx,af,p2pLoop=null;
const PR=26,PKR=12;
let keys={},mx=0,my=0;
let touchState={active:false,id:null,x:0,y:0};
function resetTouchState(){touchState={active:false,id:null,x:0,y:0};const i=$('touchIndicator');if(i)i.classList.remove('on')}
let G={mode:'single',host:true,run:false,pause:false,
  p1:{x:0,y:0,nx:0,ny:0,s:0,nick:'',cat:'orange',elo:0,_speedBoost:0,_shield:0,_wall:0,_ghost:0,_powerup:0,_slide:null,_dx:1,_dy:0,_superCharge:false},
  p2:{x:0,y:0,nx:0,ny:0,s:0,nick:'',cat:'orange',elo:0,_speedBoost:0,_shield:0,_wall:0,_ghost:0,_powerup:0,_slide:null,_dx:-1,_dy:0,_superCharge:false},
  pk:{x:0,y:0,nx:0,ny:0,vx:0,vy:0,_frozen:0,_slow:0,_curve:null,_bomb:0},
  _phantom:null,rnd:1,startTime:0};

let matchStats={shots:0,goals:0,abilities:0};

function buildAbilityBar(){
  const bar=$('abilityBar');bar.innerHTML='';
  const eq=P.equippedAbilities,kl=['Q','E','R','F'];
  eq.forEach((id,i)=>{
    const ab=id?ABILITIES[id]:null;
    const s=document.createElement('div');
    s.className='ab-slot '+(ab?'has-ability':'');s.id=`abSlot${i}`;
    s.innerHTML=ab?`<span>${ab.icon}</span><div class="ab-name">${ab.name}</div><div class="ab-key">${kl[i]}</div>`:`<span style="color:#333;font-size:18px">+</span><div class="ab-key">${kl[i]}</div>`;
    if(ab)s.onclick=()=>triggerAbility(i);
    bar.appendChild(s);
  });
  const ma=$('mobileAbilities');ma.innerHTML='';
  eq.forEach((id,i)=>{
    if(!id)return;const ab=ABILITIES[id];
    const b=document.createElement('div');b.className='mob-ab-btn';b.id=`mobAb${i}`;
    b.innerHTML=`${ab.icon}<span class="mob-ab-cd" id="mobAbCd${i}"></span>`;
    b.addEventListener('touchstart',e=>{e.preventDefault();e.stopPropagation();triggerAbility(i)},{passive:false});
    ma.appendChild(b);
  });
}

function triggerAbility(i){
  if(!G.run||G.pause)return;
  if(abilityCooldowns[i]>0){showNotif('⏳ КД: '+Math.ceil(abilityCooldowns[i])+'с');return}
  const id=P.equippedAbilities[i];if(!id)return;
  const ab=ABILITIES[id];if(!ab)return;
  const me=G.host||G.mode==='single'?G.p1:G.p2;
  const ov=G.pk.vx,ow=G.pk.vy;
  ab.use(me);
  if(me._powerup>0&&ab.cat==='atk'){G.pk.vx=ov+(G.pk.vx-ov)*1.5;G.pk.vy=ow+(G.pk.vy-ow)*1.5}
  abilityCooldowns[i]=ab.cd;
  matchStats.abilities++;
  addCombo();
  updateAbilityUI();
}

function updateAbilityUI(){
  P.equippedAbilities.forEach((id,i)=>{
    const s=$(`abSlot${i}`);
    if(s){
      const cd=abilityCooldowns[i];
      let o=s.querySelector('.ab-cd');if(o)o.remove();
      s.classList.remove('ready','active-glow','charged');
      if(cd>0){const d=document.createElement('div');d.className='ab-cd';d.textContent=Math.ceil(cd);s.appendChild(d)}
      else if(id){
        if(id==='supershot'&&superChargeActive)s.classList.add('charged');
        else s.classList.add('ready');
      }
    }
    const m=$(`mobAb${i}`);
    if(m){
      const cd=abilityCooldowns[i];const cs=$(`mobAbCd${i}`);if(cs)cs.textContent=cd>0?Math.ceil(cd):'';
      m.classList.toggle('ready',cd<=0&&!!id&&!(id==='supershot'&&superChargeActive));
      m.classList.toggle('cooldown',cd>0);
      m.classList.toggle('charged',cd<=0&&id==='supershot'&&superChargeActive);
    }
  });
}

function showEffect(t){const e=$('effectOverlay');e.className='effect-overlay '+t;setTimeout(()=>e.className='effect-overlay',500)}
let notifTimer=null;
function showNotif(m,col=''){const e=$('notif');e.textContent=m;e.style.borderColor=col||'';e.classList.add('show');if(notifTimer)clearTimeout(notifTimer);notifTimer=setTimeout(()=>e.classList.remove('show'),1800)}

function setupMobileControls(){
  if(IS_MOBILE){
    $('mobileAbilities').style.display=useAbilitiesMode?'flex':'none';
    $('mobilePauseBtn').style.display=G.mode==='single'?'flex':'none';
    $('pauseBtn').style.display='none';
    $('abilityBar').style.display='none';
  }else{
    $('mobileAbilities').style.display='none';
    $('mobilePauseBtn').style.display='none';
    $('pauseBtn').style.display=G.mode==='single'?'flex':'none';
    $('abilityBar').style.display=useAbilitiesMode?'flex':'none';
  }
}

function launchGame(){
  ia(); // Инициализируем AudioContext при старте игры (требует пользовательского взаимодействия)
  superChargeActive=false;superChargePower=0;
  G.p1.s=0;G.p2.s=0;G.rnd=1;G.startTime=Date.now();G._phantom=null;
  abilityCooldowns=[0,0,0,0];aiAbilityCooldowns=[0,0,0,0];aiStuckTimer=0;aiLastX=0;aiLastY=0;
  [G.p1,G.p2].forEach(p=>{p._speedBoost=0;p._shield=0;p._wall=0;p._ghost=0;p._powerup=0;p._slide=null;p._dx=p===G.p1?1:-1;p._dy=0;p._superCharge=false});
  G.pk._frozen=0;G.pk._slow=0;G.pk._curve=null;G.pk._bomb=0;
  particles=[];comboCount=0;comboTimer=0;goalStreak=0;
  matchStats={shots:0,goals:0,abilities:0};
  resetTouchState();initCV();setupMobileControls();
  if(useAbilitiesMode)buildAbilityBar();
  $('pingD').style.display=G.mode==='network'?'block':'none';
  $('ssHint').classList.remove('show');
  $('combo-display').classList.remove('show');updateStreakBar();
  showS('gameScr');setupHUD();startLoop();
  if(G.mode==='network'){netState.alive=true;startP2PSync()}
}

function goSingle(wa){useAbilitiesMode=wa;G.mode='single';G.host=true;G.p1.nick=P.nick;G.p1.cat=P.cat;G.p1.elo=P.elo;G.p2.nick='Бот 🤖';G.p2.cat='maxwell';G.p2.elo=0;launchGame()}

function initCV(){
  cv=$('gc');cx=cv.getContext('2d');cv.width=innerWidth;cv.height=innerHeight;
  resetP();initFX();
  window.onkeydown=e=>{
    if(e.code==='Escape')togglePause();
    keys[e.code]=true;
    const i=ABILITY_KEYS.indexOf(e.code);
    if(i>=0&&!e.repeat){triggerAbility(i);e.preventDefault()}
  };
  window.onkeyup=e=>{keys[e.code]=false};
  if(!IS_MOBILE)cv.onmousemove=e=>{mx=e.clientX;my=e.clientY};
  if(IS_MOBILE){cv.addEventListener('touchstart',hTS,{passive:false});cv.addEventListener('touchmove',hTM,{passive:false});cv.addEventListener('touchend',hTE,{passive:false});cv.addEventListener('touchcancel',hTE,{passive:false})}
  window.onresize=()=>{if(cv){cv.width=innerWidth;cv.height=innerHeight}if(fxCanvas){fxCanvas.width=innerWidth;fxCanvas.height=innerHeight}};
}
function resetP(){const w=cv.width,h=cv.height;G.p1.x=w*.2;G.p1.y=h/2;G.p1.nx=G.p1.x;G.p1.ny=G.p1.y;G.p2.x=w*.8;G.p2.y=h/2;G.p2.nx=G.p2.x;G.p2.ny=G.p2.y;G.pk.x=w/2;G.pk.y=h/2;G.pk.nx=G.pk.x;G.pk.ny=G.pk.y;G.pk.vx=0;G.pk.vy=0;G.pk._frozen=0;G.pk._slow=0;G.pk._curve=null;G.pk._bomb=0}
function safeHUD(a,c){const i=cI(c);if(i.complete)dC(a,i);else i.onload=()=>dC(a,i)}
function setupHUD(){$('hn1').textContent=G.p1.nick;$('hn2').textContent=G.p2.nick;$('he1').textContent=G.p1.elo+' ELO';$('he2').textContent=G.mode==='single'?'Бот':G.p2.elo+' ELO';safeHUD($('ha1'),G.p1.cat);safeHUD($('ha2'),G.p2.cat);updHUD();$('hri').textContent=useAbilitiesMode?'🔥 Со способностями — до 5 голов!':'🏒 Классический — до 5 голов!'}
function updHUD(){$('hs1').textContent=G.p1.s;$('hs2').textContent=G.p2.s}
function togglePause(){
  if(G.mode==='network')return; // в мультиплеере пауза недоступна
  if(!G.run)return;
  G.pause=!G.pause;
  $('pauseMenu').classList.toggle('on',G.pause);
  if(G.pause&&ac)try{ac.suspend()}catch(e){}
  else if(!G.pause&&ac)try{ac.resume()}catch(e){}
}
function openPauseSettings(){
  openSettings('gamePause');
}

function isTouchOnUI(t){const e=document.elementFromPoint(t.clientX,t.clientY);if(!e)return false;return e.closest('.mob-ab-btn')||e.closest('.mobile-pause-btn')}
function hTS(e){e.preventDefault();ia();for(const t of e.changedTouches){if(isTouchOnUI(t))continue;if(!touchState.active){touchState.active=true;touchState.id=t.identifier;touchState.x=t.clientX;touchState.y=t.clientY;const i=$('touchIndicator');i.style.left=t.clientX+'px';i.style.top=t.clientY+'px';i.classList.add('on')}}}
function hTM(e){e.preventDefault();for(const t of e.changedTouches){if(t.identifier===touchState.id){touchState.x=t.clientX;touchState.y=t.clientY;const i=$('touchIndicator');i.style.left=t.clientX+'px';i.style.top=t.clientY+'px'}}}
function hTE(e){for(const t of e.changedTouches){if(t.identifier===touchState.id){touchState.active=false;touchState.id=null;$('touchIndicator').classList.remove('on')}}}

// ════════════════════════════════════════════════════════
//  P2P SYNC — быстрый: sha из ответа put, минимум запросов
// ════════════════════════════════════════════════════════
async function repoPutGetSha(path,obj,sha=null){
  try{
    const content=btoa(unescape(encodeURIComponent(JSON.stringify(obj))));
    const body={message:'s',content};
    if(sha)body.sha=sha;
    let r=await fetch(`${REPO_API}/${path}`,{method:'PUT',headers:HDR,body:JSON.stringify(body)});
    if(r.status===409||r.status===422){
      // SHA conflict — get the real current SHA and retry once
      const cur=await repoGet(path);
      if(!cur)return null;
      const body2={message:'s',content,sha:cur.sha};
      r=await fetch(`${REPO_API}/${path}`,{method:'PUT',headers:HDR,body:JSON.stringify(body2)});
      if(!r.ok)return null;
      const d2=await r.json();
      return d2.content?.sha||null;
    }
    if(!r.ok)return null;
    const d=await r.json();
    return d.content?.sha||null;
  }catch(e){return null}
}

function startP2PSync(){
  netState.missedPings=0;netState.hostSha='';netState.guestSha='';netState.pingTs=Date.now();
  let firstReceive=true;
  let lastSeenTs=0;
  const syncStartTime=Date.now();

  // SEND — ускоренный цикл
  netState.sendTimer=setInterval(async()=>{
    if(!G.run||!netState.alive)return;
    const w=cv.width,h=cv.height,n=Date.now();
    if(n-netState.lastSentTs<75)return;
    netState.lastSentTs=n;
    try{
      const ev=netState.pendingEvent;netState.pendingEvent=null;
      if(G.host){
        const p=[1,+(G.p1.x/w).toFixed(4),+(G.p1.y/h).toFixed(4),+(G.pk.x/w).toFixed(4),+(G.pk.y/h).toFixed(4),+(G.pk.vx/w).toFixed(3),+(G.pk.vy/h).toFixed(3),G.p1.s,G.p2.s,G.rnd,n];
        if(ev)p.push(ev);
        const sha=await repoPutGetSha(`lobby/${netState.hostFile}`,p,netState.hostSha||null);
        if(sha)netState.hostSha=sha;
      }else{
        const p=[0,+(G.p2.x/w).toFixed(4),+(G.p2.y/h).toFixed(4),n];
        if(ev)p.push(ev);
        const sha=await repoPutGetSha(`lobby/${netState.guestFile}`,p,netState.guestSha||null);
        if(sha)netState.guestSha=sha;
      }
    }catch(e){}
  },80);

  // RECEIVE — ускоренный цикл
  setTimeout(()=>{
    netState.pollTimer=setInterval(async()=>{
      if(!G.run||!netState.alive)return;
      try{
        const w=cv.width,h=cv.height;
        const rf=G.host?netState.guestFile:netState.hostFile;
        const r=await repoGet(`lobby/${rf}`);
        if(!r||!Array.isArray(r.json)){
          // Не считаем пропуски первые 6 секунд — хост мог ещё не записать первый пакет
          if(Date.now()-syncStartTime>6000){netState.missedPings++;if(netState.missedPings>80)endMatch(true);}
          return;
        }
        const d=r.json;
        const now=Date.now();
        // timestamp: host packet[10], guest packet[3]
        const remoteTs=G.host?d[3]:d[10];
        const ping=remoteTs>0?Math.max(0,now-remoteTs):0;
        $('pingD').textContent=`Ping: ${ping}ms`;
        // Skip stale cached packet (same timestamp as before)
        if(remoteTs&&remoteTs===lastSeenTs){
          if(Date.now()-syncStartTime>6000){netState.missedPings++;if(netState.missedPings>80)endMatch(true);}
          return;
        }
        if(remoteTs)lastSeenTs=remoteTs;
        netState.missedPings=0;
        if(d[0]===1&&!G.host){
          if(firstReceive){
            // Первый пакет — мгновенно ставим на место
            G.p1.x=d[1]*w;G.p1.y=d[2]*h;G.p1.nx=G.p1.x;G.p1.ny=G.p1.y;
            G.pk.x=d[3]*w;G.pk.y=d[4]*h;G.pk.nx=G.pk.x;G.pk.ny=G.pk.y;
            firstReceive=false;
          } else {
            G.p1.nx=d[1]*w;G.p1.ny=d[2]*h;
            G.pk.nx=d[3]*w;G.pk.ny=d[4]*h;
          }
          G.pk.vx=d[5]*w;G.pk.vy=d[6]*h;
          if(G.p1.s!==d[7]||G.p2.s!==d[8]){G.p1.s=d[7];G.p2.s=d[8];updHUD()}
          G.rnd=d[9];
          const ev=d[11];
          if(ev==='g1')doGoal(1,false);else if(ev==='g2')doGoal(2,false);else if(ev==='sr')endMatch(true);
        }else if(d[0]===0&&G.host){
          if(firstReceive){G.p2.x=d[1]*w;G.p2.y=d[2]*h;G.p2.nx=G.p2.x;G.p2.ny=G.p2.y;firstReceive=false;}
          else{G.p2.nx=d[1]*w;G.p2.ny=d[2]*h;}
          const ev=d[4];
          if(ev==='sr')endMatch(true);
        }
      }catch(e){netState.missedPings++}
    },85);
  },40);
}
function sendNetEvent(c){netState.pendingEvent=c}

// GAME LOOP
function startLoop(){G.run=true;G.pause=false;let last=performance.now();function lp(t){if(!G.run)return;const dt=Math.min((t-last)/1e3,.05);last=t;if(!G.pause){update(dt);updTimer();updateFX(dt);updateCombo(dt)}render();af=requestAnimationFrame(lp)}af=requestAnimationFrame(lp)}
function updTimer(){
  const el=Math.floor((Date.now()-G.startTime)/1e3),rem=Math.max(0,TIME_LIMIT-el);
  $('timerTxt').textContent=Math.floor(rem/60)+':'+(rem%60<10?'0':'')+(rem%60);
  if(rem<=0&&!G.pause&&(G.mode==='single'||G.host))endMatch(false,false,true);
}

// UPDATE
function update(dt){
  const w=cv.width,h=cv.height,spd=820;
  let me=G.host||G.mode==='single'?G.p1:G.p2;
  for(let i=0;i<4;i++){if(abilityCooldowns[i]>0){abilityCooldowns[i]-=dt;if(abilityCooldowns[i]<0)abilityCooldowns[i]=0}}
  if(useAbilitiesMode)updateAbilityUI();
  if(me._speedBoost>0)me._speedBoost-=dt;if(me._shield>0)me._shield-=dt;if(me._wall>0)me._wall-=dt;if(me._ghost>0)me._ghost-=dt;if(me._powerup>0)me._powerup-=dt;
  if(G.pk._frozen>0){G.pk._frozen-=dt;G.pk.vx=0;G.pk.vy=0}
  if(G.pk._slow>0){G.pk._slow-=dt;G.pk.vx*=.92;G.pk.vy*=.92}
  if(G.pk._curve){G.pk._curve.t-=dt;if(G.pk._curve.t>0){G.pk.vx+=G.pk._curve.vx*dt;G.pk.vy+=G.pk._curve.vy*dt}else G.pk._curve=null}
  if(G.pk._bomb>0){
    G.pk._bomb-=dt;
    if(G.pk._bomb<=0){
      const dx=G.pk.x-w/2,dy=G.pk.y-h/2,d=Math.hypot(dx,dy)||1;
      G.pk.vx=dx/d*1600;G.pk.vy=dy/d*1600;
      spawnParticles(G.pk.x,G.pk.y,'#ff4400',50,400,9,.7);showEffect('fire-flash');showNotif('💥 БОМБА ВЗОРВАЛАСЬ!');playUlt();
    }
  }
  if(G.mode==='network'){const l=Math.min(1,28*dt);if(G.host){G.p2.x+=(G.p2.nx-G.p2.x)*l;G.p2.y+=(G.p2.ny-G.p2.y)*l}else{G.p1.x+=(G.p1.nx-G.p1.x)*l;G.p1.y+=(G.p1.ny-G.p1.y)*l;G.pk.x+=(G.pk.nx-G.pk.x)*l;G.pk.y+=(G.pk.ny-G.pk.y)*l}}
  let dx=0,dy=0;
  if(IS_MOBILE){if(touchState.active){const tdx=touchState.x-me.x,tdy=touchState.y-me.y,td=Math.hypot(tdx,tdy);if(td>12){const f=Math.min(td/180,1);dx=tdx/td*f;dy=tdy/td*f}}}
  else{if(keys.ArrowUp)dy--;if(keys.ArrowDown)dy++;if(keys.ArrowLeft)dx--;if(keys.ArrowRight)dx++;const mdx=mx-me.x,mdy=my-me.y,md=Math.hypot(mdx,mdy);if(md>10){const ms=Math.min(md*5,spd);dx+=mdx/md*ms/spd;dy+=mdy/md*ms/spd}}
  if(dx||dy){const dl=Math.hypot(dx,dy);me._dx=dx/dl;me._dy=dy/dl}
  const sm=me._speedBoost>0?2.1:1;
  if(dx||dy){const l=Math.hypot(dx,dy);me.x+=dx/l*spd*sm*dt;me.y+=dy/l*spd*sm*dt}
  if(me._slide){me.x+=me._slide.vx*dt;me.y+=me._slide.vy*dt;me._slide.t-=dt;me._slide.vx*=.84;me._slide.vy*=.84;if(me._slide.t<=0)me._slide=null}
  if(me._speedBoost>0&&Math.random()<.4)spawnTrail(me.x,me.y,'#ff8800');
  if(me._ghost>0&&Math.random()<.3)spawnTrail(me.x,me.y,'#aaaaff');
  if(G.mode==='single'){G.p1.x=Math.max(PR,Math.min(w/2-PR,G.p1.x));G.p1.y=Math.max(PR,Math.min(h-PR,G.p1.y));G.p2.x=Math.max(w/2+PR,Math.min(w-PR,G.p2.x));G.p2.y=Math.max(PR,Math.min(h-PR,G.p2.y))}
  else if(G.host){G.p1.x=Math.max(PR,Math.min(w/2-PR,G.p1.x));G.p1.y=Math.max(PR,Math.min(h-PR,G.p1.y))}
  else{G.p2.x=Math.max(w/2+PR,Math.min(w-PR,G.p2.x));G.p2.y=Math.max(PR,Math.min(h-PR,G.p2.y))}
  if(G.mode==='single')aiU(dt);
  if(G.mode==='single'||G.host){
    if(G.pk._frozen<=0){
      G.pk.vx*=.998;G.pk.vy*=.998;
      G.pk.x+=G.pk.vx*dt;G.pk.y+=G.pk.vy*dt;
      if(Math.hypot(G.pk.vx,G.pk.vy)>400&&Math.random()<.5)spawnTrail(G.pk.x,G.pk.y,'#ff6b6b');
    }
    const gT=h/2-65,gB=h/2+65;
    if(G.pk.y-PKR<0){G.pk.y=PKR;G.pk.vy*=-.82;playWallSound()}
    if(G.pk.y+PKR>h){G.pk.y=h-PKR;G.pk.vy*=-.82;playWallSound()}
    if(G.pk.x-PKR<0){if(G.pk.y>gT&&G.pk.y<gB){doGoal(2);return}G.pk.x=PKR;G.pk.vx*=-.82;playWallSound()}
    if(G.pk.x+PKR>w){if(G.pk.y>gT&&G.pk.y<gB){doGoal(1);return}G.pk.x=w-PKR;G.pk.vx*=-.82;playWallSound()}
    if(G.p1._ghost<=0)pC(G.p1,true);
    if(G.p2._ghost<=0)pC(G.p2,false);
    if(G._phantom){G._phantom.t-=dt;G._phantom.x+=G._phantom.vx*dt;G._phantom.y+=G._phantom.vy*dt;G._phantom.vx*=.998;G._phantom.vy*=.998;if(G._phantom.t<=0)G._phantom=null}
  }
}

// Физический контакт с шайбой — суперудар срабатывает при касании
function pC(p,isP1){
  const dx=G.pk.x-p.x,dy=G.pk.y-p.y,d=Math.hypot(dx,dy),m=PR+PKR;
  if(d<m&&d>0){
    const nx=dx/d,ny=dy/d;
    G.pk.x=p.x+nx*m;G.pk.y=p.y+ny*m;
    const isMe=(G.mode==='single'&&isP1)||(G.host&&isP1)||(!G.host&&!isP1);
    // Суперудар заряжен и касаемся шайбы — ВЫСТРЕЛ!
    if(isMe&&superChargeActive&&p._superCharge){
      const pw=p._shield>0?1.6:1;
      G.pk.vx=nx*superChargePower*pw;G.pk.vy=ny*superChargePower*pw;
      spawnParticles(G.pk.x,G.pk.y,'#ffcc00',30,280,7,.6);
      showEffect('flash');showNotif('💥 СУПЕРУДАР!!!');
      playSuperShot();
      superChargeActive=false;superChargePower=0;p._superCharge=false;
      $('ssHint').classList.remove('show');
    }else{
      const pw=p._shield>0?1.6:1;
      G.pk.vx=nx*680*pw;G.pk.vy=ny*680*pw;
    }
    playHitSound();matchStats.shots++;
  }
}

// ════════════════════════════════════════════════════════
//  SMART AI v5
// ════════════════════════════════════════════════════════
function aiU(dt){
  const a=G.p2,p=G.pk,w=cv.width,h=cv.height;
  aiStuckTimer+=dt;
  if(aiStuckTimer>1.5){aiLastX=a.x;aiLastY=a.y;aiStuckTimer=0;}
  for(let i=0;i<4;i++)if(aiAbilityCooldowns[i]>0)aiAbilityCooldowns[i]-=dt;
  const margin=PR+PKR+28,puckCorner=(p.x>w-margin||p.x<margin)&&(p.y<margin||p.y>h-margin),puckWall=p.x>w-PR-PKR-40,puckSlow=Math.hypot(p.vx,p.vy)<90,pd=Math.hypot(p.x-a.x,p.y-a.y),pos=p.x>w*.5;
  let tx,ty;
  // Если шайба заморожена — двигаемся к ней, чтобы ударить когда разморозится
  if(p._frozen>0){
    tx=Math.max(w/2+PR+4,Math.min(w-PR-4,p.x-PR-PKR-8));
    ty=Math.max(PR+4,Math.min(h-PR-4,p.y));
  } else if(puckCorner){const nearRight=p.x>w/2,nearTop=p.y<h/2;if(nearRight){tx=p.x-55;ty=nearTop?p.y+80:p.y-80;}else{tx=p.x+40;ty=nearTop?p.y+55:p.y-55;}}
  else if(puckWall&&puckSlow){tx=p.x-45;ty=p.y+(p.y<h/2?55:-55);}
  else if(puckWall){tx=p.x-14;ty=p.y+(p.y<h/2?30:-30);}
  else if(pos){const angle=Math.atan2(h/2-p.y,0-p.x);tx=p.x+Math.cos(angle+Math.PI)*(PR+PKR-4);ty=p.y+Math.sin(angle+Math.PI)*(PR+PKR-4);}
  else{tx=w*.82;ty=h/2+Math.sin(performance.now()/700)*70;}
  tx=Math.max(w/2+PR+4,Math.min(w-PR-4,tx));ty=Math.max(PR+4,Math.min(h-PR-4,ty));
  const dd=Math.hypot(tx-a.x,ty-a.y);
  if(dd>2){let sp=P.elo<300?280:P.elo<600?380:P.elo<1000?455:520;if(puckWall&&!puckCorner)sp*=1.3;if(a._speedBoost>0)sp*=2.1;a.x+=(tx-a.x)/dd*sp*dt;a.y+=(ty-a.y)/dd*sp*dt;}
  a._speedBoost=Math.max(0,a._speedBoost-dt);a._shield=Math.max(0,a._shield-dt);a._ghost=Math.max(0,a._ghost-dt);a._powerup=Math.max(0,a._powerup-dt);
  if(useAbilitiesMode){
    if(aiAbilityCooldowns[0]<=0&&pd<PR+PKR+32&&p._frozen<=0){ABILITIES.slapshot.use(a);aiAbilityCooldowns[0]=14}
    if(aiAbilityCooldowns[1]<=0&&puckWall&&Math.abs(p.vx)>200&&p._frozen<=0){ABILITIES.freeze.use(a);aiAbilityCooldowns[1]=26}
    if(aiAbilityCooldowns[2]<=0&&pd>180&&pos&&p._frozen<=0){a._dx=(p.x-a.x)/(pd||1);a._dy=(p.y-a.y)/(pd||1);ABILITIES.dash?.use(a)??ABILITIES.blink.use(a);aiAbilityCooldowns[2]=9}
    if(aiAbilityCooldowns[3]<=0&&G.p2.s<G.p1.s&&Math.random()<.004&&p._frozen<=0){ABILITIES.timewarp.use(a);aiAbilityCooldowns[3]=28}
  }
  if(a._speedBoost>0&&Math.random()<.3)spawnTrail(a.x,a.y,'#ff8800');
}

// GOAL
function doGoal(who,ht=true){
  G.pause=true;
  if(who===1)G.p1.s++;else G.p2.s++;
  G.rnd++;updHUD();goalStreak++;updateStreakBar();
  $('gscr').textContent='ГОЛ!';$('govl').classList.add('on');
  if(G.mode==='network'&&G.host&&ht)sendNetEvent(who===1?'g1':'g2');
  spawnGoalParticles(who);playGoalSound();matchStats.goals++;
  if(G.p1.s>=MAX||G.p2.s>=MAX){setTimeout(()=>{$('govl').classList.remove('on');endMatch()},2200);return}
  setTimeout(()=>{$('govl').classList.remove('on');resetP();G.pk.vx=who===1?220:-220;G.pk.vy=(Math.random()-.5)*160;G.pause=false},2200);
}
async function doSurrender(){
  if(G.mode==='single'){endMatch(false,true);return}
  if(!confirm('Сдаться? -25 ELO'))return;
  sendNetEvent('sr');endMatch(false,true);
}

async function endMatch(oq=false,iq=false,tu=false){
  G.run=false;if(af)cancelAnimationFrame(af);netState.alive=false;resetTouchState();
  if(netState.sendTimer){clearInterval(netState.sendTimer);netState.sendTimer=null}
  if(netState.pollTimer){clearInterval(netState.pollTimer);netState.pollTimer=null}
  if(G.mode==='network'){if(netState.isHost&&netState.hostFile)lobbyDel(netState.hostFile);if(!netState.isHost&&netState.guestFile)lobbyDel(netState.guestFile)}
  $('pauseMenu').classList.remove('on');
  superChargeActive=false;$('ssHint').classList.remove('show');
  const ms=G.host||G.mode==='single'?G.p1.s:G.p2.s,os=G.host||G.mode==='single'?G.p2.s:G.p1.s;
  const on=G.host||G.mode==='single'?G.p2.nick:G.p1.nick;
  let iw,ea;
  if(G.mode==='single'){iw=ms>os;ea=iw?50:(ms===os?10:-10);if(iq){iw=false;ea=-15;$('wTi').textContent='ВЫ СДАЛИСЬ'}else $('wTi').textContent=iw?'🏆 ПОБЕДА!':tu?(ms===os?'НИЧЬЯ':'ПОРАЖЕНИЕ'):'ПОРАЖЕНИЕ'}
  else{if(oq){iw=true;ea=15;$('wTi').textContent='ПРОТИВНИК СДАЛСЯ'}else if(iq){iw=false;ea=-25;$('wTi').textContent='ВЫ СДАЛИСЬ'}else if(tu){iw=ms>os;ea=iw?20:(ms===os?0:-10);$('wTi').textContent=iw?'🏆 ПОБЕДА!':(ms===os?'НИЧЬЯ':'ПОРАЖЕНИЕ')}else{iw=ms>=MAX;ea=iw?25:-15;$('wTi').textContent=iw?'🏆 ПОБЕДА!':'ПОРАЖЕНИЕ'}}
  const bpGain=Math.max(8,Math.min(40,Math.round((matchStats.goals*6)+(iw?18:10)+(G.mode==='network'?8:0))));
  P.elo=Math.max(0,P.elo+ea);
  P.bpXp=(P.bpXp||0)+bpGain;
  saveLocal();
  await persistUser();
  const wn=iw?(G.host||G.mode==='single'?G.p1:G.p2):(G.host||G.mode==='single'?G.p2:G.p1);
  $('wNm').textContent=wn.nick;$('wSc').textContent=G.p1.s+' - '+G.p2.s;
  const wi=cI(wn.cat);if(wi.complete)dC($('wAv'),wi);else wi.onload=()=>dC($('wAv'),wi);
  $('wEl').textContent=`ELO: ${ea>0?'+':''}${ea} (${P.elo})`;$('wEl').className='elo-c '+(ea>0?'up':'dn');
  $('wStats').textContent=`Удары: ${matchStats.shots}  ·  Голы: ${matchStats.goals}  ·  Способности: ${matchStats.abilities}  ·  BP XP: +${bpGain}`;
  addMatch(on,ms,os,ea,G.mode==='single'?'бот':'онлайн');showS('winScr');
}
function toMenu(){G.run=false;if(af)cancelAnimationFrame(af);netState.alive=false;resetTouchState();if(netState.sendTimer)clearInterval(netState.sendTimer);if(netState.pollTimer)clearInterval(netState.pollTimer);if(G.mode==='network'){if(netState.isHost&&netState.hostFile)lobbyDel(netState.hostFile);if(!netState.isHost&&netState.guestFile)lobbyDel(netState.guestFile)}initMenu()}

// ════════════════════════════════════════════════════════
//  RENDER
// ════════════════════════════════════════════════════════
function render(){
  const w=cv.width,h=cv.height;cx.clearRect(0,0,w,h);
  const ar=ARENAS[selectedArena]||ARENAS.classic;
  const c=40;
  cx.fillStyle=ar.ice;cx.beginPath();cx.moveTo(c,0);cx.lineTo(w-c,0);cx.quadraticCurveTo(w,0,w,c);cx.lineTo(w,h-c);cx.quadraticCurveTo(w,h,w-c,h);cx.lineTo(c,h);cx.quadraticCurveTo(0,h,0,h-c);cx.lineTo(0,c);cx.quadraticCurveTo(0,0,c,0);cx.fill();
  cx.strokeStyle=ar.lines;cx.lineWidth=3;cx.setLineDash([15,10]);cx.beginPath();cx.moveTo(w*.35,0);cx.lineTo(w*.35,h);cx.moveTo(w*.65,0);cx.lineTo(w*.65,h);cx.stroke();cx.setLineDash([]);
  cx.strokeStyle=ar.center+'44';cx.lineWidth=4;cx.beginPath();cx.moveTo(w/2,0);cx.lineTo(w/2,h);cx.stroke();
  cx.strokeStyle=ar.center+'33';cx.lineWidth=3;cx.beginPath();cx.arc(w/2,h/2,60,0,Math.PI*2);cx.stroke();
  cx.fillStyle=ar.center+'44';cx.beginPath();cx.arc(w/2,h/2,7,0,Math.PI*2);cx.fill();
  const gT=h/2-65,gB=h/2+65,gD=28;
  cx.strokeStyle=ar.goal1;cx.lineWidth=5;cx.beginPath();cx.moveTo(0,gT);cx.lineTo(-gD,gT);cx.lineTo(-gD,gB);cx.lineTo(0,gB);cx.stroke();cx.fillStyle=ar.goal1+'18';cx.fillRect(-gD,gT,gD,gB-gT);
  cx.strokeStyle=ar.goal2;cx.lineWidth=5;cx.beginPath();cx.moveTo(w,gT);cx.lineTo(w+gD,gT);cx.lineTo(w+gD,gB);cx.lineTo(w,gB);cx.stroke();cx.fillStyle=ar.goal2+'18';cx.fillRect(w,gT,gD,gB-gT);
  cx.strokeStyle=ar.border;cx.lineWidth=4;cx.beginPath();cx.moveTo(c,0);cx.lineTo(w-c,0);cx.quadraticCurveTo(w,0,w,c);cx.lineTo(w,gT);cx.moveTo(w,gB);cx.lineTo(w,h-c);cx.quadraticCurveTo(w,h,w-c,h);cx.lineTo(c,h);cx.quadraticCurveTo(0,h,0,h-c);cx.lineTo(0,gB);cx.moveTo(0,gT);cx.lineTo(0,c);cx.quadraticCurveTo(0,0,c,0);cx.stroke();
  if(G._phantom){cx.fillStyle='rgba(200,200,255,.38)';cx.beginPath();cx.arc(G._phantom.x,G._phantom.y,PKR,0,Math.PI*2);cx.fill();cx.strokeStyle='rgba(200,200,255,.6)';cx.lineWidth=2;cx.beginPath();cx.arc(G._phantom.x,G._phantom.y,PKR+3,0,Math.PI*2);cx.stroke()}
  [G.p1,G.p2].forEach((p,i)=>{
    if(p._shield>0){cx.strokeStyle=i?'rgba(50,200,255,.75)':'rgba(255,200,50,.75)';cx.lineWidth=3;cx.beginPath();cx.arc(p.x,p.y,PR+9,0,Math.PI*2);cx.stroke();cx.strokeStyle=i?'rgba(50,200,255,.25)':'rgba(255,200,50,.25)';cx.lineWidth=8;cx.beginPath();cx.arc(p.x,p.y,PR+13,0,Math.PI*2);cx.stroke()}
    if(p._speedBoost>0){cx.strokeStyle='rgba(255,120,50,.55)';cx.lineWidth=2;cx.beginPath();cx.arc(p.x,p.y,PR+4,0,Math.PI*2);cx.stroke()}
    if(p._powerup>0){cx.strokeStyle='rgba(255,100,0,.7)';cx.lineWidth=3;cx.setLineDash([5,5]);cx.beginPath();cx.arc(p.x,p.y,PR+11,0,Math.PI*2);cx.stroke();cx.setLineDash([])}
    if(p._ghost>0){cx.save();cx.globalAlpha=.28;cx.fillStyle='#aaf';cx.beginPath();cx.arc(p.x-12,p.y,PR*.85,0,Math.PI*2);cx.fill();cx.restore()}
    if(p._wall>0){const wx=p===G.p1?w/2-8:w/2+8;cx.strokeStyle='rgba(200,200,100,.5)';cx.lineWidth=6;cx.setLineDash([12,8]);cx.beginPath();cx.moveTo(wx,0);cx.lineTo(wx,h);cx.stroke();cx.setLineDash([])}
    // Суперзаряд — пульсирующее золотое кольцо
    if(p._superCharge){const pulse=Math.sin(Date.now()/100)*0.3+0.7;cx.strokeStyle=`rgba(255,220,0,${pulse})`;cx.lineWidth=4;cx.beginPath();cx.arc(p.x,p.y,PR+7,0,Math.PI*2);cx.stroke();}
  });
  if(G.pk._bomb>0){const pulse=Math.sin(Date.now()/80)*0.3+0.7;cx.strokeStyle=`rgba(255,80,0,${pulse})`;cx.lineWidth=4;cx.beginPath();cx.arc(G.pk.x,G.pk.y,PKR+6,0,Math.PI*2);cx.stroke()}
  if(IS_MOBILE&&touchState.active){const me=G.host||G.mode==='single'?G.p1:G.p2;cx.save();cx.strokeStyle='rgba(255,107,107,.28)';cx.lineWidth=2;cx.setLineDash([6,7]);cx.beginPath();cx.moveTo(me.x,me.y);cx.lineTo(touchState.x,touchState.y);cx.stroke();cx.setLineDash([]);cx.restore()}
  dPk();dPl(G.p1,true);dPl(G.p2,false);
}

function dPk(){
  const p=G.pk;
  if(p._frozen>0){cx.strokeStyle='rgba(100,160,255,.85)';cx.lineWidth=3;cx.beginPath();cx.arc(p.x,p.y,PKR+5,0,Math.PI*2);cx.stroke();cx.strokeStyle='rgba(150,200,255,.4)';cx.lineWidth=7;cx.beginPath();cx.arc(p.x,p.y,PKR+9,0,Math.PI*2);cx.stroke();}
  cx.fillStyle='rgba(0,0,0,.18)';cx.beginPath();cx.ellipse(p.x+2,p.y+4,PKR,PKR*.65,0,0,Math.PI*2);cx.fill();
  const speed=Math.hypot(p.vx,p.vy);
  if(speed>600){const nx=p.vx/speed,ny=p.vy/speed;const grad=cx.createLinearGradient(p.x-nx*18,p.y-ny*18,p.x,p.y);grad.addColorStop(0,'rgba(255,100,50,0)');grad.addColorStop(1,'rgba(255,100,50,.4)');cx.fillStyle=grad;cx.beginPath();cx.ellipse(p.x-nx*12,p.y-ny*12,PKR*.9,PKR*.7,Math.atan2(ny,nx),0,Math.PI*2);cx.fill();}
  cx.fillStyle='#111';cx.beginPath();cx.arc(p.x,p.y,PKR,0,Math.PI*2);cx.fill();
  cx.fillStyle='rgba(255,255,255,.22)';cx.beginPath();cx.arc(p.x-3,p.y-3,PKR*.42,0,Math.PI*2);cx.fill();
}
function dPl(p,l){
  const im=cI(p.cat);
  cx.fillStyle='rgba(0,0,0,.14)';cx.beginPath();cx.ellipse(p.x+3,p.y+5,PR+2,PR*.65,0,0,Math.PI*2);cx.fill();
  cx.save();cx.globalAlpha=p._ghost>0?.45:1;
  cx.beginPath();cx.arc(p.x,p.y,PR,0,Math.PI*2);cx.closePath();cx.clip();
  try{if(G.pk.x<p.x){cx.translate(p.x,p.y);cx.scale(-1,1);cx.drawImage(im,-PR,-PR,PR*2,PR*2)}else cx.drawImage(im,p.x-PR,p.y-PR,PR*2,PR*2)}catch(e){}
  cx.restore();
  cx.strokeStyle=l?'rgba(255,107,107,.72)':'rgba(107,107,255,.72)';cx.lineWidth=3;cx.beginPath();cx.arc(p.x,p.y,PR,0,Math.PI*2);cx.stroke();
}

// ════════════════════════════════════════════════════════
//  INIT
// ════════════════════════════════════════════════════════
window.addEventListener('load',()=>{
  const d=()=>{try{dC($('cp1'),IMGS.orange);dC($('cp2'),IMGS.fat);dC($('cp3'),IMGS.pop);dC($('cp4'),IMGS.maxwell);dC($('cp5'),IMGS.cry)}catch(e){}};
  IMGS.orange.onload=d;setTimeout(d,120);
  renderArenaWrap();
  if(loadLocal()&&localAuth){
    (async()=>{
      // Показываем спиннер пока проверяем
      showS('authScr');

      const dbOk=await initDB();

      if(!dbOk){
        // Сервер недоступен — используем кэш
        const localAcc=accountsFindUser(localAuth.nick)||shadowFindUser(localAuth.nick);
        if(!localAcc||localAcc.passHash!==localAuth.passHash){showS('authScr');return}
        applyServerProfile(localAcc.nick,localAcc.data);
        selectedArena=P.arena||'classic';
        if(P.theme)setTheme(P.theme);
        initMenu();
        showNotif('⚠️ Офлайн-профиль (GitHub временно недоступен)');
        return;
      }

      // Сервер доступен — ТОЛЬКО серверная проверка, кэш не авторитет
      const serverState=await getUserServerState(localAuth.nick);

      if(serverState.status==='network'){
        // Сеть пропала в процессе — кэш как запасной
        const localAcc=accountsFindUser(localAuth.nick)||shadowFindUser(localAuth.nick);
        if(!localAcc||localAcc.passHash!==localAuth.passHash){showS('authScr');return}
        applyServerProfile(localAcc.nick,localAcc.data);
        selectedArena=P.arena||'classic';
        if(P.theme)setTheme(P.theme);
        initMenu();
        showNotif('⚠️ Офлайн-профиль (GitHub временно недоступен)');
        return;
      }

      if(serverState.status==='auth_error'){
        // Токен GitHub недействителен — не пускаем через кэш, просто показываем ошибку
        localStorage.removeItem('ch_auth');
        localAuth=null;
        showS('authScr');
        showNotif('⚠️ Ошибка сервера. Войдите снова.');
        return;
      }

      if(serverState.status==='missing'){
        // Аккаунт удалён — чистим всё и на экран входа
        const shadow=shadowGet();delete shadow[(localAuth.nick||'').toLowerCase()];shadowSet(shadow);
        const acc=accountsGet();delete acc[(localAuth.nick||'').toLowerCase()];accountsSet(acc);
        localStorage.removeItem('ch_auth');
        localAuth=null;
        showS('authScr');
        showNotif('⚠️ Аккаунт удалён. Войдите или зарегистрируйтесь заново.');
        return;
      }

      // Аккаунт найден на сервере
      const u=serverState.user;
      if(u.passHash!==localAuth.passHash){
        localStorage.removeItem('ch_auth');
        showS('authScr');
        showNotif('⚠️ Данные сессии устарели, войдите снова');
        return;
      }
      localAuth.nick=serverState.nick;
      shadowSaveUser(serverState.nick,localAuth.passHash,u);
      accountsSaveUser(serverState.nick,localAuth.passHash,u);
      applyServerProfile(serverState.nick,u);
      selectedArena=P.arena||'classic';
      if(P.theme)setTheme(P.theme);
      initMenu();
    })();
  }else showS('authScr');
});
document.addEventListener('contextmenu',e=>e.preventDefault());
</script>
</body>
</html>
