<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Course Development &amp; Design Process — Shared Model</title>
<style>
  :root{
    --bg:#ffffff; --fg:#1f2430; --muted:#5b6472; --line:#e3e7ee;
    --accent:#2b5c8a; --accent-soft:#eaf1f8; --sidebar:#f6f8fb;
    --gate:#fff6e5; --gate-line:#e8c98a; --chip:#eef2f7;
    --tbl-head:#f0f4f9; --tbl-zebra:#fafbfd;
    --maxw:940px; --navw:286px;
    --radius:10px; --shadow:0 1px 3px rgba(20,30,50,.07),0 6px 24px rgba(20,30,50,.05);
    --mono:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;
    --sans:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Helvetica,Arial,sans-serif;
  }
  @media (prefers-color-scheme: dark){
    :root{
      --bg:#14171d; --fg:#e7ebf2; --muted:#9aa4b4; --line:#2a2f3a;
      --accent:#7db0e0; --accent-soft:#1c2a3a; --sidebar:#171b22;
      --gate:#2a2415; --gate-line:#6b5726; --chip:#222834;
      --tbl-head:#1d2430; --tbl-zebra:#171b22;
      --shadow:0 1px 3px rgba(0,0,0,.4),0 6px 24px rgba(0,0,0,.35);
    }
  }
  *{box-sizing:border-box}
  html{scroll-behavior:smooth}
  body{margin:0;background:var(--bg);color:var(--fg);font-family:var(--sans);
    font-size:16px;line-height:1.6;-webkit-font-smoothing:antialiased}
  a{color:var(--accent);text-decoration:none}
  a:hover{text-decoration:underline}

  .layout{display:flex;min-height:100vh}
  .nav{width:var(--navw);flex:0 0 var(--navw);background:var(--sidebar);
    border-right:1px solid var(--line);position:sticky;top:0;align-self:flex-start;
    height:100vh;overflow-y:auto;padding:22px 16px 60px}
  .main{flex:1 1 auto;min-width:0;padding:0 28px 100px;max-width:calc(var(--maxw) + 56px);margin:0 auto}

  .brand{font-weight:700;font-size:15px;letter-spacing:.2px;line-height:1.3;margin:4px 6px 4px}
  .brand small{display:block;font-weight:500;color:var(--muted);font-size:12px;margin-top:4px}
  .nav h4{font-size:11px;text-transform:uppercase;letter-spacing:.09em;color:var(--muted);
    margin:20px 8px 6px;font-weight:700}
  .nav ul{list-style:none;margin:0;padding:0}
  .nav li a{display:block;padding:5px 10px;border-radius:7px;color:var(--fg);font-size:13.5px;
    border-left:2px solid transparent}
  .nav li a:hover{background:var(--accent-soft);text-decoration:none}
  .nav li a.active{background:var(--accent-soft);border-left-color:var(--accent);
    color:var(--accent);font-weight:600}

  .topbar{position:sticky;top:0;z-index:5;background:color-mix(in srgb,var(--bg) 88%,transparent);
    backdrop-filter:blur(6px);border-bottom:1px solid var(--line);
    display:flex;align-items:center;gap:12px;padding:12px 2px;margin-bottom:8px;flex-wrap:wrap}
  .topbar h1{font-size:19px;margin:0;flex:1 1 auto;line-height:1.25}
  .asof{color:var(--muted);font-size:12.5px}
  .controls{display:flex;gap:8px}
  .btn{font:inherit;font-size:12.5px;cursor:pointer;background:var(--bg);color:var(--fg);
    border:1px solid var(--line);border-radius:7px;padding:5px 11px}
  .btn:hover{background:var(--accent-soft);border-color:var(--accent)}
  .menu-toggle{display:none}

  .lead{font-size:16.5px;color:var(--fg);margin:18px 2px 10px}
  .note-banner{background:var(--accent-soft);border:1px solid var(--line);border-radius:var(--radius);
    padding:12px 16px;margin:14px 2px;font-size:14px;color:var(--muted)}

  section{margin:14px 0}
  details{background:var(--bg);border:1px solid var(--line);border-radius:var(--radius);
    box-shadow:var(--shadow);overflow:hidden}
  details+details,section+section{margin-top:14px}
  summary{list-style:none;cursor:pointer;padding:16px 20px;display:flex;align-items:center;gap:12px;
    user-select:none}
  summary::-webkit-details-marker{display:none}
  summary:hover{background:var(--accent-soft)}
  summary h2{margin:0;font-size:18px;line-height:1.3;flex:1 1 auto}
  .chev{width:18px;height:18px;flex:0 0 18px;color:var(--muted);transition:transform .18s ease}
  details[open] .chev{transform:rotate(90deg)}
  .sec-body{padding:2px 22px 20px;border-top:1px solid var(--line)}
  .sec-body>*:first-child{margin-top:14px}

  h3{font-size:15.5px;margin:22px 0 6px}
  p{margin:10px 0}
  ul,ol{margin:10px 0;padding-left:22px}
  li{margin:5px 0}
  strong{font-weight:650}
  .tag{display:inline-block;background:var(--chip);border-radius:20px;padding:1px 10px;font-size:12px;
    color:var(--muted);margin-left:6px;vertical-align:middle}

  .table-wrap{overflow-x:auto;margin:14px 0;border:1px solid var(--line);border-radius:var(--radius)}
  table{border-collapse:collapse;width:100%;font-size:13.5px}
  th,td{text-align:left;padding:8px 11px;border-bottom:1px solid var(--line);vertical-align:top}
  thead th{background:var(--tbl-head);font-weight:650;position:sticky;top:0}
  tbody tr:nth-child(even){background:var(--tbl-zebra)}
  td.c,th.c{text-align:center}
  tr.gate td{background:var(--gate)}
  tr.gate td:first-child{box-shadow:inset 3px 0 0 var(--gate-line)}
  .raci td.c{font-weight:600;font-family:var(--mono);font-size:12.5px}
  .raci td.c[data-tip]{cursor:help;text-decoration:underline dotted;text-underline-offset:3px;
    text-decoration-color:var(--muted)}
  .raci td.first{font-family:var(--sans);font-weight:500;text-align:left;min-width:210px}
  .raci td.first[data-tip]{cursor:help;text-decoration:underline dotted;text-underline-offset:3px;text-decoration-color:var(--muted)}
  .raci th.c.active, .raci td.c.active{background:var(--accent-soft)}

  /* RACI stakeholder filter */
  .filterbar{display:flex;flex-wrap:wrap;align-items:center;gap:6px;margin:16px 0 2px}
  .flabel{font-size:12.5px;color:var(--muted);margin-right:2px;font-weight:600}
  .fbtn{font:inherit;font-size:12.5px;cursor:pointer;background:var(--bg);color:var(--fg);
    border:1px solid var(--line);border-radius:20px;padding:3px 12px}
  .fbtn:hover{background:var(--accent-soft);border-color:var(--accent)}
  .fbtn.active{background:var(--accent);color:#fff;border-color:var(--accent)}
  .fsummary{font-size:12.5px;color:var(--muted);margin-left:4px;flex-basis:100%;padding-top:2px}

  /* Hover tooltip */
  #tip{position:fixed;z-index:60;max-width:270px;background:#1f2430;color:#fff;padding:8px 11px;
    border-radius:8px;font-family:var(--sans);font-size:12.5px;line-height:1.42;font-weight:400;
    box-shadow:0 6px 22px rgba(0,0,0,.28);pointer-events:none;opacity:0;transition:opacity .12s}
  #tip.show{opacity:1}
  @media (prefers-color-scheme: dark){#tip{background:#2a3340;border:1px solid #3a4452}}

  .key{color:var(--muted);font-size:13px;margin:8px 0}
  .pill{display:inline-block;border:1px solid var(--gate-line);background:var(--gate);
    border-radius:6px;padding:0 7px;font-size:12px;font-weight:600;margin-right:4px}

  footer{color:var(--muted);font-size:12.5px;margin-top:40px;padding-top:18px;border-top:1px solid var(--line)}

  @media (max-width:860px){
    .nav{position:fixed;left:0;top:0;transform:translateX(-100%);transition:transform .2s ease;
      z-index:20;box-shadow:var(--shadow)}
    .nav.open{transform:translateX(0)}
    .main{padding:0 16px 80px}
    .menu-toggle{display:inline-flex}
    .scrim{display:none;position:fixed;inset:0;background:rgba(0,0,0,.35);z-index:15}
    .scrim.show{display:block}
  }
  @media print{
    .nav,.topbar,.controls,.menu-toggle,#tip{display:none!important}
    details{break-inside:avoid;box-shadow:none;border-color:#ccc}
    .main{max-width:none;padding:0}
    .sec-body{display:block!important}
  }

  /* ---- Feedback layer ---- */
  body:not(.review) .fb-control{display:none!important}
  .fb-control{margin-top:18px;border-top:1px dashed var(--line);padding-top:12px}
  .fb-toggle{font:inherit;font-size:13px;cursor:pointer;background:var(--accent-soft);color:var(--accent);
    border:1px solid var(--line);border-radius:7px;padding:6px 12px}
  .fb-toggle:hover{border-color:var(--accent)}
  .fb-control.has-fb .fb-toggle{background:#2e7d32;color:#fff;border-color:transparent}
  .fb-panel{display:none;margin-top:12px}
  .fb-control.open .fb-panel{display:block}
  details.has-fb summary h2::after{content:" ●";color:#2e7d32;font-size:11px;vertical-align:middle}
  .rating{display:flex;flex-wrap:wrap;gap:8px;margin:8px 0}
  .rating label{cursor:pointer;position:relative}
  .rating input{position:absolute;opacity:0;width:0;height:0}
  .rating span{display:inline-block;padding:6px 14px;border:1px solid var(--line);border-radius:20px;font-size:13px}
  .rating label:hover span{border-color:var(--accent)}
  .rating input:checked + span{background:var(--accent);color:#fff;border-color:var(--accent)}
  .rating label.warn input:checked + span{background:var(--gate);border-color:var(--gate-line);color:var(--fg)}
  .rating label.blk input:checked + span{background:#c0392b;border-color:#c0392b;color:#fff}
  .roleflags{display:flex;flex-wrap:wrap;gap:6px;margin:8px 0}
  .roleflags label{cursor:pointer;position:relative;font-size:12.5px}
  .roleflags input{position:absolute;opacity:0}
  .roleflags span{display:inline-block;padding:4px 11px;border:1px solid var(--line);border-radius:20px}
  .roleflags input:checked + span{background:var(--gate);border-color:var(--gate-line);font-weight:600}
  textarea.cmt{width:100%;min-height:68px;font:inherit;font-size:14px;padding:10px 12px;border:1px solid var(--line);
    border-radius:8px;background:var(--bg);color:var(--fg);resize:vertical;margin-top:4px}
  textarea.cmt:focus,.reviewer-bar input:focus{outline:2px solid var(--accent-soft);border-color:var(--accent)}
  .reviewer-bar{display:flex;flex-wrap:wrap;gap:12px;margin:14px 2px;align-items:flex-end}
  .reviewer-bar label{display:flex;flex-direction:column;font-size:12px;color:var(--muted);gap:3px;flex:1 1 170px}
  .reviewer-bar input{font:inherit;font-size:14px;padding:8px 10px;border:1px solid var(--line);border-radius:7px;background:var(--bg);color:var(--fg)}
  .fb-progress{font-size:12.5px;color:var(--muted);flex:1 1 180px}
  .btn.primary{background:var(--accent);color:#fff;border-color:var(--accent)}
  .modal{position:fixed;inset:0;background:rgba(10,15,25,.45);display:flex;align-items:center;justify-content:center;z-index:80;padding:20px}
  .modal[hidden]{display:none}
  .modal-card{background:var(--bg);border:1px solid var(--line);border-radius:12px;box-shadow:var(--shadow);
    width:min(720px,100%);max-height:85vh;display:flex;flex-direction:column;padding:16px}
  .modal-head{display:flex;align-items:center;justify-content:space-between;margin-bottom:10px}
  .exportbox{width:100%;flex:1 1 auto;min-height:280px;font-family:var(--mono);font-size:12px;line-height:1.5;
    padding:12px;border:1px solid var(--line);border-radius:8px;background:var(--sidebar);color:var(--fg);white-space:pre;overflow:auto}
  .modal-card .controls{margin-top:12px;display:flex;gap:8px;flex-wrap:wrap}

  /* ---- Orientation & review polish ---- */
  .howto{background:var(--accent-soft);border:1px solid var(--line);border-left:3px solid var(--accent);
    border-radius:var(--radius);padding:13px 16px;margin:14px 2px;font-size:14px;line-height:1.55}
  .howto strong{font-weight:650}
  .fb-jump{font-size:15px;line-height:1;background:transparent;border:1px solid var(--line);border-radius:7px;
    padding:2px 8px;cursor:pointer;color:var(--muted);flex:0 0 auto}
  .fb-jump:hover{border-color:var(--accent);background:var(--accent-soft)}
  body:not(.review) .fb-jump{display:none}
  details.has-fb .fb-jump{border-color:#2e7d32;color:#2e7d32}
  #reviewToggle.reviewing{background:var(--accent);color:#fff;border-color:var(--accent)}
  @keyframes fbpulse{0%,100%{box-shadow:0 0 0 0 rgba(43,92,138,0)}50%{box-shadow:0 0 0 4px rgba(43,92,138,.20)}}
  .btn.ready{animation:fbpulse 1.8s ease-in-out 2}
  body:not(.review):not(.has-feedback) #exportBtn{display:none}
  .topbar .controls{flex-basis:100%;margin-top:6px}
  .modal-card .reviewer-bar{margin:0 0 12px}

  .save-status{font-size:12px;color:#2e7d32;opacity:0;transition:opacity .25s;white-space:nowrap}
  .save-status.show{opacity:1}
  .savednote{font-size:12px;color:var(--muted);margin:10px 0 0}
  .finish-strip{background:var(--accent-soft);border:1px solid var(--line);border-radius:var(--radius);
    padding:14px 16px;margin:18px 2px 8px;font-size:14px;display:flex;align-items:center;gap:14px;flex-wrap:wrap}
  .finish-strip .btn{margin-left:auto}

  .save-resume{margin-top:16px;border-top:1px solid var(--line);padding-top:14px}
  .save-resume>strong{font-size:14px}
  .howto-list{margin:6px 0 10px;padding-left:20px}
  .howto-list li{margin:3px 0}
</style>
</head>
<body class="review">
<div class="scrim" id="scrim"></div>
<div id="tip" role="tooltip"></div>
<div class="layout">
  <aside class="nav" id="nav">
    <div class="brand">Course Development &amp; Design Process
      <small>Shared Model — Instructional Design team</small>
    </div>
    <h4>Overview</h4>
    <ul>
      <li><a href="#purpose" class="active">Purpose &amp; how to use</a></li>
      <li><a href="#framework">Framework &amp; principles</a></li>
      <li><a href="#roles">Roles &amp; responsibilities</a></li>
      <li><a href="#overview">Process at a glance</a></li>
      <li><a href="#triage">Choosing the path</a></li>
    </ul>
    <h4>The nine phases</h4>
    <ul>
      <li><a href="#phase1">1 · Request &amp; Initiation</a></li>
      <li><a href="#phase2">2 · Analysis &amp; Alignment</a></li>
      <li><a href="#phase3">3 · Design &amp; Architecture</a></li>
      <li><a href="#phase4">4 · Prototype — Gate 1</a></li>
      <li><a href="#phase5">5 · Full Development — Gate 2</a></li>
      <li><a href="#phase6">6 · Review &amp; QA — Gates 3–4</a></li>
      <li><a href="#phase7">7 · Approval &amp; Launch — Gate 5</a></li>
      <li><a href="#phase89">8–9 · Closeout &amp; Improvement</a></li>
    </ul>
    <h4>Reference</h4>
    <ul>
      <li><a href="#raci">RACI matrix</a></li>
      <li><a href="#tracking">Tracking &amp; checklist</a></li>
    </ul>
    <h4>Reference</h4>
    <ul>
      <li><a href="#appC">Key decisions</a></li>
    </ul>
  </aside>

  <main class="main">
    <div class="topbar">
      <button class="btn menu-toggle" id="menuToggle" aria-label="Toggle navigation">☰ Menu</button>
      <h1>Course Development &amp; Design Process — Shared Model</h1>
      <span class="asof">As of 2026-11-28</span>
      <span id="saveStatus" class="save-status">Saved ✓</span>
      <div class="controls">
        <button class="btn reviewing" id="reviewToggle" title="Toggle the per-section feedback boxes">✍ Reviewing</button>
        <button class="btn primary" id="exportBtn">Export feedback</button>
        <button class="btn" id="expandAll">Expand all</button>
        <button class="btn" id="collapseAll">Collapse all</button>
      </div>
    </div>

    <p class="lead">A single, scripted process for developing and revising asynchronous online courses,
      synthesized from three instructional designers' independent drafts (Draft A, B, and C). It tells each role
      what to do, when, and what to hand off.</p>
    <div class="howto"><strong>What this is &amp; how to use it.</strong> This is the proposed Course Development &amp; Design Process — the instructional-design team’s shared model. Read it top to bottom or jump via the menu on the left; hover any RACI letter or activity name for a definition. To give feedback, flip the top-right toggle to <strong>✍ Reviewing</strong> (or click the <strong>💬</strong> on any section) — a rating and comment box opens at that section. When you’re done, press <strong>Export feedback</strong> to copy or download your response. Entries save in this browser as you go; to continue on another device, use <strong>Save &amp; resume</strong> in the Export dialog.</div>

    <section id="purpose"><details open><summary><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 6l6 6-6 6"/></svg><h2>Purpose &amp; how to use this guide</h2></summary>
      <div class="sec-body">
        <p>This guide is the authoritative script for taking an online course from request through launch, and for
          routing revisions. Follow the phase currently in play and clear its exit gate before moving to the next.</p>
        <p><strong>Who it serves.</strong> The core roles are Program Director / Program Manager (PD/PM), Senior
          Instructional Designer (Sr ID), Instructional Designer (ID), Content Developer / SME, QA Review Team (QA),
          and LMS Administrator (LMS Admin). Supporting roles are the Librarian and curriculum governance (the
          Curriculum Council and the Assessment Team). This document is the ID team's shared model: the IDs own and
          maintain it, and the other roles participate in the process it describes.</p>
        <p><strong>How to read each phase.</strong> Every phase states its Trigger, Lead and contributors, Actions,
          Outputs and handoff, and Done-when (the approval or gate that authorizes the next phase).</p>
        <p><strong>Status.</strong> The ten open decisions were resolved on 2026-11-27 (Appendix C), and the RACI was
          worked through activity by activity on 2026-11-28. This version is the ID team's working shared model.</p>
      </div>
    </details></section>

    <section id="framework"><details><summary><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 6l6 6-6 6"/></svg><h2>Guiding framework &amp; operating principles</h2><button class="fb-jump" type="button" title="Give feedback on this section">💬</button></summary>
      <div class="sec-body">
        <p>The process is grounded in established instructional-design practice: <strong>backward design</strong>
          (outcomes first, then assessments, then learning materials), <strong>constructive alignment</strong> across
          program, course, module, activity, and assessment, and an <strong>iterative, prototype-driven build</strong>
          (ADDIE organized through a SAM-style cycle of design, prototype, review, and refine). Accessibility and UDL
          are built in from the start.</p>
        <ol>
          <li><strong>Outcomes drive design.</strong> Program and course outcomes are set and aligned before content is written.</li>
          <li><strong>Design before development.</strong> Course architecture and unit design are approved before full-scale production.</li>
          <li><strong>Prototype before scaling.</strong> One representative module is built and validated before the rest.</li>
          <li><strong>Review throughout, not only at the end.</strong> Instructional-design feedback is incremental.</li>
          <li><strong>Clear ownership.</strong> SMEs own disciplinary accuracy; IDs own instructional design and the build; QA owns independent verification; the PD/PM own academic/content approval.</li>
          <li><strong>ID review and QA review are separate.</strong> Instructional effectiveness and standards readiness are different quality dimensions.</li>
          <li><strong>Documented approvals.</strong> No phase advances without its deliverables and a recorded approval or gate sign-off.</li>
          <li><strong>One authoritative version.</strong> Only approved content is migrated into the Master template.</li>
          <li><strong>Accessibility is continuous.</strong> Verified at build, QA, and migration against current WCAG and the Course Design Standards.</li>
          <li><strong>Improve on evidence.</strong> Revisions are driven by student performance, feedback, QA findings, and changes in the field.</li>
          <li><strong>Relevance and andragogy.</strong> Learning is authentic and career-connected, grounded in adult-learning principles.</li>
        </ol>
      </div>
    <div class="fb-control" data-fb="framework"><button class="fb-toggle" type="button">＋ Feedback on this section</button><div class="fb-panel"><div class="rating"><label class=""><input type="radio" name="rate-framework" value="Works as-is"><span>Works as-is</span></label><label class=""><input type="radio" name="rate-framework" value="Minor tweak"><span>Minor tweak</span></label><label class="warn"><input type="radio" name="rate-framework" value="Needs discussion"><span>Needs discussion</span></label><label class="blk"><input type="radio" name="rate-framework" value="Blocker"><span>Blocker</span></label></div><textarea class="cmt" id="cmt-framework" placeholder="Comments or suggestions…"></textarea></div></div></details></section>

    <section id="roles"><details><summary><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 6l6 6-6 6"/></svg><h2>Roles &amp; responsibilities</h2><button class="fb-jump" type="button" title="Give feedback on this section">💬</button></summary>
      <div class="sec-body">
        <p>The drafts used different names for the same roles. This table sets the shared names and each role's core responsibility.</p>
        <div class="table-wrap"><table>
          <thead><tr><th>Role</th><th>Core responsibility</th></tr></thead>
          <tbody>
            <tr><td><strong>Program Director / Program Manager (PD/PM)</strong></td><td>Academic/content owner. Submits the request, approves content throughout, owns deliverable accountability. Either role per project — the PD holds it and may delegate to the PM.</td></tr>
            <tr><td><strong>Senior Instructional Designer (Sr ID)</strong></td><td>Holds LD&amp;E governance: prioritizes projects, assigns IDs, owns the formal design review and QA team, gives final release authorization, processes SME payment, records project closeout.</td></tr>
            <tr><td><strong>Instructional Designer (ID)</strong></td><td>Designs and builds the course in the DEV shell; partners with the PD/PM on architecture and unit design; develops the prototype and modules; may manage the project.</td></tr>
            <tr><td><strong>Content Developer / SME</strong></td><td>Develops and delivers course content, materials, and assessments; accountable for their own deliverables and disciplinary accuracy.</td></tr>
            <tr><td><strong>QA Review Team (QA)</strong></td><td>Independent review against the nine Course Design Standards; authorizes release readiness. Led by the Senior ID.</td></tr>
            <tr><td><strong>LMS Administrator</strong></td><td>Migrates approved content into the Master template on the Senior ID's instruction; archives and verifies; supports integrations.</td></tr>
            <tr><td>Librarian <span class="tag">supporting</span></td><td>Compiles and reconciles the master reading list; resources, copyright and licensing. (Assigned by the Director of Library Services.)</td></tr>
            <tr><td>Curriculum governance <span class="tag">supporting</span></td><td>Curriculum Council approves the syllabus when required; the Assessment Team supports outcome measurability and supplies outcome data.</td></tr>
          </tbody>
        </table></div>
        <p class="key">Conventions used in the RACI: <strong>PD/PM</strong> is whichever of the two owns the project.
          On management/coordination activities the <strong>project manager</strong> (PD/PM or ID, set per project) is
          Accountable and the other is Responsible. <strong>Gov</strong> = Curriculum Council or Assessment Team,
          noted per row.</p>
      </div>
    <div class="fb-control" data-fb="roles"><button class="fb-toggle" type="button">＋ Feedback on this section</button><div class="fb-panel"><div class="rating"><label class=""><input type="radio" name="rate-roles" value="Works as-is"><span>Works as-is</span></label><label class=""><input type="radio" name="rate-roles" value="Minor tweak"><span>Minor tweak</span></label><label class="warn"><input type="radio" name="rate-roles" value="Needs discussion"><span>Needs discussion</span></label><label class="blk"><input type="radio" name="rate-roles" value="Blocker"><span>Blocker</span></label></div><textarea class="cmt" id="cmt-roles" placeholder="Comments or suggestions…"></textarea></div></div></details></section>

    <section id="overview"><details><summary><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 6l6 6-6 6"/></svg><h2>The process at a glance</h2><button class="fb-jump" type="button" title="Give feedback on this section">💬</button></summary>
      <div class="sec-body">
        <p>Nine phases with five formal gates. A gate is a hard stop: the course does not advance until the named approvals are recorded.</p>
        <div class="table-wrap"><table>
          <thead><tr><th>#</th><th>Phase</th><th>Lead (contributors)</th><th>Exit gate</th><th>Weeks 12 / 16</th></tr></thead>
          <tbody>
            <tr><td>1</td><td>Request and Initiation</td><td>PD/PM → ID (Sr ID, Librarian)</td><td>Project set up; kickoff held</td><td>1 / 1</td></tr>
            <tr><td>2</td><td>Analysis and Curriculum Alignment</td><td>PD/PM + ID (SME, Assessment, governance)</td><td>Outcomes and syllabus confirmed</td><td>1–2 / 1–3</td></tr>
            <tr><td>3</td><td>Instructional Design and Architecture</td><td>PD/PM + ID partnership</td><td>Course map and unit design approved</td><td>2–3 / 3–5</td></tr>
            <tr class="gate"><td>4</td><td>Prototype and Validation</td><td>ID + SME (PD/PM, QA)</td><td><strong>Gate 1 — Prototype approved</strong></td><td>3–4 / 5–6</td></tr>
            <tr class="gate"><td>5</td><td>Full Course Development</td><td>SME (content) + ID (build)</td><td><strong>Gate 2 — DEV shell complete</strong></td><td>5–8 / 7–12</td></tr>
            <tr class="gate"><td>6</td><td>Formal Review and Quality Assurance</td><td>Sr ID (design), QA (standards)</td><td><strong>Gates 3–4 — Design then QA</strong></td><td>9–10 / 13–14</td></tr>
            <tr class="gate"><td>7</td><td>Approval, Migration, and Launch</td><td>Sr ID, LMS Admin</td><td><strong>Gate 5 — Master released</strong></td><td>11 / 15</td></tr>
            <tr><td>8</td><td>Closeout</td><td>Sr ID (ID, PD/PM)</td><td>Access removed; project closed</td><td>11–12 / 15–16</td></tr>
            <tr><td>9</td><td>Continuous Improvement</td><td>PD/PM + Sr ID</td><td>Improvements logged and scheduled</td><td>Ongoing</td></tr>
          </tbody>
        </table></div>
        <p>Phases 1–3 are the <strong>blueprint</strong>; Phase 4 is the <strong>pilot</strong>; Phase 5 is the
          <strong>sprint</strong>; phases 6–7 verify and release; phases 8–9 close out and feed the next revision. The
          binding dates are the term-anchored deadlines under “Choosing the path” (90 days to QA for new builds, 60
          for revisions, and 30 days to be fully through QA).</p>
      </div>
    <div class="fb-control" data-fb="overview"><button class="fb-toggle" type="button">＋ Feedback on this section</button><div class="fb-panel"><div class="rating"><label class=""><input type="radio" name="rate-overview" value="Works as-is"><span>Works as-is</span></label><label class=""><input type="radio" name="rate-overview" value="Minor tweak"><span>Minor tweak</span></label><label class="warn"><input type="radio" name="rate-overview" value="Needs discussion"><span>Needs discussion</span></label><label class="blk"><input type="radio" name="rate-overview" value="Blocker"><span>Blocker</span></label></div><textarea class="cmt" id="cmt-overview" placeholder="Comments or suggestions…"></textarea></div></div></details></section>

    <section id="triage"><details><summary><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 6l6 6-6 6"/></svg><h2>Choosing the path: new build vs. revision</h2><button class="fb-jump" type="button" title="Give feedback on this section">💬</button></summary>
      <div class="sec-body">
        <p>Every request is classified at intake so that small changes do not carry the full process. The PD/PM and ID set the <strong>development level</strong> during Phase 1.</p>
        <div class="table-wrap"><table>
          <thead><tr><th>Path</th><th>What it covers</th><th>Enters at</th><th>Gates applied</th></tr></thead>
          <tbody>
            <tr><td>New course build</td><td>A course that does not yet exist</td><td>Phase 1</td><td>All four</td></tr>
            <tr><td>Major revision</td><td>New or changed outcomes, redesign, accreditation or program-curriculum change, textbook change</td><td>Phase 2</td><td>All four</td></tr>
            <tr><td>Moderate revision</td><td>Updates to some modules, assessments, or resources with no change to course outcomes</td><td>Phase 3</td><td>Gate 2 and Gates 3–4</td></tr>
            <tr><td>Minor revision</td><td>Broken links, dates, typos, small corrections with no design impact</td><td>Targeted update</td><td>Targeted ID check and light QA</td></tr>
          </tbody>
        </table></div>
        <p><strong>Major-revision triggers:</strong> textbook changes, industry shifts, technology changes, accreditation requirements, student-performance concerns, or program-curriculum changes.</p>
        <h3>Submission and prioritization</h3>
        <p>New builds and major revisions are prioritized with LD&amp;E (the Senior ID); minor revisions skip the iterative prioritization, and moderate revisions are streamlined. Every path is anchored to the term calendar.</p>
        <div class="table-wrap"><table>
          <thead><tr><th>Work type</th><th>Submit to QA before term start</th><th>LD&amp;E prioritization</th></tr></thead>
          <tbody>
            <tr><td>New course build</td><td>90 days</td><td>Full</td></tr>
            <tr><td>Major revision</td><td>60 days</td><td>Full</td></tr>
            <tr><td>Moderate revision</td><td>60 days</td><td>Streamlined</td></tr>
            <tr><td>Minor revision</td><td>60 days</td><td>None</td></tr>
          </tbody>
        </table></div>
        <p>Regardless of type, every DEV shell must be complete and through QA review no later than <strong>30 days</strong> before term start.</p>
      </div>
    <div class="fb-control" data-fb="triage"><button class="fb-toggle" type="button">＋ Feedback on this section</button><div class="fb-panel"><div class="rating"><label class=""><input type="radio" name="rate-triage" value="Works as-is"><span>Works as-is</span></label><label class=""><input type="radio" name="rate-triage" value="Minor tweak"><span>Minor tweak</span></label><label class="warn"><input type="radio" name="rate-triage" value="Needs discussion"><span>Needs discussion</span></label><label class="blk"><input type="radio" name="rate-triage" value="Blocker"><span>Blocker</span></label></div><textarea class="cmt" id="cmt-triage" placeholder="Comments or suggestions…"></textarea></div></div></details></section>

    <section id="phase1"><details><summary><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 6l6 6-6 6"/></svg><h2>Phase 1 — Request &amp; Initiation</h2><button class="fb-jump" type="button" title="Give feedback on this section">💬</button></summary>
      <div class="sec-body">
        <p><strong>Trigger.</strong> The PD/PM identifies a need for a new course or a revision and submits a request.</p>
        <p><strong>Lead:</strong> ID (assigned by the Senior ID). <strong>Contributors:</strong> PD/PM, Senior ID, Librarian, Director of Library Services.</p>
        <p><strong>Actions.</strong></p>
        <ol>
          <li>The PD/PM submits a course development or revision request through the intake system (AskATS, program-wide); the Senior ID is consulted.</li>
          <li>The Senior ID (LD&amp;E) and the PD/PM agree the project's priority.</li>
          <li>The Senior ID assigns an ID; the PD/PM identifies the SME; the Director of Library Services identifies the Librarian.</li>
          <li>Classify the request and set the development level per the triage table.</li>
          <li>The project manager (PD/PM or ID) holds the kickoff and builds the schedule and communication plan.</li>
          <li>The ID creates the DEV shell, grants access, and imports the template and existing content.</li>
        </ol>
        <p><strong>Done when.</strong> Scope, roles, schedule, and development level are agreed and the DEV shell is set up.</p>
      </div>
    <div class="fb-control" data-fb="phase1"><button class="fb-toggle" type="button">＋ Feedback on this section</button><div class="fb-panel"><div class="rating"><label class=""><input type="radio" name="rate-phase1" value="Works as-is"><span>Works as-is</span></label><label class=""><input type="radio" name="rate-phase1" value="Minor tweak"><span>Minor tweak</span></label><label class="warn"><input type="radio" name="rate-phase1" value="Needs discussion"><span>Needs discussion</span></label><label class="blk"><input type="radio" name="rate-phase1" value="Blocker"><span>Blocker</span></label></div><textarea class="cmt" id="cmt-phase1" placeholder="Comments or suggestions…"></textarea></div></div></details></section>

    <section id="phase2"><details><summary><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 6l6 6-6 6"/></svg><h2>Phase 2 — Analysis &amp; Curriculum Alignment</h2><button class="fb-jump" type="button" title="Give feedback on this section">💬</button></summary>
      <div class="sec-body">
        <p><strong>Trigger.</strong> Project initiation is authorized and the DEV shell is ready. <strong>Lead:</strong> PD/PM (with ID, SME).</p>
        <p><strong>Actions.</strong></p>
        <ol>
          <li><strong>Content and resource review.</strong> The PD/PM (or the SME on their behalf) reviews existing content, outcomes, and assessments and does the gap analysis; the ID consults; the Librarian identifies resources.</li>
          <li><strong>Curriculum alignment.</strong> The PD/PM reviews PLOs/CLOs, confirms competencies, validates measurability, and maps outcomes to Bloom's; the Assessment Team supports measurability.</li>
          <li><strong>Syllabus.</strong> Update or create the syllabus and submit it for Curriculum Council approval when required.</li>
        </ol>
        <p><strong>Done when.</strong> Development requirements are confirmed, CLOs are measurable, and the syllabus is approved or routed to governance.</p>
      </div>
    <div class="fb-control" data-fb="phase2"><button class="fb-toggle" type="button">＋ Feedback on this section</button><div class="fb-panel"><div class="rating"><label class=""><input type="radio" name="rate-phase2" value="Works as-is"><span>Works as-is</span></label><label class=""><input type="radio" name="rate-phase2" value="Minor tweak"><span>Minor tweak</span></label><label class="warn"><input type="radio" name="rate-phase2" value="Needs discussion"><span>Needs discussion</span></label><label class="blk"><input type="radio" name="rate-phase2" value="Blocker"><span>Blocker</span></label></div><textarea class="cmt" id="cmt-phase2" placeholder="Comments or suggestions…"></textarea></div></div></details></section>

    <section id="phase3"><details><summary><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 6l6 6-6 6"/></svg><h2>Phase 3 — Instructional Design &amp; Architecture</h2><button class="fb-jump" type="button" title="Give feedback on this section">💬</button></summary>
      <div class="sec-body">
        <p><strong>Trigger.</strong> Outcomes and syllabus are confirmed. <strong>Lead:</strong> PD/PM + ID partnership.</p>
        <p><strong>Actions.</strong></p>
        <ol>
          <li><strong>Course architecture.</strong> As a PD/PM–ID partnership: confirm CLOs, set the module sequence, write measurable MLOs, build the CLO-to-MLO alignment matrix, set the assessment strategy, review workload and pacing.</li>
          <li><strong>Unit design and assessment mapping.</strong> Also a partnership: per-unit materials and activities, assessment methods and criteria, interaction and engagement.</li>
          <li><strong>Requirements.</strong> Technology and accessibility requirements; UDL and cognitive-load considerations; AI-literacy opportunities.</li>
        </ol>
        <p><strong>Done when.</strong> The course map and unit design plans are approved before any production begins.</p>
      </div>
    <div class="fb-control" data-fb="phase3"><button class="fb-toggle" type="button">＋ Feedback on this section</button><div class="fb-panel"><div class="rating"><label class=""><input type="radio" name="rate-phase3" value="Works as-is"><span>Works as-is</span></label><label class=""><input type="radio" name="rate-phase3" value="Minor tweak"><span>Minor tweak</span></label><label class="warn"><input type="radio" name="rate-phase3" value="Needs discussion"><span>Needs discussion</span></label><label class="blk"><input type="radio" name="rate-phase3" value="Blocker"><span>Blocker</span></label></div><textarea class="cmt" id="cmt-phase3" placeholder="Comments or suggestions…"></textarea></div></div></details></section>

    <section id="phase4"><details><summary><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 6l6 6-6 6"/></svg><h2>Phase 4 — Prototype &amp; Validation <span class="pill">Gate 1</span></h2><button class="fb-jump" type="button" title="Give feedback on this section">💬</button></summary>
      <div class="sec-body">
        <p><strong>Trigger.</strong> The course map and unit design are approved. <strong>Lead:</strong> ID + SME.</p>
        <p><strong>Actions.</strong></p>
        <ol>
          <li>The SME delivers the representative module (Module 1) content; stakeholders review and approve it.</li>
          <li>The ID builds the prototype module in the DEV shell using the approved design, with accessibility/UDL applied.</li>
          <li>Stakeholders review the prototype for accuracy, alignment, instructional approach, usability, assessment, and accessibility; the ID incorporates revisions.</li>
        </ol>
        <p><strong>Gate 1 — Prototype approved.</strong> The PD/PM approve the content and the ID approves the design; templates lock. New builds hold the full prototype discipline; a revision reusing an approved pattern uses a lighter prototype step.</p>
      </div>
    <div class="fb-control" data-fb="phase4"><button class="fb-toggle" type="button">＋ Feedback on this section</button><div class="fb-panel"><div class="rating"><label class=""><input type="radio" name="rate-phase4" value="Works as-is"><span>Works as-is</span></label><label class=""><input type="radio" name="rate-phase4" value="Minor tweak"><span>Minor tweak</span></label><label class="warn"><input type="radio" name="rate-phase4" value="Needs discussion"><span>Needs discussion</span></label><label class="blk"><input type="radio" name="rate-phase4" value="Blocker"><span>Blocker</span></label></div><textarea class="cmt" id="cmt-phase4" placeholder="Comments or suggestions…"></textarea></div></div></details></section>

    <section id="phase5"><details><summary><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 6l6 6-6 6"/></svg><h2>Phase 5 — Full Course Development <span class="pill">Gate 2</span></h2><button class="fb-jump" type="button" title="Give feedback on this section">💬</button></summary>
      <div class="sec-body">
        <p><strong>Trigger.</strong> Gate 1 is cleared. <strong>Lead:</strong> SME (content) + ID (build).</p>
        <p><strong>Actions.</strong></p>
        <ol>
          <li>The SME develops and delivers module content (accountable for their deliverables); the PD/PM are accountable for the SME's deliverables.</li>
          <li>The ID builds each module in the DEV shell with activities, media, assessments, rubrics, and accessibility.</li>
          <li>At the mid-build review the PD/PM approve the batch content; the ID partners on the design review.</li>
          <li>The Librarian finalizes the master reading list; the PD/PM check it for correctness.</li>
          <li>Reference SME payment per the compensation procedure once content is developed and approved (settlement point depends on the agreement).</li>
          <li><strong>Full integration review.</strong> The ID reviews the whole course end to end against the nine QA standards as a self-review; the PD/PM confirm readiness.</li>
        </ol>
        <p><strong>Build cadence.</strong> The prototype is always the first module and its own gate; design reviews after it scale with length.</p>
        <div class="table-wrap"><table>
          <thead><tr><th>Course length</th><th>Design review after module</th><th>Batches</th></tr></thead>
          <tbody>
            <tr><td>10 (typical)</td><td>1, 5, 10</td><td>1 / 2–5 / 6–10</td></tr>
            <tr><td>8</td><td>1, 4, 8</td><td>1 / 2–4 / 5–8</td></tr>
            <tr><td>5</td><td>1, 5</td><td>1 / 2–5</td></tr>
          </tbody>
        </table></div>
        <p><strong>Gate 2 — DEV shell complete.</strong> The PD/PM and ID confirm the course is complete, coherent, and ready for formal review. QA is not yet engaged, though its standards guide the integration review.</p>
      </div>
    <div class="fb-control" data-fb="phase5"><button class="fb-toggle" type="button">＋ Feedback on this section</button><div class="fb-panel"><div class="rating"><label class=""><input type="radio" name="rate-phase5" value="Works as-is"><span>Works as-is</span></label><label class=""><input type="radio" name="rate-phase5" value="Minor tweak"><span>Minor tweak</span></label><label class="warn"><input type="radio" name="rate-phase5" value="Needs discussion"><span>Needs discussion</span></label><label class="blk"><input type="radio" name="rate-phase5" value="Blocker"><span>Blocker</span></label></div><textarea class="cmt" id="cmt-phase5" placeholder="Comments or suggestions…"></textarea></div></div></details></section>

    <section id="phase6"><details><summary><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 6l6 6-6 6"/></svg><h2>Phase 6 — Formal Review &amp; Quality Assurance <span class="pill">Gates 3–4</span></h2><button class="fb-jump" type="button" title="Give feedback on this section">💬</button></summary>
      <div class="sec-body">
        <p><strong>Trigger.</strong> Gate 2 is cleared. This phase runs two separate reviews, in order.</p>
        <p><strong>Actions.</strong></p>
        <ol>
          <li><strong>Formal instructional-design review.</strong> The Senior ID owns the design review and either conducts it or assigns a peer ID (never the course ID who built it), evaluating against the institutional ID rubric informed by Quality Matters.</li>
          <li><strong>Formal QA review.</strong> The QA team reviews independently against the nine Course Design Standards and verifies technical, accessibility, and institutional readiness.</li>
          <li><strong>Deficiency resolution.</strong> The PD/PM resolve deficiencies, partnering with the SME and/or ID as needed; QA re-reviews.</li>
        </ol>
        <p><strong>The nine Course Design Standards:</strong> Workload; Overview and Navigation; Learning Outcomes; Assessment; Course Resources; Student Engagement; Technology; Student Support; Accessibility and Usability.</p>
        <p><strong>QA review cycle:</strong> a two-week initial QA review, one week for the PD/PM to resolve deficiencies, then a one-week QA re-review. Accessibility is verified against current WCAG (Level AA) and the Course Design Standards.</p>
        <p><strong>Gate 3 — ID design review approved.</strong> The Senior ID signs off the instructional design. <strong>Gate 4 — QA review approved.</strong> The QA team authorizes release readiness against the nine standards. Both are required before migration.</p>
      </div>
    <div class="fb-control" data-fb="phase6"><button class="fb-toggle" type="button">＋ Feedback on this section</button><div class="fb-panel"><div class="rating"><label class=""><input type="radio" name="rate-phase6" value="Works as-is"><span>Works as-is</span></label><label class=""><input type="radio" name="rate-phase6" value="Minor tweak"><span>Minor tweak</span></label><label class="warn"><input type="radio" name="rate-phase6" value="Needs discussion"><span>Needs discussion</span></label><label class="blk"><input type="radio" name="rate-phase6" value="Blocker"><span>Blocker</span></label></div><textarea class="cmt" id="cmt-phase6" placeholder="Comments or suggestions…"></textarea></div></div></details></section>

    <section id="phase7"><details><summary><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 6l6 6-6 6"/></svg><h2>Phase 7 — Approval, Migration &amp; Launch <span class="pill">Gate 5</span></h2><button class="fb-jump" type="button" title="Give feedback on this section">💬</button></summary>
      <div class="sec-body">
        <p><strong>Trigger.</strong> Gates 3 and 4 are cleared. <strong>Lead:</strong> Senior ID (final approval), LMS Admin (migration).</p>
        <p><strong>Actions.</strong></p>
        <ol>
          <li><strong>Final approval.</strong> The Senior ID, as head of the QA team, gives final release authorization on confirmation that all standards are met. The PD/PM's content approvals happened earlier in the process, so they do not re-authorize here.</li>
          <li><strong>Migrate.</strong> On the Senior ID's instruction, the LMS Admin migrates the approved course from the DEV shell into the Master template and archives the DEV shell and prior Master.</li>
          <li><strong>Verify.</strong> The LMS Admin runs post-migration verification (content, structure, settings, assessments, integrations) and records the version and release date.</li>
        </ol>
        <p><strong>Gate 5 — Master released.</strong> The Senior ID authorizes release; the Master template becomes the single authoritative version, ready to be scheduled for delivery.</p>
      </div>
    <div class="fb-control" data-fb="phase7"><button class="fb-toggle" type="button">＋ Feedback on this section</button><div class="fb-panel"><div class="rating"><label class=""><input type="radio" name="rate-phase7" value="Works as-is"><span>Works as-is</span></label><label class=""><input type="radio" name="rate-phase7" value="Minor tweak"><span>Minor tweak</span></label><label class="warn"><input type="radio" name="rate-phase7" value="Needs discussion"><span>Needs discussion</span></label><label class="blk"><input type="radio" name="rate-phase7" value="Blocker"><span>Blocker</span></label></div><textarea class="cmt" id="cmt-phase7" placeholder="Comments or suggestions…"></textarea></div></div></details></section>

    <section id="phase89"><details><summary><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 6l6 6-6 6"/></svg><h2>Phase 8 — Closeout &amp; Phase 9 — Continuous Improvement</h2><button class="fb-jump" type="button" title="Give feedback on this section">💬</button></summary>
      <div class="sec-body">
        <h3>Phase 8 — Closeout</h3>
        <p><strong>Trigger.</strong> The Master template is released.</p>
        <ol>
          <li>The ID removes stakeholder/SME access from the DEV shell at the end of the project.</li>
          <li>The PD/PM initiate the final SME payment request; the Senior ID approves and processes it.</li>
          <li>The Senior ID records the project as complete in SharePoint and closes out all files.</li>
        </ol>
        <h3>Phase 9 — Continuous Improvement</h3>
        <p><strong>Trigger.</strong> The course is live, or a scheduled review or revision trigger occurs. <strong>Lead:</strong> PD/PM + Senior ID partnership.</p>
        <ol>
          <li>Review student achievement, student and instructor feedback, outcome data, and QA findings; the Assessment Team supplies outcome-achievement data.</li>
          <li>Identify issues and build a course-improvement action plan.</li>
          <li>Route approved changes back through triage and the appropriate phases and gates.</li>
        </ol>
        <p><strong>Review cycle.</strong></p>
        <div class="table-wrap"><table>
          <thead><tr><th>Review type</th><th>Frequency</th></tr></thead>
          <tbody>
            <tr><td>Course health check</td><td>Annually</td></tr>
            <tr><td>Comprehensive review</td><td>Every 1–2 years</td></tr>
            <tr><td>Program alignment review</td><td>Every 3–5 years</td></tr>
          </tbody>
        </table></div>
      </div>
    <div class="fb-control" data-fb="phase89"><button class="fb-toggle" type="button">＋ Feedback on this section</button><div class="fb-panel"><div class="rating"><label class=""><input type="radio" name="rate-phase89" value="Works as-is"><span>Works as-is</span></label><label class=""><input type="radio" name="rate-phase89" value="Minor tweak"><span>Minor tweak</span></label><label class="warn"><input type="radio" name="rate-phase89" value="Needs discussion"><span>Needs discussion</span></label><label class="blk"><input type="radio" name="rate-phase89" value="Blocker"><span>Blocker</span></label></div><textarea class="cmt" id="cmt-phase89" placeholder="Comments or suggestions…"></textarea></div></div></details></section>

    <section id="raci"><details><summary><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 6l6 6-6 6"/></svg><h2>Responsibility (RACI) matrix</h2><button class="fb-jump" type="button" title="Give feedback on this section">💬</button></summary>
      <div class="sec-body">
        <p><strong>R</strong> responsible · <strong>A</strong> accountable · <strong>C</strong> consulted ·
          <strong>I</strong> informed · <strong>–</strong> not involved. <em>Hover any underlined letter for what it
          means on that activity.</em></p>
        <p class="key"><strong>PD/PM</strong> = whichever of the PD or PM owns the project. <strong>*</strong> on a
          management row = the project manager (PD/PM or ID) is <strong>A</strong>, the other is <strong>R</strong>.
          <strong>Gov</strong> = Curriculum Council or Assessment Team, noted in the tooltip.</p>
        <div class="filterbar">
          <span class="flabel">Trace one stakeholder:</span>
          <button class="fbtn active" data-role="all">All</button>
          <button class="fbtn" data-role="PD/PM">PD/PM</button>
          <button class="fbtn" data-role="Sr ID">Sr ID</button>
          <button class="fbtn" data-role="ID">ID</button>
          <button class="fbtn" data-role="SME">SME</button>
          <button class="fbtn" data-role="QA">QA</button>
          <button class="fbtn" data-role="LMS">LMS</button>
          <button class="fbtn" data-role="Lib">Lib</button>
          <button class="fbtn" data-role="Gov">Gov</button>
          <span class="fsummary" id="raciSummary"></span>
        </div>
        <div class="table-wrap"><table class="raci" id="raciTable">
          <thead><tr>
            <th class="first">Activity</th><th class="c">PD/PM</th><th class="c">Sr ID</th><th class="c">ID</th>
            <th class="c">SME</th><th class="c">QA</th><th class="c">LMS</th><th class="c">Lib</th><th class="c">Gov</th>
          </tr></thead>
          <tbody>
            <tr><td class="first" data-tip="PD/PM submits a course development or revision request through the intake system (AskATS).">1. Submit request / intake</td>
              <td class="c" data-tip="Owns and submits the request.">A/R</td>
              <td class="c" data-tip="Consulted at intake; prioritizes it next.">C</td>
              <td class="c" data-tip="Informed a request is coming; assigned next.">I</td>
              <td class="c">–</td><td class="c">–</td><td class="c">–</td><td class="c">–</td><td class="c">–</td></tr>
            <tr><td class="first" data-tip="The Senior ID and the PD/PM agree the project priority before work starts.">2. Prioritize project</td>
              <td class="c" data-tip="Joint, iterative agreement with the Senior ID on priority.">A/R</td>
              <td class="c" data-tip="LD&amp;E governance; joint agreement with the PD/PM on priority.">A/R</td>
              <td class="c" data-tip="Informed of the priority outcome.">I</td>
              <td class="c">–</td><td class="c">–</td><td class="c">–</td><td class="c">–</td><td class="c">–</td></tr>
            <tr><td class="first" data-tip="The Senior ID assigns an instructional designer to the project.">3a. Assign ID</td>
              <td class="c" data-tip="Informed which ID was assigned.">I</td>
              <td class="c" data-tip="Assigns the instructional designer.">A/R</td>
              <td class="c" data-tip="Informed of the assignment.">I</td>
              <td class="c">–</td><td class="c">–</td><td class="c">–</td><td class="c">–</td><td class="c">–</td></tr>
            <tr><td class="first" data-tip="The PD/PM identify and assign the subject-matter expert.">3b. Identify SME</td>
              <td class="c" data-tip="Identifies and assigns the SME.">A/R</td>
              <td class="c" data-tip="Informed of the SME assignment.">I</td>
              <td class="c">–</td>
              <td class="c" data-tip="Informed of the assignment.">I</td>
              <td class="c">–</td><td class="c">–</td><td class="c">–</td><td class="c">–</td></tr>
            <tr><td class="first" data-tip="The project manager holds the kickoff and builds the schedule and communication plan.">4. Kickoff and schedule *</td>
              <td class="c" data-tip="Project manager, if PD/PM holds it, is A; otherwise R.">A/R*</td>
              <td class="c">–</td>
              <td class="c" data-tip="Project manager, if the ID holds it, is A; otherwise R, facilitating the kickoff.">A/R*</td>
              <td class="c" data-tip="Commits delivery dates; accountable for own deliverables.">R</td>
              <td class="c">–</td>
              <td class="c" data-tip="Consulted on integration/build timing.">C</td>
              <td class="c" data-tip="Consulted on reading-list lead time.">C</td>
              <td class="c">–</td></tr>
            <tr><td class="first" data-tip="The ID creates the DEV shell, grants access, and imports the template and existing content.">5. Create DEV shell and access</td>
              <td class="c" data-tip="Granted access; informed.">I</td>
              <td class="c">–</td>
              <td class="c" data-tip="Creates the shell, grants access, imports templates.">A/R</td>
              <td class="c" data-tip="Granted access; informed.">I</td>
              <td class="c">–</td>
              <td class="c" data-tip="Consulted on template/integration setup.">C</td>
              <td class="c">–</td><td class="c">–</td></tr>
            <tr><td class="first" data-tip="Review existing content, outcomes, and assessments; inventory resources; run the gap analysis.">6. Content and resource review</td>
              <td class="c" data-tip="Accountable; also R if they do the review themselves rather than delegating.">A</td>
              <td class="c">–</td>
              <td class="c" data-tip="Consulted on the instructional perspective.">C</td>
              <td class="c" data-tip="Does the content review and gap analysis.">R</td>
              <td class="c">–</td><td class="c">–</td>
              <td class="c" data-tip="Consulted on available resources.">C</td>
              <td class="c">–</td></tr>
            <tr><td class="first" data-tip="Review outcomes, validate measurability, map to Bloom's; update and route the syllabus for approval.">7. Curriculum alignment &amp; syllabus</td>
              <td class="c" data-tip="Does the alignment and syllabus work.">A/R</td>
              <td class="c">–</td>
              <td class="c" data-tip="Consulted.">C</td>
              <td class="c" data-tip="Consulted when involved (may not be).">C</td>
              <td class="c">–</td><td class="c">–</td><td class="c">–</td>
              <td class="c" data-tip="Curriculum Council approves the syllabus when required; Assessment Team on measurability.">C</td></tr>
            <tr><td class="first" data-tip="Set CLOs and the module sequence, write MLOs, build the alignment matrix and assessment strategy.">8. Course architecture (CLO/MLO)</td>
              <td class="c" data-tip="Partnership with the ID on the architecture.">A/R</td>
              <td class="c">–</td>
              <td class="c" data-tip="Partnership with the PD/PM on the architecture.">A/R</td>
              <td class="c" data-tip="Consulted on content/competency.">C</td>
              <td class="c">–</td><td class="c">–</td><td class="c">–</td>
              <td class="c" data-tip="Assessment Team on measurability.">C</td></tr>
            <tr><td class="first" data-tip="Per-unit design: materials, activities, assessment methods and criteria, engagement.">9. Unit/module design &amp; mapping</td>
              <td class="c" data-tip="Partnership with the ID on unit design.">A/R</td>
              <td class="c">–</td>
              <td class="c" data-tip="Partnership with the PD/PM on unit design.">A/R</td>
              <td class="c" data-tip="Consulted on content.">C</td>
              <td class="c">–</td><td class="c">–</td><td class="c">–</td>
              <td class="c" data-tip="Assessment Team on assessment mapping.">C</td></tr>
            <tr><td class="first" data-tip="The ID builds one representative module in the DEV shell using the approved design.">10. Build prototype module</td>
              <td class="c" data-tip="Consulted; accountable for the content going in.">C</td>
              <td class="c">–</td>
              <td class="c" data-tip="Builds the prototype module in the DEV shell.">A/R</td>
              <td class="c" data-tip="Supplies the module content.">R</td>
              <td class="c" data-tip="Informed; reviews at Gate 1 next.">I</td>
              <td class="c" data-tip="Consulted on build/integration.">C</td>
              <td class="c" data-tip="Supplies resources for the module.">C</td>
              <td class="c">–</td></tr>
            <tr class="gate"><td class="first" data-tip="Stakeholders review and approve the prototype: content sign-off and design sign-off.">11. Prototype review — Gate 1</td>
              <td class="c" data-tip="Approves the content (Gate 1 content sign-off).">A</td>
              <td class="c">–</td>
              <td class="c" data-tip="Runs the review and approves the design (Gate 1 design sign-off).">A/R</td>
              <td class="c" data-tip="Consulted on disciplinary accuracy.">C</td>
              <td class="c" data-tip="Advisory; formal QA is Gate 4.">C</td>
              <td class="c" data-tip="Consulted on technical/accessibility function.">C</td>
              <td class="c">–</td><td class="c">–</td></tr>
            <tr><td class="first" data-tip="The SME develops and delivers each module's content and materials.">12. Develop module content</td>
              <td class="c" data-tip="Accountable for the SME's deliverables.">A</td>
              <td class="c">–</td>
              <td class="c" data-tip="Consulted on instructional fit.">C</td>
              <td class="c" data-tip="Develops and delivers the content; accountable for it.">A/R</td>
              <td class="c">–</td><td class="c">–</td>
              <td class="c" data-tip="Supplies readings and resources.">C</td>
              <td class="c">–</td></tr>
            <tr><td class="first" data-tip="The ID builds each module in the shell with activities, media, assessments, and accessibility.">13. Build modules in DEV shell</td>
              <td class="c" data-tip="Consulted; accountable for the content.">C</td>
              <td class="c">–</td>
              <td class="c" data-tip="Builds each module in the shell.">A/R</td>
              <td class="c" data-tip="Consulted during the build.">C</td>
              <td class="c">–</td>
              <td class="c" data-tip="Supports integration/build.">C</td>
              <td class="c" data-tip="Supplies resources.">C</td>
              <td class="c">–</td></tr>
            <tr><td class="first" data-tip="At the mid-build review the PD/PM approve the batch content; the ID partners on design.">14. Batch content approval (mid-build)</td>
              <td class="c" data-tip="Approves batch content; partners on the design review.">A/R</td>
              <td class="c">–</td>
              <td class="c" data-tip="Partners on the mid-build design review.">A/R</td>
              <td class="c" data-tip="Consulted on content.">C</td>
              <td class="c">–</td><td class="c">–</td><td class="c">–</td><td class="c">–</td></tr>
            <tr><td class="first" data-tip="The Librarian compiles and reconciles the reading list; the PD/PM check correctness.">15. Master reading list</td>
              <td class="c" data-tip="Accountable for content correctness; reviews and makes corrections.">A</td>
              <td class="c">–</td>
              <td class="c" data-tip="Consulted on mapping readings to modules.">C</td>
              <td class="c" data-tip="Consulted on content fit.">C</td>
              <td class="c">–</td><td class="c">–</td>
              <td class="c" data-tip="Compiles and reconciles the list.">A/R</td>
              <td class="c">–</td></tr>
            <tr class="gate"><td class="first" data-tip="End-to-end coherence check against the nine QA standards; confirm readiness for formal review.">16. Full integration review — Gate 2</td>
              <td class="c" data-tip="Confirms readiness at Gate 2.">A</td>
              <td class="c">–</td>
              <td class="c" data-tip="Runs the integration review and final check, against the nine QA standards as a self-review.">A/R</td>
              <td class="c" data-tip="Consulted on content.">C</td>
              <td class="c" data-tip="Team not engaged; the QA standards still guide this review.">–</td>
              <td class="c" data-tip="Consulted on links/media/integration function.">C</td>
              <td class="c">–</td><td class="c">–</td></tr>
            <tr class="gate"><td class="first" data-tip="Independent design review against the ID rubric, owned by the Senior ID (course ID excluded).">17. Formal ID design review — Gate 3</td>
              <td class="c" data-tip="Informed of the design sign-off.">I</td>
              <td class="c" data-tip="Owns the design review; conducts it or assigns a peer ID — never the course ID.">A/R*</td>
              <td class="c" data-tip="Responds to findings and makes corrections.">C</td>
              <td class="c" data-tip="Consulted if content issues surface.">C</td>
              <td class="c">–</td><td class="c">–</td><td class="c">–</td><td class="c">–</td></tr>
            <tr class="gate"><td class="first" data-tip="QA reviews against the nine Course Design Standards and authorizes release readiness.">18. Formal QA review — Gate 4</td>
              <td class="c" data-tip="Resolves deficiencies, partnering with the SME and/or ID as needed.">R</td>
              <td class="c" data-tip="Informed; leads the QA team.">I</td>
              <td class="c" data-tip="Partners on build/design fixes when involved.">R</td>
              <td class="c" data-tip="Partners on content fixes when involved.">R</td>
              <td class="c" data-tip="Reviews against the nine standards; authorizes release readiness.">A/R</td>
              <td class="c" data-tip="Integration fixes if raised.">C</td>
              <td class="c">–</td><td class="c">–</td></tr>
            <tr class="gate"><td class="first" data-tip="The Senior ID, as head of QA, gives final release authorization.">19. Final approval — Gate 5</td>
              <td class="c" data-tip="Content already approved during the process; informed of release.">I</td>
              <td class="c" data-tip="Gives final release authorization as head of the QA team.">A/R</td>
              <td class="c" data-tip="Informed.">I</td>
              <td class="c">–</td>
              <td class="c" data-tip="Confirmed all standards met; that confirmation feeds the approval.">C</td>
              <td class="c" data-tip="Informed; migrates next.">I</td>
              <td class="c">–</td><td class="c">–</td></tr>
            <tr><td class="first" data-tip="On the Senior ID instruction, the LMS Admin migrates to Master, archives, and verifies.">20. Migrate to Master and verify</td>
              <td class="c" data-tip="Informed.">I</td>
              <td class="c" data-tip="Instructs the LMS Admin to migrate; accountable.">A</td>
              <td class="c" data-tip="Confirms the migrated course matches the approved build.">C</td>
              <td class="c">–</td>
              <td class="c" data-tip="Done already.">–</td>
              <td class="c" data-tip="Migrates, archives the DEV and prior Master, and verifies the copy.">R</td>
              <td class="c">–</td><td class="c">–</td></tr>
            <tr><td class="first" data-tip="The ID removes stakeholder and SME access from the DEV shell at project end.">21a. Remove DEV access</td>
              <td class="c">–</td><td class="c">–</td>
              <td class="c" data-tip="Removes access at the end of the project.">A/R</td>
              <td class="c" data-tip="Access removed.">I</td>
              <td class="c">–</td><td class="c">–</td><td class="c">–</td><td class="c">–</td></tr>
            <tr><td class="first" data-tip="The PD/PM initiate the SME payment request; the Senior ID approves and processes it.">21b. SME payment</td>
              <td class="c" data-tip="Initiates the SME payment request.">R</td>
              <td class="c" data-tip="Approves and processes the payment.">A</td>
              <td class="c">–</td>
              <td class="c" data-tip="Payment recipient.">I</td>
              <td class="c">–</td><td class="c">–</td><td class="c">–</td><td class="c">–</td></tr>
            <tr><td class="first" data-tip="The Senior ID records the project complete in SharePoint and closes out all files.">21c. Record complete &amp; close files</td>
              <td class="c" data-tip="Informed.">I</td>
              <td class="c" data-tip="Records the project complete in SharePoint; closes out files.">A/R</td>
              <td class="c" data-tip="Informed.">I</td>
              <td class="c">–</td><td class="c">–</td><td class="c">–</td><td class="c">–</td><td class="c">–</td></tr>
            <tr><td class="first" data-tip="Review performance and feedback, plan improvements, and route changes back through triage.">22. Continuous improvement</td>
              <td class="c" data-tip="Partnership with the Senior ID on the improvement cycle.">A/R</td>
              <td class="c" data-tip="Partnership with the PD/PM on the improvement cycle.">A/R</td>
              <td class="c">–</td><td class="c">–</td><td class="c">–</td><td class="c">–</td><td class="c">–</td>
              <td class="c" data-tip="Assessment Team supplies outcome-achievement data.">C</td></tr>
          </tbody>
        </table></div>
        <p class="key">Notes: Row 3 and Row 21 are split because each sub-action has a different owner. The Librarian
          is identified by the Director of Library Services (noted on Row 3b). Rows 4 and the coordination side of
          other management work use the project-manager convention (*). Gate 1 carries a dual sign-off (content + design). Gates 3 and 4 are the separate design and standards approvals, owned by the Senior ID and the QA team.</p>
      </div>
    <div class="fb-control" data-fb="raci"><button class="fb-toggle" type="button">＋ Feedback on this section</button><div class="fb-panel"><div class="rating"><label class=""><input type="radio" name="rate-raci" value="Works as-is"><span>Works as-is</span></label><label class=""><input type="radio" name="rate-raci" value="Minor tweak"><span>Minor tweak</span></label><label class="warn"><input type="radio" name="rate-raci" value="Needs discussion"><span>Needs discussion</span></label><label class="blk"><input type="radio" name="rate-raci" value="Blocker"><span>Blocker</span></label></div><div class="roleflags"><label><input type="checkbox" name="roleflag-raci" value="PD/PM"><span>PD/PM</span></label><label><input type="checkbox" name="roleflag-raci" value="Sr ID"><span>Sr ID</span></label><label><input type="checkbox" name="roleflag-raci" value="ID"><span>ID</span></label><label><input type="checkbox" name="roleflag-raci" value="SME"><span>SME</span></label><label><input type="checkbox" name="roleflag-raci" value="QA"><span>QA</span></label><label><input type="checkbox" name="roleflag-raci" value="LMS"><span>LMS</span></label><label><input type="checkbox" name="roleflag-raci" value="Lib"><span>Lib</span></label><label><input type="checkbox" name="roleflag-raci" value="Gov"><span>Gov</span></label></div><textarea class="cmt" id="cmt-raci" placeholder="Comments or suggestions…"></textarea></div></div></details></section>

    <section id="tracking"><details><summary><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 6l6 6-6 6"/></svg><h2>Tracking &amp; release-readiness checklist</h2><button class="fb-jump" type="button" title="Give feedback on this section">💬</button></summary>
      <div class="sec-body">
        <p>Each course is tracked in a central development tracker. Track these work items: course review, syllabus, course outline, reading list, module mapping, asset development, DEV shell development, DEV shell review, instructional-design review, QA review, and Master release.</p>
        <h3>Tracker fields</h3>
        <div class="table-wrap"><table>
          <thead><tr><th>Field</th><th>What it captures</th></tr></thead>
          <tbody>
            <tr><td>Milestone</td><td>Current phase</td></tr>
            <tr><td>Status</td><td>Not started / In progress / Under review / Revision required / Approved</td></tr>
            <tr><td>Owner</td><td>Responsible individual</td></tr>
            <tr><td>Deliverable</td><td>Required work product</td></tr>
            <tr><td>Reviewer</td><td>Assigned reviewer</td></tr>
            <tr><td>Approval date</td><td>Date the milestone was approved</td></tr>
            <tr><td>Outstanding issues</td><td>Unresolved items</td></tr>
            <tr><td>Notes</td><td>Decisions and documentation</td></tr>
          </tbody>
        </table></div>
        <h3>Release-readiness checklist</h3>
        <p>Verify every item before the course is migrated into the Master template. Checking items here is for tracking; it does not replace the formal gate approvals.</p>
        <ul>
          <li>☐ Course outline and learning outcomes approved</li>
          <li>☐ All modules and instructional materials completed</li>
          <li>☐ CLO / MLO / content / activity / assessment alignment verified</li>
          <li>☐ Prototype approved (Gate 1)</li>
          <li>☐ Full DEV shell integration review completed (Gate 2)</li>
          <li>☐ Formal instructional-design review approved (Gate 3)</li>
          <li>☐ Formal QA review approved (Gate 4)</li>
          <li>☐ Critical and major defects resolved</li>
          <li>☐ Accessibility requirements verified</li>
          <li>☐ Final Senior ID authorization obtained (Gate 5)</li>
          <li>☐ Master copy and post-copy verification completed</li>
          <li>☐ Version and release documentation recorded</li>
        </ul>
      </div>
    <div class="fb-control" data-fb="tracking"><button class="fb-toggle" type="button">＋ Feedback on this section</button><div class="fb-panel"><div class="rating"><label class=""><input type="radio" name="rate-tracking" value="Works as-is"><span>Works as-is</span></label><label class=""><input type="radio" name="rate-tracking" value="Minor tweak"><span>Minor tweak</span></label><label class="warn"><input type="radio" name="rate-tracking" value="Needs discussion"><span>Needs discussion</span></label><label class="blk"><input type="radio" name="rate-tracking" value="Blocker"><span>Blocker</span></label></div><textarea class="cmt" id="cmt-tracking" placeholder="Comments or suggestions…"></textarea></div></div></details></section>

    <section id="appC"><details><summary><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 6l6 6-6 6"/></svg><h2>Key decisions — why it works this way</h2><button class="fb-jump" type="button" title="Give feedback on this section">💬</button></summary>
      <div class="sec-body">
        <p>The ten open decisions, resolved 2026-11-27, plus the RACI worked through 2026-11-28.</p>
        <ol>
          <li><strong>PD / PM authority.</strong> The PD holds primary responsibility and may delegate it to the PM; content is approved by whichever owns the project.</li>
          <li><strong>Content-approval points.</strong> Content is approved at the prototype (Gate 1), the mid-build design review, and the completed course.</li>
          <li><strong>Standards.</strong> The nine Course Design Standards are the official institutional QA instrument; the ID design review is separate, owned by the Senior ID.</li>
          <li><strong>Intake and governance.</strong> AskATS, LD&amp;E prioritization (the Senior ID), and Curriculum Council syllabus approval are program-wide; minor revisions take the lighter path.</li>
          <li><strong>SME payment.</strong> Referenced, not embedded; the PD/PM initiate and the Senior ID approves/processes, after content approval and/or QA depending on the agreement.</li>
          <li><strong>Scope.</strong> Locked to asynchronous online courses; the online elements also serve hybrid courses.</li>
          <li><strong>Calendar service levels.</strong> New developments submit to QA 90 days before term start; revisions 60 days; through QA 30 days before. QA cycle: 2-week review, 1 week to resolve, 1-week re-review.</li>
          <li><strong>Course length and cadence.</strong> Typical 10 modules; one prototype, then design reviews that scale with length.</li>
          <li><strong>Accessibility.</strong> Current WCAG (Level AA) plus the institutional Course Design Standards.</li>
          <li><strong>Appetite for change.</strong> Adopt the prototype gate, separate ID/QA reviews, and revision triage as the right level.</li>
        </ol>
      </div>
    <div class="fb-control" data-fb="appC"><button class="fb-toggle" type="button">＋ Feedback on this section</button><div class="fb-panel"><div class="rating"><label class=""><input type="radio" name="rate-appC" value="Works as-is"><span>Works as-is</span></label><label class=""><input type="radio" name="rate-appC" value="Minor tweak"><span>Minor tweak</span></label><label class="warn"><input type="radio" name="rate-appC" value="Needs discussion"><span>Needs discussion</span></label><label class="blk"><input type="radio" name="rate-appC" value="Blocker"><span>Blocker</span></label></div><textarea class="cmt" id="cmt-appC" placeholder="Comments or suggestions…"></textarea></div></div></details></section>

        <div class="finish-strip fb-control" id="finishStrip">
      <div><strong>Done reviewing?</strong> Export your feedback to capture and send it — browser storage can be cleared, so export before you finish.</div>
      <button class="btn primary" id="exportBtn2">Export feedback</button>
    </div>
    <footer>
      Course Development &amp; Design Process — Shared Model · Instructional Design team · RACI worked through 2026-11-28.
      Synthesized from three independent drafts (A, B, C).
    </footer>
  </main>
</div>

<div class="modal" id="exportModal" hidden>
  <div class="modal-card">
    <div class="modal-head"><strong>Submit your feedback</strong><button class="btn" id="exportClose">Close</button></div>
    <div class="reviewer-bar"><label>Your name<input id="rv-name" type="text" placeholder="Name"></label><label>Your role<input id="rv-role" type="text" placeholder="e.g. Instructional Designer"></label><label>Date<input id="rv-date" type="date"></label></div>
    <textarea class="exportbox" id="exportBox" readonly placeholder="Your rated sections and comments appear here."></textarea>
    <div class="controls">
      <button class="btn primary" id="copyExport">Copy</button>
      <button class="btn" id="downloadMd">Download .md</button>
      <button class="btn" id="downloadCsv">Download .csv</button>
    </div>
    <p class="savednote">Copy or download this and send it to the facilitator. Exporting is what captures your feedback — browser storage can be cleared, so export before you finish.</p>
    <div class="save-resume">
      <strong>Save &amp; resume your progress (optional)</strong>
      <p class="savednote">Your answers auto-save in this browser — close the tab and return to the same link to continue. To move to a different device or browser, or to keep a backup, use these:</p>
      <ul class="howto-list savednote">
        <li><strong>Save progress</strong> downloads a small file with all your current answers.</li>
        <li><strong>Load progress</strong> opens that file later — on any device — to restore everything and pick up where you left off.</li>
      </ul>
      <div class="controls">
        <button class="btn" id="saveProgress">💾 Save progress</button>
        <button class="btn" id="loadProgressBtn">📂 Load progress</button>
        <input type="file" id="loadProgress" accept=".json,application/json" hidden>
        <button class="btn" id="clearAll">Clear all</button>
      </div>
    </div>
  </div>
</div>
<script>
  const allDetails = () => Array.from(document.querySelectorAll('section > details'));
  document.getElementById('expandAll').addEventListener('click', () => allDetails().forEach(d => d.open = true));
  document.getElementById('collapseAll').addEventListener('click', () => allDetails().forEach(d => d.open = false));

  const nav = document.getElementById('nav'), scrim = document.getElementById('scrim'),
        toggle = document.getElementById('menuToggle');
  function closeNav(){ nav.classList.remove('open'); scrim.classList.remove('show'); }
  toggle && toggle.addEventListener('click', () => { nav.classList.toggle('open'); scrim.classList.toggle('show'); });
  scrim && scrim.addEventListener('click', closeNav);
  nav.querySelectorAll('a').forEach(a => a.addEventListener('click', () => {
    const id = a.getAttribute('href').slice(1);
    const sec = document.getElementById(id);
    if (sec){ const d = sec.querySelector('details'); if (d) d.open = true; }
    if (window.innerWidth <= 860) closeNav();
  }));

  const links = Array.from(nav.querySelectorAll('a'));
  const byId = {};
  links.forEach(a => byId[a.getAttribute('href').slice(1)] = a);
  const obs = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting){
        links.forEach(l => l.classList.remove('active'));
        const a = byId[e.target.id];
        if (a) a.classList.add('active');
      }
    });
  }, { rootMargin: '-45% 0px -50% 0px', threshold: 0 });
  document.querySelectorAll('section[id]').forEach(s => obs.observe(s));

  // RACI hover tooltips
  const tip = document.getElementById('tip');
  function place(e){
    const pad = 13; let x = e.clientX + pad, y = e.clientY + pad;
    const r = tip.getBoundingClientRect();
    if (x + r.width > window.innerWidth - 8) x = e.clientX - r.width - pad;
    if (y + r.height > window.innerHeight - 8) y = e.clientY - r.height - pad;
    tip.style.left = x + 'px'; tip.style.top = y + 'px';
  }
  document.querySelectorAll('.raci td[data-tip]').forEach(td => {
    td.addEventListener('mouseenter', e => { tip.textContent = td.getAttribute('data-tip'); tip.classList.add('show'); place(e); });
    td.addEventListener('mousemove', place);
    td.addEventListener('mouseleave', () => tip.classList.remove('show'));
  });

  // RACI stakeholder filter — trace one role's full path
  const raciTable = document.getElementById('raciTable');
  const raciSummary = document.getElementById('raciSummary');
  const roleCols = ['PD/PM','Sr ID','ID','SME','QA','LMS','Lib','Gov'];
  function raciFilter(role){
    const head = raciTable.tHead.rows[0];
    const rows = raciTable.tBodies[0].rows;
    for (const c of head.cells){ c.style.display=''; c.classList.remove('active'); }
    for (const r of rows){
      r.style.display='';
      for (const c of r.cells){ c.style.display=''; c.classList.remove('active'); }
    }
    if (role === 'all'){ raciSummary.textContent=''; return; }
    const idx = roleCols.indexOf(role) + 1;
    for (let i=1;i<head.cells.length;i++){ if (i!==idx) head.cells[i].style.display='none'; }
    head.cells[idx].classList.add('active');
    let n=0;
    for (const r of rows){
      for (let i=1;i<r.cells.length;i++){ if (i!==idx) r.cells[i].style.display='none'; }
      const val = r.cells[idx].textContent.trim();
      if (val === '–'){ r.style.display='none'; }
      else { r.cells[idx].classList.add('active'); n++; }
    }
    raciSummary.textContent = role + ' is involved in ' + n + ' of ' + rows.length + ' activities (hover a letter for what it means).';
  }
  document.querySelectorAll('.fbtn').forEach(b => b.addEventListener('click', () => {
    document.querySelectorAll('.fbtn').forEach(x => x.classList.remove('active'));
    b.classList.add('active');
    raciFilter(b.getAttribute('data-role'));
  }));

  // ---- Feedback layer ----
  const FBKEY='cddp-model-review-v1';
  const ROLES=["PD/PM","Sr ID","ID","SME","QA","LMS","Lib","Gov"];
  function fbName(ctrl){const sec=ctrl.closest('section');const h=sec&&sec.querySelector('summary h2');return h?h.textContent.trim():ctrl.getAttribute('data-fb');}
  function fbCollect(){
    const d={name:gv('rv-name'),role:gv('rv-role'),date:gv('rv-date'),s:{}};
    document.querySelectorAll('.fb-control[data-fb]').forEach(ctrl=>{
      const id=ctrl.getAttribute('data-fb');
      const r=ctrl.querySelector(`input[name="rate-${id}"]:checked`);
      const c=ctrl.querySelector(`#cmt-${id}`);
      const flags=[...ctrl.querySelectorAll(`input[name="roleflag-${id}"]:checked`)].map(x=>x.value);
      d.s[id]={name:fbName(ctrl),rate:r?r.value:'',comment:c?c.value:'',flags};
    });
    return d;
  }
  function gv(id){const e=document.getElementById(id);return e?e.value:'';}
  let _saveT;
  function flashSaved(){const s=document.getElementById('saveStatus');if(!s)return;s.classList.add('show');clearTimeout(_saveT);_saveT=setTimeout(()=>s.classList.remove('show'),1400);}
  function fbSave(){try{localStorage.setItem(FBKEY,JSON.stringify(fbCollect()));flashSaved();}catch(e){}}
  function applyData(d){
    if(!d)return;
    sv('rv-name',d.name);sv('rv-role',d.role);sv('rv-date',d.date);
    Object.keys(d.s||{}).forEach(id=>{
      const s=d.s[id];const ctrl=document.querySelector(`.fb-control[data-fb="${id}"]`);if(!ctrl)return;
      if(s.rate){const r=ctrl.querySelector(`input[name="rate-${id}"][value="${CSS.escape(s.rate)}"]`);if(r)r.checked=true;}
      const c=ctrl.querySelector(`#cmt-${id}`);if(c&&s.comment)c.value=s.comment;
      (s.flags||[]).forEach(f=>{const x=ctrl.querySelector(`input[name="roleflag-${id}"][value="${CSS.escape(f)}"]`);if(x)x.checked=true;});
    });
  }
  function resetAll(){
    document.querySelectorAll('.fb-control[data-fb] input:checked').forEach(x=>x.checked=false);
    document.querySelectorAll('textarea.cmt').forEach(t=>t.value='');
    ['rv-name','rv-role','rv-date'].forEach(id=>sv(id,''));
  }
  function fbRestore(){let d;try{d=JSON.parse(localStorage.getItem(FBKEY)||'null');}catch(e){d=null;}applyData(d);}
  function sv(id,v){const e=document.getElementById(id);if(e&&v!=null)e.value=v;}
  function fbRefresh(){
    let n=0;
    document.querySelectorAll('.fb-control[data-fb]').forEach(ctrl=>{
      const id=ctrl.getAttribute('data-fb');
      const r=ctrl.querySelector(`input[name="rate-${id}"]:checked`);
      const c=ctrl.querySelector(`#cmt-${id}`);
      const has=!!(r||(c&&c.value.trim())||ctrl.querySelector(`input[name="roleflag-${id}"]:checked`));
      ctrl.classList.toggle('has-fb',has);
      const det=ctrl.closest('details');if(det)det.classList.toggle('has-fb',has);
      const btn=ctrl.querySelector('.fb-toggle');if(btn)btn.textContent=has?'✓ Feedback added — edit':'＋ Feedback on this section';
      if(has)n++;
    });
    const fc=document.getElementById('fbCount');if(fc)fc.textContent=n;
    const eb=document.getElementById('exportBtn');if(eb){eb.textContent=n?('Export feedback ('+n+')'):'Export feedback';eb.classList.toggle('ready',n>0);}
    document.body.classList.toggle('has-feedback',n>0);
  }
  function fbMd(){
    const d=fbCollect();let out=`# Process Review Feedback\n\nReviewer: ${d.name||'(unnamed)'}${d.role?' — '+d.role:''}${d.date?' · '+d.date:''}\n`;
    let any=false;
    document.querySelectorAll('.fb-control[data-fb]').forEach(ctrl=>{
      const id=ctrl.getAttribute('data-fb');const s=d.s[id];
      if(!s.rate&&!s.comment&&!(s.flags&&s.flags.length))return;any=true;
      out+=`\n## ${s.name}\nRating: ${s.rate||'(none)'}\n`;
      if(s.flags&&s.flags.length)out+=`Roles flagged: ${s.flags.join(', ')}\n`;
      if(s.comment)out+=`Comment: ${s.comment}\n`;
    });
    if(!any)out+='\n_(No feedback entered yet.)_\n';return out;
  }
  function fbCsv(){
    const d=fbCollect();const esc=v=>`"${String(v||'').replace(/"/g,'""')}"`;
    let rows=[['Reviewer','Role','Date','Section','Rating','Roles flagged','Comment']];
    document.querySelectorAll('.fb-control[data-fb]').forEach(ctrl=>{
      const id=ctrl.getAttribute('data-fb');const s=d.s[id];
      if(!s.rate&&!s.comment&&!(s.flags&&s.flags.length))return;
      rows.push([d.name,d.role,d.date,s.name,s.rate,(s.flags||[]).join('; '),s.comment]);
    });
    return rows.map(r=>r.map(esc).join(',')).join('\n');
  }
  function dl(t,n,ty){const b=new Blob([t],{type:ty});const u=URL.createObjectURL(b);const a=document.createElement('a');a.href=u;a.download=n;a.click();setTimeout(()=>URL.revokeObjectURL(u),1000);}
  // per-section toggle
  document.querySelectorAll('.fb-toggle').forEach(btn=>btn.addEventListener('click',()=>btn.closest('.fb-control').classList.toggle('open')));
  document.querySelectorAll('.fb-jump').forEach(btn=>btn.addEventListener('click',e=>{
    e.stopPropagation();e.preventDefault();
    const sec=btn.closest('section');const det=sec.querySelector('details');if(det)det.open=true;
    const ctrl=sec.querySelector('.fb-control[data-fb]');
    if(ctrl){ctrl.classList.add('open');const ta=ctrl.querySelector('textarea.cmt');
      setTimeout(()=>{ctrl.scrollIntoView({behavior:'smooth',block:'center'});if(ta)ta.focus();},70);}
  }));
  // review mode toggle
  const rt=document.getElementById('reviewToggle');
  rt&&rt.addEventListener('click',()=>{const on=document.body.classList.toggle('review');rt.textContent=on?'✍ Reviewing':'👁 Reading';rt.classList.toggle('reviewing',on);});
  // export modal
  const modal=document.getElementById('exportModal'),xbox=document.getElementById('exportBox');
  function openExport(){if(!gv('rv-date'))sv('rv-date',new Date().toISOString().slice(0,10));xbox.value=fbMd();modal.hidden=false;}
  document.getElementById('exportBtn').addEventListener('click',openExport);
  const eb2=document.getElementById('exportBtn2');if(eb2)eb2.addEventListener('click',openExport);
  document.getElementById('exportClose').addEventListener('click',()=>modal.hidden=true);
  modal.addEventListener('click',e=>{if(e.target===modal)modal.hidden=true;});
  document.getElementById('copyExport').addEventListener('click',()=>{xbox.select();(navigator.clipboard?navigator.clipboard.writeText(xbox.value):Promise.reject()).catch(()=>{try{document.execCommand('copy');}catch(e){}});});
  document.getElementById('downloadMd').addEventListener('click',()=>{const d=fbCollect();dl(fbMd(),`review-${(d.name||'reviewer').replace(/\s+/g,'_')}.md`,'text/markdown');});
  document.getElementById('downloadCsv').addEventListener('click',()=>{const d=fbCollect();dl(fbCsv(),`review-${(d.name||'reviewer').replace(/\s+/g,'_')}.csv`,'text/csv');});
  document.getElementById('clearAll').addEventListener('click',()=>{if(confirm('Clear all your feedback on this device?')){localStorage.removeItem(FBKEY);location.reload();}});
  const sp=document.getElementById('saveProgress');
  sp&&sp.addEventListener('click',()=>{const d=fbCollect();dl(JSON.stringify(d,null,2),`review-progress-${(d.name||'reviewer').replace(/\s+/g,'_')}.json`,'application/json');});
  const lpb=document.getElementById('loadProgressBtn'),lp=document.getElementById('loadProgress');
  lpb&&lpb.addEventListener('click',()=>lp.click());
  lp&&lp.addEventListener('change',ev=>{
    const f=ev.target.files&&ev.target.files[0];if(!f){return;}
    const rd=new FileReader();
    rd.onload=()=>{try{const d=JSON.parse(rd.result);resetAll();applyData(d);fbSave();fbRefresh();
      const em=document.getElementById('exportModal');if(em&&!em.hidden){const xb=document.getElementById('exportBox');if(xb)xb.value=fbMd();}
      alert('Progress loaded \u2014 you can continue where you left off.');
    }catch(err){alert('Sorry, that file could not be read. Use a progress file saved from this page.');}
    ev.target.value='';};
    rd.readAsText(f);
  });
  // wire inputs
  function onEdit(e){if(e.target.closest('.fb-control')||e.target.closest('.reviewer-bar')){fbSave();fbRefresh();const em=document.getElementById('exportModal');if(em&&!em.hidden){const xb=document.getElementById('exportBox');if(xb)xb.value=fbMd();}}}
  document.addEventListener('input',onEdit);
  document.addEventListener('change',onEdit);
  fbRestore();fbRefresh();
  if(!gv('rv-date'))sv('rv-date',new Date().toISOString().slice(0,10));
</script>

</body>
</html>
