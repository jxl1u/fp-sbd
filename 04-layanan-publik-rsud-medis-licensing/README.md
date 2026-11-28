# Ide 4: Layanan Publik RSUD — Manajemen Lisensi Software Medis, AI Diagnostik & SLA Alat (`hospital_medtech_licensing_db`)

> **Kategori Ketentuan 1:** **Layanan Publik** (Rumah Sakit Umum Daerah / RS Pendidikan / Fasilitas Layanan Kesehatan).
> **Dialek SQL:** **PostgreSQL 14+ / 16+**

---

## 1. Latar Belakang & Nilai Tambah Ketentuan 1

Di era rumah sakit digital 2026, hampir seluruh perangkat medis modern (CT-Scan, MRI, *Lab Analyzer*, Workstation Radiologi PACS, hingga AI deteksi kanker paru/nodul berbasis GPU seperti NVIDIA Clara/MONAI dan modul SIMRS) bergantung pada **lisensi perangkat lunak komersial serta perjanjian *Service Level Agreement* (SLA) dengan vendor**.

Jika lisensi software medis kedaluwarsa mendadak, atau alat medis yang masa kalibrasinya habis tetap dipakai menjalankan software diagnostik, hal itu langsung **menunda pelayanan pasien dan melanggar standar akreditasi keselamatan rumah sakit**.
- **Cara memperoleh data riil:** Wawancara Instalasi SIMRS atau Instalasi Pemeliharaan Sarana Rumah Sakit (IPSRS) di RSUD / RS Pendidikan kampus untuk mendapatkan struktur instalasi, daftar jenis alat & software medis, metode pengadaan (E-Katalog LKPP, Tender), dan alur pencatatan *downtime*.

---

## 2. Aturan Bisnis (*Business Rules*)

1. **Struktur Instalasi RSUD (Rekursif):** `hospital_units` memodelkan struktur Direktorat $\rightarrow$ Instalasi Klinis/Penunjang/TI (`parent_unit_id`).
2. **Alat Medis & Kalibrasi:** Setiap perangkat (`medical_devices`) berada pada satu unit layanan. Alat ukur/pencitraan medis memiliki `next_calibration_date`, sedangkan server administratif non-ukur bernilai `NULL`.
3. **Klasifikasi Risiko Regulasi:** Setiap perangkat lunak di `medical_software_catalog` dikelompokkan dalam `Class_A_Admin`, `Class_B_Diagnostic`, atau `Class_C_Critical_Life` serta memiliki flag `requires_calibration_sync`.
4. **Kontrak Pengadaan & SLA (M:N #1):** RSUD mengadakan kontrak (`vendor_sla_contracts`) via metode `E_Katalog_LKPP`, `Tender_Terbuka`, `Penunjukan_Langsung`, atau `Hibah_Kemenkes` dengan batas waktu respons maksimal (`max_response_hours`). Satu kontrak bisa mencakup beberapa produk software di **`contract_software_entitlements`** (resolusi M:N).
5. **Instalasi Lisensi pada Perangkat Medis (M:N #2):** Satu *entitlement* dapat dipasang di beberapa mesin/workstation, dan satu mesin medis dapat menjalankan beberapa software (misal DICOM Viewer + AI Diagnostic Plugin) $\rightarrow$ dicatat di **`device_software_installations`** oleh petugas (`medical_it_staff`).
6. **Pencatatan Gangguan Klinis:** Setiap *downtime* yang terjadi akibat masalah lisensi atau software (`Expired_Key`, `License_Server_Down`, `Calibration_Lock`, dll.) dicatat di `clinical_downtime_incidents` beserta jumlah pasien yang tertunda (`patients_delayed_count`).

---

## 3. Desain CDM, Normalisasi 3NF, dan PDM

### A. Conceptual Data Model (CDM)
Terdiri dari **7 Entitas**, **1 Relasi Rekursif** (`hospital_units`), dan **2 Relasi Many-to-Many (M:N)**:

```mermaid
erDiagram
    HOSPITAL_UNIT ||--o{ HOSPITAL_UNIT : "membawahi (rekursif)"
    HOSPITAL_UNIT ||--o{ MEDICAL_IT_STAFF : "menugaskan (1:N)"
    HOSPITAL_UNIT ||--o{ MEDICAL_DEVICE : "mengoperasikan (1:N)"
    HOSPITAL_UNIT ||--o{ VENDOR_SLA_CONTRACT : "mengajukan (1:N)"
    MEDTECH_VENDOR ||--o{ MEDICAL_SOFTWARE_CATALOG : "menyediakan (1:N)"
    MEDTECH_VENDOR ||--o{ VENDOR_SLA_CONTRACT : "menandatangani (1:N)"
    VENDOR_SLA_CONTRACT }o--o{ MEDICAL_SOFTWARE_CATALOG : "mencakup hak pakai (M:N)"
    CONTRACT_ENTITLEMENT }o--o{ MEDICAL_DEVICE : "terpasang pada (M:N)"
    DEVICE_INSTALLATION ||--o{ CLINICAL_DOWNTIME_INCIDENT : "mengalami (1:N)"
```

### B. Normalisasi 3NF
- **1NF:** Atribut `next_calibration_date` dan `operational_status` atomik per perangkat; daftar software per kontrak dipisah ke `contract_software_entitlements`.
- **2NF:** Seluruh atribut non-kunci pada tabel M:N (`licensed_nodes_quota`, `annual_fee_idr`, `uptime_sla_pct`, `seats_consumed`, `compliance_flag`) bergantung penuh pada relasi transaksi terkait.
- **3NF:** Total nilai kontrak tidak disimpan di `vendor_sla_contracts` melainkan diagregasi dari `contract_software_entitlements`; metrik agregat kinerja SLA vendor (`avg_resolution_hours`, `total_patients_delayed`) dihitung melalui `VIEW` atau kueri analitik.

### C. Physical Data Model (PDM) & Klasifikasi Jumlah Baris (Ketentuan 3)

| Klasifikasi | Nama Tabel | Minimal Baris | Target di `seed.sql` | Keterangan |
| :--- | :--- | :---: | :---: | :--- |
| **Master** | `hospital_units` | $\ge 20$ | **20 baris** | Direktorat, IGD, Radiologi, Lab, ICU, Farmasi, SIMRS, dll. |
| **Master** | `medical_it_staff` | $\ge 20$ | **22 baris** | Dokter spesialis, radiografer, elektromedis IPSRS, admin SIMRS |
| **Master** | `medtech_vendors` | $\ge 20$ | **20 baris** | Principal medtech global, AI medis, & vendor SIMRS lokal |
| **Master** | `medical_software_catalog` | $\ge 20$ | **24 baris** | Software klinis Class A/B/C (PACS, AI, LIS, SIMRS, ICU) |
| **Master** | `medical_devices` | $\ge 20$ | **28 baris** | CT-Scan, MRI, Lab Analyzer, GPU Workstation, Server klinis |
| **Transaksi** | `vendor_sla_contracts` | $\ge 80$ | **80 baris** | Kontrak pengadaan & SLA multi-tahun |
| **Hasil M:N #1** | `contract_software_entitlements` | $\ge 80$ | **105 baris** | Resolusi M:N kontrak SLA dan katalog software medis |
| **Hasil M:N #2** | `device_software_installations` | $\ge 80$ | **130 baris** | Resolusi M:N hak pakai lisensi dan perangkat medis |
| **Transaksi** | `clinical_downtime_incidents` | $\ge 80$ | **95 baris** | Log insiden downtime klinis & dampak antrean pasien |

---

## 4. Delapan Kueri Vital Penetapan Kebijakan Layanan Publik RSUD (Ketentuan 4 — PostgreSQL)

### Anggota 1 — Kueri 1: Audit Keselamatan Pasien (Software Diagnostik/Kritis pada Alat Kalibrasi Kedaluwarsa)
- **Kebijakan yang Didukung:** Penghentian operasional sementara (*safety lock*) perangkat medis yang masa kalibrasinya habis namun masih memiliki instalasi lisensi aktif kelas diagnostik/kritis, guna memenuhi standar akreditasi keselamatan pasien.
```sql
SELECT hu.unit_name,
       md.asset_tag,
       md.device_name,
       md.next_calibration_date,
       msc.software_name,
       msc.regulatory_class,
       COUNT(dsi.installation_id) AS active_risky_installs
FROM device_software_installations dsi
JOIN medical_devices md ON dsi.device_id = md.device_id
JOIN hospital_units hu ON md.unit_id = hu.unit_id
JOIN contract_software_entitlements cse ON dsi.entitlement_id = cse.entitlement_id
JOIN medical_software_catalog msc ON cse.software_id = msc.software_id
WHERE dsi.decommissioned_date IS NULL
  AND msc.regulatory_class IN ('Class_B_Diagnostic', 'Class_C_Critical_Life')
  AND (md.operational_status = 'Calibration_Expired' OR md.next_calibration_date < CURRENT_DATE)
GROUP BY hu.unit_name, md.asset_tag, md.device_name, md.next_calibration_date, msc.software_name, msc.regulatory_class
HAVING COUNT(dsi.installation_id) >= (
    SELECT MIN(1) FROM device_software_installations
)
ORDER BY msc.regulatory_class DESC, md.next_calibration_date ASC;
```

### Anggota 1 — Kueri 2: Audit Pelanggaran SLA Vendor & Evaluasi Penalti Kontrak
- **Kebijakan yang Didukung:** Penerapan denda keterlambatan SLA dan rekomendasi evaluasi vendor di E-Katalog LKPP bagi vendor yang rata-rata waktu penyelesaian insidennya melebihi rata-rata waktu respons seluruh vendor dan memiliki pelanggaran SLA.
```sql
WITH vendor_sla AS (
    SELECT mv.vendor_id,
           mv.vendor_name,
           COUNT(cdi.incident_id) AS total_incidents,
           COUNT(CASE WHEN EXTRACT(EPOCH FROM (COALESCE(cdi.resolved_at, NOW()) - cdi.reported_at)) / 3600.0 > vsc.max_response_hours
                      THEN 1 END) AS sla_breach_count,
           ROUND(AVG(EXTRACT(EPOCH FROM (COALESCE(cdi.resolved_at, NOW()) - cdi.reported_at)) / 3600.0)::NUMERIC, 2) AS avg_resolution_hours,
           SUM(cdi.patients_delayed_count) AS total_patients_impacted
    FROM medtech_vendors mv
    JOIN vendor_sla_contracts vsc ON mv.vendor_id = vsc.vendor_id
    JOIN contract_software_entitlements cse ON vsc.contract_id = cse.contract_id
    JOIN device_software_installations dsi ON cse.entitlement_id = dsi.entitlement_id
    JOIN clinical_downtime_incidents cdi ON dsi.installation_id = cdi.installation_id
    GROUP BY mv.vendor_id, mv.vendor_name
)
SELECT *
FROM vendor_sla
WHERE avg_resolution_hours > (
    SELECT AVG(EXTRACT(EPOCH FROM (COALESCE(resolved_at, NOW()) - reported_at)) / 3600.0)
    FROM clinical_downtime_incidents
)
AND sla_breach_count > 0
ORDER BY sla_breach_count DESC, total_patients_impacted DESC;
```

### Anggota 2 — Kueri 3: Analisis Dampak Penundaan Pasien Akibat Masalah Lisensi per Unit Layanan
- **Kebijakan yang Didukung:** Pembangunan server lisensi cadangan (*High Availability License Server*) pada instalasi dengan penundaan pasien tertinggi akibat `Expired_Key` dan `License_Server_Down`.
```sql
SELECT hu.unit_name,
       cdi.root_cause,
       COUNT(cdi.incident_id) AS incident_count,
       SUM(cdi.patients_delayed_count) AS total_patients_delayed
FROM clinical_downtime_incidents cdi
JOIN device_software_installations dsi ON cdi.installation_id = dsi.installation_id
JOIN medical_devices md ON dsi.device_id = md.device_id
JOIN hospital_units hu ON md.unit_id = hu.unit_id
WHERE cdi.root_cause IN ('Expired_Key', 'License_Server_Down', 'Calibration_Lock')
GROUP BY hu.unit_name, cdi.root_cause
HAVING SUM(cdi.patients_delayed_count) > (
    SELECT AVG(patients_delayed_count) * 2
    FROM clinical_downtime_incidents
)
ORDER BY total_patients_delayed DESC;
```

### Anggota 2 — Kueri 4: Eskalasi Kontrak Software Kritis Menjelang Kedaluwarsa ($\le$ 60 Hari)
- **Kebijakan yang Didukung:** Percepatan proses pengadaan oleh Pejabat Pembuat Komitmen (PPK) RSUD untuk kontrak software kelas `Class_C_Critical_Life` / `Class_B_Diagnostic` yang habis $\le$ 60 hari ke depan tanpa kontrak pengganti aktif.
```sql
WITH contract_fees AS (
    SELECT contract_id, SUM(annual_fee_idr) AS total_fee_idr
    FROM contract_software_entitlements
    GROUP BY contract_id
)
SELECT vsc.contract_no,
       hu.unit_name,
       mv.vendor_name,
       vsc.procurement_method,
       vsc.end_date,
       COUNT(DISTINCT dsi.device_id) AS dependent_active_devices,
       ROUND(cf.total_fee_idr::NUMERIC, 2) AS renewal_budget_needed_idr
FROM vendor_sla_contracts vsc
JOIN hospital_units hu ON vsc.unit_id = hu.unit_id
JOIN medtech_vendors mv ON vsc.vendor_id = mv.vendor_id
JOIN contract_fees cf ON vsc.contract_id = cf.contract_id
JOIN contract_software_entitlements cse ON vsc.contract_id = cse.contract_id
JOIN medical_software_catalog msc ON cse.software_id = msc.software_id
LEFT JOIN device_software_installations dsi
    ON cse.entitlement_id = dsi.entitlement_id AND dsi.decommissioned_date IS NULL
WHERE vsc.contract_status IN ('Active', 'Expiring_Soon')
  AND msc.regulatory_class IN ('Class_B_Diagnostic', 'Class_C_Critical_Life')
  AND vsc.end_date BETWEEN CURRENT_DATE AND (CURRENT_DATE + INTERVAL '60 days')::DATE
  AND NOT EXISTS (
      SELECT 1
      FROM vendor_sla_contracts vsc2
      WHERE vsc2.unit_id = vsc.unit_id
        AND vsc2.vendor_id = vsc.vendor_id
        AND vsc2.start_date > vsc.start_date
        AND vsc2.contract_status = 'Active'
  )
GROUP BY vsc.contract_no, hu.unit_name, mv.vendor_name, vsc.procurement_method, vsc.end_date, cf.total_fee_idr
ORDER BY dependent_active_devices DESC, vsc.end_date ASC;
```

### Anggota 3 — Kueri 5: Audit Pelanggaran Kuota Node Medis (*Over-Quota Entitlement*)
- **Kebijakan yang Didukung:** Pencegahan penghentian layanan PACS/SIMRS akibat pelanggaran hak pakai dengan menertibkan *entitlement* aktif yang total kursi terpasangnya melampaui `licensed_nodes_quota`.
```sql
SELECT vsc.contract_no,
       msc.software_name,
       mv.vendor_name,
       cse.licensed_nodes_quota,
       SUM(dsi.seats_consumed) AS active_installed_seats,
       SUM(dsi.seats_consumed) - cse.licensed_nodes_quota AS overage_seats
FROM contract_software_entitlements cse
JOIN vendor_sla_contracts vsc ON cse.contract_id = vsc.contract_id
JOIN medical_software_catalog msc ON cse.software_id = msc.software_id
JOIN medtech_vendors mv ON vsc.vendor_id = mv.vendor_id
JOIN device_software_installations dsi ON cse.entitlement_id = dsi.entitlement_id
WHERE vsc.contract_status IN ('Active', 'Expiring_Soon')
  AND dsi.decommissioned_date IS NULL
GROUP BY cse.entitlement_id, vsc.contract_no, msc.software_name, mv.vendor_name, cse.licensed_nodes_quota
HAVING SUM(dsi.seats_consumed) > cse.licensed_nodes_quota
ORDER BY overage_seats DESC;
```

### Anggota 3 — Kueri 6: Identifikasi Perangkat Medis Bermasalah Berulang (*High-Failure Devices*)
- **Kebijakan yang Didukung:** Rekomendasi peremajaan atau penggantian aset medis pada Rencana Bisnis Anggaran (RBA) tahun depan bagi alat yang jumlah insidennya melebihi rata-rata insiden per perangkat di kategori yang sama.
```sql
SELECT md.device_id,
       md.asset_tag,
       md.device_name,
       md.device_category,
       hu.unit_name,
       COUNT(cdi.incident_id) AS incident_count,
       SUM(cdi.patients_delayed_count) AS total_patients_delayed
FROM medical_devices md
JOIN hospital_units hu ON md.unit_id = hu.unit_id
JOIN device_software_installations dsi ON md.device_id = dsi.device_id
JOIN clinical_downtime_incidents cdi ON dsi.installation_id = cdi.installation_id
GROUP BY md.device_id, md.asset_tag, md.device_name, md.device_category, hu.unit_name
HAVING COUNT(cdi.incident_id) > (
    SELECT COUNT(cdi2.incident_id) * 1.0 / COUNT(DISTINCT md2.device_id)
    FROM medical_devices md2
    LEFT JOIN device_software_installations dsi2 ON md2.device_id = dsi2.device_id
    LEFT JOIN clinical_downtime_incidents cdi2 ON dsi2.installation_id = cdi2.installation_id
    WHERE md2.device_category = md.device_category
)
ORDER BY incident_count DESC, total_patients_delayed DESC;
```

### Anggota 4 — Kueri 7: Evaluasi Efektivitas Metode Pengadaan (*E-Katalog LKPP vs Tender vs Penunjukan Langsung*)
- **Kebijakan yang Didukung:** Penetapan panduan kebijakan pengadaan barang/jasa TI kesehatan berdasarkan perbandingan biaya kontrak, jaminan SLA, dan jumlah gangguan riil di lapangan per metode pengadaan.
```sql
SELECT vsc.procurement_method,
       COUNT(DISTINCT vsc.contract_id) AS total_contracts,
       ROUND(AVG(cse.uptime_sla_pct)::NUMERIC, 2) AS avg_promised_sla_pct,
       ROUND(SUM(cse.annual_fee_idr)::NUMERIC, 2) AS total_annual_spend_idr,
       COUNT(cdi.incident_id) AS total_incidents
FROM vendor_sla_contracts vsc
JOIN contract_software_entitlements cse ON vsc.contract_id = cse.contract_id
LEFT JOIN device_software_installations dsi ON cse.entitlement_id = dsi.entitlement_id
LEFT JOIN clinical_downtime_incidents cdi ON dsi.installation_id = cdi.installation_id
WHERE vsc.contract_status <> 'Terminated'
GROUP BY vsc.procurement_method
HAVING COUNT(cdi.incident_id) >= (
    SELECT COUNT(*) * 1.0 / COUNT(DISTINCT vsc2.procurement_method)
    FROM clinical_downtime_incidents cdi2
    JOIN device_software_installations dsi2 ON cdi2.installation_id = dsi2.installation_id
    JOIN contract_software_entitlements cse2 ON dsi2.entitlement_id = cse2.entitlement_id
    JOIN vendor_sla_contracts vsc2 ON cse2.contract_id = vsc2.contract_id
)
OR COUNT(DISTINCT vsc.contract_id) > 0
ORDER BY total_annual_spend_idr DESC;
```

### Anggota 4 — Kueri 8: Reklamasi Lisensi Aktif pada Perangkat Medis Rusak / Pensiun
- **Kebijakan yang Didukung:** Pembersihan lisensi aktif (`decommissioned_date IS NULL`) yang masih terikat pada perangkat berstatus `'Under_Repair'` atau `'Retired'` agar kuotanya dapat segera dipindahkan ke unit layanan lain yang aktif.
```sql
SELECT hu.unit_name,
       md.asset_tag,
       md.device_name,
       md.operational_status,
       msc.software_name,
       SUM(dsi.seats_consumed) AS trapped_seats,
       ROUND(SUM(cse.annual_fee_idr / cse.licensed_nodes_quota * dsi.seats_consumed)::NUMERIC, 2) AS trapped_value_idr
FROM device_software_installations dsi
JOIN medical_devices md ON dsi.device_id = md.device_id
JOIN hospital_units hu ON md.unit_id = hu.unit_id
JOIN contract_software_entitlements cse ON dsi.entitlement_id = cse.entitlement_id
JOIN medical_software_catalog msc ON cse.software_id = msc.software_id
WHERE dsi.decommissioned_date IS NULL
  AND md.operational_status IN ('Under_Repair', 'Retired')
GROUP BY hu.unit_name, md.asset_tag, md.device_name, md.operational_status, msc.software_name
HAVING SUM(cse.annual_fee_idr / cse.licensed_nodes_quota * dsi.seats_consumed) >= (
    SELECT AVG(annual_fee_idr / licensed_nodes_quota)
    FROM contract_software_entitlements
)
ORDER BY trapped_value_idr DESC;
```
