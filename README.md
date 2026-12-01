# Baran Koçer eklentileri

Claude Code için Türkçe veri eklentileri. Baran Koçer tarafından hazırlandı.

## Veri Asistanı

SQL açıklama, veri temizleme, keşif raporu, mülakat provası ve KVKK kontrolü için 8 hazır komut ve bir analiz denetçisi. Ayrıntı `veri-asistani/README.md` dosyasında.

Kalıcı kurulum:

```bash
claude plugin marketplace add barannkocer/baran-kocer-eklentileri
claude plugin install veri-asistani@baran-kocer-eklentileri
```

Tek oturumluk deneme:

```bash
claude --plugin-dir ./veri-asistani
```

## Lisans

MIT
