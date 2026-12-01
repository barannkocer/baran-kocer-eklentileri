---
name: temizlik-plani
description: Bir veri dosyasını inceleyip önem sırasına göre veri temizleme planı çıkarır. Kullanıcı CSV, Excel veya Parquet dosyasını temizlemek istediğinde kullan.
argument-hint: [dosya-yolu]
---

Şu veri dosyası için temizlik planı çıkar: $ARGUMENTS

1. Dosyayı oku. Boyutu, sütunları, tipleri, eksik değer oranlarını ve tekrarlı satırları Python ile çıkar. Dosya büyükse örnekle ve bunu belirt.
2. Sorunları bul: yanlış tip, tutarsız kategori yazımı, aralık dışı değer, tarih biçimi karışıklığı, sayıya dönmüş kimlik sütunları.
3. Sorunları etkisine göre yüksek, orta, düşük diye sırala.
4. Her sorun için neden önemli olduğunu ve önerilen çözümü yaz. Eksik değerde silme ya da doldurma kararını gerekçelendir.
5. Kullanıcı onaylamadan dosyayı değiştirme. Onay gelirse orijinali korur, sonucu yeni bir dosyaya yazar.

Kişisel veri görürsen uyar ve örnek çıktılarda bu değerleri gösterme.
