<!doctype html>
<html lang="id">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1"/>
<title>M-PUSH — Aplikasi Simulasi Kredit (Final)</title>
<style>
:root{
  --mandiri-blue:#002855;
  --mandiri-yellow:#ffcc00;
  --muted:#6b7a90;
  --bg:#f4f7fb;
}
*{box-sizing:border-box}
html,body{height:100%;margin:0;font-family:Inter, "Segoe UI", Roboto, Arial, sans-serif;background:var(--bg);color:var(--mandiri-blue)}
.app{min-height:100%;display:flex;flex-direction:column}
header{background:linear-gradient(90deg,var(--mandiri-blue),#0049b8);color:white;padding:14px 22px;display:flex;align-items:center;gap:12px}
header .title{font-weight:800;font-size:20px}
header .slogan{font-size:13px;opacity:0.95;color:#f0f6ff}
main{flex:1;display:flex;align-items:center;justify-content:center;padding:20px}
.card{width:100%;max-width:1200px;background:white;border-radius:12px;box-shadow:0 12px 30px rgba(2,20,60,0.08);padding:24px;position:relative;min-height:520px}
.center{text-align:center}
h1{margin:0;font-size:32px}
h2{margin:6px 0 12px;color:var(--mandiri-blue)}
.muted{color:var(--muted);font-size:14px}
.btn{display:inline-block;padding:12px 18px;border-radius:10px;border:0;cursor:pointer;font-weight:800;font-size:15px}
.btn-primary{background:var(--mandiri-blue);color:#fff}
.btn-yellow{background:var(--mandiri-yellow);color:var(--mandiri-blue)}
.btn-ghost{background:#fff;color:var(--mandiri-blue);border:2px solid #e6f0ff}
.btn-block{display:block;width:100%;text-align:center}
.row{display:flex;gap:14px;align-items:center}
.col{flex:1}
label{display:block;font-weight:700;margin-top:10px;color:var(--mandiri-blue);font-size:15px}
input,select,textarea{width:100%;padding:10px 12px;border-radius:8px;border:1px solid #dfeefb;margin-top:6px;font-size:15px}
textarea{min-height:100px}
nav.back{position:absolute;left:20px;top:16px}
nav.back button{background:transparent;color:white;border:0;font-weight:700;cursor:pointer;padding:6px 10px;border-radius:8px;display:flex;gap:8px;align-items:center}
.page{display:none}
.page.active{display:block}
.result-box{background:#f7fbff;border:1px solid #e6f6ff;padding:12px;border-radius:8px;margin-top:12px}
.table{width:100%;border-collapse:collapse;margin-top:8px}
.table th,.table td{padding:8px;border-bottom:1px solid #eef6ff;text-align:right}
.table th{text-align:left;color:var(--mandiri-blue)}
.footer{ text-align:center;padding:12px;font-size:13px;color:#555}
.note{font-size:13px;color:#375a7f;background:#fff8e0;border-left:4px solid var(--mandiri-yellow);padding:8px;border-radius:6px}
@media(min-width:1000px){
  .card{padding:36px;min-height:640px}
  h1{font-size:40px}
  .btn{font-size:16px;padding:14px 20px}
}
</style>
</head>
<body>
<div class="app">
  <header>
    <div style="flex:1">
      <div class="title">M-PUSH</div>
      <div class="slogan">Jelajahi Solusi Finansial Tanpa Batas dalam satu genggaman bersama Mandiri</div>
    </div>
    <div style="background:var(--mandiri-yellow);color:var(--mandiri-blue);padding:8px 12px;border-radius:8px;font-weight:800">Made by Mandiri Area Solo</div>
  </header>

  <main>
    <div class="card">
      <nav class="back" id="navBack" style="display:none">
        <button onclick="navigateBack()" title="Kembali">◀ Kembali</button>
      </nav>

      <!-- PAGE 1: welcome -->
      <section id="page-welcome" class="page active center">
        <h1>Selamat Datang di <span style="color:var(--mandiri-yellow)">M-PUSH</span></h1>
        <p class="muted">Solusi Transaksi Digital Terpercaya Mandiri</p>
        <div style="height:20px"></div>
        <button class="btn btn-yellow btn-block" onclick="goTo('page-status')">Mulai</button>
      </section>

      <!-- PAGE 2: status selection -->
      <section id="page-status" class="page">
        <h2>Pilih Status Nasabah</h2>
        <p class="muted">Pilih status untuk menentukan aturan bunga KPR.</p>
        <div style="height:10px"></div>
        <div class="row">
          <button id="btnPeg" class="btn btn-primary btn-block" onclick="chooseStatus('pegawai')">Pegawai</button>
          <button id="btnNon" class="btn btn-ghost btn-block" onclick="chooseStatus('non')">Non Pegawai</button>
        </div>
        <div style="height:14px"></div>
        <div class="row">
          <button class="btn btn-ghost" onclick="goTo('page-welcome')">Kembali</button>
          <button class="btn btn-yellow" onclick="nextFromStatus()">Lanjut</button>
        </div>
      </section>

      <!-- PAGE 3: data diri -->
      <section id="page-data" class="page">
        <h2>Data Diri Nasabah (Wajib)</h2>
        <div class="row" style="align-items:flex-start">
          <div class="col">
            <label>Nama Lengkap</label><input id="nama">
            <label>Tanggal Lahir</label><input id="tgll" type="date">
            <label>Alamat</label><textarea id="alamat"></textarea>
          </div>
          <div class="col">
            <label>Gaji / Penghasilan (Rp)</label><input id="gaji" type="number" placeholder="Per bulan">
            <label>Nomor yang dapat dihubungi</label><input id="hp" placeholder="08xxxxxxxxxx">
            <label>Catatan (opsional)</label><input id="note">
          </div>
        </div>
        <div style="height:12px"></div>
        <div class="row">
          <button class="btn btn-ghost" onclick="goTo('page-status')">Kembali</button>
          <button class="btn btn-primary" onclick="nextFromData()">Lanjut</button>
        </div>
      </section>

      <!-- PAGE 4: product selection -->
      <section id="page-products" class="page">
        <h2>Pilih Produk</h2>
        <p class="muted">Pilih produk yang ingin diajukan.</p>
        <div style="height:12px"></div>
        <div style="display:flex;gap:12px">
          <button class="btn btn-ghost btn-block" onclick="goTo('page-kmk')">KMK / KI</button>
          <button class="btn btn-primary btn-block" onclick="goTo('page-kpr')">KPR</button>
          <button class="btn btn-yellow btn-block" onclick="goTo('page-kk')">Kartu Kredit / KSM</button>
        </div>
        <div style="height:12px"></div>
        <div class="row"><button class="btn btn-ghost" onclick="goTo('page-data')">Kembali</button></div>
      </section>

      <!-- PAGE KMK -->
      <section id="page-kmk" class="page">
        <h2>KMK / KI — Simulasi</h2>
        <p class="muted">Kredit Modal Kerja / Kredit Investasi — estimasi angsuran</p>
        <div style="height:8px"></div>
        <div class="row">
          <div class="col">
            <label>Cabang</label><select id="kmk_cabang"></select>
            <label>Nilai Permohonan (Rp)</label><input id="kmk_value" type="number" placeholder="500000000">
            <label>Tenor (tahun)</label><input id="kmk_tenor" type="number" placeholder="1">
          </div>
          <div class="col">
            <label>Jenis Usaha</label>
            <select id="kmk_jenis" onchange="toggleKmkOther(this.value)">
              <option>Developer</option><option>Dapur MBG</option><option>Makanan dan Minuman</option>
              <option value="lainnya">Lainnya</option>
            </select>
            <input id="kmk_jenis_other" placeholder="Sebutkan jenis usaha" style="display:none;margin-top:8px">
            <label>Asumsi Bunga (tahun) — default 11% (bisa diubah)</label>
            <input id="kmk_rate" type="number" value="11">
          </div>
        </div>
        <div style="height:12px"></div>
        <div class="row">
          <button class="btn btn-ghost" onclick="goTo('page-products')">Kembali</button>
          <button class="btn btn-primary" onclick="hitungKMK()">Hitung Simulasi</button>
        </div>

        <div id="kmk_result" class="result-box" style="display:none"></div>
      </section>

      <!-- PAGE KPR -->
      <section id="page-kpr" class="page">
        <h2>KPR — Simulasi</h2>
        <p class="muted">Semua produk KPR tersedia. Ketentuan tenor minimal berlaku per produk.</p>
        <div style="height:8px"></div>
        <div class="row">
          <div class="col">
            <label>Produk KPR</label>
            <select id="kpr_produk" onchange="onKprSelect(this.value)">
              <option value="">-- pilih produk --</option>
              <option value="2.75|3|15">Primary 2.75% fix 3y (min tenor 15y)</option>
              <option value="3.75|5|15">Primary 3.75% fix 5y (min tenor 15y)</option>
              <option value="6.66|5|10">Primary 6.66% fix 5y (min tenor 10y)</option>
              <option value="7.50|10|18">Primary 7.5% fix 10y (min tenor 18y)</option>
              <option value="6.66s|5|10">Secondary 6.66% fix 5y (min tenor 10y)</option>
              <option value="8.55|3|12">Secondary 8.55% fix 3y (min tenor 12y)</option>
              <option value="6.50m|3|7">Multiguna 6.50% fix 3y (min tenor 7y)</option>
              <option value="7.25m|3|5">Multiguna 7.25% fix 3y (min tenor 5y)</option>
              <option value="9.25m|10|10">Multiguna 9.25% fix 10y (min tenor 10y)</option>
            </select>

            <label>Harga Properti (Rp)</label><input id="kpr_harga" type="number" placeholder="500000000">
            <label>Uang Muka (Rp)</label><input id="kpr_dp" type="number" placeholder="100000000">
            <label>Tenor (tahun)</label><input id="kpr_tenor" type="number" placeholder="15">
          </div>

          <div class="col">
            <label>Status Nasabah (di KPR)</label>
            <select id="kpr_status_select" onchange="onKprStatusChange(this.value)">
              <option value="">-- pilih --</option>
              <option value="pegawai">Pegawai</option>
              <option value="non">Non Pegawai</option>
            </select>

            <label>Pilih Cabang (opsional)</label>
            <select id="kpr_cabang"><option value="">(opsional)</option></select>

            <label>Bunga (otomatis)</label>
            <input id="kpr_bunga" readonly>

            <div style="height:8px"></div>
            <div class="muted" id="kpr_note">
              Catatan:<br>
              1. Bunga Pegawai fix 5% sepanjang tenor.<br>
              2. Bunga akan floating ke 13% setelah masa fix berakhir.<br>
              3. Hitungan ini masih berupa estimasi.
            </div>
          </div>
        </div>

        <div style="height:12px"></div>
        <div class="row">
          <button class="btn btn-ghost" onclick="goTo('page-products')">Kembali</button>
          <button class="btn btn-primary" onclick="hitungKPR()">Hitung Simulasi</button>
        </div>

        <div id="kpr_result" class="result-box" style="display:none">
          <div id="kpr_summary"></div>
          <div style="margin-top:12px;display:flex;gap:8px;flex-wrap:wrap">
            <button class="btn btn-yellow" onclick="downloadKPRPdf()">Unduh / Cetak PDF</button>
            <button class="btn btn-ghost" onclick="toggleKprAmort()">Tampilkan Jadwal Angsuran</button>
          </div>
          <div id="kpr_amort" style="display:none;margin-top:12px;max-height:300px;overflow:auto">
            <table class="table" id="kpr_amort_table">
              <thead><tr><th>Bulan</th><th>Pokok</th><th>Bunga</th><th>Angsuran</th><th>Sisa</th></tr></thead>
              <tbody></tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- PAGE KARTU KREDIT -->
      <section id="page-kk" class="page">
        <h2>Kartu Kredit / KSM</h2>
        <p class="muted">Estimasi limit & minat pengajuan kartu.</p>
        <div style="height:8px"></div>
        <div class="row">
          <div class="col">
            <label>Pilih Jenis Kartu</label>
            <select id="kk_jenis" onchange="toggleKkOther(this.value)">
              <option value="">-- pilih --</option>
              <option value="Gold">Mandiri Gold</option>
              <option value="Platinum">Mandiri Platinum</option>
              <option value="Skyz">Mandiri Skyz</option>
              <option value="Signature">Mandiri Signature</option>
              <option value="WorldElite">Mandiri World Elite</option>
              <option value="lainnya">Lainnya</option>
            </select>
            <input id="kk_jenis_other" placeholder="Sebutkan kartu lain" style="display:none;margin-top:8px">
            <label>Apakah tertarik?</label>
            <select id="kk_tertarik"><option value="">-- pilih --</option><option value="ya">Ya</option><option value="tidak">Tidak</option></select>
          </div>
          <div class="col">
            <label>Nama Pemohon</label><input id="kk_nama">
            <label>Nomor HP</label><input id="kk_hp">
            <label>Penghasilan per bulan (Rp)</label><input id="kk_gaji" type="number">
          </div>
        </div>
        <div style="height:12px"></div>
        <div class="row">
          <button class="btn btn-ghost" onclick="goTo('page-products')">Kembali</button>
          <button class="btn btn-primary" onclick="hitungKK()">Simulasikan & Submit</button>
        </div>

        <div id="kk_result" class="result-box" style="display:none"></div>
      </section>

    </div>
  </main>

  <div class="footer">Made by Mandiri Area Solo — M-PUSH</div>
</div>

<script>
/* ---------- state ---------- */
const branches = [
"Solo Sriwedari","Solo Purwotomo","Klaten","Solo Slamet Riyadi","Solo Pasar Klewer","Palur","Boyolali","Solo Baru",
"Solo Adi Sucipto","Delanggu","Karanganyar","Sragen","Kartasura","Sukoharjo","Solo Pasar Legi","Solo Singosaren",
"Wonogiri","Urip Sumoha","Nusukan","Gemolong","Solo UNS","Solo Veteran","Klaten Ps Pedan","Wonogiri Baturet",
"Klaten Prambanan","Sragen Gabungan","Karanganyar Kara","Klaten Jatinom","Boyolali Simo","Cawas","Jatisrono",
"Jambangan","Tawangsari","Sukoharjo Gentan","Sragen Gondang","Wonogiri Purwantoro","Pracimantoro","Ngadirojo",
"Sragen Masaran","Klaten Juwiring"
].sort((a,b)=> a.localeCompare(b,'id'));

let history = ['page-welcome'];
let state = { status:null, data:null, selectedKpr:null, kprResult:null };

function showPage(id, push=true){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  const el=document.getElementById(id); if(el) el.classList.add('active');
  if(push) history.push(id);
  document.getElementById('navBack').style.display = history.length>1 ? 'block' : 'none';
}
function goTo(id){ showPage(id); }
function navigateBack(){ if(history.length>1){ history.pop(); const prev=history[history.length-1]; showPage(prev,false);} }

/* populate branches */
function populateBranches(){ const k1=document.getElementById('kmk_cabang'), k2=document.getElementById('kpr_cabang'); if(k1.options.length<=1) branches.forEach(b=>k1.add(new Option(b,b))); if(k2.options.length<=1) branches.forEach(b=>k2.add(new Option(b,b))); }
populateBranches();

/* status selection */
function chooseStatus(v){
  state.status = v;
  document.getElementById('btnPeg').classList.toggle('btn-primary', v==='pegawai');
  document.getElementById('btnPeg').classList.toggle('btn-ghost', v!=='pegawai');
  document.getElementById('btnNon').classList.toggle('btn-primary', v==='non');
  document.getElementById('btnNon').classList.toggle('btn-ghost', v!=='non');
}
function nextFromStatus(){ if(!state.status){ alert('Pilih status (Pegawai / Non Pegawai)'); return;} goTo('page-data'); }

/* data */
function nextFromData(){
  const nama=document.getElementById('nama').value.trim();
  const tgll=document.getElementById('tgll').value;
  const alamat=document.getElementById('alamat').value.trim();
  const gaji=document.getElementById('gaji').value.trim();
  const hp=document.getElementById('hp').value.trim();
  if(!nama||!tgll||!alamat||!gaji||!hp){ alert('Lengkapi semua data wajib.'); return;}
  state.data = { nama,tgll,alamat,gaji,hp,note:document.getElementById('note').value.trim() };
  // set KPR status select accordingly
  const s=document.getElementById('kpr_status_select'); if(state.status==='pegawai') s.value='pegawai'; else s.value='non';
  document.getElementById('kpr_bunga').value = state.status==='pegawai' ? '5.00% (pegawai)' : '';
  goTo('page-products');
}

/* KMK */
function toggleKmkOther(v){ document.getElementById('kmk_jenis_other').style.display = v==='lainnya' ? 'block':'none'; }
function hitungKMK(){
  const cab=document.getElementById('kmk_cabang').value;
  const nilai=Number(document.getElementById('kmk_value').value)||0;
  const tenor=Number(document.getElementById('kmk_tenor').value)||0;
  const rate=Number(document.getElementById('kmk_rate').value)||11;
  if(!cab){ alert('Pilih cabang.'); return; }
  if(!nilai || tenor<=0){ alert('Isi nilai & tenor valid.'); return; }
  // simple annuity calculation annual rate
  const months=tenor*12;
  const r = rate/100/12;
  const monthly = r===0 ? nilai/months : (nilai*r)/(1-Math.pow(1+r,-months));
  const total = monthly*months;
  const totalInterest = total - nilai;
  const el=document.getElementById('kmk_result');
  el.style.display='block';
  el.innerHTML = `<div style="font-weight:800;color:var(--mandiri-blue)">Hasil Simulasi KMK/KI</div>
    <div>Cabang: <strong>${escapeHtml(cab)}</strong></div>
    <div>Plafon: <strong>Rp ${formatID(nilai)}</strong></div>
    <div>Bunga per tahun (asumsi): <strong>${rate}%</strong></div>
    <div>Tenor: <strong>${tenor} tahun (${months} bulan)</strong></div>
    <div style="margin-top:8px;font-size:18px;color:var(--mandiri-blue)">Angsuran/bulan: Rp ${formatID(Math.round(monthly))}</div>
    <div>Total bunga: Rp ${formatID(Math.round(totalInterest))} — Total bayar: Rp ${formatID(Math.round(total))}</div>
  `;
}

/* KPR logic */
let floatingRate = 13.0;
function onKprSelect(val){
  if(!val){ state.selectedKpr=null; document.getElementById('kpr_bunga').value = state.status==='pegawai' ? '5.00% (pegawai)':''; return; }
  const p=val.split('|'); const rate=parseFloat(p[0])||0; const fixY=parseFloat(p[1])||0; const minT=parseFloat(p[2])||1;
  state.selectedKpr = { rate:rate, fixYears:fixY, minTenor:minT };
  if(state.status==='pegawai'){ document.getElementById('kpr_bunga').value='5.00% (pegawai)'; }
  else{ document.getElementById('kpr_bunga').value = rate.toFixed(2)+'%'; }
}
function onKprStatusChange(val){
  state.status = val==='pegawai' ? 'pegawai' : 'non';
  if(state.status==='pegawai'){ document.getElementById('kpr_bunga').value='5.00% (pegawai)'; }
  else{ if(state.selectedKpr) document.getElementById('kpr_bunga').value = state.selectedKpr.rate.toFixed(2)+'%'; else document.getElementById('kpr_bunga').value=''; }
  document.getElementById('kpr_note').innerHTML = 'Catatan:<br>1. Bunga Pegawai fix 5% sepanjang tenor.<br>2. Bunga akan floating ke 13% setelah masa fix berakhir.<br>3. Hitungan ini masih berupa estimasi.';
}
function hitungKPR(){
  if(!state.selectedKpr){ alert('Pilih produk KPR terlebih dahulu.'); return; }
  const harga=Number(document.getElementById('kpr_harga').value)||0;
  const dp=Number(document.getElementById('kpr_dp').value)||0;
  const tenor=Number(document.getElementById('kpr_tenor').value)||0;
  if(!harga || tenor<=0){ alert('Isi harga properti & tenor valid.'); return; }
  if(tenor < state.selectedKpr.minTenor){ alert('Tenor minimal produk ini: '+state.selectedKpr.minTenor+' tahun'); return; }
  let rateFix = state.selectedKpr.rate;
  let fixYears = state.selectedKpr.fixYears;
  if(state.status==='pegawai'){ rateFix = 5.0; fixYears = tenor; } // per request: pegawai fix sepanjang tenor
  const monthsTotal = Math.round(tenor*12);
  const monthsFix = Math.min(Math.round(fixYears*12), monthsTotal);
  const monthsFloat = monthsTotal - monthsFix;
  const loan = Math.max(0, harga - dp);
  const rFix = rateFix/100/12;
  const rFloat = floatingRate/100/12;
  const schedule=[]; let totalInterest=0, totalPaid=0;
  if(monthsFix===monthsTotal){
    const monthly = rFix===0 ? loan/monthsTotal : (loan*rFix)/(1-Math.pow(1+rFix,-monthsTotal));
    let bal=loan;
    for(let m=1;m<=monthsTotal;m++){
      const interest=bal*rFix; const principal=monthly-interest; bal=Math.max(0,bal-principal);
      schedule.push({month:m,principal,interest,payment:principal+interest,balance:bal});
      totalInterest+=interest; totalPaid+=(principal+interest);
      if(m>600){ schedule.push({ellipsis:true}); break; }
    }
    state.kprResult={loan,monthsTotal,schedule,totalInterest,totalPaid,monthlyRepresentative:schedule[0]?.payment||monthly,note:`FIX ${rateFix}% selama ${monthsFix} bulan (seluruh tenor).`};
  } else {
    const paymentFix = rFix===0 ? loan/monthsTotal : (loan*rFix)/(1-Math.pow(1+rFix,-monthsTotal));
    let bal=loan;
    for(let m=1;m<=monthsFix;m++){
      const interest=bal*rFix; const principal=paymentFix-interest; bal=Math.max(0,bal-principal);
      schedule.push({month:m,principal,interest,payment:principal+interest,balance:bal});
      totalInterest+=interest; totalPaid+=(principal+interest);
    }
    const remainingBalance=bal;
    const paymentFloat = rFloat===0 ? remainingBalance/monthsFloat : (remainingBalance*rFloat)/(1-Math.pow(1+rFloat,-monthsFloat));
    for(let i=1;i<=monthsFloat;i++){
      const interest=bal*rFloat; const principal=paymentFloat-interest; bal=Math.max(0,bal-principal);
      schedule.push({month:monthsFix+i,principal,interest,payment:principal+interest,balance:bal});
      totalInterest+=interest; totalPaid+=(principal+interest);
      if((monthsFix+i)>600){ schedule.push({ellipsis:true}); break; }
    }
    state.kprResult={loan,monthsTotal,schedule,totalInterest,totalPaid,monthlyRepresentative:schedule[0]?.payment||paymentFix,note:`FIX ${rateFix}% selama ${monthsFix} bulan, setelah itu floating ${floatingRate}% untuk sisa tenor.`};
  }
  document.getElementById('kpr_note').innerHTML = 'Catatan:<br>1. Bunga Pegawai fix 5% sepanjang tenor.<br>2. Bunga akan floating ke 13% setelah masa fix berakhir.<br>3. Hitungan ini masih berupa estimasi.';
  renderKprResult();
}
function renderKprResult(){
  const r = state.kprResult; if(!r) return;
  const sum=document.getElementById('kpr_summary');
  sum.innerHTML = `<div style="font-weight:800;color:var(--mandiri-blue)">Hasil Simulasi</div>
    <div>Nama: <strong>${escapeHtml(state.data?.nama||'')}</strong></div>
    <div>Plafon (pinjaman): <strong>Rp ${formatID(r.loan)}</strong></div>
    <div>Bunga total (estimasi): <strong>Rp ${formatID(Math.round(r.totalInterest))}</strong></div>
    <div>Tenor: <strong>${(r.monthsTotal/12)} tahun (${r.monthsTotal} bulan)</strong></div>
    <div style="margin-top:8px;font-size:18px;color:var(--mandiri-blue)">Perkiraan angsuran awal: Rp ${formatID(Math.round(r.monthlyRepresentative))}</div>
    <div style="margin-top:6px">Catatan: ${escapeHtml(r.note)}</div>`;
  const tbody=document.querySelector('#kpr_amort_table tbody'); tbody.innerHTML='';
  r.schedule.forEach(row=>{ if(row.ellipsis){ tbody.innerHTML+=`<tr><td colspan="5" style="text-align:center">...lanjutan disingkat...</td></tr>`; return; } tbody.innerHTML+=`<tr><td style="text-align:left">${row.month}</td><td>Rp ${formatID(Math.round(row.principal))}</td><td>Rp ${formatID(Math.round(row.interest))}</td><td>Rp ${formatID(Math.round(row.payment))}</td><td>Rp ${formatID(Math.round(row.balance))}</td></tr>`; });
  document.getElementById('kpr_result').style.display='block'; document.getElementById('kpr_amort').style.display='none'; showPage('page-kpr', false);
}
function toggleKprAmort(){ const el=document.getElementById('kpr_amort'); el.style.display = el.style.display==='none' ? 'block':'none'; }
function downloadKPRPdf(){
  const r = state.kprResult; if(!r){ alert('Hitung simulasi terlebih dahulu.'); return; }
  const info={ nama: state.data?.nama||'(tidak diisi)', produk: document.getElementById('kpr_produk').selectedOptions[0]?.text||'(tidak diisi)', cabang: document.getElementById('kpr_cabang').value||'(tidak diisi)' };
  let html=`<html><head><meta charset="utf-8"/><title>Simulasi KPR</title><style>body{font-family:Arial,Helvetica,sans-serif;color:#002855;padding:18px}h2{color:#002855}table{width:100%;border-collapse:collapse;margin-top:10px}th,td{padding:8px;border:1px solid #ddd;text-align:right}th{text-align:left;background:#f7faff}.meta div{margin:4px 0}</style></head><body>`;
  html+=`<h2>M-PUSH — Hasil Simulasi KPR</h2><div class="meta"><strong>Data Nasabah</strong><div>Nama: ${escapeHtml(info.nama)}</div><div>Produk: ${escapeHtml(info.produk)}</div><div>Cabang: ${escapeHtml(info.cabang)}</div></div>`;
  html+=`<h3>Rincian</h3><div>Plafon (pinjaman): Rp ${formatID(r.loan)}</div><div>Total Bunga: Rp ${formatID(Math.round(r.totalInterest))}</div><div>Total Pembayaran: Rp ${formatID(Math.round(r.totalPaid))}</div><div>Angsuran awal (perkiraan): Rp ${formatID(Math.round(r.monthlyRepresentative))}</div><div style="margin-top:8px">Catatan: ${escapeHtml(r.note)}</div>`;
  html+=`<h3>Jadwal Angsuran (ringkasan up to 36 bulan)</h3><table><thead><tr><th>Bln</th><th>Pokok</th><th>Bunga</th><th>Angsuran</th><th>Sisa</th></tr></thead><tbody>`;
  const rows=Math.min(r.schedule.length,36);
  for(let i=0;i<rows;i++){ const row=r.schedule[i]; if(row.ellipsis){ html+=`<tr><td colspan="5" style="text-align:center">...lanjutan disingkat...</td></tr>`; break; } html+=`<tr><td style="text-align:left">${row.month}</td><td>Rp ${formatID(Math.round(row.principal))}</td><td>Rp ${formatID(Math.round(row.interest))}</td><td>Rp ${formatID(Math.round(row.payment))}</td><td>Rp ${formatID(Math.round(row.balance))}</td></tr>`; }
  html+=`</tbody></table><div style="margin-top:12px;font-size:12px;color:#666">Dicetak: ${new Date().toLocaleString('id-ID')}</div></body></html>`;
  const w=window.open('','_blank'); w.document.write(html); w.document.close(); w.focus(); setTimeout(()=>w.print(),300);
}

/* Kartu Kredit logic */
function toggleKkOther(v){ document.getElementById('kk_jenis_other').style.display = v==='lainnya' ? 'block':'none'; }
function hitungKK(){
  const jenis = document.getElementById('kk_jenis').value === 'lainnya' ? document.getElementById('kk_jenis_other').value.trim() : document.getElementById('kk_jenis').value;
  const tertarik = document.getElementById('kk_tertarik').value;
  const nama = document.getElementById('kk_nama').value.trim();
  const hp = document.getElementById('kk_hp').value.trim();
  const gaji = Number(document.getElementById('kk_gaji').value)||0;
  if(!jenis || !tertarik || !nama || !gaji){ alert('Lengkapi form kartu kredit (jenis, tertarik, nama, penghasilan).'); return; }
  // simple eligibility: limit = 3x monthly income, tier up for higher cards
  let baseLimit = gaji * 3;
  if(jenis==='Platinum') baseLimit = Math.max(baseLimit, gaji*6);
  if(jenis==='Signature') baseLimit = Math.max(baseLimit, gaji*10);
  if(jenis==='WorldElite') baseLimit = Math.max(baseLimit, gaji*20);
  const result = document.getElementById('kk_result');
  result.style.display='block';
  result.innerHTML = `<div style="font-weight:800;color:var(--mandiri-blue)">Permintaan Kartu Kredit</div>
    <div>Nama: <strong>${escapeHtml(nama)}</strong></div>
    <div>Jenis Kartu: <strong>${escapeHtml(jenis)}</strong></div>
    <div>Estimasi Limit: <strong>Rp ${formatID(Math.round(baseLimit))}</strong></div>
    <div>Status minat: <strong>${tertarik==='ya' ? 'Tertarik' : 'Tidak tertarik'}</strong></div>
    <div style="margin-top:8px;color:#333">Catatan: hasil ini adalah estimasi awal. Tim Mandiri Area Solo akan menghubungi untuk proses lanjutan.</div>`;
  // simulate submit (no backend) — in real app would send data
}

/* helpers */
function formatID(n){ try{return Number(n).toLocaleString('id-ID')}catch(e){return n} }
function escapeHtml(s){ return String(s||'').replace(/[&<>"']/g, c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c])); }

/* init */
(function init(){
  showPage('page-welcome', false);
  populateBranches();
})();
</script>
</body>
</html>
