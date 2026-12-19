# Kıvam — Kalori Takibi

Kıvam, kişisel günlük kalori hedefi belirleyip yediklerini kaydedebileceğin basit bir web uygulamasıdır.

## Özellikler
- Kullanıcı kaydı / giriş (tarayıcı localStorage)
- İlk girişte tek tek sorulan animasyonlu profil kurulum sihirbazı
- Boy, kilo, yaş, cinsiyet, hareket düzeyi ve hedefe göre günlük kalori hedefi (Mifflin–St Jeor)
- Günlük yenenleri ekleme (gram bazlı otomatik hesaplama veya manuel kalori)
- Yapay zeka ile yemek açıklamasından kalori tahmini (OpenAI API anahtarı gerekir)
- Günlük özet, kalan kalori halkası, son 7 gün görünümü

## Çalıştırma
Bu proje statik bir uygulamadır. `index.html` dosyasını tarayıcıda açman yeterli.

> Not: AI ile hesaplama özelliği için OpenAI API anahtarı gerekir. `file://` ile açılışta bazı tarayıcılarda API istekleri CORS nedeniyle engellenebilir; gerekirse yerel bir statik sunucu ile açılabilir.

## Veri
Veriler yalnızca tarayıcıda `localStorage` içinde saklanır. Sunucuya gönderilmez.
