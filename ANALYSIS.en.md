# Source code analysis of the "WiFi Calling" app (Orange Polska, 2017)

**Wersja polska:** [ANALYSIS.md](ANALYSIS.md)

This document describes what the `WiFiCalling_src.zip` mirror published by Orange Polska contains
(archives from June and July 2017): how the app works, which open source libraries it uses, and
exactly what was changed compared with their official versions.

> This is a static code analysis. Nothing was built or run. File names refer to the contents of
> this repository.

> **This analysis may contain mistakes.** If something is wrong, missing, or you know a better
> source, please report it via [Issues](https://github.com/olekstomek/WiFi-Calling-Orange-Poland-mirror/issues)
> or open a Pull Request with a fix. All feedback is welcome.
>
> In December 2026, requests for the source code of version 1.13 were sent to Orange Polska and
> nju mobile (section [11](#11-licensing-and-gpl-compliance)). If they reply, or if more information
> about the app or its code turns up, this analysis will be extended and updated.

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
14. [The Orange app (APK 1.13)](#14-the-orange-app-apk-113)
15. [Trivia](#15-trivia)
16. [How to reproduce the comparisons](#16-how-to-reproduce-the-comparisons)
17. [Glossary](#17-glossary)

---

## 1. Summary

- The app (`pl.orangelabs.wificalling`, on Google Play as `pl.orange.vowifi`) is a **[VoWiFi](#g-vowifi)
  [softphone](#g-softphone)**. It sets up an **[IPsec](#g-ipsec)/IKEv2** tunnel to Orange's **[ePDG](#g-epdg)** gateway, registers with the
  **[IMS](#g-ims)** network over **[SIP](#g-sip)** inside that tunnel, and carries voice calls over **[RTP](#g-rtp)** with the
  **[AMR](#g-amr) / [AMR-WB](#g-amr-wb)** codecs.
- The tunnel is handled by **[strongSwan](#g-strongswan)** (snapshot `5.5.3dr2`), SIP and media by
  **[pjproject](#g-pjproject)/PJSUA2** ([SVN](#g-svn) trunk r5602, labelled `.5603` by Orange, before the 2.7 release). The
  Java/Android layer is Orange Labs Poland code.
- **Authentication does not use the SIM card (no [EAP-AKA](#g-eap-aka), no [IMS-AKA](#g-ims-aka)).** Instead the app generates an
  RSA key in the [Android Keystore](#g-keystore), sends a [CSR](#g-csr) together with the [IMSI](#g-imsi) and [IMEI](#g-imei), receives a
  certificate, and gets its VPN and SIP passwords **by SMS**. SIP uses plain [Digest](#g-digest) MD5.
- strongSwan was modified to **disable verification of the server's (ePDG's) authentication**:
  signature, certificate chain and identity. Details in [section 10](#10-security-observations).
- Licence: [GPL](#g-gpl) (strongSwan and pjproject are GPLv2+). The package is not complete enough to build,
  though: [Gradle](#g-gradle) files, the [`BuildConfig`](#g-buildconfig) configuration and the sources of `logs-release.aar` are
  missing.
- The 1.13 APKs (Orange and nju, December 2017) are **newer than this code**: pjproject 2.7.1, 14 new
  classes and encrypted passwords in the SMS. The Orange 1.13 APK names this ZIP as its source,
  although it contains newer code (sections 13 and 14).

## 2. Package contents

| Archive | Date in ZIP | Contents | [Upstream](#g-upstream) base |
|---|---|---|---|
| `pjproject.zip` | 2017-06-13 | pjproject SIP/RTP stack + Java wrapper ([SWIG](#g-swig)) | pjproject trunk, SVN **r5602** = GitHub commit [`cb37176`](https://github.com/pjsip/pjproject/commit/cb37176f10d963b4186c50ca7f1f7bce9afafa8f) from 2017-06-08 (`git-svn-id: …/trunk@5602`). Orange changed `PJ_VERSION_NUM_EXTRA` to `".5603"`, but r5603 itself (Video Toolbox, `vid_toolbox.m`) is not in the package |
| `strongswan_release.zip` | 2017-06-13 | Full strongSwan tree, including the Android frontend | tag **`5.5.3dr2`** ([developer release](#g-developer-release) from 2017-05-08) |
| `vowifi-app.7z` | 2017-07-21 | Android app (Java, resources, manifest) | – (Orange code) |

**Mirror matches Orange's server (checked 2026-12-15).** `WiFiCalling_src.zip` downloaded that day
from `orange.binaries.pl` has the same contents as this repository. The file counts match and the
contents are identical. The only differences are line endings (CRLF in the ZIP, LF in git, details
below) and empty directories, which git does not store. SHA-256 checksums of that day's archives:

```
b987bd4e4c2183ca70b1e3f325edb744933fbb673cbe3a8b93f08ec92b9d4347  pjproject.zip
2b32c6490ae374ed17db0c6295d37b4ac5766c7ba858b760785027aa09f20627  strongswan_release.zip
03a439aeff40eaf0f1f64286c709b2a3aaa7edf7fc0485df80850b0877086e7d  vowifi-app.7z
```

**Line endings: the only byte-level difference (checked 2026-12-20, file by file).** The direction is
the opposite of what a Windows checkout suggests: **Orange's originals have Windows line endings
(CRLF), and git stores LF**.

| Archive | Files | Byte for byte | CRLF in the ZIP → LF in git |
|---|---|---|---|
| `pjproject.zip` | 2,407 | 474 | **1,933** (nearly all C code, makefiles, scripts) |
| `strongswan_release.zip` | 8,551 | 8,550 | **1** (`src/frontends/android/gradlew.bat`) |
| `vowifi-app.7z` | 505 | 207 | **298** (Java, XML, `licenses.html`, `cert.crt` etc.) |

- After converting CRLF to LF, all 2,232 changed files are identical to the originals. There are no
  other differences, and no file is missing or added (apart from `README.md`, `LICENSE` and the
  analysis).
- Byte-identical are the files that already had LF in the original (nearly all of strongSwan) and
  the files git treated as binary (PNG, JPG, WAV, JAR, `.der`, two XML files in pjproject).
- Most likely cause: a commit from Windows with `core.autocrlf=true`. Git then converts CRLF to LF
  when storing files and back to CRLF on a Windows checkout. That is why on Windows the files look
  like the original, while on Linux and on GitHub they have LF. The repository has no
  `.gitattributes`. `git ls-files --eol` shows the stored state (`i/lf`).
- The CRLF in the originals is itself a leftover of packing on Windows: upstream strongSwan and
  pjproject use LF (pjproject in SVN has `svn:eol-style native`, so a Windows checkout gives CRLF).
  Only `gradlew.bat` has CRLF in upstream strongSwan too.
- This does not affect the code's logic. It does affect byte-level comparisons: SHA-256 sums of single
  files from the repo and from the ZIP differ, and `diff` needs `--strip-trailing-cr` (sections 8, 9
  and 16).

The app has about 27k lines of Java in the `pl.orangelabs.wificalling` package plus modified
`org.strongswan.android.logic.*` classes. It contains no `build.gradle` files, no `jni/`
directories and no prebuilt `.so` libraries.

**Binaries, keys and sensitive data (checked 2026-12-16).** A review of the whole package with
publishing and archiving (e.g. in [Software Heritage](#g-software-heritage)) in mind:

- There are no [APK](#g-apk) signing keys (`.jks`, `.keystore`), no prebuilt APKs and no `.so`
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
  package. The code does contain private ([RFC 1918](#g-rfc1918)) IP addresses of Orange's test and production
  networks (sections 3, 6 and 14) and a [Fabric](#g-fabric)/Crashlytics API key. That key is a public app
  identifier embedded in every APK, not a secret, and Fabric itself was shut down in 2020.

## 3. How it works: architecture

A backend analogy: picture a microservice that first has to open a **VPN into the corporate
network** (strongSwan ↔ ePDG). Only inside that VPN can it see an **internal server** (the [P-CSCF](#g-p-cscf),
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
| Orchestration | `service/connection_service/ConnectionService`, `ConnectionState` | state machine: WiFi → VPN → SIP, retries via [`GcmNetworkManager`](#g-gcmnetworkmanager) |
| Activation | `service/activation_service/*`, `net/requests/*` | CSR, certificate, passwords from SMS |
| VPN | `org/strongswan/android/logic/CharonVpnService`, `VpnProfileDataSource`, `SettingsApp` | configures and starts `libcharon` over [JNI](#g-jni) (`libandroidbridge`) |
| SIP | `sip/SipService`, `SipLib`, `SipAccountData`, `SipCall` | PJSUA2: account, registration, calls, codecs |
| Phone integration | `service/receiver/CallReceiver`, `PhoneCallReceiver`, `SIMCardReceiver` | intercepting outgoing calls ([`NEW_OUTGOING_CALL`](#g-new-outgoing-call), priority 100000), reacting to SIM changes |

A few interesting design decisions:

- **Only the app's own traffic goes through the VPN**: `builder.addAllowedApplication(getPackageName())`.
  The rest of the phone uses the Internet as usual (per-app [split tunnelling](#g-split-tunneling)). On top of that, the
  tunnel only covers selected routes: routes from the ePDG with a prefix shorter than `/30` are
  dropped (`mPrefix < 30`), so even a `0.0.0.0/0` from the server would not redirect all traffic.
- **[ESP](#g-esp) runs in user space**: Android gives apps no access to kernel IPsec, so strongSwan encrypts
  packets itself (`libipsec`) and exchanges them with the system through the [`VpnService`](#g-vpnservice) [TUN](#g-tun)
  interface.
- **Routes are partly hard-coded**: `CharonVpnService` adds fixed subnets `10.80.82.0/24`,
  `10.70.82.0/24`, `172.18.92.0/24` and `172.18.97.0/24`, with a Polish comment meaning "no audio
  without this" (internal Orange media/IMS addresses).
- **The P-CSCF address travels through every layer**: strongSwan requests the `P_CSCF_IP4_ADDRESS`
  attribute in the [IKE Configuration Payload](#g-cp) (RFC 7651) and stores it in the `olp.pcscf.serverip`
  setting. `vpnservice_builder.c` passes it to Java in `establish(String)`, and Java adds a `/32`
  route for each address and stores the first one as `sSIPAddress`, which the SIP account then uses.
- **Internet detection**: `WifiUtils` checks connectivity with a request to `https://google.com`.

## 4. Account activation (provisioning)

This is the most "operator-specific" and least standard part. The [3GPP](#g-3gpp) standard assumes the phone
authenticates with its SIM card (EAP-AKA in [IKEv2](#g-ikev2) and IMS-AKA in SIP). A Google Play app has no
access to the SIM card's cryptography, so Orange built its own mechanism:

1. `ProvisioningRequest` sends `POST {APP_URL}activateRequest/` with the fields `imsi`, `imei` and
   `csr` (a certificate signing request for an RSA 2048 key generated in the **AndroidKeyStore**).
   The CSR is signed with `SHA256withRSA` and has the same subject for every user:
   `CN=OrangeLabCert, O=Orange, OU=OrangeLabs`. So the user is identified by the `imsi` and `imei`
   fields, not by the CSR itself. A curiosity: the CSR requests a `basicConstraints` extension with
   `CA:TRUE`.
2. The server returns a signed [X.509](#g-x509) certificate in JSON, which goes into the Keystore.
3. The server sends an SMS from the sender `WiFiCalling` in the format `…:number;sipPassword;vpnPassword`.
   `SmsReceiver` only accepts SMS from that sender (with a fallback that reads
   `content://sms/inbox`), and `ActivationComponentDefault.parseAndSaveSMS()` stores the [MSISDN](#g-msisdn) and
   both passwords. In version 1.13 the passwords in the SMS are encrypted with a key that the app
   sends to the server beforehand (section 14).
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
| Gateway (ePDG) | `epdg.epc.mnc003.mcc260.pub.3gppnetwork.org` (FQDN per 3GPP TS 23.003; [MCC](#g-mcc-mnc) 260 = Poland, MNC 03 = Orange) |
| [Remote ID](#g-local-remote-id) | `ims` |
| Local ID | `A<IMSI>@nai.epc.mnc003.mcc260.3gppnetwork.org` (in 3GPP the `0` prefix means EAP-AKA; here a non-standard `A` is used) |
| Type | `ikev2-cert-eap`: two authentication rounds (RFC 4739), first [EAP](#g-eap) with the VPN password from SMS, then the client certificate. The server picks the EAP method from the built-in ones: [MSCHAPv2](#g-eap-mschapv2) (hence `md4`), GTC, TLS, [PEAP](#g-eap-tls-peap) |
| EAP identity | literally `username` (resource `user_name`). The VPN password is registered as an EAP secret for both `username` and the Local ID |
| [AAA identity](#g-aaa) | `C=PL, L=Warsaw, O=Orange, CN=cpar-kal-tb` (set in the production branch) |
| Trusted [CA](#g-ca) | `res/raw/cert.crt`: `CN=SArootCA, O=Orange Polska` (2017–2037), passed to strongSwan as the only trusted certificate |
| [IKE proposal](#g-proposal) | only `aes256-sha256-prfsha256-modp2048` |
| ESP proposal | only `aes256-sha256` (no [PFS](#g-pfs)) |
| [MOBIKE](#g-mobike) | disabled (`no_mobike = TRUE`) |
| IPv6 | disabled (no IPv6 virtual IP and no IPv6 P-CSCF attribute) |
| MTU | 1500 |

For comparison with OpenWrt, the equivalent in [`swanctl.conf`](#g-swanctl) would look roughly like this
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
- **[IMPU](#g-impu)** (`idUri`): `sip:+48<number>@ims.mnc003.mcc260.3gppnetwork.org`
- **Digest username**: `<IMSI>a@ims.mnc003.mcc260.3gppnetwork.org`, password from SMS. The IMS-AKA
  code (`PJSIP_CRED_DATA_EXT_AKA`) is commented out.
- **[Registrar](#g-registrar)/outbound proxy**: the first P-CSCF address received over IKE (`sSIPAddress`), e.g.
  `sip:<P-CSCF>:5060;lr;hide`. The fallback to `172.18.97.7` (production) or `172.18.91.245` (test)
  only applies while `sSIPAddress` is empty, i.e. before the tunnel is up. If the ePDG sends no
  P-CSCF at all, `vpnservice_builder.c` passes the literal string `"null"` (the default of
  `get_str()`), `sSIPAddress` becomes `"null"` and the fallback is never used
- **Transport**: UDP on local port 6000 (TCP on 6010), keep-alive every 15 s, registration for 3600 s
- **IMS headers**: `P-Access-Network-Info: IEEE-802.11`,
  `Accept-Contact: *;+g.3gpp.icsi-ref="urn%3Aurn-7%3A3gpp-service.ims.icsi.mmtel"` ([MMTel](#g-mmtel) service),
  `P-Early-Media: supported`
- **QoS**: [DSCP](#g-dscp) `0x1A` (AF31) for SIP and `0x2E` (EF) for RTP
- **Codecs**: priority AMR-WB > AMR > [PCMA](#g-pcma), everything else disabled
- **User-Agent**: `VoWiFi_<version> <full pjsip version>`
- [PRACK](#g-prack) (100rel) disabled, hold per RFC 3264, [MWI](#g-mwi) disabled

Analogy: if the IPsec tunnel is the "corporate VPN", then SIP REGISTER is like a `POST /login` with
Basic/Digest auth to an internal API. The P-CSCF acts as the API gateway in front of the whole IMS.

Other stack settings (`SipLib.java`): `setMaxCalls(1)`, so only one call at a time (no call waiting
and no conference calls). The code tries to disable [VAD](#g-vad) (`setNoVad(true)`), but does it **after**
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
- [USSD](#g-ussd) codes (`*…#`),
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

| Threshold | [RSSI](#g-rssi) | Action |
|---|---|---|
| `CONNECTION_LEVEL` | > −79 dBm | connect to the service |
| `DISCONNECTION_LEVEL` | < −81 dBm | disconnect, **unless a call is in progress** |
| `WEAK_CALL` | < −81 dBm during a call | warning vibration (`makeVibrateTone()`, at most every 4 s) |

The 2 dB gap keeps the service from flapping at the edge of coverage. There is no [handover](#g-handover) of the
call to [VoLTE](#g-volte)/2G/3G, because a Play Store app has no access to that. If WiFi drops during a call, the
call ends.

Internet check: `WifiUtils` connects to `https://google.com`, and the tunnel only starts once that
succeeds. This is the usual protection against [captive portals](#g-captive-portal) in hotels or airports.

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
  `OrangeKeyAlias`, `RSA/None/PKCS1Padding`) before being stored in [`SharedPreferences`](#g-sharedpreferences).
- When requesting a new password (`newPassword/`), the app sends the **SHA-256 of the old VPN
  password**, not the password itself.
- The app tracks certificate validity locally: **96 days** from issuance. After that it requests a
  new one on its own (`newCertificate/` with a new CSR).
- A SIM change (an IMSI different from the one used at activation) produces a `SIM_CHANGED` error.
  Removing the SIM turns the service off (`SIMCardReceiver`).

### Staying alive

- After SIP registration the service moves to the foreground (`startForeground` with a persistent
  notification) and holds a [`PARTIAL_WAKE_LOCK`](#g-foreground-service). Otherwise Android would put the process to sleep and
  incoming calls would not arrive.
- Keep-alives: SIP UDP every 15 s, [NAT-T](#g-nat-t) (UDP 4500) every 45 s, SIP re-registration every 3600 s.
- `BootReceiver` does the opposite of what you would expect. If the service is off, it **kills its
  own process** after the phone boots (`Process.killProcess`). If the service is on, it does nothing,
  because starting the process (`App.onCreate`) already turns on network monitoring.

### Audio

`AudioManagerHelper` switches between `MODE_RINGTONE` → `MODE_IN_COMMUNICATION` → `MODE_NORMAL` and
handles the speaker and Bluetooth headsets over [SCO](#g-bluetooth-sco) (`startBluetoothSco`). [Early media](#g-early-media) (audio before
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
(`diff -rq --strip-trailing-cr`, section 16).

**Core (libcharon/libstrongswan)**

| File | Change |
|---|---|
| `libcharon/plugins/p_cscf/p_cscf_handler.c` | Stores the received IPv4 P-CSCF addresses in the `olp.pcscf.serverip` setting (comma-separated list). The list is only ever appended to while charon runs. Requests the IPv4 P-CSCF attribute **twice** whenever an IPv4 virtual IP is requested, without the `p-cscf.enable.<conn>` setting that upstream requires (if that setting were on, the original code would reset it to one request). IPv6 is rejected. |
| `libcharon/sa/ikev2/authenticators/pubkey_authenticator.c` | At the end of `process()`, `return status;` is commented out and replaced with `return SUCCESS;`. The function still returns `FAILED`/`INVALID_ARG` when the AUTH payload is missing or uses an unsupported method, but **the result of the signature check (wrong signature, no key found) is ignored**. |
| `libstrongswan/credentials/credential_manager.c` | A [self-signed](#g-self-signed) certificate is treated as trusted (log message changed to "is TOTALLY trusted"), and a missing issuer also sets `trusted = TRUE`. |
| `libstrongswan/credentials/auth_cfg.c` | Relaxed constraint checks (`complies()`): neither a mismatched identity (`IDENTITY`, `EAP_IDENTITY`, `AAA_IDENTITY`, `XAUTH_IDENTITY`) nor a mismatched authentication class causes a failure. In practice even the Remote ID `ims` is not enforced. |

**Android frontend (`src/frontends/android/…/jni`)**

| File | Change |
|---|---|
| `Android.mk` | An attempt to disable [BYOD](#g-byod-tnc): `strongswan_USE_BYOD := false`. It does not work in make, because the condition is `ifneq ($(strongswan_USE_BYOD),)` (non-empty), so the TNC/BYOD libraries and plugins and `-DUSE_BYOD` are still compiled. At runtime they are not loaded: `charonservice.c` adds them only when `byod` is true, and the app's `ikev2-cert-eap` profile has no BYOD feature. Removed `chapoly`, `curve25519`, `eap-md5`. Added `md4`, `eap-peap`, `p-cscf` and a non-existent `disable-constraints` plugin. `-DNDEBUG -O2`. |
| `Application.mk` | [ABIs](#g-abi) `armeabi armeabi-v7a arm64-v8a x86 x86_64 mips`, `android-18` |
| `backend/android_service.c` | Fixed IKE and ESP proposals (see the table in section 5). No MOBIKE and no IPv6. Support for `connection.aaa_identity`. Order changed: EAP round first, then the certificate. |
| `backend/android_creds.c/.h` | New function `olp_add_shared_from_cert()`: the password is added as a `SHARED_EAP` key for the Local ID |
| `charonservice.c` | Logging silenced (`ANDROID_DEBUG_LEVEL -1`), 5 retransmissions instead of 3 |
| `vpnservice_builder.c` | Java's `establish()` receives a string with the P-CSCF addresses |
| `logic/CharonVpnService.java`, `ui/MainActivity.java` | `establish(String)` with `/32` routes to the P-CSCF, a hard-coded `connection.aaa_identity`, `USE_BYOD = false` on the Java side |
| `app/build.gradle`, `build.gradle`, `gradle/wrapper/gradle-wrapper.properties` | Build Tools 23.0.3 → 25.0.0, Android Gradle plugin 2.2.3 → 2.3.0, Gradle 2.14.1 → 3.3 |

Note: the package does not include the fixes from the final 5.5.3 release (2017-05-29), among them
**[CVE-2017-9022](#g-cve)** (DoS in the `gmp` plugin) and **CVE-2017-9023** (DoS in the ASN.1 parser used by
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
| Codecs | `pjmedia-codec/types.h`, `opencore_amr.c` | Fixed [payload type](#g-payload-type) numbers for Orange's network: AMR (octet-align) = **96**, AMR-WB (octet-align) = **107**, AMR = 118, AMR-WB = 116. A second pair of "OLP" codec instances with `octet-align=1`. Unused L16 disabled. |
| [DTMF](#g-dtmf) | `pjmedia/endpoint.c` | `telephone-event` on fixed PTs **110** (8 kHz) and **111** (16 kHz, for AMR-WB) |
| SIP | `pjsip/sip_msg.c` | A `;transport=<UDP\|TCP>` parameter (upper case) is appended to every [`Via`](#g-sip-headers) header, e.g. `Via: SIP/2.0/UDP 10.x.x.x:6000;rport;transport=UDP;branch=…`. The condition `transport.slen >= 0` is always true, and the buffer space check (`size < 14`) ignores the length of the transport name. |
| SIP | `sip_dialog.c`, `sip_reg.c` | Fixed initial CSeq (`1` in dialogs, `0` in REGISTER) instead of a random one |
| Unique identifiers | `guid_android.c`, `os_core_unix.c`, `guid.h`, `os.h` | `pj_generate_unique_string()` calls the Java class `pl.orangelabs.wificalling.util.UUID`, which returns `OWCAppSm<version>_@` + a random UUID. The result is truncated to 36 characters (`PJ_GUID_STRING_LENGTH`), so only part of the UUID survives. The same generator produces the Call-ID, From/To tags, the Via `branch` parameter and the Digest `cnonce`. The `@` is valid in a Call-ID (`word@word` in RFC 3261), while in tags and `branch` (tokens) pjsip escapes it as `%40` when printing (`copy_advance_pair_escape` with `pjsip_TOKEN_SPEC`). Each call of `pj_generate_unique_string()` creates a new JNI global reference to the `UUID` class (`NewGlobalRef(findClass(...))`) and never deletes it, so global references keep piling up during the process's lifetime. `JNI_OnLoad` caches the ClassLoader so that `FindClass` works from native threads. The declared function `O_ChangeCallId()` has no implementation anywhere. |
| Audio | `android_jni_dev.c` | Microphone source `6` (in Android that is `VOICE_RECOGNITION`) instead of `7` (`VOICE_COMMUNICATION`), although the comment says otherwise. Probably a workaround for [echo canceller](#g-echo-canceller) problems on some devices. |
| Diagnostics | `pjmedia/stream.c` | `TRACE_JB 1`: tries to write a [jitter buffer](#g-jitter-buffer) trace to `<stream name>.csv`. The path prefix is empty, so on Android (current directory `/`) the write most likely fails and only a log entry remains. |
| Build | `configure-android`, `config.h` | `-O2 -DNDEBUG`, `-g` stripped, a hard-coded developer path `/media/cookie/sip/pjsip/trunk/...`, version `.5603` |
| SWIG | `pjsip-apps/src/swig/java/android/jni/*.mk` | New files for building `libpjsua2.so` (gnustl, android-16) |

Analogy: a PT (payload type) in [SDP](#g-sdp) is like a **field tag in a binary protocol**. If the other side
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
   can therefore simply request [EAP-GTC](#g-eap-gtc), and `eap_gtc.c` (`process_peer()`) answers with the VPN
   password in plain text. If the server picks EAP-MSCHAPv2 instead, a captured response could be
   attacked offline. That password alone does not give access to the service, because the second
   round needs the client certificate whose key never leaves the Keystore, and the SIP password is
   separate. This follows from reading the code; it was not tested.
2. **The SMS with the passwords is recognised only by its sender name** `WiFiCalling`. An
   alphanumeric SMS sender is not authenticated, and the app stores the number and passwords from
   every such SMS regardless of the activation state (`onSMSHasCame()` → `parseAndSaveSMS()`). A
   spoofed SMS could therefore overwrite the stored data and break the service, although it does not
   give access to someone else's account. In APK 1.13 the passwords in the SMS are encrypted, so a
   fake SMS fails decryption and nothing is stored (section 14).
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
   SIM-based [AKA](#g-aka). This follows from the limits of a Play Store app rather than from negligence.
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
- **Completeness of the "[Corresponding Source](#g-corresponding-source)"** (GPLv2 §3, GPLv3 §1) is questionable:
  - no `build.gradle`, `settings.gradle` or definitions of the `BuildConfig` fields (`APP_URL`,
    `CONFIG_PROD`, `CONFIG_*`), i.e. no "scripts used to control compilation",
  - `aarDependencies/logs-release.aar` (package `pl.orangelabs.log`) is only provided in binary form,
  - the sources of the native libraries are in the package (`libandroidbridge` in the strongSwan
    tree, `libpjsua2` in pjproject), but there is no way to build them and bundle them with the app,
    and the OpenSSL and opencore-amr sources the build needs are missing,
  - opencore-amr is Apache 2.0, which the FSF considers incompatible with GPLv2-only. Here the
    libraries are "v2 or later", so choosing GPLv3 resolves that.

- **Package version**: the ZIP matches an earlier version of the app than 1.13, yet the Orange 1.13
  APK names it as its source in `licenses.html`. Details in section 14.

This is not legal advice, just a list of what is missing to rebuild the APK from this package.

- **Source code requests**: in December 2026, requests for the complete source code ("Corresponding
  Source") of app version 1.13 were sent to nju mobile and Orange Polska. Until they answer, this
  section covers only what is in the published package and in the APKs.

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
| 2017-12-11 | APK 1.13 (`versionCode` 5) signed in both flavours, nju at 10:36 and Orange at 10:37: Android 8, DualSIM, codecs, pjproject 2.7.1, encrypted SMS | APK, sections 13 and 14 |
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
- **nju mobile** had its own app. The code has traces of a `nju` [product flavour](#g-product-flavour) (comments in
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
25,373,527 bytes). This is static analysis: the APK was unpacked and read with [androguard](#g-androguard), nothing
was run. The APK itself is not in this repository.

**It is the same app, built as the `nju` product flavour:**

| Item | nju APK 1.13 | Orange ZIP (2017-07-21) |
|---|---|---|
| Package / version | `pl.orange.nju.vowifi`, `versionName` 1.13, `versionCode` 5, minSdk 21, targetSdk 26 | `pl.orange.vowifi` (manifest package: `pl.orangelabs.wificalling`) |
| Signature | `CN=Orange_Android_Certificate, OU=Orange, O=Orange, L=London, C=UK`, certificate from 2009, SHA-256 `B6:7A:FF:CD:…:91:D7:31:0D` | n/a (source only) |
| Java code | `pl.orangelabs.wificalling.*`: 192 of the ZIP's 194 top-level classes, plus 14 new ones (section 14) | 194 top-level classes |
| Native libraries | `libcharon`, `libstrongswan`, `libipsec`, `libandroidbridge`, `libimcv`, `libtnccs`, `libtpmtss`, `libpjsua2`, opencore-amr, `libvo-amrwbenc` (6 ABIs) | strongSwan and pjproject sources |
| ePDG | `epdg.epc.mnc003.mcc260.pub.3gppnetwork.org` | same (`SettingsApp`) |
| Activation server | `https://acs.orange.pl/` ([DEX](#g-dex) string), certificate host `*.orange.pl` | `BuildConfig.APP_URL` (missing from the ZIP), host `*.orange.pl` |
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
- The test screen `MainActivityTest` (section 15) is gone from the APK, but the test environment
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
  `configure` run (see section 15 on Gradle profiles older than `5.5.3dr2`). The `pubkey_authenticator.c`
  and `credential_manager.c` patches (section 8) are in the compiled code. This was checked on the
  Orange 1.13 APK, whose native libraries are byte-for-byte identical (section 14).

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

## 14. The Orange app (APK 1.13)

A comparison with the `pl.orange.vowifi` 1.13 APK from APKMirror (SHA-256 `6952a939…bb430c032`,
24,827,535 bytes, file `pl.orange.vowifi_1.13-5_minAPI21…_apkmirror.com.apk`). APKMirror shows
"Uploaded: April 14, 2019". That is when the file was added to the site (after the app had already
left Google Play on 2019-03-09), not the release date. Static analysis: the APK was decompiled with
[jadx](#g-jadx) 1.5.1 and the native libraries were read with `strings` and `objdump`. Nothing was
run. The APK itself is not in this repository.

**Key points:**

- This is **the same build as nju 1.13** from section 13, only in the `orange` flavour. All 72 native
  libraries (12 libraries × 6 [ABIs](#g-abi)) are byte-for-byte identical, and the Java code differs
  only in the flavour classes (`util/flavoured/*`) and in resource numbers.
- Version 1.13 was built **around 2017-12-11**, almost 5 months after the ZIP was packed
  (2017-07-21). Compared with the ZIP it has 14 new classes, pjproject 2.7.1 instead of 2.6 and
  **encrypted passwords in the SMS**.
- `licenses.html` in this APK names **`WiFiCalling_src.zip` itself** as the source, which is the code
  of an older version than the one in the APK (details below).
- The strongSwan patches that switch off ePDG verification (sections 8 and 10) **are in the compiled
  libraries**.

| Item | Orange APK 1.13 | nju APK 1.13 (section 13) | Orange ZIP (2017-07-21) |
|---|---|---|---|
| Package / version | `pl.orange.vowifi`, `versionName` 1.13, `versionCode` 5, minSdk 21, targetSdk 26 | `pl.orange.nju.vowifi`, otherwise the same | no `build.gradle`, so no version number |
| Signature | `CN=Orange_Android_Certificate`, SHA-256 `B6:7A:FF:CD:…:91:D7:31:0D`, RSA 1024, SHA1withRSA | same certificate | n/a |
| Signing time (`META-INF/*`) | 2017-12-11 10:37 | 2017-12-11 10:36 | n/a |
| [`BuildConfig`](#g-buildconfig) | `FLAVOR = vProdOrange` (`account` = `vProd`, `theme` = `orange`), `APP_URL = https://acs.orange.pl/`, `CONFIG_PROD = true`, `OPERATOR_NAME = Orange`, `CONFIG_IMSI/MSISDN/IPSEC_PASS/SIP_PASS` empty | `vProdNju`, `NJU` | class missing (section 11) |
| Java code `pl.orangelabs.wificalling` | 206 classes (without `R` and lambdas): 192 from the ZIP and 14 new | same + `CustomTypefaceSpan` (nju fonts) | 194 classes (`main` + `orange`) |
| `libpjsua2.so` | `2.7.1.5603` | identical file | 2.6 (r5602) |
| strongSwan (`libcharon` etc.) | `5.5.2dr5` string (see section 13), Orange patches present | identical files | `5.5.3dr2` with patches |
| ePDG / Remote ID | `epdg.epc.mnc003.mcc260.pub.3gppnetwork.org` / `ims` | same | same |
| `res/raw/cert.crt` | Orange Polska `SArootCA` | same | same file byte for byte (in the original `vowifi-app.7z`; in this repository the line endings are LF) |
| `res/raw/licenses.html` | source at `https://orange.binaries.pl/…/WiFiCalling_src.zip` | `http://www.njumobile.pl/oferta/wificalling-download` | "by contacting Orange via email: bok@orange.pl" |

**When version 1.13 was built.** Files inside the APK carry the fixed date 1980-01-01 (Gradle does
that), but the jarsigner signature in `META-INF/` keeps the real time: 2017-12-11 10:37, with nju one
minute earlier. That fits the rest: `Created-By: Android Gradle 3.0.1` (a plugin from November 2017)
and pjproject 2.7.1, released on 2017-11-08
([trac.pjsip.org](https://trac.pjsip.org/repos/milestone/release-2.7.1)). On the Nasz Orange forum
version 1.12 dates from about 2017-09-29 (section 12), so 1.13 is most likely the December 2017
release and the last one before the app left Google Play. The "What's new?" dialog
(`WhatsNewDialog`) lists (in Polish): "Android 8 support, DualSIM phone support, speech codec
optimisation, call list fixes". Those items show up in the new classes:

| New class | What it does |
|---|---|
| `util/TelephonyInfo` | `GetAllImsi()` reads the IMSI from every SIM slot through `SubscriptionManager` (DualSIM) |
| `view/ActivityAudioSetting`, `content/AudioSourceAdapter`, `sip/AudioUtil`, `sip/SipEcho`, `sip/SipEchoOption` | audio settings screen: microphone and speaker level, microphone source (see the `android_jni_dev.c` patch in section 9), tail length and options of the [echo canceller](#g-echo-canceller) (`USE_SW_ECHO`, `USE_NOISE_SUPPRESSOR`, aggressiveness) |
| `util/ringtone/*` (`OlpMediaPlayer`, `OlpRingTone`, `RingToneWrapper`) | the app's own ringtone playback |
| `sip/SipUtil` | SIP helper functions |
| `service/activation_service/Crypto` | decrypting the passwords from the SMS (below) |
| `view/helper/WhatsNewDialog` | the "What's new?" dialog |
| `view/helper/HuaweiProtect` | moved from `util`: a message that opens the "Protected apps" screen on Huawei phones so the system does not put the app to sleep |
| `content/CustomFontSpinnerAdapter` | a drop-down list in the flavour's font |

**Encrypted passwords in the SMS (a change in activation).** In the ZIP the SMS reads
`…:number;sipPassword;vpnPassword` in plain text (section 4). In 1.13:

1. `ProvisioningRequest` (`activateRequest/`) and `NewPasswordRequest` (`newPassword/`) add a field
   `smsencryptionkey`: a random 32-byte key from `SecureRandom`, Base64 and URL-encoded. The key goes
   to the server over HTTPS and stays on the phone in [`SharedPreferences`](#g-sharedpreferences)
   (`SMS_KEY`, as hex). Every new request generates a new key.
2. The SMS carries `…:number;<ciphertext>`, where the ciphertext is
   [AES-256-CBC](#g-aes-cbc) with PKCS#5 and a **zero IV** over `sipPassword;vpnPassword`, Base64 and
   URL-encoded.
3. `parseAndSaveSMS()` decrypts it with the key from `SMS_KEY` and only then stores the number and
   the passwords. An exception (for example a wrong key) ends in `return false` without saving.

Analogy: it is like a bank sending an authorisation code by SMS, but encrypted with a key that the
app handed to the bank over HTTPS beforehand. The SMS alone is useless without data from the phone.
Effect on section 10: another app with `READ_SMS` can no longer read the passwords from the SMS
itself, and a fake SMS from the sender `WiFiCalling` cannot overwrite the data (item 2), because it
cannot be decrypted. The zero IV does little harm here, as each key encrypts a single message. The
key is kept in plain `SharedPreferences`, though, not in the [Keystore](#g-keystore) like the VPN and
SIP passwords. The class also still has a test method `makeit()` that prints each step in Polish
("Klucz szyfrujący w Hex…", "Hasła otwartym tekstem: 123456789012;123456789012") on sample data.

**What else the APK confirms:**

- **`BuildConfig` fills the gap from section 11.** We now know the flavour dimensions
  (`account` × `theme`), the production activation server address and that the `CONFIG_*` fields are
  empty in production. `build.gradle` itself and the dependency versions are still missing. The APK
  shows them only indirectly: Spongy Castle, libphonenumber, Lightweight-Stream-API,
  RecyclerView-FastScroll, android-viewpager-transformers (all listed in `licenses.html`), the
  Android Support Library and Google Play Services (GCM).
- **The strongSwan patches are in the binaries.** `libstrongswan.so` (every ABI) has the changed
  message `self-signed certificate "%Y" is TOTALLY trusted` from `credential_manager.c`. In
  `libcharon.so` (x86_64) the IKEv2 signature check, after freeing `octets`, clears the result register
  (`xor ebx,ebx`) and returns it whatever the status, which is `return SUCCESS;` from
  `pubkey_authenticator.c`. The `auth_cfg.c` patch was not checked in the binary. As the libraries are
  identical, the same applies to the nju APK (section 13).
- **The pjproject patches from section 9 carried over to 2.7.1**: `libpjsua2.so` contains
  `pl/orangelabs/wificalling/util/UUID` (the ID generator), `;transport=%s` in `Via`, the second AMR
  instance with `octet-align=1` and the `%s.csv` write from `TRACE_JB`.
- **The test environment is still in the code**: `SettingsApp` with `ipsecGateway = "217.116.100.1"`,
  `ipsecRemoteId = "ims.test"`, and the route `172.18.91.240/28` in `CharonVpnService`. The code is
  unreachable because `isProd = true`. The empty `res/raw/cert_key` and `cert_x509` from the `vProd`
  source set are in the APK too. The Fabric API key in the manifest is the same as in the ZIP, but
  there is no Crashlytics SDK code in the APK.
- **No obfuscation**: 35 [DEX](#g-dex) files (one per library), readable class and method names, so
  decompiling gives code very close to the source.

**Licence: the source for version 1.13 is not the ZIP.** The GPL requires the source code that
corresponds to **exactly the version of the program being distributed**. GPLv2 §3 speaks of
"complete corresponding machine-readable source code", and GPLv3 §1 defines
[Corresponding Source](#g-corresponding-source) for a specific executable form. APK 1.13 shows a link
to `WiFiCalling_src.zip` under "Licences", and that ZIP:

- has pjproject 2.6 (r5602), while the APK contains `libpjsua2` 2.7.1. That is GPLv2+ code that Orange
  modified (the section 9 patches are in 2.7.1), so the source of that modified version has to be
  offered as well,
- lacks 14 Java classes from the APK (among them `Crypto`, `TelephonyInfo`, the audio settings),
- has a `licenses.html` without that link yet (the version with the e-mail address), so it comes
  from an earlier version of the app itself. Most likely the launch version of 2017-07-26, but the
  ZIP has no version number, so this is inferred from the dates.

Analogy: it is like shipping release v1.13 with the `sources.jar` of v1.0. Most classes match, but you
cannot rebuild what runs in production from it. By the letter of the licence, the link in 1.13 was
therefore not enough. strongSwan is the exception: the patches are the same, but it is not certain
that it is exactly the same snapshot (the `5.5.2dr5` string, section 13). Today this is mostly
history: the periods from section 13 (3 years from distribution under GPLv2, as long as the program
is offered under GPLv3) have most likely ended. The source request from section 13 can cover
`pl.orange.vowifi` 1.13 as well. This is not legal advice.

**What the APK cannot replace.** The decompiled Java is readable, but it is not source code (no
comments, formatting, local variable names or build files). The C code of the native libraries
cannot be recovered from the APK, and Orange's changes to pjproject 2.7.1 and to this strongSwan
snapshot can only be compared against the binaries.

## 15. Trivia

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
- The `pl.orangelabs.log` logger (only available as an [`.aar`](#g-aar)) has its own `ActivityLogs` screen,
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
  Local ID mimics the 3GPP [NAI](#g-nai) (`A<IMSI>@nai.epc…`). What is missing is the SIM card: instead of
  EAP-AKA there is a client certificate from the Keystore plus EAP with a password from SMS, and
  instead of IMS-AKA plain SIP Digest MD5 (sections 4 to 6). Plus's Calling+ app, judging by the
  analysis of its APK done outside this repository, works differently: like an ordinary SIP
  softphone (most likely SIP over TLS and [SRTP](#g-srtp)) talking over the internet to an [SBC](#g-sbc)/P-CSCF exposed
  to the internet. A banking analogy: native VoWiFi is logging in with a chip card (SIM/AKA), Plus
  is an HTTPS client logging in to an API gateway with a username and password, and Orange is a
  VPN client into the bank's internal network that logs in with a certificate and an SMS password
  instead of the chip. The tunnel is the corporate one, but the identity does not come from the
  card.

## 16. How to reproduce the comparisons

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

# APK 1.13 (section 14): decompiling, signature, library versions
unzip -q orange-1.13.apk -d orange && unzip -q nju-1.13.apk -d nju
jadx -d /tmp/orange orange-1.13.apk
keytool -printcert -jarfile orange-1.13.apk          # Orange_Android_Certificate, SHA-256 B6:7A:FF:CD:…
unzip -l orange-1.13.apk 'META-INF/*'                # 2017-12-11 10:37 (nju: 10:36)
cat /tmp/orange/sources/pl/orangelabs/wificalling/BuildConfig.java
strings orange/lib/armeabi-v7a/libpjsua2.so | grep '^2\.7'  # 2.7.1.5603
strings orange/lib/x86/libstrongswan.so | grep TOTALLY # credential_manager.c patch
# Orange and nju native libraries: 72 files, all identical
for f in $(cd orange && find lib -name '*.so'); do cmp -s orange/$f nju/$f || echo "DIFF $f"; done
```

## 17. Glossary

Abbreviations and terms used in this analysis. Each entry gives the expansion, a short explanation
and the role the term plays in this app ("Here"). The first occurrence of a term in the text links
to its entry. Entries are grouped by topic and sorted alphabetically within each group.

### Operator network and IMS

- <a id="g-3gpp"></a>**3GPP** (*3rd Generation Partnership Project*). The body that writes the
  mobile network standards (UMTS, LTE, 5G) and IMS, including native VoWiFi. Here: its
  specifications are the source of the ePDG name (TS 23.003), the NAI format and the IMS headers
  that the app imitates.
- <a id="g-captive-portal"></a>**Captive portal**. A WiFi login page (hotel, airport) that
  intercepts traffic until the user accepts something. Here: before it brings up the tunnel, the app
  checks that `https://google.com` works. This detects a missing Internet connection and, in many
  cases, a captive portal the user has not logged in to yet.
- <a id="g-handover"></a>**Handover**. Moving an ongoing call from one network to another (e.g.
  from WiFi to LTE) without dropping it. Here: it does not exist, because the app has no access to
  the modem. Losing WiFi ends the call.
- <a id="g-ims"></a>**IMS** (*IP Multimedia Subsystem*). The operator's core network for voice and
  multimedia services over IP, driven by SIP. VoLTE and VoWiFi both use it. Here: the app registers
  with Orange's IMS over SIP inside the IPsec tunnel.
- <a id="g-mcc-mnc"></a>**MCC / MNC** (*Mobile Country Code / Mobile Network Code*). The country
  and network codes that start the IMSI and make up the 3GPP domain names. Here: MCC 260 is Poland
  and MNC 03 is Orange (3GPP domain names pad the MNC to three digits), hence `mnc003.mcc260` in the addresses and the check for the IMSI prefix
  `26003`.
- <a id="g-mgw"></a>**MGW** (*Media Gateway*). A node that carries and, if needed, transcodes media
  streams between networks, e.g. between IMS and the classic mobile network. Here: it appears in
  the diagram in section 3 as the far end of the RTP stream. The code does not show which Orange
  node actually handles it.
- <a id="g-mmtel"></a>**MMTel** (*Multimedia Telephony*). The telephony service in IMS (voice,
  video, supplementary services), marked with the ICSI
  `urn:urn-7:3gpp-service.ims.icsi.mmtel`. Here: the app puts it in the `Accept-Contact` header so
  the network treats the session as an ordinary phone call.
- <a id="g-p-cscf"></a>**P-CSCF** (*Proxy Call Session Control Function*). The first IMS node, which
  all of the phone's SIP signalling goes through. It is like an API gateway in front of the rest of
  IMS. Here: the P-CSCF address comes from the ePDG in the IKE Configuration Payload and becomes the
  SIP account's registrar and outbound proxy.
- <a id="g-rssi"></a>**RSSI** (*Received Signal Strength Indicator*). The strength of the received
  signal, given in dBm for WiFi. Values are negative and closer to zero is better. Here: thresholds
  of −79 dBm and −81 dBm with hysteresis decide when the service connects and disconnects.
- <a id="g-sbc"></a>**SBC** (*Session Border Controller*). An operator's edge SIP node, exposed to
  the Internet or other networks, that filters and rewrites signalling and media. Here: it appears
  only in the comparison with Plus's Calling+ app. Orange instead lets the client reach the P-CSCF
  through the tunnel.
- <a id="g-ussd"></a>**USSD** (*Unstructured Supplementary Service Data*). Codes such as `*100#`
  that the mobile network handles in a short text session. Here: the app does not intercept them
  and passes them to the native dialer.
- <a id="g-volte"></a>**VoLTE** (*Voice over LTE*). Voice calls through IMS on the 4G network instead
  of the older 2G/3G. Here: the app does not hand calls started over WiFi over to VoLTE.
- <a id="g-vowifi"></a>**VoWiFi / WiFi Calling** (*Voice over WiFi*). Operator calls over any WiFi
  and the Internet, with the same number as on the mobile network. The native version is built into
  the phone's firmware and authenticates with the SIM card. Here: the app does the same from an
  ordinary Google Play app, which is why it has to work around having no access to the card.

### Identities, the SIM card and authentication

- <a id="g-aaa"></a>**AAA** (*Authentication, Authorization, Accounting*). The server behind the
  ePDG that actually checks EAP and decides on access. Here: the app sets the expected AAA identity
  `C=PL, L=Warsaw, O=Orange, CN=cpar-kal-tb`, but the patch in `auth_cfg.c` means it is not
  checked.
- <a id="g-aes-cbc"></a>**AES-CBC and IV** (*Advanced Encryption Standard, Cipher Block Chaining*,
  *Initialization Vector*). The AES block cipher in chaining mode: before encryption each block is
  XORed with the previous ciphertext block, and the first one with the IV. The IV should be random so
  that the same message under the same key does not give the same ciphertext. Here: from version
  1.13 the passwords in the SMS are encrypted with AES-256-CBC, a zero IV and a one-time key from the
  phone (section 14).
- <a id="g-aka"></a>**AKA** (*Authentication and Key Agreement*, 3GPP TS 33.102). The 3GPP mechanism
  in which the network and the USIM application on the card authenticate each other using a shared
  key K, stored on the card and in the operator's authentication centre (AuC/HSS). The key never
  leaves the card. Here: an ordinary Google Play app has no access to these card
  functions, so AKA is not used at all.
- <a id="g-ca"></a>**CA** (*Certificate Authority*). An issuer of certificates. A trusted root CA
  certificate is the point from which a certificate chain is checked. Here: Orange Polska's
  `SArootCA` in `res/raw/cert.crt`, which has no real effect because of the strongSwan patches.
- <a id="g-csr"></a>**CSR** (*Certificate Signing Request*, PKCS#10). A request for a certificate:
  the public key and subject data, signed with the private key and sent to a CA. Here: the app
  creates one for an RSA 2048 key in the Android Keystore, always with the same subject
  `CN=OrangeLabCert`, and sends it together with the IMSI and IMEI.
- <a id="g-digest"></a>**Digest (MD5)** (*HTTP Digest Authentication*, RFC 2617, in SIP per
  RFC 3261). The server answers `401` with a one-time `nonce`, and the client sends back an MD5 hash
  instead of the password itself: computed from the username, realm and password, the `nonce`, and
  the request's method and URI. Here: this is how the app registers
  with Orange's IMS, using the SIP password from the SMS.
- <a id="g-eap"></a>**EAP** (*Extensible Authentication Protocol*, RFC 3748). A container for
  different authentication methods, carried among others in IKEv2 and 802.1X (WPA2-Enterprise).
  Here: the first IKE_AUTH round, with the VPN password from the SMS. The server picks the method.
- <a id="g-eap-aka"></a>**EAP-AKA** (RFC 4187, newer variant EAP-AKA' in RFC 5448). AKA wrapped in EAP. It is the
  standard way a phone with native VoWiFi authenticates to the ePDG with its SIM card. Here: absent.
  A client certificate and EAP with the password from the SMS take its place.
- <a id="g-eap-gtc"></a>**EAP-GTC** (*Generic Token Card*). An EAP method in which the client sends a
  password or token code in clear text inside EAP. Here: it is compiled in, so a fake ePDG can ask
  for it and receive the VPN password (section 10).
- <a id="g-eap-mschapv2"></a>**EAP-MSCHAPv2**. An EAP method based on Microsoft's password
  challenge-response. It uses MD4, and a captured exchange can be cracked offline. Here: one of the
  methods the server can choose, which is why the `md4` plugin was added to the build.
- <a id="g-eap-tls-peap"></a>**EAP-TLS / PEAP**. EAP methods based on TLS. EAP-TLS authenticates with
  a certificate, while PEAP builds a TLS tunnel that carries another method. Here: both are in the
  build (section 5), but the code does not show whether Orange's server used either.
- <a id="g-imei"></a>**IMEI** (*International Mobile Equipment Identity*). The identifier of the
  phone itself, not of the card. Here: sent during activation together with the IMSI and the CSR.
- <a id="g-ims-aka"></a>**IMS-AKA** (3GPP TS 33.203). AKA in SIP signalling: REGISTER with Digest
  `AKAv1-MD5`, usually followed by IPsec between the phone and the P-CSCF. Here: the
  `PJSIP_CRED_DATA_EXT_AKA` code is commented out, and plain Digest MD5 is used instead.
- <a id="g-impu"></a>**IMPU** (*IP Multimedia Public Identity*). The subscriber's public identity in
  IMS, under which others call them, as a SIP URI or tel URI. Here:
  `sip:+48<number>@ims.mnc003.mcc260.3gppnetwork.org` (the PJSUA2 account's `idUri`).
- <a id="g-imsi"></a>**IMSI** (*International Mobile Subscriber Identity*). The permanent subscriber
  identifier stored on the SIM card: MCC, MNC and the subscriber number. Here: sent during
  activation, part of the Local ID and the Digest username, and a change of IMSI gives the
  `SIM_CHANGED` error.
- <a id="g-local-remote-id"></a>**Local ID / Remote ID**. IKE identities: one's own (IDi) and the
  one expected from the other side (IDr). Here: the Local ID is an NAI with the IMSI, and the Remote
  ID is `ims`, which nobody checks after the patch.
- <a id="g-msisdn"></a>**MSISDN** (*Mobile Subscriber ISDN Number* per 3GPP TS 23.003, in older
  documents *Mobile Station International ISDN Number*). The subscriber's phone number.
  Here: it arrives in the activation SMS and goes into the IMPU `sip:+48<number>@…`.
- <a id="g-nai"></a>**NAI** (*Network Access Identifier*, RFC 7542). An identity in the form
  `user@realm`, used e.g. in EAP. For 3GPP packet core access from outside 3GPP (e.g. over WiFi and
  an ePDG) it looks like `0<IMSI>@nai.epc.…` (TS 23.003), where `0` means EAP-AKA and `6` EAP-AKA'. Here: the Local ID `A<IMSI>@nai.epc.…` imitates this format with a non-standard
  `A` prefix.
- <a id="g-self-signed"></a>**Self-signed certificate**. A certificate issued by itself, without a
  CA. Normally it is not trusted unless added explicitly. Here: the patch in
  `credential_manager.c` treats it as "TOTALLY trusted".
- <a id="g-x509"></a>**X.509**. The standard for public key certificates: subject, issuer, validity
  period, key and the CA's signature. Here: the client certificate from the activation server
  (second IKE_AUTH round) and the ePDG gateway's certificate.

### IPsec, IKEv2 and strongSwan

- <a id="g-byod-tnc"></a>**BYOD / TNC** (*Bring Your Own Device* / *Trusted Network Connect*).
  Checking a device's state (e.g. its OS version) before letting it into a network. In strongSwan
  for Android it is an optional client feature. Here: not needed. Orange tried to turn it off, but
  the libraries are still compiled (section 8).
- <a id="g-cp"></a>**CP / IKE Configuration Payload**. The part of IKEv2 in which the client asks
  for its configuration: a virtual IP address, DNS and, in 3GPP, the P-CSCF address (RFC 7651).
  Here: the app gets its virtual IP (`172.18.97.x`) and the P-CSCF addresses from it.
- <a id="g-epdg"></a>**ePDG** (*evolved Packet Data Gateway*). The operator's gateway for access
  through networks it does not trust (e.g. home WiFi). It terminates IPsec tunnels from phones and
  lets them into the operator's packet network and on to IMS. Here:
  `epdg.epc.mnc003.mcc260.pub.3gppnetwork.org`, to which strongSwan sets up the IKEv2 tunnel.
- <a id="g-esp"></a>**ESP** (*Encapsulating Security Payload*, RFC 4303). The part of IPsec that
  encrypts the actual data packets and protects their integrity (here with HMAC-SHA256, not a
  signature). Here: it runs in user space (`libipsec`), wrapped in
  UDP 4500, with the `aes256-sha256` proposal and no PFS.
- <a id="g-ikev2"></a>**IKEv2** (*Internet Key Exchange v2*, RFC 7296). The protocol that sets up
  IPsec: it negotiates algorithms, authenticates the peers and exchanges keys over UDP 500/4500. The
  first exchange is IKE_SA_INIT (algorithms and Diffie-Hellman), the second IKE_AUTH (identities,
  certificates, EAP, CP). Here: section 5 and the diagram in section 6.
- <a id="g-ipsec"></a>**IPsec**. A suite of protocols for encrypting and authenticating IP packets,
  most often used as a VPN. Here: the tunnel between the app and the ePDG that carries SIP and RTP.
- <a id="g-mobike"></a>**MOBIKE** (*IKEv2 Mobility and Multihoming*, RFC 4555). Moving a running
  tunnel to a new IP address without setting it up again, e.g. after switching WiFi networks. Here:
  disabled.
- <a id="g-nat-t"></a>**NAT-T** (*NAT Traversal*, RFC 3948). Wrapping ESP in UDP 4500 with keep-alive
  packets so that IPsec gets through a home router's NAT. Here: UDP encapsulation is forced
  (`libipsec` requires it), and NAT keep-alive packets go out every 45 s (`charon.keep_alive`).
- <a id="g-pfs"></a>**PFS** (*Perfect Forward Secrecy*). A fresh Diffie-Hellman exchange for every
  ESP key, so that leaking one key does not expose traffic encrypted with others. Here: disabled in
  the ESP proposal.
- <a id="g-proposal"></a>**Proposal**. The list of algorithms a peer offers for IKE or ESP: cipher,
  integrity, PRF and Diffie-Hellman group (`modp2048` is group 14, 2048 bits). Here: fixed to
  `aes256-sha256-prfsha256-modp2048` for IKE and `aes256-sha256` for ESP.
- <a id="g-split-tunneling"></a>**Split tunnelling**. Only part of the traffic goes through the VPN,
  and the rest goes to the Internet as usual. Here: only this app's traffic
  (`addAllowedApplication()`) and only selected routes.
- <a id="g-strongswan"></a>**strongSwan**. An open source IPsec/IKE implementation, the same one you
  can run e.g. on OpenWrt. The daemon is called `charon`, `libcharon` is its core as a library,
  `libstrongswan` holds shared functions (crypto, certificates) and `libipsec` is ESP in user space.
  Here: the `5.5.3dr2` snapshot with Orange's patches (section 8).
- <a id="g-swanctl"></a>**swanctl.conf**. strongSwan's newer configuration format (the vici
  interface), the successor to `ipsec.conf`. Here: the example in section 5 shows the equivalent of
  the app's configuration.
- <a id="g-tun"></a>**TUN**. A virtual IP-layer network interface through which a user-space program
  receives and sends whole packets. Here: the interface from `VpnService` that `libipsec` uses to
  exchange packets with the system.

### SIP, media and codecs

- <a id="g-amr"></a>**AMR** (*Adaptive Multi-Rate*). A narrowband speech codec (8 kHz,
  4.75–12.2 kbit/s) from GSM/UMTS networks. In RTP it has two packing modes (RFC 4867):
  bandwidth-efficient and byte-aligned (octet-align). Here: the second codec in order, in both
  modes with fixed PT numbers.
- <a id="g-amr-wb"></a>**AMR-WB** (*AMR Wideband*, G.722.2). A wideband speech codec (16 kHz), known
  as "HD Voice". Here: the app's preferred codec.
- <a id="g-dscp"></a>**DSCP / QoS** (*Differentiated Services Code Point*). A priority marker in the
  IP header that routers can act on. EF (46) is the class for voice. AF31 (26) is used for
  signalling in practice, although RFC 4594 recommends CS5 (40) for it. Here: `0x2E` (EF) for RTP and `0x1A` (AF31) for SIP.
- <a id="g-dtmf"></a>**DTMF / telephone-event** (*Dual-Tone Multi-Frequency*). Touch-tone dialling
  tones (e.g. in a hotline menu). In RTP they are sent as `telephone-event` events (RFC 4733).
  Here: on fixed PTs 110 (8 kHz) and 111 (16 kHz).
- <a id="g-early-media"></a>**Early media**. Audio before the call is answered, e.g. ringback or an
  operator announcement, controlled in IMS by the `P-Early-Media` header (RFC 5009). Here: supported,
  but with the `recevonly` typo in one branch.
- <a id="g-echo-canceller"></a>**Echo canceller** (AEC). Removing the loudspeaker's sound from the
  microphone so the other party does not hear their own echo. Here: the likely reason for the
  microphone source change in `android_jni_dev.c`.
- <a id="g-jitter-buffer"></a>**Jitter buffer**. A buffer that evens out the uneven gaps between RTP
  packets before the audio is played. Here: writing its trace (`TRACE_JB`) is always on in
  pjproject.
- <a id="g-mwi"></a>**MWI** (*Message Waiting Indication*). Notification of a new voicemail
  message. Here: disabled.
- <a id="g-payload-type"></a>**Payload type (PT)**. A number in the RTP header and in SDP that says
  which codec the packets carry. Numbers 96–127 are dynamic and the peers must agree on them. Here:
  hard-coded for Orange's network (AMR-WB 107 and 116, AMR 96 and 118, DTMF 110 and 111).
- <a id="g-pcma"></a>**PCMA** (G.711 A-law). An uncompressed 64 kbit/s codec, the standard of
  European telephone networks. Here: the fallback codec after AMR-WB and AMR.
- <a id="g-pjproject"></a>**pjproject / PJSIP / PJSUA2**. An open source SIP and media stack in C
  (by Teluu). PJSIP is the SIP part, and PJSUA2 is a high-level C++ API with a Java wrapper. Here:
  all of the app's telephony, from SVN trunk r5602 with Orange's patches (section 9).
- <a id="g-prack"></a>**PRACK / 100rel** (RFC 3262). Acknowledging provisional SIP responses (e.g.
  `183`) so they are not lost over UDP. Here: disabled.
- <a id="g-registrar"></a>**Registrar / outbound proxy**. A registrar accepts `REGISTER` and
  remembers where the client is. An outbound proxy is the server through which the client sends all
  its requests. Here: the P-CSCF plays both roles.
- <a id="g-rtp"></a>**RTP** (*Real-time Transport Protocol*, RFC 3550). Carries audio samples in UDP
  packets with a sequence number and a timestamp. Here: the call audio, inside the ESP tunnel.
- <a id="g-sdp"></a>**SDP** (*Session Description Protocol*, RFC 8866, formerly RFC 4566). The session description in the body of
  `INVITE` and its answer: addresses, ports, codecs and their PT numbers. The peers exchange an
  offer and an answer (RFC 3264, also used to put a call on hold). Here: the app offers AMR-WB, AMR
  and PCMA in it.
- <a id="g-sip"></a>**SIP** (*Session Initiation Protocol*, RFC 3261). A text signalling protocol
  similar to HTTP that sets up, changes and ends sessions. `REGISTER` announces availability,
  `INVITE` starts a call, and responses have HTTP-like codes (`180`, `200`, `401`, `486`). Here:
  registration with IMS and calls, over UDP from port 6000 inside the tunnel.
- <a id="g-sip-headers"></a>**Via, Call-ID, CSeq, tags**. Basic SIP headers: `Via` records the return
  path for responses, and its `branch` parameter identifies the transaction. `Call-ID` and the
  From/To tags identify the dialog, and `CSeq` is the request's sequence number. Here: Orange appends
  `;transport=` to `Via`, `CSeq` starts from a constant, and the identifiers come from the Java class
  `UUID` (section 9).
- <a id="g-softphone"></a>**Softphone**. A program that works as a phone on a computer or smartphone
  and calls over SIP. Here: the app is a softphone, but its tunnel to the ePDG makes it closer to
  native VoWiFi (section 15).
- <a id="g-srtp"></a>**SRTP** (*Secure Real-time Transport Protocol*, RFC 3711). RTP with encryption and integrity protection. Here:
  only in the description of Plus's Calling+. Orange's app does not need SRTP, because the IPsec
  tunnel encrypts all traffic.
- <a id="g-vad"></a>**VAD** (*Voice Activity Detection*). Detecting silence so that full packets are
  not sent during pauses in speech. Here: the code tries to turn it off too late, so it stays on.

### Android and building

- <a id="g-aar"></a>**AAR** (*Android Archive*). An Android library in one file: compiled code and
  resources. Here: `logs-release.aar` is the only Orange component without sources.
- <a id="g-abi"></a>**ABI / NDK** (*Application Binary Interface* / *Native Development Kit*). The NDK
  is the toolset for building C/C++ code for Android, and the ABI is the architecture it is built
  for (e.g. `armeabi-v7a`, `arm64-v8a`, `x86`). Here: `Application.mk` lists 6 ABIs.
- <a id="g-androguard"></a>**androguard**. A tool for static analysis of APK and DEX files. Here:
  used to read the nju 1.13 APK (section 13).
- <a id="g-keystore"></a>**Android Keystore**. The system key store. A private key cannot be
  exported from it, and operations (e.g. signing) are done by the system. Here: the RSA 2048 key for
  the client certificate and a separate `OrangeKeyAlias` key for encrypting the passwords.
- <a id="g-apk"></a>**APK** (*Android Package*). An app's installation file: a ZIP archive with DEX
  code, resources, `.so` libraries and a signature. Here: the nju 1.13 APK was compared with the code
  from the ZIP (section 13).
- <a id="g-bluetooth-sco"></a>**Bluetooth SCO** (*Synchronous Connection-Oriented*). The Bluetooth
  audio channel for calls, used by headsets. Here: turned on with `startBluetoothSco()`.
- <a id="g-buildconfig"></a>**BuildConfig**. A class that Gradle generates with constants from the
  build configuration. Here: it holds `APP_URL` and the test data, among others, and is missing
  from the package.
- <a id="g-dex"></a>**DEX** (*Dalvik Executable*). The format of compiled Java code on Android. Here:
  the activation server address and the test environment addresses were found in the nju APK's DEX.
- <a id="g-fabric"></a>**Fabric / Crashlytics**. A service that collects app crash reports, now part
  of Firebase. Here: its API key is in the manifest. It is a public identifier, not a secret.
- <a id="g-foreground-service"></a>**Foreground service and WakeLock**. A service with a permanent
  notification that the system does not kill in the background. `PARTIAL_WAKE_LOCK` keeps the CPU
  from sleeping. Here: both are turned on after SIP registration so incoming calls get through.
- <a id="g-gcmnetworkmanager"></a>**GcmNetworkManager**. A Google Play Services library for
  scheduling background tasks with conditions such as "only with network access". The predecessor
  of WorkManager. Here: it schedules the retries from `RepeatStack`.
- <a id="g-gradle"></a>**Gradle / AGP** (*Android Gradle Plugin*). The build system for Android apps
  and its Android plugin. Here: the app's Gradle files are missing from the package, and the nju APK
  was built with AGP 3.0.1.
- <a id="g-jadx"></a>**jadx**. A decompiler that turns the DEX code in an APK back into readable Java
  and decodes the resources (manifest, `res/`). The output is not the original source: there are no
  comments or local variable names. Here: used on the Orange 1.13 APK and to compare it with the nju
  APK (section 14).
- <a id="g-jni"></a>**JNI** (*Java Native Interface*). The mechanism for calls between Java and
  C/C++ code. Here: it connects Java with `libcharon` (through `libandroidbridge`) and with
  pjproject.
- <a id="g-new-outgoing-call"></a>**NEW_OUTGOING_CALL**. A system broadcast sent before an outgoing
  call, which an app can change or cancel (deprecated since Android 10). Here: taking over calls from
  the system dialer is built on it.
- <a id="g-product-flavour"></a>**Product flavour**. A Gradle variant of the same app with different
  resources or code, e.g. for another brand. Here: the package contains `orange` and `vProd`, and
  the `nju` flavour is visible only in the APK.
- <a id="g-sharedpreferences"></a>**SharedPreferences**. An app's simple key–value store, saved as
  an XML file. Here: it holds the VPN and SIP passwords, encrypted with a Keystore key.
- <a id="g-swig"></a>**SWIG**. A generator of wrappers that expose C/C++ libraries to Java and other
  languages. Here: it produced the Java API of PJSUA2 (`libpjsua2.so`).
- <a id="g-vpnservice"></a>**VpnService**. The Android API that lets an ordinary app build a VPN
  through a TUN interface, with the user's consent. Here: `CharonVpnService` is built on it.

### Licences, sources and archives

- <a id="g-corresponding-source"></a>**Corresponding Source**. A GPLv3 term: the complete source
  needed to build the program, including the scripts that control compilation. GPLv2 requires the
  same under the name *complete source code* ("plus the scripts used to control compilation"). Here: the package
  lacks the Gradle files, `BuildConfig` and the sources of `logs-release.aar` (section 11).
- <a id="g-cve"></a>**CVE** (*Common Vulnerabilities and Exposures*). A public vulnerability
  identifier, e.g. `CVE-2017-9023`. DoS (*Denial of Service*) is an attack that takes a service
  down. Here: two DoS fixes from the final strongSwan 5.5.3 that are not in the package.
- <a id="g-developer-release"></a>**Developer release (dr)**. A strongSwan development release ahead
  of the final version, e.g. `5.5.3dr2` before `5.5.3`. Here: the exact strongSwan base of the
  package.
- <a id="g-gpl"></a>**GPL** (*GNU General Public License*). A copyleft licence: whoever distributes
  the program must make its source available on the same terms. "v2+" (*or later*) lets you choose
  GPLv2 or a later version. Here: the licence of strongSwan, pjproject and (according to the file
  headers) the app itself.
- <a id="g-rfc1918"></a>**RFC 1918**. Private IPv4 address ranges (`10.0.0.0/8`, `172.16.0.0/12`,
  `192.168.0.0/16`) that are not routed on the Internet. Here: such addresses of Orange's internal
  network are hard-coded.
- <a id="g-software-heritage"></a>**Software Heritage / Wayback Machine**. Software Heritage is an
  archive of source code, and the Wayback Machine (Internet Archive) is an archive of web pages.
  Here: the first holds this repository, and the second was searched for the nju source page
  (section 13).
- <a id="g-svn"></a>**SVN, trunk, revision** (Subversion). An older version control system: the main
  branch is `trunk`, and each commit has a revision number `rN`. Here: pjproject was developed in
  SVN, and its git mirror records the revision in `git-svn-id` (r5602).
- <a id="g-upstream"></a>**Upstream**. The original project the code was taken from. Here: the
  official strongSwan and pjproject repositories that the package was compared with.

---

*Analysis prepared in December 2026 from the contents of this repository (a copy of
`WiFiCalling_src.zip`).*
