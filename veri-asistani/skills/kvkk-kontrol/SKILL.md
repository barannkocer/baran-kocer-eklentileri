---
name: kvkk-kontrol
description: Veri dosyasında veya kodda kişisel veri riski arar. Kullanıcı veri paylaşmadan, GitHub'a yüklemeden veya yapay zekâ aracına vermeden önce kontrol istediğinde kullan.
argument-hint: [dosya-veya-klasör]
---

Şunu kişisel veri riski açısından kontrol et: $ARGUMENTS

1. Ad, T.C. kimlik numarası, telefon, e-posta, adres, IBAN, plaka gibi doğrudan tanımlayıcıları ara.
2. Sağlık, din, biyometri gibi özel nitelikli verileri ayrıca belirt.
3. Birleşince kişiyi tanımlatabilecek sütunları belirt: doğum tarihi, posta kodu, meslek gibi.
4. Kod ve yapılandırma dosyalarında parola ve API anahtarı ara.
5. Her bulgu için öneri ver: silme, maskeleme, gruplama veya takma ad kullanma.

Rapordaki örnek değerleri maskele, gerçek veriyi tekrar yazma. Sonunda bunun genel bir kontrol olduğunu, hukuki görüş olmadığını belirt.
