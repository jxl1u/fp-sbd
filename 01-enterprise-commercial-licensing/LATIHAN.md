# 50 Soal Latihan & Kunci Jawaban SQL — Ide 1 (`commercial_license_db`)

> **Dialek SQL:** **PostgreSQL 14+ / 16+** (sesuai `schema.sql` dan `seed.sql`).
> **Formula Nilai Bersih Item:** `quantity_seats * unit_price_at_sale * (1 - discount_pct / 100.0)`.

---

## Level 1: Basic Query (`SELECT`, `WHERE`, `ORDER BY`, `LIMIT`, `DISTINCT`, `LIKE`, `BETWEEN`, `IS NULL`)

### Soal 1
Tampilkan seluruh produk berjenis `'Subscription'` yang berstatus aktif dengan harga katalog di atas `500` USD, urutkan dari yang paling mahal.
```sql
SELECT product_id, sku_code, product_name, list_price_usd
FROM software_products
WHERE license_model = 'Subscription'
  AND is_active = TRUE
  AND list_price_usd > 500
ORDER BY list_price_usd DESC;
```

### Soal 2
Tampilkan daftar sektor industri (`industry`) secara unik dari seluruh pelanggan yang berasal dari negara `'Indonesia'`.
```sql
SELECT DISTINCT industry
FROM customers
WHERE country = 'Indonesia'
ORDER BY industry ASC;
```

### Soal 3
Cari pelanggan yang nama perusahaannya mengandung kata `'Tech'` atau `'Data'`, dan terdaftar pada tahun `2025`.
```sql
SELECT customer_id, company_name, segment, registered_date
FROM customers
WHERE (company_name ILIKE '%Tech%' OR company_name ILIKE '%Data%')
  AND registered_date BETWEEN '2025-01-01' AND '2025-12-31';
```

### Soal 4
Tampilkan 5 produk aktif termurah beserta kode SKU dan metrik lisensinya.
```sql
SELECT sku_code, product_name, licensing_metric, list_price_usd
FROM software_products
WHERE is_active = TRUE
ORDER BY list_price_usd ASC
LIMIT 5;
```

### Soal 5
Tampilkan seluruh kunci lisensi bertipe permanen (`expiry_date IS NULL`) yang berstatus `'Active'`.
```sql
SELECT license_id, license_key_code, allocated_seats, issued_date
FROM license_keys
WHERE expiry_date IS NULL
  AND status = 'Active';
```

### Soal 6
Tampilkan transaksi pemesanan pada kuartal I tahun 2026 (`2026-01-01` s/d `2026-03-31`) yang status pembayarannya `'Pending'` atau `'Overdue'`.
```sql
SELECT order_id, order_number, customer_id, order_date, payment_status, payment_due_date
FROM license_orders
WHERE order_date BETWEEN '2026-01-01' AND '2026-03-31'
  AND payment_status IN ('Pending', 'Overdue')
ORDER BY payment_due_date ASC;
```

### Soal 7
Tampilkan perangkat bertipe `'GPU Server'` atau `'Database Server'` dengan `compute_units` antara 4 hingga 16 (inklusif), urutkan dari unit terbesar.
```sql
SELECT endpoint_id, hostname, hardware_type, os_platform, compute_units
FROM client_endpoints
WHERE hardware_type IN ('GPU Server', 'Database Server')
  AND compute_units BETWEEN 4 AND 16
ORDER BY compute_units DESC, hostname ASC;
```

### Soal 8
Tampilkan sales rep di region `'Indonesia'` atau `'Singapore'` yang memiliki target kuartalan di atas `100000` USD, beserta estimasi target tahunan (`quarterly_target_usd * 4`).
```sql
SELECT employee_code, full_name, region, quarterly_target_usd,
       (quarterly_target_usd * 4) AS estimated_annual_target
FROM sales_reps
WHERE region IN ('Indonesia', 'Singapore')
  AND quarterly_target_usd > 100000;
```

### Soal 9
Tampilkan seluruh mitra reseller (`partners`) berstatus `'Active'` yang bukan tier `'Authorized'`, urutkan dari yang paling lama bergabung.
```sql
SELECT partner_id, partner_name, partner_tier, country, joined_date
FROM partners
WHERE contract_status = 'Active'
  AND partner_tier <> 'Authorized'
ORDER BY joined_date ASC;
```

### Soal 10
Tampilkan 10 aktivasi terbaru yang masih berjalan (`deactivated_at IS NULL`) namun berstatus `'Heartbeat_Lost'` atau `'Violation'`.
```sql
SELECT activation_id, license_id, endpoint_id, activated_at, activation_status, last_heartbeat_at
FROM license_activations
WHERE deactivated_at IS NULL
  AND activation_status IN ('Heartbeat_Lost', 'Violation')
ORDER BY activated_at DESC
LIMIT 10;
```

---

## Level 2: Aggregation, Grouping & Built-in Functions (`GROUP BY`, `HAVING`, `CASE WHEN`, Date)

### Soal 11
Hitung jumlah pelanggan untuk setiap kombinasi `segment` dan `country`, tampilkan hanya kelompok yang memiliki minimal 2 pelanggan.
```sql
SELECT segment, country, COUNT(*) AS customer_count
FROM customers
GROUP BY segment, country
HAVING COUNT(*) >= 2
ORDER BY customer_count DESC;
```

### Soal 12
Hitung jumlah produk aktif, harga minimum, harga maksimum, dan rata-rata harga katalog per `product_family`.
```sql
SELECT product_family,
       COUNT(*) AS total_products,
       MIN(list_price_usd) AS min_price,
       MAX(list_price_usd) AS max_price,
       ROUND(AVG(list_price_usd)::NUMERIC, 2) AS avg_price
FROM software_products
WHERE is_active = TRUE
GROUP BY product_family;
```

### Soal 13
Hitung total pendapatan kotor (sebelum diskon), total pendapatan bersih (setelah diskon), dan rata-rata persentase diskon pada seluruh baris `order_items`.
```sql
SELECT ROUND(SUM(quantity_seats * unit_price_at_sale)::NUMERIC, 2) AS gross_revenue_usd,
       ROUND(SUM(quantity_seats * unit_price_at_sale * (1 - discount_pct / 100.0))::NUMERIC, 2) AS net_revenue_usd,
       ROUND(AVG(discount_pct)::NUMERIC, 2) AS avg_discount_pct
FROM order_items;
```

### Soal 14
Hitung jumlah `license_orders` per bulan (format `YYYY-MM`) pada tahun 2025, urutkan secara kronologis.
```sql
SELECT TO_CHAR(order_date, 'YYYY-MM') AS order_month,
       COUNT(*) AS total_orders
FROM license_orders
WHERE order_date BETWEEN '2025-01-01' AND '2025-12-31'
GROUP BY TO_CHAR(order_date, 'YYYY-MM')
ORDER BY order_month ASC;
```

### Soal 15
Hitung total `compute_units` per `customer_id` di tabel `client_endpoints`, dan tampilkan hanya pelanggan dengan total unit $\ge 20$.
```sql
SELECT customer_id,
       COUNT(*) AS total_endpoints,
       SUM(compute_units) AS total_compute_units
FROM client_endpoints
GROUP BY customer_id
HAVING SUM(compute_units) >= 20
ORDER BY total_compute_units DESC;
```

### Soal 16
Kelompokkan `license_keys` berdasarkan `status`, hitung jumlah kunci dan total kursi yang dialokasikan per status.
```sql
SELECT status,
       COUNT(*) AS key_count,
       SUM(allocated_seats) AS total_allocated_seats
FROM license_keys
GROUP BY status;
```

### Soal 17
Klasifikasikan produk aktif ke dalam `'Budget'` (`< 200`), `'Standard'` (`200–1000`), dan `'Enterprise'` (`> 1000`), lalu hitung jumlah produk pada tiap kategori.
```sql
SELECT CASE
           WHEN list_price_usd < 200 THEN 'Budget'
           WHEN list_price_usd BETWEEN 200 AND 1000 THEN 'Standard'
           ELSE 'Enterprise'
       END AS price_tier,
       COUNT(*) AS product_count
FROM software_products
WHERE is_active = TRUE
GROUP BY CASE
             WHEN list_price_usd < 200 THEN 'Budget'
             WHEN list_price_usd BETWEEN 200 AND 1000 THEN 'Standard'
             ELSE 'Enterprise'
         END;
```

### Soal 18
Cari `order_id` yang memiliki lebih dari 2 produk berbeda dan total `quantity_seats` melebihi 25 unit di `order_items`.
```sql
SELECT order_id,
       COUNT(*) AS distinct_products,
       SUM(quantity_seats) AS total_seats
FROM order_items
GROUP BY order_id
HAVING COUNT(*) > 2 AND SUM(quantity_seats) > 25;
```

### Soal 19
Untuk seluruh order berstatus `'Pending'`, hitung selisih hari jatuh tempo (`payment_due_date - order_date`) serta tampilkan label `'Sudah Jatuh Tempo'` atau `'Belum Jatuh Tempo'`.
```sql
SELECT order_number, order_date, payment_due_date,
       (payment_due_date - order_date) AS payment_term_days,
       CASE
           WHEN payment_due_date < CURRENT_DATE THEN 'Sudah Jatuh Tempo'
           ELSE 'Belum Jatuh Tempo'
       END AS due_status
FROM license_orders
WHERE payment_status = 'Pending';
```

### Soal 20
Tampilkan `rep_id` yang menangani lebih dari 3 transaksi `'Paid'` pada tahun 2025, urutkan dari jumlah transaksi terbanyak.
```sql
SELECT rep_id, COUNT(*) AS paid_orders_2025
FROM license_orders
WHERE payment_status = 'Paid'
  AND EXTRACT(YEAR FROM order_date) = 2025
GROUP BY rep_id
HAVING COUNT(*) > 3
ORDER BY paid_orders_2025 DESC;
```

---

## Level 3: Multi-Table Joins (`INNER JOIN`, `LEFT JOIN`, `SELF JOIN`, Anti-Join)

### Soal 21
Tampilkan nomor order, nama perusahaan klien, nama sales rep, dan nama partner (tampilkan `'Direct Sales'` jika `partner_id` bernilai `NULL`) untuk semua order tahun 2026.
```sql
SELECT lo.order_number,
       c.company_name,
       sr.full_name AS sales_rep_name,
       COALESCE(p.partner_name, 'Direct Sales') AS channel_name,
       lo.order_date
FROM license_orders lo
JOIN customers c ON lo.customer_id = c.customer_id
JOIN sales_reps sr ON lo.rep_id = sr.rep_id
LEFT JOIN partners p ON lo.partner_id = p.partner_id
WHERE EXTRACT(YEAR FROM lo.order_date) = 2026
ORDER BY lo.order_date DESC;
```

### Soal 22
Tampilkan seluruh pelanggan beserta total order mereka; pelanggan yang belum pernah memesan wajib tetap muncul dengan nilai `0`.
```sql
SELECT c.customer_id, c.company_name, c.segment,
       COUNT(lo.order_id) AS total_orders
FROM customers c
LEFT JOIN license_orders lo ON c.customer_id = lo.customer_id
GROUP BY c.customer_id, c.company_name, c.segment
ORDER BY total_orders ASC, c.company_name ASC;
```

### Soal 23
Temukan seluruh produk yang belum pernah terjual satu kali pun di tabel `order_items`.
```sql
SELECT sp.product_id, sp.sku_code, sp.product_name, sp.list_price_usd
FROM software_products sp
LEFT JOIN order_items oi ON sp.product_id = oi.product_id
WHERE oi.order_item_id IS NULL;
```

### Soal 24
Tampilkan daftar `sales_reps` beserta nama atasan langsungnya menggunakan `SELF JOIN` (termasuk atasan puncak yang tidak memiliki `manager_id`).
```sql
SELECT sr.employee_code,
       sr.full_name AS sales_name,
       sr.region,
       COALESCE(mgr.full_name, 'Top Management') AS manager_name
FROM sales_reps sr
LEFT JOIN sales_reps mgr ON sr.manager_id = mgr.rep_id
ORDER BY manager_name, sales_name;
```

### Soal 25
Tampilkan detail aktivasi yang sedang aktif (`deactivated_at IS NULL`): nama perusahaan, hostname, tipe hardware, nama produk, kode lisensi, dan jumlah kursi terpakai.
```sql
SELECT c.company_name, ce.hostname, ce.hardware_type,
       sp.product_name, lk.license_key_code, la.seats_consumed
FROM license_activations la
JOIN client_endpoints ce ON la.endpoint_id = ce.endpoint_id
JOIN customers c ON ce.customer_id = c.customer_id
JOIN license_keys lk ON la.license_id = lk.license_id
JOIN order_items oi ON lk.order_item_id = oi.order_item_id
JOIN software_products sp ON oi.product_id = sp.product_id
WHERE la.deactivated_at IS NULL;
```

### Soal 26
Hitung total pendapatan bersih per `product_family` khusus dari transaksi berstatus `'Paid'`.
```sql
SELECT sp.product_family,
       ROUND(SUM(oi.quantity_seats * oi.unit_price_at_sale * (1 - oi.discount_pct / 100.0))::NUMERIC, 2) AS paid_revenue_usd
FROM software_products sp
JOIN order_items oi ON sp.product_id = oi.product_id
JOIN license_orders lo ON oi.order_id = lo.order_id
WHERE lo.payment_status = 'Paid'
GROUP BY sp.product_family
ORDER BY paid_revenue_usd DESC;
```

### Soal 27
Tampilkan 5 perusahaan pelanggan dengan total belanja bersih tertinggi sepanjang waktu (di luar transaksi `'Cancelled'`), beserta segmen dan jumlah order mereka.
```sql
SELECT c.customer_id, c.company_name, c.segment,
       COUNT(DISTINCT lo.order_id) AS order_count,
       ROUND(SUM(oi.quantity_seats * oi.unit_price_at_sale * (1 - oi.discount_pct / 100.0))::NUMERIC, 2) AS total_spend_usd
FROM customers c
JOIN license_orders lo ON c.customer_id = lo.customer_id
JOIN order_items oi ON lo.order_id = oi.order_id
WHERE lo.payment_status <> 'Cancelled'
GROUP BY c.customer_id, c.company_name, c.segment
ORDER BY total_spend_usd DESC
LIMIT 5;
```

### Soal 28
Tampilkan semua partner beserta total omzet bersih `'Paid'` pada tahun 2025 (partner tanpa penjualan di 2025 harus tetap tampil dengan nilai `0`).
```sql
SELECT p.partner_id, p.partner_name, p.partner_tier,
       ROUND(COALESCE(SUM(oi.quantity_seats * oi.unit_price_at_sale * (1 - oi.discount_pct / 100.0)), 0)::NUMERIC, 2) AS revenue_2025_usd
FROM partners p
LEFT JOIN license_orders lo
    ON p.partner_id = lo.partner_id
   AND lo.payment_status = 'Paid'
   AND EXTRACT(YEAR FROM lo.order_date) = 2025
LEFT JOIN order_items oi ON lo.order_id = oi.order_id
GROUP BY p.partner_id, p.partner_name, p.partner_tier
ORDER BY revenue_2025_usd DESC;
```

### Soal 29
Tampilkan semua perangkat (`client_endpoints`) milik pelanggan segmen `'Academic'` yang saat ini tidak memiliki aktivasi lisensi aktif.
```sql
SELECT ce.endpoint_id, c.company_name, ce.hostname, ce.hardware_type, ce.os_platform
FROM client_endpoints ce
JOIN customers c ON ce.customer_id = c.customer_id
LEFT JOIN license_activations la
    ON ce.endpoint_id = la.endpoint_id
   AND la.deactivated_at IS NULL
WHERE c.segment = 'Academic'
  AND la.activation_id IS NULL;
```

### Soal 30
Hitung rata-rata durasi pemakaian (dalam hari) lisensi yang sudah dideaktivasi (`deactivated_at IS NOT NULL`) untuk masing-masing produk.
```sql
SELECT sp.product_name,
       COUNT(la.activation_id) AS deactivated_count,
       ROUND(AVG(EXTRACT(EPOCH FROM (la.deactivated_at - la.activated_at)) / 86400.0)::NUMERIC, 1) AS avg_usage_days
FROM license_activations la
JOIN license_keys lk ON la.license_id = lk.license_id
JOIN order_items oi ON lk.order_item_id = oi.order_item_id
JOIN software_products sp ON oi.product_id = sp.product_id
WHERE la.deactivated_at IS NOT NULL
GROUP BY sp.product_id, sp.product_name
ORDER BY avg_usage_days DESC;
```

---

## Level 4: Subqueries, Set Operations & Views (`EXISTS`, Correlated Subquery, `UNION ALL`, `VIEW`)

### Soal 31
Tampilkan produk yang `list_price_usd`-nya lebih mahal dibanding rata-rata harga produk dengan `license_model` yang sama (Correlated Subquery).
```sql
SELECT sp1.product_id, sp1.product_name, sp1.license_model, sp1.list_price_usd
FROM software_products sp1
WHERE sp1.list_price_usd > (
    SELECT AVG(sp2.list_price_usd)
    FROM software_products sp2
    WHERE sp2.license_model = sp1.license_model
);
```

### Soal 32
Cari pelanggan yang pernah membeli produk keluarga `'AI & GPU Compute'` sekaligus juga pernah membeli produk keluarga `'Database & Data'`.
```sql
SELECT c.customer_id, c.company_name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM license_orders lo
    JOIN order_items oi ON lo.order_id = oi.order_id
    JOIN software_products sp ON oi.product_id = sp.product_id
    WHERE lo.customer_id = c.customer_id
      AND lo.payment_status <> 'Cancelled'
      AND sp.product_family = 'AI & GPU Compute'
)
AND EXISTS (
    SELECT 1
    FROM license_orders lo
    JOIN order_items oi ON lo.order_id = oi.order_id
    JOIN software_products sp ON oi.product_id = sp.product_id
    WHERE lo.customer_id = c.customer_id
      AND lo.payment_status <> 'Cancelled'
      AND sp.product_family = 'Database & Data'
);
```

### Soal 33
Cari pelanggan yang belum pernah membeli produk bertipe `'Perpetual'` menggunakan `NOT EXISTS`.
```sql
SELECT c.customer_id, c.company_name, c.segment
FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM license_orders lo
    JOIN order_items oi ON lo.order_id = oi.order_id
    JOIN software_products sp ON oi.product_id = sp.product_id
    WHERE lo.customer_id = c.customer_id
      AND lo.payment_status <> 'Cancelled'
      AND sp.license_model = 'Perpetual'
);
```

### Soal 34
Tampilkan semua order (non-cancelled) yang nilai total bersihnya melebihi rata-rata nilai total seluruh order.
```sql
SELECT lo.order_id, lo.order_number, lo.order_date,
       ROUND(SUM(oi.quantity_seats * oi.unit_price_at_sale * (1 - oi.discount_pct / 100.0))::NUMERIC, 2) AS order_total_usd
FROM license_orders lo
JOIN order_items oi ON lo.order_id = oi.order_id
WHERE lo.payment_status <> 'Cancelled'
GROUP BY lo.order_id, lo.order_number, lo.order_date
HAVING SUM(oi.quantity_seats * oi.unit_price_at_sale * (1 - oi.discount_pct / 100.0)) > (
    SELECT AVG(t.order_total)
    FROM (
        SELECT oi2.order_id,
               SUM(oi2.quantity_seats * oi2.unit_price_at_sale * (1 - oi2.discount_pct / 100.0)) AS order_total
        FROM order_items oi2
        JOIN license_orders lo2 ON oi2.order_id = lo2.order_id
        WHERE lo2.payment_status <> 'Cancelled'
        GROUP BY oi2.order_id
    ) t
)
ORDER BY order_total_usd DESC;
```

### Soal 35
Gabungkan dalam satu laporan (`UNION ALL`): daftar kunci lisensi aktif yang akan kedaluwarsa $\le 30$ hari ke depan (`'Expiring Soon'`) dan daftar order berstatus `'Overdue'` (`'Payment Overdue'`).
```sql
SELECT 'Expiring Soon' AS alert_type,
       license_key_code AS reference_code,
       expiry_date AS target_date
FROM license_keys
WHERE status = 'Active'
  AND expiry_date BETWEEN CURRENT_DATE AND (CURRENT_DATE + INTERVAL '30 days')::DATE

UNION ALL

SELECT 'Payment Overdue' AS alert_type,
       order_number AS reference_code,
       payment_due_date AS target_date
FROM license_orders
WHERE payment_status = 'Overdue'
ORDER BY target_date ASC;
```

### Soal 36
Tampilkan nama sales rep yang total omzet `'Paid'`-nya lebih tinggi daripada rata-rata omzet `'Paid'` seluruh sales rep di region yang sama.
```sql
SELECT sr.rep_id, sr.full_name, sr.region,
       ROUND(SUM(oi.quantity_seats * oi.unit_price_at_sale * (1 - oi.discount_pct / 100.0))::NUMERIC, 2) AS total_sales_usd
FROM sales_reps sr
JOIN license_orders lo ON sr.rep_id = lo.rep_id
JOIN order_items oi ON lo.order_id = oi.order_id
WHERE lo.payment_status = 'Paid'
GROUP BY sr.rep_id, sr.full_name, sr.region
HAVING SUM(oi.quantity_seats * oi.unit_price_at_sale * (1 - oi.discount_pct / 100.0)) > (
    SELECT COALESCE(SUM(oi2.quantity_seats * oi2.unit_price_at_sale * (1 - oi2.discount_pct / 100.0)), 0)
           / COUNT(DISTINCT sr2.rep_id)
    FROM sales_reps sr2
    LEFT JOIN license_orders lo2 ON sr2.rep_id = lo2.rep_id AND lo2.payment_status = 'Paid'
    LEFT JOIN order_items oi2 ON lo2.order_id = oi2.order_id
    WHERE sr2.region = sr.region
);
```

### Soal 37
Cari perangkat (`client_endpoints`) yang total `seats_consumed` aktifnya melebihi kapasitas `compute_units` fisik perangkat tersebut.
```sql
SELECT ce.endpoint_id, ce.hostname, ce.hardware_type, ce.compute_units,
       (
           SELECT SUM(la.seats_consumed)
           FROM license_activations la
           WHERE la.endpoint_id = ce.endpoint_id
             AND la.deactivated_at IS NULL
       ) AS active_seats_on_host
FROM client_endpoints ce
WHERE (
    SELECT COALESCE(SUM(la.seats_consumed), 0)
    FROM license_activations la
    WHERE la.endpoint_id = ce.endpoint_id
      AND la.deactivated_at IS NULL
) > ce.compute_units;
```

### Soal 38
Tampilkan produk terlaris (berdasarkan total `quantity_seats` terjual pada order non-cancelled) di tiap `licensing_metric` menggunakan subquery berkorelasi (`>= ALL`).
```sql
SELECT sp.licensing_metric, sp.product_id, sp.product_name,
       SUM(oi.quantity_seats) AS total_seats_sold
FROM software_products sp
JOIN order_items oi ON sp.product_id = oi.product_id
JOIN license_orders lo ON oi.order_id = lo.order_id
WHERE lo.payment_status <> 'Cancelled'
GROUP BY sp.licensing_metric, sp.product_id, sp.product_name
HAVING SUM(oi.quantity_seats) >= ALL (
    SELECT SUM(oi2.quantity_seats)
    FROM software_products sp2
    JOIN order_items oi2 ON sp2.product_id = oi2.product_id
    JOIN license_orders lo2 ON oi2.order_id = lo2.order_id
    WHERE lo2.payment_status <> 'Cancelled'
      AND sp2.licensing_metric = sp.licensing_metric
    GROUP BY sp2.product_id
);
```

### Soal 39
Buat sebuah `VIEW` bernama `v_customer_license_summary` yang menampilkan ringkasan per pelanggan: jumlah order `'Paid'`, total belanja `'Paid'`, dan jumlah `license_key` berstatus `'Active'`.
```sql
CREATE OR REPLACE VIEW v_customer_license_summary AS
SELECT c.customer_id, c.company_name, c.segment,
       COUNT(DISTINCT CASE WHEN lo.payment_status = 'Paid' THEN lo.order_id END) AS paid_orders_count,
       ROUND(COALESCE(SUM(CASE WHEN lo.payment_status = 'Paid'
                               THEN oi.quantity_seats * oi.unit_price_at_sale * (1 - oi.discount_pct / 100.0)
                               ELSE 0 END), 0)::NUMERIC, 2) AS paid_revenue_usd,
       COUNT(DISTINCT CASE WHEN lk.status = 'Active' THEN lk.license_id END) AS active_keys_count
FROM customers c
LEFT JOIN license_orders lo ON c.customer_id = lo.customer_id
LEFT JOIN order_items oi ON lo.order_id = oi.order_id
LEFT JOIN license_keys lk ON oi.order_item_id = lk.order_item_id
GROUP BY c.customer_id, c.company_name, c.segment;
```

### Soal 40
Cari order yang sama sekali belum memiliki `license_key` yang diterbitkan (misal karena dibatalkan atau belum diproses).
```sql
SELECT lo.order_id, lo.order_number, lo.order_date, lo.payment_status
FROM license_orders lo
WHERE NOT EXISTS (
    SELECT 1
    FROM order_items oi
    JOIN license_keys lk ON oi.order_item_id = lk.order_item_id
    WHERE oi.order_id = lo.order_id
);
```

---

## Level 5: Complex & Analytical Queries (`CTE`, `WITH RECURSIVE`, Window Functions, Pareto, Cohort)

### Soal 41
Gunakan CTE dan `DENSE_RANK()` untuk menampilkan Top 3 produk dengan pendapatan `'Paid'` tertinggi di setiap `product_family`.
```sql
WITH product_revenue AS (
    SELECT sp.product_family, sp.product_id, sp.product_name,
           SUM(oi.quantity_seats * oi.unit_price_at_sale * (1 - oi.discount_pct / 100.0)) AS net_revenue
    FROM software_products sp
    JOIN order_items oi ON sp.product_id = oi.product_id
    JOIN license_orders lo ON oi.order_id = lo.order_id
    WHERE lo.payment_status = 'Paid'
    GROUP BY sp.product_family, sp.product_id, sp.product_name
),
ranked_products AS (
    SELECT *,
           DENSE_RANK() OVER (PARTITION BY product_family ORDER BY net_revenue DESC) AS family_rank
    FROM product_revenue
)
SELECT product_family, family_rank, product_name, ROUND(net_revenue::NUMERIC, 2) AS net_revenue_usd
FROM ranked_products
WHERE family_rank <= 3
ORDER BY product_family, family_rank;
```

### Soal 42
Hitung pendapatan kumulatif (*running total*) bulanan sepanjang tahun 2025 beserta persentase pertumbuhan bulan ke bulan (*MoM Growth %*) menggunakan `LAG()`.
```sql
WITH monthly_rev AS (
    SELECT TO_CHAR(lo.order_date, 'YYYY-MM') AS ym,
           SUM(oi.quantity_seats * oi.unit_price_at_sale * (1 - oi.discount_pct / 100.0)) AS rev_usd
    FROM license_orders lo
    JOIN order_items oi ON lo.order_id = oi.order_id
    WHERE lo.payment_status = 'Paid'
      AND EXTRACT(YEAR FROM lo.order_date) = 2025
    GROUP BY TO_CHAR(lo.order_date, 'YYYY-MM')
)
SELECT ym,
       ROUND(rev_usd::NUMERIC, 2) AS monthly_revenue_usd,
       ROUND(SUM(rev_usd) OVER (ORDER BY ym)::NUMERIC, 2) AS cumulative_revenue_usd,
       ROUND((
           (rev_usd - LAG(rev_usd) OVER (ORDER BY ym)) * 100.0
           / NULLIF(LAG(rev_usd) OVER (ORDER BY ym), 0)
       )::NUMERIC, 2) AS mom_growth_pct
FROM monthly_rev
ORDER BY ym;
```

### Soal 43
Gunakan Window Function untuk membandingkan nilai tiap order (non-cancelled) terhadap rata-rata nilai order pelanggan yang sama.
```sql
WITH order_totals AS (
    SELECT lo.order_id, lo.order_number, lo.customer_id,
           SUM(oi.quantity_seats * oi.unit_price_at_sale * (1 - oi.discount_pct / 100.0)) AS order_total
    FROM license_orders lo
    JOIN order_items oi ON lo.order_id = oi.order_id
    WHERE lo.payment_status <> 'Cancelled'
    GROUP BY lo.order_id, lo.order_number, lo.customer_id
)
SELECT ot.order_number,
       c.company_name,
       ROUND(ot.order_total::NUMERIC, 2) AS order_total_usd,
       ROUND(AVG(ot.order_total) OVER (PARTITION BY ot.customer_id)::NUMERIC, 2) AS customer_avg_order_usd,
       CASE
           WHEN ot.order_total > AVG(ot.order_total) OVER (PARTITION BY ot.customer_id)
               THEN 'Above Customer Avg'
           ELSE 'Below/Equal Avg'
       END AS comparison_status
FROM order_totals ot
JOIN customers c ON ot.customer_id = c.customer_id;
```

### Soal 44
Buat hierarki organisasi sales rep lengkap (level kedalaman dan jalur manajer) menggunakan `WITH RECURSIVE`.
```sql
WITH RECURSIVE sales_hierarchy AS (
    SELECT rep_id, full_name, manager_id, region,
           1 AS org_level,
           full_name::TEXT AS hierarchy_path
    FROM sales_reps
    WHERE manager_id IS NULL

    UNION ALL

    SELECT sr.rep_id, sr.full_name, sr.manager_id, sr.region,
           sh.org_level + 1,
           sh.hierarchy_path || ' -> ' || sr.full_name
    FROM sales_reps sr
    JOIN sales_hierarchy sh ON sr.manager_id = sh.rep_id
)
SELECT rep_id, full_name, region, org_level, hierarchy_path
FROM sales_hierarchy
ORDER BY hierarchy_path;
```

### Soal 45
Hitung rasio utilisasi kursi per `license_key` aktif lalu bagi semua kunci ke dalam 4 kuartil (`NTILE(4)`) dari utilisasi terendah ke tertinggi.
```sql
WITH act_summary AS (
    SELECT license_id, SUM(seats_consumed) AS used_seats
    FROM license_activations
    WHERE deactivated_at IS NULL
    GROUP BY license_id
),
key_util AS (
    SELECT lk.license_id, lk.license_key_code, lk.allocated_seats,
           COALESCE(a.used_seats, 0) AS used_seats,
           ROUND((COALESCE(a.used_seats, 0) * 100.0 / NULLIF(lk.allocated_seats, 0))::NUMERIC, 2) AS utilization_pct
    FROM license_keys lk
    LEFT JOIN act_summary a ON lk.license_id = a.license_id
    WHERE lk.status = 'Active'
)
SELECT license_key_code, allocated_seats, used_seats, utilization_pct,
       NTILE(4) OVER (ORDER BY utilization_pct ASC, license_id ASC) AS utilization_quartile
FROM key_util;
```

### Soal 46
Lakukan analisis Pareto (80/20): urutkan pelanggan dari belanja `'Paid'` tertinggi ke terendah dan tampilkan pelanggan yang menyumbang 80% pertama total omzet perusahaan.
```sql
WITH cust_rev AS (
    SELECT c.customer_id, c.company_name,
           SUM(oi.quantity_seats * oi.unit_price_at_sale * (1 - oi.discount_pct / 100.0)) AS net_revenue
    FROM customers c
    JOIN license_orders lo ON c.customer_id = lo.customer_id
    JOIN order_items oi ON lo.order_id = oi.order_id
    WHERE lo.payment_status = 'Paid'
    GROUP BY c.customer_id, c.company_name
),
pareto AS (
    SELECT customer_id, company_name, net_revenue,
           SUM(net_revenue) OVER (ORDER BY net_revenue DESC, customer_id ASC) AS cumulative_rev,
           SUM(net_revenue) OVER () AS grand_total
    FROM cust_rev
)
SELECT customer_id, company_name,
       ROUND(net_revenue::NUMERIC, 2) AS net_revenue_usd,
       ROUND((cumulative_rev * 100.0 / grand_total)::NUMERIC, 2) AS cumulative_pct
FROM pareto
WHERE (cumulative_rev - net_revenue) * 100.0 / grand_total < 80.0
ORDER BY net_revenue DESC;
```

### Soal 47
Deteksi anomali diskon: tampilkan item order di mana `discount_pct` melebihi rata-rata diskon yang diberikan oleh sales rep yang sama pada 3 item transaksi sebelumnya.
```sql
WITH rolling_discounts AS (
    SELECT sr.full_name AS sales_name,
           lo.order_number,
           lo.order_date,
           oi.product_id,
           oi.discount_pct,
           AVG(oi.discount_pct) OVER (
               PARTITION BY lo.rep_id
               ORDER BY lo.order_date ASC, oi.order_item_id ASC
               ROWS BETWEEN 3 PRECEDING AND 1 PRECEDING
           ) AS prev_3_avg_discount
    FROM order_items oi
    JOIN license_orders lo ON oi.order_id = lo.order_id
    JOIN sales_reps sr ON lo.rep_id = sr.rep_id
    WHERE lo.payment_status <> 'Cancelled'
)
SELECT sales_name, order_number, order_date, product_id,
       discount_pct,
       ROUND(prev_3_avg_discount::NUMERIC, 2) AS prev_3_avg_discount
FROM rolling_discounts
WHERE prev_3_avg_discount IS NOT NULL
  AND discount_pct > prev_3_avg_discount
ORDER BY (discount_pct - prev_3_avg_discount) DESC;
```

### Soal 48
Hitung rata-rata selisih hari antar order berurutan (*Repeat Purchase Gap*) untuk setiap pelanggan yang pernah order minimal 2 kali (non-cancelled).
```sql
WITH ordered_dates AS (
    SELECT lo.customer_id,
           lo.order_date,
           LAG(lo.order_date) OVER (
               PARTITION BY lo.customer_id
               ORDER BY lo.order_date ASC, lo.order_id ASC
           ) AS prev_order_date
    FROM license_orders lo
    WHERE lo.payment_status <> 'Cancelled'
)
SELECT c.customer_id, c.company_name,
       COUNT(od.prev_order_date) + 1 AS total_orders,
       ROUND(AVG(od.order_date - od.prev_order_date)::NUMERIC, 1) AS avg_days_between_orders
FROM ordered_dates od
JOIN customers c ON od.customer_id = c.customer_id
WHERE od.prev_order_date IS NOT NULL
GROUP BY c.customer_id, c.company_name
ORDER BY avg_days_between_orders ASC;
```

### Soal 49
Identifikasi *Cross-Sell Opportunity Matrix*: tampilkan Top 5 pasangan produk berbeda yang paling sering dibeli bersama dalam satu `license_orders` yang sama.
```sql
SELECT sp1.product_name AS product_a,
       sp2.product_name AS product_b,
       COUNT(DISTINCT oi1.order_id) AS bundled_order_count
FROM order_items oi1
JOIN order_items oi2
    ON oi1.order_id = oi2.order_id
   AND oi1.product_id < oi2.product_id
JOIN license_orders lo ON oi1.order_id = lo.order_id
JOIN software_products sp1 ON oi1.product_id = sp1.product_id
JOIN software_products sp2 ON oi2.product_id = sp2.product_id
WHERE lo.payment_status <> 'Cancelled'
GROUP BY sp1.product_id, sp1.product_name, sp2.product_id, sp2.product_name
ORDER BY bundled_order_count DESC
LIMIT 5;
```

### Soal 50
Buat *Executive Risk & Health Dashboard* menggunakan minimal 3 CTE per pelanggan: nilai kontrak bersih, persentase utilisasi kursi, jumlah kunci over-allocated, jumlah endpoint zombie (> 90 hari tanpa heartbeat), jumlah tagihan overdue, serta `composite_risk_score` (`+2` jika ada overdue, `+2` jika ada over-allocated key, `+1` jika ada zombie endpoint).
```sql
WITH cust_financials AS (
    SELECT lo.customer_id,
           SUM(CASE WHEN lo.payment_status IN ('Paid', 'Pending')
                    THEN oi.quantity_seats * oi.unit_price_at_sale * (1 - oi.discount_pct / 100.0)
                    ELSE 0 END) AS net_contract_value,
           COUNT(DISTINCT CASE WHEN lo.payment_status = 'Overdue' THEN lo.order_id END) AS overdue_orders
    FROM license_orders lo
    JOIN order_items oi ON lo.order_id = oi.order_id
    GROUP BY lo.customer_id
),
key_act AS (
    SELECT license_id, SUM(seats_consumed) AS used_seats
    FROM license_activations
    WHERE deactivated_at IS NULL
    GROUP BY license_id
),
cust_license_health AS (
    SELECT lo.customer_id,
           SUM(lk.allocated_seats) AS total_allocated,
           SUM(COALESCE(ka.used_seats, 0)) AS total_used,
           COUNT(CASE WHEN COALESCE(ka.used_seats, 0) > lk.allocated_seats THEN 1 END) AS over_allocated_keys
    FROM license_keys lk
    JOIN order_items oi ON lk.order_item_id = oi.order_item_id
    JOIN license_orders lo ON oi.order_id = lo.order_id
    LEFT JOIN key_act ka ON lk.license_id = ka.license_id
    WHERE lk.status = 'Active'
    GROUP BY lo.customer_id
),
cust_zombies AS (
    SELECT ce.customer_id,
           COUNT(DISTINCT ce.endpoint_id) AS zombie_endpoints
    FROM client_endpoints ce
    JOIN license_activations la ON ce.endpoint_id = la.endpoint_id
    WHERE la.deactivated_at IS NULL
      AND la.last_heartbeat_at < NOW() - INTERVAL '90 days'
    GROUP BY ce.customer_id
)
SELECT c.customer_id,
       c.company_name,
       c.segment,
       ROUND(COALESCE(cf.net_contract_value, 0)::NUMERIC, 2) AS net_contract_value_usd,
       COALESCE(clh.total_allocated, 0) AS total_allocated_seats,
       COALESCE(clh.total_used, 0) AS total_active_seats,
       ROUND((COALESCE(clh.total_used, 0) * 100.0 / NULLIF(clh.total_allocated, 0))::NUMERIC, 2) AS utilization_pct,
       COALESCE(clh.over_allocated_keys, 0) AS over_allocated_keys,
       COALESCE(cz.zombie_endpoints, 0) AS zombie_endpoints,
       COALESCE(cf.overdue_orders, 0) AS overdue_orders,
       (
           CASE WHEN COALESCE(cf.overdue_orders, 0) > 0 THEN 2 ELSE 0 END +
           CASE WHEN COALESCE(clh.over_allocated_keys, 0) > 0 THEN 2 ELSE 0 END +
           CASE WHEN COALESCE(cz.zombie_endpoints, 0) > 0 THEN 1 ELSE 0 END
       ) AS composite_risk_score
FROM customers c
LEFT JOIN cust_financials cf ON c.customer_id = cf.customer_id
LEFT JOIN cust_license_health clh ON c.customer_id = clh.customer_id
LEFT JOIN cust_zombies cz ON c.customer_id = cz.customer_id
ORDER BY composite_risk_score DESC, net_contract_value_usd DESC;
```
