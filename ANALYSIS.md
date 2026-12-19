# Analiza kodu źródłowego aplikacji „WiFi Calling” (Orange Polska, 2017)

**English version:** [ANALYSIS.en.md](ANALYSIS.en.md)

Ten dokument opisuje, co znajduje się w mirrorze `WiFiCalling_src.zip` opublikowanym przez Orange Polska
(archiwa z czerwca i lipca 2017 r.): jak działa aplikacja, jakie biblioteki open source wykorzystano
i co dokładnie zmieniono względem ich oficjalnych wersji.

> Analiza statyczna kodu. Niczego nie budowano ani nie uruchamiano. Numery linii i nazwy plików
> odnoszą się do zawartości tego repozytorium.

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
14. [Ciekawostki](#14-ciekawostki)
15. [Jak odtworzyć porównania](#15-jak-odtworzyć-porównania)

---

## 1. W skrócie

- Aplikacja (`pl.orangelabs.wificalling`, w Google Play jako `pl.orange.vowifi`) to **softphone VoWiFi**:
  zestawia tunel **IPsec/IKEv2** do bramy **ePDG** Orange, a w tym tunelu rejestruje się w sieci **IMS**
  po **SIP** i prowadzi rozmowy głosowe przez **RTP** z kodekami **AMR / AMR-WB**.
- Tunel robi **strongSwan** (snapshot `5.5.3dr2`), a SIP i media **pjproject/PJSUA2**
  (trunk SVN r5602, przez Orange oznaczony jako `.5603`, przed wydaniem 2.7). Warstwa Java/Android
  to kod Orange Labs Polska.
- **Uwierzytelnianie nie korzysta z karty SIM (brak EAP-AKA ani IMS-AKA).** Zamiast tego aplikacja
  generuje klucz RSA w Android Keystore, wysyła CSR razem z IMSI i IMEI, dostaje certyfikat, a hasła
  do VPN i SIP przychodzą **SMS-em**. W SIP używany jest zwykły Digest MD5.
- W strongSwanie **wyłączono weryfikację uwierzytelnienia serwera** (bramy ePDG): podpisu,
  łańcucha certyfikatów i tożsamości. Szczegóły w [rozdziale 10](#10-bezpieczeństwo--obserwacje).
- Licencja: GPL (strongSwan i pjproject są na GPLv2+). Paczka nie jest jednak kompletna do zbudowania:
  brakuje plików Gradle, konfiguracji `BuildConfig` i źródeł biblioteki `logs-release.aar`.

## 2. Zawartość paczki

| Archiwum | Data w ZIP | Zawartość | Baza upstream |
|---|---|---|---|
| `pjproject.zip` | 2017-06-13 | Stos SIP/RTP pjproject + wrapper Java (SWIG) | trunk pjproject, SVN **r5602** = commit na GitHubie [`cb37176`](https://github.com/pjsip/pjproject/commit/cb37176f10d963b4186c50ca7f1f7bce9afafa8f) z 2017-06-08 (`git-svn-id: …/trunk@5602`). Orange zmienił `PJ_VERSION_NUM_EXTRA` na `".5603"`, ale samej rewizji r5603 (Video Toolbox, `vid_toolbox.m`) w paczce nie ma |
| `strongswan_release.zip` | 2017-06-13 | Pełne drzewo strongSwan, w tym frontend Androida | tag **`5.5.3dr2`** (developer release z 2017-05-08) |
| `vowifi-app.7z` | 2017-07-21 | Aplikacja Android (Java, zasoby, manifest) | – (kod Orange) |

**Zgodność mirrora z serwerem Orange (sprawdzone 2026-12-15).** `WiFiCalling_src.zip` pobrany tego
dnia z `orange.binaries.pl` ma tę samą zawartość co repozytorium. Liczba plików się zgadza, a treść
jest identyczna. Różnią się tylko końce linii (CRLF w ZIP-ie, LF w gicie) oraz puste katalogi, których
git nie przechowuje. Sumy SHA-256 archiwów z tego dnia:

```
b987bd4e4c2183ca70b1e3f325edb744933fbb673cbe3a8b93f08ec92b9d4347  pjproject.zip
2b32c6490ae374ed17db0c6295d37b4ac5766c7ba858b760785027aa09f20627  strongswan_release.zip
03a439aeff40eaf0f1f64286c709b2a3aaa7edf7fc0485df80850b0877086e7d  vowifi-app.7z
```

Aplikacja ma ok. 27 tys. linii Javy w pakiecie `pl.orangelabs.wificalling` plus zmodyfikowane klasy
`org.strongswan.android.logic.*`. Nie ma w niej plików `build.gradle`, katalogów `jni/` ani gotowych
bibliotek `.so`.

**Pliki binarne, klucze i dane wrażliwe (sprawdzone 2026-12-16).** Przegląd całej paczki pod kątem
publikacji i archiwizacji (np. w Software Heritage):

- Nie ma kluczy do podpisywania APK (`.jks`, `.keystore`), gotowych APK ani bibliotek `.so`.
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
  W kodzie są za to prywatne adresy IP (RFC 1918) sieci testowej i produkcyjnej Orange (rozdz. 3, 6
  i 14) oraz klucz API Fabric/Crashlytics. Ten klucz jest publicznym identyfikatorem aplikacji
  wbudowywanym w każdy APK, a nie sekretem, a sam Fabric został wygaszony w 2020 r.

## 3. Jak to działa – architektura

Analogia z backendu: wyobraź sobie mikroserwis, który najpierw musi zestawić **VPN do sieci firmowej**
(strongSwan ↔ ePDG). Dopiero wewnątrz tego VPN-a widzi **wewnętrzny serwer** (P-CSCF, czyli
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
| Orkiestracja | `service/connection_service/ConnectionService`, `ConnectionState` | maszyna stanów: WiFi → VPN → SIP, ponowienia przez `GcmNetworkManager` |
| Aktywacja | `service/activation_service/*`, `net/requests/*` | CSR, certyfikat, hasła z SMS |
| VPN | `org/strongswan/android/logic/CharonVpnService`, `VpnProfileDataSource`, `SettingsApp` | konfiguracja i start `libcharon` przez JNI (`libandroidbridge`) |
| SIP | `sip/SipService`, `SipLib`, `SipAccountData`, `SipCall` | PJSUA2: konto, rejestracja, połączenia, kodeki |
| Integracja z telefonem | `service/receiver/CallReceiver`, `PhoneCallReceiver`, `SIMCardReceiver` | przechwytywanie połączeń wychodzących (`NEW_OUTGOING_CALL`, priorytet 100000), reakcja na zmianę SIM |

Kilka ciekawych decyzji:

- **Tylko ruch aplikacji idzie przez VPN**: `builder.addAllowedApplication(getPackageName())`.
  Reszta telefonu korzysta z Internetu normalnie (split tunneling na poziomie aplikacji). Do tego
  tunel obejmuje tylko wybrane trasy: trasy od ePDG z prefiksem krótszym niż `/30` są odrzucane
  (`mPrefix < 30`), więc nawet `0.0.0.0/0` od serwera nie przekierowałoby całego ruchu.
- **ESP działa w przestrzeni użytkownika**: Android nie daje aplikacjom dostępu do IPsec w jądrze,
  więc strongSwan szyfruje pakiety sam (`libipsec`) i wymienia je z systemem przez interfejs TUN
  z `VpnService`.
- **Trasy są częściowo zaszyte w kodzie**: w `CharonVpnService` dodawane są stałe podsieci
  `10.80.82.0/24`, `10.70.82.0/24`, `172.18.92.0/24` i `172.18.97.0/24` z komentarzem
  „bez tego nie ma dźwięku” (wewnętrzne adresy media/IMS Orange).
- **Adres P-CSCF przechodzi przez całą warstwę**: strongSwan prosi o atrybut `P_CSCF_IP4_ADDRESS`
  w IKE Configuration Payload (RFC 7651), zapisuje go w ustawieniach `olp.pcscf.serverip`,
  `vpnservice_builder.c` przekazuje go do Javy w `establish(String)`, a Java dodaje trasę `/32`
  do każdego adresu i zapisuje pierwszy jako `sSIPAddress`, którego potem używa konto SIP.
- **Wykrywanie Internetu**: `WifiUtils` sprawdza dostępność przez zapytanie do `https://google.com`.

## 4. Aktywacja konta (provisioning)

To najbardziej „operatorski” i najmniej standardowy fragment. Standard 3GPP zakłada, że telefon
uwierzytelnia się kartą SIM (EAP-AKA w IKEv2 i IMS-AKA w SIP). Aplikacja z Google Play nie ma
dostępu do kryptografii karty SIM, więc Orange zrobiło własny mechanizm:

1. `ProvisioningRequest` wysyła `POST {APP_URL}activateRequest/` z polami `imsi`, `imei` i `csr`
   (żądanie certyfikatu dla klucza RSA 2048 wygenerowanego w **AndroidKeyStore**). CSR jest podpisany
   `SHA256withRSA` i ma ten sam temat dla wszystkich użytkowników:
   `CN=OrangeLabCert, O=Orange, OU=OrangeLabs`. Użytkownika identyfikują więc pola `imsi` i `imei`,
   a nie treść CSR. Ciekawostka: CSR prosi o rozszerzenie `basicConstraints` z `CA:TRUE`.
2. Serwer zwraca w JSON-ie podpisany certyfikat X.509, który trafia do Keystore.
3. Serwer wysyła SMS od nadawcy `WiFiCalling` w formacie `…:numer;hasłoSIP;hasłoVPN`.
   `SmsReceiver` przyjmuje tylko SMS-y od tego nadawcy (jest też awaryjne czytanie
   `content://sms/inbox`), a `ActivationComponentDefault.parseAndSaveSMS()` zapisuje numer MSISDN
   i oba hasła.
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
| Brama (ePDG) | `epdg.epc.mnc003.mcc260.pub.3gppnetwork.org` (FQDN zgodny z 3GPP TS 23.003; MCC 260 = Polska, MNC 03 = Orange) |
| Remote ID | `ims` |
| Local ID | `A<IMSI>@nai.epc.mnc003.mcc260.3gppnetwork.org` (w 3GPP prefiks `0` oznacza EAP-AKA; tu jest niestandardowe `A`) |
| Typ | `ikev2-cert-eap`: dwie rundy uwierzytelnienia (RFC 4739), najpierw EAP z hasłem VPN z SMS, potem certyfikat klienta. Metodę EAP wybiera serwer spośród wbudowanych: MSCHAPv2 (stąd `md4`), GTC, TLS, PEAP |
| Tożsamość EAP | dosłownie `username` (zasób `user_name`). Hasło VPN jest rejestrowane jako sekret EAP zarówno dla `username`, jak i dla Local ID |
| AAA identity | `C=PL, L=Warsaw, O=Orange, CN=cpar-kal-tb` (ustawiane w gałęzi produkcyjnej) |
| Zaufany CA | `res/raw/cert.crt`: `CN=SArootCA, O=Orange Polska` (2017–2037), przekazywany do strongSwana jako jedyny zaufany certyfikat |
| IKE proposal | wyłącznie `aes256-sha256-prfsha256-modp2048` |
| ESP proposal | wyłącznie `aes256-sha256` (bez PFS) |
| MOBIKE | wyłączony (`no_mobike = TRUE`) |
| IPv6 | wyłączony (brak wirtualnego IPv6 i atrybutu P-CSCF IPv6) |
| MTU | 1500 |

Dla porównania z OpenWrt: odpowiednik w `swanctl.conf` wyglądałby mniej więcej tak (poglądowo):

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
- **IMPU** (`idUri`): `sip:+48<numer>@ims.mnc003.mcc260.3gppnetwork.org`
- **Nazwa do Digest**: `<IMSI>a@ims.mnc003.mcc260.3gppnetwork.org`, hasło z SMS. Kod IMS-AKA
  (`PJSIP_CRED_DATA_EXT_AKA`) jest zakomentowany.
- **Registrar/outbound proxy**: pierwszy adres P-CSCF otrzymany z IKE (`sSIPAddress`), np.
  `sip:<P-CSCF>:5060;lr;hide`. Zapasowe `172.18.97.7` (produkcja) albo `172.18.91.245` (test) działa
  tylko, dopóki `sSIPAddress` jest puste, czyli przed zestawieniem tunelu. Jeśli ePDG w ogóle nie
  przyśle P-CSCF, `vpnservice_builder.c` przekazuje dosłowny napis `"null"` (domyślna wartość
  `get_str()`), `sSIPAddress` staje się `"null"` i adres zapasowy nigdy nie zostanie użyty
- **Transport**: UDP na porcie lokalnym 6000 (TCP na 6010), keep-alive co 15 s, rejestracja na 3600 s
- **Nagłówki IMS**: `P-Access-Network-Info: IEEE-802.11`,
  `Accept-Contact: *;+g.3gpp.icsi-ref="urn%3Aurn-7%3A3gpp-service.ims.icsi.mmtel"` (usługa MMTel),
  `P-Early-Media: supported`
- **QoS**: DSCP `0x1A` (AF31) dla SIP i `0x2E` (EF) dla RTP
- **Kodeki**: priorytety AMR-WB > AMR > PCMA, reszta wyłączona
- **User-Agent**: `VoWiFi_<wersja> <pełna wersja pjsip>`
- PRACK (100rel) wyłączony, hold według RFC 3264, MWI wyłączone

Analogia: jeśli tunel IPsec to „VPN do firmy”, to SIP REGISTER jest jak `POST /login` z Basic/Digest
Auth do wewnętrznego API. P-CSCF pełni rolę API Gateway przed całym IMS.

Inne ustawienia stosu (`SipLib.java`): `setMaxCalls(1)`, czyli tylko jedno połączenie naraz (bez
połączeń oczekujących i konferencji). Kod próbuje wyłączyć VAD (`setNoVad(true)`), ale robi to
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
- kody USSD (`*…#`),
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

| Próg | RSSI | Działanie |
|---|---|---|
| `CONNECTION_LEVEL` | > −79 dBm | łącz się z usługą |
| `DISCONNECTION_LEVEL` | < −81 dBm | rozłącz, **chyba że trwa rozmowa** |
| `WEAK_CALL` | < −81 dBm w trakcie rozmowy | wibracja ostrzegawcza (`makeVibrateTone()`, nie częściej niż co 4 s) |

Różnica 2 dB zapobiega „miganiu” usługi na granicy zasięgu. Nie ma przekazania rozmowy do
VoLTE/2G/3G (handover), bo aplikacja z Play Store nie ma do tego dostępu. Gdy WiFi zniknie w trakcie
rozmowy, rozmowa się kończy.

Kontrola Internetu: `WifiUtils` łączy się z `https://google.com`, a tunel startuje dopiero, gdy to
się uda. To typowa ochrona przed captive portalem w hotelu czy na lotnisku.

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
  `RSA/None/PKCS1Padding`) i dopiero potem zapisywane w `SharedPreferences`.
- Przy prośbie o nowe hasło (`newPassword/`) wysyłany jest **SHA-256 starego hasła VPN**, a nie samo
  hasło.
- Ważność certyfikatu aplikacja liczy lokalnie: **96 dni** od otrzymania. Potem sama prosi o nowy
  (`newCertificate/` z nowym CSR).
- Zmiana karty SIM (inne IMSI niż przy aktywacji) daje błąd `SIM_CHANGED`. Wyjęcie karty wyłącza
  usługę (`SIMCardReceiver`).

### Utrzymanie przy życiu

- Po rejestracji SIP usługa przechodzi na pierwszy plan (`startForeground` ze stałym powiadomieniem)
  i trzyma `PARTIAL_WAKE_LOCK`. Inaczej Android uśpiłby proces i połączenia przychodzące by nie
  dochodziły.
- Keep-alive: SIP UDP co 15 s, IKE (NAT-T) co 45 s, rejestracja SIP co 3600 s.
- `BootReceiver` robi coś odwrotnego niż zwykle. Jeśli usługa jest wyłączona, **zabija własny
  proces** po starcie telefonu (`Process.killProcess`). Jeśli jest włączona, nic nie robi, bo samo
  uruchomienie procesu (`App.onCreate`) włącza monitorowanie sieci.

### Dźwięk

`AudioManagerHelper` przełącza tryby `MODE_RINGTONE` → `MODE_IN_COMMUNICATION` → `MODE_NORMAL`,
obsługuje głośnik i słuchawki Bluetooth przez SCO (`startBluetoothSco`). Early media (dźwięk przed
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
rozdz. 15).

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
| `Android.mk` | Próba wyłączenia BYOD: `strongswan_USE_BYOD := false`. W make to nie działa, bo warunek to `ifneq ($(strongswan_USE_BYOD),)` (niepusta wartość), więc biblioteki i wtyczki TNC/BYOD oraz `-DUSE_BYOD` dalej się kompilują. W czasie działania nie są ładowane: `charonservice.c` dodaje je tylko przy `byod` równym true, a profil `ikev2-cert-eap` aplikacji nie ma cechy BYOD. Usunięte `chapoly`, `curve25519`, `eap-md5`. Dodane `md4`, `eap-peap`, `p-cscf` oraz nieistniejąca wtyczka `disable-constraints`. `-DNDEBUG -O2`. |
| `Application.mk` | ABI `armeabi armeabi-v7a arm64-v8a x86 x86_64 mips`, `android-18` |
| `backend/android_service.c` | Stała propozycja IKE i ESP (patrz tabela w rozdz. 5). Brak MOBIKE i IPv6. Obsługa `connection.aaa_identity`. Kolejność: najpierw runda EAP, potem certyfikat. |
| `backend/android_creds.c/.h` | Nowa funkcja `olp_add_shared_from_cert()`: hasło dodawane jako klucz `SHARED_EAP` dla Local ID |
| `charonservice.c` | Logi wyciszone (`ANDROID_DEBUG_LEVEL -1`), 5 retransmisji zamiast 3 |
| `vpnservice_builder.c` | `establish()` w Javie dostaje string z adresami P-CSCF |
| `logic/CharonVpnService.java`, `ui/MainActivity.java` | `establish(String)` z trasami `/32` do P-CSCF, zaszyte `connection.aaa_identity`, `USE_BYOD = false` po stronie Javy |
| `app/build.gradle`, `build.gradle`, `gradle/wrapper/gradle-wrapper.properties` | Build Tools 23.0.3 → 25.0.0, wtyczka Android Gradle 2.2.3 → 2.3.0, Gradle 2.14.1 → 3.3 |

Uwaga: paczka nie zawiera poprawek z finalnego 5.5.3 (2017-05-29), m.in. dla
**CVE-2017-9022** (DoS we wtyczce `gmp`) i **CVE-2017-9023** (DoS w parserze ASN.1 używanym przez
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
| Kodeki | `pjmedia-codec/types.h`, `opencore_amr.c` | Stałe numery payload type pod sieć Orange: AMR (octet-align) = **96**, AMR-WB (octet-align) = **107**, AMR = 118, AMR-WB = 116. Druga para instancji kodeka „OLP” z `octet-align=1`. Nieużywane L16 wyłączone. |
| DTMF | `pjmedia/endpoint.c` | `telephone-event` na stałych PT **110** (8 kHz) i **111** (16 kHz, dla AMR-WB) |
| SIP | `pjsip/sip_msg.c` | Do każdego nagłówka `Via` dopisywany parametr `;transport=<UDP\|TCP>` (wielkimi literami), np. `Via: SIP/2.0/UDP 10.x.x.x:6000;rport;transport=UDP;branch=…`. Warunek `transport.slen >= 0` jest zawsze prawdziwy, a sprawdzenie miejsca w buforze (`size < 14`) nie uwzględnia długości nazwy transportu. |
| SIP | `sip_dialog.c`, `sip_reg.c` | Początkowy CSeq stały (`1` w dialogu, `0` w REGISTER) zamiast losowego |
| Unikalne identyfikatory | `guid_android.c`, `os_core_unix.c`, `guid.h`, `os.h` | `pj_generate_unique_string()` woła klasę Javy `pl.orangelabs.wificalling.util.UUID`, która zwraca `OWCAppSm<wersja>_@` + losowy UUID. Wynik jest obcinany do 36 znaków (`PJ_GUID_STRING_LENGTH`), więc z UUID zostaje tylko część. Ten sam generator tworzy Call-ID, tagi From/To, parametr `branch` w Via i `cnonce` w Digest. Znak `@` jest dozwolony w Call-ID (`word@word` w RFC 3261), a w tagach i `branch` (tokenach) pjsip przy wypisywaniu zamienia go na `%40` (`copy_advance_pair_escape` z `pjsip_TOKEN_SPEC`). Każde wywołanie `pj_generate_unique_string()` tworzy nową globalną referencję JNI do klasy `UUID` (`NewGlobalRef(findClass(...))`) i nigdy jej nie usuwa, więc globalne referencje narastają przez cały czas życia procesu. W `JNI_OnLoad` zapamiętywany jest ClassLoader, żeby `FindClass` działał z wątków natywnych. Zadeklarowana funkcja `O_ChangeCallId()` nie ma nigdzie implementacji. |
| Audio | `android_jni_dev.c` | Źródło mikrofonu `6` (w Androidzie to `VOICE_RECOGNITION`) zamiast `7` (`VOICE_COMMUNICATION`), choć komentarz mówi co innego. Pewnie obejście problemów z echo cancellerem na części urządzeń. |
| Diagnostyka | `pjmedia/stream.c` | `TRACE_JB 1`: próba zapisu śladu jitter buffera do pliku `<nazwa strumienia>.csv`. Prefiks ścieżki jest pusty, więc na Androidzie (katalog bieżący `/`) zapis najpewniej się nie udaje i zostaje tylko wpis w logu. |
| Build | `configure-android`, `config.h` | `-O2 -DNDEBUG`, wycięte `-g`, zaszyta ścieżka deweloperska `/media/cookie/sip/pjsip/trunk/...`, wersja `.5603` |
| SWIG | `pjsip-apps/src/swig/java/android/jni/*.mk` | Nowe pliki do budowania `libpjsua2.so` (gnustl, android-16) |

Analogia: PT (payload type) w SDP jest jak **kod pola w protokole binarnym**. Jeśli druga strona
(tu: sieć IMS Orange) oczekuje AMR-WB pod numerem 107, to klient wysyłający 99 „mówi tym samym
językiem, ale pod złą etykietą”. Stąd zaszyte numery.

## 10. Bezpieczeństwo – obserwacje

Opis dotyczy wersji z 2017 r. i ma charakter dokumentacyjny.

1. **Brak uwierzytelnienia bramy ePDG.** Zmiany w `pubkey_authenticator.c`, `credential_manager.c`
   i `auth_cfg.c` powodują, że klient akceptuje dowolny podpis, dowolny certyfikat (także
   samopodpisany) i dowolną tożsamość po stronie serwera. W praktyce to jak klient HTTPS z
   `TrustManager`, który akceptuje wszystko, i `HostnameVerifier` zwracającym `true`. Szyfrowanie
   jest, ale nie ma pewności, **z kim** się rozmawia. Aplikacja dołącza wprawdzie certyfikat
   `SArootCA` Orange Polska jako zaufany CA, ale przez te zmiany nie ma on znaczenia. Intencję
   potwierdza komentarz w `CharonVpnService.getTrustedCertificates()`:
   `//olp/ currently we don't use root CA and trust our self-signed cert automatically`.
   Atakujący w tej samej sieci WiFi mógłby podszyć się pod ePDG i zobaczyć tożsamość klienta
   (z IMSI) oraz rundę EAP. Klient nie ustala metody EAP (`add_auth_cfg_pw()` nie ustawia
   `AUTH_RULE_EAP_TYPE`), a build zawiera `eap-gtc`. Fałszywe ePDG może więc po prostu poprosić
   o EAP-GTC, a `eap_gtc.c` (`process_peer()`) odpowie hasłem VPN otwartym tekstem. Jeśli serwer
   wybierze EAP-MSCHAPv2, przechwyconą odpowiedź można próbować łamać offline. Samo hasło nie daje
   dostępu do usługi, bo druga runda wymaga certyfikatu klienta z kluczem, który nie opuszcza
   Keystore, a hasło SIP jest osobne. To wniosek z lektury kodu, nie był testowany.
2. **SMS z hasłami jest rozpoznawany tylko po nazwie nadawcy** `WiFiCalling`. Alfanumeryczny
   nadawca SMS nie jest uwierzytelniony, a aplikacja zapisuje numer i hasła z każdego takiego SMS-a,
   niezależnie od stanu aktywacji (`onSMSHasCame()` → `parseAndSaveSMS()`). Fałszywy SMS mógłby więc
   nadpisać zapisane dane i zepsuć usługę, choć nie daje dostępu do cudzego konta.
3. **Błąd pamięci w `olp_save_pcscf_server_ip()`**: `malloc(addr.len)` (4 bajty) i potem `strcpy()`
   z binarnego adresu IP. `strcpy` kopiuje do pierwszego bajtu `0x00`, więc może wyjść poza bufor,
   a przy adresie z oktetem `0` zostawia resztę bufora niezainicjalizowaną. Poprawnie wystarczy `snprintf("%H")` z API strongSwana albo
   `inet_ntop`. Dodatkowo `%d` na `char` daje ujemne liczby dla oktetów >127 na platformach, gdzie
   `char` jest ze znakiem (x86); na ARM `char` jest domyślnie bez znaku.
4. **Brakujące poprawki CVE** w strongSwanie (rozdz. 8), choć ten build nie ładuje podatnych wtyczek.
5. **Słabsze uwierzytelnienie niż standard 3GPP**: hasła z SMS i SIP Digest MD5 zamiast AKA na karcie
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
- **Kompletność „Corresponding Source”** (GPLv2 §3, GPLv3 §1) budzi wątpliwości:
  - brak `build.gradle`, `settings.gradle` i definicji pól `BuildConfig` (`APP_URL`, `CONFIG_PROD`,
    `CONFIG_*`), czyli brak „skryptów sterujących kompilacją”,
  - `aarDependencies/logs-release.aar` (pakiet `pl.orangelabs.log`) jest tylko w postaci binarnej,
  - źródła bibliotek natywnych są w paczce (`libandroidbridge` w drzewie strongSwana, `libpjsua2`
    w pjproject), ale brakuje sposobu ich zbudowania i dołączenia do aplikacji, a także źródeł
    OpenSSL i opencore-amr, które budowa wymaga,
  - opencore-amr jest na licencji Apache 2.0, co FSF uznaje za niezgodne z GPLv2-only. Tu biblioteki
    są „v2 or later”, więc wybór GPLv3 to rozwiązuje.

Nie jest to opinia prawna, tylko lista rzeczy, których brakuje, żeby odtworzyć APK z tej paczki.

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
- **nju mobile** miało własną aplikację. W kodzie są ślady wariantu (product flavour) `nju`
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
narzędziem androguard, niczego nie uruchamiano. Samego APK nie ma w repozytorium.

**To ta sama aplikacja, tylko w wariancie (product flavour) `nju`:**

| Cecha | APK nju 1.13 | ZIP Orange (2017-07-21) |
|---|---|---|
| Pakiet / wersja | `pl.orange.nju.vowifi`, `versionName` 1.13, `versionCode` 5, minSdk 21, targetSdk 26 | `pl.orange.vowifi` (pakiet w manifeście: `pl.orangelabs.wificalling`) |
| Podpis | `CN=Orange_Android_Certificate, OU=Orange, O=Orange, L=London, C=UK`, certyfikat z 2009 r., SHA-256 `B6:7A:FF:CD:…:91:D7:31:0D` | nie dotyczy (sam kod) |
| Kod Javy | `pl.orangelabs.wificalling.*`: 192 z 194 klas głównych z ZIP-a, plus ok. 15 nowych | 194 klasy główne |
| Biblioteki natywne | `libcharon`, `libstrongswan`, `libipsec`, `libandroidbridge`, `libimcv`, `libtnccs`, `libtpmtss`, `libpjsua2`, opencore-amr, `libvo-amrwbenc` (6 ABI) | źródła strongSwan i pjproject |
| ePDG | `epdg.epc.mnc003.mcc260.pub.3gppnetwork.org` | to samo (`SettingsApp`) |
| Serwer aktywacji | `https://acs.orange.pl/` (ciąg w DEX), host certyfikatu `*.orange.pl` | `BuildConfig.APP_URL` (brak w ZIP-ie), host `*.orange.pl` |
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
- Testowej `MainActivityTest` (rozdz. 14) w APK już nie ma, ale w DEX zostały adresy środowiska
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
  uruchomieniu `configure` (por. rozdz. 14 o profilach Gradle starszych niż `5.5.3dr2`).
  Czy w tej wersji też jest łatka `pubkey_authenticator.c` (rozdz. 8), nie sprawdzano.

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

## 14. Ciekawostki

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
- Logger `pl.orangelabs.log` (tylko jako `.aar`) ma własny ekran `ActivityLogs`, dostępny z testowej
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
  naśladuje NAI z 3GPP (`A<IMSI>@nai.epc…`). Brakuje karty SIM: zamiast EAP-AKA jest certyfikat
  klienta z Keystore plus EAP z hasłem z SMS-a, a zamiast IMS-AKA zwykły SIP Digest MD5 (rozdz. 4–6).
  Aplikacja Calling+ Plusa, sądząc po analizie jej APK zrobionej poza tym repozytorium, działa
  inaczej: jak zwykły softphone SIP (najpewniej SIP po TLS i SRTP), który przez internet łączy się
  z SBC/P-CSCF wystawionym do internetu. Analogia z bankowości: natywne VoWiFi to logowanie kartą
  z chipem (SIM/AKA), Plus to klient HTTPS logujący się loginem i hasłem do bramki API, a Orange to
  klient VPN do wewnętrznej sieci banku, który zamiast chipu loguje się certyfikatem i hasłem
  z SMS-a. Tunel jest firmowy, ale tożsamość nie pochodzi z karty.

## 15. Jak odtworzyć porównania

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
```

---

*Analiza przygotowana w grudniu 2026 r. na podstawie zawartości tego repozytorium (kopii
`WiFiCalling_src.zip`).*
