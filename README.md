<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no"/>
<meta name="theme-color" content="#050C1A"/>
<meta name="apple-mobile-web-app-capable" content="yes"/>
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent"/>
<title>NEXTERNS — Where Talent Meets Opportunity</title>
<link rel="preconnect" href="https://fonts.googleapis.com"/>
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin/>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,300;12..96,400;12..96,600;12..96,800&family=DM+Sans:ital,wght@0,300;0,400;0,500;1,300&display=swap" rel="stylesheet">
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Ctext y='.9em' font-size='90'%3E🚀%3C/text%3E%3C/svg%3E"/>
<style>
/* THEME VARIABLES */
:root {
  --bg: #050C1A; --bg2: #0A1628; --bg3: #0F1E36; --bg4: #162543;
  --accent: #2F7EFF; --accent2: #1A5FCC;
  --accent-glow: rgba(47,126,255,0.18); --accent-soft: rgba(47,126,255,0.10);
  --coral: #FF6058; --text: #E8EDF7; --text2: #C4CFDF; --muted: #6B7FA3;
  --border: rgba(255,255,255,0.07); --border2: rgba(47,126,255,0.18);
  --shadow: rgba(0,0,0,0.45);
  --font-d: 'Bricolage Grotesque', sans-serif; --font-b: 'DM Sans', sans-serif;
}
[data-theme="light"] {
  --bg: #F0F4FC; --bg2: #FFFFFF; --bg3: #E4EAF7; --bg4: #D6E0F5;
  --accent: #1A5FCC; --accent2: #1048A6;
  --accent-glow: rgba(26,95,204,0.12); --accent-soft: rgba(26,95,204,0.08);
  --coral: #E04A3F; --text: #0D1829; --text2: #253554; --muted: #6576A0;
  --border: rgba(0,0,0,0.09); --border2: rgba(26,95,204,0.20); --shadow: rgba(0,0,0,0.12);
}
@media (prefers-reduced-motion: reduce) {* {animation-duration: 0.01ms !important; animation-iteration-count: 1 !important; transition-duration: 0.01ms !important;}}

/* MODAL */
.modal-overlay{display:none;position:fixed;inset:0;background:rgba(0,0,0,.75);backdrop-filter:blur(8px);z-index:500;align-items:center;justify-content:center}
.modal-overlay.open{display:flex}
.modal{background:var(--bg2);border:1px solid rgba(255,255,255,.12);border-radius:24px;padding:2.5rem;width:100%;max-width:440px;position:relative}
.modal-close{position:absolute;top:1.25rem;right:1.25rem;background:rgba(255,255,255,.06);border:none;color:var(--muted);font-size:1rem;cursor:pointer;width:32px;height:32px;border-radius:50%;display:flex;align-items:center;justify-content:center}
.modal-close:hover{background:rgba(255,255,255,.12);color:var(--text)}
.modal-logo{font-family:var(--font-d);font-size:1.2rem;font-weight:800;letter-spacing:-.03em;margin-bottom:.25rem}
.modal-logo span{color:var(--accent)}
.modal h3{font-family:var(--font-d);font-size:1.5rem;font-weight:800;letter-spacing:-.03em;margin:1.25rem 0 .4rem}
.modal-sub{font-size:.85rem;color:var(--muted);margin-bottom:1.75rem}
.demo-creds{background:var(--accent-glow);border:1px solid rgba(47,126,255,.15);border-radius:10px;padding:.9rem 1rem;margin-bottom:1.5rem;font-size:.78rem}
.demo-creds strong{color:var(--accent);display:block;margin-bottom:.4rem;font-size:.72rem;letter-spacing:.05em;text-transform:uppercase}
.demo-creds code{font-size:.8rem;color:var(--text);background:rgba(255,255,255,.07);padding:.1rem .4rem;border-radius:4px;display:block;margin:.2rem 0}
.modal-tabs{display:flex;background:var(--bg3);border-radius:100px;padding:3px;margin-bottom:1.5rem;border:1px solid var(--border)}
.modal-tab{flex:1;padding:.5rem;border:none;background:transparent;color:var(--muted);font-family:var(--font-b);font-size:.83rem;cursor:pointer;border-radius:100px}
.modal-tab.active{background:var(--accent);color:#FFFFFF;font-weight:700}
.mfield{display:flex;flex-direction:column;gap:.4rem;margin-bottom:1rem}
.mfield label{font-size:.75rem;color:var(--muted);letter-spacing:.02em}
.mfield input{background:var(--bg3);border:1px solid var(--border);border-radius:10px;padding:.7rem 1rem;color:var(--text);font-family:var(--font-b);font-size:.9rem;outline:none;transition:border-color .2s;width:100%}
.mfield input:focus{border-color:var(--border2)}
.mfield input::placeholder{color:var(--muted)}
.modal-submit{width:100%;padding:.85rem;border-radius:100px;background:var(--accent);color:#FFFFFF;border:none;font-family:var(--font-b);font-size:.95rem;font-weight:700;cursor:pointer;transition:all .25s;margin-top:.5rem}
.modal-submit:hover{background:var(--accent2)}
.modal-error{font-size:.78rem;color:var(--coral);margin-top:.5rem;text-align:center;min-height:1.2rem}

/* APP SHELL */
.app-shell{display:none;position:fixed;inset:0;z-index:300;background:var(--bg);flex-direction:column}
.app-shell.open{display:flex;animation:shellOpen .35s cubic-bezier(.16,1,.3,1)}
@keyframes shellOpen{from{opacity:0;transform:scale(.985)}to{opacity:1;transform:scale(1)}}
.app-topbar{background:rgba(10,22,40,.85);backdrop-filter:blur(20px);border-bottom:1px solid var(--border);padding:.65rem 1.5rem;display:flex;align-items:center;justify-content:space-between;flex-shrink:0;box-shadow:0 1px 0 rgba(255,255,255,.04),0 4px 20px rgba(0,0,0,.18);position:relative;z-index:2}
[data-theme="light"] .app-topbar{background:rgba(255,255,255,.88)!important;box-shadow:0 1px 0 rgba(0,0,0,.06),0 4px 20px rgba(0,0,0,.05)}
.app-logo{font-family:var(--font-d);font-size:1.1rem;font-weight:800;letter-spacing:-.03em}
.app-logo span{color:var(--accent)}
.app-user{display:flex;align-items:center;gap:.65rem}
.app-avatar{width:34px;height:34px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:.68rem;font-weight:800;flex-shrink:0;box-shadow:0 0 0 2px var(--accent-soft),0 0 0 1px rgba(47,126,255,.35);letter-spacing:.01em}
.app-username{font-size:.82rem;font-weight:600;letter-spacing:-.01em}
.app-body{display:flex;flex:1;overflow:hidden}
.app-sidebar{width:224px;background:rgba(7,17,33,.95);border-right:1px solid var(--border);padding:1.1rem .85rem 1.5rem;display:flex;flex-direction:column;flex-shrink:0;overflow-y:auto;position:relative;z-index:1}
[data-theme="light"] .app-sidebar{background:var(--bg2)!important;border-color:rgba(0,0,0,.08)!important}
.app-sidebar-label{font-size:.58rem;font-weight:700;letter-spacing:.12em;text-transform:uppercase;color:var(--muted);padding:.6rem .6rem .3rem;opacity:.55}
.app-nav-item{display:flex;align-items:center;gap:.65rem;padding:.52rem .7rem;border-radius:9px;font-size:.81rem;color:var(--muted);margin-bottom:.08rem;cursor:pointer;transition:all .15s;border:none;background:transparent;width:100%;text-align:left;font-family:var(--font-b);font-weight:400;position:relative;letter-spacing:-.005em}
.app-nav-item::before{content:'';position:absolute;left:0;top:50%;transform:translateY(-50%);width:3px;height:0;background:var(--accent);border-radius:0 3px 3px 0;transition:height .2s cubic-bezier(.34,1.56,.64,1)}
.app-nav-item.active{background:var(--accent-soft);color:var(--text);font-weight:600;box-shadow:inset 0 0 0 1px rgba(47,126,255,.12)}
.app-nav-item.active::before{height:60%}
.app-nav-item:hover:not(.active){background:rgba(255,255,255,.05);color:var(--text2);transform:translateX(2px)}
[data-theme="light"] .app-nav-item:hover:not(.active){background:rgba(0,0,0,.04);color:var(--text);transform:translateX(2px)}
.app-sidebar-divider{height:1px;background:var(--border);margin:.6rem .4rem;opacity:.5}
.app-main{flex:1;overflow-y:auto;padding:clamp(1.5rem,3vw,2rem) clamp(1.5rem,3vw,2.25rem);background:var(--bg);position:relative}
.app-main::before{content:'';pointer-events:none;position:absolute;inset:0;z-index:0;background:radial-gradient(ellipse 80% 40% at 50% 0%,var(--accent-soft) 0%,transparent 70%);opacity:.4}
.app-main>*{position:relative;z-index:1}
.app-panel{display:none}
.app-panel.active{display:block;animation:panelIn .3s cubic-bezier(.16,1,.3,1)}
@keyframes panelIn{from{opacity:0;transform:translateY(10px)}to{opacity:1;transform:translateY(0)}}
.back-btn{display:inline-flex;align-items:center;gap:.4rem;background:transparent;border:1px solid var(--border);color:var(--muted);font-family:var(--font-b);font-size:.8rem;padding:.38rem 1rem;border-radius:100px;cursor:pointer;margin-bottom:1.5rem;transition:all .2s;min-height:44px}
.back-btn:hover{color:var(--text);border-color:var(--border2);background:var(--accent-soft);transform:translateX(-2px)}
.panel-heading{font-family:var(--font-d);font-size:clamp(1.2rem,2.5vw,1.35rem);font-weight:800;letter-spacing:-.035em;line-height:1.15}
.panel-sub{font-size:.78rem;color:var(--muted);margin-top:.2rem}

/* FILTER BAR */
.filter-bar{display:flex;gap:.6rem;flex-wrap:wrap;margin-bottom:1.75rem;align-items:center}
.filter-select{background:var(--bg3);border:1px solid var(--border);border-radius:8px;padding:.45rem .85rem;color:var(--text);font-family:var(--font-b);font-size:.8rem;cursor:pointer;outline:none;transition:border-color .2s;min-width:120px}
.filter-select:focus{border-color:rgba(47,126,255,.35)}
.filter-select option{background:var(--bg2)}
.filter-search{flex:1;min-width:180px;background:var(--bg3);border:1px solid var(--border);border-radius:8px;padding:.45rem .85rem;color:var(--text);font-family:var(--font-b);font-size:.8rem;outline:none;transition:border-color .2s}
.filter-search:focus{border-color:rgba(47,126,255,.35)}
.filter-search::placeholder{color:var(--muted)}
.filter-count{font-size:.75rem;color:var(--muted);margin-left:auto}

/* INTERNSHIP CARDS */
.internship-grid{display:flex;flex-direction:column;gap:.75rem}
.int-card{background:var(--bg2);border:1px solid var(--border);border-radius:14px;padding:1.1rem 1.25rem;display:flex;align-items:flex-start;gap:1rem;cursor:pointer;transition:all .2s;position:relative;overflow:hidden}
.int-card::after{content:'';position:absolute;inset:0;background:linear-gradient(105deg,transparent 60%,var(--accent-soft) 100%);opacity:0;transition:opacity .3s;pointer-events:none}
.int-card:hover{border-color:rgba(47,126,255,.35);transform:translateX(3px)}
.int-card:hover::after{opacity:1}
.int-card.featured{border-color:rgba(47,126,255,.30);background:linear-gradient(105deg,var(--bg2),var(--accent-soft))}
.int-logo{width:44px;height:44px;border-radius:10px;display:flex;align-items:center;justify-content:center;font-size:1.2rem;flex-shrink:0;border:1px solid var(--border)}
.int-info{flex:1;min-width:0}
.int-title{font-family:var(--font-d);font-size:.93rem;font-weight:700;letter-spacing:-.015em;color:var(--text)}
.int-company{font-size:.78rem;color:var(--muted);margin-top:.12rem}
.int-meta{display:flex;gap:.4rem;flex-wrap:wrap;margin-top:.45rem}
.int-chip{font-size:.67rem;padding:.12rem .5rem;border-radius:4px;background:rgba(255,255,255,.05);border:1px solid rgba(255,255,255,.08);color:var(--muted)}
.int-chip.highlight{background:var(--accent-soft);border-color:rgba(47,126,255,.22);color:var(--accent)}
.int-chip.coral{background:rgba(255,96,88,.08);border-color:rgba(255,96,88,.18);color:var(--coral)}
.int-right{text-align:right;flex-shrink:0}
.int-match{font-family:var(--font-d);font-size:1.4rem;font-weight:800;letter-spacing:-.05em;color:var(--accent);line-height:1}
.int-match-lbl{font-size:.6rem;color:var(--muted);margin-top:.1rem;letter-spacing:.03em;text-transform:uppercase}
.int-apply-btn{margin-top:.55rem;padding:.45rem .85rem;border-radius:100px;background:var(--accent);color:#FFFFFF;border:none;font-family:var(--font-b);font-size:.72rem;font-weight:700;cursor:pointer;transition:all .2s;display:block;min-height:40px}
.int-apply-btn:hover{background:var(--accent2);transform:translateY(-1px)}
.int-apply-btn.applied{background:rgba(47,126,255,.12);color:var(--accent);cursor:default}

/* DETAIL VIEW */
.detail-header{display:flex;align-items:flex-start;gap:1.25rem;margin-bottom:2rem;padding-bottom:2rem;border-bottom:1px solid var(--border)}
.detail-logo{width:64px;height:64px;border-radius:14px;display:flex;align-items:center;justify-content:center;font-size:2rem;flex-shrink:0}
.detail-title{font-family:var(--font-d);font-size:clamp(1.3rem,2.5vw,1.5rem);font-weight:800;letter-spacing:-.03em;margin-bottom:.25rem}
.detail-company{color:var(--muted);font-size:.9rem}
.detail-grid{display:grid;grid-template-columns:1fr minmax(280px,320px);gap:2rem}
.detail-section{margin-bottom:1.75rem}
.detail-section h4{font-family:var(--font-d);font-size:.9rem;font-weight:700;letter-spacing:.04em;text-transform:uppercase;color:var(--muted);margin-bottom:.85rem}
.detail-section p{font-size:.88rem;color:var(--text);line-height:1.65}
.milestone-list{list-style:none;display:flex;flex-direction:column;gap:.75rem}
.milestone-item{display:flex;gap:.75rem;font-size:.85rem}
.milestone-num{width:24px;height:24px;border-radius:50%;background:var(--accent-soft);border:1px solid rgba(47,126,255,.25);display:flex;align-items:center;justify-content:center;font-size:.65rem;font-weight:700;color:var(--accent);flex-shrink:0;margin-top:.1rem}
.detail-sidebar-card{background:var(--bg2);border:1px solid var(--border);border-radius:14px;padding:1.5rem;margin-bottom:1rem}
.detail-sidebar-card h5{font-family:var(--font-d);font-size:.85rem;font-weight:700;letter-spacing:.03em;text-transform:uppercase;color:var(--muted);margin-bottom:1rem}
.info-row{display:flex;justify-content:space-between;font-size:.83rem;padding:.45rem 0;border-bottom:1px solid var(--border)}
.info-row:last-child{border-bottom:none}
.info-row .label{color:var(--muted)}
.info-row .value{color:var(--text);font-weight:500}
.apply-big{width:100%;padding:.85rem;border-radius:100px;background:var(--accent);color:#FFFFFF;border:none;font-family:var(--font-b);font-size:.95rem;font-weight:700;cursor:pointer;transition:all .25s;margin-top:.5rem}
.apply-big:hover{background:var(--accent2)}
.apply-big.applied{background:rgba(47,126,255,.15);color:var(--accent);cursor:default}

/* CANDIDATE CARDS */
.cand-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(275px,1fr));gap:.9rem}
.cand-card{background:var(--bg2);border:1px solid var(--border);border-radius:14px;padding:1.2rem;cursor:pointer;transition:all .22s;position:relative;overflow:hidden}
.cand-card::before{content:'';position:absolute;top:0;left:0;right:0;height:2px;background:linear-gradient(90deg,transparent,var(--accent),transparent);opacity:0;transition:opacity .3s}
.cand-card:hover{border-color:rgba(255,105,64,.28);transform:translateY(-3px);box-shadow:0 12px 32px var(--shadow)}
.cand-card:hover::before{opacity:.5}
.cand-card.starred{border-color:rgba(47,126,255,.30);background:linear-gradient(135deg,var(--bg2),var(--accent-soft))}
.cand-card.starred::before{opacity:.7}
.best-badge{position:absolute;top:.7rem;right:.7rem;background:var(--accent);color:#FFFFFF;font-size:.58rem;font-weight:800;padding:.12rem .45rem;border-radius:100px;letter-spacing:.05em;box-shadow:0 2px 8px rgba(47,126,255,.4)}
.cand-avatar{width:46px;height:46px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:.88rem;font-weight:800;margin-bottom:.7rem;box-shadow:0 0 0 3px var(--bg),0 0 0 4px rgba(47,126,255,.20)}
.cand-name{font-family:var(--font-d);font-size:1rem;font-weight:700;letter-spacing:-.025em}
.cand-uni{font-size:.73rem;color:var(--muted);margin:.1rem 0 .7rem}
.cand-match-row{display:flex;align-items:baseline;gap:.3rem;margin-bottom:.55rem}
.cand-match-num{font-family:var(--font-d);font-size:1.45rem;font-weight:800;letter-spacing:-.05em}
.cand-match-lbl{font-size:.68rem;color:var(--muted)}
.cand-skills{display:flex;gap:.25rem;flex-wrap:wrap;margin-bottom:.95rem}
.cand-skill{font-size:.63rem;background:rgba(255,255,255,.05);padding:.1rem .38rem;border-radius:4px;color:var(--muted);border:1px solid rgba(255,255,255,.07)}
.cand-actions{display:flex;gap:.35rem}
.cand-btn{flex:1;padding:.5rem;border-radius:8px;border:none;font-family:var(--font-b);font-size:.72rem;cursor:pointer;transition:all .18s;font-weight:600;min-height:40px}
.cand-btn.shortlist{background:rgba(47,126,255,.10);color:var(--accent)}
.cand-btn.shortlist:hover{background:rgba(47,126,255,.20)}
.cand-btn.interview{background:rgba(255,255,255,.07);color:var(--text)}
.cand-btn.interview:hover{background:rgba(255,255,255,.13)}
.cand-btn.reject{background:rgba(255,96,88,.07);color:var(--coral)}
.cand-btn.reject:hover{background:rgba(255,96,88,.14)}
.cand-btn.shortlisted{background:rgba(47,126,255,.18);color:var(--accent);cursor:default}

/* PIPELINE */
.pipeline{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:.85rem;margin-top:1.5rem}
.pipeline-col{background:var(--bg2);border:1px solid var(--border);border-radius:12px;padding:.9rem;min-height:160px}
.pipeline-col-title{font-size:.68rem;font-weight:700;letter-spacing:.07em;text-transform:uppercase;color:var(--muted);margin-bottom:.8rem;display:flex;align-items:center;gap:.4rem}
.pipeline-count{background:rgba(255,255,255,.07);color:var(--text2);border-radius:100px;padding:.05rem .4rem;font-size:.65rem;font-weight:600}
.pipeline-card{background:var(--bg3);border:1px solid var(--border);border-radius:8px;padding:.7rem .8rem;margin-bottom:.45rem;font-size:.78rem;transition:all .2s}
.pipeline-card:hover{border-color:var(--border2);transform:translateX(2px)}
.pipeline-card-name{font-weight:600;color:var(--text);margin-bottom:.15rem}
.pipeline-card-detail{color:var(--muted);font-size:.7rem}
.pipeline-card-score{font-family:var(--font-d);font-size:.85rem;font-weight:800;letter-spacing:-.02em;margin-top:.2rem}
.progress-section{margin-top:2rem}
.prog-card{background:var(--bg2);border:1px solid var(--border);border-radius:12px;padding:1rem 1.15rem;margin-bottom:.65rem;transition:border-color .2s}
.prog-card:hover{border-color:var(--border2)}
.prog-header{display:flex;justify-content:space-between;align-items:center;margin-bottom:.55rem}
.prog-name{font-size:.83rem;font-weight:600;letter-spacing:-.01em}
.prog-pct{font-size:.8rem;font-weight:700;color:var(--accent)}
.prog-bar{height:5px;background:rgba(255,255,255,.07);border-radius:100px;overflow:hidden;margin-bottom:.35rem}
.prog-fill{height:100%;border-radius:100px;background:linear-gradient(90deg,var(--accent),var(--accent2))}
.prog-meta{font-size:.7rem;color:var(--muted)}

/* TOAST */
.toast{position:fixed;bottom:2rem;left:50%;transform:translateX(-50%) translateY(100px);background:var(--bg3);border:1px solid rgba(47,126,255,.30);border-radius:100px;padding:.65rem 1.5rem;font-size:.83rem;color:var(--text);z-index:999;transition:transform .4s ease;white-space:nowrap;pointer-events:none}
.toast.show{transform:translateX(-50%) translateY(0)}
.toast span{color:var(--accent)}

/* LANDING PAGE */
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--text);font-family:var(--font-b);font-size:16px;line-height:1.7;overflow-x:hidden}
section{padding:clamp(4rem,8vw,7rem) clamp(1.5rem,5vw,4rem)}
.hero{min-height:100vh;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:clamp(4rem,10vw,8rem) clamp(1.5rem,5vw,4rem);position:relative;overflow:hidden}
.hero-glow{position:absolute;top:20%;left:50%;transform:translateX(-50%);width:700px;height:400px;background:radial-gradient(ellipse at center,var(--accent-glow) 0%,transparent 70%);pointer-events:none}
.hero-badge{display:inline-flex;align-items:center;gap:.5rem;background:var(--accent-soft);border:1px solid rgba(47,126,255,.20);border-radius:100px;padding:.35rem 1rem;font-size:.75rem;color:var(--accent);letter-spacing:.06em;text-transform:uppercase;font-weight:500;margin-bottom:2rem}
.hero-badge::before{content:'';width:6px;height:6px;border-radius:50%;background:var(--accent);animation:pulse 2s infinite}
@keyframes pulse{0%,100%{opacity:1}50%{opacity:.4}}
h1{font-family:var(--font-d);font-size:clamp(2.5rem,6vw,4.5rem);font-weight:800;line-height:1;letter-spacing:-.04em;max-width:1150px;margin-bottom:1.5rem}
h1 em{font-style:normal;color:transparent;-webkit-text-stroke:1.5px var(--accent)}
.hero-sub{max-width:540px;color:var(--muted);font-size:clamp(0.9rem,1.5vw,1.05rem);font-weight:300;margin-bottom:1rem;line-height:1.65}
.hero-choice-label{font-size:.75rem;letter-spacing:.1em;text-transform:uppercase;color:var(--muted);font-weight:500;margin-bottom:1.25rem}
.hero-ctas{display:flex;gap:1.25rem;align-items:stretch;flex-wrap:wrap;justify-content:center;width:100%;max-width:780px}
.choice-card{flex:1;min-width:280px;max-width:360px;border-radius:20px;padding:2rem 2.25rem 2.25rem;cursor:pointer;border:none;text-align:left;font-family:var(--font-b);transition:transform .25s,box-shadow .25s;position:relative;overflow:hidden;display:flex;flex-direction:column;gap:.75rem}
.choice-card:hover{transform:translateY(-4px)}
.choice-card.student{background:var(--accent);box-shadow:0 0 0 0 rgba(47,126,255,.30)}
.choice-card.student:hover{box-shadow:0 20px 60px rgba(47,126,255,.35)}
.choice-card.company{background:var(--bg2);border:1px solid rgba(255,255,255,.14)}
.choice-card.company:hover{border-color:rgba(255,255,255,.3);box-shadow:0 20px 60px var(--shadow)}
.choice-icon{font-size:2rem;line-height:1;margin-bottom:.25rem}
.choice-role{font-family:var(--font-d);font-size:1.5rem;font-weight:800;letter-spacing:-.03em;line-height:1}
.student .choice-role{color:#FFFFFF}.company .choice-role{color:var(--text)}
.choice-desc{font-size:.88rem;line-height:1.5}
.student .choice-desc{color:rgba(255,255,255,.75)}.company .choice-desc{color:var(--muted)}
.choice-perks{list-style:none;display:flex;flex-direction:column;gap:.45rem;margin-top:.5rem}
.choice-perks li{font-size:.8rem;display:flex;align-items:center;gap:.5rem}
.student .choice-perks li{color:rgba(255,255,255,.80)}.company .choice-perks li{color:var(--muted)}
.choice-perks li::before{content:'✓';font-size:.72rem;font-weight:700;flex-shrink:0}
.student .choice-perks li::before{color:#FFFFFF}.company .choice-perks li::before{color:var(--accent)}
.choice-cta{margin-top:auto;padding-top:1.5rem;display:flex;align-items:center;justify-content:space-between}
.choice-cta-text{font-size:.88rem;font-weight:600;letter-spacing:-.01em}
.student .choice-cta-text{color:#FFFFFF}.company .choice-cta-text{color:var(--text)}
.choice-arrow{width:36px;height:36px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:1rem;transition:transform .2s}
.student .choice-arrow{background:rgba(255,255,255,.18);color:#FFFFFF}.company .choice-arrow{background:rgba(255,255,255,.08);color:var(--text)}
.choice-card:hover .choice-arrow{transform:translateX(4px)}
.hero-stats{display:flex;gap:3.5rem;margin-top:5rem;padding-top:2.5rem;border-top:1px solid var(--border);flex-wrap:wrap;justify-content:center}
.hero-stat-num{font-family:var(--font-d);font-size:clamp(1.8rem,3vw,2.2rem);font-weight:800;letter-spacing:-.04em;line-height:1}
.hero-stat-num span{color:var(--accent)}
.hero-stat-label{font-size:.78rem;color:var(--muted);margin-top:.3rem}

/* COUNTDOWN */
.countdown-section{background:linear-gradient(135deg,var(--accent-soft),rgba(99,102,241,.05));border-top:1px solid var(--border);border-bottom:1px solid var(--border);padding:3.5rem clamp(1.5rem,5vw,4rem);text-align:center}
.countdown-label{font-size:.75rem;letter-spacing:.12em;text-transform:uppercase;color:var(--accent);font-weight:500;margin-bottom:1.5rem}
.countdown-title{font-family:var(--font-d);font-size:clamp(1.3rem,2.5vw,1.5rem);font-weight:800;letter-spacing:-.03em;margin-bottom:2rem}
.countdown-digits{display:flex;gap:1.5rem;justify-content:center;align-items:flex-end;flex-wrap:wrap}
.countdown-unit{text-align:center;min-width:80px}
.countdown-num{font-family:var(--font-d);font-size:clamp(2rem,5vw,3.5rem);font-weight:800;letter-spacing:-.05em;line-height:1;color:var(--text);background:var(--bg2);border:1px solid var(--border);border-radius:12px;padding:.5rem 1rem;min-width:90px;display:block}
.countdown-lbl{font-size:.72rem;color:var(--muted);margin-top:.5rem;letter-spacing:.06em;text-transform:uppercase}
.countdown-sep{font-family:var(--font-d);font-size:clamp(1.5rem,3vw,2.5rem);font-weight:800;color:var(--muted);margin-bottom:1rem;display:none}

/* PROBLEM */
.problem{background:var(--bg)}
.problem-grid{display:grid;grid-template-columns:1fr 1fr;gap:2px;margin-top:4rem;border:1px solid var(--border);border-radius:20px;overflow:hidden;position:relative}
.prob-card{background:var(--bg2);padding:2.5rem}
.prob-card.right{border-left:2px solid var(--border)}
.prob-icon{width:48px;height:48px;border-radius:12px;display:flex;align-items:center;justify-content:center;font-size:1.4rem;margin-bottom:1.5rem}
.icon-s{background:var(--accent-soft)}.icon-c{background:rgba(255,105,64,.1)}
.prob-card h3{font-family:var(--font-d);font-size:clamp(1.1rem,2vw,1.3rem);font-weight:700;letter-spacing:-.02em;margin-bottom:1.5rem}
.pain-list{list-style:none;display:flex;flex-direction:column;gap:.9rem}
.pain-list li{display:flex;align-items:flex-start;gap:.75rem;font-size:.9rem;color:var(--muted);line-height:1.5}
.pain-dot{width:5px;height:5px;border-radius:50%;background:var(--coral);flex-shrink:0;margin-top:.6rem}
.problem-vs{position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);width:44px;height:44px;border-radius:50%;background:var(--bg3);border:1px solid var(--border);display:flex;align-items:center;justify-content:center;font-size:.72rem;font-weight:600;color:var(--muted);z-index:10;letter-spacing:.04em}

/* SOLUTION */
.solution{background:linear-gradient(180deg,var(--bg) 0%,var(--bg2) 100%)}
.solution-header{display:grid;grid-template-columns:1fr 1fr;gap:4rem;align-items:start;margin-bottom:5rem}
.solution-desc{color:var(--muted);font-size:clamp(0.9rem,1.5vw,1rem);font-weight:300;margin-top:1.5rem;line-height:1.65}
.features-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:1.5px;border:1px solid var(--border);border-radius:20px;overflow:hidden}
.feat-card{background:var(--bg2);padding:2rem 1.75rem;transition:background .3s}
.feat-card:hover{background:var(--bg3)}
.feat-num{font-family:var(--font-d);font-size:clamp(1.8rem,4vw,2.5rem);font-weight:800;letter-spacing:-.05em;color:rgba(47,126,255,.15);line-height:1;margin-bottom:1rem}
.feat-card h4{font-family:var(--font-d);font-size:clamp(0.9rem,1.5vw,1.05rem);font-weight:700;letter-spacing:-.02em;margin-bottom:.6rem}
.feat-card p{font-size:.85rem;color:var(--muted);line-height:1.55}

/* HOW IT WORKS */
.how{background:var(--bg)}
.how-tabs{display:flex;gap:0;margin-top:3rem;margin-bottom:3.5rem;border:1px solid var(--border);border-radius:100px;width:fit-content;overflow:hidden;flex-wrap:wrap}
.how-tab{padding:.65rem 1.75rem;background:transparent;border:none;color:var(--muted);font-family:var(--font-b);font-size:.88rem;cursor:pointer;transition:all .2s}
.how-tab.active{background:var(--accent);color:#FFFFFF;font-weight:700;border-radius:100px}
.steps{display:none}
.steps.active{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:2rem}
.step{display:flex;flex-direction:column;gap:1rem;position:relative}
.step::after{content:'→';position:absolute;right:-1.5rem;top:1.5rem;color:var(--muted);font-size:1.2rem}
.step:last-child::after{display:none}
.step-num{width:44px;height:44px;border-radius:12px;border:1px solid rgba(47,126,255,.30);background:var(--accent-soft);display:flex;align-items:center;justify-content:center;font-family:var(--font-d);font-size:1rem;font-weight:800;color:var(--accent);letter-spacing:-.03em}
.step h4{font-family:var(--font-d);font-size:clamp(0.9rem,1.5vw,1.05rem);font-weight:700;letter-spacing:-.02em}
.step p{font-size:.86rem;color:var(--muted);line-height:1.55}

/* DEMO */
.interactive{background:var(--bg2);border-top:1px solid var(--border)}
.demo-tabs-row{display:flex;gap:0;margin-top:3rem;border:1px solid var(--border);border-radius:100px;width:fit-content;overflow:hidden;flex-wrap:wrap}
.demo-toggle{padding:.65rem 1.75rem;background:transparent;border:none;color:var(--muted);font-family:var(--font-b);font-size:.88rem;cursor:pointer;transition:all .2s}
.demo-toggle.active{background:var(--accent);color:#FFFFFF;font-weight:700;border-radius:100px}
.demo-shell{margin-top:2.5rem;background:var(--bg2);border:1px solid var(--border);border-radius:16px;overflow:hidden;box-shadow:0 40px 100px var(--shadow)}
.demo-topbar{background:var(--bg3);padding:.7rem 1.25rem;display:flex;align-items:center;gap:.5rem;border-bottom:1px solid var(--border)}
.ddot{width:10px;height:10px;border-radius:50%}
.ddot.r{background:#FF5F57}.ddot.y{background:#FEBC2E}.ddot.g{background:#28C840}
.demo-url{margin-left:.75rem;background:var(--bg4);border:1px solid var(--border);border-radius:6px;padding:.2rem .85rem;font-size:.72rem;color:var(--muted);flex:1;max-width:280px}
.demo-content{display:grid;grid-template-columns:minmax(180px,200px) 1fr;min-height:560px}
.demo-sidebar{background:var(--bg3);border-right:1px solid var(--border);padding:1.25rem .85rem;overflow-y:auto}
.demo-sidebar-logo{font-family:var(--font-d);font-size:.95rem;font-weight:800;letter-spacing:-.03em;color:var(--text);margin-bottom:1.75rem;padding:0 .4rem}
.demo-sidebar-logo span{color:var(--accent)}
.demo-nav{display:flex;align-items:center;gap:.55rem;padding:.5rem .65rem;border-radius:7px;font-size:.78rem;color:var(--muted);margin-bottom:.15rem;cursor:pointer;transition:all .15s}
.demo-nav.active{background:var(--accent-soft);color:var(--accent)}
.demo-nav:hover:not(.active){background:var(--bg4);color:var(--text)}
.demo-main{padding:1.5rem;overflow:hidden}
.demo-caption{text-align:center;margin-top:1.25rem;font-size:.8rem;color:var(--muted)}
.demo-caption strong{color:var(--text)}
.demo-panel-inner{display:none}
.demo-panel-inner.active{display:block;animation:fadeIn .3s ease}
@keyframes fadeIn{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:translateY(0)}}
.try-it-note{display:inline-flex;align-items:center;gap:.5rem;background:var(--accent-glow);border:1px solid rgba(47,126,255,.15);border-radius:100px;padding:.3rem .85rem;font-size:.75rem;color:var(--accent);margin-top:1.5rem}
.d-int-card{background:var(--bg3);border:1px solid var(--border);border-radius:9px;padding:.9rem 1rem;display:flex;align-items:center;gap:.85rem;margin-bottom:.6rem;cursor:pointer;transition:border-color .2s}
.d-int-card:hover{border-color:var(--border2)}
.d-int-card.top-match{border-color:var(--border2);background:var(--accent-soft)}
.d-int-logo{width:36px;height:36px;border-radius:7px;display:flex;align-items:center;justify-content:center;font-size:1rem;flex-shrink:0}
.d-int-info{flex:1;min-width:0}
.d-int-title{font-size:.8rem;font-weight:600;color:var(--text);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.d-int-meta{font-size:.68rem;color:var(--muted);margin-top:.1rem}
.d-int-score{font-family:var(--font-d);font-size:1rem;font-weight:800;letter-spacing:-.03em;color:var(--accent)}
.d-score-lbl{font-size:.6rem;color:var(--muted)}
.d-cand-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(120px,1fr));gap:.6rem}
.d-cand-card{background:var(--bg3);border:1px solid var(--border);border-radius:9px;padding:.85rem;text-align:center;cursor:pointer;transition:all .2s}
.d-cand-card:hover{border-color:rgba(255,105,64,.25);transform:translateY(-2px)}
.d-cand-card.best{border-color:var(--border2);background:var(--accent-soft)}
.d-best-badge{font-size:.55rem;font-weight:700;background:var(--accent);color:#FFFFFF;padding:.1rem .4rem;border-radius:100px;display:inline-block;margin-bottom:.35rem;letter-spacing:.04em}
.d-cand-av{width:38px;height:38px;border-radius:50%;margin:0 auto .5rem;display:flex;align-items:center;justify-content:center;font-size:.75rem;font-weight:700}
.d-cand-name{font-size:.75rem;font-weight:600;color:var(--text)}
.d-cand-uni{font-size:.62rem;color:var(--muted)}
.d-cand-score{font-family:var(--font-d);font-size:.9rem;font-weight:800;color:var(--accent);margin:.35rem 0 .1rem}
.d-filter-row{display:flex;gap:.4rem;margin-bottom:.85rem;flex-wrap:wrap}
.d-chip{font-size:.65rem;padding:.2rem .55rem;border-radius:100px;border:1px solid var(--border);color:var(--muted);cursor:pointer;background:transparent;font-family:var(--font-b);transition:all .15s}
.d-chip.on{background:var(--accent-soft);border-color:rgba(47,126,255,.30);color:var(--accent)}

/* DUAL VALUE */
.dual{background:var(--bg3)}
.dual-grid{display:grid;grid-template-columns:1fr 1fr;gap:1.5rem;margin-top:4rem}
.value-card{border-radius:20px;padding:3rem;position:relative;overflow:hidden}
.value-card.student{background:var(--accent-soft);border:1px solid var(--border2)}
.value-card.company{background:rgba(255,105,64,.05);border:1px solid rgba(255,105,64,.15)}
.value-tag{display:inline-block;padding:.3rem .9rem;border-radius:100px;font-size:.72rem;font-weight:600;letter-spacing:.05em;text-transform:uppercase;margin-bottom:1.5rem}
.student .value-tag{background:rgba(47,126,255,.12);color:var(--accent)}
.company .value-tag{background:rgba(255,105,64,.12);color:var(--coral)}
.value-card h3{font-family:var(--font-d);font-size:clamp(1.3rem,2.5vw,1.5rem);font-weight:800;letter-spacing:-.03em;margin-bottom:.75rem}
.value-card>p{color:var(--muted);font-size:.9rem;margin-bottom:2rem}
.value-list{list-style:none;display:flex;flex-direction:column;gap:.85rem}
.value-list li{display:flex;align-items:flex-start;gap:.75rem;font-size:.88rem;color:var(--text)}
.check{width:18px;height:18px;border-radius:50%;flex-shrink:0;display:flex;align-items:center;justify-content:center;margin-top:.1rem;font-size:.62rem}
.student .check{background:rgba(47,126,255,.15);color:var(--accent)}
.company .check{background:rgba(255,105,64,.15);color:var(--coral)}
.value-bg-text{position:absolute;bottom:-1rem;right:-.5rem;font-family:var(--font-d);font-size:7rem;font-weight:800;opacity:.04;line-height:1;pointer-events:none;letter-spacing:-.05em}

/* IMPACT */
.impact{background:var(--bg);border-top:1px solid var(--border)}
.impact-inner{display:flex;align-items:center;gap:1px;background:var(--border);border-radius:20px;overflow:hidden;border:1px solid var(--border);flex-wrap:wrap}
.impact-stat{flex:1;min-width:200px;background:var(--bg2);padding:3rem 2rem;text-align:center}
.impact-num{font-family:var(--font-d);font-size:clamp(2.2rem,5vw,3.5rem);font-weight:800;letter-spacing:-.05em;line-height:1;color:var(--accent)}
.impact-label{color:var(--muted);font-size:.83rem;margin-top:.5rem}
.impact-desc{color:var(--text);font-size:.76rem;margin-top:.25rem}

/* TESTIMONIALS */
.testimonials{background:var(--bg2)}
.testi-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:1.5rem;margin-top:3.5rem}
.testi-card{background:var(--bg3);border:1px solid var(--border);border-radius:16px;padding:1.75rem;transition:border-color .3s}
.testi-card:hover{border-color:rgba(255,255,255,.15)}
.quote{font-size:.9rem;color:var(--text);line-height:1.6;margin-bottom:1.5rem;font-style:italic}
.testi-author{display:flex;align-items:center;gap:.75rem}
.avatar{width:38px;height:38px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:.75rem;font-weight:700}
.av-s1{background:rgba(47,126,255,.15);color:var(--accent)}
.av-c1{background:rgba(255,105,64,.15);color:var(--coral)}
.av-s2{background:rgba(99,102,241,.15);color:#818CF8}
.author-name{font-size:.83rem;font-weight:500}
.author-role{font-size:.75rem;color:var(--muted)}

/* PRICING */
.pricing{background:var(--bg)}
.pricing-intro{display:grid;grid-template-columns:1fr 1fr;gap:4rem;align-items:end;margin-bottom:4rem}
.pricing-note{font-size:.85rem;color:var(--muted);line-height:1.65}
.pricing-note strong{color:var(--text)}
.pricing-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:1.5rem}
.plan-card{border-radius:20px;padding:2.5rem;border:1px solid var(--border);background:var(--bg2);position:relative;transition:border-color .3s}
.plan-card:hover{border-color:rgba(255,255,255,.18)}
.plan-card.featured{border-color:var(--border2);background:linear-gradient(135deg,var(--accent-soft),var(--bg2))}
.plan-badge{position:absolute;top:-1px;left:50%;transform:translateX(-50%);background:var(--accent);color:#FFFFFF;font-size:.68rem;font-weight:700;padding:.22rem 1rem;border-radius:0 0 8px 8px;letter-spacing:.05em;text-transform:uppercase;z-index:1}
.plan-name{font-family:var(--font-d);font-size:1.05rem;font-weight:700;letter-spacing:-.02em;margin-bottom:.4rem}
.plan-who{font-size:.75rem;color:var(--muted);margin-bottom:1.25rem}
.plan-price{font-family:var(--font-d);font-size:clamp(2rem,4vw,3rem);font-weight:800;letter-spacing:-.05em;line-height:1;margin-bottom:.25rem}
.plan-price span{font-size:1rem;font-weight:400;color:var(--muted)}
.plan-desc{font-size:.8rem;color:var(--muted);margin-bottom:2rem;min-height:2.5rem}
.plan-features{list-style:none;display:flex;flex-direction:column;gap:.65rem}
.plan-features li{font-size:.83rem;color:var(--text);display:flex;align-items:center;gap:.55rem}
.plan-features li::before{content:'✓';color:var(--accent);font-size:.75rem;font-weight:700;flex-shrink:0}
.plan-cta{width:100%;margin-top:2rem;padding:.82rem;border-radius:100px;font-family:var(--font-b);font-size:.88rem;cursor:pointer;transition:all .25s;font-weight:500}
.plan-cta-outline{background:transparent;border:1px solid var(--border);color:var(--text)}
.plan-cta-outline:hover{border-color:rgba(255,255,255,.3)}
.plan-cta-filled{background:var(--accent);border:none;color:#FFFFFF;font-weight:700}
.plan-cta-filled:hover{background:var(--accent2)}
.pricing-disclaimer{text-align:center;margin-top:2rem;font-size:.78rem;color:var(--muted)}
.pricing-disclaimer strong{color:var(--text)}

/* NOTIFY */
.notify{background:var(--bg2);border-top:1px solid var(--border)}
.notify-inner{display:grid;grid-template-columns:1fr 1fr;gap:6rem;align-items:center}
.notify-left h2{margin-bottom:1rem}
.notify-left p{color:var(--muted);font-size:1rem;margin-bottom:2rem;line-height:1.65}
.notify-perks{display:flex;flex-direction:column;gap:.85rem}
.notify-perk{display:flex;align-items:flex-start;gap:.75rem;font-size:.88rem}
.notify-perk-icon{width:32px;height:32px;border-radius:8px;background:var(--accent-soft);display:flex;align-items:center;justify-content:center;font-size:.85rem;flex-shrink:0;margin-top:.1rem}
.notify-perk-text strong{display:block;font-weight:600;margin-bottom:.1rem;font-size:.88rem}
.notify-perk-text span{font-size:.78rem;color:var(--muted)}
.notify-counter{display:flex;align-items:center;gap:.75rem;margin-top:2rem;padding:.75rem 1rem;background:var(--accent-glow);border:1px solid rgba(47,126,255,.15);border-radius:10px}
.counter-avs{display:flex}
.counter-av{width:28px;height:28px;border-radius:50%;border:2px solid var(--bg2);margin-left:-7px;display:flex;align-items:center;justify-content:center;font-size:.6rem;font-weight:700}
.counter-av:first-child{margin-left:0}
.counter-text{font-size:.78rem;color:var(--muted)}
.counter-text strong{color:var(--accent)}
.notify-right{background:var(--bg3);border:1px solid var(--border);border-radius:24px;padding:2.5rem}
.notify-role-toggle{display:flex;background:var(--bg);border-radius:100px;padding:3px;margin-bottom:1.75rem;border:1px solid var(--border)}
.role-btn{flex:1;padding:.5rem;border-radius:100px;border:none;background:transparent;color:var(--muted);font-family:var(--font-b);font-size:.83rem;cursor:pointer;transition:all .2s}
.role-btn.active{background:var(--accent);color:#FFFFFF;font-weight:700}
.notify-form{display:flex;flex-direction:column;gap:.8rem}
.form-row{display:grid;grid-template-columns:1fr 1fr;gap:.7rem}
.form-field{display:flex;flex-direction:column;gap:.35rem}
.form-field label{font-size:.73rem;color:var(--muted);letter-spacing:.02em}
.form-field input,.form-field select{background:var(--bg2);border:1px solid var(--border);border-radius:10px;padding:.65rem .9rem;color:var(--text);font-family:var(--font-b);font-size:.88rem;outline:none;transition:border-color .2s;width:100%}
.form-field input:focus,.form-field select:focus{border-color:var(--border2)}
.form-field input::placeholder{color:var(--muted)}
.form-field select option{background:var(--bg2)}
.notify-submit{width:100%;padding:.88rem;border-radius:100px;background:var(--accent);color:#FFFFFF;border:none;font-family:var(--font-b);font-size:.92rem;font-weight:700;cursor:pointer;transition:all .25s;margin-top:.4rem}
.notify-submit:hover{background:var(--accent2);transform:translateY(-2px)}
.notify-disclaimer{font-size:.7rem;color:var(--muted);text-align:center;margin-top:.65rem}
.notify-success{display:none;text-align:center;padding:2rem 1rem}
.notify-success-icon{font-size:3rem;margin-bottom:1rem}
.notify-success h3{font-family:var(--font-d);font-size:1.4rem;font-weight:800;letter-spacing:-.03em;margin-bottom:.5rem}
.notify-success p{font-size:.85rem;color:var(--muted)}
.success-spot{margin-top:1.5rem;padding:1rem;background:var(--accent-glow);border:1px solid rgba(47,126,255,.15);border-radius:10px;font-size:.8rem;color:var(--muted)}
.success-spot strong{color:var(--accent)}

/* FINAL CTA */
.final-cta{background:var(--bg);border-top:1px solid var(--border);text-align:center;padding:clamp(5rem,10vw,8rem) clamp(1.5rem,5vw,4rem)}
.final-cta h2{font-size:clamp(2rem,4vw,3.4rem);max-width:700px;margin:0 auto 1.5rem}
.final-cta p{color:var(--muted);max-width:480px;margin:0 auto 2.5rem}
.cta-group{display:flex;gap:1rem;justify-content:center;flex-wrap:wrap}
.btn-cta-big{padding:1rem 2.5rem;border-radius:100px;font-family:var(--font-b);font-size:1rem;font-weight:600;cursor:pointer;transition:all .25s;text-decoration:none;min-height:56px;display:inline-flex;align-items:center;justify-content:center}
.btn-cta-big.lime{background:var(--accent);color:#FFFFFF;border:none}
.btn-cta-big.lime:hover{background:var(--accent2);transform:translateY(-2px)}
.btn-cta-big.ghost{background:transparent;color:var(--text);border:1px solid var(--border)}
.btn-cta-big.ghost:hover{border-color:var(--border2);background:var(--accent-soft)}

/* FOOTER */
footer{background:var(--bg2);border-top:1px solid var(--border);padding:clamp(2rem,5vw,4rem) clamp(1.5rem,5vw,4rem)}
.footer-top{display:grid;grid-template-columns:2fr repeat(3,1fr);gap:4rem;margin-bottom:3rem;padding-bottom:3rem;border-bottom:1px solid var(--border)}
.footer-brand p{color:var(--muted);font-size:.85rem;margin-top:.75rem;max-width:240px}
.footer-col h5{font-family:var(--font-d);font-size:.75rem;font-weight:700;letter-spacing:.08em;text-transform:uppercase;color:var(--muted);margin-bottom:1.25rem}
.footer-col ul{list-style:none;display:flex;flex-direction:column;gap:.6rem}
.footer-col a{color:var(--muted);text-decoration:none;font-size:.85rem;transition:color .2s}
.footer-col a:hover{color:var(--text)}
.footer-bottom{display:flex;align-items:center;justify-content:space-between;font-size:.77rem;color:var(--muted);flex-wrap:wrap;gap:1rem;margin-top:2rem;padding-top:2rem;border-top:1px solid var(--border)}

/* REVEAL ANIMATION */
.reveal{opacity:0;transform:translateY(28px);transition:opacity .65s ease,transform .65s ease}
.reveal.visible{opacity:1;transform:translateY(0)}
.reveal.d1{transition-delay:.1s}.reveal.d2{transition-delay:.2s}.reveal.d3{transition-delay:.3s}

/* NAV */
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
nav{position:fixed;top:0;left:0;right:0;z-index:200;display:flex;align-items:center;justify-content:space-between;padding:1rem clamp(1.5rem,5vw,3.5rem);background:rgba(5,12,26,.92);backdrop-filter:blur(20px);-webkit-backdrop-filter:blur(20px);border-bottom:1px solid var(--border);transition:background .3s}
[data-theme="light"] nav{background:rgba(240,244,252,.93)}
nav ul{display:flex;gap:2rem;list-style:none}
nav ul a{color:var(--muted);text-decoration:none;font-size:.85rem;font-family:var(--font-b);transition:color .2s}
nav ul a:hover{color:var(--text)}
.nav-ctas{display:flex;gap:.75rem;align-items:center}
.logo{font-family:var(--font-d);font-size:1.4rem;font-weight:800;letter-spacing:-.03em;color:var(--text);text-decoration:none;cursor:pointer}
.logo span{color:var(--accent)}
.nav-instagram{display:inline-flex;align-items:center;gap:.35rem;color:var(--muted);text-decoration:none;font-size:.78rem;padding:.35rem .65rem;border-radius:8px;border:1px solid var(--border);transition:all .2s}
.nav-instagram:hover{border-color:var(--border2);background:var(--accent-soft)}

/* BUTTONS */
.btn-ghost{padding:.5rem 1.2rem;border-radius:100px;border:1px solid var(--border);color:var(--text);background:transparent;font-family:var(--font-b);font-size:.85rem;cursor:pointer;transition:all .2s;text-decoration:none;min-height:44px;display:inline-flex;align-items:center;justify-content:center}
.btn-ghost:hover{border-color:var(--border2);background:var(--accent-soft)}
.btn-lime,.btn-accent{padding:.5rem 1.25rem;border-radius:100px;background:var(--accent);color:#FFFFFF;font-family:var(--font-b);font-size:.85rem;font-weight:600;cursor:pointer;border:none;transition:all .2s;text-decoration:none;min-height:44px;display:inline-flex;align-items:center;justify-content:center}
.btn-lime:hover,.btn-accent:hover{background:var(--accent2);transform:translateY(-1px);box-shadow:0 4px 20px var(--accent-glow)}

/* SECTION STYLES */
.section-label{font-size:.75rem;letter-spacing:.12em;text-transform:uppercase;color:var(--accent);font-weight:500;margin-bottom:1.25rem}
h2{font-family:var(--font-d);font-size:clamp(2rem,4vw,3.4rem);font-weight:800;letter-spacing:-.035em;line-height:1.05}
.max-w{max-width:1200px;margin:0 auto}

/* MOBILE MENU */
.hamburger{display:none;flex-direction:column;justify-content:center;align-items:center;gap:4px;width:40px;height:40px;border:1px solid var(--border2);background:var(--accent-soft);border-radius:10px;cursor:pointer;padding:0;transition:all .25s;flex-shrink:0}
.hamburger:hover{background:rgba(47,126,255,.18);border-color:var(--accent);transform:scale(1.05)}
.hamburger span{display:block;width:18px;height:2px;background:var(--accent);border-radius:2px;transition:all .3s}
.hamburger span:nth-child(2){width:12px;margin-left:0}
.hamburger.open{background:var(--accent);border-color:var(--accent)}
.hamburger.open span{background:#fff;width:16px}
.hamburger.open span:nth-child(1){transform:translateY(6px) rotate(45deg)}
.hamburger.open span:nth-child(2){opacity:0;transform:scaleX(0)}
.hamburger.open span:nth-child(3){transform:translateY(-6px) rotate(-45deg)}
.mobile-menu-overlay{display:none;position:fixed;inset:0;background:rgba(0,0,0,.6);backdrop-filter:blur(6px);z-index:190}
.mobile-menu-overlay.open{display:block}
.mobile-menu{display:none;position:fixed;top:0;right:0;width:min(320px,88vw);height:100%;background:var(--bg2);border-left:1px solid var(--border);z-index:195;flex-direction:column;transition:transform .55s cubic-bezier(.16,1,.3,1);padding:0;box-shadow:-12px 0 60px var(--shadow);transform:translateX(100%)}
.mobile-menu.open{transform:translateX(0)}
.mobile-menu-header{display:flex;align-items:center;justify-content:space-between;padding:1.25rem 1.5rem;border-bottom:1px solid var(--border);background:var(--bg3)}
.mobile-menu-close{background:rgba(255,255,255,.08);border:1px solid var(--border);color:var(--muted);width:34px;height:34px;border-radius:50%;cursor:pointer;font-size:.85rem;display:flex;align-items:center;justify-content:center;transition:all .2s}
.mobile-menu-close:hover{background:var(--accent);border-color:var(--accent);color:#fff}
.mobile-menu-nav{flex:1;overflow-y:auto;padding:1.5rem}
.mobile-menu-nav ul{display:flex;flex-direction:column;gap:.5rem}
.mobile-menu-nav a{display:block;padding:.75rem 1rem;color:var(--muted);text-decoration:none;font-size:.9rem;font-family:var(--font-b);transition:all .2s;border-radius:8px}
.mobile-menu-nav a:hover{background:var(--accent-soft);color:var(--text)}

/* RESPONSIVE */
@media (max-width:900px){
  .hamburger{display:flex}
  nav ul{display:none}
  nav .nav-ctas .btn-ghost{display:none}
  nav .nav-ctas .btn-lime{padding:.4rem .8rem;font-size:.8rem}
  .hero-ctas{flex-direction:column}
  .choice-card{width:100%;max-width:360px}
  .pricing-intro{grid-template-columns:1fr}
  .pricing-intro .max-w{margin:0 auto}
  .notify-inner{grid-template-columns:1fr}
  .notify-right{margin-top:2rem}
  .countdown-digits{gap:1rem}
  .countdown-unit{min-width:70px}
  .countdown-num{font-size:clamp(1.5rem,4vw,2.5rem);padding:.4rem .7rem;min-width:70px}
  .countdown-sep{display:block}
}
@media (max-width:768px){
  .problem-grid{grid-template-columns:1fr}
  .prob-card.right{border-left:none;border-top:2px solid var(--border)}
  .problem-vs{display:none}
  .dual-grid{grid-template-columns:1fr}
  .value-card.student{border-bottom:1px solid var(--border2)}
  .value-card.company{border:none}
  .footer-top{grid-template-columns:1fr 1fr}
  .footer-col:nth-child(3),.footer-col:nth-child(4){grid-column:span 2}
  .filter-bar{flex-direction:column;align-items:stretch}
  .filter-search{flex:none}
  .filter-count{margin-left:0;margin-top:.5rem}
}
@media (max-width:600px){
  .choice-card{padding:1.5rem}
  .choice-role{font-size:1.25rem}
  .choice-desc{font-size:.8rem}
  .choice-perks{margin-top:.25rem}
  .choice-perks li{font-size:.75rem}
  .features-grid{grid-template-columns:1fr}
  .feat-card{padding:1.5rem}
  .steps{grid-template-columns:1fr}
  .step::after{display:none}
  .demo-content{grid-template-columns:1fr}
  .demo-sidebar{display:none}
  .demo-main{min-height:300px}
  .testi-grid{grid-template-columns:1fr}
  .footer-top{grid-template-columns:1fr}
  .footer-col:nth-child(2),.footer-col:nth-child(3),.footer-col:nth-child(4){grid-column:span 1}
}
@media (max-width:400px){
  .hero{padding:4rem 1.5rem 5rem}
  h1{font-size:2.5rem}
  .hero-ctas{flex-direction:column}
  .countdown-digits{flex-direction:column;align-items:center}
  .countdown-unit{margin-bottom:.5rem}
  .countdown-sep{transform:rotate(90deg);display:block !important;margin:.5rem 0}
  .cand-grid{grid-template-columns:1fr}
  .pipeline{grid-template-columns:1fr}
  .form-row{grid-template-columns:1fr}
}
@media print{
  .modal-overlay,.app-shell,nav,.hamburger,.mobile-menu-overlay,.mobile-menu,.toast{display:none !important}
  body,section{page-break-inside:avoid}
}
</style>
</head>
<body>
<!-- LOGIN MODAL -->
<div class="modal-overlay" id="loginModal">
  <div class="modal">
    <button class="modal-close" id="closeModal">&times;</button>
    <div class="modal-logo">NEX<span>TERNS</span></div>
    <h3>Welcome Back</h3>
    <p class="modal-sub">Sign in to access your personalized dashboard</p>
    <div class="demo-creds">
      <strong>Demo Credentials</strong>
      <code>student@nexterns.com / password123</code>
      <code>company@nexterns.com / password123</code>
    </div>
    <div class="modal-tabs">
      <button class="modal-tab active">Student</button>
      <button class="modal-tab">Company</button>
    </div>
    <form id="loginForm">
      <div class="mfield">
        <label>Email Address</label>
        <input type="email" id="email" placeholder="your@email.com" required>
      </div>
      <div class="mfield">
        <label>Password</label>
        <input type="password" id="password" placeholder="••••••••" required>
      </div>
      <button type="submit" class="modal-submit">Sign In</button>
      <div class="modal-error" id="loginError"></div>
    </form>
  </div>
</div>

<!-- APP SHELL -->
<div class="app-shell" id="appShell">
  <header class="app-topbar">
    <div class="app-logo">NEX<span>TERNS</span></div>
    <div class="app-user">
      <div class="app-avatar">JH</div>
      <span class="app-username">Julio Herrera</span>
    </div>
  </header>
  <div class="app-body">
    <aside class="app-sidebar">
      <div class="app-sidebar-label">Main Menu</div>
      <button class="app-nav-item active" data-panel="dashboard">📊 Dashboard</button>
      <button class="app-nav-item" data-panel="internships">💼 Internships</button>
      <button class="app-nav-item" data-panel="candidates">👥 Candidates</button>
      <button class="app-nav-item" data-panel="pipeline">📈 Pipeline</button>
      <div class="app-sidebar-divider"></div>
      <div class="app-sidebar-label">Account</div>
      <button class="app-nav-item" data-panel="profile">👤 Profile</button>
      <button class="app-nav-item" id="appLogout">🔒 Logout</button>
    </aside>
    <main class="app-main">
      <section class="app-panel active" id="dashboard">
        <h1 class="panel-heading">Dashboard</h1>
        <p class="panel-sub">Overview of your activity</p>
      </section>
      <section class="app-panel" id="internships">
        <button class="back-btn">← Back</button>
        <h1 class="panel-heading">Available Internships</h1>
        <p class="panel-sub">Find your perfect match</p>
        <div class="filter-bar">
          <select class="filter-select"><option>All Industries</option><option>Tech</option></select>
          <input type="text" class="filter-search" placeholder="Search...">
          <span class="filter-count">24 results</span>
        </div>
        <div class="internship-grid">
          <article class="int-card featured">
            <div class="int-logo">A</div>
            <div class="int-info">
              <h3 class="int-title">AI Research Intern</h3>
              <p class="int-company">Acme Corporation</p>
              <div class="int-meta">
                <span class="int-chip highlight">AI/ML</span>
                <span class="int-chip">Remote</span>
                <span class="int-chip">Paid</span>
              </div>
            </div>
            <div class="int-right">
              <div class="int-match">98%</div>
              <p class="int-match-lbl">MATCH</p>
              <button class="int-apply-btn">Apply Now</button>
            </div>
          </article>
          <article class="int-card">
            <div class="int-logo">B</div>
            <div class="int-info">
              <h3 class="int-title">Frontend Developer</h3>
              <p class="int-company">Beta Solutions</p>
              <div class="int-meta">
                <span class="int-chip">Web Dev</span>
                <span class="int-chip">Hybrid</span>
              </div>
            </div>
            <div class="int-right">
              <div class="int-match">85%</div>
              <p class="int-match-lbl">MATCH</p>
              <button class="int-apply-btn">Apply Now</button>
            </div>
          </article>
        </div>
      </section>
      <section class="app-panel" id="candidates">
        <button class="back-btn">← Back</button>
        <h1 class="panel-heading">Candidate Pool</h1>
        <p class="panel-sub">Top talent waiting for you</p>
        <div class="cand-grid">
          <article class="cand-card starred">
            <div class="best-badge">BEST MATCH</div>
            <div class="cand-avatar">MK</div>
            <h3 class="cand-name">Maria Kim</h3>
            <p class="cand-uni">Stanford University</p>
            <div class="cand-match-row"><span class="cand-match-num">98%</span><span class="cand-match-lbl">Match</span></div>
            <div class="cand-skills"><span class="cand-skill">Python</span><span class="cand-skill">ML</span></div>
            <div class="cand-actions">
              <button class="cand-btn shortlist">Shortlist</button>
              <button class="cand-btn interview">Interview</button>
            </div>
          </article>
        </div>
      </section>
      <section class="app-panel" id="pipeline">
        <button class="back-btn">← Back</button>
        <h1 class="panel-heading">Hiring Pipeline</h1>
        <div class="pipeline">
          <div class="pipeline-col"><h4 class="pipeline-col-title">📥 Applied <span class="pipeline-count">12</span></h4></div>
          <div class="pipeline-col"><h4 class="pipeline-col-title">👀 Reviewing <span class="pipeline-count">8</span></h4></div>
          <div class="pipeline-col"><h4 class="pipeline-col-title">💬 Interviewing <span class="pipeline-count">5</span></h4></div>
          <div class="pipeline-col"><h4 class="pipeline-col-title">✅ Hired <span class="pipeline-count">3</span></h4></div>
        </div>
      </section>
    </main>
  </div>
</div>

<!-- TOAST -->
<div class="toast" id="toast"></div>

<!-- NAVIGATION -->
<nav>
  <a href="#" class="logo">NEX<span>TERNS</span></a>
  <ul>
    <li><a href="#problem">Problem</a></li>
    <li><a href="#solution">Solution</a></li>
    <li><a href="#how">How It Works</a></li>
    <li><a href="#pricing">Pricing</a></li>
  </ul>
  <div class="nav-ctas">
    <a href="#notify" class="btn-ghost">Get Notified</a>
    <button class="btn-lime" id="openLogin">Sign In</button>
  </div>
  <button class="hamburger" id="hamburger">
    <span></span><span></span><span></span>
  </button>
</nav>

<!-- MOBILE MENU -->
<div class="mobile-menu-overlay" id="mobileOverlay"></div>
<div class="mobile-menu" id="mobileMenu">
  <div class="mobile-menu-header">
    <a href="#" class="logo">NEX<span>TERNS</span></a>
    <button class="mobile-menu-close" id="mobileClose">&times;</button>
  </div>
  <nav class="mobile-menu-nav">
    <ul>
      <li><a href="#problem">Problem</a></li>
      <li><a href="#solution">Solution</a></li>
      <li><a href="#how">How It Works</a></li>
      <li><a href="#pricing">Pricing</a></li>
      <li><a href="#notify">Get Notified</a></li>
      <li><button class="btn-lime" id="mobileLogin" style="width:100%;justify-content:center">Sign In</button></li>
    </ul>
  </nav>
</div>

<!-- MAIN CONTENT -->
<main>
  <!-- HERO -->
  <section class="hero">
    <div class="hero-glow"></div>
    <div class="hero-badge reveal">
      <span></span> Connecting Talent with Opportunity
    </div>
    <h1>NEX<span>TERNS</span> — <em>Where Talent</em> Meets Opportunity</h1>
    <p class="hero-sub reveal d1">Bridging the gap between ambitious students and forward-thinking companies through intelligent matching and seamless recruitment.</p>
    <p class="hero-choice-label reveal d2">Join us as a:</p>
    <div class="hero-ctas reveal d3">
      <button class="choice-card student">
        <span class="choice-icon">🎓</span>
        <h3 class="choice-role">Student</h3>
        <p class="choice-desc">Discover internships tailored to your skills and aspirations</p>
        <ul class="choice-perks">
          <li>Personalized internship matches</li>
          <li>Skill assessment & recommendations</li>
          <li>Application tracking</li>
        </ul>
        <div class="choice-cta"><span class="choice-cta-text">Start your journey</span><span class="choice-arrow">→</span></div>
      </button>
      <button class="choice-card company">
        <span class="choice-icon">🏢</span>
        <h3 class="choice-role">Company</h3>
        <p class="choice-desc">Find exceptional talent that fits your culture and needs</p>
        <ul class="choice-perks">
          <li>AI-powered candidate matching</li>
          <li>Streamlined hiring pipeline</li>
          <li>Diverse talent pool</li>
        </ul>
        <div class="choice-cta"><span class="choice-cta-text">Start hiring</span><span class="choice-arrow">→</span></div>
      </button>
    </div>
    <div class="hero-stats reveal d3">
      <div class="hero-stat"><p class="hero-stat-num"><span>500</span>+</p><p class="hero-stat-label">Internships Posted</p></div>
      <div class="hero-stat"><p class="hero-stat-num"><span>10K</span>+</p><p class="hero-stat-label">Students Matched</p></div>
      <div class="hero-stat"><p class="hero-stat-num"><span>200</span>+</p><p class="hero-stat-label">Companies</p></div>
      <div class="hero-stat"><p class="hero-stat-num"><span>98</span>%</p><p class="hero-stat-label">Match Accuracy</p></div>
    </div>
  </section>

  <!-- COUNTDOWN -->
  <section class="countdown-section">
    <p class="countdown-label reveal">NEXT APPLICATION BATCH</p>
    <h2 class="countdown-title reveal d1">Don't Miss the Next Opportunity</h2>
    <div class="countdown-digits reveal d2">
      <div class="countdown-unit"><span class="countdown-num" id="days">00</span><span class="countdown-lbl">DAYS</span></div>
      <span class="countdown-sep">:</span>
      <div class="countdown-unit"><span class="countdown-num" id="hours">00</span><span class="countdown-lbl">HOURS</span></div>
      <span class="countdown-sep">:</span>
      <div class="countdown-unit"><span class="countdown-num" id="minutes">00</span><span class="countdown-lbl">MINUTES</span></div>
      <span class="countdown-sep">:</span>
      <div class="countdown-unit"><span class="countdown-num" id="seconds">00</span><span class="countdown-lbl">SECONDS</span></div>
    </div>
  </section>

  <!-- PROBLEM -->
  <section class="problem" id="problem">
    <div class="max-w">
      <p class="section-label reveal">THE PROBLEM</p>
      <h2 class="reveal d1">The Recruitment Dilemma</h2>
      <div class="problem-grid reveal d2">
        <div class="prob-card"><div class="prob-icon icon-s">🎓</div><h3>Students Struggle to Stand Out</h3>
          <ul class="pain-list">
            <li><span class="pain-dot"></span>Generic applications get lost in the crowd</li>
            <li><span class="pain-dot"></span>Difficult to find internships matching their skills</li>
            <li><span class="pain-dot"></span>No visibility into application status</li>
          </ul>
        </div>
        <div class="prob-card right"><div class="prob-icon icon-c">🏢</div><h3>Companies Waste Time & Resources</h3>
          <ul class="pain-list">
            <li><span class="pain-dot"></span>Sifting through hundreds of unqualified applicants</li>
            <li><span class="pain-dot"></span>Manual screening is time-consuming and biased</li>
            <li><span class="pain-dot"></span>Miss out on great candidates due to poor matching</li>
          </ul>
        </div>
        <div class="problem-vs">VS</div>
      </div>
    </div>
  </section>

  <!-- SOLUTION -->
  <section class="solution" id="solution">
    <div class="max-w">
      <p class="section-label reveal">OUR SOLUTION</p>
      <h2 class="reveal d1">Intelligent Matching, <span style="color:var(--accent)">Seamless Recruitment</span></h2>
      <div class="solution-header reveal d2">
        <div><p class="solution-desc">NEXTERNS uses AI to connect students with internships that align with their skills, interests, and career goals, while helping companies find the perfect candidates efficiently.</p></div>
        <div style="text-align:right"><a href="#notify" class="btn-lime reveal d3">Get Early Access</a></div>
      </div>
      <div class="features-grid reveal d3">
        <div class="feat-card"><div class="feat-num">01</div><h4>AI-Powered Matching</h4><p>Our algorithm analyzes skills, experience, and preferences to find perfect fits</p></div>
        <div class="feat-card"><div class="feat-num">02</div><h4>Smart Applications</h4><p>Students apply with one click, companies receive curated candidates</p></div>
        <div class="feat-card"><div class="feat-num">03</div><h4>Seamless Pipeline</h4><p>Track applications, schedule interviews, and manage hires in one place</p></div>
        <div class="feat-card"><div class="feat-num">04</div><h4>Data-Driven Insights</h4><p>Get analytics on hiring trends, candidate quality, and process efficiency</p></div>
        <div class="feat-card"><div class="feat-num">05</div><h4>Diversity Focused</h4><p>Built-in tools to promote inclusive hiring and diverse talent pools</p></div>
        <div class="feat-card"><div class="feat-num">06</div><h4>Real-Time Updates</h4><p>Instant notifications for new matches, messages, and application status</p></div>
      </div>
    </div>
  </section>

  <!-- HOW IT WORKS -->
  <section class="how" id="how">
    <div class="max-w">
      <p class="section-label reveal">HOW IT WORKS</p>
      <h2 class="reveal d1">Simple, Powerful, Effective</h2>
      <div class="how-tabs reveal d2">
        <button class="how-tab active" data-tab="students">For Students</button>
        <button class="how-tab" data-tab="companies">For Companies</button>
      </div>
      <div class="steps active" id="studentsSteps">
        <div class="step"><div class="step-num">1</div><h4>Create Your Profile</h4><p>Tell us about your skills, interests, and career goals</p></div>
        <div class="step"><div class="step-num">2</div><h4>Get Matched</h4><p>Our AI finds internships that are perfect for you</p></div>
        <div class="step"><div class="step-num">3</div><h4>Apply in One Click</h4><p>Submit applications instantly to multiple opportunities</p></div>
      </div>
      <div class="steps" id="companiesSteps">
        <div class="step"><div class="step-num">1</div><h4>Post Your Internship</h4><p>Create a detailed listing with your requirements</p></div>
        <div class="step"><div class="step-num">2</div><h4>Receive Curated Candidates</h4><p>Get applications from students who match your criteria</p></div>
        <div class="step"><div class="step-num">3</div><h4>Hire the Best</h4><p>Review, interview, and hire top talent efficiently</p></div>
      </div>
    </div>
  </section>

  <!-- DEMO -->
  <section class="interactive">
    <div class="max-w">
      <p class="section-label reveal">SEE IT IN ACTION</p>
      <h2 class="reveal d1">Experience the Future of Recruitment</h2>
      <div class="demo-tabs-row reveal d2">
        <button class="demo-toggle active" data-demo="student">Student View</button>
        <button class="demo-toggle" data-demo="company">Company View</button>
      </div>
      <div class="try-it-note reveal d3">Try it yourself with demo credentials above</div>
      <div class="demo-shell reveal d3">
        <div class="demo-topbar"><div class="ddot r"></div><div class="ddot y"></div><div class="ddot g"></div><div class="demo-url">app.nexterns.com/dashboard</div></div>
        <div class="demo-content">
          <aside class="demo-sidebar">
            <div class="demo-sidebar-logo">NEX<span>TERNS</span></div>
            <button class="demo-nav active">📊 Dashboard</button>
            <button class="demo-nav">💼 Internships</button>
            <button class="demo-nav">⭐ Saved</button>
            <button class="demo-nav">⚙️ Settings</button>
          </aside>
          <main class="demo-main">
            <div class="demo-panel-inner active" id="demoStudent">
              <h4 style="margin-bottom:1rem;color:var(--muted);font-size:.8rem;letter-spacing:.05em;text-transform:uppercase">TOP MATCHES</h4>
              <div class="d-int-card top-match"><div class="d-int-logo">A</div><div class="d-int-info"><p class="d-int-title">AI Research Intern</p><p class="d-int-meta">Acme Corp • Remote • $50/hr</p></div><div><p class="d-int-score">98%</p><p class="d-score-lbl">MATCH</p></div></div>
              <div class="d-int-card"><div class="d-int-logo">G</div><div class="d-int-info"><p class="d-int-title">Data Science Intern</p><p class="d-int-meta">Globant • Hybrid • $45/hr</p></div><div><p class="d-int-score">92%</p><p class="d-score-lbl">MATCH</p></div></div>
              <div class="d-filter-row"><button class="d-chip on">All</button><button class="d-chip">Tech</button><button class="d-chip">Finance</button></div>
            </div>
            <div class="demo-panel-inner" id="demoCompany">
              <h4 style="margin-bottom:1rem;color:var(--muted);font-size:.8rem;letter-spacing:.05em;text-transform:uppercase">TOP CANDIDATES</h4>
              <div class="d-cand-grid">
                <div class="d-cand-card best"><span class="d-best-badge">BEST</span><div class="d-cand-av">MK</div><p class="d-cand-name">Maria Kim</p><p class="d-cand-uni">Stanford</p><p class="d-cand-score">98%</p></div>
                <div class="d-cand-card"><div class="d-cand-av">JD</div><p class="d-cand-name">John Doe</p><p class="d-cand-uni">MIT</p><p class="d-cand-score">87%</p></div>
                <div class="d-cand-card"><div class="d-cand-av">SA</div><p class="d-cand-name">Sarah Adams</p><p class="d-cand-uni">Harvard</p><p class="d-cand-score">85%</p></div>
              </div>
              <div class="d-filter-row"><button class="d-chip on">All</button><button class="d-chip">Shortlisted</button><button class="d-chip">Interviewing</button></div>
            </div>
          </main>
        </div>
        <p class="demo-caption">✨ <strong>Real-time matching</strong> as you browse - No more endless scrolling through unqualified candidates</p>
      </div>
    </div>
  </section>

  <!-- DUAL VALUE -->
  <section class="dual">
    <div class="max-w">
      <p class="section-label reveal">WHY NEXTERNS</p>
      <h2 class="reveal d1">Built for Both Sides of the Equation</h2>
      <div class="dual-grid reveal d2">
        <div class="value-card student">
          <span class="value-tag">For Students</span>
          <h3>Your Career, Accelerated</h3>
          <p>We don't just help you find internships - we help you find the <em>right</em> internships that will launch your career.</p>
          <ul class="value-list">
            <li><span class="check">✓</span>AI-powered recommendations based on your unique profile</li>
            <li><span class="check">✓</span>One-click applications to multiple opportunities</li>
            <li><span class="check">✓</span>Real-time updates on your application status</li>
            <li><span class="check">✓</span>Skill assessments to identify your strengths</li>
            <li><span class="check">✓</span>Build a portfolio that stands out to employers</li>
          </ul>
          <span class="value-bg-text">STUDENTS</span>
        </div>
        <div class="value-card company">
          <span class="value-tag">For Companies</span>
          <h3>Hire Smarter, Faster</h3>
          <p>Stop wasting time on unqualified candidates. Our intelligent matching system delivers top talent that fits your needs.</p>
          <ul class="value-list">
            <li><span class="check">✓</span>AI-curated candidate pool matching your criteria</li>
            <li><span class="check">✓</span>Streamlined hiring pipeline from application to offer</li>
            <li><span class="check">✓</span>Diversity and inclusion tools built-in</li>
            <li><span class="check">✓</span>Data-driven insights on hiring trends</li>
            <li><span class="check">✓</span>Seamless collaboration with your hiring team</li>
          </ul>
          <span class="value-bg-text">COMPANIES</span>
        </div>
      </div>
    </div>
  </section>

  <!-- IMPACT -->
  <section class="impact">
    <div class="max-w">
      <p class="section-label reveal">BY THE NUMBERS</p>
      <h2 class="reveal d1">Making a Real Impact</h2>
      <div class="impact-inner reveal d2">
        <div class="impact-stat"><p class="impact-num">500+</p><p class="impact-label">Internships Posted</p><p class="impact-desc">Across all industries and experience levels</p></div>
        <div class="impact-stat"><p class="impact-num">10K+</p><p class="impact-label">Students Matched</p><p class="impact-desc">With their dream internships</p></div>
        <div class="impact-stat"><p class="impact-num">200+</p><p class="impact-label">Companies</p><p class="impact-desc">From startups to Fortune 500</p></div>
        <div class="impact-stat"><p class="impact-num">98%</p><p class="impact-label">Match Accuracy</p><p class="impact-desc">Satisfaction rate from both sides</p></div>
      </div>
    </div>
  </section>

  <!-- TESTIMONIALS -->
  <section class="testimonials">
    <div class="max-w">
      <p class="section-label reveal">TESTIMONIALS</p>
      <h2 class="reveal d1">What Our Users Say</h2>
      <div class="testi-grid reveal d2">
        <article class="testi-card">
          <blockquote class="quote">"NEXTERNS helped me land my dream internship at a top tech company. The matching algorithm understood my skills better than I did!"</blockquote>
          <div class="testi-author"><div class="avatar av-s1">SK</div><div><p class="author-name">Sarah Kim</p><p class="author-role">Computer Science Student, Stanford</p></div></div>
        </article>
        <article class="testi-card">
          <blockquote class="quote">"We've reduced our hiring time by 60% since using NEXTERNS. The quality of candidates is exceptional, and the platform is incredibly easy to use."</blockquote>
          <div class="testi-author"><div class="avatar av-c1">MR</div><div><p class="author-name">Michael Rodriguez</p><p class="author-role">Hiring Manager, TechCorp</p></div></div>
        </article>
        <article class="testi-card">
          <blockquote class="quote">"The best part is how transparent the process is. I always know where I stand with my applications, and I've discovered opportunities I never would have found on my own."</blockquote>
          <div class="testi-author"><div class="avatar av-s2">JW</div><div><p class="author-name">Jamie Wilson</p><p class="author-role">Business Student, NYU</p></div></div>
        </article>
      </div>
    </div>
  </section>

  <!-- PRICING -->
  <section class="pricing" id="pricing">
    <div class="max-w">
      <p class="section-label reveal">PRICING</p>
      <h2 class="reveal d1">Simple, Transparent Pricing</h2>
      <div class="pricing-intro reveal d2">
        <div><p class="pricing-note">Whether you're a <strong>student looking for your first opportunity</strong> or a <strong>company building your talent pipeline</strong>, we have a plan that fits your needs.</p></div>
        <div style="text-align:right"><p class="pricing-note"><strong>All plans include:</strong> Unlimited matches, Real-time updates, Dedicated support</p></div>
      </div>
      <div class="pricing-grid reveal d3">
        <div class="plan-card">
          <h3 class="plan-name">Starter</h3><p class="plan-who">For individual students</p>
          <div class="plan-price">$0<span>/month</span></div>
          <p class="plan-desc">Basic matching and application features</p>
          <ul class="plan-features"><li>Up to 10 applications/month</li><li>Basic profile visibility</li><li>Standard matching algorithm</li><li>Email support</li></ul>
          <button class="plan-cta plan-cta-outline">Get Started</button>
        </div>
        <div class="plan-card featured">
          <div class="plan-badge">MOST POPULAR</div>
          <h3 class="plan-name">Pro</h3><p class="plan-who">For serious job seekers</p>
          <div class="plan-price">$19<span>/month</span></div>
          <p class="plan-desc">Enhanced features and priority access</p>
          <ul class="plan-features"><li>Unlimited applications</li><li>Priority profile visibility</li><li>Advanced matching algorithm</li><li>Skill assessments</li><li>Portfolio builder</li><li>Priority support</li></ul>
          <button class="plan-cta plan-cta-filled">Get Started</button>
        </div>
        <div class="plan-card">
          <h3 class="plan-name">Enterprise</h3><p class="plan-who">For companies & teams</p>
          <div class="plan-price">$99<span>/month</span></div>
          <p class="plan-desc">Full platform access for hiring teams</p>
          <ul class="plan-features"><li>Unlimited job postings</li><li>Team collaboration tools</li><li>Custom matching criteria</li><li>Diversity analytics</li><li>API access</li><li>Dedicated account manager</li></ul>
          <button class="plan-cta plan-cta-outline">Get Started</button>
        </div>
      </div>
      <p class="pricing-disclaimer reveal d3"><strong>Note:</strong> All prices are in USD. We offer custom pricing for large organizations. <a href="#notify" style="color:var(--accent)">Contact us</a> to learn more.</p>
    </div>
  </section>

  <!-- NOTIFY -->
  <section class="notify" id="notify">
    <div class="max-w">
      <div class="notify-inner">
        <div class="notify-left">
          <p class="section-label reveal">STAY INFORMED</p>
          <h2 class="reveal d1">Be the First to Know</h2>
          <p class="reveal d2">Get notified when NEXTERNS launches. We'll send you exclusive early access, special offers, and updates on our progress.</p>
          <div class="notify-perks reveal d3">
            <div class="notify-perk"><div class="notify-perk-icon">📧</div><div class="notify-perk-text"><strong>Early Access</strong><span>Be among the first to try NEXTERNS</span></div></div>
            <div class="notify-perk"><div class="notify-perk-icon">🎁</div><div class="notify-perk-text"><strong>Exclusive Offers</strong><span>Special discounts for early adopters</span></div></div>
            <div class="notify-perk"><div class="notify-perk-icon">📈</div><div class="notify-perk-text"><strong>Regular Updates</strong><span>Stay informed about our progress</span></div></div>
          </div>
          <div class="notify-counter reveal d3">
            <div class="counter-avs">
              <div class="counter-av av-s1">1</div><div class="counter-av av-c1">2</div><div class="counter-av av-s2">3</div>
              <div class="counter-av" style="background:rgba(16,185,129,.15);color:#10B981">4</div>
              <div class="counter-av" style="background:rgba(245,158,11,.15);color:#F59E0B">5</div>
            </div>
            <div class="counter-text">Join <strong>500+</strong> people already on the waitlist</div>
          </div>
        </div>
        <div class="notify-right reveal d2">
          <div class="notify-role-toggle">
            <button class="role-btn active" data-role="student">I'm a Student</button>
            <button class="role-btn" data-role="company">I'm a Company</button>
          </div>
          <form class="notify-form" id="notifyForm">
            <div class="form-row">
              <div class="form-field"><label for="notifyName">Full Name</label><input type="text" id="notifyName" placeholder="John Doe" required></div>
              <div class="form-field"><label for="notifyEmail">Email Address</label><input type="email" id="notifyEmail" placeholder="john@email.com" required></div>
            </div>
            <div class="form-field"><label for="notifyRole">I'm interested in</label>
              <select id="notifyRole"><option value="internships">Finding Internships</option><option value="hiring">Hiring Talent</option><option value="both">Both</option></select>
            </div>
            <button type="submit" class="notify-submit">Join Waitlist</button>
            <p class="notify-disclaimer">We respect your privacy. No spam, ever.</p>
          </form>
          <div class="notify-success" id="notifySuccess">
            <div class="notify-success-icon">✅</div>
            <h3>You're on the List!</h3>
            <p>We'll notify you when NEXTERNS launches.</p>
            <div class="success-spot">In the meantime, follow us on <strong>LinkedIn</strong> for updates</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- FINAL CTA -->
  <section class="final-cta">
    <div class="max-w">
      <p class="section-label reveal">READY TO BEGIN?</p>
      <h2 class="reveal d1">The Future of Recruitment Starts Here</h2>
      <p class="reveal d2">Join NEXTERNS and experience a smarter way to connect talent with opportunity.</p>
      <div class="cta-group reveal d3">
        <a href="#notify" class="btn-cta-big lime">Join the Waitlist</a>
        <button class="btn-cta-big ghost" id="finalLogin">Sign In Now</button>
      </div>
    </div>
  </section>
</main>

<footer>
  <div class="footer-top">
    <div class="footer-col footer-brand">
      <a href="#" class="logo">NEX<span>TERNS</span></a>
      <p>Connecting talent with opportunity through intelligent matching and seamless recruitment.</p>
    </div>
    <div class="footer-col"><h5>Product</h5><ul><li><a href="#how">How It Works</a></li><li><a href="#pricing">Pricing</a></li><li><a href="#">Features</a></li><li><a href="#">Integrations</a></li></ul></div>
    <div class="footer-col"><h5>For Students</h5><ul><li><a href="#">Find Internships</a></li><li><a href="#">Career Resources</a></li><li><a href="#">Success Stories</a></li><li><a href="#">FAQ</a></li></ul></div>
    <div class="footer-col"><h5>For Companies</h5><ul><li><a href="#">Post a Job</a></li><li><a href="#">Talent Pool</a></li><li><a href="#">Hiring Resources</a></li><li><a href="#">Support</a></li></ul></div>
  </div>
  <div class="footer-bottom">
    <p>© 2026 NEXTERNS. All rights reserved.</p>
    <div><a href="#" style="margin-right:1.5rem">Privacy Policy</a><a href="#" style="margin-right:1.5rem">Terms of Service</a><a href="#">Cookie Settings</a></div>
  </div>
</footer>

<script>
// INITIALIZE
document.addEventListener('DOMContentLoaded', function() {
  const savedTheme = localStorage.getItem('theme') || 'dark';
  document.documentElement.setAttribute('data-theme', savedTheme);
  initReveal();
  initCountdown();
  initModal();
  initMobileMenu();
  initTabs();
  initNotify();
  initAppShell();
  initToasts();
});

// REVEAL ANIMATION
function initReveal() {
  const reveals = document.querySelectorAll('.reveal');
  const checkReveal = () => reveals.forEach(r => {
    const top = r.getBoundingClientRect().top;
    if (top < window.innerHeight - 100) r.classList.add('visible');
  });
  checkReveal();
  window.addEventListener('scroll', checkReveal);
}

// COUNTDOWN
function initCountdown() {
  const target = new Date();
  target.setDate(target.getDate() + 30);
  const update = () => {
    const now = new Date(), diff = target - now;
    if (diff <= 0) return;
    const d = Math.floor(diff / 86400000);
    const h = Math.floor((diff % 86400000) / 3600000);
    const m = Math.floor((diff % 3600000) / 60000);
    const s = Math.floor((diff % 60000) / 1000);
    document.getElementById('days').textContent = String(d).padStart(2, '0');
    document.getElementById('hours').textContent = String(h).padStart(2, '0');
    document.getElementById('minutes').textContent = String(m).padStart(2, '0');
    document.getElementById('seconds').textContent = String(s).padStart(2, '0');
  };
  update();
  setInterval(update, 1000);
}

// MODAL
function initModal() {
  const modal = document.getElementById('loginModal');
  const openBtns = [document.getElementById('openLogin'), document.getElementById('mobileLogin'), document.getElementById('finalLogin')];
  const closeBtn = document.getElementById('closeModal');
  const form = document.getElementById('loginForm');
  const error = document.getElementById('loginError');
  const appLogout = document.getElementById('appLogout');

  const open = () => { modal.classList.add('open'); document.body.style.overflow = 'hidden'; error.textContent = ''; };
  const close = () => { modal.classList.remove('open'); document.body.style.overflow = ''; form.reset(); };

  openBtns.forEach(btn => btn && btn.addEventListener('click', open));
  closeBtn && closeBtn.addEventListener('click', close);
  modal.addEventListener('click', e => e.target === modal && close());
  document.addEventListener('keydown', e => e.key === 'Escape' && modal.classList.contains('open') && close());

  // Tab switching
  modal.querySelectorAll('.modal-tab').forEach(tab => {
    tab.addEventListener('click', () => {
      modal.querySelectorAll('.modal-tab').forEach(t => t.classList.remove('active'));
      tab.classList.add('active');
    });
  });

  // Form submit
  form.addEventListener('submit', e => {
    e.preventDefault();
    const email = form.email.value, password = form.password.value;
    if ((email === 'student@nexterns.com' && password === 'password123') || (email === 'company@nexterns.com' && password === 'password123')) {
      close();
      showAppShell();
      showToast('Welcome back! Accessing dashboard...');
    } else {
      error.textContent = 'Invalid credentials. Try: student@nexterns.com / password123';
    }
  });

  // Logout
  appLogout && appLogout.addEventListener('click', () => { hideAppShell(); showToast('Logged out successfully'); });
}

// APP SHELL
function showAppShell() { document.getElementById('appShell').classList.add('open'); document.body.style.overflow = 'hidden'; }
function hideAppShell() { 
  document.getElementById('appShell').classList.remove('open'); 
  document.body.style.overflow = '';
  document.querySelectorAll('.app-panel').forEach(p => p.classList.remove('active'));
  document.getElementById('dashboard').classList.add('active');
  document.querySelectorAll('.app-nav-item').forEach(n => n.classList.remove('active'));
  document.querySelector('[data-panel="dashboard"]').classList.add('active');
}

function initAppShell() {
  document.querySelectorAll('.app-nav-item[data-panel]').forEach(item => {
    item.addEventListener('click', () => {
      const panelId = item.getAttribute('data-panel');
      document.querySelectorAll('.app-nav-item').forEach(n => n.classList.remove('active'));
      item.classList.add('active');
      document.querySelectorAll('.app-panel').forEach(p => p.classList.remove('active'));
      document.getElementById(panelId).classList.add('active');
      
      const backBtn = document.querySelector('#' + panelId + ' .back-btn');
      backBtn && backBtn.addEventListener('click', () => {
        document.querySelectorAll('.app-panel').forEach(p => p.classList.remove('active'));
        document.getElementById('dashboard').classList.add('active');
        document.querySelectorAll('.app-nav-item').forEach(n => n.classList.remove('active'));
        document.querySelector('[data-panel="dashboard"]').classList.add('active');
      });
    });
  });
  
  document.addEventListener('keydown', e => e.key === 'Escape' && document.getElementById('appShell').classList.contains('open') && hideAppShell());
}

// MOBILE MENU
function initMobileMenu() {
  const hamburger = document.getElementById('hamburger');
  const menu = document.getElementById('mobileMenu');
  const overlay = document.getElementById('mobileOverlay');
  const close = document.getElementById('mobileClose');
  
  const open = () => { hamburger.classList.add('open'); menu.classList.add('open'); overlay.classList.add('open'); document.body.style.overflow = 'hidden'; };
  const closeMenu = () => { hamburger.classList.remove('open'); menu.classList.remove('open'); overlay.classList.remove('open'); document.body.style.overflow = ''; };
  
  hamburger && hamburger.addEventListener('click', open);
  close && close.addEventListener('click', closeMenu);
  overlay && overlay.addEventListener('click', closeMenu);
  document.addEventListener('keydown', e => e.key === 'Escape' && menu.classList.contains('open') && closeMenu());
}

// TABS
function initTabs() {
  // How it works
  document.querySelectorAll('.how-tab').forEach(tab => {
    tab.addEventListener('click', () => {
      document.querySelectorAll('.how-tab').forEach(t => t.classList.remove('active'));
      tab.classList.add('active');
      document.querySelectorAll('.steps').forEach(s => s.classList.remove('active'));
      document.getElementById(tab.dataset.tab + 'Steps').classList.add('active');
    });
  });
  
  // Demo
  document.querySelectorAll('.demo-toggle').forEach(tab => {
    tab.addEventListener('click', () => {
      document.querySelectorAll('.demo-toggle').forEach(t => t.classList.remove('active'));
      tab.classList.add('active');
      document.querySelectorAll('.demo-panel-inner').forEach(p => p.classList.remove('active'));
      document.getElementById('demo' + tab.textContent.replace(' View', '')).classList.add('active');
    });
  });
  
  // Notify role
  document.querySelectorAll('.role-btn').forEach(btn => {
    btn.addEventListener('click', () => {
      document.querySelectorAll('.role-btn').forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
    });
  });
}

// NOTIFY FORM
function initNotify() {
  const form = document.getElementById('notifyForm');
  const success = document.getElementById('notifySuccess');
  
  form.addEventListener('submit', e => {
    e.preventDefault();
    form.style.display = 'none';
    success.style.display = 'block';
    showToast('Thanks for joining! We will be in touch soon.');
    setTimeout(() => { form.reset(); form.style.display = 'flex'; success.style.display = 'none'; }, 5000);
  });
}

// TOAST
function initToasts() {
  window.showToast = (msg, dur = 3000) => {
    const toast = document.getElementById('toast');
    toast.textContent = msg;
    toast.classList.add('show');
    setTimeout(() => toast.classList.remove('show'), dur);
  };
}

// SMOOTH SCROLL
document.querySelectorAll('a[href^="#"]').forEach(a => {
  a.addEventListener('click', function(e) {
    const target = document.querySelector(this.getAttribute('href'));
    if (target && this.getAttribute('href') !== '#') {
      e.preventDefault();
      const navHeight = document.querySelector('nav').offsetHeight;
      window.scrollTo({ top: target.getBoundingClientRect().top + window.pageYOffset - navHeight, behavior: 'smooth' });
      const mobileMenu = document.getElementById('mobileMenu');
      if (mobileMenu.classList.contains('open')) {
        mobileMenu.classList.remove('open');
        document.getElementById('mobileOverlay').classList.remove('open');
        document.getElementById('hamburger').classList.remove('open');
        document.body.style.overflow = '';
      }
    }
  });
});
</script>
</body>
</html>
