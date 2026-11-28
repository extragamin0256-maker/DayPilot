<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>DayPilot — Plan your best day</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700;800&family=Manrope:wght@400;500;600;700;800&display=swap');
:root{--purple:#6857f5;--purple2:#8d7cff;--ink:#20223a;--muted:#85879d;--bg:#f6f6fb;--line:#ececf4;--white:#fff;--mint:#dff8f0;--peach:#fff0e5;--blue:#e9f1ff;--lilac:#f0edff;--shadow:0 12px 40px #28245c0d}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font-family:'DM Sans',sans-serif}button,input,select,textarea{font:inherit}button{cursor:pointer}
.app{min-height:100vh;display:grid;grid-template-columns:245px 1fr}.sidebar{background:#fff;border-right:1px solid var(--line);padding:28px 19px;display:flex;flex-direction:column;gap:30px;position:sticky;top:0;height:100vh}.logo{display:flex;align-items:center;gap:10px;padding:0 9px;font:800 21px Manrope}.logo-mark{height:37px;width:37px;border-radius:13px;background:linear-gradient(140deg,#7968ff,#4e3ce0);display:grid;place-items:center;color:#fff;font-size:20px;box-shadow:0 7px 18px #6857f544}.logo span{color:var(--purple)}.nav-label{font-size:10px;font-weight:800;letter-spacing:1.5px;color:#b0b1c2;padding:0 12px;margin-bottom:8px}.nav{display:grid;gap:6px}.nav button{border:0;background:transparent;color:#777990;text-align:left;padding:12px 13px;border-radius:12px;font-weight:650;display:flex;align-items:center;gap:12px}.nav button.active{background:#f0edff;color:var(--purple)}.nav .ico{font-size:18px;width:20px;text-align:center}.side-bottom{margin-top:auto}.upgrade{background:linear-gradient(145deg,#7060fa,#5141d8);color:white;padding:18px;border-radius:17px}.upgrade strong{font:800 14px Manrope}.upgrade p{font-size:11px;line-height:1.5;color:#e5e1ff;margin:7px 0 13px}.upgrade button{border:0;background:#fff;color:#5948e2;padding:9px 12px;border-radius:9px;font-size:11px;font-weight:800}
main{padding:32px clamp(20px,4vw,54px) 55px;max-width:1500px;width:100%;margin:auto}.topbar{display:flex;align-items:center;justify-content:space-between;margin-bottom:29px}.crumb{font-size:12px;color:var(--muted)}.crumb b{color:var(--ink)}.profile{display:flex;align-items:center;gap:10px;font-size:12px;font-weight:700}.avatar{width:35px;height:35px;border-radius:12px;background:#e7e3ff;color:#5c4ae4;display:grid;place-items:center;font-weight:900}.hero{border-radius:24px;padding:31px 34px;background:linear-gradient(112deg,#29244f 0%,#5142a4 60%,#7567df 100%);color:#fff;position:relative;overflow:hidden;display:flex;justify-content:space-between;align-items:center;min-height:195px;box-shadow:0 16px 35px #5142a42b}.hero:after{content:"";position:absolute;width:270px;height:270px;border:1px solid #ffffff20;border-radius:50%;right:10%;top:-125px;box-shadow:0 0 0 30px #ffffff08,0 0 0 60px #ffffff06}.hero-copy{position:relative;z-index:1}.eyebrow{text-transform:uppercase;letter-spacing:1.7px;font-size:10px;font-weight:800;color:#c9c2ff}.hero h1{font:800 clamp(25px,3vw,36px)/1.15 Manrope;margin:9px 0}.hero p{color:#ddd9ff;font-size:13px;margin:0;max-width:480px}.hero-art{position:relative;z-index:1;width:150px;height:130px;display:grid;place-items:center;margin-right:4%;font-size:74px}.hero-art:before{content:"";position:absolute;width:125px;height:125px;border-radius:38px;background:#ffffff17;transform:rotate(13deg)}.hero-art span{position:relative;filter:drop-shadow(0 9px 8px #201c5860)}
.page-title{display:flex;align-items:end;justify-content:space-between;margin:29px 0 16px}.page-title h2{font:800 20px Manrope;margin:0}.page-title p{font-size:12px;color:var(--muted);margin:4px 0 0}.mini-link{border:0;background:transparent;color:var(--purple);font-weight:800;font-size:12px}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:15px}.stat{background:#fff;border:1px solid var(--line);border-radius:17px;padding:17px 19px;box-shadow:var(--shadow)}.stat-top{display:flex;justify-content:space-between;align-items:center;color:var(--muted);font-size:11px;font-weight:700}.stat-icon{width:32px;height:32px;border-radius:11px;display:grid;place-items:center;font-size:16px}.stat strong{display:block;font:800 24px Manrope;margin-top:9px}.stat small{font-size:10px;color:var(--muted)}
.content-grid{display:grid;grid-template-columns:minmax(0,1.5fr) minmax(230px,.8fr);gap:17px;margin-top:17px}.panel{background:#fff;border:1px solid var(--line);border-radius:18px;padding:20px;box-shadow:var(--shadow)}.panel-head{display:flex;align-items:center;justify-content:space-between;margin-bottom:15px}.panel-head h3{font:800 14px Manrope;margin:0}.panel-head span{font-size:10px;color:var(--muted)}.timeline{display:grid;gap:0}.slot{display:grid;grid-template-columns:66px 12px 1fr;gap:11px;min-height:56px}.slot-time{font-size:10px;color:#999bb0;padding-top:12px;font-weight:700}.dotline{position:relative;display:flex;justify-content:center}.dotline:after{content:"";position:absolute;top:15px;bottom:-1px;width:1px;background:#e9e8f3}.dot{width:9px;height:9px;border-radius:50%;background:var(--purple);margin-top:14px;z-index:1;box-shadow:0 0 0 4px #f0edff}.slot-card{border-radius:11px;padding:9px 12px;margin-bottom:8px;background:#f5f3ff}.slot-card.mint{background:#effaf6}.slot-card.peach{background:#fff5ed}.slot-card.blue{background:#f0f5ff}.slot-card b{font-size:11px;display:block}.slot-card small{font-size:10px;color:var(--muted)}.task-list{display:grid;gap:12px}.task{display:flex;gap:10px;align-items:flex-start}.task-check{width:17px;height:17px;border:1.5px solid #d8d8e7;border-radius:6px;flex-shrink:0;margin-top:1px;cursor:pointer}.task-check.done{background:var(--purple);border-color:var(--purple);color:white;text-align:center;font-size:11px}.task b{font-size:11px;display:block}.task small{font-size:10px;color:var(--muted)}.focus-box{background:#f4f1ff;border-radius:13px;padding:14px;margin-top:18px}.focus-box b{font-size:11px}.focus-box p{font-size:10px;color:#77718e;line-height:1.5;margin:5px 0 0}
.wizard{max-width:890px;margin:35px auto}.wizard-top{text-align:center;margin-bottom:25px}.wizard-top .eyebrow{color:var(--purple)}.wizard-top h1{font:800 31px Manrope;margin:9px 0}.wizard-top p{color:var(--muted);font-size:13px}.wizard-card{background:white;border:1px solid var(--line);border-radius:22px;padding:30px;box-shadow:var(--shadow)}.progress-label{display:flex;justify-content:space-between;color:var(--muted);font-size:11px;font-weight:700}.progress{height:7px;background:#f0eff6;border-radius:99px;margin:10px 0 26px;overflow:hidden}.progress div{height:100%;width:20%;background:linear-gradient(90deg,var(--purple),#a89bff);border-radius:99px;transition:.2s}.step h2{font:800 21px Manrope;margin:0 0 5px}.step .desc{color:var(--muted);font-size:12px;margin:0 0 22px}.fields{display:grid;grid-template-columns:1fr 1fr;gap:15px}.field.full{grid-column:1/-1}.field label{display:block;font-size:11px;font-weight:800;margin-bottom:7px}.field input,.field select,.field textarea{width:100%;border:1px solid #e5e5ef;border-radius:10px;padding:11px 12px;outline:0;background:#fff;color:var(--ink);font-size:12px}.field textarea{min-height:83px;resize:vertical}.field input:focus,.field select:focus,.field textarea:focus{border-color:var(--purple);box-shadow:0 0 0 3px #6857f518}.checks{display:flex;flex-wrap:wrap;gap:8px}.check{border:1px solid #e7e6f0;border-radius:99px;padding:8px 12px;font-size:11px;color:#6e7086;cursor:pointer}.check:has(input:checked){background:#f0edff;border-color:#b8afff;color:#5948dc;font-weight:800}.check input{display:none}.wizard-actions{display:flex;justify-content:space-between;margin-top:25px;padding-top:20px;border-top:1px solid var(--line)}.btn{border:0;border-radius:10px;padding:11px 17px;font-size:12px;font-weight:800}.btn.primary{background:var(--purple);color:white;box-shadow:0 6px 14px #6857f533}.btn.light{background:#f2f2f8;color:#77798c}.btn:disabled{opacity:.35;cursor:not-allowed}
.result-toolbar{display:flex;justify-content:space-between;align-items:center;gap:12px;margin:24px 0}.result-toolbar h2{font:800 20px Manrope;margin:0}.result-toolbar p{font-size:11px;color:var(--muted);margin:4px 0}.day-tabs{display:flex;gap:7px;flex-wrap:wrap;margin-bottom:14px}.day-tab{border:1px solid var(--line);background:white;padding:8px 12px;border-radius:9px;font-size:11px;font-weight:800;color:#77798c}.day-tab.active{background:#f0edff;border-color:#c5bdff;color:var(--purple)}.schedule{display:grid;gap:10px}.schedule-row{display:grid;grid-template-columns:95px 1fr;gap:14px;align-items:center;border:1px solid var(--line);border-radius:13px;padding:12px}.schedule-time{font-size:11px;color:var(--purple);font-weight:800}.schedule-info b{font-size:12px}.schedule-info small{display:block;color:var(--muted);font-size:10px;margin-top:3px}.tag{display:inline-block;font-size:9px;font-weight:800;padding:3px 7px;border-radius:99px;margin-left:7px;background:#f0edff;color:var(--purple)}.schedule-row.rest .tag{background:#fff2e7;color:#bd7134}.schedule-row.life .tag{background:#eaf8f2;color:#27876d}
.hidden{display:none!important}.toast{position:fixed;bottom:20px;right:20px;background:#29244f;color:#fff;padding:12px 16px;border-radius:11px;font-size:12px;box-shadow:var(--shadow);display:none}.footer{text-align:center;color:#aaaabd;font-size:10px;margin:25px 0}
@media(max-width:900px){.app{grid-template-columns:76px 1fr}.sidebar{padding:23px 12px;align-items:center}.logo{padding:0}.logo-name,.nav-label,.nav button .nav-text,.upgrade{display:none}.nav button{justify-content:center;width:48px;padding:12px}.side-bottom{display:none}.content-grid{grid-template-columns:1fr}.hero-art{margin-right:0}}
@media(max-width:600px){.app{display:block}.sidebar{position:relative;height:auto;width:100%;padding:12px 16px;flex-direction:row;justify-content:space-between;border-right:0;border-bottom:1px solid var(--line)}.logo-name{display:inline}.nav-label,.side-bottom{display:none}.nav{display:flex}.nav button{width:40px;height:40px;padding:8px}.nav button .nav-text{display:none}.sidebar>div:nth-child(2){display:block}.hero{padding:24px;min-height:170px}.hero-art{font-size:48px;width:80px}.hero-art:before{width:80px;height:80px}.stats{grid-template-columns:1fr}.fields{grid-template-columns:1fr}.field.full{grid-column:auto}.wizard-card{padding:20px}.wizard-top h1{font-size:25px}.result-toolbar{align-items:flex-start;flex-direction:column}.schedule-row{grid-template-columns:74px 1fr}main{padding:20px 15px 40px}}
@media print{body{background:#fff}.sidebar,.topbar,.hero,.stats,.page-title,.result-toolbar .actions,.footer{display:none!important}.app{display:block}main{padding:0;max-width:none}.panel{box-shadow:none;border:0}.schedule-row{break-inside:avoid}}
</style>
</head>
<body>
<div class="app">
<aside class="sidebar">
 <div class="logo"><div class="logo-mark">✦</div><span class="logo-name">Day<span>Pilot</span></span></div>
 <div><div class="nav-label">WORKSPACE</div><nav class="nav">
  <button class="active" id="navHome"><span class="ico">⌂</span><span class="nav-text">Overview</span></button>
  <button id="navPlan"><span class="ico">▦</span><span class="nav-text">My schedule</span></button>
  <button id="navBuild"><span class="ico">✧</span><span class="nav-text">Build a plan</span></button>
 </nav></div>
 <div class="side-bottom"><div class="upgrade"><strong>Make every day count ✦</strong><p>A little planning today can make tomorrow feel easier.</p><button id="sideBuild">Create my plan →</button></div></div>
</aside>
<main>
 <div class="topbar"><div class="crumb">Workspace&nbsp; / &nbsp;<b id="crumb">Overview</b></div><div class="profile"><span>My planner</span><div class="avatar">A</div></div></div>
 <section id="homeView">
  <div class="hero"><div class="hero-copy"><div class="eyebrow">YOUR PERSONAL PLANNING SPACE</div><h1>Make today<br>your kind of day.</h1><p>Balance your studies, your goals and the things you love — all in one simple plan.</p></div><div class="hero-art"><span>📅</span></div></div>
  <div class="page-title"><div><h2>Your planning snapshot</h2><p>A little structure goes a long way.</p></div><button class="mini-link" id="heroBuild">+ Build my schedule</button></div>
  <div class="stats">
   <div class="stat"><div class="stat-top">Study focus <span class="stat-icon" style="background:#f0edff">📚</span></div><strong id="statStudy">—</strong><small>Planned study time each day</small></div>
   <div class="stat"><div class="stat-top">Subjects <span class="stat-icon" style="background:#eaf8f2">✏️</span></div><strong id="statSubjects">—</strong><small>Subjects in your study rotation</small></div>
   <div class="stat"><div class="stat-top">Daily balance <span class="stat-icon" style="background:#fff2e7">☀️</span></div><strong id="statBalance">Ready</strong><small>Time for study, rest and life</small></div>
  </div>
  <div class="content-grid">
   <section class="panel"><div class="panel-head"><h3>Today at a glance</h3><span id="todayLabel">YOUR DAILY FLOW</span></div><div class="timeline" id="homeTimeline"><div class="empty">Your schedule will appear here after you create a plan.</div></div></section>
   <section class="panel"><div class="panel-head"><h3>Today's checklist</h3><span>KEEP IT SIMPLE</span></div><div class="task-list" id="tasks">
    <div class="task"><span class="task-check" role="checkbox" tabindex="0"></span><div><b>Set your daily priorities</b><small>Choose what matters most today</small></div></div>
    <div class="task"><span class="task-check" role="checkbox" tabindex="0"></span><div><b>Take proper breaks</b><small>Give your brain time to recharge</small></div></div>
    <div class="task"><span class="task-check" role="checkbox" tabindex="0"></span><div><b>Make time for yourself</b><small>Enjoy a hobby or some free time</small></div></div>
   </div><div class="focus-box"><b>✦ A small reminder</b><p>Your schedule is a guide, not a rulebook. Move things around whenever you need to.</p></div></section>
  </div>
 </section>
 <section id="wizardView" class="hidden">
  <div class="wizard"><div class="wizard-top"><div class="eyebrow">LET'S PERSONALISE YOUR DAY</div><h1>Build a routine that fits you.</h1><p>Answer a few questions. We'll turn your answers into a daily routine and study plan.</p></div>
   <div class="wizard-card"><div class="progress-label"><span id="stepName">01 / YOUR ROUTINE</span><span id="stepCount">STEP 1 OF 5</span></div><div class="progress"><div id="progressBar"></div></div>
   <form id="form">
    <section class="step">
     <h2>First, tell us about your day.</h2><p class="desc">We'll plan around your usual sleep and school times.</p>
     <div class="fields">
      <div class="field"><label>What time do you wake up?</label><input type="time" id="wake" value="06:30" required></div>
      <div class="field"><label>What time do you go to sleep?</label><input type="time" id="sleep" value="21:30" required></div>
      <div class="field"><label>School / classes start</label><input type="time" id="schoolStart" value="07:30"></div>
      <div class="field"><label>School / classes finish</label><input type="time" id="schoolEnd" value="14:00"></div>
      <div class="field full"><label>Which days should we plan?</label><div class="checks">
       <label class="check"><input type="checkbox" name="days" value="Monday" checked>Monday</label><label class="check"><input type="checkbox" name="days" value="Tuesday" checked>Tuesday</label><label class="check"><input type="checkbox" name="days" value="Wednesday" checked>Wednesday</label><label class="check"><input type="checkbox" name="days" value="Thursday" checked>Thursday</label><label class="check"><input type="checkbox" name="days" value="Friday" checked>Friday</label><label class="check"><input type="checkbox" name="days" value="Saturday">Saturday</label><label class="check"><input type="checkbox" name="days" value="Sunday">Sunday</label>
      </div></div>
     </div>
    </section>
    <section class="step hidden">
     <h2>What would you like time for?</h2><p class="desc">Choose the activities you want in your routine.</p>
     <div class="fields">
      <div class="field full"><label>Daily activities</label><div class="checks">
       <label class="check"><input type="checkbox" name="activities" value="Prayer / reflection">Prayer / reflection</label><label class="check"><input type="checkbox" name="activities" value="Exercise / sports">Exercise / sports</label><label class="check"><input type="checkbox" name="activities" value="Reading">Reading</label><label class="check"><input type="checkbox" name="activities" value="Family time">Family time</label><label class="check"><input type="checkbox" name="activities" value="Hobbies / gaming">Hobbies / gaming</label><label class="check"><input type="checkbox" name="activities" value="Chores">Chores</label>
      </div></div>
      <div class="field"><label>Breakfast (minutes)</label><input type="number" id="breakfast" min="0" max="120" value="20"></div>
      <div class="field"><label>Wind-down before bed (minutes)</label><input type="number" id="winddown" min="0" max="120" value="30"></div>
      <div class="field full"><label>How much free time would you like?</label><select id="freeTime"><option value="30">30 minutes</option><option value="60" selected>1 hour</option><option value="90">1.5 hours</option><option value="120">2 hours</option></select></div>
     </div>
    </section>
    <section class="step hidden">
     <h2>Let's organise your studies.</h2><p class="desc">Add your subjects and choose a study rhythm that feels manageable.</p>
     <div class="fields">
      <div class="field full"><label>Your subjects (separate with commas)</label><textarea id="subjects" placeholder="Maths, English, Science, Islamiyat, Arabic"></textarea></div>
      <div class="field"><label>Study time per day</label><select id="studyHours"><option value="60">1 hour</option><option value="90" selected>1.5 hours</option><option value="120">2 hours</option><option value="150">2.5 hours</option><option value="180">3 hours</option></select></div>
      <div class="field"><label>Preferred session length</label><select id="session"><option value="25">25 minutes</option><option value="35" selected>35 minutes</option><option value="45">45 minutes</option><option value="50">50 minutes</option></select></div>
      <div class="field full"><label>Which subjects need extra attention?</label><input id="difficulty" placeholder="For example: Maths and Arabic"></div>
     </div>
    </section>
    <section class="step hidden">
     <h2>What are your goals?</h2><p class="desc">We'll keep your goals and deadlines visible in your plan.</p>
     <div class="fields">
      <div class="field full"><label>Your goals</label><textarea id="goals" placeholder="Finish homework, revise a topic, prepare for a test..."></textarea></div>
      <div class="field full"><label>Upcoming tests, homework or deadlines</label><textarea id="deadlines" placeholder="Maths test on Thursday; English essay due Friday..."></textarea></div>
      <div class="field full"><label>Anything else we should know? (optional)</label><textarea id="notes" placeholder="Football practice, lessons, family commitments..."></textarea></div>
     </div>
    </section>
    <section class="step hidden">
     <h2>Choose your planning style.</h2><p class="desc">We'll use this to shape your final schedule.</p>
     <div class="fields">
      <div class="field"><label>Preferred pace</label><select id="pace"><option value="balanced" selected>Balanced — productive with breaks</option><option value="relaxed">Relaxed — more breathing room</option><option value="focused">Focused — more structured study</option></select></div>
      <div class="field"><label>Schedule detail</label><select id="detail"><option value="simple">Simple time blocks</option><option value="detailed" selected>Detailed study suggestions</option></select></div>
     </div>
     <p class="desc" style="margin-top:18px">You can come back and change your answers whenever your routine changes.</p>
    </section>
    <div class="wizard-actions"><button type="button" class="btn light" id="back" disabled>← Back</button><button type="button" class="btn primary" id="next">Continue →</button></div>
   </form></div>
  </div>
 </section>
 <section id="scheduleView" class="hidden">
  <div class="result-toolbar"><div><div class="eyebrow" style="color:var(--purple)">YOUR PERSONAL PLAN</div><h2 id="scheduleTitle">Your weekly schedule</h2><p>Built around your answers. You can edit it any time.</p></div><div class="actions" style="display:flex;gap:8px"><button class="btn light" id="editAnswers">Edit answers</button><button class="btn primary" id="printPlan">Print / Save PDF</button></div></div>
  <div class="panel"><div class="day-tabs" id="dayTabs"></div><div class="schedule" id="scheduleList"></div></div>
  <div class="panel" style="margin-top:15px" id="remindersPanel"><div class="panel-head"><h3>Goals & reminders</h3><span>YOUR FOCUS</span></div><div id="reminders" class="empty">Add goals and deadlines in your answers to see them here.</div></div>
 </section>
 <div class="footer">DAYPILOT · YOUR DAY, WITH A LITTLE MORE DIRECTION.</div>
</main>
</div><div class="toast" id="toast"></div>
<script>
const $=id=>document.getElementById(id);let step=0,allDays=[],scheduleData={},currentDay='',answersReady=false;
const steps=[...document.querySelectorAll('.step')],names=['YOUR ROUTINE','LIFE & ACTIVITIES','STUDY SUBJECTS','GOALS & DEADLINES','YOUR PREFERENCES'];
function view(which){['homeView','wizardView','scheduleView'].forEach(id=>$(id).classList.toggle('hidden',id!==which));$('crumb').textContent=which==='homeView'?'Overview':which==='wizardView'?'Build a plan':'My schedule';document.querySelectorAll('.nav button').forEach(b=>b.classList.remove('active'));$(which==='homeView'?'navHome':which==='wizardView'?'navBuild':'navPlan').classList.add('active');window.scrollTo({top:0,behavior:'smooth'})}
function wizardStep(){steps.forEach((s,i)=>s.classList.toggle('hidden',i!==step));$('stepName').textContent=String(step+1).padStart(2,'0')+' / '+names[step];$('stepCount').textContent='STEP '+(step+1)+' OF 5';$('progressBar').style.width=((step+1)/5*100)+'%';$('back').disabled=step===0;$('next').textContent=step===4?'Create my schedule ✦':'Continue →'}
function toMin(t){if(!t)return NaN;let [h,m]=t.split(':').map(Number);return h*60+m}function fmt(n){n=((n%1440)+1440)%1440;return String(Math.floor(n/60)).padStart(2,'0')+':'+String(n%60).padStart(2,'0')}
function val(id){return $(id).value}function checks(name){return [...document.querySelectorAll(`input[name="${name}"]:checked`)].map(x=>x.value)}
function toast(msg){$('toast').textContent=msg;$('toast').style.display='block';setTimeout(()=>$('toast').style.display='none',2400)}
function openBuilder(){step=0;wizardStep();view('wizardView')}
['navBuild','sideBuild','heroBuild'].forEach(id=>$(id).onclick=openBuilder);$('navHome').onclick=()=>view('homeView');$('navPlan').onclick=()=>{if(!answersReady){toast('Create your schedule first.');openBuilder()}else view('scheduleView')};
$('back').onclick=()=>{if(step>0){step--;wizardStep()}};$('next').onclick=()=>{if(step===0){if(!val('wake')||!val('sleep')||toMin(val('wake'))===toMin(val('sleep'))){toast('Please enter valid wake-up and sleep times.');return}}if(step===2&&!val('subjects').trim()){toast('Please add at least one study subject.');return}if(step===4){makeSchedule();return}step++;wizardStep()};
function makeSchedule(){
 allDays=checks('days');if(!allDays.length){toast('Choose at least one day.');step=0;wizardStep();return}
 const wake=toMin(val('wake')),sleep=toMin(val('sleep')),schoolS=toMin(val('schoolStart')),schoolE=toMin(val('schoolEnd'));
 if(!Number.isFinite(wake)||!Number.isFinite(sleep)){toast('Please check your sleep and wake-up times.');return}
 const subjects=val('subjects').split(',').map(s=>s.trim()).filter(Boolean),activities=checks('activities'),focus=val('difficulty').toLowerCase().split(/,|and/).map(x=>x.trim()).filter(Boolean);
 let sorted=[...subjects].sort((a,b)=>(focus.some(x=>a.toLowerCase().includes(x))?-1:0)-(focus.some(x=>b.toLowerCase().includes(x))?-1:0));
 let study=+val('studyHours');if(val('pace')==='relaxed')study=Math.max(30,study-15);if(val('pace')==='focused')study+=15;
 scheduleData={};allDays.forEach((day,di)=>{
  let ev=[],cursor=wake;function add(start,dur,title,type='life',desc=''){ev.push({start,dur,title,type,desc})}
  let breakfast=+val('breakfast');if(breakfast)add(cursor,breakfast,'Wake up & breakfast','life','Get ready for the day');cursor+=breakfast;
  if(Number.isFinite(schoolS)&&Number.isFinite(schoolE)&&schoolE>schoolS){if(schoolS>cursor)add(cursor,schoolS-cursor,'Get ready / travel','life','Prepare for school');add(Math.max(cursor,schoolS),Math.max(0,schoolE-Math.max(cursor,schoolS)),'School / classes','study','Lessons and school commitments');cursor=Math.max(cursor,schoolE)}
  if(cursor<wake+1440){add(cursor,35,'Lunch & recharge','rest','Take a proper break');cursor+=35;
   let remaining=study,idx=0,sess=+val('session');while(remaining>0&&cursor<sleep-35){let dur=Math.min(sess,remaining);add(cursor,dur,(idx===0?'Priority study: ':'Study: ')+sorted[(idx+di)%sorted.length],'study',val('detail')==='detailed'?'Review notes, practise questions, then check your answers':'Focused study session');cursor+=dur;remaining-=dur;idx++;if(remaining>0){add(cursor,10,'Short break','rest','Stretch, drink water or reset');cursor+=10}}
   activities.forEach(a=>{let d=a.includes('Exercise')?40:a.includes('Chores')?25:a.includes('Prayer')?15:30;add(cursor,d,a,'life','A little time for what matters');cursor+=d});
   let free=+val('freeTime');add(cursor,free,'Free time / hobbies','rest','Relax and enjoy yourself');cursor+=free;
   let bed=sleep- +val('winddown');if(cursor<bed)add(cursor,bed-cursor,'Flexible time / catch-up','life','Use this time if something runs late');if(+val('winddown'))add(bed,+val('winddown'),'Wind down & get ready for bed','life','Slow down before sleep');add(sleep,0,'Sleep','rest','A good night helps you reset');
  }scheduleData[day]=ev;
 });
 answersReady=true;$('statStudy').textContent=(study/60).toFixed(study%60===0?0:1)+' hrs';$('statSubjects').textContent=subjects.length;$('statBalance').textContent='Balanced';renderHome();renderSchedule();view('scheduleView');
}
function renderHome(){let day=allDays[0],ev=(scheduleData[day]||[]).slice(0,5);$('homeTimeline').innerHTML='';$('todayLabel').textContent=day.toUpperCase()+' PREVIEW';ev.forEach(e=>{let row=document.createElement('div');row.className='slot';let tm=document.createElement('div');tm.className='slot-time';tm.textContent=fmt(e.start);let dl=document.createElement('div');dl.className='dotline';dl.innerHTML='<span class="dot"></span>';let card=document.createElement('div');card.className='slot-card '+(e.type==='study'?'':e.type==='rest'?'peach':'mint');let b=document.createElement('b');b.textContent=e.title;let sm=document.createElement('small');sm.textContent=e.dur?fmt(e.start)+' – '+fmt(e.start+e.dur):'Bedtime';card.append(b,sm);row.append(tm,dl,card);$('homeTimeline').append(row)})}
function renderSchedule(){ $('scheduleTitle').textContent=allDays.length===1?allDays[0]+' schedule':'Your weekly schedule';$('dayTabs').innerHTML='';allDays.forEach((d,i)=>{let b=document.createElement('button');b.className='day-tab'+(i===0?' active':'');b.textContent=d;b.onclick=()=>{currentDay=d;document.querySelectorAll('.day-tab').forEach(x=>x.classList.toggle('active',x===b));showDay()};$('dayTabs').append(b)});currentDay=allDays[0];showDay();let entries=[['Goals',val('goals')],['Deadlines',val('deadlines')],['Extra notes',val('notes')]].filter(x=>x[1].trim());$('reminders').innerHTML='';if(!entries.length){$('reminders').textContent='No goals or reminders added yet.'}else entries.forEach(([label,value])=>{let p=document.createElement('p');p.style.fontSize='12px';let b=document.createElement('b');b.textContent=label+': ';p.append(b,document.createTextNode(value));$('reminders').append(p)})}
function showDay(){let list=$('scheduleList');list.innerHTML='';(scheduleData[currentDay]||[]).forEach(e=>{let row=document.createElement('div');row.className='schedule-row '+(e.type==='rest'?'rest':e.type==='life'?'life':'');let time=document.createElement('div');time.className='schedule-time';time.textContent=e.dur?fmt(e.start)+' – '+fmt(e.start+e.dur):fmt(e.start);let info=document.createElement('div');info.className='schedule-info';let b=document.createElement('b');b.textContent=e.title;let tag=document.createElement('span');tag.className='tag';tag.textContent=e.type==='study'?'STUDY':e.type==='rest'?'BREAK':'LIFE';let small=document.createElement('small');small.textContent=e.desc;info.append(b,tag,small);row.append(time,info);list.append(row)})}
$('editAnswers').onclick=()=>{step=0;wizardStep();view('wizardView')};$('printPlan').onclick=()=>window.print();
document.querySelectorAll('.task-check').forEach(c=>{function toggle(){c.classList.toggle('done');c.textContent=c.classList.contains('done')?'✓':''}c.onclick=toggle;c.onkeydown=e=>{if(e.key==='Enter'||e.key===' '){e.preventDefault();toggle()}}});
wizardStep();
</script>
</body></html>
