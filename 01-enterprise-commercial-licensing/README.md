# Ide 1: Enterprise Commercial Software & AI/GPU License Management (`commercial_license_db`)

> **Kategori Ketentuan 1:** Perusahaan IT / Authorized B2B Reseller & Solution Partner (adaptasi riil dari ekosistem lisensi komersial seperti **Microsoft** & **NVIDIA**).
> **Dialek SQL:** **PostgreSQL 14+ / 16+**

---

## 1. Latar Belakang & Strategi Lolos Ketentuan 1 (Studi Kasus Nyata)

Ide awal Anda adalah membuat database lisensi komersial seperti yang digunakan di perusahaan teknologi global (Microsoft, NVIDIA). Secara domain bisnis, topik ini **sangat kuat, relevan dengan industri 2026, dan hampir pasti berbeda dari mayoritas kelompok lain** (yang biasanya mengambil kasir UMKM, perpustakaan, atau klinik) sehingga berpeluang besar memperoleh **nilai tambah keunikan**.

### Mengapa Perlu Adaptasi Perspektif?
Ketentuan 1 mensyaratkan **studi kasus riil dengan data diperoleh dari pihak terkait**. Mengklaim mengambil data riil langsung dari kantor pusat Microsoft atau NVIDIA tidak realistis karena data kontrak dan telemetri lisensi korporasi mereka bersifat rahasia.

### Cara Adaptasi agar 100% Sah dan Riil:
Jadikan studi kasusnya **Perusahaan Partner / Authorized Reseller Solusi Enterprise Microsoft & NVIDIA di Indonesia** (misalnya PT Nusantara Cloud & AI Solution, atau perusahaan IT integrator/reseller lokal tempat kenalan/senior magang).
- **Data yang bisa diminta/diobservasi dari pihak terkait:**
  1. Daftar segmen klien B2B (perusahaan perbankan, manufaktur, universitas, rumah sakit, startup AI) — nama perusahaan dapat disamarkan (*anonymized*) bila diminta NDA, sementara struktur sektor & segmennya tetap riil.
  2. Katalog produk & skema lisensi komersial yang memang dipublikasikan terbuka (Microsoft 365 E3/E5, SQL Server 2022 Enterprise, Windows Server 2025, Visual Studio Enterprise, NVIDIA AI Enterprise, NVIDIA vGPU, Omniverse Enterprise).
  3. Alur pemesanan (*New Purchase, Renewal, Upgrade, Seat Expansion*), termin pembayaran, penerbitan *entitlement key*, dan pelaporan aktivasi perangkat (*machine fingerprint & heartbeat*).

---

## 2. Aturan Bisnis (*Business Rules*)

1. **Pelanggan & Perangkat:** Satu perusahaan klien (`customers`) dapat mendaftarkan banyak perangkat server/workstation (`client_endpoints`), masing-masing diidentifikasi unik oleh `machine_fingerprint`.
2. **Transaksi Penjualan Multi-Channel:** Satu pemesanan (`license_orders`) ditangani oleh tepat satu Account Executive (`sales_reps`), dan opsional melalui satu mitra reseller (`partners`). Jika `partner_id` bernilai `NULL`, transaksi berstatus **Direct Sales**.
3. **Detail Order (M:N #1):** Satu order dapat memuat banyak produk (`software_products`), dan satu produk dapat muncul di banyak order. Harga kesepakatan (`unit_price_at_sale`) dan diskon (`discount_pct`) dicatat sebagai *historical snapshot* pada tabel **`order_items`** karena harga katalog di `software_products` dapat berubah sewaktu-waktu.
4. **Penerbitan Kunci Lisensi:** Satu item pembelian (`order_items`) dapat menghasilkan satu atau lebih `license_keys` (misalnya klien membeli 20 kursi lalu dipecah menjadi 12 kursi untuk kantor Jakarta dan 8 kursi untuk kantor Surabaya). Lisensi tipe `Perpetual` memiliki `expiry_date = NULL`.
5. **Aktivasi & Telemetri (M:N #2):** Satu kunci lisensi *volume/floating* dapat diaktivasi pada banyak perangkat (`client_endpoints`), dan satu perangkat dapat menjalankan beberapa kunci lisensi sekaligus (misal OS + Database + GPU AI Suite). Setiap aktivasi mencatat `seats_consumed`, waktu aktivasi/deaktivasi, dan `last_heartbeat_at` pada tabel **`license_activations`**.
6. **Hierarki Sales:** Tabel `sales_reps` memiliki relasi rekursif (`manager_id`) untuk memodelkan struktur tim Regional Manager dan Account Executive.

---

## 3. Desain CDM, Normalisasi (1NF $\rightarrow$ 3NF), dan PDM

### A. Conceptual Data Model (CDM)
CDM terdiri dari **7 Entitas Utama**, **1 Relasi Rekursif**, dan **2 Relasi Many-to-Many (M:N)** (memenuhi syarat minimal 5 entitas dan minimal 1 relasi M:N):

```mermaid
erDiagram
    CUSTOMER ||--o{ CLIENT_ENDPOINT : "mendaftarkan (1:N)"
    CUSTOMER ||--o{ LICENSE_ORDER : "memesan (1:N)"
    SALES_REP ||--o{ SALES_REP : "membawahi (1:N rekursif)"
    SALES_REP ||--o{ LICENSE_ORDER : "menangani (1:N)"
    PARTNER ||--o{ LICENSE_ORDER : "menyalurkan (1:N)"
    LICENSE_ORDER }o--o{ SOFTWARE_PRODUCT : "memuat item (M:N)"
    ORDER_ITEM ||--o{ LICENSE_KEY : "menerbitkan (1:N)"
    LICENSE_KEY }o--o{ CLIENT_ENDPOINT : "diaktivasi pada (M:N)"
```

### B. Pembuktian Normalisasi hingga 3NF
- **1NF (Atomik & Tanpa Grup Berulang):** Setiap sel menyimpan satu nilai atomik. Daftar produk dalam satu order tidak disimpan sebagai teks dipisah koma, melainkan dipecah ke baris-baris `order_items`.
- **2NF (Tidak Ada Ketergantungan Parsial):** Pada tabel asosiatif `order_items` dan `license_activations`, seluruh atribut non-kunci (seperti `quantity_seats`, `discount_pct`, `seats_consumed`) bergantung penuh pada kunci utama masing-masing (`order_item_id` / pasangan `order_id, product_id`), bukan pada salah satu sisi saja.
- **3NF (Tidak Ada Ketergantungan Transitif):**
  - Kolom `total_amount_usd` **sengaja tidak disimpan** di `license_orders` karena merupakan atribut turunan dari `SUM(quantity_seats * unit_price_at_sale * (1 - discount_pct/100))` di `order_items`.
  - Kolom `partner_tier` tidak menentukan diskon tetap di `partners`; diskon dinegosiasikan per transaksi pada `order_items.discount_pct`.
  - `order_items.unit_price_at_sale` bukan duplikasi dari `software_products.list_price_usd`, melainkan harga historis saat kontrak disepakati (tetap valid meski harga katalog naik tahun berikutnya).

### C. Physical Data Model (PDM) & Klasifikasi Jumlah Baris (Ketentuan 3)

| Klasifikasi | Nama Tabel | Minimal Baris (Ketentuan 3) | Target di `seed.sql` | Keterangan Relasi |
| :--- | :--- | :---: | :---: | :--- |
| **Master** | `customers` | $\ge 20$ | **25 baris** | Perusahaan/Instansi klien berbagai segmen & industri |
| **Master** | `software_products` | $\ge 20$ | **24 baris** | Katalog SKU NVIDIA & Microsoft (termasuk produk baru belum terjual) |
| **Master** | `sales_reps` | $\ge 20$ | **21 baris** | 3 Manager + 18 Account Executive lintas region |
| **Master** | `partners` | $\ge 20$ | **20 baris** | Mitra reseller Platinum, Gold, Silver, Authorized |
| **Master** | `client_endpoints` | $\ge 20$ | **40 baris** | Server GPU, Cloud VM, Workstation, DB Server klien |
| **Transaksi** | `license_orders` | $\ge 80$ | **90 baris** | Order 2024–2026 (`Paid`, `Pending`, `Overdue`, `Cancelled`) |
| **Hasil M:N #1** | `order_items` | $\ge 80$ | **145 baris** | Resolusi M:N `license_orders` $\leftrightarrow$ `software_products` |
| **Transaksi** | `license_keys` | $\ge 80$ | **150 baris** | Kunci lisensi aktif, expired, perpetual, dan akan habis $\le$ 60 hari |
| **Hasil M:N #2** | `license_activations` | $\ge 80$ | **180 baris** | Resolusi M:N `license_keys` $\leftrightarrow$ `client_endpoints` |

---

## 4. Delapan Kueri Vital Penetapan Kebijakan (Ketentuan 4 — PostgreSQL)

Setiap anggota kelompok wajib memiliki **2 kueri vital unik** yang memanfaatkan `JOIN`, agregasi / `GROUP BY`, dan `Subquery` untuk menghasilkan informasi penentu kebijakan manajemen.

### Anggota 1 — Kueri 1: Audit Pelanggaran Penggunaan Kursi (*Seat Over-Allocation*)
- **Kebijakan yang Didukung:** Penerbitan surat peringatan audit kepatuhan (*license compliance audit*) dan tagihan ekspansi kursi (*true-up billing*) bagi klien yang mengaktifkan kursi melebihi jatah kontrak.
```sql
SELECT
    c.customer_id,
    c.company_name,
    sp.product_name,
    COUNT(lk.license_id) AS violating_keys_count,
    SUM(lk.allocated_seats) AS total_allocated,
    SUM(act.active_seats_used) AS total_consumed,
    SUM(act.active_seats_used - lk.allocated_seats) AS total_excess_seats
FROM license_keys lk
JOIN (
    SELECT license_id, SUM(seats_consumed) AS active_seats_used
    FROM license_activations
    WHERE deactivated_at IS NULL
    GROUP BY license_id
) act ON lk.license_id = act.license_id
JOIN order_items oi ON lk.order_item_id = oi.order_item_id
JOIN license_orders lo ON oi.order_id = lo.order_id
JOIN customers c ON lo.customer_id = c.customer_id
JOIN software_products sp ON oi.product_id = sp.product_id
WHERE lk.status = 'Active'
  AND act.active_seats_used > lk.allocated_seats
GROUP BY c.customer_id, c.company_name, sp.product_name
ORDER BY total_excess_seats DESC;
```

### Anggota 1 — Kueri 2: Retensi Klien Bernilai Tinggi Berisiko *Churn* ($\le$ 60 Hari)
- **Kebijakan yang Didukung:** Penetapan program prioritas *retention discount* dan pendampingan tim *Customer Success* untuk klien bernilai di atas rata-rata yang kontraknya habis dalam 60 hari namun belum mengajukan *Renewal*.
```sql
SELECT
    c.customer_id,
    c.company_name,
    c.segment,
    COUNT(lk.license_id) AS expiring_licenses,
    MIN(lk.expiry_date) AS nearest_expiry,
    ROUND(SUM(oi.quantity_seats * oi.unit_price_at_sale * (1 - oi.discount_pct / 100.0))::NUMERIC, 2) AS at_risk_revenue_usd
FROM license_keys lk
JOIN order_items oi ON lk.order_item_id = oi.order_item_id
JOIN license_orders lo ON oi.order_id = lo.order_id
JOIN customers c ON lo.customer_id = c.customer_id
JOIN software_products sp ON oi.product_id = sp.product_id
WHERE sp.license_model = 'Subscription'
  AND lk.status = 'Active'
  AND lk.expiry_date BETWEEN CURRENT_DATE AND (CURRENT_DATE + INTERVAL '60 days')::DATE
  AND NOT EXISTS (
      SELECT 1
      FROM license_orders r_lo
      JOIN order_items r_oi ON r_lo.order_id = r_oi.order_id
      WHERE r_lo.customer_id = lo.customer_id
        AND r_oi.product_id = oi.product_id
        AND r_lo.order_type = 'Renewal'
        AND r_lo.order_date >= lk.issued_date
  )
GROUP BY c.customer_id, c.company_name, c.segment
HAVING SUM(oi.quantity_seats * oi.unit_price_at_sale * (1 - oi.discount_pct / 100.0)) > (
    SELECT AVG(item_val)
    FROM (
        SELECT quantity_seats * unit_price_at_sale * (1 - discount_pct / 100.0) AS item_val
        FROM order_items
    ) avg_tbl
)
ORDER BY nearest_expiry ASC, at_risk_revenue_usd DESC;
```

### Anggota 2 — Kueri 3: Evaluasi Risiko Piutang & Penurunan Tier Partner Reseller
- **Kebijakan yang Didukung:** Peninjauan ulang status kemitraan (*Platinum/Gold*) dan pembatasan fasilitas kredit bagi partner yang rasio transaksi `Overdue`-nya melampaui rata-rata seluruh partner.
```sql
WITH partner_stats AS (
    SELECT
        p.partner_id,
        p.partner_name,
        p.partner_tier,
        COUNT(DISTINCT lo.order_id) AS total_orders,
        COUNT(DISTINCT CASE WHEN lo.payment_status = 'Overdue' THEN lo.order_id END) AS overdue_orders,
        ROUND((
            COUNT(DISTINCT CASE WHEN lo.payment_status = 'Overdue' THEN lo.order_id END) * 100.0
            / COUNT(DISTINCT lo.order_id)
        )::NUMERIC, 2) AS overdue_rate_pct,
        ROUND(SUM(CASE WHEN lo.payment_status = 'Overdue'
                       THEN oi.quantity_seats * oi.unit_price_at_sale * (1 - oi.discount_pct / 100.0)
                       ELSE 0 END)::NUMERIC, 2) AS overdue_amount_usd
    FROM partners p
    JOIN license_orders lo ON p.partner_id = lo.partner_id
    JOIN order_items oi ON lo.order_id = oi.order_id
    WHERE lo.payment_status <> 'Cancelled'
    GROUP BY p.partner_id, p.partner_name, p.partner_tier
)
SELECT *
FROM partner_stats
WHERE overdue_rate_pct > (
    SELECT COUNT(CASE WHEN payment_status = 'Overdue' THEN 1 END) * 100.0 / COUNT(*)
    FROM license_orders
    WHERE partner_id IS NOT NULL AND payment_status <> 'Cancelled'
)
ORDER BY overdue_amount_usd DESC;
```

### Anggota 2 — Kueri 4: Deteksi Produk "Shelfware" (Utilisasi Rendah)
- **Kebijakan yang Didukung:** Evaluasi strategi harga, *bundling*, atau kewajiban sesi *technical onboarding* untuk produk yang tingkat aktivasinya berada di bawah rata-rata utilisasi seluruh produk aktif.
```sql
WITH product_util AS (
    SELECT
        sp.product_id,
        sp.product_name,
        sp.product_family,
        SUM(lk.allocated_seats) AS total_sold_seats,
        COALESCE(SUM(act.used_seats), 0) AS total_active_seats,
        ROUND((COALESCE(SUM(act.used_seats), 0) * 100.0 / NULLIF(SUM(lk.allocated_seats), 0))::NUMERIC, 2) AS utilization_pct
    FROM software_products sp
    JOIN order_items oi ON sp.product_id = oi.product_id
    JOIN license_keys lk ON oi.order_item_id = lk.order_item_id
    LEFT JOIN (
        SELECT license_id, SUM(seats_consumed) AS used_seats
        FROM license_activations
        WHERE deactivated_at IS NULL
        GROUP BY license_id
    ) act ON lk.license_id = act.license_id
    WHERE lk.status = 'Active'
    GROUP BY sp.product_id, sp.product_name, sp.product_family
)
SELECT *
FROM product_util
WHERE utilization_pct < (
    SELECT SUM(COALESCE(act2.used_seats, 0)) * 100.0 / NULLIF(SUM(lk2.allocated_seats), 0)
    FROM license_keys lk2
    LEFT JOIN (
        SELECT license_id, SUM(seats_consumed) AS used_seats
        FROM license_activations
        WHERE deactivated_at IS NULL
        GROUP BY license_id
    ) act2 ON lk2.license_id = act2.license_id
    WHERE lk2.status = 'Active'
)
ORDER BY utilization_pct ASC;
```

### Anggota 3 — Kueri 5: Audit Pencapaian Target Sales Rep dengan "Obral Diskon"
- **Kebijakan yang Didukung:** Penetapan batas maksimal kewenangan diskon sales (*discount approval threshold*) dan penyesuaian skema komisi berbasis margin bersih, bukan sekadar omzet kotor.
```sql
SELECT
    sr.rep_id,
    sr.full_name,
    sr.region,
    sr.quarterly_target_usd,
    ROUND(SUM(oi.quantity_seats * oi.unit_price_at_sale * (1 - oi.discount_pct / 100.0))::NUMERIC, 2) AS achieved_revenue_usd,
    ROUND(AVG(oi.discount_pct)::NUMERIC, 2) AS avg_discount_pct
FROM sales_reps sr
JOIN license_orders lo ON sr.rep_id = lo.rep_id
JOIN order_items oi ON lo.order_id = oi.order_id
WHERE lo.payment_status = 'Paid'
  AND lo.order_date >= (CURRENT_DATE - INTERVAL '180 days')::DATE
GROUP BY sr.rep_id, sr.full_name, sr.region, sr.quarterly_target_usd
HAVING SUM(oi.quantity_seats * oi.unit_price_at_sale * (1 - oi.discount_pct / 100.0)) >= sr.quarterly_target_usd
   AND AVG(oi.discount_pct) > (
       SELECT AVG(oi2.discount_pct)
       FROM order_items oi2
       JOIN license_orders lo2 ON oi2.order_id = lo2.order_id
       WHERE lo2.payment_status = 'Paid'
         AND lo2.order_date >= (CURRENT_DATE - INTERVAL '180 days')::DATE
   )
ORDER BY avg_discount_pct DESC;
```

### Anggota 3 — Kueri 6: Kebijakan Reklamasi Otomatis Kursi pada "Zombie Endpoints"
- **Kebijakan yang Didukung:** Pemberlakuan kebijakan pelepasan otomatis (*auto-reclaim license seat*) setelah 90 hari perangkat tidak mengirim *heartbeat*, agar kursi tidak tersangkut pada VM atau server yang sudah mati.
```sql
SELECT
    c.customer_id,
    c.company_name,
    ce.hardware_type,
    COUNT(DISTINCT ce.endpoint_id) AS zombie_endpoints,
    SUM(la.seats_consumed) AS reclaimable_seats
FROM license_activations la
JOIN client_endpoints ce ON la.endpoint_id = ce.endpoint_id
JOIN customers c ON ce.customer_id = c.customer_id
JOIN license_keys lk ON la.license_id = lk.license_id
WHERE la.deactivated_at IS NULL
  AND lk.status = 'Active'
  AND la.last_heartbeat_at < NOW() - INTERVAL '90 days'
GROUP BY c.customer_id, c.company_name, ce.hardware_type
HAVING SUM(la.seats_consumed) > (
    SELECT AVG(allocated_seats)
    FROM license_keys
    WHERE status = 'Active'
)
ORDER BY reclaimable_seats DESC;
```

### Anggota 4 — Kueri 7: Analisis Konsentrasi Ketergantungan Sektor Industri
- **Kebijakan yang Didukung:** Penentuan alokasi anggaran pemasaran untuk diversifikasi pasar apabila satu sektor industri mendominasi terlalu tinggi (> 30% pendapatan).
```sql
SELECT
    c.industry,
    COUNT(DISTINCT c.customer_id) AS active_customers,
    COUNT(DISTINCT lo.order_id) AS total_orders,
    ROUND(SUM(oi.quantity_seats * oi.unit_price_at_sale * (1 - oi.discount_pct / 100.0))::NUMERIC, 2) AS industry_revenue_usd,
    ROUND((
        SUM(oi.quantity_seats * oi.unit_price_at_sale * (1 - oi.discount_pct / 100.0)) * 100.0
        / (
            SELECT SUM(oi2.quantity_seats * oi2.unit_price_at_sale * (1 - oi2.discount_pct / 100.0))
            FROM order_items oi2
            JOIN license_orders lo2 ON oi2.order_id = lo2.order_id
            WHERE lo2.payment_status IN ('Paid', 'Pending')
        )
    )::NUMERIC, 2) AS revenue_share_pct
FROM customers c
JOIN license_orders lo ON c.customer_id = lo.customer_id
JOIN order_items oi ON lo.order_id = oi.order_id
WHERE lo.payment_status IN ('Paid', 'Pending')
GROUP BY c.industry
ORDER BY revenue_share_pct DESC;
```

### Anggota 4 — Kueri 8: Kebijakan *Credit Hold* pada Klien Ekspansi Besar yang Menunggak
- **Kebijakan yang Didukung:** Penangguhan penerbitan `license_key` baru (*automated credit hold*) bagi klien dengan total belanja di atas rata-rata segmennya namun memiliki invoice berstatus `'Overdue'`.
```sql
SELECT
    c.customer_id,
    c.company_name,
    c.segment,
    COUNT(DISTINCT lo.order_id) AS total_orders,
    ROUND(SUM(CASE WHEN lo.payment_status = 'Overdue'
                   THEN oi.quantity_seats * oi.unit_price_at_sale * (1 - oi.discount_pct / 100.0)
                   ELSE 0 END)::NUMERIC, 2) AS overdue_balance_usd,
    ROUND(SUM(oi.quantity_seats * oi.unit_price_at_sale * (1 - oi.discount_pct / 100.0))::NUMERIC, 2) AS lifetime_spend_usd
FROM customers c
JOIN license_orders lo ON c.customer_id = lo.customer_id
JOIN order_items oi ON lo.order_id = oi.order_id
WHERE lo.payment_status <> 'Cancelled'
  AND EXISTS (
      SELECT 1
      FROM license_orders lo_od
      WHERE lo_od.customer_id = c.customer_id
        AND lo_od.payment_status = 'Overdue'
  )
GROUP BY c.customer_id, c.company_name, c.segment
HAVING SUM(oi.quantity_seats * oi.unit_price_at_sale * (1 - oi.discount_pct / 100.0)) > (
    SELECT SUM(oi2.quantity_seats * oi2.unit_price_at_sale * (1 - oi2.discount_pct / 100.0))
           / COUNT(DISTINCT lo2.customer_id)
    FROM license_orders lo2
    JOIN order_items oi2 ON lo2.order_id = oi2.order_id
    JOIN customers c2 ON lo2.customer_id = c2.customer_id
    WHERE c2.segment = c.segment
      AND lo2.payment_status <> 'Cancelled'
)
ORDER BY overdue_balance_usd DESC;
```

---

## 5. Cara Menjalankan di PostgreSQL (pgAdmin / DBeaver / psql)

1. Buat database kosong `commercial_license_db` di PostgreSQL.
2. Buka Query Tool pada database `commercial_license_db`, lalu jalankan seluruh isi `schema.sql`.
3. Jalankan `seed.sql` untuk mengisi seluruh tabel master ($\ge$ 20 baris) dan tabel transaksi/M:N ($\ge$ 80 baris).
4. Uji seluruh kueri di atas serta 50 soal latihan di `LATIHAN.md`.
