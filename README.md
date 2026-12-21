# Kıvam — Kalori Takibi (PWA)

Kıvam; günlük kalori hedefini hesaplayan, yemek ve kilo kaydı tutan, telefona **ana ekrana uygulama olarak** kurulabilen tek sayfalık bir web uygulamasıdır.

## Özellikler
- **3 çizgili menü**: Ana sayfa, yemek ekle, kilo takibi, profil, ayarlar, ana ekrana ekle, çıkış.
- **Ana sayfa**: Uygulama açılınca doğrudan bugünün özeti ve hızlı işlemler gösterilir.
- **Hesap bazlı kayıt**: Supabase girişiyle yemekler, kilo geçmişi, özel ürünler, favoriler ve profil kullanıcı hesabına yazılır.
- **İlk girişte veri aktarımı**: Aynı cihazdaki eski `localStorage` verileri yeni Supabase hesabına otomatik kopyalanır.
- **Çevrimdışı dayanıklılık**: Service worker uygulama kabuğunu önbelleğe alır; yazılar önce cihaza, sonra hesaba senkron edilir.
- Animasyonlu ilk kurulum sihirbazı, Mifflin–St Jeor hedef hesabı.
- Gram, adet, paket, dürüm ve ondalık miktarlarla yemek kaydı; manuel kcal girişi.
- Gerçekçi Türkçe yemek/ürün veritabanı, özel ürün ekleme, favoriler ve son kullanılanlar.
- Kilo takibi + grafik, tema seçenekleri, JSON dışa aktarma.

## 1) Supabase kurulumu (hesap bazlı kayıt için)
1. https://supabase.com → yeni proje oluştur.
2. **SQL Editor** içinde şunu çalıştır:

```sql
create table if not exists public.user_data (
  user_id uuid primary key references auth.users(id) on delete cascade,
  data jsonb not null default '{}'::jsonb,
  updated_at timestamptz not null default now()
);

alter table public.user_data enable row level security;

create policy "Kullanıcı kendi verisini okur"
  on public.user_data for select
  using (auth.uid() = user_id);

create policy "Kullanıcı kendi verisini yazar"
  on public.user_data for insert
  with check (auth.uid() = user_id);

create policy "Kullanıcı kendi verisini günceller"
  on public.user_data for update
  using (auth.uid() = user_id)
  with check (auth.uid() = user_id);

-- Ortak (kullanıcıların eklediği) yemekler
create table if not exists public.shared_foods (
  id uuid primary key default gen_random_uuid(),
  name text not null unique,
  kcal numeric not null,
  portion text,
  note text,
  units jsonb not null default '[]'::jsonb,
  creator_name text not null,
  created_by uuid not null references auth.users(id) on delete cascade,
  created_at timestamptz not null default now()
);

alter table public.shared_foods enable row level security;

create policy "Ortak yemekleri herkes okur"
  on public.shared_foods for select
  to authenticated using (true);

create policy "Kullanıcı kendi ortak yemeğini ekler"
  on public.shared_foods for insert
  with check (auth.uid() = created_by);

create policy "Kullanıcı kendi ortak yemeğini günceller"
  on public.shared_foods for update
  using (auth.uid() = created_by)
  with check (auth.uid() = created_by);
```

3. **Project Settings → API** sayfasından `Project URL` ve `anon public` anahtarını kopyala.
4. Uygulamada **☰ → Ayarlar → Bulut hesabı** alanına yapıştır, **Bağlan ve yeniden başlat** de.
   (Alternatif olarak `index.html` içindeki `savedSb` değerini doldurabilirsin. Yeni projelerde e-posta doğrulaması açıksa ilk kayıttan sonra e-postanı doğrula.)
5. Artık kayıtlar cihaza değil `user_data` tablosunda o kullanıcıya bağlı saklanır.

## 2) PWA / ana ekrana ekleme
- `file://` ile açılışta PWA kurulumu çalışmaz. Uygulamayı HTTPS ile yayınlaman gerekir.
- Bu klasörü bir GitHub repo’ya yükle ve **Settings → Pages** kısmından `main` / `root` olarak yayınla.
- Telefonda tarayıcıyla siteyi aç → menü → **Ana ekrana ekle** (veya uygulama içindeki **☰ → Ana ekrana ekle** düğmesi).
- iOS’te Safari ile açıp **Paylaş → Ana Ekrana Ekle** gerekir.

Dosyalar: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`.

## 3) Yerel geliştirme
Supabase ayarı boşsa uygulama eski gibi **yerel modda** çalışır; veriler tarayıcıda kalır. `index.html` dosyasını doğrudan açabilir veya klasör içinde basit bir statik sunucu çalıştırabilirsin:

```bash
python -m http.server 8080
```

## Veri notu
Tema tercihi cihazda kalır. Yemek/kilo/profil/favori/özel ürün kayıtları Supabase bağlıyken hesaba yazılır. Bağlantı yoksa son değişiklikler cihazda önbelleğe alınır ve bağlantı geri geldiğinde senkron edilir.
