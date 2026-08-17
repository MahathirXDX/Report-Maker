# CSE Lab Report Builder — Source (index.html)

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>CSE Lab Report Builder</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700;800&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&family=Caveat:wght@600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --navy:#0F2A4A;
    --navy-2:#163A63;
    --gold:#B8912B;
    --gold-soft:#E7D9A8;
    --paper:#FAF7F0;
    --card:#FFFFFF;
    --ink:#1C1C1C;
    --ink-soft:#5B5A55;
    --line:#DED5BE;
    --peach:#F7E3CE;
    --danger:#A6402F;
    --radius:4px;
  }
  *{box-sizing:border-box;}
  body{
    margin:0;
    font-family:'Inter',sans-serif;
    background:
      radial-gradient(circle at 12% 8%, rgba(184,145,43,.07), transparent 40%),
      var(--paper);
    color:var(--ink);
    min-height:100vh;
  }
  .shell{max-width:900px;margin:0 auto;padding:36px 20px 90px;}

  /* ---- Header / masthead ---- */
  .masthead{
    display:flex;flex-direction:column;align-items:center;text-align:center;gap:6px;
    border-bottom:3px solid var(--navy);
    padding-bottom:22px;margin-bottom:8px;
  }
  .seal{
    width:52px;height:52px;border-radius:50%;
    background:var(--navy);
    border:2px solid var(--gold);
    display:flex;align-items:center;justify-content:center;
    color:var(--gold-soft);font-family:'Playfair Display',serif;font-weight:700;font-size:20px;
    flex:none;
    margin-bottom:6px;
  }
  .masthead h1{
    font-family:'Playfair Display',serif;
    font-size:38px;font-weight:800;color:var(--navy);margin:0;letter-spacing:.2px;
  }
  .masthead p{margin:2px 0 0;color:var(--ink-soft);font-size:13.5px;}

  /* ---- Site footer ---- */
  .site-footer{
    text-align:center;color:var(--ink-soft);font-size:12.5px;
    margin-top:18px;padding-top:16px;border-top:1px solid var(--line);
  }
  .site-footer .heart{color:var(--danger);}
  .site-footer a{color:var(--navy-2);text-decoration:none;}
  .site-footer a:hover{text-decoration:underline;}

  .stepper{display:flex;gap:6px;margin:22px 0 28px;font-size:12.5px;color:var(--ink-soft);}
  .stepper span{padding:5px 10px;border:1px solid var(--line);border-radius:999px;background:var(--card);}
  .stepper span.active{background:var(--navy);color:#fff;border-color:var(--navy);}

  /* ---- Card / section ---- */
  .card{
    background:var(--card);
    border:1px solid var(--line);
    border-radius:var(--radius);
    padding:26px 26px 22px;
    margin-bottom:24px;
    box-shadow:0 1px 2px rgba(15,42,74,.04);
  }
  .card > h2{
    font-family:'Playfair Display',serif;
    font-size:18px;color:var(--navy);margin:0 0 4px;
    display:flex;align-items:center;gap:10px;
  }
  .card > h2 .num{
    font-family:'JetBrains Mono',monospace;font-size:12px;font-weight:500;
    background:var(--navy);color:#fff;border-radius:3px;padding:2px 7px;
  }
  .card > .sub{color:var(--ink-soft);font-size:13px;margin:0 0 18px;}

  .grid{display:grid;grid-template-columns:1fr 1fr;gap:14px 18px;}
  .field{display:flex;flex-direction:column;gap:6px;}
  .field.full{grid-column:1/-1;}
  label{font-size:12.5px;font-weight:600;color:var(--navy-2);letter-spacing:.2px;}
  label .opt{color:var(--ink-soft);font-weight:400;font-style:italic;}
  input[type=text], input[type=email], input[type=tel], textarea, input[type=date]{
    font-family:'Inter',sans-serif;
    border:1px solid var(--line);
    border-radius:3px;
    padding:9px 10px;
    font-size:14px;
    background:#FFFEFC;
    color:var(--ink);
  }
  input:focus, textarea:focus{outline:2px solid var(--navy-2);outline-offset:1px;}
  textarea.code{font-family:'JetBrains Mono',monospace;font-size:12.5px;line-height:1.5;resize:vertical;min-height:110px;}
  textarea.output{font-family:'JetBrains Mono',monospace;font-size:12.5px;min-height:70px;resize:vertical;}

  .filebtn{
    display:inline-flex;align-items:center;gap:8px;
    border:1px dashed var(--line);
    border-radius:3px;
    padding:9px 12px;font-size:13px;color:var(--ink-soft);
    cursor:pointer;background:#FFFEFC;
  }
  .filebtn:hover{border-color:var(--navy-2);color:var(--navy-2);}
  .filebtn input{display:none;}
  .thumb-row{display:flex;align-items:center;gap:10px;margin-top:8px;}
  .thumb{
    max-height:70px;max-width:140px;border:1px solid var(--line);border-radius:3px;background:#fff;padding:2px;
  }
  .thumb.round{border-radius:50%;height:70px;width:70px;object-fit:cover;}
  .clearx{border:none;background:none;color:var(--danger);font-size:12px;cursor:pointer;text-decoration:underline;}

  .sig-input{font-family:'Caveat',cursive;font-size:26px;color:var(--navy);}

  /* ---- Problem cards ---- */
  .problem-card{position:relative;}
  .problem-card .remove-btn{
    position:absolute;top:22px;right:26px;
    background:none;border:1px solid var(--line);color:var(--danger);
    font-size:12px;border-radius:3px;padding:5px 10px;cursor:pointer;
  }
  .problem-card .remove-btn:hover{background:#FBEDEA;border-color:var(--danger);}

  /* ---- Buttons ---- */
  .actions{display:flex;flex-direction:column;align-items:center;gap:14px;margin-top:10px;}
  .btn-row{display:flex;gap:12px;flex-wrap:wrap;justify-content:center;}
  button.primary, button.secondary{
    font-family:'Inter',sans-serif;font-weight:600;font-size:14px;
    border-radius:3px;padding:12px 22px;cursor:pointer;border:1px solid transparent;
  }
  button.secondary{background:#fff;border-color:var(--navy);color:var(--navy);}
  button.secondary:hover{background:#F0F4F9;}
  button.primary{background:var(--navy);color:#fff;}
  button.primary:hover{background:var(--navy-2);}
  button.primary:disabled{opacity:.55;cursor:progress;}
  button.gold{background:var(--gold);color:#2A2100;border-color:var(--gold);}
  button.gold:hover{background:#A57F23;}

  .status{font-size:13px;color:var(--ink-soft);min-height:18px;}
  .download-wrap{display:none;flex-direction:column;align-items:center;gap:10px;margin-top:6px;}
  .download-wrap.show{display:flex;}
  a.download-link{
    background:var(--navy);color:#fff;text-decoration:none;font-weight:600;font-size:14px;
    padding:12px 26px;border-radius:3px;
  }
  a.download-link:hover{background:var(--navy-2);}

  footer.note{text-align:center;color:var(--ink-soft);font-size:12px;margin-top:26px;}

  /* ---- Offscreen print templates ---- */
  #printArea{position:fixed;left:-99999px;top:0;}
  .page{
    width:794px;
    min-height:1123px;
    background:#fff;
    padding:52px 58px 60px;
    font-family:'Inter',sans-serif;
    color:#1C1C1C;
    position:relative;
  }
  .page .p-university{text-align:center;font-family:'Playfair Display',serif;font-weight:700;font-size:21px;color:#0F2A4A;margin:0;}
  .page .p-dept{text-align:center;font-size:14px;color:#333;margin:2px 0 22px;}
  .page .p-seal{display:block;margin:0 auto 18px;height:110px;}
  .page .p-titlebox{text-align:center;font-family:'Playfair Display',serif;font-weight:700;font-size:17px;color:#0F2A4A;margin:0 0 14px;}
  .page .p-assign-box{border:1.5px solid #0F2A4A;text-align:center;padding:10px;font-size:17px;font-weight:600;margin:0 0 20px;}
  .page .p-coursebox{text-align:center;font-size:15px;font-weight:700;line-height:1.7;margin-bottom:22px;}
  table.info-table{width:100%;border-collapse:collapse;font-size:13.5px;margin-top:6px;}
  table.info-table td{border:1px solid #333;padding:7px 10px;vertical-align:middle;}
  table.info-table td.idx{width:6%;font-weight:600;}
  table.info-table td.label{width:32%;font-weight:700;}
  table.info-table td.colon{width:3%;text-align:center;}
  .p-sig-img{height:36px;}
  .p-sig-text{font-family:'Caveat',cursive;font-size:22px;color:#0F2A4A;}

  .page .q-title{font-family:'Playfair Display',serif;font-weight:700;font-size:15.5px;color:#0F2A4A;margin:0 0 14px;}
  .page .q-sect-label{font-weight:700;font-size:13.5px;margin:16px 0 6px;color:#0F2A4A;}
  .page .pseudo-box{background:#F7E3CE;border:1px solid #E7C9A3;border-radius:3px;padding:12px 16px;font-family:'JetBrains Mono',monospace;font-size:12px;white-space:pre-wrap;line-height:1.55;}
  .page .code-box{background:#1E2530;color:#D8E1EA;border-radius:3px;padding:12px 16px;font-family:'JetBrains Mono',monospace;font-size:11.5px;white-space:pre-wrap;line-height:1.5;}
  .page .output-box{background:#111318;color:#B7E7C4;border-radius:3px;padding:10px 16px;font-family:'JetBrains Mono',monospace;font-size:11px;white-space:pre-wrap;line-height:1.45;}
  .page .flow-img{max-width:100%;display:block;margin:0 auto;}
  .page .foot{position:absolute;bottom:24px;left:0;right:0;text-align:center;font-size:11px;color:#777;}

  /* ---- Mobile responsive ---- */
  @media (max-width: 640px){
    .shell{padding:22px 14px 70px;}

    .masthead h1{font-size:26px;}
    .masthead p{font-size:12.5px;}

    .stepper{flex-wrap:wrap;gap:6px;margin:16px 0 20px;}
    .stepper span{padding:4px 8px;font-size:11.5px;}

    .card{padding:18px 16px 16px;}
    .card > h2{font-size:16px;}

    .grid{grid-template-columns:1fr;gap:12px;}
    .field.full{grid-column:auto;}

    .problem-card .remove-btn{
      position:static;display:inline-block;margin-bottom:12px;
    }
    .problem-card h2{flex-wrap:wrap;}

    .filebtn{width:100%;justify-content:center;text-align:center;}
    .thumb-row{flex-wrap:wrap;}
    .thumb{max-width:100px;}

    .btn-row{width:100%;}
    .btn-row button{flex:1 1 auto;}
    button.primary, button.secondary, button.gold{
      width:100%;padding:13px 16px;font-size:14.5px;
    }
    a.download-link{width:100%;text-align:center;padding:13px 16px;}

    .site-footer{font-size:11.5px;word-break:break-word;}
  }

  @media (max-width: 380px){
    .masthead h1{font-size:22px;}
  }
</style>
</head>
<body>

<div class="shell">
  <div class="masthead">
    <div class="seal" id="masthSeal">Ⓤ</div>
    <div>
      <h1>CSE Lab Report Builder</h1>
      <p>Fill in your cover sheet once, add as many experiment pages as you need, then export the whole thing as one PDF.</p>
    </div>
  </div>

  <div class="stepper">
    <span class="active">1 · Cover page</span>
    <span>2 · Experiment pages</span>
    <span>3 · Export PDF</span>
  </div>

  <!-- ============ COVER FORM ============ -->
  <section class="card" id="coverCard">
    <h2><span class="num">01</span> Cover Page</h2>
    <p class="sub">This becomes page 1 of your PDF — matches the standard department cover sheet.</p>

    <div class="grid">
      <div class="field full">
        <label>University Logo <span class="opt">(optional)</span></label>
        <label class="filebtn">📎 Upload logo image
          <input type="file" accept="image/*" id="logoFile">
        </label>
        <div class="thumb-row" id="logoThumbRow"></div>
      </div>

      <div class="field"><label>University Name</label><input type="text" id="uniName" placeholder="Southern University Bangladesh"></div>
      <div class="field"><label>Department</label><input type="text" id="uniDept" placeholder="Department of Computer Science and Engineering"></div>

      <div class="field full"><label>Lab Report Title</label><input type="text" id="assignTitle" placeholder="Lab Report on Structured Programming"></div>

      <div class="field"><label>Course Code</label><input type="text" id="courseCode" placeholder="CSE 0611-101"></div>
      <div class="field"><label>Course Title</label><input type="text" id="courseTitle" placeholder="Structured Programming Language"></div>
      <div class="field full"><label>Semester / Term <span class="opt">(optional)</span></label><input type="text" id="term" placeholder="Fall 2025"></div>
    </div>

    <div style="height:1px;background:var(--line);margin:20px 0;"></div>

    <div class="grid">
      <div class="field"><label>Name</label><input type="text" id="stuName"></div>
      <div class="field"><label>Student ID</label><input type="text" id="stuId"></div>
      <div class="field"><label>Batch</label><input type="text" id="stuBatch"></div>
      <div class="field"><label>Email ID <span class="opt">(optional)</span></label><input type="email" id="stuEmail"></div>
      <div class="field"><label>Date of Submission</label><input type="text" id="subDate" placeholder="3rd September, 2025"></div>
      <div class="field"><label>Contact No <span class="opt">(optional)</span></label><input type="tel" id="stuContact"></div>

      <div class="field full">
        <label>Signature of Student</label>
        <div style="display:flex;gap:10px;flex-wrap:wrap;align-items:center;">
          <input type="text" class="sig-input" id="stuSigText" placeholder="Type your name for a signature-style look" style="flex:1;min-width:220px;">
          <label class="filebtn">📎 or upload a photo of your signature
            <input type="file" accept="image/*" id="stuSigFile">
          </label>
        </div>
        <div class="thumb-row" id="stuSigThumbRow"></div>
      </div>

      <div class="field"><label>Marks Obtained <span class="opt">(optional)</span></label><input type="text" id="marks"></div>
      <div class="field"><label>Course Teacher</label><input type="text" id="teacherName"></div>

      <div class="field full">
        <label>Signature of Teacher <span class="opt">(optional)</span></label>
        <label class="filebtn">📎 Upload teacher's signature image
          <input type="file" accept="image/*" id="teacherSigFile">
        </label>
        <div class="thumb-row" id="teacherSigThumbRow"></div>
      </div>
    </div>
  </section>

  <!-- ============ PROBLEM FORMS (dynamic) ============ -->
  <div id="problemsContainer"></div>

  <div class="actions">
    <div class="btn-row">
      <button class="secondary" id="addPageBtn" type="button">＋ Add Experiment</button>
    </div>
    <div class="btn-row">
      <button class="gold" id="generateBtn" type="button">Create Your Lab Report</button>
    </div>
    <div class="status" id="statusLine"></div>
    <div class="download-wrap" id="downloadWrap">
      <a class="download-link" id="downloadLink" download="assignment.pdf">⬇ Download PDF</a>
    </div>
  </div>

  <footer class="note">Your files stay in this browser tab — nothing is uploaded anywhere.</footer>

  <footer class="site-footer">
    Made with <span class="heart">❤️</span> by Mahathir<br>
    Email : <a href="mailto:mahathir.cox787@gmail.com">mahathir.cox787@gmail.com</a>
  </footer>
</div>

<!-- offscreen render target for PDF capture -->
<div id="printArea"></div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<script>
(function(){
  let problemCount = 0;
  const problems = {}; // id -> {taskNum, name, objective, source, output, outputImg}
  const assets = { logo:null, stuSigImg:null, teacherSigImg:null };

  const el = (id)=>document.getElementById(id);

  function readFileAsDataURL(file, cb){
    const r = new FileReader();
    r.onload = ()=>cb(r.result);
    r.readAsDataURL(file);
  }

  function wireImageInput(inputId, thumbRowId, round, onSet){
    const input = el(inputId);
    input.addEventListener('change', ()=>{
      const f = input.files[0];
      if(!f) return;
      readFileAsDataURL(f, (dataUrl)=>{
        onSet(dataUrl);
        const row = el(thumbRowId);
        row.innerHTML = '';
        const img = document.createElement('img');
        img.src = dataUrl;
        img.className = 'thumb' + (round ? ' round' : '');
        const clear = document.createElement('button');
        clear.className = 'clearx';
        clear.type = 'button';
        clear.textContent = 'remove';
        clear.onclick = ()=>{ onSet(null); row.innerHTML=''; input.value=''; };
        row.appendChild(img);
        row.appendChild(clear);
      });
    });
  }

  wireImageInput('logoFile','logoThumbRow', true, (v)=>assets.logo=v);
  wireImageInput('stuSigFile','stuSigThumbRow', false, (v)=>assets.stuSigImg=v);
  wireImageInput('teacherSigFile','teacherSigThumbRow', false, (v)=>assets.teacherSigImg=v);

  function addProblemCard(){
    problemCount++;
    const id = 'p'+problemCount;
    problems[id] = { taskNum:'', name:'', objective:'', source:'', output:'', outputImg:null };

    const wrap = document.createElement('section');
    wrap.className = 'card problem-card';
    wrap.id = 'card_'+id;
    wrap.innerHTML = `
      <button type="button" class="remove-btn" data-id="${id}">✕ remove page</button>
      <h2><span class="num">Exp ${problemCount}</span> Experiment</h2>
      <p class="sub">This becomes its own page in the PDF.</p>
      <div class="grid">
        <div class="field"><label>Task Number</label>
          <input type="text" data-field="taskNum" data-id="${id}" placeholder="Task 1">
        </div>
        <div class="field"><label>Experiment Name</label>
          <input type="text" data-field="name" data-id="${id}" placeholder="Write a program to display the equation of a line...">
        </div>
        <div class="field full"><label>Objective</label>
          <textarea class="code" data-field="objective" data-id="${id}" placeholder="The objective of this experiment is to..."></textarea>
        </div>
        <div class="field full"><label>Source Code</label>
          <textarea class="code" data-field="source" data-id="${id}" placeholder="#include <stdio.h>

int main() {
  ...
  return 0;
}"></textarea>
        </div>
        <div class="field full">
          <label>Output</label>
          <textarea class="output" data-field="output" data-id="${id}" placeholder="Type the console output here (optional if you upload a screenshot below)"></textarea>
          <label class="filebtn" style="margin-top:8px;width:fit-content;">📎 or upload an output screenshot
            <input type="file" accept="image/*" data-outimg="${id}">
          </label>
          <div class="thumb-row" id="outThumb_${id}"></div>
        </div>
      </div>
    `;
    el('problemsContainer').appendChild(wrap);

    wrap.querySelectorAll('[data-field]').forEach(inp=>{
      inp.addEventListener('input', ()=>{
        problems[inp.dataset.id][inp.dataset.field] = inp.value;
      });
    });
    wrap.querySelector(`[data-outimg="${id}"]`).addEventListener('change', function(){
      const f = this.files[0]; if(!f) return;
      readFileAsDataURL(f, (dataUrl)=>{
        problems[id].outputImg = dataUrl;
        const row = el('outThumb_'+id); row.innerHTML='';
        const img = document.createElement('img'); img.src=dataUrl; img.className='thumb';
        const clear = document.createElement('button'); clear.className='clearx'; clear.type='button'; clear.textContent='remove';
        clear.onclick=()=>{problems[id].outputImg=null; row.innerHTML=''; this.value='';};
        row.appendChild(img); row.appendChild(clear);
      });
    });

    wrap.querySelector('.remove-btn').addEventListener('click', ()=>{
      delete problems[id];
      wrap.remove();
      renumber();
    });

    wrap.scrollIntoView({behavior:'smooth', block:'center'});
  }

  function renumber(){
    const cards = document.querySelectorAll('.problem-card');
    let n = 0;
    cards.forEach(c=>{
      n++;
      c.querySelector('h2 .num').textContent = 'Exp '+n;
    });
  }

  el('addPageBtn').addEventListener('click', addProblemCard);
  addProblemCard(); // start with one problem page by default

  // ---------------- PDF GENERATION ----------------
  function esc(s){
    return (s||'').replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;');
  }

  function buildCoverPageEl(){
    const div = document.createElement('div');
    div.className = 'page';
    const logo = assets.logo
      ? `<img class="p-seal" src="${assets.logo}">`
      : `<div style="width:110px;height:110px;border-radius:50%;border:2px dashed #B8912B;margin:0 auto 18px;"></div>`;

    const sigCell = (imgVal, textVal)=>{
      if(imgVal) return `<img class="p-sig-img" src="${imgVal}">`;
      if(textVal) return `<span class="p-sig-text">${esc(textVal)}</span>`;
      return '';
    };

    const rows = [
      ['1','Name', esc(el('stuName').value)],
      ['2','Student ID', esc(el('stuId').value)],
      ['3','Batch', esc(el('stuBatch').value)],
      ['4','Email ID', esc(el('stuEmail').value)],
      ['5','Date of Submission', esc(el('subDate').value)],
      ['6','Contact No', esc(el('stuContact').value)],
      ['7','Signature of Student', sigCell(assets.stuSigImg, el('stuSigText').value)],
      ['8','Marks Obtained', esc(el('marks').value)],
      ['9','Course Teacher', esc(el('teacherName').value)],
      ['10','Signature of Teacher', sigCell(assets.teacherSigImg, null)],
    ];

    div.innerHTML = `
      ${logo}
      <p class="p-university">${esc(el('uniName').value || 'University Name')}</p>
      <p class="p-dept">${esc(el('uniDept').value)}</p>
      <p class="p-titlebox">TITLE OF THE LAB REPORT</p>
      <div class="p-assign-box">${esc(el('assignTitle').value || 'Lab Report')}</div>
      <div class="p-coursebox">
        Course Code: ${esc(el('courseCode').value)}<br>
        Course Title: ${esc(el('courseTitle').value)}
        ${el('term').value ? '<br>'+esc(el('term').value) : ''}
      </div>
      <table class="info-table">
        ${rows.map(r=>`<tr><td class="idx">${r[0]}.</td><td class="label">${r[1]}</td><td class="colon">:</td><td>${r[2]||''}</td></tr>`).join('')}
      </table>
    `;
    return div;
  }

  function buildProblemPageEl(p, index, total){
    const div = document.createElement('div');
    div.className = 'page';
    const outputBlock = p.outputImg
      ? `<img class="flow-img" src="${p.outputImg}" style="border-radius:3px;">`
      : `<div class="output-box">${esc(p.output) || ' '}</div>`;
    const taskLabel = p.taskNum ? esc(p.taskNum) + ': ' : '';

    div.innerHTML = `
      <p class="q-title">${taskLabel}${esc(p.name) || 'Untitled Experiment'}</p>
      <p class="q-sect-label">Objective:</p>
      <div class="pseudo-box">${esc(p.objective) || ' '}</div>
      <p class="q-sect-label">Source Code:</p>
      <div class="code-box">${esc(p.source) || ' '}</div>
      <p class="q-sect-label">Output:</p>
      ${outputBlock}
      <div class="foot">Page ${index+2} of ${total+1}</div>
    `;
    return div;
  }

  el('generateBtn').addEventListener('click', async ()=>{
    const genBtn = el('generateBtn');
    const status = el('statusLine');
    const printArea = el('printArea');
    const problemList = Object.values(problems);

    genBtn.disabled = true;
    el('downloadWrap').classList.remove('show');
    status.textContent = 'Rendering page 1 of ' + (problemList.length+1) + '…';

    const { jsPDF } = window.jspdf;
    let pdf = null;
    const mmPerPx = 210 / 794; // A4 width in mm / render width in px

    async function captureAndAdd(pageEl, isFirst){
      printArea.innerHTML = '';
      printArea.appendChild(pageEl);
      // let images inside settle
      await new Promise(r=>setTimeout(r, 60));
      const canvas = await html2canvas(pageEl, {scale:2, useCORS:true, backgroundColor:'#ffffff'});
      const imgData = canvas.toDataURL('image/jpeg', 0.92);
      const wMM = 210;
      const hMM = canvas.height * mmPerPx / 2; // divide by scale factor used above (2)
      if(isFirst){
        pdf = new jsPDF({unit:'mm', format:[wMM, hMM]});
      } else {
        pdf.addPage([wMM, hMM]);
      }
      pdf.addImage(imgData, 'JPEG', 0, 0, wMM, hMM);
      printArea.innerHTML = '';
    }

    try{
      await captureAndAdd(buildCoverPageEl(), true);
      for(let i=0;i<problemList.length;i++){
        status.textContent = 'Rendering page ' + (i+2) + ' of ' + (problemList.length+1) + '…';
        await captureAndAdd(buildProblemPageEl(problemList[i], i, problemList.length), false);
      }
      status.textContent = 'Done — your PDF is ready.';
      const blobUrl = pdf.output('bloburl');
      const link = el('downloadLink');
      link.href = blobUrl;
      const fname = (el('stuName').value || 'lab_report').trim().replace(/\s+/g,'_');
      link.setAttribute('download', fname + '.pdf');
      el('downloadWrap').classList.add('show');
    } catch(err){
      console.error(err);
      status.textContent = 'Something went wrong while rendering — please try again.';
    } finally {
      genBtn.disabled = false;
    }
  });
})();
</script>
</body>
</html>

```
