# 50 Soal Latihan & Kunci Jawaban SQL — Ide 4 (`hospital_medtech_licensing_db`)

> **Dialek SQL:** **PostgreSQL 14+ / 16+** (sesuai `schema.sql` dan `seed.sql`).

---

## Level 1: Basic Query (`SELECT`, `WHERE`, `ORDER BY`, `LIMIT`, `DISTINCT`, `LIKE`, `BETWEEN`, `IS NULL`)

### Soal 1
Tampilkan seluruh perangkat lunak medis kelas risiko kritis (`'Class_C_Critical_Life'`) dengan harga katalog tahunan di atas `50000000` IDR, urutkan dari yang termahal.
```sql
SELECT software_id, software_code, software_name, clinical_domain, annual_list_idr
FROM medical_software_catalog
WHERE regulatory_class = 'Class_C_Critical_Life'
  AND annual_list_idr > 50000000
ORDER BY annual_list_idr DESC;
```

### Soal 2
Tampilkan daftar negara asal (`country_origin`) secara unik dari tabel `medtech_vendors`.
```sql
SELECT DISTINCT country_origin
FROM medtech_vendors
ORDER BY country_origin ASC;
```

### Soal 3
Cari perangkat medis yang namanya mengandung kata `'MRI'` atau `'CT'` serta berstatus `'Operational'` atau `'Calibration_Expired'`.
```sql
SELECT device_id, asset_tag, device_name, device_category, operational_status, next_calibration_date
FROM medical_devices
WHERE (device_name ILIKE '%MRI%' OR device_name ILIKE '%CT%')
  AND operational_status IN ('Operational', 'Calibration_Expired');
```

### Soal 4
Tampilkan 5 unit rumah sakit teratas tingkat direktorat (`parent_unit_id IS NULL`) beserta lokasi lantainya.
```sql
SELECT unit_code, unit_name, unit_category, floor_location
FROM hospital_units
WHERE parent_unit_id IS NULL
LIMIT 5;
```

### Soal 5
Tampilkan seluruh perangkat medis yang tidak memerlukan tanggal kalibrasi berkala (`next_calibration_date IS NULL`).
```sql
SELECT asset_tag, serial_number, device_name, device_category, operational_status
FROM medical_devices
WHERE next_calibration_date IS NULL;
```

### Soal 6
Tampilkan kontrak vendor pada tahun anggaran `2025` yang menggunakan metode `'E_Katalog_LKPP'` dan batas waktu respons maksimal (`max_response_hours`) $\le 4$ jam.
```sql
SELECT contract_no, unit_id, vendor_id, start_date, end_date, max_response_hours, contract_status
FROM vendor_sla_contracts
WHERE fiscal_year = 2025
  AND procurement_method = 'E_Katalog_LKPP'
  AND max_response_hours <= 4
ORDER BY start_date ASC;
```

### Soal 7
Tampilkan seluruh staf aktif (`active_flag = TRUE`) yang berperan sebagai `'Biomedical_Engineer'` atau `'SIMRS_Admin'`.
```sql
SELECT staff_id, nip_code, full_name, staff_role, email
FROM medical_it_staff
WHERE active_flag = TRUE
  AND staff_role IN ('Biomedical_Engineer', 'SIMRS_Admin')
ORDER BY full_name ASC;
```

### Soal 8
Tampilkan instalasi lisensi yang masih aktif terpasang (`decommissioned_date IS NULL`) namun memiliki `compliance_flag` selain `'Compliant'`.
```sql
SELECT installation_id, entitlement_id, device_id, installed_date, seats_consumed, compliance_flag
FROM device_software_installations
WHERE decommissioned_date IS NULL
  AND compliance_flag <> 'Compliant';
```

### Soal 9
Tampilkan 10 insiden downtime paling parah (`severity = 'Critical_Patient_Impact'`) yang menunda antara `5` hingga `100` pasien, urutkan dari penundaan pasien terbanyak.
```sql
SELECT incident_id, installation_id, reported_at, resolved_at, root_cause, patients_delayed_count
FROM clinical_downtime_incidents
WHERE severity = 'Critical_Patient_Impact'
  AND patients_delayed_count BETWEEN 5 AND 100
ORDER BY patients_delayed_count DESC
LIMIT 10;
```

### Soal 10
Tampilkan seluruh vendor yang sudah terverifikasi LKPP (`lkpp_verified = TRUE`) dan bertipe `'AI_Diagnostics'` atau `'SIMRS_Local'`.
```sql
SELECT vendor_id, vendor_name, country_origin, vendor_type, support_hotline
FROM medtech_vendors
WHERE lkpp_verified = TRUE
  AND vendor_type IN ('AI_Diagnostics', 'SIMRS_Local');
```

---

## Level 2: Aggregation, Grouping & Built-in Functions (`GROUP BY`, `HAVING`, `CASE WHEN`, Date)

### Soal 11
Hitung jumlah perangkat lunak dan rata-rata harga katalog per `clinical_domain` serta `regulatory_class`.
```sql
SELECT clinical_domain, regulatory_class,
       COUNT(*) AS software_count,
       ROUND(AVG(annual_list_idr)::NUMERIC, 2) AS avg_annual_list_idr
FROM medical_software_catalog
GROUP BY clinical_domain, regulatory_class
ORDER BY clinical_domain, avg_annual_list_idr DESC;
```

### Soal 12
Hitung jumlah perangkat medis per `device_category` dan `operational_status`.
```sql
SELECT device_category, operational_status, COUNT(*) AS device_count
FROM medical_devices
GROUP BY device_category, operational_status
ORDER BY device_category, device_count DESC;
```

### Soal 13
Hitung total insiden, jumlah insiden yang masih terbuka (`resolved_at IS NULL`), dan total pasien terdampak per `severity`.
```sql
SELECT severity,
       COUNT(*) AS total_incidents,
       COUNT(CASE WHEN resolved_at IS NULL THEN 1 END) AS open_incidents,
       SUM(patients_delayed_count) AS total_patients_delayed
FROM clinical_downtime_incidents
GROUP BY severity
ORDER BY total_patients_delayed DESC;
```

### Soal 14
Hitung jumlah kontrak SLA per `fiscal_year` dan `procurement_method`, tampilkan hanya kombinasi yang memiliki minimal 3 kontrak.
```sql
SELECT fiscal_year, procurement_method, COUNT(*) AS contract_count
FROM vendor_sla_contracts
GROUP BY fiscal_year, procurement_method
HAVING COUNT(*) >= 3
ORDER BY fiscal_year DESC, contract_count DESC;
```

### Soal 15
Hitung rata-rata dan maksimum waktu penyelesaian insiden (dalam jam) per `root_cause` untuk insiden yang sudah selesai (`resolved_at IS NOT NULL`).
```sql
SELECT root_cause,
       COUNT(*) AS resolved_count,
       ROUND(AVG(EXTRACT(EPOCH FROM (resolved_at - reported_at)) / 3600.0)::NUMERIC, 2) AS avg_resolution_hours,
       ROUND(MAX(EXTRACT(EPOCH FROM (resolved_at - reported_at)) / 3600.0)::NUMERIC, 2) AS max_resolution_hours
FROM clinical_downtime_incidents
WHERE resolved_at IS NOT NULL
GROUP BY root_cause
ORDER BY avg_resolution_hours DESC;
```

### Soal 16
Klasifikasikan SLA `uptime_sla_pct` pada `contract_software_entitlements`: `'Mission_Critical'` ($\ge 99.9\%$), `'High_Availability'` ($99.0\%–99.89\%$), dan `'Standard'` ($< 99.0\%$), lalu hitung jumlah item & total biayanya.
```sql
SELECT CASE
           WHEN uptime_sla_pct >= 99.90 THEN 'Mission_Critical'
           WHEN uptime_sla_pct >= 99.00 THEN 'High_Availability'
           ELSE 'Standard'
       END AS sla_tier,
       COUNT(*) AS entitlement_count,
       ROUND(SUM(annual_fee_idr)::NUMERIC, 2) AS total_fee_idr
FROM contract_software_entitlements
GROUP BY CASE
             WHEN uptime_sla_pct >= 99.90 THEN 'Mission_Critical'
             WHEN uptime_sla_pct >= 99.00 THEN 'High_Availability'
             ELSE 'Standard'
         END;
```

### Soal 17
Hitung jumlah insiden downtime per bulan (`YYYY-MM`) sepanjang tahun `2025`.
```sql
SELECT TO_CHAR(reported_at, 'YYYY-MM') AS incident_month,
       COUNT(*) AS total_incidents,
       SUM(patients_delayed_count) AS patients_delayed
FROM clinical_downtime_incidents
WHERE reported_at BETWEEN '2025-01-01 00:00:00' AND '2025-12-31 23:59:59'
GROUP BY TO_CHAR(reported_at, 'YYYY-MM')
ORDER BY incident_month ASC;
```

### Soal 18
Cari `device_id` yang memiliki lebih dari 2 instalasi lisensi aktif (`decommissioned_date IS NULL`) di tabel `device_software_installations`.
```sql
SELECT device_id,
       COUNT(*) AS active_installations,
       SUM(seats_consumed) AS total_seats_consumed
FROM device_software_installations
WHERE decommissioned_date IS NULL
GROUP BY device_id
HAVING COUNT(*) > 2;
```

### Soal 19
Hitung jumlah staf aktif per `staff_role` pada tabel `medical_it_staff`.
```sql
SELECT staff_role, COUNT(*) AS active_staff_count
FROM medical_it_staff
WHERE active_flag = TRUE
GROUP BY staff_role
ORDER BY active_staff_count DESC;
```

### Soal 20
Hitung total kuota node dan total biaya tahunan pada `contract_software_entitlements` untuk setiap `contract_id` yang total biayanya di atas `100000000` IDR.
```sql
SELECT contract_id,
       COUNT(*) AS software_items,
       SUM(licensed_nodes_quota) AS total_nodes_quota,
       ROUND(SUM(annual_fee_idr)::NUMERIC, 2) AS total_annual_fee_idr
FROM contract_software_entitlements
GROUP BY contract_id
HAVING SUM(annual_fee_idr) > 100000000
ORDER BY total_annual_fee_idr DESC;
```

---

## Level 3: Multi-Table Joins (`INNER JOIN`, `LEFT JOIN`, `SELF JOIN`, Anti-Join)

### Soal 21
Tampilkan nomor kontrak, nama unit rumah sakit, nama vendor, metode pengadaan, dan tanggal berakhir untuk semua kontrak berstatus `'Active'`.
```sql
SELECT vsc.contract_no, hu.unit_name, mv.vendor_name,
       vsc.procurement_method, vsc.end_date
FROM vendor_sla_contracts vsc
JOIN hospital_units hu ON vsc.unit_id = hu.unit_id
JOIN medtech_vendors mv ON vsc.vendor_id = mv.vendor_id
WHERE vsc.contract_status = 'Active'
ORDER BY vsc.end_date ASC;
```

### Soal 22
Tampilkan daftar unit RSUD beserta nama direktorat induknya menggunakan `SELF JOIN` pada `hospital_units`.
```sql
SELECT hu.unit_code, hu.unit_name, hu.unit_category,
       COALESCE(p.unit_name, 'Direktur Utama RSUD') AS parent_unit_name
FROM hospital_units hu
LEFT JOIN hospital_units p ON hu.parent_unit_id = p.unit_id
ORDER BY parent_unit_name, hu.unit_name;
```

### Soal 23
Tampilkan seluruh perangkat medis beserta jumlah instalasi lisensi aktif yang menempel padanya (perangkat tanpa instalasi aktif tetap tampil dengan angka `0`).
```sql
SELECT md.asset_tag, md.device_name, hu.unit_name, md.operational_status,
       COUNT(dsi.installation_id) AS active_software_count
FROM medical_devices md
JOIN hospital_units hu ON md.unit_id = hu.unit_id
LEFT JOIN device_software_installations dsi
    ON md.device_id = dsi.device_id AND dsi.decommissioned_date IS NULL
GROUP BY md.device_id, md.asset_tag, md.device_name, hu.unit_name, md.operational_status
ORDER BY active_software_count ASC;
```

### Soal 24
Temukan perangkat lunak di `medical_software_catalog` yang saat ini belum memiliki kontrak aktif satu pun.
```sql
SELECT msc.software_id, msc.software_code, msc.software_name, msc.clinical_domain
FROM medical_software_catalog msc
LEFT JOIN contract_software_entitlements cse ON msc.software_id = cse.software_id
LEFT JOIN vendor_sla_contracts vsc
    ON cse.contract_id = vsc.contract_id AND vsc.contract_status = 'Active'
WHERE vsc.contract_id IS NULL;
```

### Soal 25
Tampilkan riwayat insiden lengkap: waktu kejadian, nama unit, nama alat medis, nama software, nama petugas pelapor, penyebab (`root_cause`), dan jumlah pasien tertunda.
```sql
SELECT cdi.incident_id, cdi.reported_at, hu.unit_name,
       md.device_name, msc.software_name, mis.full_name AS reporter_name,
       cdi.root_cause, cdi.patients_delayed_count
FROM clinical_downtime_incidents cdi
JOIN device_software_installations dsi ON cdi.installation_id = dsi.installation_id
JOIN medical_devices md ON dsi.device_id = md.device_id
JOIN hospital_units hu ON md.unit_id = hu.unit_id
JOIN contract_software_entitlements cse ON dsi.entitlement_id = cse.entitlement_id
JOIN medical_software_catalog msc ON cse.software_id = msc.software_id
JOIN medical_it_staff mis ON cdi.reported_by_staff_id = mis.staff_id
ORDER BY cdi.reported_at DESC;
```

### Soal 26
Hitung total biaya tahunan kontrak aktif per `clinical_domain` software medis di seluruh rumah sakit.
```sql
SELECT msc.clinical_domain,
       COUNT(DISTINCT cse.entitlement_id) AS active_entitlements,
       ROUND(SUM(cse.annual_fee_idr)::NUMERIC, 2) AS total_annual_fee_idr
FROM medical_software_catalog msc
JOIN contract_software_entitlements cse ON msc.software_id = cse.software_id
JOIN vendor_sla_contracts vsc ON cse.contract_id = vsc.contract_id
WHERE vsc.contract_status = 'Active'
GROUP BY msc.clinical_domain
ORDER BY total_annual_fee_idr DESC;
```

### Soal 27
Tampilkan 5 unit rumah sakit (`hospital_units`) dengan jumlah total pasien tertunda terbanyak akibat insiden sistem.
```sql
SELECT hu.unit_code, hu.unit_name,
       COUNT(cdi.incident_id) AS total_incidents,
       SUM(cdi.patients_delayed_count) AS total_patients_delayed
FROM hospital_units hu
JOIN medical_devices md ON hu.unit_id = md.unit_id
JOIN device_software_installations dsi ON md.device_id = dsi.device_id
JOIN clinical_downtime_incidents cdi ON dsi.installation_id = cdi.installation_id
GROUP BY hu.unit_id, hu.unit_code, hu.unit_name
ORDER BY total_patients_delayed DESC
LIMIT 5;
```

### Soal 28
Tampilkan seluruh vendor beserta total anggaran kontrak tahun `2025` yang mereka kelola (vendor tanpa kontrak tahun `2025` tetap tampil dengan `0`).
```sql
SELECT mv.vendor_id, mv.vendor_name, mv.vendor_type,
       ROUND(COALESCE(SUM(cse.annual_fee_idr), 0)::NUMERIC, 2) AS spend_2025_idr
FROM medtech_vendors mv
LEFT JOIN vendor_sla_contracts vsc
    ON mv.vendor_id = vsc.vendor_id AND vsc.fiscal_year = 2025
LEFT JOIN contract_software_entitlements cse ON vsc.contract_id = cse.contract_id
GROUP BY mv.vendor_id, mv.vendor_name, mv.vendor_type
ORDER BY spend_2025_idr DESC;
```

### Soal 29
Cari petugas elektromedis (`Biomedical_Engineer`) yang belum pernah melakukan pencatatan instalasi di tabel `device_software_installations`.
```sql
SELECT mis.staff_id, mis.nip_code, mis.full_name, hu.unit_name
FROM medical_it_staff mis
JOIN hospital_units hu ON mis.unit_id = hu.unit_id
LEFT JOIN device_software_installations dsi ON mis.staff_id = dsi.installed_by_staff_id
WHERE mis.staff_role = 'Biomedical_Engineer'
  AND dsi.installation_id IS NULL;
```

### Soal 30
Hitung jumlah instalasi aktif per `regulatory_class` pada setiap kategori perangkat (`device_category`).
```sql
SELECT md.device_category, msc.regulatory_class,
       COUNT(dsi.installation_id) AS active_installations
FROM device_software_installations dsi
JOIN medical_devices md ON dsi.device_id = md.device_id
JOIN contract_software_entitlements cse ON dsi.entitlement_id = cse.entitlement_id
JOIN medical_software_catalog msc ON cse.software_id = msc.software_id
WHERE dsi.decommissioned_date IS NULL
GROUP BY md.device_category, msc.regulatory_class
ORDER BY md.device_category, msc.regulatory_class;
```

---

## Level 4: Subqueries, Set Operations & Views (`EXISTS`, Correlated Subquery, `UNION ALL`, `VIEW`)

### Soal 31
Tampilkan perangkat lunak yang `annual_list_idr`-nya lebih mahal dibanding rata-rata harga katalog seluruh software pada `clinical_domain` yang sama.
```sql
SELECT m1.software_code, m1.software_name, m1.clinical_domain, m1.annual_list_idr
FROM medical_software_catalog m1
WHERE m1.annual_list_idr > (
    SELECT AVG(m2.annual_list_idr)
    FROM medical_software_catalog m2
    WHERE m2.clinical_domain = m1.clinical_domain
);
```

### Soal 32
Cari unit rumah sakit yang memiliki instalasi aktif software domain `'Radiology_PACS'` sekaligus juga memiliki software domain `'AI_Diagnostics'`.
```sql
SELECT hu.unit_id, hu.unit_name
FROM hospital_units hu
WHERE EXISTS (
    SELECT 1
    FROM medical_devices md
    JOIN device_software_installations dsi ON md.device_id = dsi.device_id
    JOIN contract_software_entitlements cse ON dsi.entitlement_id = cse.entitlement_id
    JOIN medical_software_catalog msc ON cse.software_id = msc.software_id
    WHERE md.unit_id = hu.unit_id
      AND dsi.decommissioned_date IS NULL
      AND msc.clinical_domain = 'Radiology_PACS'
)
AND EXISTS (
    SELECT 1
    FROM medical_devices md
    JOIN device_software_installations dsi ON md.device_id = dsi.device_id
    JOIN contract_software_entitlements cse ON dsi.entitlement_id = cse.entitlement_id
    JOIN medical_software_catalog msc ON cse.software_id = msc.software_id
    WHERE md.unit_id = hu.unit_id
      AND dsi.decommissioned_date IS NULL
      AND msc.clinical_domain = 'AI_Diagnostics'
);
```

### Soal 33
Temukan perangkat medis yang belum pernah mengalami insiden downtime berlevel `'Critical_Patient_Impact'` (`NOT EXISTS`).
```sql
SELECT md.device_id, md.asset_tag, md.device_name, md.device_category
FROM medical_devices md
WHERE NOT EXISTS (
    SELECT 1
    FROM device_software_installations dsi
    JOIN clinical_downtime_incidents cdi ON dsi.installation_id = cdi.installation_id
    WHERE dsi.device_id = md.device_id
      AND cdi.severity = 'Critical_Patient_Impact'
);
```

### Soal 34
Tampilkan kontrak vendor yang total biaya tahunannya melebihi rata-rata total biaya seluruh kontrak yang ada.
```sql
SELECT vsc.contract_id, vsc.contract_no, vsc.procurement_method,
       ROUND(SUM(cse.annual_fee_idr)::NUMERIC, 2) AS total_contract_idr
FROM vendor_sla_contracts vsc
JOIN contract_software_entitlements cse ON vsc.contract_id = cse.contract_id
GROUP BY vsc.contract_id, vsc.contract_no, vsc.procurement_method
HAVING SUM(cse.annual_fee_idr) > (
    SELECT AVG(sub.total_fee)
    FROM (
        SELECT contract_id, SUM(annual_fee_idr) AS total_fee
        FROM contract_software_entitlements
        GROUP BY contract_id
    ) sub
)
ORDER BY total_contract_idr DESC;
```

### Soal 35
Gabungkan (`UNION ALL`) daftar prioritas tindakan IPSRS/SIMRS: perangkat dengan kalibrasi jatuh tempo dalam 30 hari ke depan (`'Calibration Due'`) dan insiden klinis yang masih terbuka (`resolved_at IS NULL`, `'Open Incident'`).
```sql
SELECT 'Calibration Due' AS action_type,
       asset_tag AS reference_code,
       next_calibration_date AS ref_date
FROM medical_devices
WHERE next_calibration_date BETWEEN CURRENT_DATE AND (CURRENT_DATE + INTERVAL '30 days')::DATE

UNION ALL

SELECT 'Open Incident' AS action_type,
       CONCAT('INC-', incident_id) AS reference_code,
       reported_at::DATE AS ref_date
FROM clinical_downtime_incidents
WHERE resolved_at IS NULL
ORDER BY ref_date ASC;
```

### Soal 36
Tampilkan unit rumah sakit yang total biaya kontrak aktifnya melebihi rata-rata total biaya kontrak aktif per unit pada `unit_category` yang sama.
```sql
SELECT hu.unit_id, hu.unit_name, hu.unit_category,
       ROUND(SUM(cse.annual_fee_idr)::NUMERIC, 2) AS unit_spend_idr
FROM hospital_units hu
JOIN vendor_sla_contracts vsc ON hu.unit_id = vsc.unit_id
JOIN contract_software_entitlements cse ON vsc.contract_id = cse.contract_id
WHERE vsc.contract_status = 'Active'
GROUP BY hu.unit_id, hu.unit_name, hu.unit_category
HAVING SUM(cse.annual_fee_idr) > (
    SELECT COALESCE(SUM(cse2.annual_fee_idr), 0) / COUNT(DISTINCT hu2.unit_id)
    FROM hospital_units hu2
    LEFT JOIN vendor_sla_contracts vsc2
        ON hu2.unit_id = vsc2.unit_id AND vsc2.contract_status = 'Active'
    LEFT JOIN contract_software_entitlements cse2 ON vsc2.contract_id = cse2.contract_id
    WHERE hu2.unit_category = hu.unit_category
);
```

### Soal 37
Cari software medis termahal (`annual_list_idr`) pada masing-masing `regulatory_class` menggunakan `>= ALL`.
```sql
SELECT m1.regulatory_class, m1.software_code, m1.software_name, m1.annual_list_idr
FROM medical_software_catalog m1
WHERE m1.annual_list_idr >= ALL (
    SELECT m2.annual_list_idr
    FROM medical_software_catalog m2
    WHERE m2.regulatory_class = m1.regulatory_class
);
```

### Soal 38
Buat `VIEW` bernama `v_calibration_risk_devices` untuk menampilkan daftar alat medis yang statusnya `'Calibration_Expired'` atau kalibrasinya $\le 30$ hari lagi, beserta jumlah software aktif yang terpasang pada alat tersebut.
```sql
CREATE OR REPLACE VIEW v_calibration_risk_devices AS
SELECT md.device_id, md.asset_tag, md.device_name, hu.unit_name,
       md.next_calibration_date, md.operational_status,
       COUNT(dsi.installation_id) AS active_software_installed
FROM medical_devices md
JOIN hospital_units hu ON md.unit_id = hu.unit_id
LEFT JOIN device_software_installations dsi
    ON md.device_id = dsi.device_id AND dsi.decommissioned_date IS NULL
WHERE md.next_calibration_date IS NOT NULL
  AND (md.operational_status = 'Calibration_Expired'
       OR md.next_calibration_date <= (CURRENT_DATE + INTERVAL '30 days')::DATE)
GROUP BY md.device_id, md.asset_tag, md.device_name, hu.unit_name,
         md.next_calibration_date, md.operational_status;
```

### Soal 39
Temukan kontrak aktif yang sudah membeli *entitlement* software namun sama sekali belum terpasang di satu perangkat medis pun.
```sql
SELECT vsc.contract_no, msc.software_name, cse.licensed_nodes_quota, cse.annual_fee_idr
FROM contract_software_entitlements cse
JOIN vendor_sla_contracts vsc ON cse.contract_id = vsc.contract_id
JOIN medical_software_catalog msc ON cse.software_id = msc.software_id
WHERE vsc.contract_status = 'Active'
  AND NOT EXISTS (
      SELECT 1 FROM device_software_installations dsi
      WHERE dsi.entitlement_id = cse.entitlement_id
  );
```

### Soal 40
Cari instalasi perangkat lunak (`device_software_installations`) yang jumlah pasien tertundanya dalam satu insiden lebih besar dari rata-rata pasien tertunda per insiden secara keseluruhan.
```sql
SELECT cdi.incident_id, md.asset_tag, msc.software_name,
       cdi.root_cause, cdi.patients_delayed_count
FROM clinical_downtime_incidents cdi
JOIN device_software_installations dsi ON cdi.installation_id = dsi.installation_id
JOIN medical_devices md ON dsi.device_id = md.device_id
JOIN contract_software_entitlements cse ON dsi.entitlement_id = cse.entitlement_id
JOIN medical_software_catalog msc ON cse.software_id = msc.software_id
WHERE cdi.patients_delayed_count > (
    SELECT AVG(patients_delayed_count) FROM clinical_downtime_incidents
)
ORDER BY cdi.patients_delayed_count DESC;
```

---

## Level 5: Complex & Analytical Queries (`CTE`, `WITH RECURSIVE`, Window Functions, Pareto, Cohort)

### Soal 41
Gunakan CTE dan `DENSE_RANK()` untuk menampilkan Top 2 vendor dengan nilai kontrak aktif terbesar pada masing-masing `vendor_type`.
```sql
WITH vendor_spend AS (
    SELECT mv.vendor_type, mv.vendor_id, mv.vendor_name,
           SUM(cse.annual_fee_idr) AS total_fee_idr
    FROM medtech_vendors mv
    JOIN vendor_sla_contracts vsc ON mv.vendor_id = vsc.vendor_id
    JOIN contract_software_entitlements cse ON vsc.contract_id = cse.contract_id
    WHERE vsc.contract_status = 'Active'
    GROUP BY mv.vendor_type, mv.vendor_id, mv.vendor_name
),
ranked AS (
    SELECT *,
           DENSE_RANK() OVER (PARTITION BY vendor_type ORDER BY total_fee_idr DESC) AS rnk
    FROM vendor_spend
)
SELECT vendor_type, rnk, vendor_name, ROUND(total_fee_idr::NUMERIC, 2) AS total_fee_idr
FROM ranked
WHERE rnk <= 2
ORDER BY vendor_type, rnk;
```

### Soal 42
Bangun struktur organisasi lengkap RSUD (Direktorat hingga Instalasi layanan beserta kedalaman level dan jalur hierarkinya) menggunakan `WITH RECURSIVE`.
```sql
WITH RECURSIVE unit_tree AS (
    SELECT unit_id, unit_code, unit_name, unit_category, parent_unit_id,
           1 AS level_depth,
           unit_name::TEXT AS unit_path
    FROM hospital_units
    WHERE parent_unit_id IS NULL

    UNION ALL

    SELECT hu.unit_id, hu.unit_code, hu.unit_name, hu.unit_category, hu.parent_unit_id,
           ut.level_depth + 1,
           ut.unit_path || ' / ' || hu.unit_name
    FROM hospital_units hu
    JOIN unit_tree ut ON hu.parent_unit_id = ut.unit_id
)
SELECT unit_code, unit_category, level_depth, unit_path
FROM unit_tree
ORDER BY unit_path;
```

### Soal 43
Hitung total pasien tertunda per bulan pada tahun `2025`, akumulasi kumulatifnya (*running total*), serta selisih perubahan bulan-ke-bulan (*MoM Change*) menggunakan `LAG()`.
```sql
WITH monthly_delays AS (
    SELECT TO_CHAR(reported_at, 'YYYY-MM') AS ym,
           SUM(patients_delayed_count) AS delayed_sum
    FROM clinical_downtime_incidents
    WHERE EXTRACT(YEAR FROM reported_at) = 2025
    GROUP BY TO_CHAR(reported_at, 'YYYY-MM')
)
SELECT ym,
       delayed_sum AS monthly_patients_delayed,
       SUM(delayed_sum) OVER (ORDER BY ym) AS cumulative_patients_delayed,
       delayed_sum - LAG(delayed_sum) OVER (ORDER BY ym) AS mom_change
FROM monthly_delays
ORDER BY ym;
```

### Soal 44
Analisis Pareto anggaran medtech RSUD: temukan vendor-vendor teratas yang menyerap 80% pertama total belanja lisensi aktif rumah sakit.
```sql
WITH vendor_rev AS (
    SELECT mv.vendor_id, mv.vendor_name,
           SUM(cse.annual_fee_idr) AS spend_idr
    FROM medtech_vendors mv
    JOIN vendor_sla_contracts vsc ON mv.vendor_id = vsc.vendor_id
    JOIN contract_software_entitlements cse ON vsc.contract_id = cse.contract_id
    WHERE vsc.contract_status = 'Active'
    GROUP BY mv.vendor_id, mv.vendor_name
),
pareto AS (
    SELECT vendor_id, vendor_name, spend_idr,
           SUM(spend_idr) OVER (ORDER BY spend_idr DESC, vendor_id ASC) AS cum_spend,
           SUM(spend_idr) OVER () AS grand_total
    FROM vendor_rev
)
SELECT vendor_name,
       ROUND(spend_idr::NUMERIC, 2) AS spend_idr,
       ROUND((cum_spend * 100.0 / grand_total)::NUMERIC, 2) AS cumulative_pct
FROM pareto
WHERE (cum_spend - spend_idr) * 100.0 / grand_total < 80.0
ORDER BY spend_idr DESC;
```

### Soal 45
Bandingkan durasi penyelesaian tiap insiden (dalam jam) dengan rata-rata durasi penyelesaian seluruh insiden dengan `root_cause` yang sama menggunakan Window Function.
```sql
SELECT cdi.incident_id,
       cdi.root_cause,
       ROUND((EXTRACT(EPOCH FROM (cdi.resolved_at - cdi.reported_at)) / 3600.0)::NUMERIC, 2) AS resolution_hours,
       ROUND(AVG(EXTRACT(EPOCH FROM (cdi.resolved_at - cdi.reported_at)) / 3600.0)
             OVER (PARTITION BY cdi.root_cause)::NUMERIC, 2) AS cause_avg_hours,
       CASE
           WHEN (EXTRACT(EPOCH FROM (cdi.resolved_at - cdi.reported_at)) / 3600.0) >
                AVG(EXTRACT(EPOCH FROM (cdi.resolved_at - cdi.reported_at)) / 3600.0) OVER (PARTITION BY cdi.root_cause)
               THEN 'Slower_Than_Avg'
           ELSE 'Faster_Or_Avg'
       END AS speed_flag
FROM clinical_downtime_incidents cdi
WHERE cdi.resolved_at IS NOT NULL;
```

### Soal 46
Kelompokkan seluruh unit rumah sakit menjadi 4 kuartil (`NTILE(4)`) berdasarkan total biaya kontrak software aktifnya.
```sql
WITH unit_spend AS (
    SELECT hu.unit_id, hu.unit_name,
           COALESCE(SUM(cse.annual_fee_idr), 0) AS active_spend_idr
    FROM hospital_units hu
    LEFT JOIN vendor_sla_contracts vsc
        ON hu.unit_id = vsc.unit_id AND vsc.contract_status = 'Active'
    LEFT JOIN contract_software_entitlements cse ON vsc.contract_id = cse.contract_id
    GROUP BY hu.unit_id, hu.unit_name
)
SELECT unit_name,
       ROUND(active_spend_idr::NUMERIC, 2) AS active_spend_idr,
       NTILE(4) OVER (ORDER BY active_spend_idr ASC, unit_id ASC) AS spend_quartile
FROM unit_spend;
```

### Soal 47
Hitung *Mean Time Between Failures (MTBF)* dalam hari per perangkat medis yang pernah mengalami minimal 2 insiden downtime menggunakan `LAG()`.
```sql
WITH device_incidents AS (
    SELECT dsi.device_id,
           cdi.reported_at,
           LAG(cdi.reported_at) OVER (
               PARTITION BY dsi.device_id
               ORDER BY cdi.reported_at ASC, cdi.incident_id ASC
           ) AS prev_reported_at
    FROM clinical_downtime_incidents cdi
    JOIN device_software_installations dsi ON cdi.installation_id = dsi.installation_id
)
SELECT md.asset_tag, md.device_name,
       COUNT(di.prev_reported_at) + 1 AS incident_count,
       ROUND(AVG(EXTRACT(EPOCH FROM (di.reported_at - di.prev_reported_at)) / 86400.0)::NUMERIC, 1) AS mtbf_days
FROM device_incidents di
JOIN medical_devices md ON di.device_id = md.device_id
WHERE di.prev_reported_at IS NOT NULL
GROUP BY md.device_id, md.asset_tag, md.device_name
ORDER BY mtbf_days ASC;
```

### Soal 48
Deteksi tren perburukan layanan: tampilkan insiden di mana jumlah pasien tertundanya melampaui rata-rata 3 insiden sebelumnya pada `severity` yang sama (`ROWS BETWEEN 3 PRECEDING AND 1 PRECEDING`).
```sql
WITH rolling_patient_impact AS (
    SELECT incident_id, severity, reported_at, patients_delayed_count,
           AVG(patients_delayed_count) OVER (
               PARTITION BY severity
               ORDER BY reported_at ASC, incident_id ASC
               ROWS BETWEEN 3 PRECEDING AND 1 PRECEDING
           ) AS prev_3_avg_delayed
    FROM clinical_downtime_incidents
)
SELECT incident_id, severity, reported_at, patients_delayed_count,
       ROUND(prev_3_avg_delayed::NUMERIC, 2) AS prev_3_avg_delayed
FROM rolling_patient_impact
WHERE prev_3_avg_delayed IS NOT NULL
  AND patients_delayed_count > prev_3_avg_delayed
ORDER BY (patients_delayed_count - prev_3_avg_delayed) DESC;
```

### Soal 49
Identifikasi pasangan perangkat lunak medis berbeda (`software_id < software_id`) yang paling sering terpasang bersama di dalam satu perangkat `medical_devices` yang sama (Top 5).
```sql
SELECT msc1.software_name AS software_a,
       msc2.software_name AS software_b,
       COUNT(DISTINCT dsi1.device_id) AS co_installed_devices
FROM device_software_installations dsi1
JOIN contract_software_entitlements cse1 ON dsi1.entitlement_id = cse1.entitlement_id
JOIN device_software_installations dsi2
    ON dsi1.device_id = dsi2.device_id
   AND dsi1.installation_id < dsi2.installation_id
JOIN contract_software_entitlements cse2 ON dsi2.entitlement_id = cse2.entitlement_id
JOIN medical_software_catalog msc1 ON cse1.software_id = msc1.software_id
JOIN medical_software_catalog msc2 ON cse2.software_id = msc2.software_id
WHERE dsi1.decommissioned_date IS NULL
  AND dsi2.decommissioned_date IS NULL
  AND msc1.software_id < msc2.software_id
GROUP BY msc1.software_id, msc1.software_name, msc2.software_id, msc2.software_name
ORDER BY co_installed_devices DESC
LIMIT 5;
```

### Soal 50
Buat *Hospital Clinical IT Risk & Compliance Scorecard* menggunakan minimal 3 CTE per unit layanan: anggaran kontrak aktif, jumlah instalasi non-compliant (kalibrasi/over-quota), total pasien terdampak downtime, jumlah insiden open, dan skor risiko klinis komposit.
```sql
WITH unit_spend AS (
    SELECT vsc.unit_id,
           SUM(cse.annual_fee_idr) AS active_budget_idr
    FROM vendor_sla_contracts vsc
    JOIN contract_software_entitlements cse ON vsc.contract_id = cse.contract_id
    WHERE vsc.contract_status = 'Active'
    GROUP BY vsc.unit_id
),
unit_compliance AS (
    SELECT md.unit_id,
           COUNT(CASE WHEN dsi.compliance_flag <> 'Compliant' THEN 1 END) AS non_compliant_installs,
           COUNT(CASE WHEN md.operational_status = 'Calibration_Expired' THEN 1 END) AS expired_calib_devices
    FROM medical_devices md
    LEFT JOIN device_software_installations dsi
        ON md.device_id = dsi.device_id AND dsi.decommissioned_date IS NULL
    GROUP BY md.unit_id
),
unit_incidents AS (
    SELECT md.unit_id,
           COUNT(CASE WHEN cdi.resolved_at IS NULL THEN 1 END) AS open_incidents,
           SUM(cdi.patients_delayed_count) AS total_patients_delayed
    FROM clinical_downtime_incidents cdi
    JOIN device_software_installations dsi ON cdi.installation_id = dsi.installation_id
    JOIN medical_devices md ON dsi.device_id = md.device_id
    GROUP BY md.unit_id
)
SELECT hu.unit_code, hu.unit_name, hu.unit_category,
       ROUND(COALESCE(us.active_budget_idr, 0)::NUMERIC, 2) AS active_budget_idr,
       COALESCE(uc.non_compliant_installs, 0) AS non_compliant_installs,
       COALESCE(uc.expired_calib_devices, 0) AS expired_calib_devices,
       COALESCE(ui.open_incidents, 0) AS open_incidents,
       COALESCE(ui.total_patients_delayed, 0) AS total_patients_delayed,
       (
           COALESCE(uc.non_compliant_installs, 0) * 3 +
           COALESCE(uc.expired_calib_devices, 0) * 2 +
           COALESCE(ui.open_incidents, 0) * 2
       ) AS clinical_risk_score
FROM hospital_units hu
LEFT JOIN unit_spend us ON hu.unit_id = us.unit_id
LEFT JOIN unit_compliance uc ON hu.unit_id = uc.unit_id
LEFT JOIN unit_incidents ui ON hu.unit_id = ui.unit_id
ORDER BY clinical_risk_score DESC, total_patients_delayed DESC;
```
