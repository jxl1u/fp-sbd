# Ide 3: UMKM Studio Animasi, Arsitektur & Game Dev — Manajemen Lisensi Kreatif (`creative_studio_licensing_db`)

> **Kategori Ketentuan 1:** **UMKM** (Studio Animasi 3D, Visualisasi Arsitektur, Production House VFX, atau Studio Game Indie).
> **Dialek SQL:** **PostgreSQL 14+ / 16+**

---

## 1. Latar Belakang & Kesesuaian Ketentuan 1

UMKM kreatif digital di Indonesia menghadapi tantangan unik terkait **lisensi komersial perangkat lunak dan aset digital**:
- Biaya langganan bulanan/tahunan tool produksi (Autodesk Maya, Chaos V-Ray, NVIDIA Omniverse, Unreal Engine Enterprise, Cinema 4D, Houdini, Substance 3D, Nuke) sangat mahal bagi UMKM.
- Selain software utama, setiap proyek klien sering membutuhkan pembelian paket aset digital/font/plugin komersial (`digital_asset_packs`) yang lisensinya berbeda-beda (`Single_Project`, `Multi_Project`, `Royalty_Free_Org`).
- **Cara memperoleh data riil:** Wawancara studio animasi/desain 3D/game indie lokal (banyak dirintis oleh alumni/mahasiswa DKV & Informatika) untuk mencatat daftar software, spesifikasi PC/render farm, tipe proyek, serta aturan peminjaman *floating seat* saat rendering.

---

## 2. Aturan Bisnis (*Business Rules*)

1. **Tim Kreatif & Hierarki:** `studio_artists` mencatat spesialisasi (`3D_Modeling`, `Animation`, `VFX_Lighting`, `ArchViz`, `Game_Engine`, `Pipeline_TD`) serta atasan langsung (`supervisor_id`).
2. **Workstation & Render Farm:** `workstations_nodes` membedakan PC pribadi artis (`assigned_artist_id` terisi) dan mesin *Render Farm* bersama (`assigned_artist_id IS NULL`).
3. **Langganan Pool Lisensi:** Studio menyewa/membeli `license_subscriptions` untuk setiap `commercial_tools`. Lisensi tipe `Perpetual` memiliki `renewal_date = NULL`.
4. **Lisensi Aset Per Proyek (M:N #1):** Satu proyek klien (`client_projects`) dapat memakai banyak paket aset/plugin (`digital_asset_packs`), dan satu paket aset (terutama tipe `Multi_Project` / `Royalty_Free_Org`) dapat dipakai pada banyak proyek $\rightarrow$ dicatat di **`project_asset_licenses`** beserta status kejelasan hak cipta (`clearance_status`).
5. **Sesi Check-Out Render & Tool (M:N #2):** Artis menjalankan sesi software (`render_tool_sessions`) pada node tertentu untuk proyek tertentu. Jika sesi *crash/hang* tanpa *check-in*, kursi lisensi tetap terkunci (`checkin_at IS NULL`) sehingga menghambat artis lain.

---

## 3. Desain CDM, Normalisasi 3NF, dan PDM

### A. Conceptual Data Model (CDM)
Terdiri dari **7 Entitas**, **1 Relasi Rekursif** (`studio_artists`), dan **2 Relasi Many-to-Many**:

```mermaid
erDiagram
    CLIENT ||--o{ CLIENT_PROJECT : "memesan (1:N)"
    STUDIO_ARTIST ||--o{ STUDIO_ARTIST : "membimbing (rekursif)"
    STUDIO_ARTIST ||--o{ CLIENT_PROJECT : "memimpin (1:N)"
    STUDIO_ARTIST ||--o{ WORKSTATION_NODE : "menggunakan PC (1:N)"
    COMMERCIAL_TOOL ||--o{ LICENSE_SUBSCRIPTION : "dilanggan via (1:N)"
    CLIENT_PROJECT }o--o{ DIGITAL_ASSET_PACK : "memakai aset (M:N)"
    LICENSE_SUBSCRIPTION }o--o{ WORKSTATION_NODE : "dijalankan di sesi (M:N)"
    CLIENT_PROJECT ||--o{ RENDER_TOOL_SESSION : "menyerap jam render (1:N)"
```

### B. Normalisasi 3NF
- **1NF:** Spesifikasi GPU dan VRAM node dipisah kolomnya; daftar aset dan sesi render tiap proyek dicatat sebagai baris terpisah di tabel relasi.
- **2NF:** Tabel M:N `project_asset_licenses` dan `render_tool_sessions` hanya menyimpan atribut yang bergantung penuh pada kombinasi transaksi/proyek terkait.
- **3NF:** Biaya lisensi aset total proyek tidak disimpan di `client_projects`, melainkan dihitung dinamis dari `project_asset_licenses`. Harga standar katalog `commercial_tools.standard_seat_idr` dipisah dari biaya langganan aktual `license_subscriptions.actual_cost_idr` (mengakomodasi diskon *bundle* / kurs berbeda saat kontrak dibuat).

### C. Physical Data Model (PDM) & Klasifikasi Jumlah Baris (Ketentuan 3)

| Klasifikasi | Nama Tabel | Minimal Baris | Target di `seed.sql` | Keterangan |
| :--- | :--- | :---: | :---: | :--- |
| **Master** | `clients` | $\ge 20$ | **20 baris** | Agency, Corporate, Property Developer, Publisher |
| **Master** | `studio_artists` | $\ge 20$ | **22 baris** | 3 Lead + 19 Senior/Mid/Junior artist |
| **Master** | `commercial_tools` | $\ge 20$ | **24 baris** | DCC 3D, GPU Renderer, Game Engine, CAD/BIM |
| **Master** | `workstations_nodes` | $\ge 20$ | **25 baris** | Workstation artist + GPU Render Farm nodes |
| **Master** | `digital_asset_packs` | $\ge 20$ | **20 baris** | Paket model 3D, shader, font komersial, mocap, plugin |
| **Transaksi** | `client_projects` | $\ge 80$ | **80 baris** | Proyek komersial 2024–2026 |
| **Transaksi** | `license_subscriptions` | $\ge 80$ | **85 baris** | Pool langganan/kontrak lisensi software studio |
| **Hasil M:N #1** | `project_asset_licenses` | $\ge 80$ | **105 baris** | Resolusi M:N proyek klien dan paket aset digital |
| **Hasil M:N #2** | `render_tool_sessions` | $\ge 80$ | **140 baris** | Resolusi M:N langganan tool dan node/proyek |

---

## 4. Delapan Kueri Vital Penetapan Kebijakan UMKM Studio (Ketentuan 4 — PostgreSQL)

### Anggota 1 — Kueri 1: Audit Pembengkakan Biaya Lisensi Aset terhadap Anggaran Proyek
- **Kebijakan yang Didukung:** Penetapan margin aman penawaran harga (*project quoting SOP*) bagi proyek yang proporsi biaya lisensi aset digitalnya melebihi rata-rata rasio biaya aset seluruh proyek.
```sql
WITH proj_asset_ratio AS (
    SELECT cp.project_id,
           cp.project_code,
           cp.project_name,
           cp.project_type,
           cp.budget_idr,
           ROUND(SUM(pal.charged_to_client_idr)::NUMERIC, 2) AS total_asset_cost_idr,
           ROUND((SUM(pal.charged_to_client_idr) * 100.0 / cp.budget_idr)::NUMERIC, 2) AS asset_to_budget_pct
    FROM client_projects cp
    JOIN project_asset_licenses pal ON cp.project_id = pal.project_id
    GROUP BY cp.project_id, cp.project_code, cp.project_name, cp.project_type, cp.budget_idr
)
SELECT *
FROM proj_asset_ratio
WHERE asset_to_budget_pct > (
    SELECT AVG(sub.ratio_pct)
    FROM (
        SELECT cp2.project_id,
               SUM(pal2.charged_to_client_idr) * 100.0 / cp2.budget_idr AS ratio_pct
        FROM client_projects cp2
        JOIN project_asset_licenses pal2 ON cp2.project_id = pal2.project_id
        GROUP BY cp2.project_id, cp2.budget_idr
    ) sub
)
ORDER BY asset_to_budget_pct DESC;
```

### Anggota 1 — Kueri 2: Deteksi Pemborosan Kursi Langganan Menganggur (*Idle Subscription Waste*)
- **Kebijakan yang Didukung:** Pengurangan kuota kursi (*seat downsizing*) atau penghentian sementara (*pause*) langganan aktif yang tingkat pemanfaatan jam/kursinya 60 hari terakhir di bawah rata-rata studio.
```sql
WITH sub_usage AS (
    SELECT ls.sub_id,
           ls.pool_code,
           ct.tool_name,
           ls.purchased_seats,
           ROUND(ls.actual_cost_idr::NUMERIC, 2) AS actual_cost_idr,
           ROUND(COALESCE(SUM(rts.render_hours), 0)::NUMERIC, 2) AS recent_render_hours,
           COUNT(rts.session_id) AS recent_sessions
    FROM license_subscriptions ls
    JOIN commercial_tools ct ON ls.tool_id = ct.tool_id
    LEFT JOIN render_tool_sessions rts
        ON ls.sub_id = rts.sub_id
       AND rts.checkout_at >= NOW() - INTERVAL '60 days'
    WHERE ls.sub_status = 'Active'
      AND ct.billing_cycle IN ('Monthly', 'Annual')
    GROUP BY ls.sub_id, ls.pool_code, ct.tool_name, ls.purchased_seats, ls.actual_cost_idr
)
SELECT *
FROM sub_usage
WHERE recent_render_hours < (
    SELECT AVG(sub_hours)
    FROM (
        SELECT ls2.sub_id, COALESCE(SUM(rts2.render_hours), 0) AS sub_hours
        FROM license_subscriptions ls2
        LEFT JOIN render_tool_sessions rts2
            ON ls2.sub_id = rts2.sub_id
           AND rts2.checkout_at >= NOW() - INTERVAL '60 days'
        WHERE ls2.sub_status = 'Active'
        GROUP BY ls2.sub_id
    ) avg_tbl
)
ORDER BY actual_cost_idr DESC;
```

### Anggota 2 — Kueri 3: Reklamasi Sesi *Crashed/Hung* yang Mengunci Lisensi Render Farm
- **Kebijakan yang Didukung:** Implementasi skrip *watchdog auto-kill* untuk melepaskan kursi lisensi yang tertahan akibat sesi `Crashed_Hung` atau menggantung > 48 jam di node.
```sql
SELECT wn.node_role,
       ct.tool_name,
       COUNT(rts.session_id) AS stuck_sessions,
       SUM(rts.seats_used) AS locked_seats,
       MIN(rts.checkout_at) AS oldest_stuck_checkout
FROM render_tool_sessions rts
JOIN workstations_nodes wn ON rts.node_id = wn.node_id
JOIN license_subscriptions ls ON rts.sub_id = ls.sub_id
JOIN commercial_tools ct ON ls.tool_id = ct.tool_id
WHERE rts.checkin_at IS NULL
  AND (rts.session_status = 'Crashed_Hung' OR rts.checkout_at < NOW() - INTERVAL '48 hours')
GROUP BY wn.node_role, ct.tool_name
HAVING SUM(rts.seats_used) >= (
    SELECT AVG(seats_used) FROM render_tool_sessions WHERE checkin_at IS NULL
)
ORDER BY locked_seats DESC;
```

### Anggota 2 — Kueri 4: Audit Kepatuhan Hak Cipta Proyek Selesai (*Copyright Clearance Gate*)
- **Kebijakan yang Didukung:** Pelarangan serah terima file final kepada klien (*delivery freeze*) bagi proyek berstatus `'Completed'` yang masih memiliki aset komersial berstatus `'Pending_Payment'` atau `'Expired_Rights'`.
```sql
SELECT cp.project_code,
       cp.project_name,
       c.client_name,
       sa.full_name AS lead_artist,
       COUNT(pal.proj_asset_id) AS uncleared_assets,
       ROUND(SUM(pal.charged_to_client_idr)::NUMERIC, 2) AS outstanding_license_cost_idr
FROM client_projects cp
JOIN clients c ON cp.client_id = c.client_id
JOIN studio_artists sa ON cp.lead_artist_id = sa.artist_id
JOIN project_asset_licenses pal ON cp.project_id = pal.project_id
WHERE cp.project_status = 'Completed'
  AND pal.clearance_status IN ('Pending_Payment', 'Expired_Rights')
GROUP BY cp.project_id, cp.project_code, cp.project_name, c.client_name, sa.full_name
HAVING COUNT(pal.proj_asset_id) >= (
    SELECT MIN(1) FROM project_asset_licenses
)
ORDER BY outstanding_license_cost_idr DESC;
```

### Anggota 3 — Kueri 5: Evaluasi Keandalan Hardware & Kebutuhan Upgrade GPU VRAM
- **Kebijakan yang Didukung:** Penentuan prioritas anggaran upgrade GPU dengan mendeteksi perangkat keras (`gpu_spec`) yang rasio kegagalan render (`Crashed_Hung`/`Overtime_Alert`) di atas rata-rata studio.
```sql
WITH gpu_trouble AS (
    SELECT wn.gpu_spec,
           wn.vram_gb,
           COUNT(rts.session_id) AS total_sessions,
           COUNT(CASE WHEN rts.session_status IN ('Crashed_Hung', 'Overtime_Alert') THEN 1 END) AS troubled_sessions,
           ROUND((
               COUNT(CASE WHEN rts.session_status IN ('Crashed_Hung', 'Overtime_Alert') THEN 1 END) * 100.0
               / COUNT(rts.session_id)
           )::NUMERIC, 2) AS trouble_rate_pct
    FROM workstations_nodes wn
    JOIN render_tool_sessions rts ON wn.node_id = rts.node_id
    GROUP BY wn.gpu_spec, wn.vram_gb
)
SELECT *
FROM gpu_trouble
WHERE trouble_rate_pct > (
    SELECT COUNT(CASE WHEN session_status IN ('Crashed_Hung', 'Overtime_Alert') THEN 1 END) * 100.0
           / COUNT(*)
    FROM render_tool_sessions
)
ORDER BY trouble_rate_pct DESC;
```

### Anggota 3 — Kueri 6: Konversi Lisensi Aset *Single-Project* ke Lisensi Korporat Permanen
- **Kebijakan yang Didukung:** Efisiensi biaya dengan mendeteksi paket aset bertipe `'Single_Project'` yang dibeli berulang kali sehingga akumulasi biayanya melampaui rata-rata harga beli paket `'Royalty_Free_Org'`.
```sql
SELECT dap.pack_id,
       dap.pack_name,
       dap.asset_type,
       COUNT(pal.proj_asset_id) AS times_purchased,
       ROUND(SUM(pal.charged_to_client_idr)::NUMERIC, 2) AS cumulative_spend_idr
FROM digital_asset_packs dap
JOIN project_asset_licenses pal ON dap.pack_id = pal.pack_id
WHERE dap.license_scope = 'Single_Project'
GROUP BY dap.pack_id, dap.pack_name, dap.asset_type
HAVING COUNT(pal.proj_asset_id) >= 3
   AND SUM(pal.charged_to_client_idr) > (
       SELECT COALESCE(AVG(pack_price_idr), 0)
       FROM digital_asset_packs
       WHERE license_scope = 'Royalty_Free_Org'
   )
ORDER BY cumulative_spend_idr DESC;
```

### Anggota 4 — Kueri 7: Evaluasi Beban Jam Render & Konsumsi Kursi per Spesialisasi Artis
- **Kebijakan yang Didukung:** Penyeimbangan beban kerja dan pembatasan alokasi kursi per artis bagi divisi spesialisasi yang total jam rendernya melampaui rata-rata seluruh spesialisasi.
```sql
WITH spec_load AS (
    SELECT sa.specialty,
           COUNT(DISTINCT sa.artist_id) AS active_artists,
           COUNT(rts.session_id) AS total_sessions,
           ROUND(SUM(rts.render_hours)::NUMERIC, 2) AS total_render_hours,
           ROUND((SUM(rts.render_hours) / COUNT(DISTINCT sa.artist_id))::NUMERIC, 2) AS avg_hours_per_artist
    FROM studio_artists sa
    JOIN render_tool_sessions rts ON sa.artist_id = rts.artist_id
    GROUP BY sa.specialty
)
SELECT *
FROM spec_load
WHERE avg_hours_per_artist > (
    SELECT SUM(rts2.render_hours) / COUNT(DISTINCT rts2.artist_id)
    FROM render_tool_sessions rts2
)
ORDER BY avg_hours_per_artist DESC;
```

### Anggota 4 — Kueri 8: Pencegahan *Auto-Renewal* Langganan untuk Proyek yang Sudah Selesai
- **Kebijakan yang Didukung:** Penghematan kas UMKM dengan menandai langganan aktif yang `renewal_date`-nya jatuh dalam 30 hari ke depan namun sudah tidak memiliki proyek `'In_Progress'` yang menggunakannya.
```sql
SELECT ls.sub_id,
       ls.pool_code,
       ct.tool_name,
       ls.renewal_date,
       ROUND(ls.actual_cost_idr::NUMERIC, 2) AS upcoming_charge_idr,
       COUNT(rts.session_id) AS historical_sessions
FROM license_subscriptions ls
JOIN commercial_tools ct ON ls.tool_id = ct.tool_id
LEFT JOIN render_tool_sessions rts ON ls.sub_id = rts.sub_id
WHERE ls.sub_status = 'Active'
  AND ls.renewal_date BETWEEN CURRENT_DATE AND (CURRENT_DATE + INTERVAL '30 days')::DATE
  AND NOT EXISTS (
      SELECT 1
      FROM render_tool_sessions rts2
      JOIN client_projects cp2 ON rts2.project_id = cp2.project_id
      WHERE rts2.sub_id = ls.sub_id
        AND cp2.project_status = 'In_Progress'
  )
GROUP BY ls.sub_id, ls.pool_code, ct.tool_name, ls.renewal_date, ls.actual_cost_idr
ORDER BY ls.renewal_date ASC;
```
