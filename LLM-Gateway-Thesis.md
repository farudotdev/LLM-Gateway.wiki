# LLM Ağ Geçidi

Çoklu sağlayıcılı LLM yönlendirme, yönetişim, ölçümleme ve gözlemlenebilirlik için Kurumsal Yapay Zeka Ağ Geçidi.

---

## Problem

Kurumsal uygulamalar giderek artan bir şekilde heterojen bir LLM arka uçları karışımını tüketmektedir: özel bulut API'leri (OpenAI, Anthropic, Azure OpenAI / Vertex sınıfı hizmetler) ve şirket içinde barındırılan açık kaynaklı modeller (ör. llama.cpp, vLLM tarzı çıkarım). Her bir sağlayıcıya doğrudan, uygulama başına entegrasyon şunları yaratır:

- **Satıcıya bağımlılık (Vendor lock-in)** — uygulama koduna gömülü sağlayıcıya özgü SDK'lar, şemalar, kimlik doğrulamaları ve uç noktalar
- **Entegrasyon karmaşıklığı** — her yeni model veya yük devretme (failover) yolu bir uygulama değişikliği haline gelir
- **Kontrolsüz maliyet** — merkezi bir yönlendirme, önbelleğe alma veya bütçe yaptırımı olmayan token ücretli trafik
- **Tutarsız güvenlik** — her istemci doğrudan sağlayıcılarla konuştuğunda uç noktada istem enjeksiyonu (prompt injection), PII sızıntısı ve aracı (agent) araçlarının kötüye kullanımı yönetilemez
- **Opak operasyonlar** — parçalanmış loglar, karşılaştırılamayan metrikler ve güvenilir bir maliyet yansıtma (chargeback) veya denetim izinin olmaması

Geleneksel API ağ geçitleri yetersizdir. Bunlar sabit yol kurallarıyla deterministik, durumsuz (stateless) HTTP/gRPC için optimize edilmiştir. LLM trafiği deterministik değildir, token ile ölçülür, genellikle uzun ömürlüdür (akış/streaming) ve giderek daha fazla aracı tabanlıdır (çok adımlı araç kullanımı, MCP tarzı protokoller). `200 OK` durumu her zaman başarılı veya güvenli bir sonuç anlamına gelmez.

---

## Bu Durum Şunlara Yol Açar

Uygulamalar ve modeller arasında merkezi bir kontrol düzlemi olmadan işletmeler şunlara maruz kalır:

1. **Mimari bağlaşıklık (Architectural coupling)** — ürün ekipleri sağlayıcı seçimini koda gömer; arka uçları değiştirmek veya hibrit hale getirmek tüm sistemde kod değişiklikleri gerektirir
2. **Maliyet parçalanması** — öncü modeller basit görevler için gereğinden fazla kullanılır; şirket içi (on-prem) kapasite boşta bekler; 429/5xx fırtınaları, harcamaları artıran saf (naive) yeniden denemeleri tetikler
3. **Güvenlik ve uyumluluk boşlukları** — DLP/veri maskeleme, kiracı izolasyonu, araç düzeyinde yetkilendirme veya AB Yapay Zeka Yasası, ISO/IEC 42001 ve NIST AI RMF gibi çerçevelerin gerektirdiği değiştirilemez denetim kanıtları için tek bir uygulama noktası yoktur
4. **Operasyonel körlük** — gecikme, token'lar, geri dönüşler (fallbacks) ve hataların ekiplere, kiracılara veya özelliklere atfedilememesi; aracı döngüleri (agent loops), başarılı HTTP yanıtlarının arkasında sessizce bütçeyi tüketebilir
5. **Dengesiz izolasyon** — çok kiracılı ve hibrit (SaaS + şirket içi) dağıtımlar, açık ve kapalı modeller genelinde tutarlı kimlik sınırlarından, kotalardan ve veri yükü politikalarından yoksundur

Bu baskılar stratejik bir altyapı katmanını zorunlu kılar: erişimi, politikayı, yönlendirmeyi, ölçümü ve telemetriyi birleştiren bir **Yapay Zeka Ağ Geçidi**.

---

## Tez

**Kurumsal uygulamalar ile heterojen model sağlayıcıları arasında bir ara yazılım (middleware) olarak yerleştirilen merkezi bir Yapay Zeka Ağ Geçidi, uygulama düzeyinde sağlayıcı farkındalığı gerektirmeden satıcıya bağımlılığı ortadan kaldırır, tek tip güvenlik ve kiracı izolasyonunu uygular ve maliyet ile güvenilirliği sistematik olarak optimize eder.**

Somut olarak, ağ geçidi şunları yapmalıdır:

| İlgi Alanı | Ağ Geçidi Sorumluluğu |
| --- | --- |
| **Soyutlama** | Tek bir standart API sunmak (mümkün olduğunca OpenAI uyumlu); sağlayıcı şemalarına/şemalarından çeviri yapmak |
| **Yönlendirme** | Kapasite, maliyet, sağlık durumu ve politikaya göre arka uçları seçmek (kurallar, kademeli/FrugalGPT tarzı yükseltme, sınıflandırıcı tabanlı RouteLLM tarzı kararlar) |
| **Dayanıklılık** | Hataları sınıflandırmak (401 / 429 / 5xx), devre kesiciler (circuit breakers), anahtar rotasyonu ve maliyet bilinçli geri dönüş (fallback) uygulamak (önce şirket içi, sonra ücretli bulutu tercih et) |
| **Yönetişim** | Kimliğe duyarlı erişim, kiracı kotaları, veri yükü incelemesi (enjeksiyon / PII) ve aracı tabanlı trafik için araç düzeyinde yetkilendirme |
| **Ekonomi** | Token bazlı hız sınırları, hiyerarşik bütçeler, güvenli durumlarda anlamsal önbellek, gerçek zamanlı maliyet atfı |
| **Gözlemlenebilirlik** | APM, oturum tekrar oynatma ve uyumluluk denetimi için tüm trafiği OpenTelemetry GenAI kurallarına göre normalize etmek |

Model seçimi, şema çevirisi, politika ve ölçüm işlemlerini ağ geçidine taşımak, kurumların sağlayıcıları uygulamaları yeniden yazarak değil, konfigürasyon yoluyla eklemesine, kaldırmasına veya yeniden fiyatlandırmasına olanak tanır.

---

## Desteklenen Sağlayıcı Sınıfları

Bu proje, birinci sınıf sağlayıcı adaptörlerini aşağıdaki sınıflarla kapsamlandırmaktadır (depo düzeni ile uyumlu olarak):

| Sınıf | Rol | Proje |
| --- | --- | --- |
| **OpenAI** | Genel (Public) OpenAI uyumlu bulut API'si | `LLMGateway.OpenAI` |
| **Azure OpenAI** | Azure üzerinde kurumsal barındırılan OpenAI modelleri (veri ikameti, özel ağ iletişimi) | `LLMGateway.AzureOpenAI` |
| **Anthropic** | Farklı mesaj/şema semantiklerine sahip tescilli öncü API | `LLMGateway.Anthropic` |
| **Llama.cpp (şirket içi)** | Sıfıra yakın marjinal maliyet ve veri yerelliği için yerel olarak barındırılan açık kaynaklı çıkarım | `LLMGateway.LlamaCpp` |
| **Soyutlamalar** | Sağlayıcılar, yönlendirme ve normalleştirme için ortak sözleşmeler (contracts) | `LLMGateway.Abstractions` |

**Yetenek modeli (mantıksal):**

- **Kapalı / tescilli API'ler** — OpenAI, Azure OpenAI, Anthropic
- **Açık / kendi barındırdığınız çıkarım** — Llama.cpp (ve aynı soyutlamanın arkasındaki gelecekteki uyumlu yerel motorlar)

Aynı soyutlamanın arkasına daha sonra ek bulut veya açık kaynaklı arka uçlar eklenebilir; bunlar ilk tez doğrulaması için gerekli değildir.

---

## Temel Prensipler

1. **Uygulamalar asla bir sağlayıcıya bağlanmaz**  
   İstemciler birleşik bir ağ geçidi API'sini çağırır. Kimlik bilgileri, uç noktalar ve tescilli şemalar ağ geçidinin arkasında kalır.

2. **Yeteneğe ve maliyete duyarlı yönlendirme**  
   Talebin neye ihtiyacı olduğuna göre yönlendirin - en pahalı modele statik bir varsayılan olarak değil. Daha ucuz/daha zayıf kapasiteli modelleri tercih edin; yalnızca kalite veya politika gerektirdiğinde yükseltin. Sağlıklı olduğunda şirket içini (on-prem) tercih edin; ücretli API'lere kasıtlı olarak geri dönün.

3. **Kontrol düzlemi ≠ veri düzlemi**  
   Politika, yönlendirme kuralları, bütçeler ve adaptör kaydı, sıcak yol (hot path) üzerinde ağır bir tamponlama (buffering) veya "akış vergisi" zorlamamalıdır. Uzun süreli akışları çökertmeden yetkilendirme ve ölçümü doğru tutun.

4. **Geçiş noktasında (choke point) güvenlik**  
   Trafik herhangi bir modele (açık veya kapalı) ulaşmadan önce kimliği, kiracı sınırlarını, DLP/veri maskelemeyi ve (aracılar için) araç izin listelerini uygulayın. Önce iç halka hızlı filtreleri; daha ağır kontroller yalnızca risk hak ettiğinde.

5. **Token doğruluk birimidir**  
   Kotalar, hız limitleri ve bütçeler token ve maliyet farkındalığına sahiptir (TPM, giriş vs çıkış), hiyerarşiktir (kiracı → kullanıcı → uygulama) ve sadece RPM bazlı değil, gerçek zamanlı olarak uygulanır.

6. **Gözlemlenebilirlik ve denetim için normalleştirme**  
   Maliyet, kalite ve uyumluluğun tek bir kanıt katmanını paylaşması için her çağrı karşılaştırılabilir OpenTelemetry GenAI sinyalleri yayar (istenen ve kullanılan model, token'lar, süre, araçlar, geri dönüşler).

7. **Harcama ve kötüye kullanımda sistemi kapat (fail closed); erişilebilirlik sorununda yükü devret (fail over)**  
   Bütçe/hız devre kesicileri kontrolden çıkmış aracıları (runaway agents) durdurur. Sağlık durumuna duyarlı yük devretme ve sınıflandırılmış yeniden denemeler, sağlayıcı kesintilerini veya 429 fırtınalarını artırmadan erişilebilirliği korur.

8. **Yapısal olarak çok kiracılı izolasyon**  
   Kiracı kimliği yetkilendirme, kotalar, önbellek anahtarları ve yapay nesne (artifact) erişimine dahil olur, böylece anlamsal önbellek isabetleri (semantic cache hits) ve paylaşılan uç noktalar kiracılar arasında sızıntı yapamaz.

---

## Hedeflenmeyenler (Non-Goals)

Aşağıdakiler bu tez ve ilk ağ geçidi için açıkça **kapsam dışıdır**:

- **Eğitim veya ince ayar (fine-tuning) platformları** — ürün yüzeyi olarak model eğitimi, LoRA yönetim arayüzü veya ağırlık ardışık düzenleri (weight pipelines) yoktur
- **Tam bir hizmet ağı (service mesh) olmak** — tüm mikro hizmetler için genel bir doğu-batı L7 ağı (mesh) değildir; odak noktası, ağ geçidi üzerinden geçen yapay zeka kuzey-güney (ve aracı araç) trafiğidir
- **Çıkarım motorlarını değiştirmek** — ağ geçidi vLLM/TensorRT-LLM/llama.cpp iç işleyişlerini uygulamaz; onların önünde yer alır
- **Model kalitesini garanti etmek** — yönlendirme ve güvenlik bariyerleri (guardrails) risk ve maliyeti azaltır; halüsinasyonu ortadan kaldırmayı iddia etmezler
- **Her bir API tuhaflığı için sağlayıcıya özgü özellik eşitliği (parity)** — ortak tamamlama/sohbet/araç yüzeyini normalize eder; yalnızca satıcıya özgü egzotik API'ler talep edilene kadar desteksiz kalabilir
- **Eksiksiz bir MCP sunucu ekosistemi oluşturmak** — protokol farkındalıklı politika zaman içinde desteklenebilir; rastgele üçüncü taraf MCP kataloglarını barındırmak bir hedef değildir
- **Düşük benzerlik eşiklerinde evrensel anlamsal önbellek doğruluğu** — "halüsinasyonlu önbellek" isabeti riski taşıyan agresif önbellekleme reddedilir ve muhafazakar, kiracı kapsamlı eşikler tercih edilir
- **Çoklu bulut kontrol düzlemi ürünleştirmesi** (AIBrix ölçeğinde GPU zamanlayıcıları, ILP donanım yerleşimi) — donanım farkındalıklı yönlendirme daha sonra sağlık/gecikme sinyalleri ile bilgilendirilebilir; tam küme GPU işletim sistemi kapsam dışıdır
- **Hukuki tavsiye veya otomatik yasal sertifikasyon** — telemetri ve denetim günlükleri uyumluluk kanıtlarını destekler; ağ geçidi, yasal inceleme veya onaylanmış kuruluş değerlendirmesinin yerine geçmez

---

## Çıkarım

Eğer tez geçerliliğini korursa, sürdürülebilir kurumsal LLM benimsemesi **politikaya dayalı, sağlayıcıdan bağımsız (provider-agnostic) ve tamamen gözlemlenebilir bir Yapay Zeka Ağ Geçidi** gerektirir. Bu olmadan, hibrit çoklu model stratejileri kilitli, pahalı, güvensiz ve büyük ölçekte denetlenemez (unauditable) olarak kalır.