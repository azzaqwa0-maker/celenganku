<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Celengan Digital</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f2f2f2;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }
    .box {
      background: white;
      padding: 20px;
      border-radius: 10px;
      width: 320px;
      text-align: center;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    }
    h2 { margin-bottom: 10px; }
    input {
      width: 100%;
      padding: 8px;
      margin: 5px 0;
    }
    button {
      width: 100%;
      padding: 10px;
      margin-top: 5px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }
    .tambah { background: #4CAF50; color: white; }
    .kurang { background: #f44336; color: white; }
    .reset { background: #555; color: white; }
    .target { background: #2196F3; color: white; }
    .saldo {
      font-size: 18px;
      margin: 10px 0;
      font-weight: bold;
    }
    .progress {
      background: #ddd;
      border-radius: 10px;
      overflow: hidden;
      height: 20px;
      margin-top: 10px;
    }
    .progress-bar {
      height: 100%;
      width: 0%;
      background: #4CAF50;
      transition: width 0.3s;
    }
    .info {
      font-size: 14px;
      margin-top: 5px;
    }
  </style>
</head>
<body>
  <div class="box">
    <h2>Celengan Digital</h2>

    <div class="saldo">Saldo: Rp <span id="saldo">0</span></div>
    <div class="info">Target: Rp <span id="targetText">0</span></div>

    <div class="progress">
      <div class="progress-bar" id="progressBar"></div>
    </div>

    <input type="number" id="jumlah" placeholder="Masukkan jumlah" />
    <input type="number" id="target" placeholder="Set target tabungan" />

    <button class="tambah" onclick="tambah()">Tambah Tabungan</button>
    <button class="kurang" onclick="kurang()">Ambil Tabungan</button>
    <button class="target" onclick="setTarget()">Simpan Target</button>
    <button class="reset" onclick="resetSaldo()">Reset</button>
  </div>

  <script>
    let saldo = localStorage.getItem("saldo")
      ? parseInt(localStorage.getItem("saldo"))
      : 0;

    let target = localStorage.getItem("target")
      ? parseInt(localStorage.getItem("target"))
      : 0;

    const saldoEl = document.getElementById("saldo");
    const targetEl = document.getElementById("targetText");
    const progressBar = document.getElementById("progressBar");

    function updateUI() {
      saldoEl.innerText = saldo;
      targetEl.innerText = target;

      if (target > 0) {
        let persen = Math.min((saldo / target) * 100, 100);
        progressBar.style.width = persen + "%";

        if (saldo >= target) {
          alert("🎉 Selamat! Target tabungan tercapai 🎉");
        }
      } else {
        progressBar.style.width = "0%";
      }
    }

    function tambah() {
      let jumlah = parseInt(document.getElementById("jumlah").value);
      if (isNaN(jumlah) || jumlah <= 0) return alert("Masukkan angka yang benar");
      saldo += jumlah;
      simpan();
    }

    function kurang() {
      let jumlah = parseInt(document.getElementById("jumlah").value);
      if (isNaN(jumlah) || jumlah <= 0) return alert("Masukkan angka yang benar");
      if (jumlah > saldo) return alert("Saldo tidak cukup");
      saldo -= jumlah;
      simpan();
    }

    function setTarget() {
      let t = parseInt(document.getElementById("target").value);
      if (isNaN(t) || t <= 0) return alert("Target harus lebih dari 0");
      target = t;
      localStorage.setItem("target", target);
      updateUI();
      document.getElementById("target").value = "";
    }

    function resetSaldo() {
      if (confirm("Yakin mau reset saldo & target?")) {
        saldo = 0;
        target = 0;
        localStorage.clear();
        updateUI();
      }
    }

    function simpan() {
      localStorage.setItem("saldo", saldo);
      updateUI();
      document.getElementById("jumlah").value = "";
    }

    updateUI();
  </script>
</body>
</html>
