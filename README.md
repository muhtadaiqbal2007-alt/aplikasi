<!doctype html>
} else {
// Fallback attempt using Quagga: scan a frame
try{
Quagga.decodeSingle({src:canvasPreview.toDataURL(),numOfWorkers:0,inputStream:null,locator:{patchSize:'medium'},decoder:{readers:['code_128_reader','ean_reader','ean_8_reader','code_39_reader']}}, function(result){
if(result && result.codeResult){ addLog(result.codeResult.code, 'Quagga'); }
});
}catch(e){/* ignore */}
}
}, 800);
}


function stopScanning(){
scanning = false; clearInterval(scanInterval); stopCamera();
}


// Manual add
manualAdd.onclick = ()=>{
const val = manualInput.value.trim(); if(!val) return; addLog(val,'Manual'); manualInput.value='';
}


// Export CSV
exportCsvBtn.onclick = ()=>{
if(!attendance.length) return alert('Tidak ada data untuk diekspor');
const header = ['No','ID/Nama','Waktu','Kelas'];
const rows = attendance.map((r,i)=>[i+1,`"${r.id.replace(/"/g,'""')}"`,`"${r.time}"`,CLASS_NAME]);
const csv = [header.join(','), ...rows.map(r=>r.join(','))].join('\n');
const blob = new Blob([csv],{type:'text/csv'});
const url = URL.createObjectURL(blob);
const a = document.createElement('a'); a.href=url; a.download = `absensi_${CLASS_NAME.replace(/\s+/g,'_')}.csv`; a.click(); URL.revokeObjectURL(url);
}


// QR generator
const qrcode = new QRCode(document.getElementById('qrcode'), {width:160,height:160});
document.getElementById('qrInput').oninput = (e)=>{ qrcode.makeCode(e.target.value || ''); }


// UI wiring
startBtn.onclick = async ()=>{
await listCameras();
if(!cameraSelect.options.length) return alert('Tidak menemukan kamera. Pastikan perangkat mengizinkan akses kamera.');
if(!stream) await startCamera(cameraSelect.value);
startScanning();
}
stopBtn.onclick = ()=>{ stopScanning(); }


// Init
(async ()=>{
await listCameras();
saveAndRender();
// preload qrcode example
document.getElementById('qrInput').value = 'STR1A-001';
qrcode.makeCode('STR1A-001');
})();


// helper: gracefully handle page unload
window.addEventListener('beforeunload', ()=>{ stopScanning(); });
</script>
</body>
</html>
