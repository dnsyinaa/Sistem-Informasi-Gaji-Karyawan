# Sistem-Informasi-Gaji-Karyawan
web
// === CLASS ===
class Jabatan {
  constructor(namaJabatan, tunjangan, potongan) {
    this.namaJabatan = namaJabatan;
    this.tunjangan = tunjangan;
    this.potongan = potongan;
  }
}

class Karyawan {
  constructor(nama, nip, jabatan, gajiPokok) {
    this.nama = nama;
    this.nip = nip;
    this.jabatan = jabatan;
    this.gajiPokok = gajiPokok;
  }

  hitungGaji() {
    return this.gajiPokok + this.jabatan.tunjangan - this.jabatan.potongan;
  }
}

class User {
  constructor(username, password, karyawan, role = "karyawan") {
    this.username = username;
    this.password = password;
    this.karyawan = karyawan;
    this.role = role;
  }

  login(inputUser, inputPass) {
    return this.username === inputUser && this.password === inputPass;
  }
}

// === DATA AWAL ===
const jabatan1 = new Jabatan("Staff IT", 500000, 100000);
const jabatan2 = new Jabatan("Manager", 1000000, 200000);
const jabatan3 = new Jabatan("Admin", 300000, 50000);

const karyawan1 = new Karyawan("Dewi Nawang Sari", "230011", jabatan1, 3000000);
const karyawan2 = new Karyawan("Rina Aprilia", "230022", jabatan2, 5000000);
const karyawan3 = new Karyawan("Budi Santoso", "230033", jabatan3, 2800000);

const users = [
  new User("admin", "admin123", null, "admin"),
  new User("Dewi Nawang Sari", "123", karyawan1),
  new User("Rina Aprilia", "456", karyawan2),
  new User("Budi Santoso", "789", karyawan3),
];

// === LOGIN ===
function login() {
  const username = document.getElementById("username").value;
  const password = document.getElementById("password").value;
  const errorMsg = document.getElementById("errorMsg");

  const user = users.find(u => u.login(username, password));

  if (user) {
    document.getElementById("loginForm").classList.add("hidden");

    if (user.role === "admin") {
      document.getElementById("adminDashboard").classList.remove("hidden");
      tampilkanKaryawan();
    } else {
      document.getElementById("karyawanDashboard").classList.remove("hidden");
      tampilkanGaji(user.karyawan);
    }
  } else {
    errorMsg.textContent = "Nama pengguna atau kode salah!";
  }
}

// === TAMPILKAN GAJI KARYAWAN (DASHBOARD KARYAWAN) ===
function tampilkanGaji(k) {
  document.getElementById("namaKaryawan").textContent = k.nama;
  document.getElementById("nip").textContent = k.nip;
  document.getElementById("jabatan").textContent = k.jabatan.namaJabatan;
  document.getElementById("gajiPokok").textContent = k.gajiPokok.toLocaleString();
  document.getElementById("tunjangan").textContent = k.jabatan.tunjangan.toLocaleString();
  document.getElementById("potongan").textContent = k.jabatan.potongan.toLocaleString();
  document.getElementById("totalGaji").textContent = k.hitungGaji().toLocaleString();
}

// === TAMPILKAN DAFTAR KARYAWAN DI ADMIN ===
function tampilkanKaryawan() {
  const list = document.getElementById("daftarKaryawan");
  list.innerHTML = "";

  users
    .filter(u => u.role === "karyawan")
    .forEach(u => {
      const li = document.createElement("li");
      li.textContent = ${u.karyawan.nama} - ${u.karyawan.jabatan.namaJabatan};

      li.style.cursor = "pointer";
      li.onclick = () => tampilkanSlipAdmin(u.karyawan);

      list.appendChild(li);
    });
}

// === TAMPILKAN SLIP GAJI UNTUK ADMIN ===
function tampilkanSlipAdmin(k) {
  document.getElementById("adminSlip").classList.remove("hidden");

  document.getElementById("aNama").textContent = k.nama;
  document.getElementById("aNip").textContent = k.nip;
  document.getElementById("aJabatan").textContent = k.jabatan.namaJabatan;
  document.getElementById("aGajiPokok").textContent = k.gajiPokok.toLocaleString();
  document.getElementById("aTunjangan").textContent = k.jabatan.tunjangan.toLocaleString();
  document.getElementById("aPotongan").textContent = k.jabatan.potongan.toLocaleString();
  document.getElementById("aTotal").textContent = k.hitungGaji().toLocaleString();
}

// === KEMBALI DARI SLIP GAJI KE DAFTAR ===
function kembaliAdmin() {
  document.getElementById("adminSlip").classList.add("hidden");
}

// === TAMBAH KARYAWAN BARU ===
function tambahKaryawan() {
  const nama = document.getElementById("namaBaru").value.trim();
  const jabatanNama = document.getElementById("jabatanBaru").value;
  const msg = document.getElementById("msgTambah");

  if (!nama || !jabatanNama) {
    msg.style.color = "red";
    msg.textContent = "Nama dan jabatan harus diisi!";
    return;
  }

  const nip = Math.floor(100000 + Math.random() * 900000).toString();

  let jabatanObj;
  if (jabatanNama === "Staff IT") jabatanObj = new Jabatan("Staff IT", 500000, 100000);
  if (jabatanNama === "Manager") jabatanObj = new Jabatan("Manager", 1000000, 200000);
  if (jabatanNama === "Admin") jabatanObj = new Jabatan("Admin", 300000, 50000);

  const gajiPokok =
    jabatanNama === "Manager" ? 5000000 :
    jabatanNama === "Staff IT" ? 3000000 :
    jabatanNama === "Admin" ? 2800000 : 0;

  const karyawanBaru = new Karyawan(nama, nip, jabatanObj, gajiPokok);
  const userBaru = new User(nama, "123", karyawanBaru);

  users.push(userBaru);

  msg.style.color = "green";
  msg.textContent = Karyawan "${nama}" berhasil ditambahkan! (Username: ${nama}, Password: 123, NIP: ${nip});

  tampilkanKaryawan();

  document.getElementById("namaBaru").value = "";
  document.getElementById("jabatanBaru").value = "";
}

// === LOGOUT ===
function logout() {
  document.getElementById("loginForm").classList.remove("hidden");
  document.getElementById("adminDashboard").classList.add("hidden");
  document.getElementById("karyawanDashboard").classList.add("hidden");
  document.getElementById("adminSlip").classList.add("hidden");

  document.getElementById("username").value = "";
  document.getElementById("password").value = "";
}
