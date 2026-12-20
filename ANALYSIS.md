# Analiza kodu źródłowego aplikacji „WiFi Calling” (Orange Polska, 2017)

**English version:** [ANALYSIS.en.md](ANALYSIS.en.md)

Ten dokument opisuje, co znajduje się w mirrorze `WiFiCalling_src.zip` opublikowanym przez Orange Polska
(archiwa z czerwca i lipca 2017 r.): jak działa aplikacja, jakie biblioteki open source wykorzystano
i co dokładnie zmieniono względem ich oficjalnych wersji.

> Analiza statyczna kodu. Niczego nie budowano ani nie uruchamiano. Numery linii i nazwy plików
> odnoszą się do zawartości tego repozytorium.

> **Analiza może zawierać błędy.** Jeśli coś się nie zgadza, czegoś brakuje albo znasz lepsze
> źródło, zgłoś to przez [Issues](https://github.com/olekstomek/WiFi-Calling-Orange-Poland-mirror/issues)
> albo otwórz Pull Request z poprawką. Każda uwaga jest mile widziana.
>
> W grudniu 2026 r. wysłano do Orange Polska i nju mobile prośby o kod źródłowy wersji 1.13
> (rozdz. [11](#11-licencje-i-zgodność-z-gpl)). Jeśli przyjdzie odpowiedź albo pojawią się nowe
> informacje o aplikacji lub jej kodzie, analiza zostanie rozszerzona i uzupełniona.

## Spis treści

1. [W skrócie](#1-w-skrócie)
2. [Zawartość paczki](#2-zawartość-paczki)
3. [Jak to działa – architektura](#3-jak-to-działa--architektura)
4. [Aktywacja konta (provisioning)](#4-aktywacja-konta-provisioning)
5. [Tunel IPsec do ePDG (strongSwan)](#5-tunel-ipsec-do-epdg-strongswan)
6. [Telefonia SIP/IMS (pjproject)](#6-telefonia-sipims-pjproject)
7. [Zachowanie aplikacji w praktyce](#7-zachowanie-aplikacji-w-praktyce)
8. [Zmiany względem upstream: strongSwan](#8-zmiany-względem-upstream-strongswan)
9. [Zmiany względem upstream: pjproject](#9-zmiany-względem-upstream-pjproject)
10. [Bezpieczeństwo – obserwacje](#10-bezpieczeństwo--obserwacje)
11. [Licencje i zgodność z GPL](#11-licencje-i-zgodność-z-gpl)
12. [Cykl życia aplikacji w mediach](#12-cykl-życia-aplikacji-w-mediach)
13. [Aplikacja nju mobile (APK 1.13)](#13-aplikacja-nju-mobile-apk-113)
14. [Aplikacja Orange (APK 1.13)](#14-aplikacja-orange-apk-113)
15. [Ciekawostki](#15-ciekawostki)
16. [Jak odtworzyć porównania](#16-jak-odtworzyć-porównania)
17. [Słownik pojęć](#17-słownik-pojęć)

---

## 1. W skrócie

- Aplikacja (`pl.orangelabs.wificalling`, w Google Play jako `pl.orange.vowifi`) to **[softphone](#g-softphone) [VoWiFi](#g-vowifi)**:
  zestawia tunel **[IPsec](#g-ipsec)/IKEv2** do bramy **[ePDG](#g-epdg)** Orange, a w tym tunelu rejestruje się w sieci **[IMS](#g-ims)**
  po **[SIP](#g-sip)** i prowadzi rozmowy głosowe przez **[RTP](#g-rtp)** z kodekami **[AMR](#g-amr) / [AMR-WB](#g-amr-wb)**.
- Tunel robi **[strongSwan](#g-strongswan)** (snapshot `5.5.3dr2`), a SIP i media **[pjproject](#g-pjproject)/PJSUA2**
  (trunk [SVN](#g-svn) r5602, przez Orange oznaczony jako `.5603`, przed wydaniem 2.7). Warstwa Java/Android
  to kod Orange Labs Polska.
- **Uwierzytelnianie nie korzysta z karty SIM (brak [EAP-AKA](#g-eap-aka) ani [IMS-AKA](#g-ims-aka)).** Zamiast tego aplikacja
  generuje klucz RSA w [Android Keystore](#g-keystore), wysyła [CSR](#g-csr) razem z [IMSI](#g-imsi) i [IMEI](#g-imei), dostaje certyfikat, a hasła
  do VPN i SIP przychodzą **SMS-em**. W SIP używany jest zwykły [Digest](#g-digest) MD5.
- W strongSwanie **wyłączono weryfikację uwierzytelnienia serwera** (bramy ePDG): podpisu,
  łańcucha certyfikatów i tożsamości. Szczegóły w [rozdziale 10](#10-bezpieczeństwo--obserwacje).
- Licencja: [GPL](#g-gpl) (strongSwan i pjproject są na GPLv2+). Paczka nie jest jednak kompletna do zbudowania:
  brakuje plików [Gradle](#g-gradle), konfiguracji [`BuildConfig`](#g-buildconfig) i źródeł biblioteki `logs-release.aar`.
- APK-i 1.13 (Orange i nju, grudzień 2017 r.) są **nowsze niż ten kod**: pjproject 2.7.1, 14 nowych klas
  i szyfrowane hasła w SMS-ie. APK Orange 1.13 wskazuje jako źródła ten ZIP, choć zawiera nowszy kod
  (rozdz. 13 i 14).

## 2. Zawartość paczki

| Archiwum | Data w ZIP | Zawartość | Baza [upstream](#g-upstream) |
|---|---|---|---|
| `pjproject.zip` | 2017-06-13 | Stos SIP/RTP pjproject + wrapper Java ([SWIG](#g-swig)) | trunk pjproject, SVN **r5602** = commit na GitHubie [`cb37176`](https://github.com/pjsip/pjproject/commit/cb37176f10d963b4186c50ca7f1f7bce9afafa8f) z 2017-06-08 (`git-svn-id: …/trunk@5602`). Orange zmienił `PJ_VERSION_NUM_EXTRA` na `".5603"`, ale samej rewizji r5603 (Video Toolbox, `vid_toolbox.m`) w paczce nie ma |
| `strongswan_release.zip` | 2017-06-13 | Pełne drzewo strongSwan, w tym frontend Androida | tag **`5.5.3dr2`** ([developer release](#g-developer-release) z 2017-05-08) |
| `vowifi-app.7z` | 2017-07-21 | Aplikacja Android (Java, zasoby, manifest) | – (kod Orange) |

**Zgodność mirrora z serwerem Orange (sprawdzone 2026-12-15).** `WiFiCalling_src.zip` pobrany tego
dnia z `orange.binaries.pl` ma tę samą zawartość co repozytorium. Liczba plików się zgadza, a treść
jest identyczna. Różnią się tylko końce linii (CRLF w ZIP-ie, LF w gicie, szczegóły niżej) oraz puste
katalogi, których git nie przechowuje. Sumy SHA-256 archiwów z tego dnia:

```
b987bd4e4c2183ca70b1e3f325edb744933fbb673cbe3a8b93f08ec92b9d4347  pjproject.zip
2b32c6490ae374ed17db0c6295d37b4ac5766c7ba858b760785027aa09f20627  strongswan_release.zip
03a439aeff40eaf0f1f64286c709b2a3aaa7edf7fc0485df80850b0877086e7d  vowifi-app.7z
```

**Końce linii: jedyna różnica bajtowa (sprawdzone 2026-12-20, plik po pliku).** Kierunek zmiany jest
odwrotny, niż można by sądzić po checkoucie na Windowsie: to **oryginały Orange mają końce linii
Windows (CRLF), a git przechowuje LF**.

| Archiwum | Plików | Bajt w bajt | CRLF w ZIP-ie → LF w gicie |
|---|---|---|---|
| `pjproject.zip` | 2 407 | 474 | **1 933** (prawie cały kod C, makefile, skrypty) |
| `strongswan_release.zip` | 8 551 | 8 550 | **1** (`src/frontends/android/gradlew.bat`) |
| `vowifi-app.7z` | 505 | 207 | **298** (Java, XML, `licenses.html`, `cert.crt` i in.) |

- Po zamianie CRLF na LF wszystkie 2 232 zmienione pliki są identyczne z oryginałami. Innych różnic
  nie ma, żadnego pliku nie brakuje ani nie przybyło (poza `README.md`, `LICENSE` i analizą).
- Bajt w bajt zgadzają się pliki, które w oryginale miały już LF (prawie cały strongSwan), oraz
  pliki, które git uznał za binarne (PNG, JPG, WAV, JAR, `.der`, dwa pliki XML z pjproject).
- Najbardziej prawdopodobna przyczyna: commit z Windowsa z `core.autocrlf=true`. Git zamienia wtedy
  CRLF na LF przy zapisie do repozytorium, a przy checkoucie na Windowsie z powrotem na CRLF. Dlatego
  na Windowsie pliki wyglądają jak oryginał, a na Linuksie i w GitHubie mają LF. Repozytorium nie ma
  `.gitattributes`. Stan w gicie pokazuje `git ls-files --eol` (`i/lf`).
- CRLF w oryginałach to też pozostałość pakowania na Windowsie: upstream strongSwana i pjproject
  trzyma LF (pjproject w SVN ma `svn:eol-style native`, więc checkout na Windowsie daje CRLF).
  Tylko `gradlew.bat` ma CRLF także w upstreamie strongSwana.
- Na logikę kodu nie ma to wpływu. Ma wpływ na porównania bajtowe: sumy SHA-256 pojedynczych plików
  z repo i z ZIP-a się różnią, a `diff` wymaga `--strip-trailing-cr` (rozdz. 8, 9 i 16).

Aplikacja ma ok. 27 tys. linii Javy w pakiecie `pl.orangelabs.wificalling` plus zmodyfikowane klasy
`org.strongswan.android.logic.*`. Nie ma w niej plików `build.gradle`, katalogów `jni/` ani gotowych
bibliotek `.so`.

**Pliki binarne, klucze i dane wrażliwe (sprawdzone 2026-12-16).** Przegląd całej paczki pod kątem
publikacji i archiwizacji (np. w [Software Heritage](#g-software-heritage)):

- Nie ma kluczy do podpisywania [APK](#g-apk) (`.jks`, `.keystore`), gotowych APK ani bibliotek `.so`.
  Jedyne pliki `.p12` to testowe pliki strongSwana (`testing/tests/*/net2net-pkcs12/`).
  Testowe pliki `vProd/res/raw/cert_key` i `cert_x509` są puste, a `res/raw/cert.crt` to tylko
  publiczny certyfikat główny `SArootCA` Orange Polska.
- Jedyny binarny komponent Orange bez źródeł to `aarDependencies/logs-release.aar` (24 KB, logger
  `pl.orangelabs.log`).
- Klucze i certyfikaty w drzewach strongSwana i pjproject to pliki testowe z upstreamu
  (np. `testing/hosts/*/etc/ipsec.d/private/*Key.pem`, `pjlib/build/privkey.pem`,
  `Voip_TemporaryKey.pfx`), identyczne bajt w bajt z wersją bazową. Tak samo `gradle-wrapper.jar`
  i `tests/pjsua/tools/cmp_wav.exe`.
- W drzewie strongSwana, w `src/frontends/android/build/`, zostały pozostałości kompilacji
  z komputera dewelopera, których nie ma w tagu upstream: `generated/mockable-android-23.jar`
  (23 MB, generowana przez Gradle atrapa `android.jar` z Android SDK),
  `intermediates/dex-cache/cache.xml` z lokalnymi ścieżkami i 51 profili budowania Gradle
  (`android-profile/*.rawproto`).
- Hasła testowe nie są wpisane w kod, bo pochodzą z pól `BuildConfig`, których w paczce nie ma.
  W kodzie są za to prywatne adresy IP ([RFC 1918](#g-rfc1918)) sieci testowej i produkcyjnej Orange (rozdz. 3, 6
  i 14) oraz klucz API [Fabric](#g-fabric)/Crashlytics. Ten klucz jest publicznym identyfikatorem aplikacji
  wbudowywanym w każdy APK, a nie sekretem, a sam Fabric został wygaszony w 2020 r.

## 3. Jak to działa – architektura

Analogia z backendu: wyobraź sobie mikroserwis, który najpierw musi zestawić **VPN do sieci firmowej**
(strongSwan ↔ ePDG). Dopiero wewnątrz tego VPN-a widzi **wewnętrzny serwer** ([P-CSCF](#g-p-cscf), czyli
„bramkę” do IMS), loguje się do niego (SIP REGISTER ≈ login do API) i otwiera **strumień danych
audio** (RTP ≈ WebSocket z głosem). Operator widzi wtedy telefon tak, jakby był w jego sieci
komórkowej, choć ruch idzie przez dowolne WiFi i Internet.

```
 ┌──────────── Telefon (aplikacja) ─────────────┐                ┌──────── Orange ────────┐
 │ UI (Activity*)                               │                │                        │
 │   │                                          │                │                        │
 │ ConnectionService ── stan WiFi/SIM/VPN/SIP   │                │                        │
 │   │            │                             │   IKEv2/IPsec  │                        │
 │   │     CharonVpnService (Java) ── JNI ──► libcharon ═══UDP 500/4500═══► ePDG          │
 │   │            ▲  (Android VpnService, TUN)  │   ESP w UDP    │   │                    │
 │   │            │ adres P-CSCF z IKE CP       │                │   ▼                    │
 │ SipService ── PJSUA2 (JNI) ── SIP/UDP 6000 ──┼── w tunelu ───►│ P-CSCF ─ IMS core      │
 │                          └── RTP AMR(-WB) ───┼── w tunelu ───►│ media / MGW            │
 │                                              │                │                        │
 │ ActivationComponent ── HTTPS (*.orange.pl) ──┼── poza tunelem►│ serwer aktywacji       │
 │ SmsReceiver ◄──────────── SMS „WiFiCalling” ─┼────────────────│ (hasła VPN i SIP)      │
 └──────────────────────────────────────────────┘                └────────────────────────┘
```

Najważniejsze komponenty (`vowifi-app/vowifi-app/app/src/main/java/`):

| Obszar | Klasy | Rola |
|---|---|---|
| Start i UI | `LauncherActivity`, `view/Activity*`, `view/activation_client/*` | ekran aktywacji, dialer, historia, kontakty (własny „T9” w `t9/`) |
| Orkiestracja | `service/connection_service/ConnectionService`, `ConnectionState` | maszyna stanów: WiFi → VPN → SIP, ponowienia przez [`GcmNetworkManager`](#g-gcmnetworkmanager) |
| Aktywacja | `service/activation_service/*`, `net/requests/*` | CSR, certyfikat, hasła z SMS |
| VPN | `org/strongswan/android/logic/CharonVpnService`, `VpnProfileDataSource`, `SettingsApp` | konfiguracja i start `libcharon` przez [JNI](#g-jni) (`libandroidbridge`) |
| SIP | `sip/SipService`, `SipLib`, `SipAccountData`, `SipCall` | PJSUA2: konto, rejestracja, połączenia, kodeki |
| Integracja z telefonem | `service/receiver/CallReceiver`, `PhoneCallReceiver`, `SIMCardReceiver` | przechwytywanie połączeń wychodzących ([`NEW_OUTGOING_CALL`](#g-new-outgoing-call), priorytet 100000), reakcja na zmianę SIM |

Kilka ciekawych decyzji:

- **Tylko ruch aplikacji idzie przez VPN**: `builder.addAllowedApplication(getPackageName())`.
  Reszta telefonu korzysta z Internetu normalnie ([split tunneling](#g-split-tunneling) na poziomie aplikacji). Do tego
  tunel obejmuje tylko wybrane trasy: trasy od ePDG z prefiksem krótszym niż `/30` są odrzucane
  (`mPrefix < 30`), więc nawet `0.0.0.0/0` od serwera nie przekierowałoby całego ruchu.
- **[ESP](#g-esp) działa w przestrzeni użytkownika**: Android nie daje aplikacjom dostępu do IPsec w jądrze,
  więc strongSwan szyfruje pakiety sam (`libipsec`) i wymienia je z systemem przez interfejs [TUN](#g-tun)
  z [`VpnService`](#g-vpnservice).
- **Trasy są częściowo zaszyte w kodzie**: w `CharonVpnService` dodawane są stałe podsieci
  `10.80.82.0/24`, `10.70.82.0/24`, `172.18.92.0/24` i `172.18.97.0/24` z komentarzem
  „bez tego nie ma dźwięku” (wewnętrzne adresy media/IMS Orange).
- **Adres P-CSCF przechodzi przez całą warstwę**: strongSwan prosi o atrybut `P_CSCF_IP4_ADDRESS`
  w [IKE Configuration Payload](#g-cp) (RFC 7651), zapisuje go w ustawieniach `olp.pcscf.serverip`,
  `vpnservice_builder.c` przekazuje go do Javy w `establish(String)`, a Java dodaje trasę `/32`
  do każdego adresu i zapisuje pierwszy jako `sSIPAddress`, którego potem używa konto SIP.
- **Wykrywanie Internetu**: `WifiUtils` sprawdza dostępność przez zapytanie do `https://google.com`.

## 4. Aktywacja konta (provisioning)

To najbardziej „operatorski” i najmniej standardowy fragment. Standard [3GPP](#g-3gpp) zakłada, że telefon
uwierzytelnia się kartą SIM (EAP-AKA w [IKEv2](#g-ikev2) i IMS-AKA w SIP). Aplikacja z Google Play nie ma
dostępu do kryptografii karty SIM, więc Orange zrobiło własny mechanizm:

1. `ProvisioningRequest` wysyła `POST {APP_URL}activateRequest/` z polami `imsi`, `imei` i `csr`
   (żądanie certyfikatu dla klucza RSA 2048 wygenerowanego w **AndroidKeyStore**). CSR jest podpisany
   `SHA256withRSA` i ma ten sam temat dla wszystkich użytkowników:
   `CN=OrangeLabCert, O=Orange, OU=OrangeLabs`. Użytkownika identyfikują więc pola `imsi` i `imei`,
   a nie treść CSR. Ciekawostka: CSR prosi o rozszerzenie `basicConstraints` z `CA:TRUE`.
2. Serwer zwraca w JSON-ie podpisany certyfikat [X.509](#g-x509), który trafia do Keystore.
3. Serwer wysyła SMS od nadawcy `WiFiCalling` w formacie `…:numer;hasłoSIP;hasłoVPN`.
   `SmsReceiver` przyjmuje tylko SMS-y od tego nadawcy (jest też awaryjne czytanie
   `content://sms/inbox`), a `ActivationComponentDefault.parseAndSaveSMS()` zapisuje numer [MSISDN](#g-msisdn)
   i oba hasła. W wersji 1.13 hasła w SMS-ie są już zaszyfrowane kluczem, który aplikacja wcześniej
   wysyła do serwera (rozdz. 14).
4. Są też endpointy `newPassword/` i `newCertificate/` do odnawiania haseł i certyfikatu.

Analogia: to jak rejestracja w aplikacji bankowej z **parowaniem urządzenia**. Urządzenie generuje
własny klucz i dostaje certyfikat (jak „zaufane urządzenie”), a drugi kanał (SMS) potwierdza, że
masz dostęp do numeru. Rolę kodu SMS pełnią tutaj hasła.

Dlaczego SMS, a nie po prostu odpowiedź HTTP? Bo SMS dociera tylko do faktycznego posiadacza karty
SIM, więc wiąże konto z kartą bez dostępu do jej kryptografii.

## 5. Tunel IPsec do ePDG (strongSwan)

Konfiguracja produkcyjna (`SettingsApp`, `VpnProfileDataSource`, `res/values/strings-settings.xml`):

| Parametr | Wartość |
|---|---|
| Brama (ePDG) | `epdg.epc.mnc003.mcc260.pub.3gppnetwork.org` (FQDN zgodny z 3GPP TS 23.003; [MCC](#g-mcc-mnc) 260 = Polska, MNC 03 = Orange) |
| [Remote ID](#g-local-remote-id) | `ims` |
| Local ID | `A<IMSI>@nai.epc.mnc003.mcc260.3gppnetwork.org` (w 3GPP prefiks `0` oznacza EAP-AKA; tu jest niestandardowe `A`) |
| Typ | `ikev2-cert-eap`: dwie rundy uwierzytelnienia (RFC 4739), najpierw [EAP](#g-eap) z hasłem VPN z SMS, potem certyfikat klienta. Metodę EAP wybiera serwer spośród wbudowanych: [MSCHAPv2](#g-eap-mschapv2) (stąd `md4`), GTC, TLS, [PEAP](#g-eap-tls-peap) |
| Tożsamość EAP | dosłownie `username` (zasób `user_name`). Hasło VPN jest rejestrowane jako sekret EAP zarówno dla `username`, jak i dla Local ID |
| [AAA identity](#g-aaa) | `C=PL, L=Warsaw, O=Orange, CN=cpar-kal-tb` (ustawiane w gałęzi produkcyjnej) |
| Zaufany [CA](#g-ca) | `res/raw/cert.crt`: `CN=SArootCA, O=Orange Polska` (2017–2037), przekazywany do strongSwana jako jedyny zaufany certyfikat |
| [IKE proposal](#g-proposal) | wyłącznie `aes256-sha256-prfsha256-modp2048` |
| ESP proposal | wyłącznie `aes256-sha256` (bez [PFS](#g-pfs)) |
| [MOBIKE](#g-mobike) | wyłączony (`no_mobike = TRUE`) |
| IPv6 | wyłączony (brak wirtualnego IPv6 i atrybutu P-CSCF IPv6) |
| MTU | 1500 |

Dla porównania z OpenWrt: odpowiednik w [`swanctl.conf`](#g-swanctl) wyglądałby mniej więcej tak (poglądowo):

```
connections {
  vowifi {
    remote_addrs = epdg.epc.mnc003.mcc260.pub.3gppnetwork.org
    vips = 0.0.0.0
    proposals = aes256-sha256-prfsha256-modp2048
    mobike = no
    local-1 { auth = eap  id = A<IMSI>@nai.epc.mnc003.mcc260.3gppnetwork.org  eap_id = username
              aaa_id = "C=PL, L=Warsaw, O=Orange, CN=cpar-kal-tb" }
    local-2 { auth = pubkey  certs = client.pem }
    remote  { auth = pubkey  id = ims  cacerts = SArootCA.pem }
    children { ims { remote_ts = 0.0.0.0/0  esp_proposals = aes256-sha256 } }
  }
}
```

## 6. Telefonia SIP/IMS (pjproject)

Konfiguracja konta (`sip/SipAccountData.java`, `SipSettings.java`, `SipLib.java`):

- **Domena / realm**: `ims.mnc003.mcc260.3gppnetwork.org`
- **[IMPU](#g-impu)** (`idUri`): `sip:+48<numer>@ims.mnc003.mcc260.3gppnetwork.org`
- **Nazwa do Digest**: `<IMSI>a@ims.mnc003.mcc260.3gppnetwork.org`, hasło z SMS. Kod IMS-AKA
  (`PJSIP_CRED_DATA_EXT_AKA`) jest zakomentowany.
- **[Registrar](#g-registrar)/outbound proxy**: pierwszy adres P-CSCF otrzymany z IKE (`sSIPAddress`), np.
  `sip:<P-CSCF>:5060;lr;hide`. Zapasowe `172.18.97.7` (produkcja) albo `172.18.91.245` (test) działa
  tylko, dopóki `sSIPAddress` jest puste, czyli przed zestawieniem tunelu. Jeśli ePDG w ogóle nie
  przyśle P-CSCF, `vpnservice_builder.c` przekazuje dosłowny napis `"null"` (domyślna wartość
  `get_str()`), `sSIPAddress` staje się `"null"` i adres zapasowy nigdy nie zostanie użyty
- **Transport**: UDP na porcie lokalnym 6000 (TCP na 6010), keep-alive co 15 s, rejestracja na 3600 s
- **Nagłówki IMS**: `P-Access-Network-Info: IEEE-802.11`,
  `Accept-Contact: *;+g.3gpp.icsi-ref="urn%3Aurn-7%3A3gpp-service.ims.icsi.mmtel"` (usługa [MMTel](#g-mmtel)),
  `P-Early-Media: supported`
- **QoS**: [DSCP](#g-dscp) `0x1A` (AF31) dla SIP i `0x2E` (EF) dla RTP
- **Kodeki**: priorytety AMR-WB > AMR > [PCMA](#g-pcma), reszta wyłączona
- **User-Agent**: `VoWiFi_<wersja> <pełna wersja pjsip>`
- [PRACK](#g-prack) (100rel) wyłączony, hold według RFC 3264, [MWI](#g-mwi) wyłączone

Analogia: jeśli tunel IPsec to „VPN do firmy”, to SIP REGISTER jest jak `POST /login` z Basic/Digest
Auth do wewnętrznego API. P-CSCF pełni rolę API Gateway przed całym IMS.

Inne ustawienia stosu (`SipLib.java`): `setMaxCalls(1)`, czyli tylko jedno połączenie naraz (bez
połączeń oczekujących i konferencji). Kod próbuje wyłączyć [VAD](#g-vad) (`setNoVad(true)`), ale robi to
**po** `ep.libInit(epConfig)`, więc ustawienie nie ma wpływu i VAD zostaje domyślnie włączony
(w PJSUA `no_vad` domyślnie ma wartość `false`). Jako adres publiczny
transportu SIP ustawiany jest wirtualny adres IP z tunelu (`CharonVpnService.sLockalAddress`).
Transport UDP nasłuchuje na porcie 6000, a TCP na 6010.

### Pełny przebieg od włączenia do rozmowy

```mermaid
sequenceDiagram
    participant U as Użytkownik
    participant A as Aplikacja (Java)
    participant C as libcharon (strongSwan)
    participant E as ePDG
    participant P as P-CSCF / IMS
    U->>A: włącza usługę
    A->>A: VpnService.prepare() (zgoda na VPN)
    A->>C: initiate(profil: ikev2-cert-eap)
    C->>E: IKE_SA_INIT (aes256-sha256-modp2048)
    C->>E: IKE_AUTH: IDi=A<IMSI>@nai..., IDr=ims, CP(IP4, P-CSCF ×2)
    E-->>C: certyfikat i AUTH bramy (klient ich realnie nie weryfikuje)
    C->>E: EAP, tożsamość „username”, hasło VPN z SMS
    C->>E: druga runda: certyfikat klienta + AUTH (RFC 4739)
    E-->>C: CP: wirtualny IP, adres(y) P-CSCF
    C->>A: establish("172.18.97.x,...") przez JNI
    A->>A: trasy /32 do P-CSCF + stałe podsieci, TUN tylko dla tej aplikacji
    A->>P: REGISTER (Digest, P-Access-Network-Info: IEEE-802.11)
    P-->>A: 401 → REGISTER z hasłem → 200 OK
    U->>A: wybiera numer w zwykłym dialerze
    A->>P: INVITE (AMR-WB/AMR/PCMA, Accept-Contact: mmtel)
    P-->>A: 180/183 (+ P-Early-Media)
    P-->>A: 200 OK → RTP w tunelu ESP
```

## 7. Zachowanie aplikacji w praktyce

### Przejmowanie połączeń z systemowego dialera

`CallReceiver` nasłuchuje `NEW_OUTGOING_CALL` z priorytetem 100000. Gdy usługa jest połączona,
wywołuje `setResultData(null)`, co **anuluje** połączenie GSM, i zleca to samo połączenie przez SIP.
To jak filtr w Springu (`OncePerRequestFilter`), który przechwytuje żądanie, zanim trafi do
domyślnego kontrolera. Wyjątki (połączenie idzie przez sieć komórkową):

- numery alarmowe z listy (`ShortNumberInfo` z libphonenumber i polska lista 999, 998, 997, … 19252,
  19285, …), a 112 wtedy, gdy sieć komórkowa jest dostępna,
- kody [USSD](#g-ussd) (`*…#`),
- numer, który aplikacja sama przekazała do natywnego dialera (np. gdy usługa jest wyłączona);
  mechanizm `numberToCallNativeDuringNextReceive` pilnuje, żeby nie przechwycić własnego połączenia,
- trwające połączenie GSM.

Jest też obejście dla Sony z Androidem 5, które zgłaszało zły stan `CALL_STATE_OFFHOOK` przed
`NEW_OUTGOING_CALL` (flaga `wrongCallState`).

Działa to też w drugą stronę. Gdy przychodzi albo wychodzi połączenie GSM, aplikacja zawiesza (hold)
trwające połączenia VoWiFi. Odrzucenie połączenia przychodzącego wysyła `486 Busy Here`.

Po rozmowie aplikacja sama dopisuje wpis do **systemowego rejestru połączeń** (`CallLogUtils`).
Na Androidzie 7.1+ ustawia flagę `FEATURES_PULLED_EXTERNALLY`, a na starszych wpisuje `0x2`, czyli
w obu przypadkach tę samą wartość (ta stała ma właśnie wartość `0x2`). Semantycznie pasowałaby raczej
flaga `FEATURES_WIFI` (`0x8`), ale ta pojawiła się dopiero w Androidzie 8.0.

### Maszyna stanów i jakość WiFi

`ConnectionState.updateState()` to łańcuch warunków, który na podstawie stanu VPN, WiFi, SIP,
certyfikatu i karty SIM wylicza status (`CONNECTED`, `CONNECTING`, `CONNECTION_ERROR`, …) i błąd
(`NO_WIFI`, `WEAK_WIFI`, `NO_INTERNET_CONNECTION`, `VPN_CERT_OUT_OF_DATE`, `SIM_CHANGED`,
`SIP_ERROR`, …). Kolejność sprawdzeń przypomina health-check w Spring Boot Actuator, gdzie
pierwszy czerwony wskaźnik decyduje o statusie.

Progi siły sygnału WiFi (`WifiSignalLevel`) działają z **histerezą**, jak termostat:

| Próg | [RSSI](#g-rssi) | Działanie |
|---|---|---|
| `CONNECTION_LEVEL` | > −79 dBm | łącz się z usługą |
| `DISCONNECTION_LEVEL` | < −81 dBm | rozłącz, **chyba że trwa rozmowa** |
| `WEAK_CALL` | < −81 dBm w trakcie rozmowy | wibracja ostrzegawcza (`makeVibrateTone()`, nie częściej niż co 4 s) |

Różnica 2 dB zapobiega „miganiu” usługi na granicy zasięgu. Nie ma przekazania rozmowy do
[VoLTE](#g-volte)/2G/3G ([handover](#g-handover)), bo aplikacja z Play Store nie ma do tego dostępu. Gdy WiFi zniknie w trakcie
rozmowy, rozmowa się kończy.

Kontrola Internetu: `WifiUtils` łączy się z `https://google.com`, a tunel startuje dopiero, gdy to
się uda. To typowa ochrona przed [captive portalem](#g-captive-portal) w hotelu czy na lotnisku.

### Ponowienia z wycofaniem (backoff)

`RepeatStack` to stos interwałów planowanych przez `GcmNetworkManager` (zadania tylko z dostępem do
sieci):

- **aktywacja**: 60 s, potem 2× 300 s, 2× 3600 s, 10 800 s, 60 s,
- **łączenie z usługą**: 10 s, 30 s, 60 s, 300 s.

Podobnie działa `@Retryable` z `ExponentialBackOffPolicy` w Spring Retry, tylko tutaj kolejne kroki
są wpisane ręcznie.

### Przechowywanie sekretów

- Klucz RSA 2048 do certyfikatu powstaje i zostaje w **AndroidKeyStore** (nie da się go
  wyeksportować). strongSwan podpisuje nim przez JNI (`getUserKey()` zwraca uchwyt klucza z
  Keystore).
- Hasła VPN i SIP są szyfrowane osobnym kluczem RSA z Keystore (alias `OrangeKeyAlias`,
  `RSA/None/PKCS1Padding`) i dopiero potem zapisywane w [`SharedPreferences`](#g-sharedpreferences).
- Przy prośbie o nowe hasło (`newPassword/`) wysyłany jest **SHA-256 starego hasła VPN**, a nie samo
  hasło.
- Ważność certyfikatu aplikacja liczy lokalnie: **96 dni** od otrzymania. Potem sama prosi o nowy
  (`newCertificate/` z nowym CSR).
- Zmiana karty SIM (inne IMSI niż przy aktywacji) daje błąd `SIM_CHANGED`. Wyjęcie karty wyłącza
  usługę (`SIMCardReceiver`).

### Utrzymanie przy życiu

- Po rejestracji SIP usługa przechodzi na pierwszy plan (`startForeground` ze stałym powiadomieniem)
  i trzyma [`PARTIAL_WAKE_LOCK`](#g-foreground-service). Inaczej Android uśpiłby proces i połączenia przychodzące by nie
  dochodziły.
- Keep-alive: SIP UDP co 15 s, [NAT-T](#g-nat-t) (UDP 4500) co 45 s, rejestracja SIP co 3600 s.
- `BootReceiver` robi coś odwrotnego niż zwykle. Jeśli usługa jest wyłączona, **zabija własny
  proces** po starcie telefonu (`Process.killProcess`). Jeśli jest włączona, nic nie robi, bo samo
  uruchomienie procesu (`App.onCreate`) włącza monitorowanie sieci.

### Dźwięk

`AudioManagerHelper` przełącza tryby `MODE_RINGTONE` → `MODE_IN_COMMUNICATION` → `MODE_NORMAL`,
obsługuje głośnik i słuchawki Bluetooth przez [SCO](#g-bluetooth-sco) (`startBluetoothSco`). [Early media](#g-early-media) (dźwięk przed
odebraniem, np. komunikat operatora) jest sterowane nagłówkiem `P-Early-Media` (RFC 5009) z
odpowiedzi 180/183.

### Kontakty i wyszukiwarka „T1000”

Wyszukiwanie kontaktów po klawiaturze numerycznej jest napisane od zera. Pakiet nazywa się `t9`, a
klasy `T1000Dictionary` i `T1000Entry` (żart z T9 i Terminatora). Mapowanie liter na cyfry
uwzględnia polskie znaki (`ą`→2, `ł`→5, `ś`→7 itd.).

## 8. Zmiany względem upstream: strongSwan

Baza to dokładnie tag [`5.5.3dr2`](https://github.com/strongswan/strongswan/tree/5.5.3dr2). Poza
plikami generowanymi przy budowaniu (parsery, man-pages, `build/`) i usuniętymi `.gitignore`
treść zmieniła się w **16 plikach**. Zwykły `diff -rq` pokazuje 19, bo liczy też dwa dowiązania
symboliczne z upstreamu, które stały się zwykłymi plikami tekstowymi (`README` → `README.md`,
`testing/hosts/winnetou/etc/apache2/conf.d/testresults-as-text`), oraz `gradlew.bat`, który różni
się tylko końcami linii. Do tego w ZIP-ie Orange brakuje 11 plików z upstreamu: wektorów testowych
`test_vectors/sha3.c` i `sha3_shake.c` oraz 9 receptur w `testing/scripts/recipes/` (żaden z nich
nie jest używany w buildzie na Androida). Sąsiednie tagi dają więcej różnic: `5.5.2` 32 pliki,
`5.5.3dr1` 27, `5.5.3dr2` 18 (16 + 2 dowiązania), `5.5.3` 235 (`diff -rq --strip-trailing-cr`,
rozdz. 16).

**Rdzeń (libcharon/libstrongswan)**

| Plik | Zmiana |
|---|---|
| `libcharon/plugins/p_cscf/p_cscf_handler.c` | Zapisuje otrzymane adresy P-CSCF IPv4 do ustawień `olp.pcscf.serverip` (lista po przecinku). Lista jest tylko dopisywana, dopóki działa charon. Prosi o atrybut P-CSCF IPv4 **dwa razy** za każdym razem, gdy klient prosi o wirtualny adres IPv4, bez ustawienia `p-cscf.enable.<conn>`, którego wymaga upstream (gdyby to ustawienie było włączone, oryginalny kod przestawiłby to z powrotem na jedno żądanie). IPv6 jest odrzucane. |
| `libcharon/sa/ikev2/authenticators/pubkey_authenticator.c` | Na końcu `process()` zakomentowano `return status;` i wstawiono `return SUCCESS;`. Funkcja nadal zwraca `FAILED`/`INVALID_ARG`, gdy brakuje payloadu AUTH albo metoda jest nieobsługiwana, ale **wynik sprawdzenia podpisu (zły podpis, brak klucza) jest ignorowany**. |
| `libstrongswan/credentials/credential_manager.c` | Samopodpisany certyfikat jest uznawany za zaufany (log zmieniony na „is TOTALLY trusted”), a brak wystawcy też oznacza `trusted = TRUE`. |
| `libstrongswan/credentials/auth_cfg.c` | Rozluźnione sprawdzanie ograniczeń (`complies()`): niezgodna tożsamość (`IDENTITY`, `EAP_IDENTITY`, `AAA_IDENTITY`, `XAUTH_IDENTITY`) ani niezgodna klasa uwierzytelnienia nie powodują błędu. W praktyce nie jest sprawdzane nawet Remote ID `ims`. |

**Frontend Androida (`src/frontends/android/…/jni`)**

| Plik | Zmiana |
|---|---|
| `Android.mk` | Próba wyłączenia [BYOD](#g-byod-tnc): `strongswan_USE_BYOD := false`. W make to nie działa, bo warunek to `ifneq ($(strongswan_USE_BYOD),)` (niepusta wartość), więc biblioteki i wtyczki TNC/BYOD oraz `-DUSE_BYOD` dalej się kompilują. W czasie działania nie są ładowane: `charonservice.c` dodaje je tylko przy `byod` równym true, a profil `ikev2-cert-eap` aplikacji nie ma cechy BYOD. Usunięte `chapoly`, `curve25519`, `eap-md5`. Dodane `md4`, `eap-peap`, `p-cscf` oraz nieistniejąca wtyczka `disable-constraints`. `-DNDEBUG -O2`. |
| `Application.mk` | [ABI](#g-abi) `armeabi armeabi-v7a arm64-v8a x86 x86_64 mips`, `android-18` |
| `backend/android_service.c` | Stała propozycja IKE i ESP (patrz tabela w rozdz. 5). Brak MOBIKE i IPv6. Obsługa `connection.aaa_identity`. Kolejność: najpierw runda EAP, potem certyfikat. |
| `backend/android_creds.c/.h` | Nowa funkcja `olp_add_shared_from_cert()`: hasło dodawane jako klucz `SHARED_EAP` dla Local ID |
| `charonservice.c` | Logi wyciszone (`ANDROID_DEBUG_LEVEL -1`), 5 retransmisji zamiast 3 |
| `vpnservice_builder.c` | `establish()` w Javie dostaje string z adresami P-CSCF |
| `logic/CharonVpnService.java`, `ui/MainActivity.java` | `establish(String)` z trasami `/32` do P-CSCF, zaszyte `connection.aaa_identity`, `USE_BYOD = false` po stronie Javy |
| `app/build.gradle`, `build.gradle`, `gradle/wrapper/gradle-wrapper.properties` | Build Tools 23.0.3 → 25.0.0, wtyczka Android Gradle 2.2.3 → 2.3.0, Gradle 2.14.1 → 3.3 |

Uwaga: paczka nie zawiera poprawek z finalnego 5.5.3 (2017-05-29), m.in. dla
**[CVE-2017-9022](#g-cve)** (DoS we wtyczce `gmp`) i **CVE-2017-9023** (DoS w parserze ASN.1 używanym przez
wtyczkę `x509`). Lista wtyczek w `Android.mk` nie zawiera ani `gmp`, ani `x509` (certyfikaty parsuje
wtyczka `openssl`), więc ten build nie ładuje podatnych wtyczek. Według
[komunikatu strongSwana](https://strongswan.org/blog/2017/05/30/strongswan-vulnerability-(cve-2017-9023).html)
instalacje bez wtyczki `x509` nie są podatne na CVE-2017-9023.

## 9. Zmiany względem upstream: pjproject

Baza to trunk SVN **r5602**, czyli commit na GitHubie
[`cb37176`](https://github.com/pjsip/pjproject/commit/cb37176f10d963b4186c50ca7f1f7bce9afafa8f)
(2017-06-08, `git-svn-id: https://svn.pjsip.org/repos/pjproject/trunk@5602`). Napis wersji `.5603`
w `config.h` ustawił Orange (w upstreamie jest `"-svn"`). Porównanie z sąsiednimi commitami
potwierdza r5602: r5601 (`fc07f6f`) daje 16 zmienionych plików, r5602 daje 15, a r5603 (`d71eeaf`,
Video Toolbox dla Maca/iOS) 22 i do tego brakujące `vid_toolbox.h`/`vid_toolbox.m`. Ignorując
znaczniki `$Id$` i końce linii, zmienionych jest **15 plików**. 14 jest w tabeli poniżej, a
piętnasty, `pjsua-lib/pjsua_acc.c`, różni się tylko białymi znakami.

| Obszar | Plik | Zmiana |
|---|---|---|
| Kodeki | `pjmedia-codec/types.h`, `opencore_amr.c` | Stałe numery [payload type](#g-payload-type) pod sieć Orange: AMR (octet-align) = **96**, AMR-WB (octet-align) = **107**, AMR = 118, AMR-WB = 116. Druga para instancji kodeka „OLP” z `octet-align=1`. Nieużywane L16 wyłączone. |
| [DTMF](#g-dtmf) | `pjmedia/endpoint.c` | `telephone-event` na stałych PT **110** (8 kHz) i **111** (16 kHz, dla AMR-WB) |
| SIP | `pjsip/sip_msg.c` | Do każdego nagłówka [`Via`](#g-sip-headers) dopisywany parametr `;transport=<UDP\|TCP>` (wielkimi literami), np. `Via: SIP/2.0/UDP 10.x.x.x:6000;rport;transport=UDP;branch=…`. Warunek `transport.slen >= 0` jest zawsze prawdziwy, a sprawdzenie miejsca w buforze (`size < 14`) nie uwzględnia długości nazwy transportu. |
| SIP | `sip_dialog.c`, `sip_reg.c` | Początkowy CSeq stały (`1` w dialogu, `0` w REGISTER) zamiast losowego |
| Unikalne identyfikatory | `guid_android.c`, `os_core_unix.c`, `guid.h`, `os.h` | `pj_generate_unique_string()` woła klasę Javy `pl.orangelabs.wificalling.util.UUID`, która zwraca `OWCAppSm<wersja>_@` + losowy UUID. Wynik jest obcinany do 36 znaków (`PJ_GUID_STRING_LENGTH`), więc z UUID zostaje tylko część. Ten sam generator tworzy Call-ID, tagi From/To, parametr `branch` w Via i `cnonce` w Digest. Znak `@` jest dozwolony w Call-ID (`word@word` w RFC 3261), a w tagach i `branch` (tokenach) pjsip przy wypisywaniu zamienia go na `%40` (`copy_advance_pair_escape` z `pjsip_TOKEN_SPEC`). Każde wywołanie `pj_generate_unique_string()` tworzy nową globalną referencję JNI do klasy `UUID` (`NewGlobalRef(findClass(...))`) i nigdy jej nie usuwa, więc globalne referencje narastają przez cały czas życia procesu. W `JNI_OnLoad` zapamiętywany jest ClassLoader, żeby `FindClass` działał z wątków natywnych. Zadeklarowana funkcja `O_ChangeCallId()` nie ma nigdzie implementacji. |
| Audio | `android_jni_dev.c` | Źródło mikrofonu `6` (w Androidzie to `VOICE_RECOGNITION`) zamiast `7` (`VOICE_COMMUNICATION`), choć komentarz mówi co innego. Pewnie obejście problemów z [echo cancellerem](#g-echo-canceller) na części urządzeń. |
| Diagnostyka | `pjmedia/stream.c` | `TRACE_JB 1`: próba zapisu śladu [jitter buffera](#g-jitter-buffer) do pliku `<nazwa strumienia>.csv`. Prefiks ścieżki jest pusty, więc na Androidzie (katalog bieżący `/`) zapis najpewniej się nie udaje i zostaje tylko wpis w logu. |
| Build | `configure-android`, `config.h` | `-O2 -DNDEBUG`, wycięte `-g`, zaszyta ścieżka deweloperska `/media/cookie/sip/pjsip/trunk/...`, wersja `.5603` |
| SWIG | `pjsip-apps/src/swig/java/android/jni/*.mk` | Nowe pliki do budowania `libpjsua2.so` (gnustl, android-16) |

Analogia: PT (payload type) w [SDP](#g-sdp) jest jak **kod pola w protokole binarnym**. Jeśli druga strona
(tu: sieć IMS Orange) oczekuje AMR-WB pod numerem 107, to klient wysyłający 99 „mówi tym samym
językiem, ale pod złą etykietą”. Stąd zaszyte numery.

## 10. Bezpieczeństwo – obserwacje

Opis dotyczy wersji z 2017 r. i ma charakter dokumentacyjny.

1. **Brak uwierzytelnienia bramy ePDG.** Zmiany w `pubkey_authenticator.c`, `credential_manager.c`
   i `auth_cfg.c` powodują, że klient akceptuje dowolny podpis, dowolny certyfikat (także
   [samopodpisany](#g-self-signed)) i dowolną tożsamość po stronie serwera. W praktyce to jak klient HTTPS z
   `TrustManager`, który akceptuje wszystko, i `HostnameVerifier` zwracającym `true`. Szyfrowanie
   jest, ale nie ma pewności, **z kim** się rozmawia. Aplikacja dołącza wprawdzie certyfikat
   `SArootCA` Orange Polska jako zaufany CA, ale przez te zmiany nie ma on znaczenia. Intencję
   potwierdza komentarz w `CharonVpnService.getTrustedCertificates()`:
   `//olp/ currently we don't use root CA and trust our self-signed cert automatically`.
   Atakujący w tej samej sieci WiFi mógłby podszyć się pod ePDG i zobaczyć tożsamość klienta
   (z IMSI) oraz rundę EAP. Klient nie ustala metody EAP (`add_auth_cfg_pw()` nie ustawia
   `AUTH_RULE_EAP_TYPE`), a build zawiera `eap-gtc`. Fałszywe ePDG może więc po prostu poprosić
   o [EAP-GTC](#g-eap-gtc), a `eap_gtc.c` (`process_peer()`) odpowie hasłem VPN otwartym tekstem. Jeśli serwer
   wybierze EAP-MSCHAPv2, przechwyconą odpowiedź można próbować łamać offline. Samo hasło nie daje
   dostępu do usługi, bo druga runda wymaga certyfikatu klienta z kluczem, który nie opuszcza
   Keystore, a hasło SIP jest osobne. To wniosek z lektury kodu, nie był testowany.
2. **SMS z hasłami jest rozpoznawany tylko po nazwie nadawcy** `WiFiCalling`. Alfanumeryczny
   nadawca SMS nie jest uwierzytelniony, a aplikacja zapisuje numer i hasła z każdego takiego SMS-a,
   niezależnie od stanu aktywacji (`onSMSHasCame()` → `parseAndSaveSMS()`). Fałszywy SMS mógłby więc
   nadpisać zapisane dane i zepsuć usługę, choć nie daje dostępu do cudzego konta. W APK 1.13 hasła
   w SMS-ie są zaszyfrowane, więc fałszywy SMS nie przejdzie odszyfrowania i nic nie zapisze
   (rozdz. 14).
3. **Błąd pamięci w `olp_save_pcscf_server_ip()`**: `malloc(addr.len)` (4 bajty) i potem `strcpy()`
   z binarnego adresu IP. `strcpy` kopiuje do pierwszego bajtu `0x00`, więc może wyjść poza bufor,
   a przy adresie z oktetem `0` zostawia resztę bufora niezainicjalizowaną. Poprawnie wystarczy `snprintf("%H")` z API strongSwana albo
   `inet_ntop`. Dodatkowo `%d` na `char` daje ujemne liczby dla oktetów >127 na platformach, gdzie
   `char` jest ze znakiem (x86); na ARM `char` jest domyślnie bez znaku.
4. **Brakujące poprawki CVE** w strongSwanie (rozdz. 8), choć ten build nie ładuje podatnych wtyczek.
5. **Słabsze uwierzytelnienie niż standard 3GPP**: hasła z SMS i SIP Digest MD5 zamiast [AKA](#g-aka) na karcie
   SIM. Wynika to z ograniczeń aplikacji z Play Store, a nie z niedbałości.
6. **Wysyłany IMEI i IMSI** w żądaniach aktywacji, odczyt skrzynki SMS i szerokie uprawnienia
   (m.in. `PROCESS_OUTGOING_CALLS`, `READ_CALL_LOG`, `CAPTURE_AUDIO_OUTPUT`). To ostatnie jest
   uprawnieniem systemowym, którego Android i tak nie przyznaje aplikacjom z Play Store.
7. Weryfikacja hosta HTTPS w `UrlLoader` sprawdza certyfikat względem stałego `*.orange.pl`, a nie
   rzeczywistej nazwy hosta. To nie jest dziura, ale nietypowy wzorzec.
8. **Numer 112 wybrany w aplikacji bez sieci komórkowej.** Gdy modem jest w stanie `IN_SERVICE`
   albo `EMERGENCY_ONLY`, 112 idzie przez natywny dialer. W pozostałych stanach (np. tryb samolotowy
   z włączonym WiFi albo brak zasięgu) `SipService.makeCall()` kieruje 112 do metody
   `call112EmergencyNumber()`, która w tej wersji kodu jest pusta
   (`// TODO: 22.05.17 write handle call to 112`), i pokazuje ekran połączenia z `callId = -1`.
   112 wybrane w systemowym dialerze obsługuje sam Android (aplikacja nie może anulować połączenia
   alarmowego przez `NEW_OUTGOING_CALL`). `CallReceiver` ma jednak inny warunek: gdy modem zgłasza
   `STATE_OUT_OF_SERVICE`, uruchamia też własną ścieżkę, która kończy się w tej samej pustej
   `call112EmergencyNumber()`. Opis w Google Play mówi tylko
   o przekazywaniu numerów alarmowych do sieci komórkowej, więc to zgodne z opisem, ale przez WiFi
   112 nie zadziała.
9. **Literówka w obsłudze early media**: stała `EARLY_MEDIA_RECEIVE_ONLY = "recevonly"` zamiast
   `recvonly` (RFC 5009). Ta gałąź warunku nigdy się nie wykona.
10. Raporty awarii (`ExceptionHandler` → `LogOperations.SaveToFile(LogType.CRASH)`) są zapisywane do
   pliku i wysyłane dalej (`LogOperations.SendToServer(LogType.CRASH)`); dokąd, określa zamknięty
   `logs-release.aar`. Aplikacja ma uprawnienie zapisu na pamięci zewnętrznej. Logowanie aplikacji i pełne logi
   pjsip (poziom 6) są włączone tylko w buildzie deweloperskim (`LOGGING_ENABLED = DEV_MODE`), ale
   ślad jitter buffera (`TRACE_JB`) w pjproject jest włączony na stałe.
11. Drobne: stały CSeq, klucz API Fabric/Crashlytics w manifeście.
    Pliki `vProd/res/raw/cert_key` i `cert_x509` są puste, więc żadne klucze nie wyciekły.

## 11. Licencje i zgodność z GPL

- **strongSwan**: GPLv2+ (z wyjątkami dla części plików). Frontend Androida, z którego pochodzi
  `CharonVpnService`, także GPLv2+.
- **pjproject**: GPLv2+ albo licencja komercyjna Teluu. Publikacja kodu sugeruje, że Orange
  korzystało z wariantu GPL.
- **Aplikacja Orange**: nagłówki plików mówią o **GPLv2+** (z zostawionym szablonowym „along with
  Foobar”), a `res/raw/licenses.html` w aplikacji o **GPLv3+**. To niespójne, ale oba warianty są
  zgodne z GPLv2+ bibliotek.
- **Kompletność „[Corresponding Source](#g-corresponding-source)”** (GPLv2 §3, GPLv3 §1) budzi wątpliwości:
  - brak `build.gradle`, `settings.gradle` i definicji pól `BuildConfig` (`APP_URL`, `CONFIG_PROD`,
    `CONFIG_*`), czyli brak „skryptów sterujących kompilacją”,
  - `aarDependencies/logs-release.aar` (pakiet `pl.orangelabs.log`) jest tylko w postaci binarnej,
  - źródła bibliotek natywnych są w paczce (`libandroidbridge` w drzewie strongSwana, `libpjsua2`
    w pjproject), ale brakuje sposobu ich zbudowania i dołączenia do aplikacji, a także źródeł
    OpenSSL i opencore-amr, które budowa wymaga,
  - opencore-amr jest na licencji Apache 2.0, co FSF uznaje za niezgodne z GPLv2-only. Tu biblioteki
    są „v2 or later”, więc wybór GPLv3 to rozwiązuje.

- **Wersja paczki**: ZIP odpowiada wcześniejszej wersji aplikacji niż 1.13, a APK Orange 1.13
  wskazuje go w `licenses.html` jako swoje źródła. Szczegóły w rozdz. 14.

Nie jest to opinia prawna, tylko lista rzeczy, których brakuje, żeby odtworzyć APK z tej paczki.

- **Prośby o kod źródłowy**: w grudniu 2026 r. wysłano do nju mobile i Orange Polska prośby
  o pełny kod źródłowy („Corresponding Source”) aplikacji w wersji 1.13. Do czasu odpowiedzi
  ten rozdział opisuje tylko to, co jest w opublikowanej paczce i w APK.

## 12. Cykl życia aplikacji w mediach

Aplikacja była rozwiązaniem przejściowym między pierwszymi telefonami z wbudowanym VoWiFi a
momentem, gdy miał je prawie każdy telefon. Źródła: strony i blog prasowy Orange, polskie media
technologiczne i forum Nasz Orange. Daty z kodu i ZIP-a pochodzą z tego repozytorium.

| Data | Wydarzenie | Źródło |
|---|---|---|
| 2015-01-28 | Najstarszy znacznik `Created by … on 2015-01-28` w klasach Javy aplikacji (`ctrl/EditTextNoKeyboard.java`). Z 2015 r. są tylko 4 klasy pomocnicze (też `PhoneNumber`, `OLPPhoneNumberUtils`, `BroadcastHelper`), więc prawdopodobnie przeniesiono je z wcześniejszego projektu | kod |
| 2016-08-12 | Najstarsze klasy rdzenia SIP (`sip/SipLib`, `SipAccount`, `SipSettings` i in.), ponad 2 miesiące przed natywnym VoWiFi w Play. Pozostałe znaczniki `Created by` sięgają do 2017-06-01 | kod |
| 2017-02-27 | Orange uruchamia natywne WiFi Calling (także dla nju mobile), na początek tylko na Samsungu Galaxy S7/S7 edge z oprogramowaniem Orange. Na kartę i w nju mobile na razie tylko w Polsce | [Antyweb](https://antyweb.pl/wifi-calling-w-orange-i-nju-mobile) |
| 2017-07-21 | Spakowanie `WiFiCalling_src.zip` i `vowifi-app.7z` (daty w ZIP-ie, nagłówek HTTP `Last-Modified`): kod GPL jest gotowy **5 dni przed** premierą aplikacji | to repozytorium, rozdz. 2 |
| 2017-07-26 | Aplikacja trafia do Google Play jako `pl.orange.vowifi`: Android 5.0+, karta SIM Orange, nie dla telefonów z wbudowanym WiFi Calling (np. Galaxy S6/S7/S8), na kartę bez działania za granicą. Do tego dnia z WiFi Calling skorzystało 35,5 tys. klientów Orange | [Biuro prasowe Orange](https://biuroprasowe.orange.pl/blog/wifi-calling-dla-prawiekazdego-androida-w-orange/), [GSMONLINE](https://gsmonline.pl/artykuly/wifi-calling-aplikacja-android-orange-jak-korzystac), [Tabletowo](https://www.tabletowo.pl/2017/07/26/wifi-calling-orange-dla-kogo-jak-skorzystac/) |
| ~2017-09-29 | Wersja 1.12 („w piątek puściliśmy wersję 1.12”, wpis na forum z 2017-10-02) | [Forum Nasz Orange](https://nasz.orange.pl/t5/Sie%C4%87-i-dost%C4%99pno%C5%9B%C4%87-us%C5%82ug/archiwum-Aplikacja-WiFi-Calling-nie-dzia%C5%82a/td-p/47374/page/3) |
| 2017-10-04 | Osobna aplikacja dla nju mobile (`pl.orange.nju.vowifi`) | [Antyweb](https://antyweb.pl/wifi-calling-w-nju-moble) |
| 2017-12-11 | Podpisanie APK 1.13 (`versionCode` 5) obu wariantów, nju o 10:36 i Orange o 10:37: Android 8, DualSIM, kodeki, pjproject 2.7.1, szyfrowane SMS-y | APK, rozdz. 13 i 14 |
| koniec 2018 | 42 telefony z wbudowanym WiFi Calling na liście Orange | [Antyweb](https://antyweb.pl/juz-69-urzadzen-obsluguje-w-orange-wifi-calling-a-73-volte) |
| 2019-03-09 | Aplikacja przestaje być rozwijana i udostępniana w Google Play | [orange.pl](https://www.orange.pl/view/aplikacja-wifi-calling) |
| 2019-08-14 | 69 telefonów z wbudowanym WiFi Calling, ok. 200 tys. klientów korzystających z WiFi Calling co miesiąc | [Antyweb](https://antyweb.pl/juz-69-urzadzen-obsluguje-w-orange-wifi-calling-a-73-volte) |
| 2020-02-20 | Koniec działania dla dotychczasowych użytkowników aplikacji | [orange.pl](https://www.orange.pl/view/aplikacja-wifi-calling) |
| 2021-05 do 07 | Na forum Orange użytkownicy potwierdzają, że aplikacja nie wróci; zaakceptowana odpowiedź tłumaczy to tym, że producenci wbudowują VoWiFi we własne oprogramowanie | [Forum Nasz Orange](https://nasz.orange.pl/t5/Sie%C4%87-i-dost%C4%99pno%C5%9B%C4%87-us%C5%82ug/WiFi-Calling-w-Orange-dlaczego-nie-ma-do-tego-odr%C4%99bnej-aplikacji/td-p/268366) |
| 2024-02-08 | Plus kończy podobną usługę „Aplikacyjne Wi-Fi Calling+”; Telepolis podaje aplikację Orange jako przykład tego samego podejścia | [Telepolis](https://www.telepolis.pl/wiadomosci/plus-aplikacyjne-wifi-calling-zamkniecie) |

Łącznie aplikacja była w Google Play przez ok. 19,5 miesiąca i działała ok. 2,5 roku. Analogia
z bankowości: to jak osobna aplikacja „token mobilny”, którą bank wydaje, zanim płatności trafią do
systemowego portfela w telefonie, a potem ją wygasza.

Co mówią media i strony Orange w zestawieniu z kodem:

- **Android 5.0+** zgadza się z kodem: VPN tylko dla jednej aplikacji (`addAllowedApplication()`)
  i `VpnService.Builder.allowFamily()` istnieją dopiero od API 21.
- **„Nie dla telefonów z wbudowanym WiFi Calling”**: dwa klienty IMS (systemowy i aplikacja)
  rywalizowałyby o tę samą kartę SIM i numer. Kod produkcyjny tego nie sprawdza, sprawdza tylko IMSI
  Orange (`26003`). Jedynie testowy ekran `MainActivityTest.CheckWiFiVolteCalling()` wywołuje przez
  refleksję ukryte `TelephonyManager.isVolteAvailable()` i `isWifiCallingAvailable()`.
- **Na kartę bez działania za granicą**: w kodzie nic tego nie blokuje, więc ograniczenie musiało być
  po stronie sieci.
- **Połączenia alarmowe**: Orange pisze, że w zasięgu sieci komórkowej aplikacja przełącza
  połączenie alarmowe na sieć komórkową. To zgadza się z `CallReceiver`/`OLPPhoneNumberUtils`
  (rozdz. 10, pkt 8): przez samo WiFi 112 nie działa.
- **Na granicy zasięgu WiFi „telefon wibruje”** (orange.pl): w kodzie ostrzeżenie `WEAK_CALL` to
  wibracja (`makeTone()` → `AudioManagerHelper.makeVibrateTone()`), a przełączenia rozmowy na sieć
  komórkową nie ma.
- **nju mobile** miało własną aplikację. W kodzie są ślady wariantu ([product flavour](#g-product-flavour)) `nju`
  (komentarze w `FloatingActionButton.java`, `ActivityInit.java`, `colors.xml`, napis „Aby skorzystać
  z WiFi Calling w NJU…”), ale paczka zawiera tylko zestawy źródeł `orange` i `vProd`. Źródła wariantu
  nju nie zostały opublikowane, przynajmniej nie w tym ZIP-ie. Porównanie z APK nju jest
  w rozdz. 13.
- **Dlaczego to się skończyło**: wbudowane VoWiFi uwierzytelnia się kartą SIM (EAP-AKA w IKEv2,
  IMS-AKA w SIP), z której aplikacja z Play Store nie może korzystać. Aplikacja musiała to zastąpić
  własną aktywacją (rozdz. 4) i zmodyfikowanym strongSwanem (rozdz. 10). Gdy większość telefonów
  dostała wbudowanego klienta IMS, rozwiązanie przejściowe straciło sens.

### Inni operatorzy w Polsce

| Operator | Wbudowane (natywne) VoWiFi | VoWiFi w aplikacji operatora | Źródło |
|---|---|---|---|
| Play | od 2016-10-20, pierwszy w Polsce: Galaxy S6/S7, Xperia XZ, kilka modeli LG; na Androidzie włączane jednym bezpłatnym SMS-em | nie znaleziono | [CHIP](https://www.chip.pl/2016/10/wi-fi-calling-trafia-do-polski), [play.pl](https://www.play.pl/play-expert/newsy/play-pierwszym-operatorem-w-polsce-z-obsluga-prawdziwego-wi-fi-calling) |
| T-Mobile | od 2016-11-17, razem z VoLTE, na początek tylko Galaxy S6/S6 edge | nie znaleziono | [Antyweb](https://antyweb.pl/t-mobile-wprowadza-jednoczesnie-vowifi-i-volte) |
| Orange | od 2017-02-27, na początek tylko Galaxy S7/S7 edge z oprogramowaniem Orange | 2017-07-26 do 2020-02-20: ta aplikacja (i osobna wersja dla nju mobile) | zob. tabela wyżej |
| Plus | nie na starcie; według Telepolis w styczniu 2024 r. Plus oferował już Wi-Fi Calling+ bez dodatkowej aplikacji | po ok. 4 latach publicznych testów od 2019-11-18 dla abonentów jako aplikacja Calling+ (w Telepolis „Wi-Fi Calling+”); „Aplikacyjne Wi-Fi Calling+” zakończone 2024-02-08 | [Antyweb](https://antyweb.pl/po-4-latach-testow-plus-udostepnia-wifi-calling-dla-wszystkich-chetnych), [Telepolis](https://www.telepolis.pl/wiadomosci/plus-aplikacyjne-wifi-calling-zamkniecie) |

Play i T-Mobile od początku postawiły na rozwiązanie natywne. Artykuły z ich premier podkreślają,
że dodatkowa aplikacja nie jest potrzebna, i żadne ze sprawdzonych źródeł nie wspomina o ich
aplikacji do VoWiFi. To brak dowodów, a nie dowód, ale nic nie wskazuje na coś przeciwnego. Orange
jako jedyny zrobił oba: najpierw natywne, potem aplikację dla telefonów bez wbudowanej obsługi.
Plus zaczął od aplikacji, a natywne VoWiFi wprowadził dopiero później.

## 13. Aplikacja nju mobile (APK 1.13)

Porównanie z APK `Wifi Calling 1.13` pobranym z APKPure (SHA-256
`ec6af367…a80cffd7`, 25 373 527 B). To analiza statyczna: APK rozpakowano i odczytano
narzędziem [androguard](#g-androguard), niczego nie uruchamiano. Samego APK nie ma w repozytorium.

**To ta sama aplikacja, tylko w wariancie (product flavour) `nju`:**

| Cecha | APK nju 1.13 | ZIP Orange (2017-07-21) |
|---|---|---|
| Pakiet / wersja | `pl.orange.nju.vowifi`, `versionName` 1.13, `versionCode` 5, minSdk 21, targetSdk 26 | `pl.orange.vowifi` (pakiet w manifeście: `pl.orangelabs.wificalling`) |
| Podpis | `CN=Orange_Android_Certificate, OU=Orange, O=Orange, L=London, C=UK`, certyfikat z 2009 r., SHA-256 `B6:7A:FF:CD:…:91:D7:31:0D` | nie dotyczy (sam kod) |
| Kod Javy | `pl.orangelabs.wificalling.*`: 192 z 194 klas głównych z ZIP-a, plus 14 nowych (rozdz. 14) | 194 klasy główne |
| Biblioteki natywne | `libcharon`, `libstrongswan`, `libipsec`, `libandroidbridge`, `libimcv`, `libtnccs`, `libtpmtss`, `libpjsua2`, opencore-amr, `libvo-amrwbenc` (6 ABI) | źródła strongSwan i pjproject |
| ePDG | `epdg.epc.mnc003.mcc260.pub.3gppnetwork.org` | to samo (`SettingsApp`) |
| Serwer aktywacji | `https://acs.orange.pl/` (ciąg w [DEX](#g-dex)), host certyfikatu `*.orange.pl` | `BuildConfig.APP_URL` (brak w ZIP-ie), host `*.orange.pl` |
| CA ePDG | `res/raw/cert.crt` = Orange Polska `SArootCA` | ten sam plik, bajt w bajt |
| Ochrona operatora | IMSI musi zaczynać się od `26003` | to samo |

nju mobile to marka Orange Polska w tej samej sieci (MNC 003), więc wspólny ePDG, serwer aktywacji
i CA są oczekiwane. Własne w wariancie nju są tylko czcionki (`assets/fonts/nju_*.otf`), kolory,
teksty i link `http://www.njumobile.pl/oferta/wificalling`. W DEX są ciągi `FLAVOR`, `nju` i `NJU`.

**APK jest nowszy niż opublikowany kod:**

- Nowe klasy, których nie ma w ZIP-ie: m.in. `view/ActivityAudioSetting`, `sip/SipEcho`,
  `sip/SipEchoOption`, `sip/AudioUtil`, `sip/SipUtil`, `service/activation_service/Crypto`,
  `util/TelephonyInfo`, `util/ringtone/*`, `view/helper/WhatsNewDialog`,
  `content/AudioSourceAdapter`. `HuaweiProtect` przeniesiono z `util` do `view/helper`.
- Testowej `MainActivityTest` (rozdz. 15) w APK już nie ma, ale w DEX zostały adresy środowiska
  testowego (`217.116.100.1`, `172.18.91.240`).
- `META-INF/MANIFEST.MF`: `Created-By: Android Gradle 3.0.1`. Ta wersja wtyczki wyszła w listopadzie
  2017 r., czyli po spakowaniu ZIP-a.
- `libpjsua2.so` przedstawia się jako **`2.7.1.5603`**, czyli pjproject 2.7.1 z tym samym dopiskiem
  Orange `.5603`. W ZIP-ie jest 2.6 (`PJ_VERSION_NUM_MINOR 6`, rozdz. 9). Biblioteka SIP w APK
  pochodzi więc z innego, nowszego drzewa niż to opublikowane.
- `libandroidbridge.so` pisze w logu `strongSwan 5.5.2dr5`, a drzewo w ZIP-ie to `5.5.3dr2`. Tego
  nie da się uznać za dowód starszego kodu: ten sam napis `5.5.2dr5` jest w wygenerowanych stronach
  man w ZIP-ie (`src/pki/man/*.1`, `src/charon-cmd/charon-cmd.8`). Wersja trafia do kodu
  z `Android.common.mk`, który generuje `configure`, więc to najpewniej pozostałość po starszym
  uruchomieniu `configure` (por. rozdz. 15 o profilach Gradle starszych niż `5.5.3dr2`).
  Łatki `pubkey_authenticator.c` i `credential_manager.c` (rozdz. 8) są w skompilowanym kodzie.
  Sprawdzono to na APK Orange 1.13, którego biblioteki natywne są identyczne bajt w bajt (rozdz. 14).

**Kod źródłowy wariantu nju:**

- `res/raw/licenses.html` w APK nju: „You can get corresponding source code of this program from
  the following URL: `http://www.njumobile.pl/oferta/wificalling-download`”. W ZIP-ie ten sam plik
  zamiast adresu podaje „by contacting Orange via email: bok@orange.pl”. Adres do pobrania doszedł
  więc w nowszej wersji.
- W grudniu 2026 r. ten adres zwraca 404. Wayback Machine nie ma żadnej kopii tej strony (ma tylko
  `/oferta/wificalling` z linkiem do Google Play). W katalogu
  `orange.binaries.pl/binaries/o/map/ak/html/wifi_calling/` Wayback zna tylko `WiFiCalling_src.zip`,
  a próby typowych nazw (`WiFiCalling_nju_src.zip` itp.) dają 404.
- Źródła wariantu nju, a także nowszej wersji pjproject i kodu Javy z APK 1.13, nie są więc
  publicznie dostępne.
- Limit czasu: GPLv2 §3(b) wymaga, żeby pisemna oferta źródeł była ważna co najmniej 3 lata.
  W GPLv3 przy dystrybucji przez sieć (§6(d)) źródła trzeba udostępniać tak długo, jak udostępnia
  się program. Aplikacja zniknęła z Google Play 2019-03-09, więc oba terminy prawdopodobnie już
  minęły (GPLv2: ok. marca 2022 r.). Pytanie o kod to dziś prośba, nie żądanie. To nie jest opinia
  prawna.

**Dlaczego aktywacja dziś się nie udaje:** usługa dla użytkowników aplikacji skończyła się
2020-02-20 (rozdz. 12). Aplikacja wysyła żądania `POST` na `https://acs.orange.pl/activateRequest/`,
`newCertificate/` i `newPassword/` (rozdz. 4). Host nadal istnieje, ale w grudniu 2026 r. pod tymi
ścieżkami zamyka połączenie bez odpowiedzi, a strona główna zwraca stronę zapory „Request
Rejected”. Bez certyfikatu klienta i hasła z aktywacji nie da się zestawić tunelu IKEv2 do ePDG, więc
problemu nie rozwiąże ani inny telefon, ani inna wersja APK.

## 14. Aplikacja Orange (APK 1.13)

Porównanie z APK `pl.orange.vowifi` 1.13 pobranym z APKMirror (SHA-256 `6952a939…bb430c032`,
24 827 535 B, plik `pl.orange.vowifi_1.13-5_minAPI21…_apkmirror.com.apk`). APKMirror podaje datę
„Uploaded: April 14, 2019”. To data dodania pliku do serwisu (już po zniknięciu aplikacji z Google
Play 2019-03-09), a nie data wydania. Analiza statyczna: APK zdekompilowano narzędziem
[jadx](#g-jadx) 1.5.1, biblioteki natywne odczytano `strings` i `objdump`, niczego nie uruchamiano.
Samego APK nie ma w repozytorium.

**Najważniejsze w skrócie:**

- To **ten sam build co nju 1.13** z rozdz. 13, tylko w wariancie `orange`. Wszystkie 72 biblioteki
  natywne (12 bibliotek × 6 [ABI](#g-abi)) są identyczne bajt w bajt, a kod Javy różni się tylko
  w klasach wariantu (`util/flavoured/*`) i w numerach zasobów.
- Wersja 1.13 powstała **ok. 2017-12-11**, prawie 5 miesięcy po spakowaniu ZIP-a (2017-07-21).
  Względem ZIP-a ma 14 nowych klas, pjproject 2.7.1 zamiast 2.6 i **szyfrowane hasła w SMS-ie**.
- `licenses.html` w tym APK wskazuje jako kod źródłowy **właśnie `WiFiCalling_src.zip`**, czyli kod
  starszej wersji niż ta, którą zawiera APK (szczegóły niżej).
- Łatki strongSwana wyłączające weryfikację ePDG (rozdz. 8 i 10) **są w skompilowanych bibliotekach**.

| Cecha | APK Orange 1.13 | APK nju 1.13 (rozdz. 13) | ZIP Orange (2017-07-21) |
|---|---|---|---|
| Pakiet / wersja | `pl.orange.vowifi`, `versionName` 1.13, `versionCode` 5, minSdk 21, targetSdk 26 | `pl.orange.nju.vowifi`, reszta tak samo | brak `build.gradle`, więc brak numeru wersji |
| Podpis | `CN=Orange_Android_Certificate`, SHA-256 `B6:7A:FF:CD:…:91:D7:31:0D`, RSA 1024, SHA1withRSA | ten sam certyfikat | nie dotyczy |
| Data podpisu (`META-INF/*`) | 2017-12-11 10:37 | 2017-12-11 10:36 | nie dotyczy |
| [`BuildConfig`](#g-buildconfig) | `FLAVOR = vProdOrange` (`account` = `vProd`, `theme` = `orange`), `APP_URL = https://acs.orange.pl/`, `CONFIG_PROD = true`, `OPERATOR_NAME = Orange`, `CONFIG_IMSI/MSISDN/IPSEC_PASS/SIP_PASS` puste | `vProdNju`, `NJU` | klasy nie ma (rozdz. 11) |
| Kod Javy `pl.orangelabs.wificalling` | 206 klas (bez `R` i lambd): 192 z ZIP-a i 14 nowych | to samo + `CustomTypefaceSpan` (czcionki nju) | 194 klasy (`main` + `orange`) |
| `libpjsua2.so` | `2.7.1.5603` | identyczny plik | 2.6 (r5602) |
| strongSwan (`libcharon` i in.) | napis `5.5.2dr5` (por. rozdz. 13), łatki Orange obecne | identyczne pliki | `5.5.3dr2` z łatkami |
| ePDG / Remote ID | `epdg.epc.mnc003.mcc260.pub.3gppnetwork.org` / `ims` | to samo | to samo |
| `res/raw/cert.crt` | `SArootCA` Orange Polska | ten sam | ten sam plik bajt w bajt (w oryginalnym `vowifi-app.7z`; w repozytorium końce linii są LF) |
| `res/raw/licenses.html` | źródła pod `https://orange.binaries.pl/…/WiFiCalling_src.zip` | `http://www.njumobile.pl/oferta/wificalling-download` | „by contacting Orange via email: bok@orange.pl” |

**Kiedy powstała wersja 1.13.** Pliki w APK mają stałą datę 1980-01-01 (tak robi Gradle), ale
podpis jarsignera w `META-INF/` zostawia prawdziwy czas: 2017-12-11 10:37, a nju minutę wcześniej.
Pasuje to do reszty: `Created-By: Android Gradle 3.0.1` (wtyczka z listopada 2017 r.) i pjproject
2.7.1, wydany 2017-11-08 ([trac.pjsip.org](https://trac.pjsip.org/repos/milestone/release-2.7.1)).
Na forum Nasz Orange wersja 1.12 jest z ok. 2017-09-29 (rozdz. 12), więc 1.13 to najpewniej wydanie
z grudnia 2017 r. i ostatnie przed zniknięciem z Google Play. Dialog „Co nowego?” (`WhatsNewDialog`)
wymienia: „dostosowanie do Androida 8, obsługę telefonów DualSIM, optymalizację kodeków mowy,
poprawki do listy połączeń”. Te punkty widać w nowych klasach:

| Nowa klasa | Do czego służy |
|---|---|
| `util/TelephonyInfo` | `GetAllImsi()` czyta IMSI ze wszystkich slotów SIM przez `SubscriptionManager` (DualSIM) |
| `view/ActivityAudioSetting`, `content/AudioSourceAdapter`, `sip/AudioUtil`, `sip/SipEcho`, `sip/SipEchoOption` | ekran ustawień audio: poziom mikrofonu i głośnika, źródło mikrofonu (por. łatkę `android_jni_dev.c` w rozdz. 9), długość ogona i opcje [echo cancellera](#g-echo-canceller) (`USE_SW_ECHO`, `USE_NOISE_SUPPRESSOR`, agresywność) |
| `util/ringtone/*` (`OlpMediaPlayer`, `OlpRingTone`, `RingToneWrapper`) | własne odtwarzanie dzwonka |
| `sip/SipUtil` | pomocnicze funkcje SIP |
| `service/activation_service/Crypto` | odszyfrowanie haseł z SMS-a (niżej) |
| `view/helper/WhatsNewDialog` | dialog „Co nowego?” |
| `view/helper/HuaweiProtect` | przeniesiona z `util`: komunikat, który otwiera ekran „Chronione aplikacje” na telefonach Huawei, żeby system nie usypiał aplikacji |
| `content/CustomFontSpinnerAdapter` | lista rozwijana z czcionką wariantu |

**Szyfrowane hasła w SMS-ie (zmiana w aktywacji).** W ZIP-ie SMS ma postać `…:numer;hasłoSIP;hasłoVPN`
otwartym tekstem (rozdz. 4). W 1.13:

1. `ProvisioningRequest` (`activateRequest/`) i `NewPasswordRequest` (`newPassword/`) dokładają pole
   `smsencryptionkey`: losowy 32-bajtowy klucz z `SecureRandom`, w Base64 i URL-encode. Klucz idzie
   do serwera przez HTTPS, a w telefonie zostaje w [`SharedPreferences`](#g-sharedpreferences)
   (`SMS_KEY`, szesnastkowo). Każde nowe żądanie generuje nowy klucz.
2. SMS niesie `…:numer;<szyfrogram>`, gdzie szyfrogram to [AES-256-CBC](#g-aes-cbc) z PKCS#5
   i **zerowym IV** ciągu `hasłoSIP;hasłoVPN`, w Base64 i URL-encode.
3. `parseAndSaveSMS()` odszyfrowuje go kluczem z `SMS_KEY` i dopiero wtedy zapisuje numer i hasła.
   Wyjątek (np. zły klucz) kończy się `return false` bez zapisu.

Analogia: to jak kod autoryzacyjny, który bank wysyła SMS-em, ale zaszyfrowany kluczem, który
aplikacja wcześniej przekazała bankowi przez HTTPS. Sam SMS nic nie daje bez danych z telefonu.
Skutki dla rozdz. 10: inna aplikacja z `READ_SMS` nie odczyta już haseł z samego SMS-a, a fałszywy
SMS od nadawcy `WiFiCalling` nie nadpisze danych (pkt 2), bo nie da się go odszyfrować. Zerowe IV
jest tu mało groźne, bo każdy klucz szyfruje jedną wiadomość. Klucz leży jednak w zwykłych
`SharedPreferences`, a nie w [Keystore](#g-keystore) jak hasła VPN i SIP. W klasie została też
testowa metoda `makeit()`, która wypisuje po polsku kolejne kroki („Klucz szyfrujący w Hex…”,
„Hasła otwartym tekstem: 123456789012;123456789012”) na przykładowych danych.

**Co jeszcze potwierdza APK:**

- **`BuildConfig` uzupełnia lukę z rozdz. 11.** Znamy teraz wymiary wariantów (`account` × `theme`),
  produkcyjny adres serwera aktywacji i to, że w produkcji pola `CONFIG_*` są puste. Nadal brakuje
  samego `build.gradle` i wersji zależności. APK pokazuje je tylko pośrednio: Spongy Castle,
  libphonenumber, Lightweight-Stream-API, RecyclerView-FastScroll, android-viewpager-transformers
  (wszystkie wymienione w `licenses.html`), Android Support Library i Google Play Services (GCM).
- **Łatki strongSwana są w binariach.** W `libstrongswan.so` (wszystkie ABI) jest zmieniony komunikat
  `self-signed certificate "%Y" is TOTALLY trusted` z `credential_manager.c`. W `libcharon.so`
  (x86_64) funkcja weryfikacji podpisu IKEv2 po zwolnieniu `octets` zeruje rejestr wyniku
  (`xor ebx,ebx`) i zwraca go niezależnie od statusu, czyli `return SUCCESS;` z
  `pubkey_authenticator.c`. Łatki w `auth_cfg.c` nie sprawdzano w binarnym kodzie. Bo biblioteki są
  identyczne, to samo dotyczy APK nju (rozdz. 13).
- **Łatki pjproject z rozdz. 9 przeszły do 2.7.1**: w `libpjsua2.so` są `pl/orangelabs/wificalling/util/UUID`
  (generator identyfikatorów), `;transport=%s` w `Via`, druga instancja AMR z `octet-align=1`
  i zapis `%s.csv` z `TRACE_JB`.
- **Środowisko testowe zostało w kodzie**: `SettingsApp` z `ipsecGateway = "217.116.100.1"`,
  `ipsecRemoteId = "ims.test"` i trasą `172.18.91.240/28` w `CharonVpnService`. Kod jest
  nieosiągalny, bo `isProd = true`. Puste `res/raw/cert_key` i `cert_x509` z zestawu `vProd` też są
  w APK. Klucz API Fabric z manifestu jest ten sam co w ZIP-ie, ale kodu SDK Crashlytics w APK nie ma.
- **Bez obfuskacji**: 35 plików [DEX](#g-dex) (osobny dla każdej biblioteki), nazwy klas i metod
  czytelne, więc dekompilacja daje kod bardzo bliski źródłom.

**Licencja: kod do wersji 1.13 to nie ten z ZIP-a.** GPL wymaga udostępnienia kodu źródłowego
odpowiadającego **dokładnie tej wersji programu, którą się rozpowszechnia**. GPLv2 §3 mówi
o „complete corresponding machine-readable source code”, a GPLv3 §1 definiuje
[Corresponding Source](#g-corresponding-source) dla konkretnej postaci wykonywalnej. APK 1.13 pokazuje
w „Licencjach” link do `WiFiCalling_src.zip`, a ten ZIP:

- ma pjproject 2.6 (r5602), a APK zawiera `libpjsua2` 2.7.1. To kod na GPLv2+, który Orange
  zmodyfikowało (łatki z rozdz. 9 są w 2.7.1), więc źródła tej zmienionej wersji też trzeba udostępnić,
- nie ma 14 klas Javy z APK (m.in. `Crypto`, `TelephonyInfo`, ustawienia audio),
- ma `licenses.html` jeszcze bez tego linku (wersja z adresem e-mail), czyli sam pochodzi
  z wcześniejszej wersji aplikacji. Najpewniej z wersji startowej z 2017-07-26, ale ZIP nie zawiera
  numeru wersji, więc to wniosek z dat.

Analogia: to jak dołączenie do wdrożenia v1.13 pliku `sources.jar` z v1.0. Klasy się zgadzają
w większości, ale nie da się z nich odtworzyć tego, co działa na produkcji. Zgodnie z literą licencji
link w 1.13 więc nie wystarczał. Wyjątkiem jest kod strongSwana: łatki są te same, ale nie ma
pewności, że to dokładnie ten snapshot (napis `5.5.2dr5`, rozdz. 13). Dziś to głównie kwestia
historyczna: terminy z rozdz. 13 (3 lata od dystrybucji w GPLv2, czas oferowania programu w GPLv3)
najpewniej już minęły. Prośba o kod z rozdz. 13 może objąć także `pl.orange.vowifi` 1.13. To nie
jest opinia prawna.

**Czego APK nie zastąpi.** Zdekompilowany kod Javy jest czytelny, ale to nie są źródła (brak
komentarzy, formatowania, nazw zmiennych lokalnych i plików budowania). Kodu C bibliotek natywnych
z APK nie da się odzyskać, a zmiany Orange w pjproject 2.7.1 i w tym snapshocie strongSwana można
tylko porównywać z binariami.

## 15. Ciekawostki

- Komentarze po polsku w kodzie produkcyjnym (`//bez tego nie ma dźwięku`).
- Ścieżka z maszyny dewelopera w `configure-android`: `/media/cookie/sip/pjsip/trunk/...`.
  „Cookie” pojawia się też w `@author` klas Javy i w ścieżkach w `dex-cache/cache.xml` strongSwana
  (`/home/cookie/new/strongswan/...`).
- Profile Gradle w drzewie strongSwana (`src/frontends/android/build/android-profile/`) mają daty
  od 2017-03-03 do 2017-06-12 i zdradzają środowisko: JDK `1.8.0_112-release` (wbudowany w Android
  Studio) i jądro Linuksa `3.19.0-32-generic`. Najstarsze profile są starsze niż tag `5.5.3dr2`
  (2017-05-08), więc prace nad częścią VPN zaczęły się prawdopodobnie na wcześniejszej wersji
  strongSwana i zostały przeniesione na nowszą.
- Diagram `Activation.puml` to niezmieniony szablon PlantUML („Alice → Bob”).
- `MainActivityTest` (716 linii) jest zarejestrowana w manifeście produkcyjnym.
- Klasa `HuaweiProtect` otwiera ekran „chronionych aplikacji” w Huawei System Manager i prosi
  użytkownika o dodanie aplikacji, żeby system nie zabijał jej usług w tle.
- Ochrona przed użyciem poza Orange: `Utils` sprawdza, czy IMSI zaczyna się od `26003`.
- Środowisko testowe jest widoczne w kodzie: brama `217.116.100.1`, Remote ID `ims.test`, P-CSCF
  `172.18.91.245`, trasa `172.18.91.240/28`. Testowe dane logowania pochodzą z pól `BuildConfig`
  (`CONFIG_IMSI`, `CONFIG_IPSEC_PASS`, `CONFIG_SIP_PASS`), których w paczce nie ma, a testowe pliki
  `cert_key` i `cert_x509` są puste.
- W kodzie zostały resztki aplikacji strongSwan: klasy `ImcState`, `RemediationInstruction` i typ
  `IKEV2_BYOD_EAP` (BYOD/TNC). BYOD jest wyłączony po stronie Javy, ale build natywny nadal go
  kompiluje (zob. wiersz `Android.mk` w rozdz. 8).
- `ActivityClear` to przezroczysta aktywność, która istnieje tylko po to, żeby pokazać systemowe okno
  zgody na VPN (`VpnService.prepare()` wymaga Activity). Zwiększa też licznik prób
  (`KEY_VPN_TRY_COUNTER`). Po błędzie uwierzytelnienia VPN `ConnectionService.handleVPNError()`
  ponawia start tunelu tylko dopóki licznik jest mniejszy niż 2 (`VPN_AUTH_FAILD_COUNTER`).
- `SIMCardReceiver` czyta stan karty z nieudokumentowanego klucza extras `"ss"` intentu
  `SIM_STATE_CHANGED`.
- Logger `pl.orangelabs.log` (tylko jako [`.aar`](#g-aar)) ma własny ekran `ActivityLogs`, dostępny z testowej
  `MainActivityTest`.
- W `configure-android` dodano do `IGNORE_CFLAGS` wzorzec `|\-g` bez backslasha przed `|`, więc
  w zwykłym `grep` nie działa on jako alternatywa. Stąd dodatkowy, ręczny warunek
  `if test "$i" = "-g"; then echo "-g now"`.
- Wtyczka `disable-constraints` z `Android.mk` nie istnieje w drzewie strongSwana. Prawdopodobnie
  to ślad wcześniejszego podejścia, które ostatecznie zastąpiono ręczną zmianą w `auth_cfg.c`.
- Numery alarmowe i kody USSD są oddawane do natywnego dialera i sieci komórkowej
  (`CallReceiver`, `OLPPhoneNumberUtils`). Dla 112 dzieje się to tylko przy dostępnej sieci
  komórkowej (zob. rozdz. 10, pkt 8).
- **Aplikacja Orange to hybryda, bliżej natywnego VoWiFi niż softphone'a.** Tak jak natywne VoWiFi
  zestawia IPsec/IKEv2 (strongSwan) do prawdziwego ePDG Orange
  (`epdg.epc.mnc003.mcc260.pub.3gppnetwork.org`), dostaje adres P-CSCF w IKE Configuration Payload
  i wysyła SIP wyłącznie w tunelu (trasy `/32`, VPN tylko dla aplikacji, rozdz. 3). Nawet Local ID
  naśladuje [NAI](#g-nai) z 3GPP (`A<IMSI>@nai.epc…`). Brakuje karty SIM: zamiast EAP-AKA jest certyfikat
  klienta z Keystore plus EAP z hasłem z SMS-a, a zamiast IMS-AKA zwykły SIP Digest MD5 (rozdz. 4–6).
  Aplikacja Calling+ Plusa, sądząc po analizie jej APK zrobionej poza tym repozytorium, działa
  inaczej: jak zwykły softphone SIP (najpewniej SIP po TLS i [SRTP](#g-srtp)), który przez internet łączy się
  z [SBC](#g-sbc)/P-CSCF wystawionym do internetu. Analogia z bankowości: natywne VoWiFi to logowanie kartą
  z chipem (SIM/AKA), Plus to klient HTTPS logujący się loginem i hasłem do bramki API, a Orange to
  klient VPN do wewnętrznej sieci banku, który zamiast chipu loguje się certyfikatem i hasłem
  z SMS-a. Tunel jest firmowy, ale tożsamość nie pochodzi z karty.

## 16. Jak odtworzyć porównania

```bash
# strongSwan: dokładnie tag 5.5.3dr2
git clone --depth 1 --branch 5.5.3dr2 https://github.com/strongswan/strongswan /tmp/ss
diff -rq /tmp/ss strongswan_release/strongswan_release | grep -v gitignore
# 19 "Files ... differ"; z --strip-trailing-cr 18 (odpada gradlew.bat),
# z czego README i testresults-as-text to w upstreamie dowiązania (ls -l /tmp/ss/README)

# sprawdzenie sąsiednich tagów (mniej różnic = bliższa baza)
git -C /tmp/ss fetch --depth 1 origin tag 5.5.2 tag 5.5.3dr1 tag 5.5.3
for t in 5.5.2 5.5.3dr1 5.5.3dr2 5.5.3; do
  rm -rf /tmp/t && mkdir /tmp/t && git -C /tmp/ss archive $t | tar -x -C /tmp/t
  echo "$t $(diff -rq --strip-trailing-cr /tmp/t strongswan_release/strongswan_release | grep -c '^Files')"
done   # 5.5.2 32, 5.5.3dr1 27, 5.5.3dr2 18, 5.5.3 235

# pjproject: trunk SVN r5602 = git cb37176
git clone https://github.com/pjsip/pjproject /tmp/pj && git -C /tmp/pj checkout cb37176
git -C /tmp/pj log -1 --format=%B cb37176 | grep git-svn-id   # .../trunk@5602
diff -rq --strip-trailing-cr -I '\$Id' -I '\$Revision' /tmp/pj pjproject/pjproject | grep -v '\.git'
# 15 plików; ten sam diff względem d71eeaf (r5603) daje 22 i vid_toolbox.h/.m tylko w upstreamie

# APK 1.13 (rozdz. 14): dekompilacja, podpis, wersje bibliotek
unzip -q orange-1.13.apk -d orange && unzip -q nju-1.13.apk -d nju
jadx -d /tmp/orange orange-1.13.apk
keytool -printcert -jarfile orange-1.13.apk          # Orange_Android_Certificate, SHA-256 B6:7A:FF:CD:…
unzip -l orange-1.13.apk 'META-INF/*'                # 2017-12-11 10:37 (nju: 10:36)
cat /tmp/orange/sources/pl/orangelabs/wificalling/BuildConfig.java
strings orange/lib/armeabi-v7a/libpjsua2.so | grep '^2\.7'  # 2.7.1.5603
strings orange/lib/x86/libstrongswan.so | grep TOTALLY # łatka credential_manager.c
# biblioteki natywne Orange i nju: 72 pliki, wszystkie identyczne
for f in $(cd orange && find lib -name '*.so'); do cmp -s orange/$f nju/$f || echo "DIFF $f"; done
```

## 17. Słownik pojęć

Skróty i pojęcia użyte w tej analizie. Każde hasło ma rozwinięcie, krótkie wyjaśnienie i to, jaką
rolę pełni w tej aplikacji („Tutaj”). Pierwsze wystąpienie hasła w tekście prowadzi do jego opisu.
Hasła są pogrupowane tematycznie, a w grupie ułożone alfabetycznie.

### Sieć operatora i IMS

- <a id="g-3gpp"></a>**3GPP** (*3rd Generation Partnership Project*). Organizacja, która pisze
  standardy sieci komórkowych (UMTS, LTE, 5G) i IMS, w tym natywnego VoWiFi. Tutaj: z jej
  specyfikacji pochodzą nazwa ePDG (TS 23.003), format NAI i nagłówki IMS, które aplikacja naśladuje.
- <a id="g-captive-portal"></a>**Captive portal**. Strona logowania sieci WiFi (hotel, lotnisko),
  która przechwytuje ruch, dopóki użytkownik czegoś nie zaakceptuje. Tutaj: przed zestawieniem tunelu
  aplikacja sprawdza, czy działa `https://google.com`. To wykrywa brak Internetu, a także (w dużej
  części przypadków) niezalogowany captive portal.
- <a id="g-handover"></a>**Handover**. Przekazanie trwającej rozmowy z jednej sieci do innej (np.
  z WiFi do LTE) bez jej przerywania. Tutaj: nie istnieje, bo aplikacja nie ma dostępu do modemu.
  Utrata WiFi kończy rozmowę.
- <a id="g-ims"></a>**IMS** (*IP Multimedia Subsystem*). Rdzeń sieci operatora do usług głosowych
  i multimedialnych po IP, sterowany protokołem SIP. Z niego korzystają VoLTE i VoWiFi. Tutaj:
  aplikacja rejestruje się w IMS Orange po SIP wewnątrz tunelu IPsec.
- <a id="g-mcc-mnc"></a>**MCC / MNC** (*Mobile Country Code / Mobile Network Code*). Kod kraju
  i kod sieci, którymi zaczyna się IMSI i które budują domeny 3GPP. Tutaj: MCC 260 to Polska,
  MNC 03 to Orange (w domenach 3GPP MNC dopełnia się zerem do trzech cyfr), stąd `mnc003.mcc260` w adresach i sprawdzanie prefiksu IMSI `26003`.
- <a id="g-mgw"></a>**MGW** (*Media Gateway*). Węzeł, który przenosi i w razie potrzeby przekodowuje
  strumienie mediów między sieciami, np. między IMS a klasyczną siecią komórkową. Tutaj: występuje
  na diagramie w rozdz. 3 jako drugi koniec strumienia RTP. Z kodu nie widać, który węzeł Orange
  naprawdę go obsługuje.
- <a id="g-mmtel"></a>**MMTel** (*Multimedia Telephony*). Usługa telefonii w IMS (głos, wideo,
  usługi dodatkowe), oznaczana identyfikatorem ICSI `urn:urn-7:3gpp-service.ims.icsi.mmtel`. Tutaj:
  aplikacja wpisuje go w nagłówek `Accept-Contact`, żeby sieć potraktowała połączenie jak zwykłą
  rozmowę telefoniczną.
- <a id="g-p-cscf"></a>**P-CSCF** (*Proxy Call Session Control Function*). Pierwszy węzeł IMS, przez
  który przechodzi cała sygnalizacja SIP telefonu. Jest jak API Gateway przed resztą IMS. Tutaj:
  adres P-CSCF przychodzi od ePDG w IKE Configuration Payload i staje się registrarem
  i outbound proxy konta SIP.
- <a id="g-rssi"></a>**RSSI** (*Received Signal Strength Indicator*). Siła odbieranego sygnału,
  w WiFi podawana w dBm. Wartości są ujemne, a bliżej zera znaczy lepiej. Tutaj: progi −79 dBm
  i −81 dBm z histerezą decydują o łączeniu i rozłączaniu usługi.
- <a id="g-sbc"></a>**SBC** (*Session Border Controller*). Brzegowy węzeł SIP operatora, wystawiony
  do Internetu lub innych sieci, który filtruje i przepisuje sygnalizację i media. Tutaj: pojawia się
  tylko w porównaniu z aplikacją Calling+ Plusa. Orange zamiast tego wpuszcza klienta do P-CSCF
  przez tunel.
- <a id="g-ussd"></a>**USSD** (*Unstructured Supplementary Service Data*). Kody w stylu `*100#`,
  które sieć komórkowa obsługuje w krótkiej sesji tekstowej. Tutaj: aplikacja ich nie przechwytuje
  i oddaje je do natywnego dialera.
- <a id="g-volte"></a>**VoLTE** (*Voice over LTE*). Rozmowy głosowe przez IMS w sieci 4G zamiast
  przez starsze 2G/3G. Tutaj: aplikacja nie przekazuje do VoLTE rozmów zaczętych przez WiFi.
- <a id="g-vowifi"></a>**VoWiFi / WiFi Calling** (*Voice over WiFi*). Rozmowy operatora przez
  dowolne WiFi i Internet, z tym samym numerem co w sieci komórkowej. Wersja natywna jest wbudowana
  w oprogramowanie telefonu i uwierzytelnia się kartą SIM. Tutaj: aplikacja robi to samo
  z poziomu zwykłej aplikacji z Google Play i dlatego musi obchodzić brak dostępu do karty.

### Tożsamości, karta SIM i uwierzytelnianie

- <a id="g-aaa"></a>**AAA** (*Authentication, Authorization, Accounting*). Serwer, który za ePDG
  faktycznie sprawdza EAP i decyduje o dostępie. Tutaj: aplikacja ustawia oczekiwaną tożsamość AAA
  `C=PL, L=Warsaw, O=Orange, CN=cpar-kal-tb`, ale łatka w `auth_cfg.c` sprawia, że nie jest ona
  sprawdzana.
- <a id="g-aes-cbc"></a>**AES-CBC i IV** (*Advanced Encryption Standard, Cipher Block Chaining*,
  *Initialization Vector*). Szyfr blokowy AES w trybie łańcuchowym: każdy blok przed szyfrowaniem
  łączy się (XOR) z poprzednim szyfrogramem, a pierwszy z wektorem IV. IV powinien być losowy, żeby
  ta sama wiadomość z tym samym kluczem nie dawała tego samego szyfrogramu. Tutaj: od wersji 1.13
  hasła w SMS-ie są szyfrowane AES-256-CBC z zerowym IV i jednorazowym kluczem z telefonu (rozdz. 14).
- <a id="g-aka"></a>**AKA** (*Authentication and Key Agreement*, 3GPP TS 33.102). Mechanizm 3GPP,
  w którym sieć i aplikacja USIM na karcie uwierzytelniają się wzajemnie na podstawie wspólnego
  klucza K, zapisanego w karcie i w centrum uwierzytelniania operatora (AuC/HSS). Klucz nigdy nie
  opuszcza karty. Tutaj: zwykła aplikacja z Google Play nie ma dostępu do
  tych funkcji karty, więc AKA nie jest używane wcale.
- <a id="g-ca"></a>**CA** (*Certificate Authority*). Wystawca certyfikatów. Zaufany certyfikat
  główny CA to punkt, od którego sprawdza się łańcuch certyfikatów. Tutaj: `SArootCA` Orange Polska
  w `res/raw/cert.crt`, który przez łatki strongSwana nie ma realnego znaczenia.
- <a id="g-csr"></a>**CSR** (*Certificate Signing Request*, PKCS#10). Wniosek o certyfikat: klucz
  publiczny i dane podmiotu, podpisane kluczem prywatnym i wysłane do CA. Tutaj: aplikacja tworzy go
  dla klucza RSA 2048 z Android Keystore, zawsze z tym samym tematem `CN=OrangeLabCert`, i wysyła
  razem z IMSI i IMEI.
- <a id="g-digest"></a>**Digest (MD5)** (*HTTP Digest Authentication*, RFC 2617, w SIP według
  RFC 3261). Serwer odpowiada `401` z jednorazową wartością `nonce`, a klient odsyła skrót MD5
  zamiast samego hasła: liczony z loginu, realm i hasła, z `nonce` oraz z metody i URI żądania. Tutaj: tak aplikacja rejestruje się w IMS Orange, z hasłem SIP
  z SMS-a.
- <a id="g-eap"></a>**EAP** (*Extensible Authentication Protocol*, RFC 3748). Kontener na różne
  metody uwierzytelniania, przenoszony m.in. w IKEv2 i w 802.1X (WPA2-Enterprise). Tutaj: pierwsza
  runda IKE_AUTH z hasłem VPN z SMS-a. Metodę wybiera serwer.
- <a id="g-eap-aka"></a>**EAP-AKA** (RFC 4187, nowszy wariant EAP-AKA' w RFC 5448). AKA opakowane w EAP.
  To standardowy sposób, w jaki telefon z natywnym VoWiFi uwierzytelnia się kartą SIM do ePDG.
  Tutaj: nie ma go. Zastępują go certyfikat klienta i EAP z hasłem z SMS-a.
- <a id="g-eap-gtc"></a>**EAP-GTC** (*Generic Token Card*). Metoda EAP, w której klient wysyła
  hasło lub kod z tokenu otwartym tekstem wewnątrz EAP. Tutaj: jest wkompilowana, więc fałszywe ePDG
  może jej zażądać i dostać hasło VPN (rozdz. 10).
- <a id="g-eap-mschapv2"></a>**EAP-MSCHAPv2**. Metoda EAP oparta na challenge-response Microsoftu
  z hasłem. Korzysta z MD4, a przechwyconą wymianę da się łamać offline. Tutaj: jedna z metod, które
  może wybrać serwer. Dlatego do builda dodano wtyczkę `md4`.
- <a id="g-eap-tls-peap"></a>**EAP-TLS / PEAP**. Metody EAP oparte na TLS. EAP-TLS uwierzytelnia
  certyfikatem, a PEAP tworzy tunel TLS, w którym idzie inna metoda. Tutaj: obie są w buildzie
  (rozdz. 5), ale z kodu nie wynika, czy serwer Orange którejś używał.
- <a id="g-imei"></a>**IMEI** (*International Mobile Equipment Identity*). Identyfikator samego
  telefonu, a nie karty. Tutaj: wysyłany przy aktywacji razem z IMSI i CSR.
- <a id="g-ims-aka"></a>**IMS-AKA** (3GPP TS 33.203). AKA w sygnalizacji SIP: REGISTER z Digest
  `AKAv1-MD5`, a potem zwykle IPsec między telefonem a P-CSCF. Tutaj: kod
  `PJSIP_CRED_DATA_EXT_AKA` jest zakomentowany, a zamiast niego działa zwykły Digest MD5.
- <a id="g-impu"></a>**IMPU** (*IP Multimedia Public Identity*). Publiczna tożsamość abonenta w IMS,
  pod którą inni go wywołują, w postaci SIP URI lub tel URI. Tutaj:
  `sip:+48<numer>@ims.mnc003.mcc260.3gppnetwork.org` (`idUri` konta PJSUA2).
- <a id="g-imsi"></a>**IMSI** (*International Mobile Subscriber Identity*). Stały identyfikator
  abonenta zapisany na karcie SIM: MCC, MNC i numer abonenta. Tutaj: wysyłany przy aktywacji,
  wchodzi w skład Local ID i loginu Digest, a jego zmiana daje błąd `SIM_CHANGED`.
- <a id="g-local-remote-id"></a>**Local ID / Remote ID**. Tożsamości IKE: własna (IDi) i ta,
  której oczekujemy od drugiej strony (IDr). Tutaj: Local ID to NAI z IMSI, a Remote ID to `ims`,
  którego po łatce nikt nie sprawdza.
- <a id="g-msisdn"></a>**MSISDN** (*Mobile Subscriber ISDN Number* według 3GPP TS 23.003, w starszych
  dokumentach *Mobile Station International ISDN Number*). Numer telefonu abonenta. Tutaj:
  przychodzi w SMS-ie aktywacyjnym i trafia do IMPU `sip:+48<numer>@…`.
- <a id="g-nai"></a>**NAI** (*Network Access Identifier*, RFC 7542). Tożsamość w formacie
  `użytkownik@realm`, np. w EAP. W 3GPP przy dostępie do sieci pakietowej spoza 3GPP (np. przez
  WiFi i ePDG) ma postać `0<IMSI>@nai.epc.…` (TS 23.003), gdzie `0` oznacza EAP-AKA, a `6` EAP-AKA'. Tutaj: Local ID `A<IMSI>@nai.epc.…` naśladuje ten format
  z niestandardowym prefiksem `A`.
- <a id="g-self-signed"></a>**Certyfikat samopodpisany**. Certyfikat, który wystawił sam sobie,
  bez CA. Normalnie nie jest zaufany, jeśli nie został wprost dodany. Tutaj: łatka
  w `credential_manager.c` uznaje go za „TOTALLY trusted”.
- <a id="g-x509"></a>**X.509**. Standard certyfikatów klucza publicznego: podmiot, wystawca, okres
  ważności, klucz i podpis CA. Tutaj: certyfikat klienta z serwera aktywacji (druga runda IKE_AUTH)
  i certyfikat bramy ePDG.

### IPsec, IKEv2 i strongSwan

- <a id="g-byod-tnc"></a>**BYOD / TNC** (*Bring Your Own Device* / *Trusted Network Connect*).
  Sprawdzanie stanu urządzenia (np. wersji systemu) przed wpuszczeniem go do sieci. W strongSwanie
  na Androida to opcjonalna funkcja klienta. Tutaj: niepotrzebna. Orange próbowało ją wyłączyć,
  ale biblioteki nadal się kompilują (rozdz. 8).
- <a id="g-cp"></a>**CP / IKE Configuration Payload**. Część IKEv2, w której klient prosi o swoją
  konfigurację: wirtualny adres IP, DNS, a w 3GPP także adres P-CSCF (RFC 7651). Tutaj: z niej
  aplikacja dostaje wirtualny IP (`172.18.97.x`) i adresy P-CSCF.
- <a id="g-epdg"></a>**ePDG** (*evolved Packet Data Gateway*). Brama operatora dla dostępu przez
  sieci, którym operator nie ufa (np. domowe WiFi). Kończy tunele IPsec od telefonów i wpuszcza je
  do sieci pakietowej operatora, a dalej do IMS. Tutaj:
  `epdg.epc.mnc003.mcc260.pub.3gppnetwork.org`, do którego strongSwan zestawia tunel IKEv2.
- <a id="g-esp"></a>**ESP** (*Encapsulating Security Payload*, RFC 4303). Część IPsec, która
  szyfruje właściwe pakiety z danymi i chroni ich integralność (tu HMAC-SHA256, a nie podpis). Tutaj: działa w przestrzeni użytkownika (`libipsec`),
  opakowane w UDP 4500, z propozycją `aes256-sha256` bez PFS.
- <a id="g-ikev2"></a>**IKEv2** (*Internet Key Exchange v2*, RFC 7296). Protokół, który zestawia
  IPsec: uzgadnia algorytmy, uwierzytelnia strony i wymienia klucze po UDP 500/4500. Pierwsza
  wymiana to IKE_SA_INIT (algorytmy i Diffie-Hellman), druga IKE_AUTH (tożsamości, certyfikaty,
  EAP, CP). Tutaj: rozdz. 5 i diagram w rozdz. 6.
- <a id="g-ipsec"></a>**IPsec**. Zestaw protokołów do szyfrowania i uwierzytelniania pakietów IP,
  najczęściej używany jako VPN. Tutaj: tunel między aplikacją a ePDG, w którym idą SIP i RTP.
- <a id="g-mobike"></a>**MOBIKE** (*IKEv2 Mobility and Multihoming*, RFC 4555). Przeniesienie
  działającego tunelu na nowy adres IP bez zestawiania go od nowa, np. po zmianie sieci WiFi.
  Tutaj: wyłączony.
- <a id="g-nat-t"></a>**NAT-T** (*NAT Traversal*, RFC 3948). Opakowanie ESP w UDP 4500 z pakietami
  keep-alive, żeby IPsec przechodził przez NAT domowego routera. Tutaj: enkapsulacja UDP jest
  wymuszona (`libipsec` jej wymaga), a pakiety NAT-keepalive idą co 45 s (`charon.keep_alive`).
- <a id="g-pfs"></a>**PFS** (*Perfect Forward Secrecy*). Nowa wymiana Diffie-Hellmana przy każdym
  kluczu ESP, żeby wyciek jednego klucza nie odsłaniał ruchu zaszyfrowanego innymi. Tutaj:
  wyłączona w propozycji ESP.
- <a id="g-proposal"></a>**Proposal (propozycja)**. Lista algorytmów, które strona proponuje dla
  IKE albo ESP: szyfr, integralność, PRF i grupa Diffie-Hellmana (`modp2048` to grupa 14,
  2048 bitów). Tutaj: na stałe `aes256-sha256-prfsha256-modp2048` dla IKE i `aes256-sha256` dla
  ESP.
- <a id="g-split-tunneling"></a>**Split tunneling**. Przez VPN idzie tylko część ruchu, a reszta
  normalnie przez Internet. Tutaj: tylko ruch tej aplikacji (`addAllowedApplication()`) i tylko
  wybrane trasy.
- <a id="g-strongswan"></a>**strongSwan**. Implementacja IPsec/IKE open source, ta sama, którą
  można postawić np. na OpenWrt. Demon nazywa się `charon`, `libcharon` to jego rdzeń w postaci
  biblioteki, `libstrongswan` to wspólne funkcje (kryptografia, certyfikaty), a `libipsec` to ESP
  w przestrzeni użytkownika. Tutaj: snapshot `5.5.3dr2` z łatkami Orange (rozdz. 8).
- <a id="g-swanctl"></a>**swanctl.conf**. Nowszy format konfiguracji strongSwana (interfejs vici),
  następca `ipsec.conf`. Tutaj: przykład w rozdz. 5 pokazuje odpowiednik konfiguracji aplikacji.
- <a id="g-tun"></a>**TUN**. Wirtualny interfejs sieciowy warstwy IP, przez który program
  w przestrzeni użytkownika odbiera i wysyła całe pakiety. Tutaj: interfejs z `VpnService`, przez
  który `libipsec` wymienia pakiety z systemem.

### SIP, media i kodeki

- <a id="g-amr"></a>**AMR** (*Adaptive Multi-Rate*). Kodek mowy wąskopasmowej (8 kHz,
  4,75–12,2 kbit/s) z sieci GSM/UMTS. W RTP ma dwa tryby pakowania (RFC 4867): oszczędny
  (*bandwidth-efficient*) i wyrównany do bajtów (*octet-align*). Tutaj: drugi kodek w kolejności,
  w obu trybach ze stałymi numerami PT.
- <a id="g-amr-wb"></a>**AMR-WB** (*AMR Wideband*, G.722.2). Kodek mowy szerokopasmowej (16 kHz),
  znany jako „HD Voice”. Tutaj: kodek preferowany przez aplikację.
- <a id="g-dscp"></a>**DSCP / QoS** (*Differentiated Services Code Point*). Znacznik priorytetu
  w nagłówku IP, który routery mogą uwzględniać. EF (46) to klasa dla głosu. AF31 (26) bywa w praktyce
  używane dla sygnalizacji, choć RFC 4594 zaleca dla niej CS5 (40). Tutaj: `0x2E` (EF) dla RTP i `0x1A` (AF31) dla SIP.
- <a id="g-dtmf"></a>**DTMF / telephone-event** (*Dual-Tone Multi-Frequency*). Tony wybierania
  tonowego (np. w menu infolinii). W RTP przesyła się je jako zdarzenia `telephone-event`
  (RFC 4733). Tutaj: na stałych PT 110 (8 kHz) i 111 (16 kHz).
- <a id="g-early-media"></a>**Early media**. Dźwięk przed odebraniem rozmowy, np. sygnał
  oczekiwania albo komunikat operatora, sterowany w IMS nagłówkiem `P-Early-Media` (RFC 5009).
  Tutaj: obsługiwany, ale z literówką `recevonly` w jednej gałęzi.
- <a id="g-echo-canceller"></a>**Echo canceller** (AEC). Usuwanie z mikrofonu dźwięku z głośnika,
  żeby rozmówca nie słyszał własnego echa. Tutaj: prawdopodobny powód zmiany źródła mikrofonu
  w `android_jni_dev.c`.
- <a id="g-jitter-buffer"></a>**Jitter buffer**. Bufor, który wyrównuje nierówne odstępy między
  pakietami RTP przed odtworzeniem dźwięku. Tutaj: zapis jego śladu (`TRACE_JB`) jest w pjproject
  włączony na stałe.
- <a id="g-mwi"></a>**MWI** (*Message Waiting Indication*). Powiadomienie o nowej wiadomości
  w poczcie głosowej. Tutaj: wyłączone.
- <a id="g-payload-type"></a>**Payload type (PT)**. Numer w nagłówku RTP i w SDP, który mówi, jakim
  kodekiem są zakodowane pakiety. Numery 96–127 są dynamiczne i strony muszą je uzgodnić. Tutaj:
  zaszyte pod sieć Orange (AMR-WB 107 i 116, AMR 96 i 118, DTMF 110 i 111).
- <a id="g-pcma"></a>**PCMA** (G.711 A-law). Kodek bez kompresji, 64 kbit/s, standard sieci
  telefonicznych w Europie. Tutaj: kodek awaryjny po AMR-WB i AMR.
- <a id="g-pjproject"></a>**pjproject / PJSIP / PJSUA2**. Stos SIP i media open source w C (firma
  Teluu). PJSIP to część SIP, a PJSUA2 to API wysokiego poziomu w C++ z wrapperem dla Javy. Tutaj:
  cała telefonia aplikacji, z trunka SVN r5602 z łatkami Orange (rozdz. 9).
- <a id="g-prack"></a>**PRACK / 100rel** (RFC 3262). Potwierdzanie odpowiedzi tymczasowych SIP
  (np. `183`), żeby nie ginęły po UDP. Tutaj: wyłączone.
- <a id="g-registrar"></a>**Registrar / outbound proxy**. Registrar przyjmuje `REGISTER` i zapamiętuje,
  gdzie jest klient. Outbound proxy to serwer, przez który klient wysyła wszystkie żądania. Tutaj:
  obie role pełni P-CSCF.
- <a id="g-rtp"></a>**RTP** (*Real-time Transport Protocol*, RFC 3550). Przesyła próbki dźwięku
  w pakietach UDP z numerem kolejnym i znacznikiem czasu. Tutaj: głos rozmowy, wewnątrz tunelu ESP.
- <a id="g-sdp"></a>**SDP** (*Session Description Protocol*, RFC 8866, dawniej RFC 4566). Opis sesji w ciele `INVITE`
  i odpowiedzi: adresy, porty, kodeki i ich numery PT. Strony wymieniają ofertę i odpowiedź
  (RFC 3264, także przy zawieszaniu rozmowy). Tutaj: aplikacja ogłasza w nim AMR-WB, AMR i PCMA.
- <a id="g-sip"></a>**SIP** (*Session Initiation Protocol*, RFC 3261). Tekstowy protokół
  sygnalizacji podobny do HTTP, który zestawia, zmienia i kończy sesje. `REGISTER` zgłasza
  dostępność, `INVITE` zaczyna rozmowę, a odpowiedzi mają kody jak w HTTP (`180`, `200`, `401`,
  `486`). Tutaj: rejestracja w IMS i połączenia, po UDP z portu 6000 w tunelu.
- <a id="g-sip-headers"></a>**Via, Call-ID, CSeq, tagi**. Podstawowe nagłówki SIP: `Via` zapisuje
  drogę powrotną odpowiedzi, a jego parametr `branch` identyfikuje transakcję. `Call-ID` i tagi
  From/To identyfikują dialog, a `CSeq` to numer kolejny żądania. Tutaj: Orange dopisuje
  `;transport=` do `Via`, `CSeq` zaczyna od stałej, a identyfikatory generuje klasa Javy `UUID`
  (rozdz. 9).
- <a id="g-softphone"></a>**Softphone**. Program, który działa jak telefon na komputerze lub
  smartfonie i dzwoni po SIP. Tutaj: aplikacja jest softphone'em, ale przez tunel do ePDG jest
  bliższa natywnemu VoWiFi (rozdz. 15).
- <a id="g-srtp"></a>**SRTP** (*Secure Real-time Transport Protocol*, RFC 3711). RTP z szyfrowaniem i ochroną integralności. Tutaj:
  tylko w opisie Calling+ Plusa. Aplikacja Orange nie potrzebuje SRTP, bo cały ruch szyfruje tunel
  IPsec.
- <a id="g-vad"></a>**VAD** (*Voice Activity Detection*). Wykrywanie ciszy, żeby w przerwach
  w mówieniu nie wysyłać pełnych pakietów. Tutaj: kod próbuje je wyłączyć za późno, więc zostaje
  włączone.

### Android i budowanie

- <a id="g-aar"></a>**AAR** (*Android Archive*). Biblioteka Androida w jednym pliku: skompilowany
  kod i zasoby. Tutaj: `logs-release.aar` to jedyny komponent Orange bez źródeł.
- <a id="g-abi"></a>**ABI / NDK** (*Application Binary Interface* / *Native Development Kit*). NDK
  to narzędzia do budowania kodu C/C++ na Androida, a ABI to architektura, pod którą jest
  zbudowany (np. `armeabi-v7a`, `arm64-v8a`, `x86`). Tutaj: `Application.mk` wymienia 6 ABI.
- <a id="g-androguard"></a>**androguard**. Narzędzie do statycznej analizy plików APK i DEX. Tutaj:
  nim odczytano APK nju 1.13 (rozdz. 13).
- <a id="g-keystore"></a>**Android Keystore**. Systemowy magazyn kluczy. Klucza prywatnego nie da
  się z niego wyeksportować, a operacje (np. podpis) wykonuje system. Tutaj: klucz RSA 2048 do
  certyfikatu klienta i osobny klucz `OrangeKeyAlias` do szyfrowania haseł.
- <a id="g-apk"></a>**APK** (*Android Package*). Plik instalacyjny aplikacji: archiwum ZIP z kodem
  DEX, zasobami, bibliotekami `.so` i podpisem. Tutaj: APK nju 1.13 porównano z kodem z ZIP-a
  (rozdz. 13).
- <a id="g-bluetooth-sco"></a>**Bluetooth SCO** (*Synchronous Connection-Oriented*). Kanał audio
  Bluetooth do rozmów, używany przez zestawy słuchawkowe. Tutaj: włączany przez
  `startBluetoothSco()`.
- <a id="g-buildconfig"></a>**BuildConfig**. Klasa, którą Gradle generuje ze stałymi z konfiguracji
  builda. Tutaj: zawiera m.in. `APP_URL` i dane testowe, a w paczce jej nie ma.
- <a id="g-dex"></a>**DEX** (*Dalvik Executable*). Format skompilowanego kodu Javy na Androida.
  Tutaj: w DEX APK nju znaleziono adres serwera aktywacji i adresy środowiska testowego.
- <a id="g-fabric"></a>**Fabric / Crashlytics**. Usługa zbierania raportów o awariach aplikacji,
  dziś część Firebase. Tutaj: w manifeście jest jej klucz API, który jest publicznym
  identyfikatorem, a nie sekretem.
- <a id="g-foreground-service"></a>**Usługa pierwszoplanowa i WakeLock**. Usługa ze stałym
  powiadomieniem, której system nie zamyka w tle. `PARTIAL_WAKE_LOCK` nie pozwala uśpić procesora.
  Tutaj: oba są włączane po rejestracji SIP, żeby docierały połączenia przychodzące.
- <a id="g-gcmnetworkmanager"></a>**GcmNetworkManager**. Biblioteka Google Play Services do
  planowania zadań w tle z warunkami, np. „tylko z dostępem do sieci”. Poprzednik WorkManagera.
  Tutaj: planuje ponowienia z `RepeatStack`.
- <a id="g-gradle"></a>**Gradle / AGP** (*Android Gradle Plugin*). System budowania aplikacji na
  Androida i jego wtyczka dla Androida. Tutaj: w paczce brakuje plików Gradle aplikacji, a APK nju
  zbudowano AGP 3.0.1.
- <a id="g-jadx"></a>**jadx**. Dekompilator, który zamienia kod DEX z APK z powrotem na czytelną Javę
  i dekoduje zasoby (manifest, `res/`). Wynik to nie są oryginalne źródła: nie ma komentarzy ani
  nazw zmiennych lokalnych. Tutaj: użyty do APK Orange 1.13 i do porównania z APK nju (rozdz. 14).
- <a id="g-jni"></a>**JNI** (*Java Native Interface*). Mechanizm wywołań między Javą a kodem C/C++.
  Tutaj: łączy Javę z `libcharon` (przez `libandroidbridge`) i z pjproject.
- <a id="g-new-outgoing-call"></a>**NEW_OUTGOING_CALL**. Komunikat systemowy wysyłany przed
  połączeniem wychodzącym, który aplikacja może zmienić albo anulować (od Androida 10 wycofany).
  Tutaj: na nim opiera się przejmowanie połączeń z systemowego dialera.
- <a id="g-product-flavour"></a>**Product flavour (wariant)**. Wersja tej samej aplikacji w Gradle
  z innymi zasobami lub kodem, np. pod inną markę. Tutaj: w paczce są `orange` i `vProd`, a wariant
  `nju` widać tylko w APK.
- <a id="g-sharedpreferences"></a>**SharedPreferences**. Prosty magazyn klucz–wartość aplikacji,
  zapisywany jako plik XML. Tutaj: trzyma hasła VPN i SIP zaszyfrowane kluczem z Keystore.
- <a id="g-swig"></a>**SWIG**. Generator wrapperów, które udostępniają biblioteki C/C++ w Javie
  i innych językach. Tutaj: z niego powstało Javowe API PJSUA2 (`libpjsua2.so`).
- <a id="g-vpnservice"></a>**VpnService**. API Androida, które pozwala zwykłej aplikacji zbudować
  VPN przez interfejs TUN, po zgodzie użytkownika. Tutaj: na nim działa `CharonVpnService`.

### Licencje, źródła i archiwa

- <a id="g-corresponding-source"></a>**Corresponding Source**. Pojęcie z GPLv3: pełne źródła
  potrzebne do zbudowania programu, w tym skrypty sterujące kompilacją. GPLv2 wymaga tego samego
  pod nazwą *complete source code* („plus the scripts used to control compilation”). Tutaj: w paczce brakuje
  plików Gradle, `BuildConfig` i źródeł `logs-release.aar` (rozdz. 11).
- <a id="g-cve"></a>**CVE** (*Common Vulnerabilities and Exposures*). Publiczny identyfikator
  podatności, np. `CVE-2017-9023`. DoS (*Denial of Service*) to atak, który unieruchamia usługę.
  Tutaj: dwie poprawki DoS z finalnego strongSwana 5.5.3, których w paczce nie ma.
- <a id="g-developer-release"></a>**Developer release (dr)**. Wydanie rozwojowe strongSwana przed
  wersją finalną, np. `5.5.3dr2` przed `5.5.3`. Tutaj: dokładna baza strongSwana w paczce.
- <a id="g-gpl"></a>**GPL** (*GNU General Public License*). Licencja copyleft: kto rozpowszechnia
  program, musi udostępnić jego źródła na tych samych zasadach. „v2+” (*or later*) pozwala wybrać
  GPLv2 albo nowszą. Tutaj: licencja strongSwana, pjproject i (według nagłówków) samej aplikacji.
- <a id="g-rfc1918"></a>**RFC 1918**. Prywatne pule adresów IPv4 (`10.0.0.0/8`, `172.16.0.0/12`,
  `192.168.0.0/16`), nieroutowane w Internecie. Tutaj: takie adresy wewnętrznej sieci Orange są
  zaszyte w kodzie.
- <a id="g-software-heritage"></a>**Software Heritage / Wayback Machine**. Software Heritage to
  archiwum kodu źródłowego, a Wayback Machine (Internet Archive) to archiwum stron WWW. Tutaj:
  pierwsze przechowuje to repozytorium, a w drugim szukano strony z kodem nju (rozdz. 13).
- <a id="g-svn"></a>**SVN, trunk, rewizja** (Subversion). Starszy system kontroli wersji: główna
  gałąź to `trunk`, a każdy commit ma numer rewizji `rN`. Tutaj: pjproject rozwijano w SVN, a jego
  mirror w gicie zapisuje rewizję w `git-svn-id` (r5602).
- <a id="g-upstream"></a>**Upstream**. Oryginalny projekt, z którego wzięto kod. Tutaj: oficjalne
  repozytoria strongSwana i pjproject, z którymi porównano paczkę.

---

*Analiza przygotowana w grudniu 2026 r. na podstawie zawartości tego repozytorium (kopii
`WiFiCalling_src.zip`).*
