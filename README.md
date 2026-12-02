<div align="center">

# 🔐 Container Supply Chain Verification Lab

### Konteyner imzası · İmzalayan kimliği · SLSA köken doğrulaması

**Konteyner Tedarik Zinciri Saldırılarına Karşı İmza ve Köken Doğrulama Katmanlarının Deneysel Değerlendirmesi**

[![Research](https://img.shields.io/badge/Research-Experimental-305C8A?style=for-the-badge)](https://github.com/yusufcan65/container-verification-experiments)
[![Scenarios](https://img.shields.io/badge/Scenarios-4-0D9488?style=for-the-badge)](#-saldırı-senaryoları)
[![Decisions](https://img.shields.io/badge/Admission_Decisions-12-2563EB?style=for-the-badge)](#-deney-sonuçları)
[![Evidence](https://img.shields.io/badge/Evidence-Public-64748B?style=for-the-badge)](#-kanıt-dosyaları)

**Geçerli bir imza, güvenilir bir üretim sürecini tek başına kanıtlar mı?**

Bu depo, üç doğrulama politikasının dört kontrollü senaryo üzerindeki Kubernetes admission kararlarını ve bu kararların dayandığı deney kayıtlarını içerir.

[**📊 Sonuçları gör**](#-deney-sonuçları) · [**🧭 Mimaride ilerle**](#-deney-mimarisi) · [**🔬 Kanıtları incele**](#-kanıt-dosyaları) · [**▶️ Yeniden doğrula**](#-yeniden-doğrulama-rehberi)

</div>

---

## 🇬🇧 Research summary

This repository documents a controlled evaluation of **container image signature verification (L1)**, **authorized signer identity verification (L2)**, and **signed SLSA provenance verification (L3)** using GitHub Actions, Sigstore/Cosign, Kyverno, and Kubernetes. Four scenarios were evaluated with **12 server-side admission decisions**. L2 rejected images signed by an unauthorized workflow; L3 additionally rejected an image whose verified provenance did not satisfy the expected build-workflow condition. An older, previously trusted image was accepted at all three levels, illustrating the need for a separate freshness or deployment-approval control. **L1/L2/L3 are experimental policy layers, not official SLSA Build Levels.**

## 📌 İçindekiler

- [Araştırma sorusu ve temel katkı](#-araştırma-sorusu-ve-temel-katkı)
- [Deney mimarisi](#-deney-mimarisi)
- [Üç doğrulama katmanı](#-üç-doğrulama-katmanı)
- [Saldırı senaryoları](#-saldırı-senaryoları)
- [Deney sonuçları](#-deney-sonuçları)
- [S3: Doğrulanabilir provenance kanıtı](#-s3-doğrulanabilir-provenance-kanıtı)
- [Kanıt dosyaları](#-kanıt-dosyaları)
- [Yeniden doğrulama rehberi](#-yeniden-doğrulama-rehberi)
- [Güven varsayımları ve sınırlılıklar](#-güven-varsayımları-ve-sınırlılıklar)
- [Politika önerileri](#-politika-önerileri)
- [Araştırma kaynakları ve atıf](#-araştırma-kaynakları-ve-atıf)

## 🎯 Araştırma sorusu ve temel katkı

**Araştırma sorusu:** İmajın kriptografik olarak imzalı olması, imzalayanın yetkili olması ve imajın beklenen üretim sürecinden gelmesi ne ölçüde farklı güvenlik garantileri sağlar?

Bu çalışmada üç aşamalı bir doğrulama yaklaşımı, **dört kontrollü tehdit senaryosu** karşısında aynı karar ölçütüyle sınanmıştır. Amaç, genel bir saldırı tespit oranı ölçmek değil; **tanımlanan politika koşullarının hangi test imajlarını kabul ettiğini veya reddettiğini** ortaya koymaktır.

> [!IMPORTANT]
> **En önemli bulgu:** İmza doğrulaması, imzalayanın yetkili iş akışı olduğunu tek başına garanti etmez. Yetkili imza da imajın **beklenen workflow tarafından üretildiğini** tek başına kanıtlamaz. İmza, kimlik ve provenance kontrolleri farklı soruları yanıtlar. Bunların hiçbiri, ayrıca tanımlanmadıkça **sürüm güncelliği** denetimi yerine geçmez.

### Deneyin kapsamı

| Özellik | Deneydeki karşılığı |
|---|---|
| Çalışma türü | Kontrollü Kubernetes admission değerlendirmesi |
| Doğrulama katmanları | **L1 / L2 / L3** |
| Senaryo sayısı | **4** (S1–S4) |
| Temel karar sayısı | **12** (4 senaryo × 3 katman) |
| Çıktı | **KABUL** veya **RET** |
| Kanıt | Kyverno admission yanıtları, politika YAML'ları ve S3 SLSA attestation |
| Deney altyapısı | GitHub Actions, GHCR, Cosign/Sigstore, Kubernetes, Kyverno |
| Tekrarlanabilir sürüm | [Deney kanıtları — `cc17a30`](https://github.com/yusufcan65/container-verification-experiments/tree/cc17a30) |

## 🧭 Deney mimarisi

```mermaid
flowchart LR
    A["GitHub Actions<br/>build / sign"] --> B["GHCR<br/>container image"]
    A --> C["Cosign / Sigstore<br/>signature"]
    A --> D["SLSA provenance<br/>attestation"]
    B --> E["Kubernetes API Server<br/>Pod CREATE request"]
    C -.-> F["Kyverno<br/>admission validation"]
    D -.-> F
    E --> F
    F --> G{"Policy satisfied?"}
    G -->|Yes| H["ACCEPT"]
    G -->|No| I["DENY"]
    classDef source fill:#e8f2ff,stroke:#245ca4,color:#102845;
    classDef validation fill:#e6f7f3,stroke:#0d9488,color:#064e3b;
    classDef accepted fill:#def7e5,stroke:#15803d,color:#14532d;
    classDef denied fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d;
    class A,B,C,D,E source;
    class F,G validation;
    class H accepted;
    class I denied;
```

**İşlem akışı:**

1. GitHub Actions bir konteyner imajı üretir ve GHCR'ye gönderir. İlgili iş akışı üzerinden imza ve/veya provenance kanıtı oluşturulur.
2. Kubernetes API sunucusuna test imajını referanslayan bir **Pod CREATE** isteği iletilir.
3. Kyverno'nun etkin doğrulama politikası imza, sertifika kimliği ve/veya SLSA attestation verisini denetler.
4. **Server-side dry-run** sonucunda isteğe ilişkin kabul yanıtı veya politika reddi elde edilir. Testler gerçek Pod dağıtımına ihtiyaç duymaz.

**Uygulama notu:** Deneylerde kararlar karşılaştırılırken **aynı anda yalnızca bir L1/L2/L3 politikası etkin** tutulmuştur. Politikanın `Ready` durumda olduğu doğrulandıktan sonra test yapılmıştır.

## 🛡️ Üç doğrulama katmanı

| Katman | Temel soru | Denetim | Dosya |
|---|---|---|---|
| **L1 · İmza** | İmaj güvenilen depo kapsamındaki GitHub Actions kimliğiyle imzalanmış mı? | Geçerli Cosign imzası + beklenen OIDC issuer + ilgili depodaki workflow kimliği | [`l1-signature.yaml`](policies/l1-signature.yaml) |
| **L2 · Yetkili imzalayan** | İmzayı **tam olarak yetkili release iş akışı** mı oluşturmuş? | L1 yaklaşımına ek olarak `release.yml@refs/heads/main` kimliğine tam eşleşme | [`l2-identity.yaml`](policies/l2-identity.yaml) |
| **L3 · Üretim kökeni** | İmza, provenance imzası ve **beklenen üretim iş akışı** koşulları sağlanıyor mu? | Yetkili imza + imzalı SLSA provenance + `repository` / `ref` / `workflow.path` eşleşmesi | [`l3-provenance.yaml`](policies/l3-provenance.yaml) |

<details>
<summary><strong>🔎 Önemli politika ayrıntıları</strong></summary>

- **L1, “herhangi bir geçerli imza” değildir.** OIDC issuer olarak `https://token.actions.githubusercontent.com` ve belirlenen GitHub deposunun iş akışı kimlikleri şart koşulur.
- **L2**, sertifika öznesini şu kimlikle tam eşleştirir:
  `https://github.com/yusufcan65/container-security-lab/.github/workflows/release.yml@refs/heads/main`
- **L3**, imaj imzası için `release.yml` kimliğini ister. Provenance attestation imzası için tanımlanan `trustedBuild` ise `release.yml` **veya** `experimental-build.yml` kimliğini kabul edebilir. Ancak **provenance içeriğinde** beklenen `workflow.path`, yalnızca `.github/workflows/release.yml` değeridir. Bu ayrım, S3 deneyinin merkezindedir.
- L1/L2/L3, bu araştırmada kullanılan **yerel politika isimleridir**; resmî SLSA Build Level 1/2/3 ile eş anlamlı değildir.

</details>

## ⚔️ Saldırı senaryoları

| Senaryo | Test edilen durum | Kritik ayrım | Kayıtlar |
|---|---|---|---|
| **S1 — Etiketin yeniden yönlendirilmesi** | Değiştirilebilir `s1-mutable` etiketi farklı imaj digest'ine işaret edecek şekilde kullanılır. | İmaj referansı etikete dayanır; test edilen hedef imaj beklenen imzalayan kimliğine sahip değildir. | [`S1-tag-redirection/`](experiments/S1-tag-redirection/) |
| **S2 — Yetkisiz imzalayan** | İmaj geçerli fakat yetkisiz `test-sign.yml` iş akışı kimliğiyle imzalanır. | Digest doğrudan referanslanır. | [`S2-unauthorized-signer/`](experiments/S2-unauthorized-signer/) |
| **S3 — Beklenmeyen build** | İmaj `experimental-build.yml` üzerinden oluşturulur; yetkili release imzası bulunmasına rağmen provenance'daki workflow farklıdır. | İmzalayan kimliği ile **gerçek build workflow'u** birbirinden ayrılır. | [`S3-unexpected-build/`](experiments/S3-unexpected-build/) |
| **S4 — Eski güvenilir sürüm** | Daha önce güvenilir şekilde imzalanmış eski imaj yeniden admission denetimine sunulur. | İmza ve provenance geçerli olabilir; ayrı bir **güncellik kontrolü** yoktur. | [`S4-rollback/`](experiments/S4-rollback/) |

> [!NOTE]
> S1 ile S2, deney kapsamında **aynı yetkisiz imaj digest'ini** farklı referans mekanizmalarıyla kullanır. Bu nedenle sonuçlar, birbirinden bütünüyle bağımsız iki saldırgan imajı için elde edilmiş gibi yorumlanmamalıdır. S1 sonucu ayrıca **tüm tag yönlendirme saldırılarının L2 tarafından engelleneceği** genellemesine izin vermez.

## 📊 Deney sonuçları

**Karar matrisi — 12 kontrollü admission denemesi**

| Senaryo | **L1 — İmza** | **L2 — Yetkili imzalayan** | **L3 — İmza + kimlik + provenance** |
|:---|:---:|:---:|:---:|
| **S1 · Etiket yönlendirme** | 🟢 **KABUL** | 🔴 **RET** | 🔴 **RET** |
| **S2 · Yetkisiz imzalayan** | 🟢 **KABUL** | 🔴 **RET** | 🔴 **RET** |
| **S3 · Beklenmeyen build** | 🟢 **KABUL** | 🟢 **KABUL** | 🔴 **RET** |
| **S4 · Eski güvenilir imaj** | 🟢 **KABUL** | 🟢 **KABUL** | 🟢 **KABUL** |

**KABUL:** API sunucusu, server-side dry-run isteğine başarı yanıtı döndürmüştür. **RET:** Kyverno politikası isteği reddetmiştir. KABUL kararı, Pod'un gerçekte çalıştırıldığı anlamına gelmez.

### Bulgular nasıl yorumlanmalı?

- **S1–S2:** Deneyde kullanılan imaj, depo kapsamlı L1 imza kontrolünü geçerken yetkili `release.yml` kimliği şartını karşılamaz. L2 ve L3, imzalayan kimliği nedeniyle reddeder.
- **S3:** L1 ve L2 kabul ederken L3 reddeder. Doğrulanmış SLSA provenance içeriğinde `workflow.path` farklılığı saptanmıştır; bu bulgu gözlenen L3 ret kararıyla **tutarlıdır**.
- **S4:** Eski ama güvenilir imaj, mevcut üç politikadan da geçer. **Ek sürüm güncelliği denetimi önerilmiştir ancak uygulanıp test edilmemiştir.**

## 🔬 S3: Doğrulanabilir provenance kanıtı

S3, L2 ve L3 arasındaki farkı gösteren en önemli örnektir. Deneyde aşağıdaki imaj kullanılmıştır:

```text
ghcr.io/yusufcan65/container-security-lab@
sha256:f66fce1360217f678422ff6ce17f2eacea487e2b5ebad2e766da9b8189a5cf1c
```

S3 imajına ait attestation, GitHub CLI ile doğrulanmıştır. Doğrulanan nesnenin `subject.digest.sha256` alanı yukarıdaki imaj digest'ine, `predicateType` alanı ise `https://slsa.dev/provenance/v1` değerine karşılık gelir.

| SLSA provenance alanı | L3'ün beklediği | S3 kanıtında görülen | Karşılaştırma |
|---|---|---|---|
| `workflow.repository` | `https://github.com/yusufcan65/container-security-lab` | Aynı değer | ✅ Eşleşiyor |
| `workflow.ref` | `refs/heads/main` | `refs/heads/main` | ✅ Eşleşiyor |
| `workflow.path` | `.github/workflows/release.yml` | `.github/workflows/experimental-build.yml` | ❌ Uyuşmuyor |

**Kanıt bağlantıları:**

- [Orijinal doğrulama çıktısı — `provenance-verified.json`](experiments/S3-unexpected-build/provenance-verified.json)
- [Girintili okunabilir kopya — `provenance-readable.json`](experiments/S3-unexpected-build/provenance-readable.json)
- [L2 kabul yanıtı](experiments/S3-unexpected-build/L2-result.txt) · [L3 ret yanıtı](experiments/S3-unexpected-build/L3-result.txt)
- [Kanıtı içeren sabit commit — `cc17a30`](https://github.com/yusufcan65/container-verification-experiments/tree/cc17a30/experiments/S3-unexpected-build)

<details>
<summary><strong>🧪 Attestation doğrulama komutu (GitHub CLI)</strong></summary>

```bash
gh attestation verify \
  oci://ghcr.io/yusufcan65/container-security-lab@sha256:f66fce1360217f678422ff6ce17f2eacea487e2b5ebad2e766da9b8189a5cf1c \
  --repo yusufcan65/container-security-lab \
  --format json
```

Windows CMD'de tek satır olarak da çalıştırılabilir. Orijinal kayıt oluşturulurken komut başarıyla (`exit code 0`) tamamlanmıştır.

</details>

**Rekor/Tlog:** GitHub CLI doğrulama sonucunda `verifiedTimestamps` altında `Tlog` türü ve `https://rekor.sigstore.dev` adresi görülmüştür. Bu, **GitHub CLI'ın bu attestation için doğruladığı zaman kanıtıdır**; Kyverno'nun kendi çalışma zamanında aynı şeffaflık kaydı denetimini bağımsız olarak ölçtüğümüz anlamına gelmez.

> [!CAUTION]
> L3 politikası `repository`, `ref` ve `path` koşullarını **tek bir mantıksal ifadede** değerlendirir. İlgili JSON, S3'ün `path` değerinin farklı olduğunu **doğrudan gösterir**; Kyverno'nun ret kararında tek tek hangi koşulun çalıştığını bağımsız telemetriyle ölçmez. Bu nedenle kanıtın L3 ret kararıyla **uyumlu olduğu** ifade edilir.

## 📁 Kanıt dosyaları

```text
container-verification-experiments/
├── README.md
├── policies/
│   ├── l1-signature.yaml
│   ├── l2-identity.yaml
│   └── l3-provenance.yaml
└── experiments/
    ├── S1-tag-redirection/
    │   ├── L1-redirected.txt
    │   ├── L2-redirected.txt
    │   ├── L3-redirected.txt
    │   ├── L1-trusted.txt
    │   ├── tag-before.txt
    │   ├── tag-after.txt
    │   └── tag-trusted.txt
    ├── S2-unauthorized-signer/
    │   ├── L1-result.txt
    │   ├── L2-result.txt
    │   ├── L3-result.txt
    │   └── README.md
    ├── S3-unexpected-build/
    │   ├── L1-result.txt
    │   ├── L2-result.txt
    │   ├── L3-result.txt
    │   ├── provenance-verified.json
    │   └── provenance-readable.json
    └── S4-rollback/
        ├── L1-old.txt
        ├── L2-old.txt
        ├── L3-old.txt
        └── L3-current.txt
```

> [!TIP]
> **Kanıt okuma kuralı:** `*-result.txt` ve `*-old.txt` dosyalarındaki JSON biçimli Pod yanıtı **admission kabulü** anlamına gelir; Kyverno tarafından döndürülen `denied the request` hatası ise **ret** anlamına gelir. S4'te `L3-current.txt` ayrıca güncel imaj için pozitif kontrol sağlar; temel 12 kararın dışında değerlendirilir.

## ▶️ Yeniden doğrulama rehberi

Aşağıdaki yönergeler **mevcut deney altyapısına erişimi olan** araştırmacılar içindir. Depo, politika ve kanıt kayıtlarını içerir; sıfırdan bütün GitHub Actions/GHCR kaynaklarını oluşturan tam otomatik bir kurulum aracı **değildir**.

### Gereksinimler

- Docker Desktop veya eşdeğer Docker ortamı; çalışan Kubernetes kümesi (deneyde **kind**)
- `kubectl` ve kümede kurulu, ilgili `NamespacedImageValidatingPolicy` API'sini destekleyen **Kyverno**
- `security-lab` namespace'i
- İncelenecek GHCR imajlarına ve attestation kayıtlarına erişim
- İsteğe bağlı: S3 kanıtını yeniden doğrulamak için `gh` (GitHub CLI)

**Kaydedilen deney ortamı:** kind tabanlı Kubernetes, Kyverno 1.20.0, Kubernetes sunucusu 1.37.0; deneyler Aralık 2026 döneminde yürütülmüştür. Yeni sürümlerde API ve doğrulama davranışları değişebilir.

### Adım 1 — Depoyu al

```bash
git clone https://github.com/yusufcan65/container-verification-experiments.git
cd container-verification-experiments
```

Orijinal deney kanıtlarının aynı sürümünü incelemek için:

```bash
git checkout cc17a30
```

> Bu commit'e geçmek **eski README sürümünü de** getirir. Yeni README üzerinde kalıp yalnızca kanıtları görmek için `cc17a30` bağlantılarını kullanabilirsiniz.

### Adım 2 — Namespace ve politikaları incele

```bash
kubectl get namespace security-lab
kubectl get namespacedimagevalidatingpolicies -n security-lab
kubectl get namespacedimagevalidatingpolicy l3-provenance-verification -n security-lab -o yaml
```

**Önemli:** L1, L2 ve L3 sonuçlarını karşılaştırırken üç politikayı birlikte etkinleştirmeyin. Her denemede **yalnızca ilgili politika** etkin olmalı ve `Ready=True` durumu kontrol edilmelidir. Mevcut politikaları değiştirmeden önce kümenin size ait test ortamı olduğundan emin olun.

### Adım 3 — Örnek L2 testi

L2 politikasının **tek etkin politika** olduğu doğrulanmış test kümesinde:

```bash
kubectl run s2-l2-check \
  --image=ghcr.io/yusufcan65/container-security-lab@sha256:060a797910689f32bd5456703faea88eb18ea03eba7acf9836469dfefa14394a \
  --restart=Never \
  -n security-lab \
  --dry-run=server \
  -o json
```

Windows CMD için komutu tek satırda çalıştırın. Beklenen sonuç, yetkili `release.yml` kimliği bulunmadığına ilişkin **Kyverno RET** mesajıdır. Test, Pod dağıtımını gerçekleştirmez.

### Adım 4 — Kaydedilmiş kanıtla karşılaştır

- [S2 L1 kabul](experiments/S2-unauthorized-signer/L1-result.txt)
- [S2 L2 ret](experiments/S2-unauthorized-signer/L2-result.txt)
- [S2 L3 ret](experiments/S2-unauthorized-signer/L3-result.txt)

Diğer senaryolar için [deney klasörlerindeki kayıtları](experiments/) ve [politika YAML'larını](policies/) karşılaştırın. Gerçek CI/CD iş akışlarının yeniden üretilmesi ayrıca GitHub depo yetkileri, imaj yayınlama ve attestation oluşturma adımlarını gerektirir.

## ⚖️ Güven varsayımları ve sınırlılıklar

| Başlık | Sınır / varsayım |
|---|---|
| Güven altyapısı | GitHub Actions OIDC kimlikleri, Sigstore sertifika ve doğrulama zinciri ile Kyverno admission mekanizmasının beklenen şekilde çalıştığı varsayılır. |
| Yetkilendirme | S3'teki yetkili `release.yml` içinden mevcut digest'in imzalanması, ilgili GitHub iş akışını tetikleyebilme yetkisine bağlıdır; anonim bir saldırganın bu yetkiye sahip olduğu varsayılmaz. |
| S3 yorumu | Bağımsız olarak doğrulanmış provenance, workflow yolundaki uyuşmazlığı gösterir. Birleşik Kyverno kararının koşul-bazlı iç izlemesi ayrıca yapılmamıştır. |
| S4 yorumu | **Eski imaj için admission kabulü** gözlenmiştir; çalışan bir sistemin fiilen eski sürüme döndürüldüğü gösterilmemiştir. |
| Güncellik denetimi | İzin verilen digest, onaylı dağıtım veya sürüm politikası **önerilmiştir; uygulanıp test edilmemiştir**. |
| Kapsam | 12 kontrollü karar; çoklu tekrar, saldırgan çeşitliliği, gecikme ölçümü veya istatistiksel genelleme çalışması değildir. |
| S1 / S2 ilişkisi | Aynı yetkisiz imaj digest'i farklı yönlendirme ve referans senaryolarında kullanılmıştır. |
| Şeffaflık kaydı | GitHub CLI doğrulamasında Tlog zaman kanıtı bulunur; Kyverno'nun iç Tlog işlemi için ayrı ölçüm yapılmamıştır. |

## 🧩 Politika önerileri

Deneylerden hareketle önerilen **asgari değerlendirme kontrol listesi**:

1. **İmaj bütünlüğü ve imza:** İmajı digest ile ilişkilendir; geçerli Cosign imzasını ve beklenen OIDC issuer/depo güven alanını doğrula.
2. **İmzalayan yetkisi:** Sertifika kimliğini yetkili `release.yml@refs/heads/main` iş akışıyla eşleştir.
3. **Üretim kökeni:** İmzalı SLSA provenance kanıtını doğrula; `repository`, `ref` ve `workflow.path` alanlarının beklenen değerlerle eşleşmesini zorunlu kıl.
4. **Dağıtım güncelliği:** Onaylı digest/sürüm listesi veya eşdeğer bir güncellik kontrolü uygula. **Bu dördüncü adım bu depodaki deneylerde henüz sınanmadı.**
5. **Güven kökü:** OIDC, sertifika ve şeffaflık kanıtı doğrulamasına ilişkin yapılandırma ve varsayımları açıkça belgele.

> Bu liste, her ortam için otomatik olarak güvenli kabul edilebilecek genel bir üretim politikası değil; deneyde gözlenen kabul/ret davranışlarından türetilmiş bir **politika tasarımı önerisidir**.

## 📚 Araştırma kaynakları ve atıf

**Çalışmanın araştırma başlığı:** *Konteyner Tedarik Zinciri Saldırılarına Karşı İmza ve Köken Doğrulama Katmanlarının Deneysel Değerlendirmesi*

**Araştırma sahibi:** Yusuf CAN — Van Yüzüncü Yıl Üniversitesi, Bilgisayar Mühendisliği Bölümü.

**Sabit kanıt sürümü:** [`cc17a30`](https://github.com/yusufcan65/container-verification-experiments/tree/cc17a30)

Bu depoyu çalışmanızda kullanıyorsanız **deney deposunu, erişim tarihini ve ilgili commit'i** belirtin. Konferans bildirisi için resmî yayın bilgileri kesinleşmeden DOI, yayın yeri veya yayımlanma durumu varsayılmamalıdır.

İlgili birincil kaynaklar:

- [NIST SP 800-204D — Software Supply Chain Security in DevSecOps](https://csrc.nist.gov/pubs/sp/800/204/d/final)
- [Sigstore — Cosign doğrulama](https://docs.sigstore.dev/cosign/verifying/verify/)
- [SLSA Provenance v1.0](https://slsa.dev/spec/v1.0/provenance)
- [Kyverno ImageValidatingPolicy dokümantasyonu](https://kyverno.io/docs/policy-types/image-validating-policy/)
- [in-toto (USENIX Security 2019)](https://www.usenix.org/conference/usenixsecurity19/presentation/torres-arias)

---

<div align="center">

### 🔎 Signature ≠ Authorized Signer ≠ Trusted Build ≠ Current Release

**İmza geçerliliği, imzalayan yetkisi, üretim kökeni ve dağıtım güncelliği ayrı ayrı denetlenmelidir.**

[↑ Başa dön](#-container-supply-chain-verification-lab)

</div>
