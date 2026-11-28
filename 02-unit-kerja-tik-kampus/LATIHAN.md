# 50 Soal Latihan & Kunci Jawaban SQL — Ide 2 (`campus_it_licensing_db`)

> **Dialek SQL:** **PostgreSQL 14+ / 16+** (sesuai `schema.sql` dan `seed.sql`).

---

## Level 1: Basic Query (`SELECT`, `WHERE`, `ORDER BY`, `LIMIT`, `DISTINCT`, `LIKE`, `BETWEEN`, `IS NULL`)

### Soal 1
Tampilkan seluruh perangkat lunak aktif pada kategori `'AI & GPU'` yang mewajibkan GPU (`requires_gpu = TRUE`), urutkan dari harga tahunan tertinggi.
```sql
SELECT software_id, software_name, license_type, annual_price_idr
FROM software_catalog
WHERE category = 'AI & GPU'
  AND requires_gpu = TRUE
  AND is_active = TRUE
ORDER BY annual_price_idr DESC;
```

### Soal 2
Tampilkan daftar model GPU (`gpu_model`) yang unik dan tidak kosong dari tabel `lab_compute_nodes`.
```sql
SELECT DISTINCT gpu_model
FROM lab_compute_nodes
WHERE gpu_model IS NOT NULL
ORDER BY gpu_model ASC;
```

### Soal 3
Cari anggota sivitas akademika berstatus `'Active'` dengan peran `'Student'` yang bergabung pada tahun `2023` atau `2024` dan namanya mengandung kata `'Putra'` atau `'Sari'`.
```sql
SELECT member_id, identity_number, full_name, email, joined_year
FROM academic_members
WHERE academic_status = 'Active'
  AND member_role = 'Student'
  AND joined_year IN (2023, 2024)
  AND (full_name ILIKE '%Putra%' OR full_name ILIKE '%Sari%');
```

### Soal 4
Tampilkan 5 node komputasi berstatus `'Operational'` dengan kapasitas RAM (`ram_gb`) paling besar.
```sql
SELECT node_code, node_type, os_platform, gpu_model, ram_gb
FROM lab_compute_nodes
WHERE node_status = 'Operational'
ORDER BY ram_gb DESC
LIMIT 5;
```

### Soal 5
Tampilkan seluruh unit kerja / departemen tingkat teratas (`parent_dept_id IS NULL`) beserta nama gedungnya.
```sql
SELECT dept_id, dept_code, dept_name, dept_level, building_name
FROM departments
WHERE parent_dept_id IS NULL;
```

### Soal 6
Tampilkan kontrak pengadaan tahun anggaran `2025` yang menggunakan sumber dana `'Hibah_Riset'` atau `'Kerjasama_Industri'`.
```sql
SELECT contract_id, contract_code, dept_id, vendor_id, start_date, end_date, contract_status
FROM procurement_contracts
WHERE fiscal_year = 2025
  AND funding_source IN ('Hibah_Riset', 'Kerjasama_Industri')
ORDER BY start_date ASC;
```

### Soal 7
Tampilkan seluruh vendor perangkat lunak yang berasal dari luar `'USA'` dan memiliki perwakilan lokal (`local_rep_exist = TRUE`).
```sql
SELECT vendor_id, vendor_name, hq_country, academic_tier
FROM software_vendors
WHERE hq_country <> 'USA'
  AND local_rep_exist = TRUE;
```

### Soal 8
Tampilkan alokasi kursi personal (`user_seat_assignments`) untuk tujuan `'Skripsi_Tesis'` yang masih aktif dan belum dicabut (`revoked_date IS NULL`).
```sql
SELECT assignment_id, item_id, member_id, assigned_date, assignment_status
FROM user_seat_assignments
WHERE usage_purpose = 'Skripsi_Tesis'
  AND assignment_status = 'Active'
  AND revoked_date IS NULL;
```

### Soal 9
Tampilkan 10 log deployment yang masih terpasang (`uninstalled_at IS NULL`) dengan pemakaian bulanan antara `100` hingga `500` jam.
```sql
SELECT deployment_id, item_id, node_id, monthly_usage_hours, compliance_state
FROM node_deployments_logs
WHERE uninstalled_at IS NULL
  AND monthly_usage_hours BETWEEN 100 AND 500
ORDER BY monthly_usage_hours DESC
LIMIT 10;
```

### Soal 10
Tampilkan seluruh `lab_compute_nodes` yang tidak memiliki GPU (`gpu_model IS NULL`) dan menjalankan OS mengandung kata `'Ubuntu'` atau `'Linux'`.
```sql
SELECT node_id, node_code, node_type, os_platform, ram_gb
FROM lab_compute_nodes
WHERE gpu_model IS NULL
  AND (os_platform ILIKE '%Ubuntu%' OR os_platform ILIKE '%Linux%');
```

---

## Level 2: Aggregation, Grouping & Built-in Functions (`GROUP BY`, `HAVING`, `CASE WHEN`, Date)

### Soal 11
Hitung jumlah anggota sivitas akademika per peran (`member_role`) dan status akademik (`academic_status`).
```sql
SELECT member_role, academic_status, COUNT(*) AS total_members
FROM academic_members
GROUP BY member_role, academic_status
ORDER BY member_role, total_members DESC;
```

### Soal 12
Hitung jumlah node, rata-rata RAM (GB), dan total RAM untuk tiap `node_type` yang berstatus `'Operational'`.
```sql
SELECT node_type,
       COUNT(*) AS node_count,
       ROUND(AVG(ram_gb)::NUMERIC, 1) AS avg_ram_gb,
       SUM(ram_gb) AS total_ram_gb
FROM lab_compute_nodes
WHERE node_status = 'Operational'
GROUP BY node_type;
```

### Soal 13
Hitung total kuota kursi dan total biaya tahunan negosiasi di `contract_software_items` untuk tiap `support_tier`.
```sql
SELECT support_tier,
       COUNT(*) AS line_items,
       SUM(seat_quota) AS total_seats,
       ROUND(SUM(negotiated_annual_idr)::NUMERIC, 2) AS total_cost_idr
FROM contract_software_items
GROUP BY support_tier
ORDER BY total_cost_idr DESC;
```

### Soal 14
Hitung jumlah kontrak pengadaan per `fiscal_year` dan `funding_source`, tampilkan hanya kombinasi yang memiliki minimal 3 kontrak.
```sql
SELECT fiscal_year, funding_source, COUNT(*) AS contract_count
FROM procurement_contracts
GROUP BY fiscal_year, funding_source
HAVING COUNT(*) >= 3
ORDER BY fiscal_year DESC, contract_count DESC;
```

### Soal 15
Hitung total jam pemakaian bulanan dan jumlah deployment aktif per `compliance_state` pada `node_deployments_logs` (`uninstalled_at IS NULL`).
```sql
SELECT compliance_state,
       COUNT(*) AS active_deployments,
       ROUND(SUM(monthly_usage_hours)::NUMERIC, 2) AS total_monthly_hours
FROM node_deployments_logs
WHERE uninstalled_at IS NULL
GROUP BY compliance_state;
```

### Soal 16
Klasifikasikan software aktif berdasarkan harga katalog (`annual_price_idr`): `'Murah'` (< 15 juta), `'Menengah'` (15–60 juta), dan `'Premium'` (> 60 juta), lalu hitung jumlahnya tiap kelompok.
```sql
SELECT CASE
           WHEN annual_price_idr < 15000000 THEN 'Murah'
           WHEN annual_price_idr BETWEEN 15000000 AND 60000000 THEN 'Menengah'
           ELSE 'Premium'
       END AS cost_bracket,
       COUNT(*) AS software_count
FROM software_catalog
WHERE is_active = TRUE
GROUP BY CASE
             WHEN annual_price_idr < 15000000 THEN 'Murah'
             WHEN annual_price_idr BETWEEN 15000000 AND 60000000 THEN 'Menengah'
             ELSE 'Premium'
         END;
```

### Soal 17
Hitung durasi masa berlaku kontrak dalam hari (`end_date - start_date`) serta rata-rata durasi kontrak per `funding_source`.
```sql
SELECT funding_source,
       COUNT(*) AS total_contracts,
       ROUND(AVG(end_date - start_date)::NUMERIC, 0) AS avg_duration_days
FROM procurement_contracts
GROUP BY funding_source;
```

### Soal 18
Cari `item_id` di tabel `user_seat_assignments` yang memiliki lebih dari 3 penerima alokasi aktif.
```sql
SELECT item_id, COUNT(*) AS active_assignees
FROM user_seat_assignments
WHERE assignment_status = 'Active'
  AND revoked_date IS NULL
GROUP BY item_id
HAVING COUNT(*) > 3
ORDER BY active_assignees DESC;
```

### Soal 19
Hitung jumlah alokasi lisensi (`user_seat_assignments`) per bulan (`YYYY-MM`) selama tahun `2025`.
```sql
SELECT TO_CHAR(assigned_date, 'YYYY-MM') AS assign_month,
       COUNT(*) AS total_assignments
FROM user_seat_assignments
WHERE assigned_date BETWEEN '2025-01-01' AND '2025-12-31'
GROUP BY TO_CHAR(assigned_date, 'YYYY-MM')
ORDER BY assign_month ASC;
```

### Soal 20
Cari `node_id` di tabel `node_deployments_logs` yang memiliki total `seats_reserved` aktif $\ge 4$ dan total `monthly_usage_hours` di atas `200` jam.
```sql
SELECT node_id,
       SUM(seats_reserved) AS total_reserved_seats,
       ROUND(SUM(monthly_usage_hours)::NUMERIC, 2) AS total_hours
FROM node_deployments_logs
WHERE uninstalled_at IS NULL
GROUP BY node_id
HAVING SUM(seats_reserved) >= 4 AND SUM(monthly_usage_hours) > 200;
```

---

## Level 3: Multi-Table Joins (`INNER JOIN`, `LEFT JOIN`, `SELF JOIN`, Anti-Join)

### Soal 21
Tampilkan kode kontrak, nama departemen pengusul, nama vendor, dan sumber dana untuk seluruh kontrak berstatus `'Active'`.
```sql
SELECT pc.contract_code, d.dept_name, sv.vendor_name, pc.funding_source, pc.end_date
FROM procurement_contracts pc
JOIN departments d ON pc.dept_id = d.dept_id
JOIN software_vendors sv ON pc.vendor_id = sv.vendor_id
WHERE pc.contract_status = 'Active'
ORDER BY pc.end_date ASC;
```

### Soal 22
Tampilkan daftar unit/departemen beserta nama unit induknya (`parent_dept_name`) menggunakan `SELF JOIN` pada `departments`.
```sql
SELECT d.dept_code, d.dept_name, d.dept_level,
       COALESCE(p.dept_name, 'Universitas (Top Level)') AS parent_dept_name
FROM departments d
LEFT JOIN departments p ON d.parent_dept_id = p.dept_id
ORDER BY parent_dept_name, d.dept_name;
```

### Soal 23
Tampilkan seluruh vendor beserta jumlah produk software yang dimilikinya di katalog dan total kontrak aktif (vendor tanpa kontrak aktif tetap muncul dengan nilai `0`).
```sql
SELECT sv.vendor_id, sv.vendor_name,
       COUNT(DISTINCT sc.software_id) AS catalog_products,
       COUNT(DISTINCT pc.contract_id) AS active_contracts
FROM software_vendors sv
LEFT JOIN software_catalog sc ON sv.vendor_id = sc.vendor_id
LEFT JOIN procurement_contracts pc ON sv.vendor_id = pc.vendor_id AND pc.contract_status = 'Active'
GROUP BY sv.vendor_id, sv.vendor_name
ORDER BY active_contracts DESC;
```

### Soal 24
Temukan anggota sivitas akademika berstatus `'Active'` yang belum pernah menerima alokasi lisensi personal di `user_seat_assignments`.
```sql
SELECT am.member_id, am.identity_number, am.full_name, am.member_role, d.dept_name
FROM academic_members am
JOIN departments d ON am.dept_id = d.dept_id
LEFT JOIN user_seat_assignments usa ON am.member_id = usa.member_id
WHERE am.academic_status = 'Active'
  AND usa.assignment_id IS NULL;
```

### Soal 25
Tampilkan rincian penggunaan software per mesin lab: kode node, nama departemen pemilik node, nama software, nama vendor, dan total jam pemakaian bulanan yang masih terpasang.
```sql
SELECT lcn.node_code, d.dept_name, sc.software_name, sv.vendor_name,
       ndl.seats_reserved, ndl.monthly_usage_hours
FROM node_deployments_logs ndl
JOIN lab_compute_nodes lcn ON ndl.node_id = lcn.node_id
JOIN departments d ON lcn.dept_id = d.dept_id
JOIN contract_software_items csi ON ndl.item_id = csi.item_id
JOIN software_catalog sc ON csi.software_id = sc.software_id
JOIN software_vendors sv ON sc.vendor_id = sv.vendor_id
WHERE ndl.uninstalled_at IS NULL
ORDER BY ndl.monthly_usage_hours DESC;
```

### Soal 26
Hitung total biaya kontrak aktif per kategori software (`category`) di seluruh kampus.
```sql
SELECT sc.category,
       COUNT(DISTINCT csi.item_id) AS contracted_items,
       SUM(csi.seat_quota) AS total_seat_quota,
       ROUND(SUM(csi.negotiated_annual_idr)::NUMERIC, 2) AS total_annual_idr
FROM software_catalog sc
JOIN contract_software_items csi ON sc.software_id = csi.software_id
JOIN procurement_contracts pc ON csi.contract_id = pc.contract_id
WHERE pc.contract_status = 'Active'
GROUP BY sc.category
ORDER BY total_annual_idr DESC;
```

### Soal 27
Tampilkan 5 node komputasi (`lab_compute_nodes`) dengan total jam pemakaian bulanan tertinggi dari seluruh deployment aktifnya.
```sql
SELECT lcn.node_code, lcn.node_type, d.dept_name,
       ROUND(SUM(ndl.monthly_usage_hours)::NUMERIC, 2) AS total_monthly_hours
FROM lab_compute_nodes lcn
JOIN departments d ON lcn.dept_id = d.dept_id
JOIN node_deployments_logs ndl ON lcn.node_id = ndl.node_id
WHERE ndl.uninstalled_at IS NULL
GROUP BY lcn.node_id, lcn.node_code, lcn.node_type, d.dept_name
ORDER BY total_monthly_hours DESC
LIMIT 5;
```

### Soal 28
Tampilkan seluruh perangkat lunak di `software_catalog` yang saat ini belum terpasang di node lab mana pun (`node_deployments_logs` aktif).
```sql
SELECT sc.software_id, sc.software_name, sc.category, sc.license_type
FROM software_catalog sc
LEFT JOIN contract_software_items csi ON sc.software_id = csi.software_id
LEFT JOIN node_deployments_logs ndl ON csi.item_id = ndl.item_id AND ndl.uninstalled_at IS NULL
WHERE ndl.deployment_id IS NULL;
```

### Soal 29
Hitung rata-rata durasi pemakaian (dalam hari) lisensi personal yang telah dicabut (`revoked_date IS NOT NULL`) berdasarkan `usage_purpose`.
```sql
SELECT usa.usage_purpose,
       COUNT(*) AS revoked_count,
       ROUND(AVG(usa.revoked_date - usa.assigned_date)::NUMERIC, 1) AS avg_holding_days
FROM user_seat_assignments usa
WHERE usa.revoked_date IS NOT NULL
GROUP BY usa.usage_purpose
ORDER BY avg_holding_days DESC;
```

### Soal 30
Tampilkan daftar mahasiswa (`Student`) yang mendapatkan lisensi kategori `'AI & GPU'` beserta nama departemen, nama software, dan tanggal alokasinya.
```sql
SELECT am.identity_number, am.full_name, d.dept_name,
       sc.software_name, usa.assigned_date, usa.usage_purpose
FROM user_seat_assignments usa
JOIN academic_members am ON usa.member_id = am.member_id
JOIN departments d ON am.dept_id = d.dept_id
JOIN contract_software_items csi ON usa.item_id = csi.item_id
JOIN software_catalog sc ON csi.software_id = sc.software_id
WHERE am.member_role = 'Student'
  AND sc.category = 'AI & GPU'
  AND usa.assignment_status = 'Active';
```

---

## Level 4: Subqueries, Set Operations & Views (`EXISTS`, Correlated Subquery, `UNION ALL`, `VIEW`)

### Soal 31
Tampilkan software yang biaya negosiasi tahunannya pada suatu kontrak (`negotiated_annual_idr`) lebih tinggi dibanding rata-rata biaya kontrak software dalam `category` yang sama.
```sql
SELECT pc.contract_code, sc.software_name, sc.category, csi.negotiated_annual_idr
FROM contract_software_items csi
JOIN procurement_contracts pc ON csi.contract_id = pc.contract_id
JOIN software_catalog sc ON csi.software_id = sc.software_id
WHERE csi.negotiated_annual_idr > (
    SELECT AVG(csi2.negotiated_annual_idr)
    FROM contract_software_items csi2
    JOIN software_catalog sc2 ON csi2.software_id = sc2.software_id
    WHERE sc2.category = sc.category
);
```

### Soal 32
Cari anggota sivitas akademika yang memiliki alokasi aktif software kategori `'AI & GPU'` sekaligus kategori `'IDE & DevTools'`.
```sql
SELECT am.member_id, am.full_name, am.member_role
FROM academic_members am
WHERE EXISTS (
    SELECT 1
    FROM user_seat_assignments usa
    JOIN contract_software_items csi ON usa.item_id = csi.item_id
    JOIN software_catalog sc ON csi.software_id = sc.software_id
    WHERE usa.member_id = am.member_id
      AND usa.assignment_status = 'Active'
      AND sc.category = 'AI & GPU'
)
AND EXISTS (
    SELECT 1
    FROM user_seat_assignments usa
    JOIN contract_software_items csi ON usa.item_id = csi.item_id
    JOIN software_catalog sc ON csi.software_id = sc.software_id
    WHERE usa.member_id = am.member_id
      AND usa.assignment_status = 'Active'
      AND sc.category = 'IDE & DevTools'
);
```

### Soal 33
Temukan departemen yang sama sekali belum memiliki perangkat GPU (`gpu_model IS NOT NULL`) di tabel `lab_compute_nodes`.
```sql
SELECT d.dept_id, d.dept_name, d.dept_level
FROM departments d
WHERE NOT EXISTS (
    SELECT 1
    FROM lab_compute_nodes lcn
    WHERE lcn.dept_id = d.dept_id
      AND lcn.gpu_model IS NOT NULL
      AND lcn.node_status = 'Operational'
);
```

### Soal 34
Tampilkan kontrak aktif yang total nilai biayanya melebihi rata-rata nilai total seluruh kontrak aktif di kampus.
```sql
SELECT pc.contract_id, pc.contract_code, pc.funding_source,
       ROUND(SUM(csi.negotiated_annual_idr)::NUMERIC, 2) AS contract_total_idr
FROM procurement_contracts pc
JOIN contract_software_items csi ON pc.contract_id = csi.contract_id
WHERE pc.contract_status = 'Active'
GROUP BY pc.contract_id, pc.contract_code, pc.funding_source
HAVING SUM(csi.negotiated_annual_idr) > (
    SELECT AVG(t.total_val)
    FROM (
        SELECT csi2.contract_id, SUM(csi2.negotiated_annual_idr) AS total_val
        FROM contract_software_items csi2
        JOIN procurement_contracts pc2 ON csi2.contract_id = pc2.contract_id
        WHERE pc2.contract_status = 'Active'
        GROUP BY csi2.contract_id
    ) t
)
ORDER BY contract_total_idr DESC;
```

### Soal 35
Gabungkan (`UNION ALL`) daftar anomali sumber daya kampus: assignment personal yang masih `'Active'` pada user `'Graduated'`/`'Resigned'` dan deployment node dengan `compliance_state = 'Hardware_Mismatch'`.
```sql
SELECT 'Leaked Alumni Seat' AS anomaly_type,
       CONCAT(am.full_name, ' (', am.academic_status, ')') AS subject_info,
       usa.assigned_date AS detected_ref_date
FROM user_seat_assignments usa
JOIN academic_members am ON usa.member_id = am.member_id
WHERE usa.assignment_status = 'Active'
  AND am.academic_status IN ('Graduated', 'Resigned')

UNION ALL

SELECT 'Hardware Mismatch' AS anomaly_type,
       CONCAT(lcn.node_code, ' - ', COALESCE(lcn.gpu_model, 'NO_GPU')) AS subject_info,
       ndl.installed_at::DATE AS detected_ref_date
FROM node_deployments_logs ndl
JOIN lab_compute_nodes lcn ON ndl.node_id = lcn.node_id
WHERE ndl.uninstalled_at IS NULL
  AND ndl.compliance_state = 'Hardware_Mismatch';
```

### Soal 36
Tampilkan node komputasi lab yang total jam pemakaian bulanannya melampaui rata-rata pemakaian bulanan seluruh node pada `node_type` yang sama.
```sql
SELECT lcn.node_id, lcn.node_code, lcn.node_type,
       ROUND(SUM(ndl.monthly_usage_hours)::NUMERIC, 2) AS node_hours
FROM lab_compute_nodes lcn
JOIN node_deployments_logs ndl ON lcn.node_id = ndl.node_id
WHERE ndl.uninstalled_at IS NULL
GROUP BY lcn.node_id, lcn.node_code, lcn.node_type
HAVING SUM(ndl.monthly_usage_hours) > (
    SELECT COALESCE(SUM(ndl2.monthly_usage_hours), 0) / COUNT(DISTINCT lcn2.node_id)
    FROM lab_compute_nodes lcn2
    LEFT JOIN node_deployments_logs ndl2
        ON lcn2.node_id = ndl2.node_id AND ndl2.uninstalled_at IS NULL
    WHERE lcn2.node_type = lcn.node_type
);
```

### Soal 37
Tampilkan kontrak beserta total kuota kursinya yang nilai `seat_quota` per itemnya selalu lebih besar atau sama dengan seluruh kuota pada kontrak sumber dana `'Hibah_Riset'` untuk software yang sama (`>= ALL`).
```sql
SELECT pc.contract_code, sc.software_name, pc.funding_source, csi.seat_quota
FROM contract_software_items csi
JOIN procurement_contracts pc ON csi.contract_id = pc.contract_id
JOIN software_catalog sc ON csi.software_id = sc.software_id
WHERE csi.seat_quota >= ALL (
    SELECT csi2.seat_quota
    FROM contract_software_items csi2
    JOIN procurement_contracts pc2 ON csi2.contract_id = pc2.contract_id
    WHERE pc2.funding_source = 'Hibah_Riset'
      AND csi2.software_id = csi.software_id
);
```

### Soal 38
Buat `VIEW` bernama `v_gpu_lab_utilization` yang meringkas tiap node GPU (`gpu_model IS NOT NULL`): kode node, departemen, model GPU, jumlah software aktif terpasang, dan total jam pemakaian bulanannya.
```sql
CREATE OR REPLACE VIEW v_gpu_lab_utilization AS
SELECT lcn.node_id, lcn.node_code, d.dept_name, lcn.gpu_model, lcn.ram_gb,
       COUNT(ndl.deployment_id) AS active_software_count,
       ROUND(COALESCE(SUM(ndl.monthly_usage_hours), 0)::NUMERIC, 2) AS total_monthly_hours
FROM lab_compute_nodes lcn
JOIN departments d ON lcn.dept_id = d.dept_id
LEFT JOIN node_deployments_logs ndl
    ON lcn.node_id = ndl.node_id AND ndl.uninstalled_at IS NULL
WHERE lcn.gpu_model IS NOT NULL
GROUP BY lcn.node_id, lcn.node_code, d.dept_name, lcn.gpu_model, lcn.ram_gb;
```

### Soal 39
Temukan software komersial yang sudah dikontrak aktif, namun belum pernah didistribusikan ke mahasiswa/dosen (`user_seat_assignments`) maupun dipasang di lab (`node_deployments_logs`).
```sql
SELECT sc.software_id, sc.software_name, pc.contract_code, csi.seat_quota
FROM contract_software_items csi
JOIN procurement_contracts pc ON csi.contract_id = pc.contract_id
JOIN software_catalog sc ON csi.software_id = sc.software_id
WHERE pc.contract_status = 'Active'
  AND NOT EXISTS (SELECT 1 FROM user_seat_assignments usa WHERE usa.item_id = csi.item_id)
  AND NOT EXISTS (SELECT 1 FROM node_deployments_logs ndl WHERE ndl.item_id = csi.item_id);
```

### Soal 40
Cari vendor yang semua kontrak pengadaannya pada tahun `2025` dan `2026` selalu berstatus `'Active'` (tidak ada satupun yang `'Expired'` atau `'Terminated'`).
```sql
SELECT sv.vendor_id, sv.vendor_name
FROM software_vendors sv
WHERE EXISTS (
    SELECT 1 FROM procurement_contracts pc
    WHERE pc.vendor_id = sv.vendor_id AND pc.fiscal_year IN (2025, 2026)
)
AND NOT EXISTS (
    SELECT 1 FROM procurement_contracts pc
    WHERE pc.vendor_id = sv.vendor_id
      AND pc.fiscal_year IN (2025, 2026)
      AND pc.contract_status <> 'Active'
);
```

---

## Level 5: Complex & Analytical Queries (`CTE`, `WITH RECURSIVE`, Window Functions, Pareto, Cohort)

### Soal 41
Gunakan CTE dan `DENSE_RANK()` untuk menampilkan Top 2 departemen dengan pengeluaran lisensi aktif terbesar pada masing-masing `funding_source`.
```sql
WITH dept_funding_spend AS (
    SELECT pc.funding_source, d.dept_id, d.dept_name,
           SUM(csi.negotiated_annual_idr) AS total_spend_idr
    FROM procurement_contracts pc
    JOIN departments d ON pc.dept_id = d.dept_id
    JOIN contract_software_items csi ON pc.contract_id = csi.contract_id
    WHERE pc.contract_status = 'Active'
    GROUP BY pc.funding_source, d.dept_id, d.dept_name
),
ranked AS (
    SELECT *,
           DENSE_RANK() OVER (PARTITION BY funding_source ORDER BY total_spend_idr DESC) AS rnk
    FROM dept_funding_spend
)
SELECT funding_source, rnk, dept_name, ROUND(total_spend_idr::NUMERIC, 2) AS total_spend_idr
FROM ranked
WHERE rnk <= 2
ORDER BY funding_source, rnk;
```

### Soal 42
Bangun struktur organisasi lengkap kampus (dari level Fakultas/Unit hingga Lab Riset beserta jalur hierarkinya) menggunakan `WITH RECURSIVE`.
```sql
WITH RECURSIVE org_tree AS (
    SELECT dept_id, dept_code, dept_name, dept_level, parent_dept_id,
           1 AS depth_level,
           dept_name::TEXT AS full_path
    FROM departments
    WHERE parent_dept_id IS NULL

    UNION ALL

    SELECT d.dept_id, d.dept_code, d.dept_name, d.dept_level, d.parent_dept_id,
           ot.depth_level + 1,
           ot.full_path || ' > ' || d.dept_name
    FROM departments d
    JOIN org_tree ot ON d.parent_dept_id = ot.dept_id
)
SELECT dept_code, dept_level, depth_level, full_path
FROM org_tree
ORDER BY full_path;
```

### Soal 43
Hitung tren total belanja pengadaan tahunan kampus per `fiscal_year` beserta akumulasi kumulatifnya dan selisih kenaikan/penurunan dari tahun sebelumnya (*YoY Change*) menggunakan `LAG()`.
```sql
WITH yearly_spend AS (
    SELECT pc.fiscal_year,
           SUM(csi.negotiated_annual_idr) AS annual_spend
    FROM procurement_contracts pc
    JOIN contract_software_items csi ON pc.contract_id = csi.contract_id
    WHERE pc.contract_status <> 'Terminated'
    GROUP BY pc.fiscal_year
)
SELECT fiscal_year,
       ROUND(annual_spend::NUMERIC, 2) AS annual_spend_idr,
       ROUND(SUM(annual_spend) OVER (ORDER BY fiscal_year)::NUMERIC, 2) AS cumulative_spend_idr,
       ROUND((annual_spend - LAG(annual_spend) OVER (ORDER BY fiscal_year))::NUMERIC, 2) AS yoy_diff_idr
FROM yearly_spend
ORDER BY fiscal_year;
```

### Soal 44
Analisis Pareto anggaran vendor: urutkan vendor dari total nilai kontrak aktif terbesar ke terkecil dan tampilkan vendor yang menyumbang 80% pertama total anggaran software kampus.
```sql
WITH vendor_spend AS (
    SELECT sv.vendor_id, sv.vendor_name,
           SUM(csi.negotiated_annual_idr) AS spend_idr
    FROM software_vendors sv
    JOIN procurement_contracts pc ON sv.vendor_id = pc.vendor_id
    JOIN contract_software_items csi ON pc.contract_id = csi.contract_id
    WHERE pc.contract_status = 'Active'
    GROUP BY sv.vendor_id, sv.vendor_name
),
pareto AS (
    SELECT vendor_id, vendor_name, spend_idr,
           SUM(spend_idr) OVER (ORDER BY spend_idr DESC, vendor_id ASC) AS cum_spend,
           SUM(spend_idr) OVER () AS total_campus_spend
    FROM vendor_spend
)
SELECT vendor_name,
       ROUND(spend_idr::NUMERIC, 2) AS spend_idr,
       ROUND((cum_spend * 100.0 / total_campus_spend)::NUMERIC, 2) AS cumulative_pct
FROM pareto
WHERE (cum_spend - spend_idr) * 100.0 / total_campus_spend < 80.0
ORDER BY spend_idr DESC;
```

### Soal 45
Gunakan `NTILE(4)` untuk mengelompokkan perangkat lab aktif berdasarkan total `monthly_usage_hours` menjadi 4 kuartil beban kerja (Kuartil 1 = paling jarang dipakai, Kuartil 4 = paling sibuk).
```sql
WITH node_hours AS (
    SELECT lcn.node_id, lcn.node_code, lcn.node_type,
           COALESCE(SUM(ndl.monthly_usage_hours), 0) AS total_hours
    FROM lab_compute_nodes lcn
    LEFT JOIN node_deployments_logs ndl
        ON lcn.node_id = ndl.node_id AND ndl.uninstalled_at IS NULL
    WHERE lcn.node_status = 'Operational'
    GROUP BY lcn.node_id, lcn.node_code, lcn.node_type
)
SELECT node_code, node_type,
       ROUND(total_hours::NUMERIC, 2) AS total_hours,
       NTILE(4) OVER (ORDER BY total_hours ASC, node_id ASC) AS workload_quartile
FROM node_hours;
```

### Soal 46
Untuk tiap kontrak item (`contract_software_items`), hitung rata-rata biaya per kursi (*cost per seat*) lalu bandingkan dengan rata-rata *cost per seat* seluruh item dalam kategori software yang sama menggunakan Window Function.
```sql
SELECT pc.contract_code,
       sc.software_name,
       sc.category,
       ROUND((csi.negotiated_annual_idr / csi.seat_quota)::NUMERIC, 2) AS cost_per_seat_idr,
       ROUND(AVG(csi.negotiated_annual_idr / csi.seat_quota) OVER (PARTITION BY sc.category)::NUMERIC, 2) AS category_avg_cps_idr
FROM contract_software_items csi
JOIN procurement_contracts pc ON csi.contract_id = pc.contract_id
JOIN software_catalog sc ON csi.software_id = sc.software_id
WHERE pc.contract_status = 'Active';
```

### Soal 47
Hitung tingkat pemanfaatan kursi personal (`user_seat_assignments`) per departemen dan peringkat tiap anggota berdasarkan jumlah lisensi aktif yang dipegangnya di departemennya (`RANK() OVER (PARTITION BY dept_id ...)`).
```sql
WITH member_counts AS (
    SELECT d.dept_id, d.dept_name, am.member_id, am.full_name, am.member_role,
           COUNT(usa.assignment_id) AS active_licenses
    FROM academic_members am
    JOIN departments d ON am.dept_id = d.dept_id
    JOIN user_seat_assignments usa ON am.member_id = usa.member_id
    WHERE usa.assignment_status = 'Active' AND usa.revoked_date IS NULL
    GROUP BY d.dept_id, d.dept_name, am.member_id, am.full_name, am.member_role
)
SELECT dept_name, full_name, member_role, active_licenses,
       RANK() OVER (PARTITION BY dept_id ORDER BY active_licenses DESC) AS dept_rank
FROM member_counts
ORDER BY dept_name, dept_rank;
```

### Soal 48
Deteksi *Software Co-Deployment*: temukan 5 pasangan software berbeda yang paling sering diinstal bersamaan di perangkat `lab_compute_nodes` yang sama.
```sql
SELECT sc1.software_name AS software_a,
       sc2.software_name AS software_b,
       COUNT(DISTINCT ndl1.node_id) AS shared_nodes_count
FROM node_deployments_logs ndl1
JOIN contract_software_items csi1 ON ndl1.item_id = csi1.item_id
JOIN node_deployments_logs ndl2
    ON ndl1.node_id = ndl2.node_id
   AND ndl1.deployment_id < ndl2.deployment_id
JOIN contract_software_items csi2 ON ndl2.item_id = csi2.item_id
JOIN software_catalog sc1 ON csi1.software_id = sc1.software_id
JOIN software_catalog sc2 ON csi2.software_id = sc2.software_id
WHERE ndl1.uninstalled_at IS NULL
  AND ndl2.uninstalled_at IS NULL
  AND sc1.software_id < sc2.software_id
GROUP BY sc1.software_id, sc1.software_name, sc2.software_id, sc2.software_name
ORDER BY shared_nodes_count DESC
LIMIT 5;
```

### Soal 49
Hitung rata-rata selisih hari antar alokasi berurutan oleh anggota yang sama menggunakan `LAG()` untuk anggota dengan minimal 2 riwayat alokasi.
```sql
WITH member_alloc_seq AS (
    SELECT member_id, assigned_date,
           LAG(assigned_date) OVER (
               PARTITION BY member_id
               ORDER BY assigned_date ASC, assignment_id ASC
           ) AS prev_assigned_date
    FROM user_seat_assignments
)
SELECT am.member_id, am.full_name, am.member_role,
       COUNT(mas.prev_assigned_date) + 1 AS total_allocations,
       ROUND(AVG(mas.assigned_date - mas.prev_assigned_date)::NUMERIC, 1) AS avg_days_between_allocs
FROM member_alloc_seq mas
JOIN academic_members am ON mas.member_id = am.member_id
WHERE mas.prev_assigned_date IS NOT NULL
GROUP BY am.member_id, am.full_name, am.member_role
ORDER BY avg_days_between_allocs ASC;
```

### Soal 50
Buat *Campus IT Governance Audit Scorecard* dengan minimal 3 CTE per departemen: total anggaran kontrak aktif, jumlah kursi alumni yang masih bocor (*leaked seats*), jumlah node idle (> 60 hari), jumlah mismatch hardware, dan hitung `governance_alert_score`.
```sql
WITH dept_budget AS (
    SELECT pc.dept_id,
           SUM(csi.negotiated_annual_idr) AS active_budget_idr
    FROM procurement_contracts pc
    JOIN contract_software_items csi ON pc.contract_id = csi.contract_id
    WHERE pc.contract_status = 'Active'
    GROUP BY pc.dept_id
),
dept_leaked_seats AS (
    SELECT am.dept_id,
           COUNT(usa.assignment_id) AS leaked_alumni_seats
    FROM user_seat_assignments usa
    JOIN academic_members am ON usa.member_id = am.member_id
    WHERE usa.assignment_status = 'Active'
      AND usa.revoked_date IS NULL
      AND am.academic_status IN ('Graduated', 'Resigned')
    GROUP BY am.dept_id
),
dept_node_issues AS (
    SELECT lcn.dept_id,
           COUNT(CASE WHEN ndl.last_active_at < NOW() - INTERVAL '60 days' THEN 1 END) AS idle_deployments,
           COUNT(CASE WHEN ndl.compliance_state = 'Hardware_Mismatch' THEN 1 END) AS hardware_mismatches
    FROM node_deployments_logs ndl
    JOIN lab_compute_nodes lcn ON ndl.node_id = lcn.node_id
    WHERE ndl.uninstalled_at IS NULL
    GROUP BY lcn.dept_id
)
SELECT d.dept_code, d.dept_name,
       ROUND(COALESCE(db.active_budget_idr, 0)::NUMERIC, 2) AS active_budget_idr,
       COALESCE(dls.leaked_alumni_seats, 0) AS leaked_alumni_seats,
       COALESCE(dni.idle_deployments, 0) AS idle_deployments,
       COALESCE(dni.hardware_mismatches, 0) AS hardware_mismatches,
       (
           COALESCE(dls.leaked_alumni_seats, 0) * 2 +
           COALESCE(dni.idle_deployments, 0) +
           COALESCE(dni.hardware_mismatches, 0) * 3
       ) AS governance_alert_score
FROM departments d
LEFT JOIN dept_budget db ON d.dept_id = db.dept_id
LEFT JOIN dept_leaked_seats dls ON d.dept_id = dls.dept_id
LEFT JOIN dept_node_issues dni ON d.dept_id = dni.dept_id
ORDER BY governance_alert_score DESC, active_budget_idr DESC;
```
