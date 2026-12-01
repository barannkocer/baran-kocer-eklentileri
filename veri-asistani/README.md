# Veri Asistanı

Claude Code için Türkçe veri analizi eklentisi. Baran Koçer tarafından hazırlandı.

## Kurulum

Klasörden veya zip dosyasından tek oturumluk deneme:

```bash
claude --plugin-dir ./veri-asistani
```

Marketplace üzerinden kalıcı kurulum:

```bash
claude plugin marketplace add barannkocer/baran-kocer-eklentileri
claude plugin install veri-asistani@baran-kocer-eklentileri
```

## Komutlar

| Komut | Ne yapar? |
|---|---|
| `/veri-asistani:sql-acikla` | Sorguyu satır satır anlatır, riskleri gösterir |
| `/veri-asistani:temizlik-plani` | Veri dosyası için temizlik planı çıkarır |
| `/veri-asistani:kesif-raporu` | Keşifsel veri analizi raporu üretir |
| `/veri-asistani:grafik-sec` | Mesaja uygun grafiği seçer ve kodlar |
| `/veri-asistani:yonetici-ozeti` | Bulguları yönetici özetine çevirir |
| `/veri-asistani:kvkk-kontrol` | Kişisel veri riski arar |
| `/veri-asistani:mulakat-kocu` | Mülakat provası yaptırır |
| `/veri-asistani:readme-yaz` | Proje için Türkçe README yazar |

`analiz-denetcisi` alt ajanı, biten bir analizi yöntem hatalarına karşı denetler.

## Lisans

MIT
