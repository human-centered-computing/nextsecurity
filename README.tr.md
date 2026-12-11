[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextSecurity

**Human-Centered Computing (HCC) için bağımsız test, kalite doğrulama ve siber güvenlik çalışma alanı.**

## NextSecurity nedir?

NextSecurity, tüm HCC projelerine hizmet veren NextLife'ın bağımsız doğrulama ve güvenlik modülüdür. NextDeveloper tarafından görevlendirilen test ve güvenlik uzmanlarının esas çalışma alanıdır. İnsan, yapay zekâ ve hibrit aktörler burada yetkilendirilmiş işlevsel, entegrasyon, regresyon, performans, erişilebilirlik ve güvenlik değerlendirmeleri yürütür. Amaç yalnızca test sayısını artırmak değil; insanları, haklarını, verilerini ve sistem güvenilirliğini korumaktır.

**Durum: özel kuruluş dokümantasyonu çalışma alanı.** Çalışan servis, tarama otomasyonu, üretim erişimi, uygulanan otomatik geçitler veya doğrulanmış proje güvenliği iddia edilmez.

## Standartlar ve proje yapısı

- Her proje için sabit proje/modül kimliğiyle adlandırılmış ayrı kök klasör kullanılır. Yetkili değerlendirme başladığında klasörü oluşturup burada kaydedin; sonraki incelemelerde aynı klasörü kullanın.
- [Proje değerlendirme şablonu](templates/ASSESSMENT.md) ve [doğrulama standartları](STANDARDS.md) kullanılır. Kök README tanım, standartlar ve proje gezinmesi içindir; proje kayıtları tek raporda birleştirilmez.
- Planlar, onaylı test sınırları, hassas olmayan kanıt referansları, bulgular, düzeltme durumu ve test edilen kesin sürümler kaydedilir. Hassas kanıt yalnızca ayrıca onaylanmış kısıtlı kanalda tutulur; olağan Git geçmişine yazılmaz.
- Çalıştırılabilir testler, düzeltmeler ve ürüne özgü yapılandırma ürünün bağımsız deposundadır. NextSecurity ürün kodunun kopyaları yerine test edilen kesin çıktılara ve sonuçlara bağlantı verir.
- NextRoadmap analiz ve planları, NextDeveloper koordinasyon ve görevleri yönetir. NextSecurity yetkili test ve güvenlik değerlendirmelerini yürütür. NextAudit bağımsız kanıt ve çıkar çatışması incelemesi yapar. NextLog operasyon olaylarını, NextMonitor hizmet sağlığını, NextResult gerçek insan faydasını değerlendirir. Karar yetkisi insan onaylayıcılardadır.

## İş akışı

HCC standartları ve ilgili NextRoadmap proje analizi okunur. Test varlıkları, yetkiler, veri kısıtları, bağımsız inceleyici, başlangıç ölçümleri, kabul kontrolleri ve riskler tanımlanır. Yalnızca yetkilendirmeden sonra yürütülür. Kesin çıktı sürümleri, araçlar, sonuçlar, kısıtlar, bulgular ve düzeltmeler kaydedilir. NextAudit'e kanıt sağlanır; çözülmemiş kritik hak veya güvenlik riskleri onayı engeller. Öz onay veya yapay zekâ incelemesi sonrası otomatik yayın yoktur.

## Proje çalışma alanları

Henüz proje değerlendirmesi başlamamıştır. Yetkili çalışmalar şablona göre ayrı proje klasörleri oluşturacaktır.

## Ortak politika

[HCC güvenlik politikası](https://github.com/human-centered-computing/.github/blob/main/SECURITY.md) · [Mühendislik standartları](https://github.com/human-centered-computing/.github/blob/main/ENGINEERING-STANDARDS.md) · [NextRoadmap](https://github.com/human-centered-computing/nextroadmap) · [NextDeveloper](https://github.com/human-centered-computing/nextdeveloper).

İngilizce esas sürümdür. Gelecekte açık yayınlanacak yazılımlar HCC'nin çıktıya özel lisans incelemesine ve kuruluşun kendi yazılımı için AGPL-3.0 varsayılanına tabidir. Bu özel kuruluş dokümantasyonu yayın veya lisans hakkı verme iddiası taşımaz.
