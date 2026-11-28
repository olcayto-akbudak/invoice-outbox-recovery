# E-Fatura Kalıcı Gönderim ve Toparlanma

[![Verify](https://github.com/olcayto-akbudak/invoice-outbox-recovery/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/olcayto-akbudak/invoice-outbox-recovery/actions/workflows/ci.yml)

**Depo adı:** `invoice-outbox-recovery` · Python 3.12+ · bağımsız çalışır · dış paket gerekmez.

Sağlayıcı kabulü ile yerel durum kaydı arasında süreç çökerse aynı faturanın ikinci kez oluşmasını önlemek.

## Teknik kapsam

Lease fencing, idempotency, belirsiz sonuç mutabakatı. Bu depo çalıştırılabilir bir mühendislik laboratuvarıdır. Ağ erişimi, özel hesap veya gerçek müşteri verisi gerektirmez. Örneklerde kasıtlı hatalar da bulunur; BLOCK, REVIEW veya false sonucu bazı senaryolarda beklenen davranıştır.

## Hızlı başlangıç

Depo kökünde:

```bash
python -m unittest -v
python app.py demo
python app.py demo --input scenario.json --output custom-report.json
```

`sample-report.json` gerçekten çalıştırılmış örnek çıktıdır. Yeniden çalıştırma sonucu `report.json` olur. Zamanlama ölçümleri hariç sabit seed ve girdiyle tekrarlanabilir. Kurulum için `pip install` gerekmez.

## Mimari ve kararlar

İşlem hattı: Outbox.claim → provider_accept → complete → reconcile.

Temel varsayım: Sağlayıcının tenant ve UUID bazında kalıcı idempotency sağlaması gerekir; yerel mock bu varsayımı uygular.

Alan motoru ve komut satırı `app.py`, kabul senaryosu `scenario.json`, sınır ve hata testleri `test_core.py` içindedir. Yapılandırma veri sözleşmesi [data-contract.md](data-contract.md), ayrıntılı akış [architecture.md](architecture.md), işletim adımları [runbook.md](runbook.md) içinde açıklanır.

## Doğrulama ve değerlendirme

Testler yalnız örneğin çalışmasını kontrol etmez; projenin davranışına özgü kabul ve ret koşullarını sınar. Örnek senaryoda gözlenen sonuçlar [results.md](results.md) içinde kayıtlıdır. CI Python 3.12/3.13, Ubuntu/Windows için tanımlıdır; yerel doğrulama Python 3.12 üzerinde yapılmıştır. GitHub'da ilk push sonrasında CI ayrıca çalışmalıdır.

## Sınırlar ve üretime geçiş

SQLite yazma kilidi yatay ölçeklemeyi sınırlar; gerçek sağlayıcı, sır yönetimi ve bağımsız mutabakat işçisi eklenmelidir.

Bu sürümde otomatik canlı entegrasyon, kullanıcı kimlik doğrulama, izleme altyapısı ve gerçek veriyle performans garantisi yoktur. İş kuralları sentetik kabul senaryolarıyla görünür hale getirilmiştir. Üretime geçmeden örnek sözleşmeyi gerçek alanlarla eşleyin, aşağıdaki deneyleri uygulayın ve sonuçları sürümleyin.

## Zorlaştırma deneyleri

1. İki işçiyle aynı lease sonrasında completion yarışını enjekte edin.
2. Sağlayıcı kabulü sonrası 100 rastgele çökme üretin; provider_documents büyümesini ölçün.
3. Aynı UUID farklı payload durumunu API seviyesinde 409 yanıtına eşleyin.
4. UNKNOWN kayıtları için salt sorgu kullanan ayrı mutabakat işçisi ekleyin.

## GitHub'a taşıma

```bash
git init
git add .
git commit -m "Initial working analysis laboratory"
git branch -M main
git remote add origin https://github.com/olcayto-akbudak/invoice-outbox-recovery.git
git push -u origin main
```

Kendi hesabınıza taşırken `olcayto-akbudak` alanını değiştirin. Hesap bilgisi veya erişim anahtarı kaynak koda koymayın. Çalışan kaynak kod, testler ve teknik belgeler bu depoda yayımlanmıştır.

## Depo yerleşimi

GitHub sürümü dosyaları depo kökünde tutar; `app.py` alan motorunu ve CLI girişini içerir. `test_core.py` doğrudan bu modülü test eder. Belgeler ve örnek veriler aynı kökte yer alır.

## Bağlantı yaşam döngüsü

SQLite transaction context bağlantıyı kendi başına kapatmaz. `sqlite_session` başarıda commit, hatada rollback yapar ve her durumda dosya tanıtıcısını kapatır. Test başlangıcında kapanan bağlantıya erişimin `ProgrammingError` verdiği kontrol edilir; geçici dosyalar Windows üzerinde kilitli kalmaz.

## İlgili çalışmalar

- [Fatura olay kaydı ve replay](https://github.com/olcayto-akbudak/invoice-event-replay)
- [Retry fırtınası simülatörü](https://github.com/olcayto-akbudak/retry-storm-simulator)
- [UBL XML iş kuralı motoru](https://github.com/olcayto-akbudak/ubl-business-rule-engine)
- Not: [e-Fatura entegrasyonunda timeout sonrası tekrar gönderim](https://olcayto-akbudak.github.io/notlar/efatura-timeout-tekrar-gonderim.html)
