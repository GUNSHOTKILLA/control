<!doctype html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<meta name="theme-color" content="#171923">
<title>Control ATVIO</title>
<style>
:root{color-scheme:dark;--bg:#11131a;--panel:#1c202b;--btn:#303747;--accent:#6478db;--text:#f5f6fa;--muted:#aeb6c7;--good:#63d49a;--bad:#ff7777}
*{box-sizing:border-box}body{margin:0;background:linear-gradient(160deg,#171b27,#0e1016);color:var(--text);font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;min-height:100vh;padding:20px 16px 32px}
main{max-width:440px;margin:auto}.top{text-align:center;margin:8px 0 20px}.top h1{font-size:25px;margin:0 0 5px}.top p{color:var(--muted);margin:0;font-size:13px}
.connection{background:var(--panel);border:1px solid #343b4b;border-radius:18px;padding:14px;margin-bottom:18px;display:flex;align-items:center;gap:10px}.status{flex:1;font-size:14px;color:var(--muted)}.status strong{display:block;color:var(--text);margin-bottom:3px}.dot{display:inline-block;width:8px;height:8px;border-radius:50%;background:#858b99;margin-right:6px}.dot.on{background:var(--good)}
button{border:0;color:white;font:600 16px inherit;cursor:pointer;touch-action:manipulation;-webkit-tap-highlight-color:transparent}.connect{background:var(--accent);border-radius:12px;padding:12px 15px;font-weight:700}.disconnect{background:#424958;border-radius:12px;padding:12px 13px;display:none}
.section{background:var(--panel);border:1px solid #2e3544;border-radius:20px;padding:16px;margin:14px 0}.section h2{font-size:14px;color:var(--muted);font-weight:700;letter-spacing:.08em;text-transform:uppercase;text-align:center;margin:0 0 14px}
.grid3{display:grid;grid-template-columns:repeat(3,1fr);gap:9px}.key{background:var(--btn);border:1px solid #465064;border-radius:15px;min-height:62px;font-size:18px;box-shadow:0 3px 0 #171b25}.key:active,.key.pressed{background:var(--accent);transform:translateY(2px);box-shadow:0 1px 0 #171b25}.key.small{font-size:14px;min-height:52px}.key.primary{background:#a83e49}.key.ok{background:var(--accent);font-size:17px;font-weight:800}.blank{visibility:hidden}
.dpad{max-width:300px;margin:auto}.actions{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}.actions .key{min-height:55px}.power{grid-column:1/-1}.note{text-align:center;color:var(--muted);font-size:12px;line-height:1.5;margin:17px 8px 0}#log{font-size:12px;color:var(--muted);text-align:center;min-height:18px;margin-top:10px}
</style>
</head>
<body><main>
<header class="top"><h1>Control ATVIO</h1><p>Control remoto por Bluetooth</p></header>
<div class="connection"><div class="status"><strong><span id="dot" class="dot"></span><span id="state">Desconectado</span></strong><span id="detail">Conecta con tu ESP32 para comenzar</span></div><button id="connect" class="connect">Conectar</button><button id="disconnect" class="disconnect">Salir</button></div>
<section class="section"><h2>Televisión</h2><div class="actions"><button class="key primary power" data-cmd="power">⏻　ENCENDIDO / APAGADO</button><button class="key" data-cmd="mute">🔇 MUTE</button><button class="key" data-cmd="source">SOURCE</button><button class="key" data-cmd="menu">MENÚ</button><button class="key" data-cmd="back">ATRÁS</button><button class="key" data-cmd="sleep">DORMIR</button></div></section>
<section class="section"><h2>Navegación</h2><div class="dpad grid3">
<button class="key blank" aria-hidden="true"></button><button class="key" data-cmd="up">▲</button><button class="key blank" aria-hidden="true"></button>
<button class="key" data-cmd="left">◀</button><button class="key ok" data-cmd="ok">OK</button><button class="key" data-cmd="right">▶</button>
<button class="key blank" aria-hidden="true"></button><button class="key" data-cmd="down">▼</button><button class="key blank" aria-hidden="true"></button>
</div></section>
<section class="section"><h2>Volumen y canales</h2><div class="grid3">
<button class="key small" data-cmd="volup">VOL +</button><button class="key small" data-cmd="chup">CH +</button><button class="key small blank" aria-hidden="true"></button>
<button class="key small" data-cmd="voldown">VOL −</button><button class="key small" data-cmd="chdown">CH −</button><button class="key small blank" aria-hidden="true"></button>
</div></section>
<div id="log">Primero conecta la ESP32.</div><p class="note">Mantén la ESP32 encendida y cerca de la televisión. La conexión utiliza Bluetooth; los botones envían las órdenes infrarrojas ya programadas.</p>
</main>
<script>
const SERVICE='6E400001-B5A3-F393-E0A9-E50E24DCCA9E';
const RX='6E400002-B5A3-F393-E0A9-E50E24DCCA9E';
const TX='6E400003-B5A3-F393-E0A9-E50E24DCCA9E';
let device=null,server=null,txChar=null,rxChar=null;
const $=id=>document.getElementById(id);
function status(connected,detail){$('dot').classList.toggle('on',connected);$('state').textContent=connected?'Conectado':'Desconectado';$('detail').textContent=detail;$('connect').style.display=connected?'none':'block';$('disconnect').style.display=connected?'block':'none'}
function log(msg){$('log').textContent=msg}
async function connect(){
 try{
  if(!navigator.bluetooth){log('Este navegador no ofrece Bluetooth Web.');return;}
  log('Buscando ATVIO_CONTROL…');
  device=await navigator.bluetooth.requestDevice({filters:[{name:'ATVIO_CONTROL'}],optionalServices:[SERVICE]});
  device.addEventListener('gattserverdisconnected',()=>{server=null;rxChar=null;txChar=null;status(false,'La conexión Bluetooth se cerró');log('Desconectado.');});
  server=await device.gatt.connect();
  const service=await server.getPrimaryService(SERVICE);
  rxChar=await service.getCharacteristic(RX);
  try{txChar=await service.getCharacteristic(TX);await txChar.startNotifications();txChar.addEventListener('characteristicvaluechanged',e=>{const s=new TextDecoder().decode(e.target.value);log(s);});}catch(e){}
  status(true,device.name||'ATVIO_CONTROL');log('Listo. Pulsa cualquier botón.');
 }catch(e){log('No se pudo conectar: '+(e.message||e));}
}
async function send(cmd){
 if(!rxChar){log('Primero conecta la ESP32.');return;}
 try{await rxChar.writeValue(new TextEncoder().encode(cmd));log('Enviado: '+cmd);}
 catch(e){log('Error al enviar: '+(e.message||e));}
}
$('connect').addEventListener('click',connect);
$('disconnect').addEventListener('click',()=>{if(device&&device.gatt.connected)device.gatt.disconnect();});
document.querySelectorAll('button[data-cmd]').forEach(b=>{
 const cmd=b.dataset.cmd;
 b.addEventListener('pointerdown',e=>{e.preventDefault();b.classList.add('pressed');send(cmd);});
 ['pointerup','pointercancel','pointerleave'].forEach(ev=>b.addEventListener(ev,()=>b.classList.remove('pressed')));
});
if(!navigator.bluetooth)log('Abre esta página en Bluefy para usar Bluetooth.');
</script></body></html>
