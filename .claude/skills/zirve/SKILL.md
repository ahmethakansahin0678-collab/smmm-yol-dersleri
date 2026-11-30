---
name: zirve
description: Zirve Yazılım programları (Zirve Masaüstü, Zirve Nova 2.0, e-Defter, e-Fatura/e-Arşiv, e-Envanter, beyanname, bordro, ticari/muhasebe modülleri) hakkında her soruda kullan. Cevabı Zirve Blog'dan (blog.zirveyazilim.net) bulup kaynak linkiyle verir.
---

# Zirve sorularını Zirve Blog'dan cevaplama

Kullanıcı Zirve ile ilgili bir şey sorduğunda (menü yolu, nasıl yapılır, hata, ayar, yeni süreç):

1. **Ara:** WebSearch'ü `allowed_domains: ["blog.zirveyazilim.net", "zirveyazilim.net"]` ile çağır. Sorguya "Zirve" + konu + program adı (Masaüstü / Nova) yaz. İlk arama zayıfsa farklı kelimelerle bir kez daha ara (ör. "e-defter berat" yerine "berat gönderme").
2. **Siteyi doğrudan çekmeye çalışma:** blog.zirveyazilim.net Cloudflare bot korumasının arkasında; curl ve WebFetch 403 "Just a moment…" alır. Korumayı aşmaya çalışma. Arama sonuçlarındaki özetleri kullan.
   - Blogdaki PDF kılavuzlar (`/wp-content/uploads/...pdf`) bazen aramada çıkar; onları da kaynak olarak göster.
3. **Cevapla:** Türkçe, adım adım (menü yolu → buton → sonuç). Masaüstü ile Nova 2.0 adımları farklıysa ikisini ayrı yaz. Sonunda kullandığın blog yazılarını link olarak listele.
4. **Güncellik:** Yazının tarihi eskiyse veya GİB/mevzuat değişikliğine bağlı bir konuysa (e-defter süreleri, berat yükleme, beyanname formu) bunu belirt; gerekirse GİB duyurusunu ayrıca ara.
5. **Bulunamazsa:** Blogda yoksa bunu açıkça söyle; tahmin yürütüyorsan "blogda yok, genel bilgi" diye ayır. Zirve destek hattına/kılavuzuna yönlendir.

## Bilinen yazılar (başlangıç dizini)

- e-Defter (Masaüstü, yeni arayüz): https://blog.zirveyazilim.net/zirve-e-defter-uygulamasi-kullanimi
- e-Defter (Nova 2.0): https://blog.zirveyazilim.net/zirve-nova-e-defter-kullanim-kilavuzu
- Yeni e-Defter süreçleri (Masaüstü + Nova): https://blog.zirveyazilim.net/zirve-masaustu-ve-nova-yeni-edefter-surecleri
- Berat yükleme tercihini değiştirme: https://blog.zirveyazilim.net/e-defter-berat-dosyalarinin-yukleme-tercihi-nasil-degistirilir
- e-Envanter defteri (Masaüstü): https://blog.zirveyazilim.net/zirve-masaustunde-e-envanter-defteri-hazirlama-ve-gonderme-adimlari
- e-Envanter defteri (Nova 2.0): https://blog.zirveyazilim.net/zirve-nova-2-0da-e-envanter-defteri-hazirlama-ve-gonderme-adimlari
- e-Defter kullanım kılavuzu (PDF, 2019): https://blog.zirveyazilim.net/wp-content/uploads/2019/05/e_defter_kullanim_kilavuzu.pdf

Yeni bir soruda işe yarayan yazı bulursan bu listeye ekle.
