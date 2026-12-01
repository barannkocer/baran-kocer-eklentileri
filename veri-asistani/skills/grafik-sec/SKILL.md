---
name: grafik-sec
description: Gösterilmek istenen mesaja uygun grafik türünü önerir ve kodunu yazar. Kullanıcı hangi grafiği kullanacağını sorduğunda veya grafiğini iyileştirmek istediğinde kullan.
argument-hint: [mesaj]
---

Şu mesaj için en uygun grafiği seç: $ARGUMENTS

1. Grafiğin tek cümlelik mesajını yaz. Mesaj belirsizse kullanıcıya sor.
2. Veri yapısına göre grafik türünü seç, neden seçtiğini ve neyi seçmediğini söyle.
3. Grafiği matplotlib ile kodla.

Kurallar:

- Başlık konuyu değil bulguyu söylesin.
- Çift eksen, 3B ve gökkuşağı renk skalası kullanma.
- Çubukları sıfırdan başlat ve sırala.
- Az seri varsa açıklama kutusu yerine doğrudan etiket kullan.
- Türkçe karakterlerin düzgün göründüğünden emin ol.
