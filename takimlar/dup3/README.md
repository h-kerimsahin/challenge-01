# DUP3: T3 Gemstone Challenge Edge AI

T3 Gemstone O1 üzerinde, internet bağlantısı olmadan ve gerçek zamanlı çalışan bir Edge AI çözümü. Proje konusu ve model seçimi henüz kesinleşmemiştir; bu README seçim yapıldıkça doldurulacaktır.

## Problem ve kullanım senaryosu

Henüz belirlenmedi (proje fikri seçilecek).

## Donanım düzeneği

Henüz belirlenmedi (sensör kararı bekleniyor).

Düzenek fotoğrafı eklenecek (`docs/` altına).

## Kurulum ve çalıştırma

Referans ortam: T3 Gemstone OS Minimal v2026.1 (Ubuntu 22.04) + t3-gem-o1-edgeai 11.0.

Kurulum tamamlandıktan sonra uygulama internet bağlantısı olmadan çalışmalıdır.

```bash
# Kurulum (requirements.txt, apt.txt, varsa model dosyalarının indirilmesi ve kurulum.sh)
pip install -r requirements.txt  # sanal ortam içinde; apt.txt ve model/indir.txt varsa onlar da kurulur (olcum/calistir.py kurulum aşaması)

# Uygulamayı çalıştırma
# Henüz belirlenmedi (uygulama yazılınca eklenecek)

# test-seti/ ile değerlendirme (repo kök dizininden; degerlendir.sh'ı çalıştırır)
sudo python3 olcum/calistir.py --takim dup3
```

## Model

- **Mimari:** Henüz belirlenmedi
- **Model biçimi:** Henüz belirlenmedi
- **Model dosyaları:** Henüz belirlenmedi
- **Görev türü:** Henüz belirlenmedi
- **Başarım metriği ve gerekçesi:** Henüz belirlenmedi (metrik ve gerekçesi model seçimiyle birlikte yazılacak).
- **Eğitim verisi:** Henüz belirlenmedi.
- **Test verisi:** Henüz belirlenmedi.(https://docs.t3gemstone.org/tr/competitions/t3-gemstone-challenge/edge-ai/test-set-formats)) ve eğitim verisinden nasıl ayrıldığı]
- **Eğitim süreci:** Henüz belirlenmedi.
- **Hızlandırıcıya derleme:** Henüz belirlenmedi.
- **Hızlandırıcıda / CPU'da çalışan kısım:** Henüz belirlenmedi.
- **Hazır model kullanıldıysa:** Henüz belirlenmedi.

## Sonuçlar

Henüz ölçüm yapılmadı. Sonuçlar `olcum/calistir.py` çıktısındaki `sonuc.json` değerleriyle doldurulacaktır; kartta ölçülmeden değer yazılmayacaktır.

| | Değer |
|---|---|
| Başarım metriği | |
| FPS | |
| Gecikme ortalama / p95 (ms) | |

Hızlandırıcılı ve yalnız CPU karşılaştırması ölçümden sonra eklenecek.

## Demo videosu

Demo videosu henüz çekilmedi. YouTube bağlantısı (30–90 saniye, kesintisiz ve kurgusuz) çekim sonrası eklenecek ve başvuru formunda da paylaşılacaktır.

## Bu yarışmadaki katkı

Proje bu yarışma için geliştirilmektedir.

## Kullanılan yapay zekâ araçları

Claude (Anthropic): proje planlama, şartname uygunluk denetimi ve repo iskeletinin hazırlanmasında kullanıldı.

## Takım ve lisans

- **Takım:** dup3
- **Takım Kaptanı:** h-kerimsahin
- **Üyeler:** h-kerimsahin (diğer üyeler eklenecek)
- **Danışman:** Henüz belirlenmedi (tüm üyeler lise öğrencisiyse zorunludur)
- **Lisans:** Bu repodaki çalışmalar referans repodaki lisans koşullarına tabidir; [LICENSE](LICENSE) dosyasına bakın.
- **Üçüncü taraf model, veri seti ve kütüphaneler:** Henüz belirlenmedi; model, veri seti ve kütüphaneler seçildikçe adı, kaynağı ve lisansı burada listelenecek.
