# oilchange
Sistem pencatatan pergantian oli


Alamat aplikasi: https://raqiasadama01.github.io/oilchange/

## Cara kerja penyimpanan

Ada dua mode penyimpanan.

- **Mode browser (bawaan).** Tidak perlu login. Data tersimpan di browser HP atau laptop yang dipakai. Orang lain yang membuka alamat yang sama punya catatan sendiri di browser mereka. Pakai tombol **Unduh cadangan** secara berkala, lalu **Pulihkan dari file** kalau pindah HP atau mengganti browser.
- **Mode Supabase (opsional).** Setiap orang login dengan email dan kata sandi. Catatannya tersinkron di semua perangkat. Cara mengaktifkannya ada di bawah.

## Mengaktifkan login dan sinkron (Supabase)

1. Daftar gratis di https://supabase.com lalu buat **New project**. Pilih region Singapore.
2. Buka **SQL Editor**, tempel kode di bawah ini, lalu tekan **Run**:

```sql
create table public.catatan (
  id text primary key,
  user_id uuid not null default auth.uid() references auth.users on delete cascade,
  col text not null check (col in ('kendaraan','servis')),
  data jsonb not null,
  updated_at timestamptz not null default now()
);
alter table public.catatan enable row level security;
create policy "milik sendiri" on public.catatan
  for all using (auth.uid() = user_id) with check (auth.uid() = user_id);
```

3. Buka **Authentication → URL Configuration**. Isi **Site URL** dengan `https://raqiasadama01.github.io/oilchange/`.
4. Buka **Project Settings → API**. Salin **Project URL** dan kunci **anon public**.
5. Di GitHub, buka file `index.html` lalu tekan ikon pensil (Edit). Isi dua baris ini di bagian atas file:

```js
window.SUPABASE_URL = "https://xxxx.supabase.co";
window.SUPABASE_KEY = "kunci-anon-public";
```

6. Tekan **Commit changes**. Tunggu sekitar 1 menit, lalu buka ulang aplikasinya.

Kunci **anon public** memang aman ditaruh di halaman. Data setiap orang tetap terlindungi oleh aturan "milik sendiri" di langkah 2. Jangan pernah memakai kunci **service_role** di file ini.
