---
name: sql-acikla
description: SQL sorgusunu satır satır Türkçe açıklar ve olası hataları gösterir. Kullanıcı bir sorguyu anlamak istediğinde veya SQL hatasını sorduğunda kullan.
argument-hint: [sorgu]
---

Şu SQL sorgusunu Türkçe açıkla: $ARGUMENTS

Sorgu verilmediyse kullanıcıdan iste veya projedeki .sql dosyalarına bak.

Şu sırayı izle:

1. Sorgunun ne yaptığını tek cümleyle söyle.
2. Sorguyu yazıldığı sırayla değil, veritabanının çalıştırdığı sırayla anlat: FROM, JOIN, WHERE, GROUP BY, HAVING, SELECT, ORDER BY, LIMIT.
3. Yanlış sonuç üretebilecek durumları kontrol et: JOIN'in satır çoğaltması, NULL değerler, tekrarlı kayıtlar, WHERE ile HAVING karışıklığı.
4. Daha basit bir yazım varsa göster, yoksa bunu söyle.

Terimleri ilk geçtikleri yerde parantez içinde Türkçe açıkla. Sorguda olmayan tablo veya sütun varsayma.
