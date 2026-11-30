# Untitled Diagram documentation
## Summary

- [Introduction](#introduction)
- [Database Type](#database-type)
- [Table Structure](#table-structure)
	- [clients](#clients)
	- [studio_artists](#studio_artists)
	- [commercial_tools](#commercial_tools)
	- [workstations_nodes](#workstations_nodes)
	- [digital_asset_packs](#digital_asset_packs)
	- [client_projects](#client_projects)
	- [license_subscriptions](#license_subscriptions)
	- [project_asset_licenses](#project_asset_licenses)
	- [render_tool_sessions](#render_tool_sessions)
- [Relationships](#relationships)
- [Database Diagram](#database-diagram)

## Introduction

## Database type

- **Database system:** PostgreSQL
## Table structure

### clients
Tabel master klien pemesan proyek animasi, arsitektur, atau game
| Name             | Type         | Settings         | References | Note |
| ---------------- | ------------ | ---------------- | ---------- | ---- |
| **client_id**    | INTEGER      | 🔑 PK, null      |            |      |
| **client_name**  | VARCHAR(120) | not null         |            |      |
| **industry**     | VARCHAR(60)  | not null         |            |      |
| **client_tier**  | VARCHAR(25)  | not null         |            |      |
| **city**         | VARCHAR(60)  | not null         |            |      |
| **email**        | VARCHAR(120) | not null, unique |            |      |
| **onboard_date** | DATE         | not null         |            |      | 


### studio_artists
Tabel master tim kreatif studio dengan hierarki supervisor
| Name                | Type          | Settings         | References                                     | Note |
| ------------------- | ------------- | ---------------- | ---------------------------------------------- | ---- |
| **artist_id**       | INTEGER       | 🔑 PK, null      |                                                |      |
| **emp_code**        | VARCHAR(20)   | not null, unique |                                                |      |
| **full_name**       | VARCHAR(100)  | not null         |                                                |      |
| **specialty**       | VARCHAR(25)   | not null         |                                                |      |
| **seniority**       | VARCHAR(15)   | not null         |                                                |      |
| **supervisor_id**   | INTEGER       | not null         | fk_studio_artists_supervisor_id_studio_artists |      |
| **hourly_rate_idr** | NUMERIC(12,2) | not null         |                                                |      |
| **hire_date**       | DATE          | not null         |                                                |      | 


### commercial_tools
Tabel master katalog software komersial untuk produksi kreatif
| Name                   | Type          | Settings                 | References | Note |
| ---------------------- | ------------- | ------------------------ | ---------- | ---- |
| **tool_id**            | INTEGER       | 🔑 PK, null              |            |      |
| **tool_code**          | VARCHAR(30)   | not null, unique         |            |      |
| **tool_name**          | VARCHAR(120)  | not null                 |            |      |
| **vendor_name**        | VARCHAR(80)   | not null                 |            |      |
| **tool_category**      | VARCHAR(25)   | not null                 |            |      |
| **billing_cycle**      | VARCHAR(15)   | not null                 |            |      |
| **standard_seat_idr**  | NUMERIC(14,2) | not null                 |            |      |
| **is_gpu_accelerated** | BOOLEAN       | not null, default: false |            |      | 


### workstations_nodes
Tabel master workstation artist dan GPU render farm studio
| Name                   | Type        | Settings                  | References                                              | Note |
| ---------------------- | ----------- | ------------------------- | ------------------------------------------------------- | ---- |
| **node_id**            | INTEGER     | 🔑 PK, null               |                                                         |      |
| **node_code**          | VARCHAR(30) | not null, unique          |                                                         |      |
| **node_role**          | VARCHAR(25) | not null                  |                                                         |      |
| **gpu_spec**           | VARCHAR(80) | not null                  |                                                         |      |
| **vram_gb**            | INTEGER     | not null                  |                                                         |      |
| **os_name**            | VARCHAR(50) | not null                  |                                                         |      |
| **assigned_artist_id** | INTEGER     | not null                  | fk_workstations_nodes_assigned_artist_id_studio_artists |      |
| **node_status**        | VARCHAR(20) | not null, default: Online |                                                         |      | 


### digital_asset_packs
Tabel master paket aset digital dan plugin komersial berlisensi
| Name               | Type          | Settings         | References | Note |
| ------------------ | ------------- | ---------------- | ---------- | ---- |
| **pack_id**        | INTEGER       | 🔑 PK, null      |            |      |
| **pack_code**      | VARCHAR(30)   | not null, unique |            |      |
| **pack_name**      | VARCHAR(120)  | not null         |            |      |
| **asset_type**     | VARCHAR(25)   | not null         |            |      |
| **license_scope**  | VARCHAR(25)   | not null         |            |      |
| **pack_price_idr** | NUMERIC(14,2) | not null         |            |      |
| **marketplace**    | VARCHAR(60)   | not null         |            |      | 


### client_projects
Tabel transaksi proyek kreatif yang dikerjakan studio untuk klien
| Name               | Type          | Settings         | References                                       | Note |
| ------------------ | ------------- | ---------------- | ------------------------------------------------ | ---- |
| **project_id**     | INTEGER       | 🔑 PK, null      |                                                  |      |
| **project_code**   | VARCHAR(30)   | not null, unique |                                                  |      |
| **client_id**      | INTEGER       | not null         | fk_client_projects_client_id_clients             |      |
| **lead_artist_id** | INTEGER       | not null         | fk_client_projects_lead_artist_id_studio_artists |      |
| **project_name**   | VARCHAR(140)  | not null         |                                                  |      |
| **project_type**   | VARCHAR(25)   | not null         |                                                  |      |
| **start_date**     | DATE          | not null         |                                                  |      |
| **deadline_date**  | DATE          | not null         |                                                  |      |
| **budget_idr**     | NUMERIC(16,2) | not null         |                                                  |      |
| **project_status** | VARCHAR(20)   | not null         |                                                  |      | 


#### Indexes
| Name                     | Unique | Columns                       |
| ------------------------ | ------ | ----------------------------- |
| idx_proj_status_deadline |        | project_status, deadline_date |
### license_subscriptions
Tabel transaksi langganan/pembelian kursi software oleh studio
| Name                | Type          | Settings         | References                                        | Note |
| ------------------- | ------------- | ---------------- | ------------------------------------------------- | ---- |
| **sub_id**          | INTEGER       | 🔑 PK, null      |                                                   |      |
| **pool_code**       | VARCHAR(30)   | not null, unique |                                                   |      |
| **tool_id**         | INTEGER       | not null         | fk_license_subscriptions_tool_id_commercial_tools |      |
| **purchased_seats** | INTEGER       | not null         |                                                   |      |
| **start_date**      | DATE          | not null         |                                                   |      |
| **renewal_date**    | DATE          | not null         |                                                   |      |
| **actual_cost_idr** | NUMERIC(14,2) | not null         |                                                   |      |
| **sub_status**      | VARCHAR(20)   | not null         |                                                   |      | 


#### Indexes
| Name                   | Unique | Columns                  |
| ---------------------- | ------ | ------------------------ |
| idx_sub_status_renewal |        | sub_status, renewal_date |
### project_asset_licenses
Tabel pemakaian aset/plugin komersial per proyek (M:N)
| Name                      | Type          | Settings    | References                                            | Note |
| ------------------------- | ------------- | ----------- | ----------------------------------------------------- | ---- |
| **proj_asset_id**         | INTEGER       | 🔑 PK, null |                                                       |      |
| **project_id**            | INTEGER       | not null    | fk_project_asset_licenses_project_id_client_projects  |      |
| **pack_id**               | INTEGER       | not null    | fk_project_asset_licenses_pack_id_digital_asset_packs |      |
| **acquired_date**         | DATE          | not null    |                                                       |      |
| **charged_to_client_idr** | NUMERIC(14,2) | not null    |                                                       |      |
| **clearance_status**      | VARCHAR(20)   | not null    |                                                       |      | 


#### Unique constraints
| Name            | Columns             |
| --------------- | ------------------- |
| uq_project_pack | project_id, pack_id |
### render_tool_sessions
Tabel sesi pemakaian lisensi software pada workstation & render farm (M:N)
| Name               | Type         | Settings                | References                                           | Note |
| ------------------ | ------------ | ----------------------- | ---------------------------------------------------- | ---- |
| **session_id**     | INTEGER      | 🔑 PK, null             |                                                      |      |
| **sub_id**         | INTEGER      | not null                | fk_render_tool_sessions_sub_id_license_subscriptions |      |
| **node_id**        | INTEGER      | not null                | fk_render_tool_sessions_node_id_workstations_nodes   |      |
| **project_id**     | INTEGER      | not null                | fk_render_tool_sessions_project_id_client_projects   |      |
| **artist_id**      | INTEGER      | not null                | fk_render_tool_sessions_artist_id_studio_artists     |      |
| **checkout_at**    | TIMESTAMP    | not null                |                                                      |      |
| **checkin_at**     | TIMESTAMP    | not null                |                                                      |      |
| **seats_used**     | INTEGER      | not null                |                                                      |      |
| **render_hours**   | NUMERIC(8,2) | not null, default: 0.00 |                                                      |      |
| **session_status** | VARCHAR(20)  | not null                |                                                      |      | 


#### Indexes
| Name                   | Unique | Columns                    |
| ---------------------- | ------ | -------------------------- |
| idx_rts_status_checkin |        | session_status, checkin_at |
| idx_rts_checkout       |        | checkout_at                |
## Relationships

- **studio_artists to studio_artists**: many_to_one
- **workstations_nodes to studio_artists**: many_to_one
- **client_projects to clients**: many_to_one
- **client_projects to studio_artists**: many_to_one
- **license_subscriptions to commercial_tools**: many_to_one
- **project_asset_licenses to client_projects**: many_to_one
- **project_asset_licenses to digital_asset_packs**: many_to_one
- **render_tool_sessions to license_subscriptions**: many_to_one
- **render_tool_sessions to workstations_nodes**: many_to_one
- **render_tool_sessions to client_projects**: many_to_one
- **render_tool_sessions to studio_artists**: many_to_one

## Database Diagram

```mermaid
erDiagram
	studio_artists }o--|| studio_artists : references
	workstations_nodes }o--|| studio_artists : references
	client_projects }o--|| clients : references
	client_projects }o--|| studio_artists : references
	license_subscriptions }o--|| commercial_tools : references
	project_asset_licenses }o--|| client_projects : references
	project_asset_licenses }o--|| digital_asset_packs : references
	render_tool_sessions }o--|| license_subscriptions : references
	render_tool_sessions }o--|| workstations_nodes : references
	render_tool_sessions }o--|| client_projects : references
	render_tool_sessions }o--|| studio_artists : references

	clients {
		INTEGER client_id
		VARCHAR(120) client_name
		VARCHAR(60) industry
		VARCHAR(25) client_tier
		VARCHAR(60) city
		VARCHAR(120) email
		DATE onboard_date
	}

	studio_artists {
		INTEGER artist_id
		VARCHAR(20) emp_code
		VARCHAR(100) full_name
		VARCHAR(25) specialty
		VARCHAR(15) seniority
		INTEGER supervisor_id
		NUMERIC(12,2) hourly_rate_idr
		DATE hire_date
	}

	commercial_tools {
		INTEGER tool_id
		VARCHAR(30) tool_code
		VARCHAR(120) tool_name
		VARCHAR(80) vendor_name
		VARCHAR(25) tool_category
		VARCHAR(15) billing_cycle
		NUMERIC(14,2) standard_seat_idr
		BOOLEAN is_gpu_accelerated
	}

	workstations_nodes {
		INTEGER node_id
		VARCHAR(30) node_code
		VARCHAR(25) node_role
		VARCHAR(80) gpu_spec
		INTEGER vram_gb
		VARCHAR(50) os_name
		INTEGER assigned_artist_id
		VARCHAR(20) node_status
	}

	digital_asset_packs {
		INTEGER pack_id
		VARCHAR(30) pack_code
		VARCHAR(120) pack_name
		VARCHAR(25) asset_type
		VARCHAR(25) license_scope
		NUMERIC(14,2) pack_price_idr
		VARCHAR(60) marketplace
	}

	client_projects {
		INTEGER project_id
		VARCHAR(30) project_code
		INTEGER client_id
		INTEGER lead_artist_id
		VARCHAR(140) project_name
		VARCHAR(25) project_type
		DATE start_date
		DATE deadline_date
		NUMERIC(16,2) budget_idr
		VARCHAR(20) project_status
	}

	license_subscriptions {
		INTEGER sub_id
		VARCHAR(30) pool_code
		INTEGER tool_id
		INTEGER purchased_seats
		DATE start_date
		DATE renewal_date
		NUMERIC(14,2) actual_cost_idr
		VARCHAR(20) sub_status
	}

	project_asset_licenses {
		INTEGER proj_asset_id
		INTEGER project_id
		INTEGER pack_id
		DATE acquired_date
		NUMERIC(14,2) charged_to_client_idr
		VARCHAR(20) clearance_status
	}

	render_tool_sessions {
		INTEGER session_id
		INTEGER sub_id
		INTEGER node_id
		INTEGER project_id
		INTEGER artist_id
		TIMESTAMP checkout_at
		TIMESTAMP checkin_at
		INTEGER seats_used
		NUMERIC(8,2) render_hours
		VARCHAR(20) session_status
	}
```