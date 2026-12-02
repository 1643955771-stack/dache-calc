<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>打车软件价值多维度测算</title>
<style>
*{box-sizing:border-box;margin:0;padding:0;font-family:"Microsoft Yahei",sans-serif}
body{background:#f4f7fa;padding:24px;color:#222}
.container{max-width:1100px;margin:0 auto;background:#fff;border-radius:14px;padding:30px;box-shadow:0 4px 18px rgba(0,0,0,.08)}
h1{text-align:center;color:#1a56db;margin-bottom:24px;font-size:26px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:20px;margin-bottom:24px}
.card{border:1px solid #e5e7eb;border-radius:10px;padding:20px;background:#fafbff}
.card h3{margin-bottom:14px;color:#1e40af}
.item{margin:10px 0}
label{display:block;margin-bottom:4px;font-size:14px}
input{width:100%;padding:9px 10px;border:1px solid #cbd5e1;border-radius:6px;font-size:14px}
.btn-wrap{text-align:center;margin:18px 0}
button{padding:11px 28px;background:#1a56db;color:#fff;border:none;border-radius:8px;font-size:16px;cursor:pointer;margin:0 6px}
button.reset{background:#6b7280}
button.export{background:#059669}
.result{margin-top:20px}
.result-box{background:#ecfdf5;border:1px solid #a7f3d0;border-radius:10px;padding:20px}
.row{display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px dashed #d1fae5}
.row:last-child{border-bottom:none}
.val{font-weight:bold;color:#065f46}
.note{font-size:13px;color:#666;margin-top:16px;line-height:1.6}
</style>
</head>
<body>
<div class="container">
<h1>打车软件价值多维度测算程序</h1>

<div class="grid">
  <div class="card">
    <h3>广告收入视角</h3>
    <div class="item"><label>CPM（元）</label><input id="cpm" type="number" value="50"></div>
    <div class="item"><label>有效系数</label><input id="adCoef" type="number" step="0.001" value="0.7"></div>
    <div class="item"><label>分母参数</label><input id="adDen" type="number" step="0.001" value="0.025"></div>
    <div class="item"><label>日订单量（万单）</label><input id="orderAd" type="number" value="3830"></div>
  </div>

  <div class="card">
    <h3>时间成本视角</h3>
    <div class="item"><label>节省找车时间（小时/单）</label><input id="saveTime" type="number" step="0.01" value="0.25"></div>
    <div class="item"><label>乘客时薪（元/小时）</label><input id="wage" type="number" value="40"></div>
    <div class="item"><label>日订单量（万单）</label><input id="orderTime" type="number" value="3000"></div>
  </div>

  <div class="card">
    <h3>支付意愿视角</h3>
    <div class="item"><label>月支付意愿（元）</label><input id="monthPay" type="number" value="20"></div>
    <div class="item"><label>当月天数</label><input id="days" type="number" value="30"></div>
    <div class="item"><label>日活跃用户（万人）</label><input id="dau" type="number" value="3000"></div>
  </div>

  <div class="card">
    <h3>年度换算参数</h3>
    <div class="item"><label>年运营天数</label><input id="yearDays" type="number" value="365"></div>
  </div>
</div>

<div class="btn-wrap">
  <button onclick="calc()">开始测算</button>
  <button class="reset" onclick="resetDefault()">恢复默认</button>
  <button class="export" onclick="exportCSV()">导出CSV结果</button>
</div>

<div class="result">
  <div class="result-box">
    <div class="row"><span>单次乘车广告价值：</span><span class="val" id="singleAd"></span></div>
    <div class="row"><span>日广告价值（万元）：</span><span class="val" id="dayAd"></span></div>
    <div class="row"><span>单次乘车时间价值（元）：</span><span class="val" id="singleTime"></span></div>
    <div class="row"><span>日时间价值（万元）：</span><span class="val" id="dayTime"></span></div>
    <div class="row"><span>日支付意愿价值（万元）：</span><span class="val" id="dayPay"></span></div>
    <div class="row"><span>三维日价值合计（万元）：</span><span class="val" id="totalDay"></span></div>
    <div class="row"><span>年广告价值（万元）：</span><span class="val" id="yearAd"></span></div>
    <div class="row"><span>年时间价值（万元）：</span><span class="val" id="yearTime"></span></div>
    <div class="row"><span>年支付意愿价值（万元）：</span><span class="val" id="yearPay"></span></div>
    <div class="row"><span>三维年价值合计（万元）：</span><span class="val" id="totalYear"></span></div>
  </div>
  <div class="note">说明：金额单位为万元；年度结果按“日价值 × 年运营天数”计算；CSV 可直接用 Excel 打开。</div>
</div>
</div>

<script>
let lastResult = null;

function num(id){
  return parseFloat(document.getElementById(id).value) || 0;
}

function calc(){
  const cpm = num('cpm');
  const adCoef = num('adCoef');
  const adDen = num('adDen');
  const orderAd = num('orderAd');

  const singleAd = cpm * 0.001 * adCoef / adDen;
  const dayAd = singleAd * orderAd;

  const saveTime = num('saveTime');
  const wage = num('wage');
  const orderTime = num('orderTime');

  const singleTime = saveTime * wage;
  const dayTime = singleTime * orderTime;

  const monthPay = num('monthPay');
  const days = num('days');
  const dau = num('dau');

  const dayPay = monthPay / days * dau;
  const totalDay = dayAd + dayTime + dayPay;

  const yearDays = num('yearDays');
  const yearAd = dayAd * yearDays;
  const yearTime = dayTime * yearDays;
  const yearPay = dayPay * yearDays;
  const totalYear = totalDay * yearDays;

  document.getElementById('singleAd').textContent = singleAd.toFixed(4) + ' 元';
  document.getElementById('dayAd').textContent = dayAd.toFixed(2);
  document.getElementById('singleTime').textContent = singleTime.toFixed(2) + ' 元';
  document.getElementById('dayTime').textContent = dayTime.toFixed(2);
  document.getElementById('dayPay').textContent = dayPay.toFixed(2);
  document.getElementById('totalDay').textContent = totalDay.toFixed(2);

  document.getElementById('yearAd').textContent = yearAd.toFixed(2);
  document.getElementById('yearTime').textContent = yearTime.toFixed(2);
  document.getElementById('yearPay').textContent = yearPay.toFixed(2);
  document.getElementById('totalYear').textContent = totalYear.toFixed(2);

  lastResult = {
    singleAd, dayAd, singleTime, dayTime,
    dayPay, totalDay, yearAd, yearTime,
    yearPay, totalYear, yearDays
  };
}

function resetDefault(){
  document.getElementById('cpm').value = 50;
  document.getElementById('adCoef').value = 0.7;
  document.getElementById('adDen').value = 0.025;
  document.getElementById('orderAd').value = 3830;

  document.getElementById('saveTime').value = 0.25;
  document.getElementById('wage').value = 40;
  document.getElementById('orderTime').value = 3000;

  document.getElementById('monthPay').value = 20;
  document.getElementById('days').value = 30;
  document.getElementById('dau').value = 3000;

  document.getElementById('yearDays').value = 365;
  calc();
}

function exportCSV(){
  if(!lastResult) calc();

  const r = lastResult;
  const rows = [
    ['项目','数值','单位'],
    ['单次乘车广告价值', r.singleAd.toFixed(4), '元'],
    ['日广告价值', r.dayAd.toFixed(2), '万元'],
    ['单次乘车时间价值', r.singleTime.toFixed(2), '元'],
    ['日时间价值', r.dayTime.toFixed(2), '万元'],
    ['日支付意愿价值', r.dayPay.toFixed(2), '万元'],
    ['三维日价值合计', r.totalDay.toFixed(2), '万元'],
    ['年运营天数', r.yearDays, '天'],
    ['年广告价值', r.yearAd.toFixed(2), '万元'],
    ['年时间价值', r.yearTime.toFixed(2), '万元'],
    ['年支付意愿价值', r.yearPay.toFixed(2), '万元'],
    ['三维年价值合计', r.totalYear.toFixed(2), '万元']
  ];

  const csv = '\ufeff' + rows.map(row => row.join(',')).join('\n');
  const blob = new Blob([csv], {type: 'text/csv;charset=utf-8;'});
  const url = URL.createObjectURL(blob);

  const a = document.createElement('a');
  a.href = url;
  a.download = '打车软件价值测算结果.csv';
  document.body.appendChild(a);
  a.click();
  document.body.removeChild(a);
  URL.revokeObjectURL(url);
}

calc();
</script>
</body>
</html>
