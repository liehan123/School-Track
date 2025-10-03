1 — Ringkasan aplikasi (high level)

Aplikasi SchoolTrack: sistem tracking lokasi ponsel siswa untuk menentukan apakah siswa sedang berangkat ke sekolah atau pulang dari sekolah.
Fitur utama:

Pendaftaran & otorisasi perangkat (consent wajib dari siswa/ortu).

Background location collection (interval adaptif: frekuensi lebih tinggi saat bergerak).

Geofence untuk: Sekolah (radius), Rumah (opsional), titik titik lain (antar jemput).

Deteksi trip start/end otomatis (masuk/keluar geofence + gerakan).

Dashboard admin/teacher: daftar siswa, status real-time, riwayat perjalanan, notifikasi (telat, absen).

Notifikasi ke orangtua/guru saat kejadian (contoh: belum sampai, terlalu lama berhenti di route).

Retensi data & penghapusan otomatis (sesuai kebijakan).

Keamanan & audit (RLS, enkripsi, logging).

2 — Alur aplikasi (end-to-end)

Pendaftaran & Consent

Siswa/Ortu register akun (email/phone), verifikasi, dan memberikan izin tracking untuk device tertentu.

Catat consent: siapa (siswa/ortu), kapan, masa berlaku.

Setup perangkat

Install aplikasi mobile → login → minta permission lokasi background & notifikasi.

Kirim device_id & metadata ke backend.

Pengumpulan lokasi

Background service mengirim snapshot lokasi (lat,lon,timestamp,accuracy,speed,heading) ke endpoint /api/locations.

Buffering saat offline, upload saat koneksi stabil.

Deteksi status (server/edge)

Untuk tiap lokasi baru: periksa geofence sekolah & rumah. Jika keluar/masuk geofence + perubahan kecepatan dan jarak → tanda trip start / in_transit / trip_end.

Simpan lokasi ke location_logs, update current_status di students.

Notifikasi & Dashboard

Jika trip start dekat jam sekolah, kirim notifikasi: “Siswa A sedang dalam perjalanan”.

Dashboard menampilkan peta, riwayat, ringkasan harian, laporan kelalaian.

Audit & Privacy

Simpan event audit: consent, login, perubahan geofence, export data.

Data retention configurable (mis. simpan lokasi 30 hari, ringkasan perjalanan 1 tahun).

3 — Hal teknis penting & rekomendasi

Consent: Simpan bukti consent (timestamp, versi kebijakan, tanda tangan digital/checkbox), wajib.

Battery & privacy: Gunakan geofencing + motion detection di device untuk menurunkan frekuensi GPS saat tidak bergerak.

Accuracy: Gunakan accuracy dan speed untuk memfilter posisi buruk (accuracy > 50m diabaikan atau dikurangi bobot).

Offline: Queue + dedupe lokasi (batasi uplink bila jarak < X meter & waktu < Y detik).

Keamanan: HTTPS, JWT auth, RLS pada Supabase, audit log.

Peraturan: pastikan kepatuhan aturan lokal (Indonesia) & kebijakan sekolah/orangtua. Jika siswa anak di bawah umur, minta persetujuan orang tua.

Skalabilitas: Jangan simpan lokasi setiap detik; gunakan sample adaptive (mis. setiap 15s saat bergerak cepat; 5–10 menit saat diam).

4 — Skema database PostgreSQL (Supabase-ready)

Berikut contoh DDL lengkap (bisa dijalankan di SQL editor Supabase). Saya sertakan index, contoh fungsi Haversine untuk jarak, dan contoh trigger function sederhana untuk mendeteksi masuk/keluar geofence.

-- 1. Extensions (Supabase biasanya izinkan postgis? jika tidak, fallback tanpa)
-- Uncomment jika PostGIS tersedia:
-- CREATE EXTENSION IF NOT EXISTS postgis;

-- 2. ENUMs
CREATE TYPE consent_source AS ENUM ('student','parent','school_admin');
CREATE TYPE student_status AS ENUM ('unknown','at_home','in_transit','at_school','offline');

-- 3. Users (auth mapping) - minimal
CREATE TABLE users (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  auth_user_id text UNIQUE, -- reference to auth provider (Supabase Auth user id)
  email text,
  display_name text,
  role text CHECK (role IN ('admin','teacher','parent')) DEFAULT 'parent',
  created_at timestamptz DEFAULT now()
);

-- 4. Students
CREATE TABLE students (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  school_id uuid, -- optional
  student_code text UNIQUE,
  full_name text NOT NULL,
  dob date,
  guardian_contact text,
  created_at timestamptz DEFAULT now(),
  current_status student_status DEFAULT 'unknown',
  last_seen_at timestamptz
);

-- 5. Devices
CREATE TABLE devices (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  student_id uuid REFERENCES students(id) ON DELETE CASCADE,
  device_uuid text NOT NULL, -- unique identifier from app (e.g., UUID)
  model text,
  os text,
  os_version text,
  registered_at timestamptz DEFAULT now(),
  last_heartbeat timestamptz,
  is_active boolean DEFAULT true
);
CREATE INDEX ON devices(student_id);

-- 6. Consent records
CREATE TABLE consents (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  student_id uuid REFERENCES students(id) ON DELETE CASCADE,
  granted_by text, -- user id (or parent name)
  source consent_source,
  granted_at timestamptz DEFAULT now(),
  expires_at timestamptz,
  policy_version text,
  raw_payload jsonb -- store signed form, ip, device info
);
CREATE INDEX ON consents(student_id);

-- 7. Geofences (school, home, pickup points)
CREATE TABLE geofences (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  student_id uuid REFERENCES students(id) NULL, -- optional specific to student
  name text NOT NULL, -- e.g., "Sekolah SDN 1", "Rumah"
  latitude double precision NOT NULL,
  longitude double precision NOT NULL,
  radius_meters integer NOT NULL DEFAULT 100,
  zone_type text CHECK (zone_type IN ('school','home','pickup','other')) DEFAULT 'other',
  created_at timestamptz DEFAULT now()
);
CREATE INDEX ON geofences (latitude, longitude);

-- 8. Location logs
CREATE TABLE location_logs (
  id bigserial PRIMARY KEY,
  student_id uuid REFERENCES students(id) ON DELETE CASCADE,
  device_id uuid REFERENCES devices(id) ON DELETE SET NULL,
  latitude double precision NOT NULL,
  longitude double precision NOT NULL,
  accuracy_meters integer,
  speed_m_s double precision,
  heading double precision,
  recorded_at timestamptz NOT NULL, -- time from device
  received_at timestamptz DEFAULT now() -- time backend received
);
CREATE INDEX ON location_logs (student_id, recorded_at DESC);
-- For geospatial index if postgis: create geometry column and spatial index

-- 9. Trip events (start/end)
CREATE TABLE trips (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  student_id uuid REFERENCES students(id) ON DELETE CASCADE,
  device_id uuid,
  started_at timestamptz,
  ended_at timestamptz,
  origin_geofence_id uuid REFERENCES geofences(id),
  destination_geofence_id uuid REFERENCES geofences(id),
  status student_status, -- e.g., 'in_transit'
  meta jsonb
);
CREATE INDEX ON trips (student_id, started_at DESC);

-- 10. Events / notifications / audit
CREATE TABLE events (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  student_id uuid,
  type text NOT NULL, -- 'trip_started','trip_ended','consent_revoked','device_registered',...
  payload jsonb,
  created_at timestamptz DEFAULT now()
);
CREATE INDEX ON events (student_id, created_at DESC);

-- 11. Audit logs (who changed RLS or geofence)
CREATE TABLE audit_logs (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid,
  action text,
  object_type text,
  object_id text,
  meta jsonb,
  created_at timestamptz DEFAULT now()
);

-- Utility: Haversine distance function (meters)
CREATE OR REPLACE FUNCTION haversine_m(lat1 double precision, lon1 double precision, lat2 double precision, lon2 double precision)
RETURNS double precision AS $$
DECLARE
  R constant double precision := 6371000; -- earth radius meters
  phi1 double precision := radians(lat1);
  phi2 double precision := radians(lat2);
  dphi double precision := radians(lat2-lat1);
  dlambda double precision := radians(lon2-lon1);
  a double precision;
  c double precision;
BEGIN
  a := sin(dphi/2)^2 + cos(phi1)*cos(phi2)*sin(dlambda/2)^2;
  c := 2 * atan2(sqrt(a), sqrt(1-a));
  RETURN R*c;
END;
$$ LANGUAGE plpgsql IMMUTABLE;

-- Example: function to check geofence for a given location
CREATE OR REPLACE FUNCTION check_geofence_for_location(p_student uuid, p_lat double precision, p_lon double precision)
RETURNS TABLE(geofence_id uuid, name text, distance_m double precision, radius_m integer) AS $$
BEGIN
  RETURN QUERY
  SELECT g.id, g.name, haversine_m(p_lat, p_lon, g.latitude, g.longitude) AS distance_m, g.radius_meters
  FROM geofences g
  WHERE (g.student_id IS NULL OR g.student_id = p_student)
    AND haversine_m(p_lat, p_lon, g.latitude, g.longitude) <= (g.radius_meters + 50); -- 50 m buffer
END;
$$ LANGUAGE plpgsql STABLE;

-- Trigger example: when a location is inserted, insert event if enter/exit detected
-- (Implementation simplified — in production you'd handle stateful detection in app server or background worker)
CREATE OR REPLACE FUNCTION on_location_insert_trigger()
RETURNS trigger AS $$
DECLARE
  gf RECORD;
  inside boolean := false;
BEGIN
  -- For each geofence candidate, check if inside
  FOR gf IN SELECT * FROM geofences WHERE (geofences.student_id IS NULL OR geofences.student_id = NEW.student_id)
  LOOP
    IF haversine_m(NEW.latitude, NEW.longitude, gf.latitude, gf.longitude) <= gf.radius_meters THEN
      inside := true;
      -- insert an event for geofence enter (simple)
      INSERT INTO events (student_id, type, payload) VALUES (NEW.student_id, 'geofence_enter', jsonb_build_object('geofence_id', gf.id, 'name', gf.name, 'at', NEW.recorded_at));
      -- update students.current_status heuristically
      IF gf.zone_type = 'school' THEN
        UPDATE students SET current_status='at_school', last_seen_at=NEW.recorded_at WHERE id=NEW.student_id;
      ELSIF gf.zone_type = 'home' THEN
        UPDATE students SET current_status='at_home', last_seen_at=NEW.recorded_at WHERE id=NEW.student_id;
      END IF;
      RETURN NEW;
    END IF;
  END LOOP;

  -- If not inside any fence, mark in_transit (very rough)
  UPDATE students SET current_status='in_transit', last_seen_at=NEW.recorded_at WHERE id=NEW.student_id;
  INSERT INTO events (student_id, type, payload) VALUES (NEW.student_id, 'location_update', jsonb_build_object('lat', NEW.latitude, 'lon', NEW.longitude, 'at', NEW.recorded_at));
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Attach trigger to location_logs
CREATE TRIGGER trg_location_insert AFTER INSERT ON location_logs
FOR EACH ROW EXECUTE PROCEDURE on_location_insert_trigger();


Catatan: trigger di atas sederhana dan tidak ideal untuk logika trip kompleks (bisa menghasilkan banyak events). Untuk produksi, jalankan deteksi trip di background worker (e.g., serverless function / worker queue) yang menjaga state trip per siswa untuk mengurangi noise.

5 — Deteksi perjalanan (trip start / end) — logika contoh

Gunakan kombinasi kondisi berikut:

Trip start: sebelumnya at_home (didalam geofence rumah) dan sekarang lokasi keluar geofence + kecepatan > 1.0 m/s (bergerak) OR jarak dari origin > 200m dan terus bergerak (konfirmasi 2–3 sampel berurutan).

In transit: sedang bergerak dan tidak berada dalam geofence tujuan.

Trip end: masuk geofence tujuan (sekolah) OR berhenti selama > N menit (mis. 10 menit) dekat lokasi destination.

Edge cases: motor/angkot berhenti lalu jalan lagi — gunakan pola kecepatan & heading untuk robust detection.

Contoh pseudo-flow:

Saat location baru diterima: cek apakah ada active_trip untuk siswa.

Jika tidak ada dan kondisi trip_start terpenuhi → buat trip dengan started_at.

Jika ada active_trip dan kondisi trip_end terpenuhi → set ended_at, publish event.

6 — RLS & Keamanan (Supabase)

Aktifkan Row Level Security (RLS) di tabel sensitif (location_logs, consents, devices, students).

Contoh policy:

Orangtua (role=parent) hanya bisa lihat students yang mereka hubungkan (relasi parent-child).

Guru hanya bisa lihat siswa di sekolah mereka (filter by school_id).

Admin penuh.

Pastikan JWT claim (role, user_id) dari Supabase Auth dipakai di policy.

Contoh policy (konsep):

-- Enable RLS
ALTER TABLE location_logs ENABLE ROW LEVEL SECURITY;

-- Allow service role (backend) to insert
CREATE POLICY service_insert ON location_logs
  FOR INSERT
  USING (auth.role() = 'service'); -- or use service_role via secret

-- Allow parent to select their child's location (assuming relation table parent_students)
CREATE POLICY parent_select ON location_logs
  FOR SELECT USING (
    EXISTS (
      SELECT 1 FROM parent_students ps WHERE ps.parent_user_id = auth.uid() AND ps.student_id = location_logs.student_id
    )
  );


Implementasikan kebijakan yang sesuai struktur user Anda.

7 — Mobile app considerations (Android/iOS)

Permissions: background location (Android 10+), foreground & background on iOS (NSLocationAlwaysUsageDescription), notifikasi.

Battery optimizations: use significant change APIs (Android’s FusedLocationProvider with setSmallestDisplacement) and iOS startMonitoringSignificantLocationChanges.

Foreground service (Android) untuk menjaga service background.

Privacy UX: layar consent, toggle granular (only-school-hours tracking?), show last 24h map to user.

Data batching: compress & coalesce location updates to reduce bandwidth.

8 — Infrastruktur & arsitektur komponen

Mobile (React Native / native): collects locations, uploads to /api/locations.

API Backend (Node/Go/Python serverless): validates JWT, writes to Supabase (or direct Supabase REST), queues for processing.

Background workers: process location stream for trip detection, push notifications (via FCM/APNs).

Dashboard: web app (React) using Supabase Realtime for live updates and map library (Leaflet/Mapbox).

Storage: Supabase Postgres for data, file storage untuk exports.

9 — Retensi & privacy policy (contoh)

Lokasi mentah disimpan 30 hari (configurable). Ringkasan perjalanan (start/end timestamps) disimpan 1 tahun.

Pengguna dapat meminta export & delete data (implement endpoint delete + revoke consent).

Log consent disimpan selama masa hukum (mis. 2–3 tahun).

10 — Checklist implementasi cepat (MVP)

DB schema (pasang di Supabase).

Auth + user/parent mapping + consent UI.

Mobile minimal: background location permission, push to API (batasi frekuensi).

Server: write location_logs, simple trigger/function, update students.current_status.

Dashboard: list siswa + status + map.

Add notification rules & background worker for trip detection.

Add RLS policies & test security.
