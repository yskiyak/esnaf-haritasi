# Esnaf İşi Bilir İşi Haritası

**[Esnaf İşi Bilir İşi](https://www.youtube.com/@Esnaf%C4%B0siBilir%C4%B0si)** YouTube kanalının videolarında gidilen esnafların, lokantaların ve mekânların interaktif haritası.

🗺️ **Siteyi aç:** https://yskiyak.github.io/esnaf-haritasi/

---

## Bu harita ne işe yarar?

Kanalı izlerken "bu dükkân neredeydi?" diye sorduysan aradığın şey bu. Videolarda ziyaret edilen her mekân haritada işaretli. Her mekân için şunlar bulunuyor:

- **Konum:** il, ilçe ve semt
- **Kategori:** büfe, esnaf lokantası, kebapçı, tatlıcı, dünya mutfağı vb.
- **Video:** mekânın geçtiği bölüm, mekânın videoda başladığı dakika ve videoya doğrudan link
- **Ne yenildi:** videoda tadılan yemekler ve kısa notlar (fiyatların yanında, videonun yayınlandığı ayın ortalama kuruyla yaklaşık dolar karşılığı)
- **İmza ürünler:** mekânın öne çıkan lezzetleri
- **Bölüm akışı:** videoda konuşulanların zaman damgalı özeti
- **Eşlik edenler:** videoda kanal sahibine eşlik eden konuklar

## Kapsam

| | |
|---|---|
| Mekân sayısı | 90 |
| Video sayısı | 36 |
| İller | İstanbul (66), Bursa (8), Ankara (6), Muğla (5), Denizli (5) |

> **Not:** Haritada yalnızca **Türkiye'deki** mekânlar var. Kanalın yurt dışında çekilen videoları haritaya eklenmedi.

## Nasıl kullanılır?

- **Arama:** Mekân adı, yemek, semt, kişi ya da nota göre arama yapabilirsin. Örneğin "menemen", "Kadıköy" ya da "dürüm".
- **Filtreler:** Kategoriye, eşlik eden kişiye, ilçe/semte veya videoya göre süzebilirsin.
- **Umurlu Bölümler:** Umur Soylu'nun eşlik ettiği bölümleri göstermek için "Evet (özgüvenli palavra istiyorum)", dışarıda bırakmak için "Hayır (Palavram doldu)" seçeneğini seçebilirsin.
- **Liste:** Soldaki listede mekânlar alfabetik sırada. Birine tıklayınca detayları açılır ve harita o mekâna yaklaşır.
- **Harita katmanları:** Harita (OpenStreetMap), Sade, Sokak ve Uydu görünümleri arasında geçiş yapabilirsin.
- **Mobil:** Üstteki "Liste / Harita" düğmesiyle iki görünüm arasında geçebilirsin.

## Teknik bilgi

- Tek bir statik HTML dosyası (`index.html`). Sunucu, veritabanı ya da API anahtarı gerektirmez.
- Harita: [Leaflet](https://leafletjs.com/)
- Harita karoları: [OpenStreetMap](https://www.openstreetmap.org/copyright) ve Esri
- Arayüz: Tailwind CSS
- Yayın: GitHub Pages

Bilgisayarında açmak için `index.html` dosyasını tarayıcıya sürüklemen yeterli.

## Katkı ve düzeltme

Yanlış bir konum, eksik bir mekân ya da yeni bir video gördüysen bir [Issue](https://github.com/yskiyak/esnaf-haritasi/issues) açabilirsin.

## Uyarı

Bu proje kanalın izleyicileri tarafından hazırlanmış **gayriresmî** bir hayran projesidir. Esnaf İşi Bilir İşi kanalıyla resmî bir bağlantısı yoktur. Mekân bilgileri videolardan derlenmiştir. Adres, fiyat ve çalışma saatleri değişmiş olabilir, gitmeden önce teyit etmeni öneririz.
