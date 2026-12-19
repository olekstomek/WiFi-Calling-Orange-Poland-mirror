# Source code analysis of the "WiFi Calling" app (Orange Polska, 2017)

**Wersja polska:** [ANALYSIS.md](ANALYSIS.md)

This document describes what the `WiFiCalling_src.zip` mirror published by Orange Polska contains
(archives from June and July 2017): how the app works, which open source libraries it uses, and
exactly what was changed compared with their official versions.

> This is a static code analysis. Nothing was built or run. File names refer to the contents of
> this repository.

## Table of contents

1. [Summary](#1-summary)
2. [Package contents](#2-package-contents)
3. [How it works: architecture](#3-how-it-works-architecture)
4. [Account activation (provisioning)](#4-account-activation-provisioning)
5. [IPsec tunnel to the ePDG (strongSwan)](#5-ipsec-tunnel-to-the-epdg-strongswan)
6. [SIP/IMS telephony (pjproject)](#6-sipims-telephony-pjproject)
7. [How the app behaves in practice](#7-how-the-app-behaves-in-practice)
8. [Changes against upstream: strongSwan](#8-changes-against-upstream-strongswan)
9. [Changes against upstream: pjproject](#9-changes-against-upstream-pjproject)
10. [Security observations](#10-security-observations)
11. [Licensing and GPL compliance](#11-licensing-and-gpl-compliance)
12. [The app's lifecycle in the press](#12-the-apps-lifecycle-in-the-press)
13. [The nju mobile app (APK 1.13)](#13-the-nju-mobile-app-apk-113)
14. [Trivia](#14-trivia)
15. [How to reproduce the comparisons](#15-how-to-reproduce-the-comparisons)

---

## 1. Summary

- The app (`pl.orangelabs.wificalling`, on Google Play as `pl.orange.vowifi`) is a **VoWiFi
  softphone**. It sets up an **IPsec/IKEv2** tunnel to Orange's **ePDG** gateway, registers with the
  **IMS** network over **SIP** inside that tunnel, and carries voice calls over **RTP** with the
  **AMR / AMR-WB** codecs.
- The tunnel is handled by **strongSwan** (snapshot `5.5.3dr2`), SIP and media by
  **pjproject/PJSUA2** (SVN trunk r5602, labelled `.5603` by Orange, before the 2.7 release). The
  Java/Android layer is Orange Labs Poland code.
- **Authentication does not use the SIM card (no EAP-AKA, no IMS-AKA).** Instead the app generates an
  RSA key in the Android Keystore, sends a CSR together with the IMSI and IMEI, receives a
  certificate, and gets its VPN and SIP passwords **by SMS**. SIP uses plain Digest MD5.
- strongSwan was modified to **disable verification of the server's (ePDG's) authentication**:
  signature, certificate chain and identity. Details in [section 10](#10-security-observations).
- Licence: GPL (strongSwan and pjproject are GPLv2+). The package is not complete enough to build,
  though: Gradle files, the `BuildConfig` configuration and the sources of `logs-release.aar` are
  missing.

## 2. Package contents

| Archive | Date in ZIP | Contents | Upstream base |
|---|---|---|---|
| `pjproject.zip` | 2017-06-13 | pjproject SIP/RTP stack + Java wrapper (SWIG) | pjproject trunk, SVN **r5602** = GitHub commit [`cb37176`](https://github.com/pjsip/pjproject/commit/cb37176f10d963b4186c50ca7f1f7bce9afafa8f) from 2017-06-08 (`git-svn-id: …/trunk@5602`). Orange changed `PJ_VERSION_NUM_EXTRA` to `".5603"`, but r5603 itself (Video Toolbox, `vid_toolbox.m`) is not in the package |
| `strongswan_release.zip` | 2017-06-13 | Full strongSwan tree, including the Android frontend | tag **`5.5.3dr2`** (developer release from 2017-05-08) |
| `vowifi-app.7z` | 2017-07-21 | Android app (Java, resources, manifest) | – (Orange code) |

**Mirror matches Orange's server (checked 2026-12-15).** `WiFiCalling_src.zip` downloaded that day
from `orange.binaries.pl` has the same contents as this repository. The file counts match and the
contents are identical. The only differences are line endings (CRLF in the ZIP, LF in git) and empty
directories, which git does not store. SHA-256 checksums of that day's archives:

```
b987bd4e4c2183ca70b1e3f325edb744933fbb673cbe3a8b93f08ec92b9d4347  pjproject.zip
2b32c6490ae374ed17db0c6295d37b4ac5766c7ba858b760785027aa09f20627  strongswan_release.zip
03a439aeff40eaf0f1f64286c709b2a3aaa7edf7fc0485df80850b0877086e7d  vowifi-app.7z
```

The app has about 27k lines of Java in the `pl.orangelabs.wificalling` package plus modified
`org.strongswan.android.logic.*` classes. It contains no `build.gradle` files, no `jni/`
directories and no prebuilt `.so` libraries.

**Binaries, keys and sensitive data (checked 2026-12-16).** A review of the whole package with
publishing and archiving (e.g. in Software Heritage) in mind:

- There are no APK signing keys (`.jks`, `.keystore`), no prebuilt APKs and no `.so`
  libraries. The only `.p12` files are strongSwan test fixtures (`testing/tests/*/net2net-pkcs12/`). The test files `vProd/res/raw/cert_key` and `cert_x509` are empty, and
  `res/raw/cert.crt` is only Orange Polska's public `SArootCA` root certificate.
- The only binary Orange component without source is `aarDependencies/logs-release.aar` (24 KB,
  the `pl.orangelabs.log` logger).
- Keys and certificates in the strongSwan and pjproject trees are upstream test fixtures
  (e.g. `testing/hosts/*/etc/ipsec.d/private/*Key.pem`, `pjlib/build/privkey.pem`,
  `Voip_TemporaryKey.pfx`), byte-identical to the base version. The same goes for
  `gradle-wrapper.jar` and `tests/pjsua/tools/cmp_wav.exe`.
- In the strongSwan tree, `src/frontends/android/build/` holds build leftovers from a developer's
  machine that are not in the upstream tag: `generated/mockable-android-23.jar` (23 MB, a
  Gradle-generated stub of the Android SDK's `android.jar`), `intermediates/dex-cache/cache.xml`
  with local paths, and 51 Gradle build profiles (`android-profile/*.rawproto`).
- Test passwords are not hard-coded; they come from `BuildConfig` fields that are not in the
  package. The code does contain private (RFC 1918) IP addresses of Orange's test and production
  networks (sections 3, 6 and 14) and a Fabric/Crashlytics API key. That key is a public app
  identifier embedded in every APK, not a secret, and Fabric itself was shut down in 2020.

## 3. How it works: architecture

A backend analogy: picture a microservice that first has to open a **VPN into the corporate
network** (strongSwan ↔ ePDG). Only inside that VPN can it see an **internal server** (the P-CSCF,
the "gateway" into IMS). It logs in to it (SIP REGISTER ≈ an API login) and opens an **audio data
stream** (RTP ≈ a WebSocket carrying voice). The operator then sees the phone as if it were on its
cellular network, even though the traffic goes over any WiFi and the Internet.

```
 ┌───────────── Phone (the app) ────────────────┐                ┌──────── Orange ────────┐
 │ UI (Activity*)                               │                │                        │
 │   │                                          │                │                        │
 │ ConnectionService ── WiFi/SIM/VPN/SIP state  │                │                        │
 │   │            │                             │   IKEv2/IPsec  │                        │
 │   │     CharonVpnService (Java) ── JNI ──► libcharon ═══UDP 500/4500═══► ePDG          │
 │   │            ▲  (Android VpnService, TUN)  │   ESP in UDP   │   │                    │
 │   │            │ P-CSCF address from IKE CP  │                │   ▼                    │
 │ SipService ── PJSUA2 (JNI) ── SIP/UDP 6000 ──┼── in tunnel ──►│ P-CSCF ─ IMS core      │
 │                          └── RTP AMR(-WB) ───┼── in tunnel ──►│ media / MGW            │
 │                                              │                │                        │
 │ ActivationComponent ── HTTPS (*.orange.pl) ──┼── outside ────►│ activation server      │
 │ SmsReceiver ◄──────────── SMS "WiFiCalling" ─┼────────────────│ (VPN and SIP passwords)│
 └──────────────────────────────────────────────┘                └────────────────────────┘
```

Main components (`vowifi-app/vowifi-app/app/src/main/java/`):

| Area | Classes | Role |
|---|---|---|
| Startup and UI | `LauncherActivity`, `view/Activity*`, `view/activation_client/*` | activation screen, dialer, call history, contacts (custom "T9" in `t9/`) |
| Orchestration | `service/connection_service/ConnectionService`, `ConnectionState` | state machine: WiFi → VPN → SIP, retries via `GcmNetworkManager` |
| Activation | `service/activation_service/*`, `net/requests/*` | CSR, certificate, passwords from SMS |
| VPN | `org/strongswan/android/logic/CharonVpnService`, `VpnProfileDataSource`, `SettingsApp` | configures and starts `libcharon` over JNI (`libandroidbridge`) |
| SIP | `sip/SipService`, `SipLib`, `SipAccountData`, `SipCall` | PJSUA2: account, registration, calls, codecs |
| Phone integration | `service/receiver/CallReceiver`, `PhoneCallReceiver`, `SIMCardReceiver` | intercepting outgoing calls (`NEW_OUTGOING_CALL`, priority 100000), reacting to SIM changes |

A few interesting design decisions:

- **Only the app's own traffic goes through the VPN**: `builder.addAllowedApplication(getPackageName())`.
  The rest of the phone uses the Internet as usual (per-app split tunnelling). On top of that, the
  tunnel only covers selected routes: routes from the ePDG with a prefix shorter than `/30` are
  dropped (`mPrefix < 30`), so even a `0.0.0.0/0` from the server would not redirect all traffic.
- **ESP runs in user space**: Android gives apps no access to kernel IPsec, so strongSwan encrypts
  packets itself (`libipsec`) and exchanges them with the system through the `VpnService` TUN
  interface.
- **Routes are partly hard-coded**: `CharonVpnService` adds fixed subnets `10.80.82.0/24`,
  `10.70.82.0/24`, `172.18.92.0/24` and `172.18.97.0/24`, with a Polish comment meaning "no audio
  without this" (internal Orange media/IMS addresses).
- **The P-CSCF address travels through every layer**: strongSwan requests the `P_CSCF_IP4_ADDRESS`
  attribute in the IKE Configuration Payload (RFC 7651) and stores it in the `olp.pcscf.serverip`
  setting. `vpnservice_builder.c` passes it to Java in `establish(String)`, and Java adds a `/32`
  route for each address and stores the first one as `sSIPAddress`, which the SIP account then uses.
- **Internet detection**: `WifiUtils` checks connectivity with a request to `https://google.com`.

## 4. Account activation (provisioning)

This is the most "operator-specific" and least standard part. The 3GPP standard assumes the phone
authenticates with its SIM card (EAP-AKA in IKEv2 and IMS-AKA in SIP). A Google Play app has no
access to the SIM card's cryptography, so Orange built its own mechanism:

1. `ProvisioningRequest` sends `POST {APP_URL}activateRequest/` with the fields `imsi`, `imei` and
   `csr` (a certificate signing request for an RSA 2048 key generated in the **AndroidKeyStore**).
   The CSR is signed with `SHA256withRSA` and has the same subject for every user:
   `CN=OrangeLabCert, O=Orange, OU=OrangeLabs`. So the user is identified by the `imsi` and `imei`
   fields, not by the CSR itself. A curiosity: the CSR requests a `basicConstraints` extension with
   `CA:TRUE`.
2. The server returns a signed X.509 certificate in JSON, which goes into the Keystore.
3. The server sends an SMS from the sender `WiFiCalling` in the format `…:number;sipPassword;vpnPassword`.
   `SmsReceiver` only accepts SMS from that sender (with a fallback that reads
   `content://sms/inbox`), and `ActivationComponentDefault.parseAndSaveSMS()` stores the MSISDN and
   both passwords.
4. There are also `newPassword/` and `newCertificate/` endpoints for renewing the passwords and the
   certificate.

Analogy: it works like signing up in a banking app with **device binding**. The device generates its
own key and receives a certificate (a "trusted device"), and a second channel (SMS) proves you control
the phone number. Here the passwords play the role of the SMS code.

Why SMS rather than just the HTTP response? Because an SMS only reaches whoever actually holds the SIM
card, so it ties the account to the card without access to the card's cryptography.

## 5. IPsec tunnel to the ePDG (strongSwan)

Production configuration (`SettingsApp`, `VpnProfileDataSource`, `res/values/strings-settings.xml`):

| Parameter | Value |
|---|---|
| Gateway (ePDG) | `epdg.epc.mnc003.mcc260.pub.3gppnetwork.org` (FQDN per 3GPP TS 23.003; MCC 260 = Poland, MNC 03 = Orange) |
| Remote ID | `ims` |
| Local ID | `A<IMSI>@nai.epc.mnc003.mcc260.3gppnetwork.org` (in 3GPP the `0` prefix means EAP-AKA; here a non-standard `A` is used) |
| Type | `ikev2-cert-eap`: two authentication rounds (RFC 4739), first EAP with the VPN password from SMS, then the client certificate. The server picks the EAP method from the built-in ones: MSCHAPv2 (hence `md4`), GTC, TLS, PEAP |
| EAP identity | literally `username` (resource `user_name`). The VPN password is registered as an EAP secret for both `username` and the Local ID |
| AAA identity | `C=PL, L=Warsaw, O=Orange, CN=cpar-kal-tb` (set in the production branch) |
| Trusted CA | `res/raw/cert.crt`: `CN=SArootCA, O=Orange Polska` (2017–2037), passed to strongSwan as the only trusted certificate |
| IKE proposal | only `aes256-sha256-prfsha256-modp2048` |
| ESP proposal | only `aes256-sha256` (no PFS) |
| MOBIKE | disabled (`no_mobike = TRUE`) |
| IPv6 | disabled (no IPv6 virtual IP and no IPv6 P-CSCF attribute) |
| MTU | 1500 |

For comparison with OpenWrt, the equivalent in `swanctl.conf` would look roughly like this
(illustrative only):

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

## 6. SIP/IMS telephony (pjproject)

Account configuration (`sip/SipAccountData.java`, `SipSettings.java`, `SipLib.java`):

- **Domain / realm**: `ims.mnc003.mcc260.3gppnetwork.org`
- **IMPU** (`idUri`): `sip:+48<number>@ims.mnc003.mcc260.3gppnetwork.org`
- **Digest username**: `<IMSI>a@ims.mnc003.mcc260.3gppnetwork.org`, password from SMS. The IMS-AKA
  code (`PJSIP_CRED_DATA_EXT_AKA`) is commented out.
- **Registrar/outbound proxy**: the first P-CSCF address received over IKE (`sSIPAddress`), e.g.
  `sip:<P-CSCF>:5060;lr;hide`. The fallback to `172.18.97.7` (production) or `172.18.91.245` (test)
  only applies while `sSIPAddress` is empty, i.e. before the tunnel is up. If the ePDG sends no
  P-CSCF at all, `vpnservice_builder.c` passes the literal string `"null"` (the default of
  `get_str()`), `sSIPAddress` becomes `"null"` and the fallback is never used
- **Transport**: UDP on local port 6000 (TCP on 6010), keep-alive every 15 s, registration for 3600 s
- **IMS headers**: `P-Access-Network-Info: IEEE-802.11`,
  `Accept-Contact: *;+g.3gpp.icsi-ref="urn%3Aurn-7%3A3gpp-service.ims.icsi.mmtel"` (MMTel service),
  `P-Early-Media: supported`
- **QoS**: DSCP `0x1A` (AF31) for SIP and `0x2E` (EF) for RTP
- **Codecs**: priority AMR-WB > AMR > PCMA, everything else disabled
- **User-Agent**: `VoWiFi_<version> <full pjsip version>`
- PRACK (100rel) disabled, hold per RFC 3264, MWI disabled

Analogy: if the IPsec tunnel is the "corporate VPN", then SIP REGISTER is like a `POST /login` with
Basic/Digest auth to an internal API. The P-CSCF acts as the API gateway in front of the whole IMS.

Other stack settings (`SipLib.java`): `setMaxCalls(1)`, so only one call at a time (no call waiting
and no conference calls). The code tries to disable VAD (`setNoVad(true)`), but does it **after**
`ep.libInit(epConfig)`, so the setting has no effect and VAD stays enabled by default (in PJSUA
`no_vad` defaults to `false`). The virtual IP address from the tunnel
(`CharonVpnService.sLockalAddress`) is set as the SIP transport's public address. The UDP transport
listens on port 6000 and TCP on 6010.

### Full flow from switching on to a call

```mermaid
sequenceDiagram
    participant U as User
    participant A as App (Java)
    participant C as libcharon (strongSwan)
    participant E as ePDG
    participant P as P-CSCF / IMS
    U->>A: turns the service on
    A->>A: VpnService.prepare() (VPN consent)
    A->>C: initiate(profile: ikev2-cert-eap)
    C->>E: IKE_SA_INIT (aes256-sha256-modp2048)
    C->>E: IKE_AUTH: IDi=A<IMSI>@nai..., IDr=ims, CP(IP4, P-CSCF ×2)
    E-->>C: gateway certificate and AUTH (not actually verified by the client)
    C->>E: EAP, identity "username", VPN password from SMS
    C->>E: second round: client certificate + AUTH (RFC 4739)
    E-->>C: CP: virtual IP, P-CSCF address(es)
    C->>A: establish("172.18.97.x,...") over JNI
    A->>A: /32 routes to P-CSCF + fixed subnets, TUN for this app only
    A->>P: REGISTER (Digest, P-Access-Network-Info: IEEE-802.11)
    P-->>A: 401 → REGISTER with credentials → 200 OK
    U->>A: dials a number in the regular dialer
    A->>P: INVITE (AMR-WB/AMR/PCMA, Accept-Contact: mmtel)
    P-->>A: 180/183 (+ P-Early-Media)
    P-->>A: 200 OK → RTP inside the ESP tunnel
```

## 7. How the app behaves in practice

### Taking over calls from the system dialer

`CallReceiver` listens for `NEW_OUTGOING_CALL` with priority 100000. When the service is connected,
it calls `setResultData(null)`, which **cancels** the cellular call, and places the same call over
SIP instead. It works like a Spring filter (`OncePerRequestFilter`) that intercepts a request before
it reaches the default controller. Exceptions (the call goes over the cellular network):

- emergency numbers from a list (`ShortNumberInfo` from libphonenumber plus a Polish list: 999, 998,
  997, … 19252, 19285, …), and 112 when the cellular network is available,
- USSD codes (`*…#`),
- a number the app itself handed to the native dialer (e.g. when the service is off); the
  `numberToCallNativeDuringNextReceive` mechanism makes sure the app does not intercept its own call,
- an ongoing cellular call.

There is also a workaround for Sony phones on Android 5, which reported a wrong
`CALL_STATE_OFFHOOK` state before `NEW_OUTGOING_CALL` (the `wrongCallState` flag).

It works the other way too. When a cellular call comes in or goes out, the app puts ongoing VoWiFi
calls on hold. Rejecting an incoming call sends `486 Busy Here`.

After a call the app adds an entry to the **system call log** itself (`CallLogUtils`). On Android
7.1+ it sets the `FEATURES_PULLED_EXTERNALLY` flag, and on older versions it writes `0x2`, which is
the same value in both cases (that constant is `0x2`). Semantically the `FEATURES_WIFI` flag (`0x8`)
would fit better, but it only arrived in Android 8.0.

### State machine and WiFi quality

`ConnectionState.updateState()` is a chain of conditions that derives a status (`CONNECTED`,
`CONNECTING`, `CONNECTION_ERROR`, …) and an error (`NO_WIFI`, `WEAK_WIFI`, `NO_INTERNET_CONNECTION`,
`VPN_CERT_OUT_OF_DATE`, `SIM_CHANGED`, `SIP_ERROR`, …) from the state of the VPN, WiFi, SIP, the
certificate and the SIM card. The order of the checks resembles a Spring Boot Actuator health check,
where the first red indicator decides the status.

The WiFi signal thresholds (`WifiSignalLevel`) use **hysteresis**, like a thermostat:

| Threshold | RSSI | Action |
|---|---|---|
| `CONNECTION_LEVEL` | > −79 dBm | connect to the service |
| `DISCONNECTION_LEVEL` | < −81 dBm | disconnect, **unless a call is in progress** |
| `WEAK_CALL` | < −81 dBm during a call | warning vibration (`makeVibrateTone()`, at most every 4 s) |

The 2 dB gap keeps the service from flapping at the edge of coverage. There is no handover of the
call to VoLTE/2G/3G, because a Play Store app has no access to that. If WiFi drops during a call, the
call ends.

Internet check: `WifiUtils` connects to `https://google.com`, and the tunnel only starts once that
succeeds. This is the usual protection against captive portals in hotels or airports.

### Retries with backoff

`RepeatStack` is a stack of intervals scheduled through `GcmNetworkManager` (tasks that only run with
network access):

- **activation**: 60 s, then 2× 300 s, 2× 3600 s, 10,800 s, 60 s,
- **connecting to the service**: 10 s, 30 s, 60 s, 300 s.

It is similar to `@Retryable` with an `ExponentialBackOffPolicy` in Spring Retry, except that the
steps are written out by hand.

### Storing secrets

- The RSA 2048 key for the certificate is created in and stays in the **AndroidKeyStore** (it cannot
  be exported). strongSwan signs with it over JNI (`getUserKey()` returns a Keystore key handle).
- The VPN and SIP passwords are encrypted with a separate RSA key from the Keystore (alias
  `OrangeKeyAlias`, `RSA/None/PKCS1Padding`) before being stored in `SharedPreferences`.
- When requesting a new password (`newPassword/`), the app sends the **SHA-256 of the old VPN
  password**, not the password itself.
- The app tracks certificate validity locally: **96 days** from issuance. After that it requests a
  new one on its own (`newCertificate/` with a new CSR).
- A SIM change (an IMSI different from the one used at activation) produces a `SIM_CHANGED` error.
  Removing the SIM turns the service off (`SIMCardReceiver`).

### Staying alive

- After SIP registration the service moves to the foreground (`startForeground` with a persistent
  notification) and holds a `PARTIAL_WAKE_LOCK`. Otherwise Android would put the process to sleep and
  incoming calls would not arrive.
- Keep-alives: SIP UDP every 15 s, IKE (NAT-T) every 45 s, SIP re-registration every 3600 s.
- `BootReceiver` does the opposite of what you would expect. If the service is off, it **kills its
  own process** after the phone boots (`Process.killProcess`). If the service is on, it does nothing,
  because starting the process (`App.onCreate`) already turns on network monitoring.

### Audio

`AudioManagerHelper` switches between `MODE_RINGTONE` → `MODE_IN_COMMUNICATION` → `MODE_NORMAL` and
handles the speaker and Bluetooth headsets over SCO (`startBluetoothSco`). Early media (audio before
the call is answered, e.g. an operator announcement) is controlled by the `P-Early-Media` header
(RFC 5009) in 180/183 responses.

### Contacts and the "T1000" search

Contact search from the numeric keypad was written from scratch. The package is called `t9`, and the
classes are `T1000Dictionary` and `T1000Entry` (a joke on T9 and the Terminator). The letter-to-digit
mapping includes Polish characters (`ą`→2, `ł`→5, `ś`→7 and so on).

## 8. Changes against upstream: strongSwan

The base is exactly the tag [`5.5.3dr2`](https://github.com/strongswan/strongswan/tree/5.5.3dr2).
Apart from files generated at build time (parsers, man pages, `build/`) and removed `.gitignore`
files, **16 files** have changed content. A plain `diff -rq` reports 19, because it also counts two
upstream symlinks that became plain text files (`README` → `README.md`,
`testing/hosts/winnetou/etc/apache2/conf.d/testresults-as-text`) and `gradlew.bat`, which differs
only in line endings. In addition, 11 upstream files are missing from Orange's ZIP: the test
vectors `test_vectors/sha3.c` and `sha3_shake.c` and 9 recipes in `testing/scripts/recipes/`
(none of them is used in the Android build). The neighbouring tags give more differences:
`5.5.2` 32 files, `5.5.3dr1` 27, `5.5.3dr2` 18 (16 + 2 symlinks), `5.5.3` 235
(`diff -rq --strip-trailing-cr`, section 15).

**Core (libcharon/libstrongswan)**

| File | Change |
|---|---|
| `libcharon/plugins/p_cscf/p_cscf_handler.c` | Stores the received IPv4 P-CSCF addresses in the `olp.pcscf.serverip` setting (comma-separated list). The list is only ever appended to while charon runs. Requests the IPv4 P-CSCF attribute **twice** whenever an IPv4 virtual IP is requested, without the `p-cscf.enable.<conn>` setting that upstream requires (if that setting were on, the original code would reset it to one request). IPv6 is rejected. |
| `libcharon/sa/ikev2/authenticators/pubkey_authenticator.c` | At the end of `process()`, `return status;` is commented out and replaced with `return SUCCESS;`. The function still returns `FAILED`/`INVALID_ARG` when the AUTH payload is missing or uses an unsupported method, but **the result of the signature check (wrong signature, no key found) is ignored**. |
| `libstrongswan/credentials/credential_manager.c` | A self-signed certificate is treated as trusted (log message changed to "is TOTALLY trusted"), and a missing issuer also sets `trusted = TRUE`. |
| `libstrongswan/credentials/auth_cfg.c` | Relaxed constraint checks (`complies()`): neither a mismatched identity (`IDENTITY`, `EAP_IDENTITY`, `AAA_IDENTITY`, `XAUTH_IDENTITY`) nor a mismatched authentication class causes a failure. In practice even the Remote ID `ims` is not enforced. |

**Android frontend (`src/frontends/android/…/jni`)**

| File | Change |
|---|---|
| `Android.mk` | An attempt to disable BYOD: `strongswan_USE_BYOD := false`. It does not work in make, because the condition is `ifneq ($(strongswan_USE_BYOD),)` (non-empty), so the TNC/BYOD libraries and plugins and `-DUSE_BYOD` are still compiled. At runtime they are not loaded: `charonservice.c` adds them only when `byod` is true, and the app's `ikev2-cert-eap` profile has no BYOD feature. Removed `chapoly`, `curve25519`, `eap-md5`. Added `md4`, `eap-peap`, `p-cscf` and a non-existent `disable-constraints` plugin. `-DNDEBUG -O2`. |
| `Application.mk` | ABIs `armeabi armeabi-v7a arm64-v8a x86 x86_64 mips`, `android-18` |
| `backend/android_service.c` | Fixed IKE and ESP proposals (see the table in section 5). No MOBIKE and no IPv6. Support for `connection.aaa_identity`. Order changed: EAP round first, then the certificate. |
| `backend/android_creds.c/.h` | New function `olp_add_shared_from_cert()`: the password is added as a `SHARED_EAP` key for the Local ID |
| `charonservice.c` | Logging silenced (`ANDROID_DEBUG_LEVEL -1`), 5 retransmissions instead of 3 |
| `vpnservice_builder.c` | Java's `establish()` receives a string with the P-CSCF addresses |
| `logic/CharonVpnService.java`, `ui/MainActivity.java` | `establish(String)` with `/32` routes to the P-CSCF, a hard-coded `connection.aaa_identity`, `USE_BYOD = false` on the Java side |
| `app/build.gradle`, `build.gradle`, `gradle/wrapper/gradle-wrapper.properties` | Build Tools 23.0.3 → 25.0.0, Android Gradle plugin 2.2.3 → 2.3.0, Gradle 2.14.1 → 3.3 |

Note: the package does not include the fixes from the final 5.5.3 release (2017-05-29), among them
**CVE-2017-9022** (DoS in the `gmp` plugin) and **CVE-2017-9023** (DoS in the ASN.1 parser used by
the `x509` plugin). The plugin list in `Android.mk` contains neither `gmp` nor `x509` (certificates
are parsed by the `openssl` plugin), so this build does not load the vulnerable plugins. According to
[strongSwan's advisory](https://strongswan.org/blog/2017/05/30/strongswan-vulnerability-(cve-2017-9023).html),
installations without the `x509` plugin are not vulnerable to CVE-2017-9023.

## 9. Changes against upstream: pjproject

The base is SVN trunk **r5602**, which is GitHub commit
[`cb37176`](https://github.com/pjsip/pjproject/commit/cb37176f10d963b4186c50ca7f1f7bce9afafa8f)
(2017-06-08, `git-svn-id: https://svn.pjsip.org/repos/pjproject/trunk@5602`). The version string
`.5603` in `config.h` was set by Orange (upstream has `"-svn"`). Comparing against the neighbouring
commits confirms r5602: r5601 (`fc07f6f`) gives 16 changed files, r5602 gives 15, and r5603
(`d71eeaf`, Video Toolbox for Mac/iOS) gives 22 plus missing `vid_toolbox.h`/`vid_toolbox.m`.
Ignoring `$Id$` keywords and line endings, **15 files** were changed. 14 of them are in the table
below; the 15th, `pjsua-lib/pjsua_acc.c`, only differs in whitespace.

| Area | File | Change |
|---|---|---|
| Codecs | `pjmedia-codec/types.h`, `opencore_amr.c` | Fixed payload type numbers for Orange's network: AMR (octet-align) = **96**, AMR-WB (octet-align) = **107**, AMR = 118, AMR-WB = 116. A second pair of "OLP" codec instances with `octet-align=1`. Unused L16 disabled. |
| DTMF | `pjmedia/endpoint.c` | `telephone-event` on fixed PTs **110** (8 kHz) and **111** (16 kHz, for AMR-WB) |
| SIP | `pjsip/sip_msg.c` | A `;transport=<UDP\|TCP>` parameter (upper case) is appended to every `Via` header, e.g. `Via: SIP/2.0/UDP 10.x.x.x:6000;rport;transport=UDP;branch=…`. The condition `transport.slen >= 0` is always true, and the buffer space check (`size < 14`) ignores the length of the transport name. |
| SIP | `sip_dialog.c`, `sip_reg.c` | Fixed initial CSeq (`1` in dialogs, `0` in REGISTER) instead of a random one |
| Unique identifiers | `guid_android.c`, `os_core_unix.c`, `guid.h`, `os.h` | `pj_generate_unique_string()` calls the Java class `pl.orangelabs.wificalling.util.UUID`, which returns `OWCAppSm<version>_@` + a random UUID. The result is truncated to 36 characters (`PJ_GUID_STRING_LENGTH`), so only part of the UUID survives. The same generator produces the Call-ID, From/To tags, the Via `branch` parameter and the Digest `cnonce`. The `@` is valid in a Call-ID (`word@word` in RFC 3261), while in tags and `branch` (tokens) pjsip escapes it as `%40` when printing (`copy_advance_pair_escape` with `pjsip_TOKEN_SPEC`). Each call of `pj_generate_unique_string()` creates a new JNI global reference to the `UUID` class (`NewGlobalRef(findClass(...))`) and never deletes it, so global references keep piling up during the process's lifetime. `JNI_OnLoad` caches the ClassLoader so that `FindClass` works from native threads. The declared function `O_ChangeCallId()` has no implementation anywhere. |
| Audio | `android_jni_dev.c` | Microphone source `6` (in Android that is `VOICE_RECOGNITION`) instead of `7` (`VOICE_COMMUNICATION`), although the comment says otherwise. Probably a workaround for echo canceller problems on some devices. |
| Diagnostics | `pjmedia/stream.c` | `TRACE_JB 1`: tries to write a jitter buffer trace to `<stream name>.csv`. The path prefix is empty, so on Android (current directory `/`) the write most likely fails and only a log entry remains. |
| Build | `configure-android`, `config.h` | `-O2 -DNDEBUG`, `-g` stripped, a hard-coded developer path `/media/cookie/sip/pjsip/trunk/...`, version `.5603` |
| SWIG | `pjsip-apps/src/swig/java/android/jni/*.mk` | New files for building `libpjsua2.so` (gnustl, android-16) |

Analogy: a PT (payload type) in SDP is like a **field tag in a binary protocol**. If the other side
(here, Orange's IMS network) expects AMR-WB under number 107, a client sending 99 "speaks the same
language under the wrong label". Hence the hard-coded numbers.

## 10. Security observations

This describes the 2017 version and is for documentation purposes.

1. **No authentication of the ePDG gateway.** The changes in `pubkey_authenticator.c`,
   `credential_manager.c` and `auth_cfg.c` make the client accept any signature, any certificate
   (including self-signed ones) and any identity from the server. In practice it is like an HTTPS
   client with a `TrustManager` that accepts everything and a `HostnameVerifier` that returns `true`.
   Traffic is encrypted, but there is no assurance **who** is on the other end. The app does bundle
   Orange Polska's `SArootCA` certificate as a trusted CA, but these changes make it irrelevant. The
   intent is confirmed by a comment in `CharonVpnService.getTrustedCertificates()`:
   `//olp/ currently we don't use root CA and trust our self-signed cert automatically`.
   An attacker on the same WiFi network could impersonate the ePDG and see the client's identity
   (containing the IMSI) and the EAP exchange. The client does not fix the EAP method
   (`add_auth_cfg_pw()` sets no `AUTH_RULE_EAP_TYPE`), and the build includes `eap-gtc`. A fake ePDG
   can therefore simply request EAP-GTC, and `eap_gtc.c` (`process_peer()`) answers with the VPN
   password in plain text. If the server picks EAP-MSCHAPv2 instead, a captured response could be
   attacked offline. That password alone does not give access to the service, because the second
   round needs the client certificate whose key never leaves the Keystore, and the SIP password is
   separate. This follows from reading the code; it was not tested.
2. **The SMS with the passwords is recognised only by its sender name** `WiFiCalling`. An
   alphanumeric SMS sender is not authenticated, and the app stores the number and passwords from
   every such SMS regardless of the activation state (`onSMSHasCame()` → `parseAndSaveSMS()`). A
   spoofed SMS could therefore overwrite the stored data and break the service, although it does not
   give access to someone else's account.
3. **Memory bug in `olp_save_pcscf_server_ip()`**: `malloc(addr.len)` (4 bytes) followed by
   `strcpy()` from a binary IP address. `strcpy` copies up to the first `0x00` byte, so it can write
   past the buffer, or, for an address with a `0` octet, leave the remaining bytes of the buffer
   uninitialised. `snprintf("%H")` from the
   strongSwan API or `inet_ntop` would be correct. In addition, `%d` on a `char` gives negative
   numbers for octets >127 on platforms where `char` is signed (x86); on ARM `char` is unsigned by
   default.
4. **Missing CVE fixes** in strongSwan (section 8), although this build does not load the vulnerable
   plugins.
5. **Weaker authentication than the 3GPP standard**: passwords from SMS and SIP Digest MD5 instead of
   SIM-based AKA. This follows from the limits of a Play Store app rather than from negligence.
6. **IMEI and IMSI are sent** in activation requests, the app reads the SMS inbox, and it requests
   broad permissions (including `PROCESS_OUTGOING_CALLS`, `READ_CALL_LOG`, `CAPTURE_AUDIO_OUTPUT`).
   The last one is a system permission that Android does not grant to Play Store apps anyway.
7. HTTPS host verification in `UrlLoader` checks the certificate against a fixed `*.orange.pl`
   rather than the actual host name. Not a vulnerability, but an unusual pattern.
8. **112 dialled in the app without a cellular network.** When the modem is in the `IN_SERVICE` or
   `EMERGENCY_ONLY` state, 112 goes through the native dialer. In every other state (e.g. airplane
   mode with WiFi on, or no coverage) `SipService.makeCall()` routes 112 to
   `call112EmergencyNumber()`, which is empty in this version of the code
   (`// TODO: 22.05.17 write handle call to 112`), and shows the call screen with `callId = -1`.
   112 dialled in the system dialer is handled by Android itself (an app cannot cancel an
   emergency call via `NEW_OUTGOING_CALL`). `CallReceiver` uses a different condition, though: when
   the modem reports `STATE_OUT_OF_SERVICE`, it also starts its own path, which ends in the same
   empty `call112EmergencyNumber()`. The Google Play description only
   says emergency numbers are handed over to the cellular network, so this is consistent with it,
   but 112 will not work over WiFi.
9. **Typo in early media handling**: the constant `EARLY_MEDIA_RECEIVE_ONLY = "recevonly"` instead of
   `recvonly` (RFC 5009). That branch of the condition never runs.
10. Crash reports (`ExceptionHandler` → `LogOperations.SaveToFile(LogType.CRASH)`) are written to a
   file and sent on (`LogOperations.SendToServer(LogType.CRASH)`); where they go is defined in the
   closed `logs-release.aar`. The app has permission to write to external storage. App logging and full pjsip logs
   (level 6) are only enabled in the developer build (`LOGGING_ENABLED = DEV_MODE`), but the jitter
   buffer trace (`TRACE_JB`) in pjproject is always on.
11. Minor: fixed CSeq, a Fabric/Crashlytics API key in the manifest. The files
    `vProd/res/raw/cert_key` and `cert_x509` are empty, so no keys leaked.

## 11. Licensing and GPL compliance

- **strongSwan**: GPLv2+ (with exceptions for some files). The Android frontend that `CharonVpnService`
  comes from is also GPLv2+.
- **pjproject**: GPLv2+ or a commercial licence from Teluu. Publishing the code suggests Orange used
  the GPL option.
- **Orange's app**: the file headers say **GPLv2+** (with the template phrase "along with Foobar"
  left in), while `res/raw/licenses.html` in the app says **GPLv3+**. That is inconsistent, but both
  are compatible with the GPLv2+ libraries.
- **Completeness of the "Corresponding Source"** (GPLv2 §3, GPLv3 §1) is questionable:
  - no `build.gradle`, `settings.gradle` or definitions of the `BuildConfig` fields (`APP_URL`,
    `CONFIG_PROD`, `CONFIG_*`), i.e. no "scripts used to control compilation",
  - `aarDependencies/logs-release.aar` (package `pl.orangelabs.log`) is only provided in binary form,
  - the sources of the native libraries are in the package (`libandroidbridge` in the strongSwan
    tree, `libpjsua2` in pjproject), but there is no way to build them and bundle them with the app,
    and the OpenSSL and opencore-amr sources the build needs are missing,
  - opencore-amr is Apache 2.0, which the FSF considers incompatible with GPLv2-only. Here the
    libraries are "v2 or later", so choosing GPLv3 resolves that.

This is not legal advice, just a list of what is missing to rebuild the APK from this package.

## 12. The app's lifecycle in the press

The app was a stopgap between the first phones with built-in VoWiFi and the moment almost every
phone had it. Sources: Orange's own pages and press blog, Polish tech media and the Orange
customer forum. Dates from the code and the ZIP come from this repository.

| Date | Event | Source |
|---|---|---|
| 2015-01-28 | Oldest `Created by … on 2015-01-28` tag in the app's Java classes (`ctrl/EditTextNoKeyboard.java`). Only 4 helper classes date from 2015 (also `PhoneNumber`, `OLPPhoneNumberUtils`, `BroadcastHelper`), so they were probably carried over from an earlier project | code |
| 2016-08-12 | Oldest classes of the SIP core (`sip/SipLib`, `SipAccount`, `SipSettings` and others), more than 2 months before Play's native VoWiFi. The remaining `Created by` tags run up to 2017-06-01 | code |
| 2017-02-27 | Orange starts native WiFi Calling (also for nju mobile), at first only on the Samsung Galaxy S7/S7 edge with Orange firmware. Prepaid and nju mobile only in Poland for now | [Antyweb](https://antyweb.pl/wifi-calling-w-orange-i-nju-mobile) |
| 2017-07-21 | `WiFiCalling_src.zip` and `vowifi-app.7z` are packed (ZIP timestamps, HTTP `Last-Modified`): the GPL source is ready **5 days before** the app's release | this repository, section 2 |
| 2017-07-26 | The app appears on Google Play as `pl.orange.vowifi`: Android 5.0+, an Orange SIM, not for phones that already have built-in WiFi Calling (e.g. Galaxy S6/S7/S8), prepaid not usable abroad. At that point 35.5 thousand Orange customers had used WiFi Calling | [Orange press blog](https://biuroprasowe.orange.pl/blog/wifi-calling-dla-prawiekazdego-androida-w-orange/), [GSMONLINE](https://gsmonline.pl/artykuly/wifi-calling-aplikacja-android-orange-jak-korzystac), [Tabletowo](https://www.tabletowo.pl/2017/07/26/wifi-calling-orange-dla-kogo-jak-skorzystac/) |
| ~2017-09-29 | Version 1.12 ("on Friday we released version 1.12", forum post of 2017-10-02) | [Nasz Orange forum](https://nasz.orange.pl/t5/Sie%C4%87-i-dost%C4%99pno%C5%9B%C4%87-us%C5%82ug/archiwum-Aplikacja-WiFi-Calling-nie-dzia%C5%82a/td-p/47374/page/3) |
| 2017-10-04 | A separate app for nju mobile (`pl.orange.nju.vowifi`) | [Antyweb](https://antyweb.pl/wifi-calling-w-nju-moble) |
| end of 2018 | 42 phones with built-in WiFi Calling on Orange's list | [Antyweb](https://antyweb.pl/juz-69-urzadzen-obsluguje-w-orange-wifi-calling-a-73-volte) |
| 2019-03-09 | The app is no longer developed or offered on Google Play | [orange.pl](https://www.orange.pl/view/aplikacja-wifi-calling) |
| 2019-08-14 | 69 phones with built-in WiFi Calling, about 200 thousand customers using WiFi Calling every month | [Antyweb](https://antyweb.pl/juz-69-urzadzen-obsluguje-w-orange-wifi-calling-a-73-volte) |
| 2020-02-20 | End of service for existing app users | [orange.pl](https://www.orange.pl/view/aplikacja-wifi-calling) |
| 2021-05 to 07 | On the Orange forum users confirm that the app will not come back; the accepted answer explains it by phone makers building VoWiFi into their own software | [Nasz Orange forum](https://nasz.orange.pl/t5/Sie%C4%87-i-dost%C4%99pno%C5%9B%C4%87-us%C5%82ug/WiFi-Calling-w-Orange-dlaczego-nie-ma-do-tego-odr%C4%99bnej-aplikacji/td-p/268366) |
| 2024-02-08 | Plus ends its similar app-based "Aplikacyjne Wi-Fi Calling+"; Telepolis mentions Orange's app as an example of the same approach | [Telepolis](https://www.telepolis.pl/wiadomosci/plus-aplikacyjne-wifi-calling-zamkniecie) |

In total the app was on Google Play for about 19.5 months and worked for about 2.5 years. An
analogy from banking: it was like a separate "mobile token" app that a bank publishes before card
payments get built into the phone's wallet, and that it later retires.

What the press and Orange's pages say, set against the code:

- **Android 5.0+** matches the code: per-app VPN (`addAllowedApplication()`) and
  `VpnService.Builder.allowFamily()` only exist from API 21.
- **"Not for phones with built-in WiFi Calling"**: two IMS clients (the system one and the app)
  would compete for the same SIM and number. The production code does not check for this, only
  the Orange IMSI (`26003`). Only the test screen `MainActivityTest.CheckWiFiVolteCalling()` calls
  the hidden `TelephonyManager.isVolteAvailable()` and `isWifiCallingAvailable()` via reflection.
- **Prepaid not usable abroad**: nothing in the code blocks it; the restriction must have been on
  the network side.
- **Emergency calls**: Orange says that within cellular coverage the app hands an emergency call
  over to the cellular network. That matches `CallReceiver`/`OLPPhoneNumberUtils` (section 10,
  item 8): over WiFi alone, 112 does not work.
- **At the edge of WiFi coverage "the phone vibrates"** (orange.pl): in the code the `WEAK_CALL`
  warning is a vibration (`makeTone()` → `AudioManagerHelper.makeVibrateTone()`), and no handover
  to the cellular network exists.
- **nju mobile** had its own app. The code has traces of a `nju` product flavour (comments in
  `FloatingActionButton.java`, `ActivityInit.java`, `colors.xml`, the string "Aby skorzystać z WiFi
  Calling w NJU…"), but the package only contains the `orange` and `vProd` source sets. The nju
  variant's sources were never published, at least not in this ZIP. Section 13 compares
  the nju APK.
- **Why it ended**: built-in VoWiFi authenticates with the SIM card (EAP-AKA in IKEv2, IMS-AKA in
  SIP), which a Play Store app cannot use. The app had to replace that with its own provisioning
  (section 4) and a modified strongSwan (section 10). Once most phones had a built-in IMS client,
  the stopgap had no reason to exist.

### Other Polish operators

| Operator | Built-in (native) VoWiFi | VoWiFi in an operator app | Source |
|---|---|---|---|
| Play | from 2016-10-20, first in Poland: Galaxy S6/S7, Xperia XZ, several LG models; on Android switched on with one free SMS | none found | [CHIP](https://www.chip.pl/2016/10/wi-fi-calling-trafia-do-polski), [play.pl](https://www.play.pl/play-expert/newsy/play-pierwszym-operatorem-w-polsce-z-obsluga-prawdziwego-wi-fi-calling) |
| T-Mobile | from 2016-11-17, launched together with VoLTE, at first only on the Galaxy S6/S6 edge | none found | [Antyweb](https://antyweb.pl/t-mobile-wprowadza-jednoczesnie-vowifi-i-volte) |
| Orange | from 2017-02-27, at first only on the Galaxy S7/S7 edge with Orange firmware | 2017-07-26 to 2020-02-20: this app (plus a separate nju mobile version) | see the table above |
| Plus | not at launch; according to Telepolis, by January 2024 Plus already offered Wi-Fi Calling+ without an extra app | after about 4 years of public tests, opened to all contract customers on 2019-11-18 as the Calling+ app ("Wi-Fi Calling+" in Telepolis); "Aplikacyjne Wi-Fi Calling+" ended on 2024-02-08 | [Antyweb](https://antyweb.pl/po-4-latach-testow-plus-udostepnia-wifi-calling-dla-wszystkich-chetnych), [Telepolis](https://www.telepolis.pl/wiadomosci/plus-aplikacyjne-wifi-calling-zamkniecie) |

Play and T-Mobile went native from the start. Their launch articles stress that no extra app is
needed, and none of the sources checked mentions a VoWiFi app of theirs. That is an absence of
evidence rather than proof, but nothing points the other way. Orange is the only operator that did
both: native first, then the app for phones without built-in support. Plus started with an app and only added native VoWiFi later.

## 13. The nju mobile app (APK 1.13)

A comparison with the `Wifi Calling 1.13` APK from APKPure (SHA-256 `ec6af367…a80cffd7`,
25,373,527 bytes). This is static analysis: the APK was unpacked and read with androguard, nothing
was run. The APK itself is not in this repository.

**It is the same app, built as the `nju` product flavour:**

| Item | nju APK 1.13 | Orange ZIP (2017-07-21) |
|---|---|---|
| Package / version | `pl.orange.nju.vowifi`, `versionName` 1.13, `versionCode` 5, minSdk 21, targetSdk 26 | `pl.orange.vowifi` (manifest package: `pl.orangelabs.wificalling`) |
| Signature | `CN=Orange_Android_Certificate, OU=Orange, O=Orange, L=London, C=UK`, certificate from 2009, SHA-256 `B6:7A:FF:CD:…:91:D7:31:0D` | n/a (source only) |
| Java code | `pl.orangelabs.wificalling.*`: 192 of the ZIP's 194 top-level classes, plus about 15 new ones | 194 top-level classes |
| Native libraries | `libcharon`, `libstrongswan`, `libipsec`, `libandroidbridge`, `libimcv`, `libtnccs`, `libtpmtss`, `libpjsua2`, opencore-amr, `libvo-amrwbenc` (6 ABIs) | strongSwan and pjproject sources |
| ePDG | `epdg.epc.mnc003.mcc260.pub.3gppnetwork.org` | same (`SettingsApp`) |
| Activation server | `https://acs.orange.pl/` (DEX string), certificate host `*.orange.pl` | `BuildConfig.APP_URL` (missing from the ZIP), host `*.orange.pl` |
| ePDG CA | `res/raw/cert.crt` = Orange Polska `SArootCA` | same file, byte for byte |
| Operator lock | IMSI must start with `26003` | same |

nju mobile is an Orange Polska brand on the same network (MNC 003), so a shared ePDG, activation
server and CA are expected. The only nju-specific parts are fonts (`assets/fonts/nju_*.otf`),
colours, texts and the link `http://www.njumobile.pl/oferta/wificalling`. The DEX contains the
strings `FLAVOR`, `nju` and `NJU`.

**The APK is newer than the published code:**

- New classes not in the ZIP, among them `view/ActivityAudioSetting`, `sip/SipEcho`,
  `sip/SipEchoOption`, `sip/AudioUtil`, `sip/SipUtil`, `service/activation_service/Crypto`,
  `util/TelephonyInfo`, `util/ringtone/*`, `view/helper/WhatsNewDialog`,
  `content/AudioSourceAdapter`. `HuaweiProtect` moved from `util` to `view/helper`.
- The test screen `MainActivityTest` (section 14) is gone from the APK, but the test environment
  addresses (`217.116.100.1`, `172.18.91.240`) are still in the DEX.
- `META-INF/MANIFEST.MF`: `Created-By: Android Gradle 3.0.1`. That plugin version came out in
  November 2017, after the ZIP was packed.
- `libpjsua2.so` reports **`2.7.1.5603`**: pjproject 2.7.1 with Orange's same `.5603` suffix. The ZIP
  has 2.6 (`PJ_VERSION_NUM_MINOR 6`, section 9). So the SIP library in the APK comes from a different,
  newer tree than the published one.
- `libandroidbridge.so` logs `strongSwan 5.5.2dr5`, while the ZIP tree is `5.5.3dr2`. This does not
  prove older code: the same `5.5.2dr5` string is in the generated man pages in the ZIP
  (`src/pki/man/*.1`, `src/charon-cmd/charon-cmd.8`). The version reaches the code through
  `Android.common.mk`, which `configure` generates, so it is most likely left over from an earlier
  `configure` run (see section 14 on Gradle profiles older than `5.5.3dr2`). Whether this build also
  carries the `pubkey_authenticator.c` patch (section 8) was not checked.

**Source code of the nju flavour:**

- `res/raw/licenses.html` in the nju APK: "You can get corresponding source code of this program from
  the following URL: `http://www.njumobile.pl/oferta/wificalling-download`". In the ZIP the same file
  says "by contacting Orange via email: bok@orange.pl" instead, so the download address was added in
  a later version.
- In December 2026 that address returns 404. The Wayback Machine has no capture of it (only of
  `/oferta/wificalling`, which links to Google Play). In
  `orange.binaries.pl/binaries/o/map/ak/html/wifi_calling/` Wayback only knows `WiFiCalling_src.zip`,
  and guessing likely names (`WiFiCalling_nju_src.zip` and so on) gives 404.
- So the source of the nju flavour, and of the newer pjproject and Java code in APK 1.13, is not
  publicly available.
- Time limit: GPLv2 §3(b) requires a written offer for source to be valid for at least 3 years.
  Under GPLv3, for distribution over a network (§6(d)), the source must stay available for as long
  as the program is offered. The app left Google Play on 2019-03-09, so both periods have probably
  ended (GPLv2: around March 2022). Asking for the code today is a request, not a demand. This is not
  legal advice.

**Why activation fails today:** the service for app users ended on 2020-02-20 (section 12). The app
sends `POST` requests to `https://acs.orange.pl/activateRequest/`, `newCertificate/` and
`newPassword/` (section 4). The host still exists, but in December 2026 it closes the connection
without a reply on those paths, and its front page returns a firewall "Request Rejected" page.
Without the client certificate and the password from activation, no IKEv2 tunnel to the ePDG can be
set up, so neither another phone nor another APK version fixes this.

## 14. Trivia

- Polish comments in production code (`//bez tego nie ma dźwięku`, "no audio without this").
- A path from a developer's machine in `configure-android`: `/media/cookie/sip/pjsip/trunk/...`.
  "Cookie" also appears in `@author` tags of the Java classes and in paths in strongSwan's
  `dex-cache/cache.xml` (`/home/cookie/new/strongswan/...`).
- The Gradle profiles in the strongSwan tree (`src/frontends/android/build/android-profile/`) are
  dated 2017-03-03 to 2017-06-12 and reveal the environment: JDK `1.8.0_112-release` (bundled with
  Android Studio) and Linux kernel `3.19.0-32-generic`. The oldest profiles predate the `5.5.3dr2`
  tag (2017-05-08), so work on the VPN part probably started on an earlier strongSwan version and
  was later moved to the newer one.
- The `Activation.puml` diagram is an untouched PlantUML template ("Alice → Bob").
- `MainActivityTest` (716 lines) is registered in the production manifest.
- The `HuaweiProtect` class opens the "protected apps" screen in Huawei System Manager and asks the
  user to add the app, so the system does not kill its background services.
- Guard against use outside Orange: `Utils` checks that the IMSI starts with `26003`.
- The test environment is visible in the code: gateway `217.116.100.1`, Remote ID `ims.test`, P-CSCF
  `172.18.91.245`, route `172.18.91.240/28`. Test credentials come from `BuildConfig` fields
  (`CONFIG_IMSI`, `CONFIG_IPSEC_PASS`, `CONFIG_SIP_PASS`) that are not in the package, and the test
  `cert_key` and `cert_x509` files are empty.
- Leftovers from the strongSwan app remain in the code: the `ImcState` and `RemediationInstruction`
  classes and the `IKEV2_BYOD_EAP` type (BYOD/TNC). BYOD is switched off on the Java side, but the
  native build still compiles it (see the `Android.mk` row in section 8).
- `ActivityClear` is a transparent activity that exists only to show the system VPN consent dialog
  (`VpnService.prepare()` requires an Activity). It also increments an attempt counter
  (`KEY_VPN_TRY_COUNTER`). After a VPN authentication error, `ConnectionService.handleVPNError()`
  retries starting the tunnel only while the counter is below 2 (`VPN_AUTH_FAILD_COUNTER`).
- `SIMCardReceiver` reads the SIM state from the undocumented `"ss"` extras key of the
  `SIM_STATE_CHANGED` intent.
- The `pl.orangelabs.log` logger (only available as an `.aar`) has its own `ActivityLogs` screen,
  reachable from the test `MainActivityTest`.
- In `configure-android` the pattern `|\-g` was added to `IGNORE_CFLAGS` without a backslash before
  `|`, so in plain `grep` it does not work as an alternative. Hence the extra manual condition
  `if test "$i" = "-g"; then echo "-g now"`.
- The `disable-constraints` plugin listed in `Android.mk` does not exist in the strongSwan tree.
  Probably a trace of an earlier approach that was eventually replaced by the manual change in
  `auth_cfg.c`.
- Emergency numbers and USSD codes are handed over to the native dialer and the cellular network
  (`CallReceiver`, `OLPPhoneNumberUtils`). For 112 this only happens when the cellular network is
  available (see section 10, item 8).
- **Orange's app is a hybrid, closer to native VoWiFi than to a softphone.** Like native VoWiFi, it
  sets up IPsec/IKEv2 (strongSwan) to Orange's real ePDG
  (`epdg.epc.mnc003.mcc260.pub.3gppnetwork.org`), gets the P-CSCF address in the IKE Configuration
  Payload and sends SIP only inside the tunnel (`/32` routes, per-app VPN, section 3). Even the
  Local ID mimics the 3GPP NAI (`A<IMSI>@nai.epc…`). What is missing is the SIM card: instead of
  EAP-AKA there is a client certificate from the Keystore plus EAP with a password from SMS, and
  instead of IMS-AKA plain SIP Digest MD5 (sections 4 to 6). Plus's Calling+ app, judging by the
  analysis of its APK done outside this repository, works differently: like an ordinary SIP
  softphone (most likely SIP over TLS and SRTP) talking over the internet to an SBC/P-CSCF exposed
  to the internet. A banking analogy: native VoWiFi is logging in with a chip card (SIM/AKA), Plus
  is an HTTPS client logging in to an API gateway with a username and password, and Orange is a
  VPN client into the bank's internal network that logs in with a certificate and an SMS password
  instead of the chip. The tunnel is the corporate one, but the identity does not come from the
  card.

## 15. How to reproduce the comparisons

```bash
# strongSwan: exactly tag 5.5.3dr2
git clone --depth 1 --branch 5.5.3dr2 https://github.com/strongswan/strongswan /tmp/ss
diff -rq /tmp/ss strongswan_release/strongswan_release | grep -v gitignore
# 19 "Files ... differ"; with --strip-trailing-cr 18 (gradlew.bat drops out),
# of which README and testresults-as-text are symlinks upstream (ls -l /tmp/ss/README)

# check the neighbouring tags (fewer differences = closer base)
git -C /tmp/ss fetch --depth 1 origin tag 5.5.2 tag 5.5.3dr1 tag 5.5.3
for t in 5.5.2 5.5.3dr1 5.5.3dr2 5.5.3; do
  rm -rf /tmp/t && mkdir /tmp/t && git -C /tmp/ss archive $t | tar -x -C /tmp/t
  echo "$t $(diff -rq --strip-trailing-cr /tmp/t strongswan_release/strongswan_release | grep -c '^Files')"
done   # 5.5.2 32, 5.5.3dr1 27, 5.5.3dr2 18, 5.5.3 235

# pjproject: trunk SVN r5602 = git cb37176
git clone https://github.com/pjsip/pjproject /tmp/pj && git -C /tmp/pj checkout cb37176
git -C /tmp/pj log -1 --format=%B cb37176 | grep git-svn-id   # .../trunk@5602
diff -rq --strip-trailing-cr -I '\$Id' -I '\$Revision' /tmp/pj pjproject/pjproject | grep -v '\.git'
# 15 files; the same diff against d71eeaf (r5603) gives 22 plus vid_toolbox.h/.m only upstream
```

---

*Analysis prepared in December 2026 from the contents of this repository (a copy of
`WiFiCalling_src.zip`).*
