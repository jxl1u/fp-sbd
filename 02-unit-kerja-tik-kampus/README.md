# Ide 2: Unit Kerja TIK & Lab Komputasi Kampus — Manajemen Lisensi Komersial (`campus_it_licensing_db`)

> **Kategori Ketentuan 1:** **Unit Kerja Nyata** (UPT Teknologi Informasi & Komunikasi / Direktorat TI / Laboratorium Komputasi Kampus).
> **Dialek SQL:** **PostgreSQL 14+ / 16+**

---

## 1. Mengapa Ide Ini Sangat Direkomendasikan untuk Ketentuan 1?

Dari seluruh kategori yang disebutkan dalam ketentuan tugas, **Unit Kerja di lingkungan kampus sendiri** adalah pilihan yang paling mudah dibuktikan keaslian datanya:
- **Akses Data Riil Mudah:** Anda dapat langsung mewawancarai staf admin UPT TIK atau kepala laboratorium komputer/riset fakultas untuk mendapatkan daftar riil perangkat lunak komersial yang dilanggan kampus (misal Microsoft Campus Agreement, NVIDIA GPU Lab, MATLAB Campus-Wide, JetBrains, Autodesk, SPSS), struktur fakultas/prodi/lab, spesifikasi server/PC lab, serta prosedur peminjaman lisensi untuk dosen dan mahasiswa.
- **Berbeda & Lebih Modern dari Proyek Kampus Biasa:** Kelompok lain umumnya membuat SIAKAD, presensi, atau peminjaman ruangan. Mengelola **lisensi komersial & alokasi sumber daya GPU riset kampus** jauh lebih teknis, unik, dan menyentuh langsung persoalan pemborosan anggaran kampus (*license waste*).

---

## 2. Aturan Bisnis (*Business Rules*)

1. **Hierarki Unit Kerja Kampus:** Tabel `departments` bersifat rekursif (`parent_dept_id`), memodelkan Fakultas $\rightarrow$ Departemen/Prodi $\rightarrow$ Lab Riset serta Unit Pusat seperti UPT TIK.
2. **Sivitas Akademika & Status Aktif:** Mahasiswa, dosen, peneliti, dan asisten lab (`academic_members`) terikat pada satu departemen dan memiliki status akademik (`Active`, `Graduated`, `On_Leave`, `Resigned`). Saat berstatus `Graduated` atau `Resigned`, seharusnya seluruh kursi lisensi `Named-User` mereka otomatis dicabut.
3. **Pengadaan Kontrak & Multi-Produk (M:N #1):** Unit pengusul menandatangani `procurement_contracts` dengan `software_vendors` menggunakan sumber dana tertentu (`APBN_BOPTN`, `Mandiri_PNBP`, `Hibah_Riset`, `Kerjasama_Industri`). Satu kontrak dapat mencakup beberapa perangkat lunak sekaligus di `contract_software_items` (resolusi M:N).
4. **Distribusi Lisensi Personal (M:N #2):** Item lisensi dapat dialokasikan ke banyak anggota sivitas akademika untuk keperluan `Praktikum`, `Skripsi_Tesis`, `Riset_Hibah`, atau `Operasional_Unit` di tabel `user_seat_assignments`.
5. **Deployment pada Node Komputasi Lab (M:N #3):** Item lisensi *Floating/Node-Locked/GPU* diinstal pada perangkat lab (`lab_compute_nodes`) dan dicatat pada `node_deployments_logs` lengkap dengan `seats_reserved`, `last_active_at`, serta `monthly_usage_hours`.
6. **Kesesuaian Spesifikasi Hardware:** Perangkat lunak dengan `requires_gpu = TRUE` (misalnya NVIDIA AI Enterprise, Omniverse, CUDA Toolkit Pro) hanya boleh dipasang pada node yang memiliki GPU diskrit (`gpu_model IS NOT NULL`).

---

## 3. Desain CDM, Normalisasi 3NF, dan PDM

### A. Conceptual Data Model (CDM)
CDM terdiri dari **6 Entitas Master/Transaksi Inti** dengan **1 Relasi Rekursif** dan **3 Relasi Many-to-Many (M:N)**:

```mermaid
erDiagram
    DEPARTMENT ||--o{ DEPARTMENT : "membawahi (rekursif)"
    DEPARTMENT ||--o{ ACADEMIC_MEMBER : "menaungi (1:N)"
    DEPARTMENT ||--o{ LAB_COMPUTE_NODE : "memiliki aset (1:N)"
    DEPARTMENT ||--o{ PROCUREMENT_CONTRACT : "mengajukan (1:N)"
    SOFTWARE_VENDOR ||--o{ SOFTWARE_CATALOG : "memproduksi (1:N)"
    SOFTWARE_VENDOR ||--o{ PROCUREMENT_CONTRACT : "menandatangani (1:N)"
    PROCUREMENT_CONTRACT }o--o{ SOFTWARE_CATALOG : "mencakup item (M:N)"
    CONTRACT_SOFTWARE_ITEM }o--o{ ACADEMIC_MEMBER : "dialokasikan ke (M:N)"
    CONTRACT_SOFTWARE_ITEM }o--o{ LAB_COMPUTE_NODE : "diinstal pada (M:N)"
```

### B. Normalisasi 3NF
- **1NF:** Seluruh atribut bersifat atomik (spesifikasi GPU & RAM node dipisah kolomnya; daftar software dalam kontrak dipisah menjadi baris di `contract_software_items`).
- **2NF:** Tabel penghubung `contract_software_items`, `user_seat_assignments`, dan `node_deployments_logs` memiliki PK tunggal dan atribut non-kunci yang sepenuhnya bergantung pada transaksi relasinya.
- **3NF:** Nilai total pengeluaran kontrak tidak disimpan di `procurement_contracts` melainkan diagregasi dari `contract_software_items.negotiated_annual_idr`. Demikian pula, nama vendor tidak diulang di tabel kontrak atau log deployment melainkan dirujuk melalui `vendor_id`.

### C. Physical Data Model (PDM) & Target Jumlah Baris (Ketentuan 3)

| Klasifikasi | Nama Tabel | Minimal Baris | Target di `seed.sql` | Keterangan |
| :--- | :--- | :---: | :---: | :--- |
| **Master** | `departments` | $\ge 20$ | **20 baris** | Unit kerja TIK, fakultas, prodi, dan lab riset |
| **Master** | `academic_members` | $\ge 20$ | **28 baris** | Dosen, peneliti, mahasiswa TA, asisten lab, staf IT |
| **Master** | `software_vendors` | $\ge 20$ | **20 baris** | Microsoft, NVIDIA, MathWorks, JetBrains, Autodesk, dll. |
| **Master** | `software_catalog` | $\ge 20$ | **24 baris** | Produk spesifik kampus dengan flag `requires_gpu` |
| **Master** | `lab_compute_nodes` | $\ge 20$ | **35 baris** | Server GPU, workstation lab, PC praktikum, VM riset |
| **Transaksi** | `procurement_contracts` | $\ge 80$ | **80 baris** | Kontrak pengadaan multi-tahun & berbagai sumber dana |
| **Hasil M:N #1** | `contract_software_items` | $\ge 80$ | **110 baris** | Resolusi M:N kontrak dan katalog software |
| **Hasil M:N #2** | `user_seat_assignments` | $\ge 80$ | **130 baris** | Resolusi M:N item kontrak dan sivitas akademika |
| **Hasil M:N #3** | `node_deployments_logs` | $\ge 80$ | **140 baris** | Resolusi M:N item kontrak dan node perangkat lab |

---

## 4. Delapan Kueri Vital Penetapan Kebijakan Tata Kelola TI Kampus (Ketentuan 4 — PostgreSQL)

### Anggota 1 — Kueri 1: Pemulihan Kursi Lisensi pada Alumni / Pegawai Resign (*Cost Recovery & Security*)
- **Kebijakan yang Didukung:** Pencabutan otomatis (*auto-revocation*) lisensi software mahal (Microsoft 365 A5, JetBrains, NVIDIA Cloud) yang masih menempel pada mahasiswa yang sudah lulus (`Graduated`) atau pegawai yang `Resigned`.
```sql
SELECT d.dept_name,
       am.member_id,
       am.identity_number,
       am.full_name,
       am.academic_status,
       COUNT(usa.assignment_id) AS leaked_active_seats,
       ROUND(SUM(csi.negotiated_annual_idr / csi.seat_quota)::NUMERIC, 2) AS estimated_wasted_idr
FROM user_seat_assignments usa
JOIN academic_members am ON usa.member_id = am.member_id
JOIN departments d ON am.dept_id = d.dept_id
JOIN contract_software_items csi ON usa.item_id = csi.item_id
WHERE usa.assignment_status = 'Active'
  AND usa.revoked_date IS NULL
  AND am.academic_status IN ('Graduated', 'Resigned')
GROUP BY d.dept_name, am.member_id, am.identity_number, am.full_name, am.academic_status
HAVING COUNT(usa.assignment_id) >= (
    SELECT AVG(cnt)
    FROM (
        SELECT COUNT(*) AS cnt
        FROM user_seat_assignments
        WHERE assignment_status = 'Active'
        GROUP BY member_id
    ) sub
)
ORDER BY estimated_wasted_idr DESC;
```

### Anggota 1 — Kueri 2: Audit *Low-ROI Software* (Biaya Tinggi, Jam Pemakaian Lab Rendah)
- **Kebijakan yang Didukung:** Rasionalisasi anggaran tahunan kampus dengan menghentikan atau menurunkan kuota kontrak software yang biaya tahunannya di atas rata-rata namun jam pemakaian bulanannya di bawah rata-rata kampus.
```sql
WITH sw_roi AS (
    SELECT sc.software_id,
           sc.software_name,
           sv.vendor_name,
           ROUND(AVG(csi.negotiated_annual_idr)::NUMERIC, 2) AS avg_annual_cost_idr,
           ROUND(COALESCE(AVG(ndl.monthly_usage_hours), 0)::NUMERIC, 2) AS avg_monthly_hours
    FROM software_catalog sc
    JOIN software_vendors sv ON sc.vendor_id = sv.vendor_id
    JOIN contract_software_items csi ON sc.software_id = csi.software_id
    JOIN procurement_contracts pc ON csi.contract_id = pc.contract_id
    LEFT JOIN node_deployments_logs ndl
        ON csi.item_id = ndl.item_id AND ndl.uninstalled_at IS NULL
    WHERE pc.contract_status = 'Active'
    GROUP BY sc.software_id, sc.software_name, sv.vendor_name
)
SELECT *
FROM sw_roi
WHERE avg_annual_cost_idr > (SELECT AVG(negotiated_annual_idr) FROM contract_software_items)
  AND avg_monthly_hours < (
      SELECT AVG(monthly_usage_hours)
      FROM node_deployments_logs
      WHERE uninstalled_at IS NULL
  )
ORDER BY avg_annual_cost_idr DESC;
```

### Anggota 2 — Kueri 3: Reklamasi Node & GPU Menganggur (*Idle Compute Reclamation*)
- **Kebijakan yang Didukung:** Pemindahan paksa (*reclaim*) lisensi node/GPU yang sudah lebih dari 60 hari tidak aktif digunakan di satu departemen agar dapat dialihkan ke lab lain yang kekurangan kuota.
```sql
SELECT d.dept_name,
       lcn.node_type,
       COUNT(DISTINCT lcn.node_id) AS idle_nodes_count,
       SUM(ndl.seats_reserved) AS reclaimable_seats
FROM node_deployments_logs ndl
JOIN lab_compute_nodes lcn ON ndl.node_id = lcn.node_id
JOIN departments d ON lcn.dept_id = d.dept_id
WHERE ndl.uninstalled_at IS NULL
  AND ndl.last_active_at < NOW() - INTERVAL '60 days'
GROUP BY d.dept_name, lcn.node_type
HAVING SUM(ndl.seats_reserved) >= (
    SELECT AVG(seats_reserved)
    FROM node_deployments_logs
    WHERE uninstalled_at IS NULL
)
ORDER BY reclaimable_seats DESC;
```

### Anggota 2 — Kueri 4: Audit Kepatuhan *Over-Quota* Gabungan (User + Node Lab)
- **Kebijakan yang Didukung:** Pencegahan pelanggaran hukum/denda audit dari vendor komersial dengan mendeteksi item kontrak yang total alokasi user aktif ditambah deployment node lab melebihi `seat_quota` kontrak.
```sql
SELECT pc.contract_code,
       sc.software_name,
       csi.seat_quota,
       COALESCE(ua.user_seats, 0) AS active_user_seats,
       COALESCE(nd.node_seats, 0) AS active_node_seats,
       (COALESCE(ua.user_seats, 0) + COALESCE(nd.node_seats, 0)) - csi.seat_quota AS excess_seats
FROM contract_software_items csi
JOIN procurement_contracts pc ON csi.contract_id = pc.contract_id
JOIN software_catalog sc ON csi.software_id = sc.software_id
LEFT JOIN (
    SELECT item_id, COUNT(*) AS user_seats
    FROM user_seat_assignments
    WHERE assignment_status = 'Active' AND revoked_date IS NULL
    GROUP BY item_id
) ua ON csi.item_id = ua.item_id
LEFT JOIN (
    SELECT item_id, SUM(seats_reserved) AS node_seats
    FROM node_deployments_logs
    WHERE uninstalled_at IS NULL
    GROUP BY item_id
) nd ON csi.item_id = nd.item_id
WHERE pc.contract_status = 'Active'
  AND (COALESCE(ua.user_seats, 0) + COALESCE(nd.node_seats, 0)) > csi.seat_quota
ORDER BY excess_seats DESC;
```

### Anggota 3 — Kueri 5: Peringatan Kontrak Kritis Menjelang Kedaluwarsa ($\le$ 60 Hari) & Dampak Pengguna
- **Kebijakan yang Didukung:** Percepatan proses pengadaan ulang (*emergency procurement*) untuk kontrak yang akan habis $\le$ 60 hari tanpa kontrak pengganti, diprioritaskan berdasarkan banyaknya dosen/mahasiswa yang akan terdampak.
```sql
WITH contract_values AS (
    SELECT contract_id, SUM(negotiated_annual_idr) AS total_value_idr
    FROM contract_software_items
    GROUP BY contract_id
)
SELECT pc.contract_code,
       d.dept_name,
       sv.vendor_name,
       pc.funding_source,
       pc.end_date,
       COUNT(DISTINCT usa.member_id) AS impacted_active_users,
       ROUND(cv.total_value_idr::NUMERIC, 2) AS contract_value_idr
FROM procurement_contracts pc
JOIN departments d ON pc.dept_id = d.dept_id
JOIN software_vendors sv ON pc.vendor_id = sv.vendor_id
JOIN contract_values cv ON pc.contract_id = cv.contract_id
JOIN contract_software_items csi ON pc.contract_id = csi.contract_id
LEFT JOIN user_seat_assignments usa
    ON csi.item_id = usa.item_id AND usa.assignment_status = 'Active'
WHERE pc.contract_status IN ('Active', 'Pending_Renewal')
  AND pc.end_date BETWEEN CURRENT_DATE AND (CURRENT_DATE + INTERVAL '60 days')::DATE
  AND NOT EXISTS (
      SELECT 1
      FROM procurement_contracts pc2
      WHERE pc2.dept_id = pc.dept_id
        AND pc2.vendor_id = pc.vendor_id
        AND pc2.start_date > pc.start_date
        AND pc2.contract_status = 'Active'
  )
GROUP BY pc.contract_code, d.dept_name, sv.vendor_name, pc.funding_source, pc.end_date, cv.total_value_idr
ORDER BY impacted_active_users DESC, pc.end_date ASC;
```

### Anggota 3 — Kueri 6: Pemerataan Subsidi Anggaran Lisensi per Anggota Aktif Antar Departemen
- **Kebijakan yang Didukung:** Kebijakan realokasi anggaran UPT TIK untuk mendeteksi departemen yang menyerap belanja lisensi per anggota aktif jauh melampaui rata-rata universitas.
```sql
WITH dept_spend_stats AS (
    SELECT d.dept_id,
           d.dept_name,
           COUNT(DISTINCT am.member_id) AS active_members,
           ROUND(COALESCE(dept_cost.total_cost, 0)::NUMERIC, 2) AS total_annual_spend_idr,
           ROUND((COALESCE(dept_cost.total_cost, 0) / NULLIF(COUNT(DISTINCT am.member_id), 0))::NUMERIC, 2) AS spend_per_member_idr
    FROM departments d
    JOIN academic_members am ON d.dept_id = am.dept_id AND am.academic_status = 'Active'
    LEFT JOIN (
        SELECT pc.dept_id, SUM(csi.negotiated_annual_idr) AS total_cost
        FROM procurement_contracts pc
        JOIN contract_software_items csi ON pc.contract_id = csi.contract_id
        WHERE pc.contract_status = 'Active'
        GROUP BY pc.dept_id
    ) dept_cost ON d.dept_id = dept_cost.dept_id
    GROUP BY d.dept_id, d.dept_name, dept_cost.total_cost
)
SELECT *
FROM dept_spend_stats
WHERE spend_per_member_idr > (
    (SELECT SUM(csi2.negotiated_annual_idr)
     FROM contract_software_items csi2
     JOIN procurement_contracts pc2 ON csi2.contract_id = pc2.contract_id
     WHERE pc2.contract_status = 'Active')
    /
    (SELECT COUNT(*)
     FROM academic_members
     WHERE academic_status = 'Active')
)
ORDER BY spend_per_member_idr DESC;
```

### Anggota 4 — Kueri 7: Audit Kesalahan Provisioning Hardware (Software GPU pada Node Non-GPU)
- **Kebijakan yang Didukung:** Penegakan SOP instalasi lab dengan mengidentifikasi node yang menjalankan software wajib GPU (`requires_gpu = TRUE`) padahal node tidak memiliki GPU atau RAM-nya kurang memadai.
```sql
SELECT d.dept_name,
       lcn.node_code,
       lcn.node_type,
       COALESCE(lcn.gpu_model, 'NO_GPU') AS gpu_model,
       lcn.ram_gb,
       sc.software_name,
       COUNT(ndl.deployment_id) AS mismatched_deployments
FROM node_deployments_logs ndl
JOIN lab_compute_nodes lcn ON ndl.node_id = lcn.node_id
JOIN departments d ON lcn.dept_id = d.dept_id
JOIN contract_software_items csi ON ndl.item_id = csi.item_id
JOIN software_catalog sc ON csi.software_id = sc.software_id
WHERE ndl.uninstalled_at IS NULL
  AND sc.requires_gpu = TRUE
  AND (lcn.gpu_model IS NULL OR lcn.ram_gb < 16)
GROUP BY d.dept_name, lcn.node_code, lcn.node_type, lcn.gpu_model, lcn.ram_gb, sc.software_name
HAVING COUNT(ndl.deployment_id) >= (
    SELECT MIN(1) FROM node_deployments_logs
);
```

### Anggota 4 — Kueri 8: Evaluasi Ketergantungan Lisensi Vital pada Dana Hibah Riset
- **Kebijakan yang Didukung:** Mengidentifikasi vendor/software yang ketergantungannya pada dana `Hibah_Riset` melebihi rata-rata ketergantungan hibah seluruh kontrak kampus, agar UPT TIK menyiapkan skema transisi anggaran ke `APBN_BOPTN`/`Mandiri_PNBP` sebelum hibah berakhir.
```sql
WITH vendor_grant AS (
    SELECT sv.vendor_name,
           COUNT(DISTINCT pc.contract_id) AS total_contracts,
           ROUND(SUM(csi.negotiated_annual_idr)::NUMERIC, 2) AS total_spend_idr,
           ROUND(SUM(CASE WHEN pc.funding_source = 'Hibah_Riset' THEN csi.negotiated_annual_idr ELSE 0 END)::NUMERIC, 2) AS grant_funded_idr,
           ROUND((
               SUM(CASE WHEN pc.funding_source = 'Hibah_Riset' THEN csi.negotiated_annual_idr ELSE 0 END) * 100.0
               / NULLIF(SUM(csi.negotiated_annual_idr), 0)
           )::NUMERIC, 2) AS grant_dependency_pct
    FROM software_vendors sv
    JOIN procurement_contracts pc ON sv.vendor_id = pc.vendor_id
    JOIN contract_software_items csi ON pc.contract_id = csi.contract_id
    WHERE pc.contract_status <> 'Terminated'
    GROUP BY sv.vendor_id, sv.vendor_name
)
SELECT *
FROM vendor_grant
WHERE grant_dependency_pct > (
    SELECT SUM(CASE WHEN pc2.funding_source = 'Hibah_Riset' THEN csi2.negotiated_annual_idr ELSE 0 END) * 100.0
           / NULLIF(SUM(csi2.negotiated_annual_idr), 0)
    FROM procurement_contracts pc2
    JOIN contract_software_items csi2 ON pc2.contract_id = csi2.contract_id
    WHERE pc2.contract_status <> 'Terminated'
)
ORDER BY grant_dependency_pct DESC;
```
