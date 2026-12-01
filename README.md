<!DOCTYPE html>
<html lang="id"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>PAI – Pendidikan Agama Islam & Jadwal Sholat</title>
<style>
:root{--bg:#f6f4ee;--card:#fff;--tx:#1d2b25;--mu:#5d6b64;--ac:#0f6b4f;--ac2:#e6f2ec;--bd:#dcd8cb;--wa:#b4531a;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#111a16;--card:#1a2620;--tx:#e8efe9;--mu:#9bb0a5;--ac:#4cc79a;--ac2:#1f3a2f;--bd:#2d3d35;--wa:#f0a064;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#111a16;--card:#1a2620;--tx:#e8efe9;--mu:#9bb0a5;--ac:#4cc79a;--ac2:#1f3a2f;--bd:#2d3d35;--wa:#f0a064;color-scheme:dark}
*{box-sizing:border-box}html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--tx);font:16px/1.55 system-ui,-apple-system,"Segoe UI",sans-serif}
.w{max-width:880px;margin:0 auto;padding:16px}
header{text-align:center;padding:24px 8px 8px}
h1{font-family:Georgia,serif;font-size:1.8rem;margin:0}
.sub{color:var(--mu);margin:4px 0 0}
h2{font-family:Georgia,serif;font-size:1.25rem;margin:28px 0 10px;color:var(--ac)}
.card{background:var(--card);border:1px solid var(--bd);border-radius:14px;padding:16px;margin-bottom:12px}
.row{display:flex;flex-wrap:wrap;gap:10px;align-items:end}
label{font-size:.8rem;color:var(--mu);display:flex;flex-direction:column;gap:3px}
select,input,textarea,button{font:inherit;color:var(--tx);background:var(--bg);border:1px solid var(--bd);border-radius:8px;padding:7px 9px}
button{cursor:pointer;background:var(--ac2);border-color:var(--ac)}button:hover{filter:brightness(.96)}
.big{text-align:center;padding:10px 0}
.clock{font-size:2.2rem;font-weight:700;font-variant-numeric:tabular-nums}
.next{color:var(--ac);font-weight:600}
.times{display:grid;grid-template-columns:repeat(auto-fit,minmax(120px,1fr));gap:8px;margin-top:10px}
.t{border:1px solid var(--bd);border-radius:10px;padding:10px;text-align:center}
.t b{display:block;font-size:1.3rem;font-variant-numeric:tabular-nums}
.t.on{background:var(--ac2);border-color:var(--ac)}
.t small{color:var(--mu)}
.pr{display:grid;grid-template-columns:90px 1fr;gap:8px;align-items:center;padding:6px 0;border-bottom:1px solid var(--bd)}
.pr:last-of-type{border:0}
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(130px,1fr));gap:8px}
.s{background:var(--ac2);border-radius:10px;padding:10px;text-align:center}.s b{font-size:1.5rem;display:block;color:var(--ac)}
.sc{overflow-x:auto}table{border-collapse:collapse;width:100%;min-width:480px;font-size:.9rem}
th,td{border-bottom:1px solid var(--bd);padding:6px;text-align:center}th{color:var(--mu);font-weight:600}
.bj{color:var(--ac);font-weight:700}.bx{color:var(--wa);font-weight:700}
details{border-bottom:1px solid var(--bd);padding:8px 0}summary{cursor:pointer;font-weight:600}
details ul{margin:6px 0 0;padding-left:20px;color:var(--mu)}
.note{font-size:.8rem;color:var(--mu)}
footer{text-align:center;color:var(--mu);font-size:.8rem;padding:20px 0}
textarea{width:100%;min-height:60px;margin-top:8px}
</style></head><body><div class="w">
<header><h1>Pendidikan Agama Islam</h1><p class="sub">Belajar PAI, jadwal sholat, dan catatan ibadah harian</p></header>

<h2>Materi Pokok PAI</h2>
<div class="card">
<details open><summary>Rukun Islam (5)</summary><ul><li>Syahadat</li><li>Sholat lima waktu</li><li>Zakat</li><li>Puasa Ramadan</li><li>Haji bagi yang mampu</li></ul></details>
<details><summary>Rukun Iman (6)</summary><ul><li>Iman kepada Allah</li><li>Malaikat</li><li>Kitab-kitab</li><li>Rasul</li><li>Hari akhir</li><li>Qada dan qadar</li></ul></details>
<details><summary>Ihsan & Akhlak</summary><ul><li>Ihsan: beribadah seakan melihat Allah, atau yakin Allah melihat kita</li><li>Akhlak terpuji: jujur, amanah, sabar, syukur, tawadhu</li><li>Akhlak tercela dijauhi: dusta, iri, sombong, ghibah</li></ul></details>
<details><summary>Sholat Wajib: 5 waktu, 17 rakaat</summary><ul><li>Subuh 2 · Dzuhur 4 · Ashar 4 · Maghrib 3 · Isya 4</li><li>Syarat: suci dari hadas, menutup aurat, menghadap kiblat, masuk waktu</li><li>Rukun: niat, takbiratul ihram, berdiri, membaca Al-Fatihah, rukuk, i’tidal, sujud, duduk di antara dua sujud, tasyahud akhir, salam</li></ul></details>
<details><summary>Sumber Hukum Islam</summary><ul><li>Al-Qur’an, Hadis, Ijma’, Qiyas</li></ul></details>
</div>

<h2>Jadwal Sholat</h2>
<div class="card">
<div class="row">
<label>Kota<select id="city"></select></label>
<label>Zona waktu (UTC)<select id="tz"></select></label>
<span><button data-tz="7">WIB +7</button> <button data-tz="8">WITA +8</button> <button data-tz="9">WIT +9</button></span>
</div>
<div class="big"><div class="clock" id="clock">--:--:--</div><div id="zl" class="note"></div><div class="next" id="next"></div></div>
<div class="times" id="times"></div>
<p class="note">Perkiraan hitungan astronomis (Subuh 20°, Isya 18°, Ashar mazhab Syafi’i, ihtiyat +2 menit). Ubah UTC untuk melihat jadwal di zona waktu lain; bandingkan dengan jadwal resmi Kemenag setempat.</p>
</div>

<h2>Pencatatan Sholat</h2>
<div class="card">
<div class="row"><label>Tanggal<input type="date" id="day"></label><button id="today">Hari ini</button></div>
<div id="pr" style="margin-top:8px"></div>
<label style="margin-top:8px">Catatan harian (hafalan, sedekah, tilawah, dll.)<textarea id="note" placeholder="Tulis catatan…"></textarea></label>
</div>
<div class="card"><div class="stats" id="stats"></div></div>
<div class="card sc"><b>Riwayat 14 hari terakhir</b>
<table id="hist"></table>
<p class="note">J = berjamaah · T = tepat waktu sendiri · L = terlambat/qadha · X = tidak sholat · – = belum dicatat</p>
<button id="copy">Salin rekap</button> <button id="clr">Hapus semua data</button> <span class="note" id="msg"></span></div>
<footer>Data tersimpan di peramban perangkat ini saja.</footer>
</div>
<script>
const P=[['subuh','Subuh'],['dzuhur','Dzuhur'],['ashar','Ashar'],['maghrib','Maghrib'],['isya','Isya']];
const C=[['Surabaya',-7.2575,112.7521,7],['Jakarta',-6.2088,106.8456,7],['Bandung',-6.9175,107.6191,7],['Medan',3.5952,98.6722,7],['Makassar',-5.1477,119.4327,8],['Denpasar',-8.65,115.2167,8],['Jayapura',-2.5337,140.7181,9],['Kuala Lumpur',3.139,101.6869,8],['Mekkah',21.4225,39.8262,3]];
const ST=[['','Pilih status'],['j','Berjamaah'],['t','Tepat waktu (sendiri)'],['l','Terlambat / qadha'],['x','Tidak sholat']];
const $=i=>document.getElementById(i);
let S={city:0,tz:7,log:{}};
try{const r=localStorage.getItem('pai1');if(r)S=Object.assign(S,JSON.parse(r))}catch(e){}
const save=()=>{try{localStorage.setItem('pai1',JSON.stringify(S))}catch(e){}};
const rad=Math.PI/180,sin=x=>Math.sin(x*rad),cos=x=>Math.cos(x*rad),tan=x=>Math.tan(x*rad);
const fx=a=>((a%360)+360)%360, fh=h=>((h%24)+24)%24;
function calc(ds,lat,lng,tz){
 const [y,m,d]=ds.split('-').map(Number);
 const jd=Date.UTC(y,m-1,d,12)/864e5+2440587.5-2451545;
 const g=fx(357.529+.98560028*jd),q=fx(280.459+.98564736*jd),L=fx(q+1.915*sin(g)+.02*sin(2*g)),e=23.439-3.6e-7*jd;
 const RA=fh(Math.atan2(cos(e)*sin(L),cos(L))/rad/15),dec=Math.asin(sin(e)*sin(L))/rad,eq=q/15-RA;
 const eqt=((eq+12)%24+24)%24-12;
 const noon=12+tz-lng/15-eqt;
 const at=a=>Math.acos((-sin(a)-sin(dec)*sin(lat))/(cos(dec)*cos(lat)))/rad/15;
 const ang=-Math.atan(1/(1+tan(Math.abs(lat-dec))))/rad;
 const asr=Math.acos((sin(ang)-sin(lat)*sin(dec))/(cos(lat)*cos(dec)))/rad/15;
 const ih=2/60;
 return {subuh:noon-at(20)+ih,syuruq:noon-at(.833),dzuhur:noon+ih,ashar:noon+asr+ih,maghrib:noon+at(.833)+ih,isya:noon+at(-18)+ih};
}
const fmt=h=>{h=fh(h);let M=Math.round(h*60)%1440;return String(Math.floor(M/60)).padStart(2,'0')+':'+String(M%60).padStart(2,'0')};
const pad=n=>String(n).padStart(2,'0');
const zn=()=>new Date(Date.now()+S.tz*36e5);
const dstr=z=>z.getUTCFullYear()+'-'+pad(z.getUTCMonth()+1)+'-'+pad(z.getUTCDate());
const tzl=t=>{const s=t<0?'-':'+',a=Math.abs(t);return 'UTC'+s+Math.floor(a)+(a%1?':'+pad(Math.round(a%1*60)):'')};
// init selects
$('city').innerHTML=C.map((c,i)=>`<option value="${i}">${c[0]}</option>`).join('');
const tzs=[];for(let t=-12;t<=14;t+=.5)tzs.push(t);
$('tz').innerHTML=tzs.map(t=>`<option value="${t}">${tzl(t)}</option>`).join('');
$('city').value=S.city;$('tz').value=S.tz;
$('city').onchange=e=>{S.city=+e.target.value;S.tz=C[S.city][3];$('tz').value=S.tz;save();render()};
$('tz').onchange=e=>{S.tz=+e.target.value;save();render()};
document.querySelectorAll('[data-tz]').forEach(b=>b.onclick=()=>{S.tz=+b.dataset.tz;$('tz').value=S.tz;save();render()});
let cur=dstr(zn());$('day').value=cur;
$('day').onchange=e=>{cur=e.target.value||cur;renderLog()};
$('today').onclick=()=>{cur=dstr(zn());$('day').value=cur;renderLog()};
function times(){const c=C[S.city];return calc(dstr(zn()),c[1],c[2],S.tz)}
function render(){
 const T=times(),all=[['subuh','Subuh'],['syuruq','Syuruq'],['dzuhur','Dzuhur'],['ashar','Ashar'],['maghrib','Maghrib'],['isya','Isya']];
 $('times').innerHTML=all.map(a=>`<div class="t" data-k="${a[0]}"><small>${a[1]}</small><b>${fmt(T[a[0]])}</b></div>`).join('');
 tick();
}
function tick(){
 const z=zn(),h=z.getUTCHours()+z.getUTCMinutes()/60+z.getUTCSeconds()/3600;
 $('clock').textContent=pad(z.getUTCHours())+':'+pad(z.getUTCMinutes())+':'+pad(z.getUTCSeconds());
 $('zl').textContent=C[S.city][0]+' · '+tzl(S.tz);
 const T=times();let nk=null,nh=0;
 for(const [k,n] of P){if(T[k]>h){nk=n;nh=T[k]-h;break}}
 let key=null;if(!nk){nk='Subuh';const c=C[S.city];const tm=new Date(z.getTime()+864e5);nh=calc(dstr(tm),c[1],c[2],S.tz).subuh+24-h}
 const s=Math.max(0,Math.round(nh*3600)),hh=Math.floor(s/3600),mm=Math.floor(s%3600/60);
 $('next').textContent='Menuju '+nk+': '+(hh?hh+' jam ':'')+mm+' menit lagi';
 document.querySelectorAll('.t').forEach(t=>t.classList.toggle('on',t.querySelector('small').textContent===nk));
}
function renderLog(){
 const L=S.log[cur]||{};
 $('pr').innerHTML=P.map(p=>`<div class="pr"><b>${p[1]}</b><select data-p="${p[0]}">${ST.map(s=>`<option value="${s[0]}"${L[p[0]]===s[0]?' selected':''}>${s[1]}</option>`).join('')}</select></div>`).join('');
 $('pr').querySelectorAll('select').forEach(s=>s.onchange=()=>{(S.log[cur]=S.log[cur]||{})[s.dataset.p]=s.value;save();renderStats()});
 $('note').value=L.note||'';
 renderStats();
}
$('note').oninput=e=>{(S.log[cur]=S.log[cur]||{}).note=e.target.value;save()};
const done=d=>P.filter(p=>['j','t','l'].includes((S.log[d]||{})[p[0]])).length;
const back=(d,n)=>{const [y,m,dd]=d.split('-').map(Number);return dstr(new Date(Date.UTC(y,m-1,dd-n)))};
function renderStats(){
 const today=dstr(zn());let tot=0,jam=0,tw=0,x=0,days=0;
 for(const d in S.log){const l=S.log[d];let any=false;for(const [k] of P){const v=l[k];if(v){any=true;if(v==='x')x++;else{tot++;if(v==='j')jam++;if(v==='t')tw++}}}if(any)days++}
 let streak=0,i=done(today)===5?0:1;while(done(back(today,i))===5){streak++;i++}
 if(done(today)===5)streak=streak; 
 const wk=[...Array(7)].reduce((a,_,i)=>a+done(back(today,i)),0);
 $('stats').innerHTML=[[done(cur)+'/5','Sholat tanggal terpilih'],[wk+'/35','7 hari terakhir'],[streak,'Hari beruntun lengkap'],[tot,'Total sholat tercatat'],[tot?Math.round(jam/tot*100)+'%':'0%','Berjamaah'],[tot?Math.round(tw/tot*100)+'%':'0%','Tepat waktu'],[x,'Terlewat (X)'],[days,'Hari tercatat']].map(a=>`<div class="s"><b>${a[0]}</b>${a[1]}</div>`).join('');
 let h='<tr><th>Tanggal</th>'+P.map(p=>`<th>${p[1].slice(0,3)}</th>`).join('')+'<th>Total</th></tr>';
 for(let n=0;n<14;n++){const d=back(today,n),l=S.log[d]||{};
  h+=`<tr><td>${d.slice(8)}/${d.slice(5,7)}</td>`+P.map(p=>{const v=(l[p[0]]||'').toUpperCase();return `<td class="${v==='X'?'bx':v?'bj':''}">${v||'–'}</td>`}).join('')+`<td>${done(d)}/5</td></tr>`}
 $('hist').innerHTML=h;
}
$('copy').onclick=async()=>{
 const today=dstr(zn());let t='Rekap sholat 14 hari (J=jamaah, T=tepat, L=terlambat, X=tidak)\n';
 for(let n=0;n<14;n++){const d=back(today,n),l=S.log[d]||{};t+=d+': '+P.map(p=>p[1]+' '+((l[p[0]]||'-').toUpperCase())).join(', ')+(l.note?' | '+l.note:'')+'\n'}
 try{await navigator.clipboard.writeText(t);$('msg').textContent='Tersalin.'}catch(e){$('msg').textContent='Gagal menyalin.'}
};
$('clr').onclick=()=>{if(confirm('Hapus semua catatan sholat?')){S.log={};save();renderLog()}};
render();renderLog();setInterval(tick,1000);
</script></body></html>
