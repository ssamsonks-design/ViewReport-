# ViewReport

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PUMA ENERGY PNG - Site Action Close-Out Report</title>
<style>
*{box-sizing:border-box} body{font-family:Arial,sans-serif;margin:0;background:#eef2f7}
header{background:#c8102e;color:#fff;padding:14px 16px;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:10px;position:sticky;top:0;z-index:10}
header b{font-size:20px} header b span{color:#ffcc00}
.topbtn{background:#fff;border:none;padding:9px 14px;border-radius:20px;font-weight:bold;cursor:pointer}
.wrap{max-width:900px;margin:auto;padding:14px}
.box{background:#fff;padding:16px;border-radius:12px;margin-bottom:14px;box-shadow:0 1px 5px rgba(0,0,0,.08)}
h2{margin:0 0 8px} h3{margin:16px 0 6px;border-bottom:2px solid #c8102e;padding-bottom:4px}
label{font-size:12px;font-weight:bold;display:block;margin:10px 0 3px} input,select,textarea{width:100%;padding:11px;border:1px solid #ccc;border-radius:8px;font-size:14px}
input[readonly]{background:#f1f5f9;color:#111;font-weight:bold;border:2px solid #c8102e}
.row{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.row3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:10px}
.btn{padding:13px;border:none;border-radius:8px;font-weight:bold;cursor:pointer;font-size:15px} .green{background:#16a34a;color:#fff} .blue{background:#2563eb;color:#fff} .dark{background:#111;color:#fff} .yellow{background:#ffcc00} .red{background:#c8102e;color:#fff}
.badge{padding:4px 10px;border-radius:20px;font-size:12px;font-weight:bold} .open{background:#fee2e2;color:#991b1b} .closed{background:#dcfce7;color:#166534} .progress{background:#fef9c3;color:#854d0e}
.report{border:1px solid #ddd;border-radius:10px;padding:12px;margin-bottom:10px}
.report img{width:100%;max-height:220px;object-fit:cover;border-radius:8px;margin-top:8px}
.preview{border:2px solid #111;padding:16px;border-radius:8px;background:#fff}
.auto-note{background:#fef9c3;border:1px solid #facc15;padding:8px 10px;border-radius:8px;font-size:12px;font-weight:bold}
/* PHOTO SLOTS */
.photo-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:10px}
.photo-slot{border:2px dashed #c8102e;border-radius:12px;padding:10px;text-align:center;background:#fff7f7;position:relative}
.photo-slot img{width:100%;max-height:180px;object-fit:cover;border-radius:8px;display:none;margin-top:8px}
.photo-slot .cap{font-size:12px;font-weight:bold;color:#c8102e}
.photo-slot input{margin-top:8px}
.remove-photo{position:absolute;top:6px;right:6px;background:#c8102e;color:#fff;border:none;border-radius:50%;width:28px;height:28px;font-weight:bold;cursor:pointer;display:none}
.add-photo-btn{width:100%;padding:14px;border:2px dashed #16a34a;background:#f0fdf4;color:#166534;border-radius:12px;font-weight:bold;font-size:16px;cursor:pointer;margin-top:10px}
.photo-count{font-size:12px;color:#666;margin-top:6px}
@media(max-width:700px){.row,.row3,.photo-grid{grid-template-columns:1fr}}
@media print{ header,.noPrint{display:none!important} body{background:#fff} .wrap{max-width:100%} }
</style>
</head>
<body>
<header><div><b>PUMA <span>ENERGY PNG</span></b><br><small>Site Action Close-Out Report</small></div>
<div><button class="topbtn" onclick="showTab('form')">+ New Report</button> <button class="topbtn" onclick="showTab('list')">📋 All Reports (<span id="count">0</span>)</button> <button class="topbtn" onclick="window.print()">🖨️ Print</button></div>
</header>

<div class="wrap">
<div id="formTab">
<div class="box">
<h2>📝 Site Action Close-Out Report</h2>
<p style="color:#666;font-size:13px">PUMA ENERGY PNG LIMITED — Numbers auto-generated, just fill onsite.</p>
<div class="auto-note">🔢 AUTO NUMBERING ON — Close-Out & NCR numbers are generated automatically.</div>

<div class="row3">
<div><label>Closeout No (Auto)</label><input id="closeNo" readonly></div>
<div><label>NCR / Action No (Auto)</label><input id="ncrNo" readonly></div>
<div><label>Date</label><input id="date" type="date"></div>
</div>

<div class="row">
<div><label>Site Name</label><input id="site" placeholder="e.g. Timbur, Kokopo, Rabaul..."></div>
<div><label>Location</label><input id="loc" placeholder="Kokopo / Rabaul, ENB"></div>
</div>

<div class="row">
<div><label>Company / Client</label><input id="client" value="PUMA ENERGY PNG LIMITED"></div>
<div><label>Type</label><select id="type"><option>Unsafe Condition</option><option>Unsafe Act</option><option>Equipment Failure</option><option>Maintenance</option><option>Inspection Finding</option><option>Other</option></select></div>
</div>

<div class="row">
<div><label>Reported By</label><input id="reportedBy" placeholder="Your name"></div>
<div><label>Responsible Person</label><input id="resp" placeholder="Technician / Supervisor"></div>
</div>

<h3>1. Problem Found</h3>
<textarea id="problem" rows="3" placeholder="What was wrong? e.g. Damaged fuel hose leaking at dispensing point..."></textarea>

<h3>2. Immediate Action Taken</h3>
<textarea id="immediate" rows="3" placeholder="What did you do immediately? Work stopped, area barricaded, fuel isolated..."></textarea>

<h3>3. Root Cause</h3>
<select id="root"><option>Equipment failure / Wear and tear</option><option>No checklist followed</option><option>Lack of inspection</option><option>Human error</option><option>Poor maintenance</option><option>Other</option></select>
<textarea id="rootDetail" rows="2" placeholder="Explain root cause..."></textarea>

<h3>4. Corrective Action Taken</h3>
<textarea id="corrective" rows="4" placeholder="- Old hose removed and replaced...&#10;- Earthing repaired and tested...&#10;- Toolbox talk done..."></textarea>

<h3>5. Verification</h3>
<textarea id="verify" rows="2" placeholder="I inspected site on... Hose replaced, no leak, area clean..."></textarea>

<div class="row">
<div><label>Status</label><select id="status"><option>OPEN</option><option>IN PROGRESS</option><option selected>CLOSED</option></select></div>
<div><label>Date Closed</label><input id="closedDate" type="date"></div>
</div>

<h3>6. Evidence - Before / After Photos</h3>
<p style="font-size:13px;color:#666;margin:0">Tap 📷 to take photo with camera, or tap ➕ to add more slots. E.g. Photo 1 = Before, Photo 2 = After.</p>

<div id="photoGrid" class="photo-grid"></div>
<button type="button" class="add-photo-btn" onclick="addPhotoSlot()">➕ Add Another Photo</button>
<div id="photoCount" class="photo-count">Photos added: 0</div>

<h3>7. Sign-Off</h3>
<div class="row">
<div><label>Technician Name</label><input id="techName" placeholder="Name"><label>Signature (Type Name)</label><input id="techSig" placeholder="Sign here - type name"></div>
<div><label>Supervisor / HSE Name</label><input id="supName" placeholder="Name"><label>Signature (Type Name)</label><input id="supSig" placeholder="Sign here - type name"></div>
</div>

<div style="display:flex;gap:8px;margin-top:16px;flex-wrap:wrap">
<button class="btn green" style="flex:1" onclick="saveReport()">✅ Save & Close Report</button>
<button class="btn blue" onclick="previewReport()">👁️ Preview</button>
<button class="btn yellow" onclick="clearForm()">Clear</button>
</div>
<div id="msg"></div>
</div>

<div id="previewBox" class="box" style="display:none"></div>
</div>

<div id="listTab" style="display:none">
<div class="box">
<h2>📋 All Close-Out Reports</h2>
<input id="search" placeholder="Search by site, NCR, closeout no..." oninput="renderList()" style="margin-bottom:12px">
<div id="list"></div>
<button class="btn red" onclick="clearAll()">🗑️ Delete All Reports</button>
</div>
</div>
</div>

<script>
let reports = JSON.parse(localStorage.getItem('puma_reports')||'[]');
let photos = []; // Array of photo data URLs, one per slot
let photoSlotCount = 0;
document.getElementById('date').valueAsDate = new Date();
document.getElementById('closedDate').valueAsDate = new Date();

// ===== AUTO NUMBER GENERATION =====
function getCounters(){
  let c = JSON.parse(localStorage.getItem('puma_counters')||'null');
  if(!c){ c = { ac: reports.length, ncr: reports.length, year: new Date().getFullYear() }; }
  if(c.year !== new Date().getFullYear()){ c = { ac:0, ncr:0, year:new Date().getFullYear() }; }
  return c;
}
function pad(n){ return String(n).padStart(3,'0'); }
function generateNextNumbers(){
  const c = getCounters(); const year = new Date().getFullYear();
  document.getElementById('closeNo').value = 'AC-' + year + '-' + pad(c.ac + 1);
  document.getElementById('ncrNo').value = 'NCR-' + year + '-' + pad(c.ncr + 1);
}
function commitNumbers(){
  let c = getCounters(); c.ac += 1; c.ncr += 1; c.year = new Date().getFullYear();
  localStorage.setItem('puma_counters', JSON.stringify(c));
}
generateNextNumbers();

// ===== MULTI PHOTO SLOTS WITH + BUTTON =====
function updatePhotoCount(){
  const filled = photos.filter(p=>p).length;
  document.getElementById('photoCount').textContent = 'Photos added: ' + filled + ' / ' + photoSlotCount + ' slots';
}
function addPhotoSlot(){
  photoSlotCount++;
  const idx = photoSlotCount - 1;
  photos[idx] = '';
  const grid = document.getElementById('photoGrid');
  const div = document.createElement('div');
  div.className = 'photo-slot';
  div.id = 'slot-' + idx;
  div.innerHTML = `
    <button type="button" class="remove-photo" id="remove-${idx}" onclick="removePhotoSlot(${idx})">✕</button>
    <div class="cap">📷 Photo ${photoSlotCount} <span id="label-${idx}">${idx===0?'— Before':idx===1?'— After':''}</span></div>
    <input type="file" accept="image/*" capture="environment" onchange="onPhotoPick(event, ${idx})">
    <div style="font-size:11px;color:#666">Tap above to take photo / upload</div>
    <img id="preview-${idx}">
    <input type="text" placeholder="Caption e.g. Before - Leaking hose" id="caption-${idx}" style="margin-top:8px" oninput="updateCaption(${idx}, this.value)">
  `;
  grid.appendChild(div);
  updatePhotoCount();
  // Renumber labels if needed
  refreshSlotLabels();
}
function refreshSlotLabels(){
  // Keep first 2 labels as Before / After, rest blank
  for(let i=0;i<photoSlotCount;i++){
    const el=document.getElementById('label-'+i); if(!el) continue;
    el.textContent = i===0?'— Before':i===1?'— After':'';
  }
}
function onPhotoPick(e, idx){
  const f=e.target.files[0]; if(!f) return;
  const r=new FileReader();
  r.onload=()=>{ photos[idx]=r.result; const im=document.getElementById('preview-'+idx); im.src=r.result; im.style.display='block'; document.getElementById('remove-'+idx).style.display='block'; updatePhotoCount(); };
  r.readAsDataURL(f);
}
function removePhotoSlot(idx){
  const el=document.getElementById('slot-'+idx); if(el) el.remove();
  photos[idx]=null; // keep index, will be filtered on save
  updatePhotoCount();
}
function updateCaption(idx, val){
  // captions stored in dataset
  const slot=document.getElementById('slot-'+idx); if(slot) slot.dataset.caption=val;
}
function getCaptions(){
  let caps=[];
  for(let i=0;i<photoSlotCount;i++){
    const slot=document.getElementById('slot-'+i);
    caps.push(slot && slot.dataset.caption ? slot.dataset.caption : (i===0?'Before':i===1?'After':'Photo '+(i+1)));
  }
  return caps;
}
function resetPhotoSlots(){
  document.getElementById('photoGrid').innerHTML='';
  photos=[]; photoSlotCount=0;
  addPhotoSlot(); // start with 1 slot again
}
// Start with 1 slot
addPhotoSlot();

function showTab(t){
  document.getElementById('formTab').style.display = t==='form'?'block':'none';
  document.getElementById('listTab').style.display = t==='list'?'block':'none';
  if(t==='list') renderList(); window.scrollTo(0,0);
}
function saveReport(){
  const cleanPhotos = [];
  const caps = getCaptions();
  for(let i=0;i<photos.length;i++){ if(photos[i]) cleanPhotos.push({src:photos[i], caption:caps[i]||''}); }
  const r = {
    id: Date.now(),
    closeNo: document.getElementById('closeNo').value,
    ncrNo: document.getElementById('ncrNo').value,
    date: document.getElementById('date').value,
    site: document.getElementById('site').value,
    loc: document.getElementById('loc').value,
    client: document.getElementById('client').value,
    type: document.getElementById('type').value,
    reportedBy: document.getElementById('reportedBy').value,
    resp: document.getElementById('resp').value,
    problem: document.getElementById('problem').value,
    immediate: document.getElementById('immediate').value,
    root: document.getElementById('root').value,
    rootDetail: document.getElementById('rootDetail').value,
    corrective: document.getElementById('corrective').value,
    verify: document.getElementById('verify').value,
    status: document.getElementById('status').value,
    closedDate: document.getElementById('closedDate').value,
    photos: cleanPhotos,
    photo: cleanPhotos.length?cleanPhotos[0].src:'', // backwards compatible
    techName: document.getElementById('techName').value,
    techSig: document.getElementById('techSig').value,
    supName: document.getElementById('supName').value,
    supSig: document.getElementById('supSig').value,
  };
  if(!r.site || !r.problem){ document.getElementById('msg').innerHTML='<p style="color:red">Enter Site Name and Problem Found</p>'; return; }
  reports.unshift(r); localStorage.setItem('puma_reports', JSON.stringify(reports));
  commitNumbers();
  document.getElementById('msg').innerHTML='<p style="color:green">✅ Report Saved! '+r.closeNo+' | '+r.ncrNo+' | '+cleanPhotos.length+' photo(s)</p>';
  document.getElementById('site').value=''; document.getElementById('problem').value=''; document.getElementById('immediate').value=''; document.getElementById('corrective').value=''; document.getElementById('verify').value='';
  resetPhotoSlots();
  generateNextNumbers();
  renderList(); setTimeout(()=>showTab('list'),700);
}
function renderList(){
  const q=(document.getElementById('search')?.value||'').toLowerCase();
  document.getElementById('count').textContent = reports.length;
  let list = reports.filter(r=> (r.site+r.ncrNo+r.closeNo+r.client).toLowerCase().includes(q));
  document.getElementById('list').innerHTML = list.map(r=>{
    const imgs = r.photos ? r.photos : (r.photo?[{src:r.photo,caption:''}]:[]);
    return `<div class="report">
  <b>${r.closeNo}</b> | ${r.ncrNo} | <span class="badge ${r.status==='CLOSED'?'closed':r.status==='OPEN'?'open':'progress'}">${r.status}</span><br>
  <b>Site:</b> ${r.site} - ${r.loc}<br><b>Date:</b> ${r.date} | <b>Type:</b> ${r.type}<br>
  <b>Problem:</b> ${r.problem}<br>
  <b>Corrective:</b> ${r.corrective}<br>
  ${imgs.map(p=>`<img src="${p.src}"><div style="font-size:11px;color:#666">${p.caption||''}</div>`).join('')}
  <div style="display:flex;gap:8px;margin-top:8px"><button class="btn blue" style="padding:8px 12px" onclick="viewReport(${r.id})">View / Print</button><button class="btn red" style="padding:8px 12px" onclick="deleteReport(${r.id})">Delete</button></div>
  </div>`}).join('') || '<p>No reports yet. Create one.</p>';
}
function viewReport(id){
  const r=reports.find(x=>x.id===id); if(!r) return;
  const imgs = r.photos ? r.photos : (r.photo?[{src:r.photo,caption:''}]:[]);
  const html=`<div class="preview"><div style="text-align:center"><div style="color:#c8102e;font-size:26px;font-weight:bold">PUMA <span style="color:#111">ENERGY PNG</span></div><div style="font-size:12px;letter-spacing:2px">PUMA ENERGY PNG LIMITED</div></div><h3 style="text-align:center">ACTION CLOSE-OUT REPORT</h3>
  <table style="width:100%;font-size:14px"><tr><td><b>Closeout No:</b> ${r.closeNo}</td><td><b>NCR No:</b> ${r.ncrNo}</td></tr><tr><td><b>Date:</b> ${r.date}</td><td><b>Date Closed:</b> ${r.closedDate}</td></tr><tr><td><b>Site:</b> ${r.site}</td><td><b>Location:</b> ${r.loc}</td></tr><tr><td><b>Type:</b> ${r.type}</td><td><b>Status:</b> ${r.status}</td></tr></table>
  <h3>1. Problem Found</h3><p>${r.problem}</p><h3>2. Immediate Action</h3><p>${r.immediate}</p><h3>3. Root Cause</h3><p>${r.root} - ${r.rootDetail}</p><h3>4. Corrective Action</h3><p style="white-space:pre-line">${r.corrective}</p><h3>5. Verification</h3><p>${r.verify}</p><h3>6. Evidence Photos (${imgs.length})</h3>${imgs.map(p=>`<div style="margin-bottom:10px"><img src="${p.src}" style="width:100%;max-height:300px;object-fit:cover"><div style="font-size:12px">${p.caption||''}</div></div>`).join('') || 'No photo'}
  <h3>Sign-Off</h3><p>Technician: ${r.techName} - <i>${r.techSig}</i><br>Supervisor / HSE: ${r.supName} - <i>${r.supSig}</i></p>
  <button class="btn dark noPrint" onclick="window.print()">🖨️ Print This Report</button></div>`;
  document.getElementById('previewBox').innerHTML=html; document.getElementById('previewBox').style.display='block'; showTab('form'); window.scrollTo(0,document.getElementById('previewBox').offsetTop);
}
function previewReport(){
  const cleanPhotos=[]; const caps=getCaptions();
  for(let i=0;i<photos.length;i++){ if(photos[i]) cleanPhotos.push({src:photos[i], caption:caps[i]||''}); }
  const temp = {closeNo:document.getElementById('closeNo').value, ncrNo:document.getElementById('ncrNo').value, date:document.getElementById('date').value, site:document.getElementById('site').value, loc:document.getElementById('loc').value, client:document.getElementById('client').value, type:document.getElementById('type').value, problem:document.getElementById('problem').value, immediate:document.getElementById('immediate').value, root:document.getElementById('root').value, rootDetail:document.getElementById('rootDetail').value, corrective:document.getElementById('corrective').value, verify:document.getElementById('verify').value, status:document.getElementById('status').value, closedDate:document.getElementById('closedDate').value, photos:cleanPhotos, photo:cleanPhotos.length?cleanPhotos[0].src:'', techName:document.getElementById('techName').value, techSig:document.getElementById('techSig').value, supName:document.getElementById('supName').value, supSig:document.getElementById('supSig').value};
  reports.push(temp); viewReport(temp.id||Date.now()); reports.pop();
}
function deleteReport(id){ if(!confirm('Delete this report?')) return; reports=reports.filter(x=>x.id!==id); localStorage.setItem('puma_reports',JSON.stringify(reports)); renderList(); }
function clearAll(){ if(!confirm('Delete ALL reports? This will also reset numbers.')) return; reports=[]; localStorage.removeItem('puma_reports'); localStorage.removeItem('puma_counters'); renderList(); generateNextNumbers(); }
function clearForm(){ document.querySelectorAll('input[type=text], textarea').forEach(e=>e.value=''); document.getElementById('msg').innerHTML=''; generateNextNumbers(); resetPhotoSlots(); }
renderList();
</script>
</body>
</html>
