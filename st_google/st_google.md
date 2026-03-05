---
source: st_google/st_google.pdf
total_pages: 100
generated: 2026-03-05
---

<a id="page-1"></a><!-- page:1 -->

## Google Pixel Devices on Android 15 Security Target

## Google LLC

1600 AmphitheatreParkway MountainView,CA94043 USA

![](figures/p0001_fig0.png)

Version: 1.0 April 4, 2025


<a id="page-2"></a><!-- page:2 -->

## Table of Contents

- [**1 Security TargetIntroduction**](#page-1) — p.1
  - [1.1 SecurityTargetReference](#page-1) — p.1
  - [1.2 TOE Reference](#page-1) — p.1
  - [1.3 TOE Overview](#page-1) — p.1
  - [1.4 TOE Description](#page-1) — p.1
    - [1.4.1 TOE Architecture](#page-1) — p.1
    - [1.4.2 TOE Documentation](#page-1) — p.1
- [**1 Security TargetIntroduction**](#page-1) — p.1
- [**ConformanceClaims**](#page-12) — p.12
  - [2.1 Conformance Rationale](#page-2) — p.2
- [**Security Objectives**](#page-14) — p.14
  - [3.1 Security Objectivesfor the Operational Environment](#page-3) — p.3
- [**4 Extended Components Definition**](#page-4) — p.4
- [**5 SecurityRequirements**](#page-5) — p.5
  - [5.1 TOESecurityFunctional Requirements](#page-5) — p.5
    - [5.1.1 Security Audit(FAU). 5.1.2 Cryptographic Support (FCS)](#page-5) — p.5
    - [5.1.3 User Data Protection (FDP)](#page-5) — p.5
    - [5.1.4 Identification and Authentication (FIA)](#page-5) — p.5
    - [5.1.5 Security management (FMT)](#page-5) — p.5
    - [5.1.6 Protection of the TSF (FPT)](#page-5) — p.5
    - [5.1.7 TOE AcCeSS(FTA)](#page-5) — p.5
    - [5.1.8 TrustedPath/Channels(FTP)](#page-5) — p.5
  - [5.2 TOE Security Assurance Requirements](#page-5) — p.5
    - [5.2.1 Development (ADv)](#page-5) — p.5
    - [5.2.3 Life-cycle support (ALC)](#page-5) — p.5
    - [5.2.4 Tests (ATE)](#page-5) — p.5
    - [5.2.5 Vulnerability assessment (AVA)](#page-5) — p.5
- [**6 TOE Summary Specification**](#page-6) — p.6
- [**6.5**](#page-6) — p.6
  - [1.1 SecurityTargetReference](#page-6) — p.6
  - [1.2 TOE Reference](#page-6) — p.6
  - [1.3 TOE Overview](#page-6) — p.6
  - [1.4 TOE Description](#page-7) — p.7
    - [1.4.1 TOE Architecture](#page-8) — p.8
    - [1.4.2 TOE Documentation](#page-11) — p.11
- [**ConformanceClaims**](#page-12) — p.12
  - [2.1 Conformance Rationale](#page-13) — p.13
- [**Security Objectives**](#page-14) — p.14
  - [3.1 Security Objectivesfor the Operational Environment](#page-14) — p.14
- [**4 Extended Components Definition**](#page-16) — p.16
- [**5 SecurityRequirements**](#page-19) — p.19
  - [5.1 TOESecurityFunctional Requirements](#page-19) — p.19
    - [5.1.1 Security Audit(FAU). 5.1.2 Cryptographic Support (FCS)](#page-22) — p.22
    - [5.1.3 User Data Protection (FDP)](#page-37) — p.37
    - [5.1.4 Identification and Authentication (FIA)](#page-39) — p.39
    - [5.1.5 Security management (FMT)](#page-46) — p.46
    - [5.1.6 Protection of the TSF (FPT)](#page-55) — p.55
    - [5.1.7 TOE AcCeSS(FTA)](#page-58) — p.58
    - [5.1.8 TrustedPath/Channels(FTP)](#page-59) — p.59
  - [5.2 TOE Security Assurance Requirements](#page-61) — p.61
    - [5.2.1 Development (ADv)](#page-61) — p.61
- [**Guidance Documents (AGD)**](#page-62) — p.62
    - [5.2.3 Life-cycle support (ALC)](#page-63) — p.63
    - [5.2.4 Tests (ATE)](#page-64) — p.64
    - [5.2.5 Vulnerability assessment (AVA)](#page-64) — p.64
- [**6 TOE Summary Specification**](#page-66) — p.66
- [**User data protection**](#page-68) — p.68
- [**Security management**](#page-91) — p.91
- [**Identification and authentication**](#page-85) — p.85
- [**Protection of theTSF**](#page-92) — p.92
- [**TOE access**](#page-98) — p.98
- [**Trusted path/channels**](#page-99) — p.99
- [**Live Cycle**](#page-100) — p.100

![](figures/p0002_fig0.png)


<a id="page-3"></a><!-- page:3 -->

- [Table 4-PP_MDF_V3.3ExtendedComponents](#page-17) — p.17
- [Table 5 - MOD_BT_V1.0 Extended Components](#page-17) — p.17
- [Table6-MOD_WLANC_V1.0ExtendedComponents 17](#page-17) — p.17
- [Table 7 - MOD_BlO_V1.1 Extended Components](#page-18) — p.18
- [Table 8 - PKG_TLS_V1.1 Extended Components](#page-18) — p.18
- [Table 9 - MOD_MDM_AGENT_V1.0 Extended Components](#page-18) — p.18
- [Table10-PP_MDF_V3.3ExtendedAssuranceComponents](#page-18) — p.18
- [Table 11 - TOE Security Functional Components](#page-22) — p.22
- [Table 12 - PP_MDF_V3.3 Audit Events](#page-24) — p.24
- [Table 13-MOD_BT_V1.0AuditEvents](#page-25) — p.25
- [Table 16 - Security Management Functions](#page-53) — p.53
- [Table 17-BluetoothSecurity Management Functions](#page-53) — p.53
- [Table20-AuditEventTableReferences](#page-67) — p.67
- [Table 21 - Asymmetric Key Generation](#page-68) — p.68
- [Table22-Wi-FiAllianceCertificates](#page-69) — p.69
- [Table23-SaltNonces](#page-71) — p.71
- [Table 24 - BoringSSL Cryptographic Algorithms](#page-72) — p.72
- [Table 25- LockSettings Service KDF Cryptographic Algorithms](#page-72) — p.72
- [Table 26-TitanSecurity Chipsets](#page-72) — p.72
- [Table 27 - Titan M2 with v1.5.1 Firmware Cryptographic Algorithms](#page-73) — p.73
- [Table 28 - Titan M2 with v1.3.10 Firmware Cryptographic Algorithms](#page-73) — p.73
- [Table 29 - Titan M2 with v1.2.10 Firmware Cryptographic Algorithms](#page-73) — p.73
- [Table 30-Wi-Fi Chipsets](#page-74) — p.74
- [Table 32 - Google Tensor G3 Hardware Cryptographic Algorithms .74 Table 33- Google Tensor G2 Hardware Cryptographic Algorithms](#page-75) — p.75
- [Table 34 - Google Tensor Hardware Cryptographic Algorithms 75 Table 35- Functional Categories](#page-82) — p.82
- [.87 Table 38 - Power-up Cryptographic Algorithm Known Answer Tests](#page-97) — p.97
- [Android 15](#page-128) — p.128

![](figures/p0003_fig0.png)


<a id="page-4"></a><!-- page:4 -->

### Table 39 -Security Update Period 100

List of Figures

### Figure 1-Password Conditioning 76

![](figures/p0004_fig0.png)


<a id="page-5"></a><!-- page:5 -->

## Security Target Introduction

This section identifies the Security Target (ST) and Target of Evaluation (TOE) identification, ST conventions, ST conformance claims, and the ST organization.The TOE consists of the Pixel Devices on Android 15 provided by Google LLC. The TOE is being evaluated as a Mobile Device.

The Security Target contains thefollowing additional sections:

- Conformance Claims (Section 2)

- Security Objectives (Section 3)

- Extended Components Definition (Section 4)

- Security Requirements (Section 5)

- TOE Summary Specification(Section 6)

## AcronymsandTerminology

AA Assurance Activity

BAF Biometric Authentication Factor

CC Common Criteria

CCEVS CommonCriteriaEvaluationandValidationScheme

MDM MobileDeviceManagement

NFC NearField Communication

PBFPS Power-ButtonFingerprintSensor

PP Protection Profile

SAR Security Assurance Requirement

SEE Separate Execution Environment

SFR Security Functional Requirement

ST Security Target

TEE Trusted Execution Environment

TOE Target of Evaluation

UDFPS Under-Display Fingerprint Sensor

In UserInterface

## Conventions

The following conventions have been applied in this document:

- SecurityFunctional Requirements-Part 2 of the CC defines the approved setof operations that may be applied to functional requirements: iteration, assignment, selection, and refinement.

![](figures/p0005_fig0.png)


<a id="page-6"></a><!-- page:6 -->

- Iteration: allows a component to be used more than once with varying operations. In O the ST, iteration is indicated by a parenthetical number placed at the end of the two iterations of the FDP_ACC.1 requirement.

- Assignment:allowsthespecificationofanidentifiedparameter.Assignmentsare indicated using bold and are surrounded by brackets (e.g., [assignment]). Note that an assignment within a selection would beidentified in italics and with embedded bold brackets (e.g., [[selected-assignment!]]).

- Selection: allows the specification of one or more elements from a list. Selections are indicated using bold italics and are surrounded by brackets (e.g., [selection]).

- additions, and strike-through, for deletions (e.g., "... all objects .." or "... some big things ...").

- Other sections of the ST-Other sections of the ST usebolding tohighlight text of special interest,such as captions.

### 1.1 Security Target Reference

> [!NOTE]
> ST Title
> GooglePixel Devices onAndroid 15-Security Target
> ST Version
> 1.0
> STDate
> April 4, 2025

### 1.2 TOE Reference

> [!NOTE]
> TOEIdentification
> Google Pixel Devices on Android 15
> TOEDeveloper
> Google LLC
> Evaluation Sponsor
> Google LLC

### 1.3 TOE Overview

TheTargetofEvaluation(TOE)isGooglePixelDevicesonAndroid15.Alltheincludedphoneshavethe following information in common:

| Android OsVersion | Device Policy Version | Architecture | Security Patch Level |
| --- | --- | --- | --- |
| Android 15 | 128 | ARMv8 | December2024 |

TheToEconsistsofthefollowingdevices:

| Google Product | Model # | SoC | Kernel |
| --- | --- | --- | --- |
| Pixel 9 Pro XL | GZC4K,GQ57S,GGX8B | Google Tensor G4 | 6.1 |
| Pixel 9 Pro | GEC77,GWVK6,GR83Y | GoogleTensor G4 | 6.1 |
| Pixel9 | GUR25,G1B60,G2YBB | Google Tensor G4 | 6.1 |
| Pixel 9ProFold | GGH2X,GC15S | Google Tensor G4 | 6.1 |
| Pixel 9a | GXQ96,GTF7P,G3Y12 | Google Tensor G4 | 6.1 |
| Pixel 8Pro | G1NMW,GC3VE | GoogleTensorG3 | 6.1 |

![](figures/p0006_fig0.png)


<a id="page-7"></a><!-- page:7 -->

| Google Product | Model # | SoC | Kernel |
| --- | --- | --- | --- |
| Pixel 8 | GKWS6,G9BQD | Google Tensor G3 | 6.1 |
| Pixel 8a | G5760D,G6GPR,G8HHN | GoogleTensorG3 | 6.1 |
| Pixel Tablet | GTU8P | GoogleTensor G2 | 6.1 |
| Pixel Fold | G9FPL,G0B96 | GoogleTensorG2 | 6.1 |
| Pixel 7 Pro | GVU6C,G03Z5,GQML3 | GoogleTensorG2 | 6.1 |
| Pixel 7 | GE2AE,GFE4J,GP4BC | GoogleTensorG2 | 6.1 |
| Pixel 7a | GWKK3,GHL1X,G82U8, GODZQ | Google Tensor G2 | 6.1 |
| Pixel 6 Pro | GF5KQ,G8V0U,GLU0G | Google Tensor | 6.1 |
| Pixel 6 | GR1YH,GB7N6,G9S9B | Google Tensor | 6.1 |
| Pixel 6a | GX7AS,GB62Z,G1AZG,GB17L | Google Tensor | 6.1 |

Google manufacturers some of the phones in multiple variants, differing in size (the designations vary, from the "base" device not having any, and other models having something like "a" or "Pro") or build materials (entry and premium). The only differences between variants of a given device are build materials, screen type and size, battery capacity, cameras, RAM and Flash storage. The Pro phones are normally physically larger and have larger screen sizes, battery capacity and possibly RAM, while the "a" phones may have a smallerscreen ordifferent build materials.Storage options vary with each release and may be selectable by the customer of the device at purchase.

The TOE allows basic telephony features (make and receive phone calls, send and receive SMS/MMS messages) as well as advanced network connectivity (allowing connections to both 802.11 Wi-Fi and 5G/4G LTE/3G/2G mobile data networks). The TOE supports using client certificates to connect to access points offering WPA2/WPA3 networks with 802.1x/EAP-TLS, or alternatively connecting to cellular base stationswhenutilizingmobiledata.

The TOE offers mobile applications an Application Programming Interface (APl) including that provided by the Android framework and supports APl calls to the Android Management APls.

### 1.4 TOE Description

TheToEis a mobile device to support enterprises and individual users alike.

Some features and settings must be enabled for the TOE to operate in its evaluated configuration.The following features and settings must be enabled:

- Enable a password screen lock

- Do notuse Smart Lock

- Enable encryptionofWi-Fiand Bluetoothsecrets(NIAPmodeDPM APl)

- Do not use USB debugging

- Do not allow installation of applications from unknown sources

- Enable security logging

- Disable'Usage &Diagnostic'settings

- Disable Captive Portal Checking

- Loaded applications mustbeimplemented utilizing theNiAPSEC library

![](figures/p0007_fig0.png)


<a id="page-8"></a><!-- page:8 -->

AdminGuideonhowtoconfigurethesesettingsandfeatures.

#### 1.4.1 TOE Architecture

The TOE provides a rich APl to mobile applications and provides users installing an application the userandmobileapplicationdatastoredintheuser'sdatapartition.TheTOEusesakeyhierarchythat keysstoredintheTOE.

The TOE includes an additional hardware security chip (the Titan M2) that provides dedicated key storage1. The TOE makes this secure, hardware key storage available to mobile applications through the StrongBox extensions to the Android Keystore. Currently, the StrongBox extension is not used for any provides.

Finally, the TOE can interact with a Mobile Device Management (MDM) system to allow enterprise control of the configuration and operation of the device soasto ensure adherence toenterprise-wide policies (for example, restricting use of a corporate provided device's camera,forced configuration of relevant settings on the phone) while the MDM Server is used to issue the commands to the MDM Agent. The TOE includes an MDM Agent as part of the evaluated configuration. A user may choose to installathirdpartyMDMAgent,whichisout-of-scopeforthisevaluation.

The TOE includes several different levels of execution including (from lowest to highest): hardware, a Trusted Execution Environment, Android's bootloader, and Android's user space, which provides APls allowing applications to leverage the cryptographic functionality of the device.

## 1.4.1.1  Physical Boundaries

The TOE's physical boundary is the physical perimeter of its enclosure.The TOE runs Android as its software/OS,executing on the Google Tensor processors.The TOE does not include the user behavior.Further,thedeviceprovidesabuilt-inMDMAgent(downloadableMDMAgentsarenot consideredin-scope)tobeinstalled tolimitorpermitdifferentfunctionalityofthedevice.

The TOE communicates and interacts with 802.11-2012 Access Points and mobile data networks to establish network connectivity, and through that connectivity interacts with MDM servers that allow administrativecontroloftheTOE.

[^]: 1 Does not apply to the Pixel 6 Pro/6/6a

![](figures/p0008_fig0.png)


<a id="page-9"></a><!-- page:9 -->

## 1.4.1.2 Logical Boundaries

This section summarizes the securityfunctions provided bythePixel phones:

- Security audit

- Cryptographic support

- User data protection

- Identification and authentication

- Security management

- Protection of the TSF

- TOE access

- Trusted path/channels

## 1.4.1.2.1Security audit

The TOEimplementsthe SecurityLog and logcat that are stored in a circular memory buffers.An MDM (potentiallystoringthelogtoFlashortransmittingitscontentstotheMDMserver).Theselogmethods meet the logging requirements outlined by FAU_GEN.1 in PP_MDF_V3.3. Please see the Security audit sectionforfurtherinformation andspecifics.

### 1.4.1.2.2  Cryptographic support

The TOE includes multiple cryptographic libraries with CAVP certified algorithms for a wide range of authentication.Thesefunctions are supported withsuitable random bit generation,key derivation, salt These primitive cryptographic functions are used to implement security protocols such as TLS, EAP-TLS, encryption keys) used by the ToE. Many of these cryptographic functions are also accessible as services to applicationsrunningon theToE allowingapplicationdevelopersto ensure theirapplicationmeets the required criteria to remain compliant to PP_MDF_V3.3standards.

## 1.4.1.2.3  User data protection

The TOE controls access to system services by hosted applications, including protection of the Trust Anchor Database.Additionally,the TOE protects user and other sensitive data using encryption so that evenifadeviceisphysicallylost,thedataremainsprotected.TheTOE'sevaluatedconfiguration supports Android Enterprise profilesto provide additional separationbetween application and application data belonging to the Enterprise profile.Please see the Admin Guide for additional details regarding howto set up and useEnterpriseprofiles.

![](figures/p0009_fig0.png)


<a id="page-10"></a><!-- page:10 -->

#### 1.4.1.2.4ldentificationandauthentication

The TOEsupports a number of featuresrelated toidentification and authentication.From a user functions (e.g., choosing the keyboard input method or taking screen shots), a password (i.e., Password AuthenticationFactor)mustbecorrectlyentered tounlocktheTOE.Also,evenwhenunlocked,theTOE requirestheuserre-enterthepasswordtochangethepassword.Passwordsareobscuredwhenentered so they cannot be read from the ToE's display and the frequency of entering passwords is limited and whenaconfigurednumberoffailuresoccurs,theToEwillbewiped toprotectitscontents.Passwords can be constructed using upper and lower cases characters,numbers,and special characters and passwords up to 16 characters are supported. The TOE can also be configured to utilize a biometric authenticationfactor(fingerprints),tounlockthedevice(thisonlyworksafterthepasswordhasbeen enteredafterthedevicepowerson).

EAP-TLS,TLS,andHTTPSexchanges.

### 1.4.1.2.5Securitymanagement

The TOE provides all the interfaces necessary to manage the security functions identified throughout thisSecurityTargetaswellasotherfunctionscommonlyfoundinmobiledevices.Manyoftheavailable functions are available to users of the TOE while many are restricted to administrators operating throughaMobileDeviceManagementsolutiononcetheTOEhasbeenenrolled.OncetheTOEhasbeen

### 1.4.1.2.6 Protection of the TSF

The TOEimplements a number of features to protect itself to ensure the reliability and integrity of its security features.It protects particularly sensitive data such as cryptographickeys so that they are not accessible or exportable through the use ofthe applicationprocessor'shardware.TheToE disallows all read access to the Root Encryption Key (REK) and retains all keys derived from the REK within its Trusted ExecutionEnvironment(TEE).Application software can onlyusekeys derived from the REK by reference operating system on the device.

The TOE also provides its own timing mechanism to ensure that reliable time information is available (e.g., for log accountability). It enforces read, write, and execute memory page protections, uses address spacelayoutrandomization,and stack-based bufferoverflowprotectionstominimize thepotential to exploitapplicationflaws.Italsoprotectsitselffrommodificationbyapplicationsaswellastoisolatethe

TheTOEincludesfunctionstoperformself-testsandsoftware/firmwareintegritycheckingsothatit mightdetectwhenitisfailingormaybecorrupt.Ifanyself-testsfail,theTOEwillnotgointoan operational mode.Italsoincludesmechanisms(i.e.,verificationofthedigitalsignatureofeachnew image)sothattheToEitselfcanbeupdatedwhileensuringthattheupdateswillnotintroduce

![](figures/p0010_fig0.png)


<a id="page-11"></a><!-- page:11 -->

### 1.4.1.2.7 TOEaccess

The TOE can be locked, obscuring its display, by the user or after a configured interval of inactivity. The TOE also has the capability to display an administrator specified (using the TOE's MDM APl) advisory message (banner) when the user unlocks the ToE for the first use after reboot.

The TOE is also able to attempt to connect to wireless networks as configured.

### 1.4.1.2.8 Trusted path/channels

The TOE supports the use of IEEE 802.11-2012, 802.1X, and EAP-TLS and TLS, HTTPS to secure communications channels between itself and other trusted network devices.

#### 1.4.2 TOE Documentation

Google Pixel Phones on Android 15 Administrator Guidance Documentation, Version 1.0, April 4, 2025 [Admin Guide]

![](figures/p0011_fig0.png)


<a id="page-12"></a><!-- page:12 -->

![](figures/p0012_fig0.png)

## Conformance Claims

## This TOE is conformant to the following CC specifications:

- Common Criteria for Information Technology Security Evaluation Part 2: Security functional components, Version 3.1, Revision 5, April 2017.

- o Part2Extended

- Common Criteria for Information Technology Security Evaluation Part 3:Security assurance components, Version 3.1, Revision 5, April 2017.

- Part3Extended

- PP-Configuration for Mobile Device Fundamentals, Biometric enrolment and verification- for unlocking the device, Bluetooth, MDM Agents, and WLAN Clients, Version 1.0, 16 August 2023 (CFG_MDF-BIO-BT-MDMA-WLANC_V1.0)

- The PP-Configuration includes the following components: O

- Base-PP:ProtectionProfileforMobileDeviceFundamentals,Version3.3,12 September 2022 (PP_MDF_V3.3)

- PP-Module: collaborative PP-Module for Biometric enrolment and verificationfor unlocking the device - [BlOPP-Module], Version 1.1, September 12, 2022 (MOD_BIO_V1.1)

- PP-Module:PP-Module for Bluetooth,Version 1.0,15 April 2021 (MOD_BT_V1.0)

- PP-Module: PP-Module for MDM Agents, Version 1.0, 25 April 2019 (MOD_MDM_AGENT_V1.0)

- PP-Module:PP-Module for WLAN Clients,Version1.0,31 March 2022 (MOD_WLANC_V1.0)

- Package Claims:

- Functional Package for Transport Layer Security (TLS), Version 1.1, 1 March 2019 D (PKG_TLS_V1.1)

- Technical Decisions as of March 11, 2025:

| TD Number | Applied | Rationale |
| --- | --- | --- |
| TD0442-PKG_TLS_V1.1 | Yes |  |
| TD0469-PKG_TLS_V1.1 | No | ProductdoesnothaveaTLSserver |
| TD0497-MOD_MDM_AGENT_V1.0 | Yes |  |
| TD0499-PKG_TLS_V1.1 | Yes |  |
| TD0513-PKG_TLS_V1.1 | Yes |  |
| TD0600-MOD_BT_V1.0& MOD_MDM_AGENT_V1.0 | No | Using later PP-Configuration |
| TD0640-MOD_BT_V1.0 | Yes |  |
| TD0645-MOD_BT_V1.0 | Yes |  |
| TD0650-MOD_BT_V1.0& MOD_MDM_AGENT_V1.0 | Yes |  |
| TD0660-MOD_MDM_AGENT_V1.0 | Yes |  |

![](figures/p0012_fig1.png)


<a id="page-13"></a><!-- page:13 -->

| TD Number | Applied | Rationale |
| --- | --- | --- |
| TD0667-MOD_WLANC_V1.0 | Yes |  |
| TD0671-MOD_BT_V1.0 | Yes |  |
| TD0673-MOD_MDM_AGENT_V1.0 | Yes |  |
| TD0677-PP_MDF_V3.3 | Yes |  |
| TD0685-MOD_BT_V1.0 | Yes |  |
| TD0689-PP_MDF_V3.3 | Yes |  |
| TD0700-MOD_BIO_V1.1 | Yes |  |
| TD0703-MOD_WLANC_V1.0 | Yes |  |
| TD0704-PP_MDF_V3.3 | Yes |  |
| TD0707-MOD_BT_V1.0 | Yes |  |
| TD0710-MOD_WLANC_V1.0 | Yes |  |
| TD0714-MOD_BIO_V1.1 | Yes |  |
| TD0724-PP_MDF_V3.3 | Yes |  |
| TD0726-PKG_TLS_V1.1 | No | Productdoesnothave aTLSserver |
| TD0739-PKG_TLS_V1.1 | Yes |  |
| TD0755-MOD_MDM_AGENT_V1.0 | Yes |  |
| TD0770-PKG_TLS_V1.1 | No | ProductdoesnothaveaTLSServer |
| TD0779-PKG_TLS_V1.1 | No | ProductdoesnothaveaTLSServer |
| TD0797-MOD_WLANC_V1.0 | Yes |  |
| TD0837-MOD_WLANC_V1.0 | Yes |  |
| TD0844-PP_MDF_V3.3 | Yes |  |
| TD0871-PP_MDF_V3.3 | Yes |  |
| TD0892-MOD_BIO_V1.1 | Yes |  |

### 2.1 Conformance Rationale

#### The ST conforms to

PP_MDF_V3.3/MOD_BT_V1.0/MOD_WLANC_V1.0/MOD_BIO_V1.1/PKG_TLS_V1.1/MOD_MDM_AGENT _V1.0.For simplicity,this shallbe referenced as MDF/BT/WLANC/BIO/TLS/MDMA.As explained previously,the security problem definition,security objectives,and security requirements have been drawn from the PP.

The ST claims conformancewith thefollowingUse Casesin thePP_MDF_V3.3:

- USECASE1withthefollowingexceptions:

- For FCS_STC_EXT.1.2, "the user" is selected as Android will provide separate storage O managekeysforthepersonal spacewhile onlythe administrator can managekeys in the work profile

- FPT_TUD_EXT.5 is not applicable for Android as applications are not signed in this manner

- USECASE2withnoexceptions

![](figures/p0013_fig0.png)


<a id="page-14"></a><!-- page:14 -->

## 3

## Security Objectives

reproduces only the correspondingSecurity Objectivesforoperational environmentfor reader convenience.The MDF/BT/WLANC/BIO/TLS/MDMA offers additional information about theidentified securityobjectives,butthathasnotbeenreproducedhereandtheMDF/BT/WLANC/BIO/TLS/MDMA shouldbeconsulted ifthereisinterestinthatmaterial.

deviceand as such are applicabletothe GooglePixel Devices onAndroid 15TOE.

### 3.1 Security Objectives for the Operational Environment

#### PP_MDF_V3.3

OE.coNFiG TOE administrators will configure the MobileDevice securityfunctions correctly to create the intended security policy.

OE.NoTiFYTheMobileUserwill immediatelynotifytheadministratoriftheMobileDeviceislostor stolen.

OE.PRECAUTioNTheMobileUserexercisesprecautionstoreducetheriskoflossortheftoftheMobile Device.

OE.DATA_PROPER_USERAdministratorstakemeasurestoensurethatmobiledeviceusersare of the device.

### MOD_WLANC_V1.0

OE.NO_TOE_BYPASS Information cannot flowbetween external and internal networks located in differentenclaveswithoutpassingthroughtheToE.

OE.TRUSTED_ADMiNTOE Administrators aretrusted tofollow and apply all administratorguidancein a trusted manner.

### MOD_BIO_V1.1

OE.Protection The TOE environment shall provide the SEEto protect the TOE,the TOE configuration and biometricdataduringruntimeandstorage.

### MOD_MDM_AGENT_V1.0

OE.DATA_PROPER_ADMIN TOE Administrators are trusted tofollow and apply all administrator guidance in a trusted manner.

OE.DATA_PROPER_USER Users of the mobile device are trained to securely use the mobile device and apply all guidance in a trusted manner.

OE.IT_ENTERPRiSETheEnterpriseITinfrastructureprovidessecurityforanetworkthatisavailableto theTOEand mobiledevicesthatpreventsunauthorized access.

OE.MOBILE_DEVICE_PLATFORM The MDM Agent relies upon the trustworthy mobile platform and mobileplatform provides trusted updates and software integrity verification of the MDM Agent.

![](figures/p0014_fig0.png)


<a id="page-15"></a><!-- page:15 -->

#### OE.WiRELESS_NETWORKAwirelessnetworkwillbeavailabletothemobiledevices.

![](figures/p0015_fig0.png)

15of100


<a id="page-16"></a><!-- page:16 -->

![](figures/p0016_fig0.png)

4

## Extended Components Definition

All of the extended requirements in this ST are drawn from the MDF/BT/WLANC/BIO/TLS/MDMA.The MDF/BT/WLANC/BIO/TLS/MDMAdefinesthefollowingextendedrequirementsandsincetheyarenot redefinedinthisST,theMDF/BT/WLANC/BIO/TLS/MDMAshouldbeconsultedformoreinformation aboutthose CCextensions.

| Extended SFR | Name |
| --- | --- |
| FCS_CKM_EXT.1 | CryptographicKey Support |
| FCS_CKM_EXT.2 | CryptographicKey Random Generation |
| FCS_CKM_EXT.3 | CryptographicKey Generation |
| FCS_CKM_EXT.4 | Key Destruction |
| FCS_CKM_EXT.5 | TSF Wipe |
| FCS_CKM_EXT.6 | Salt Generation |
| FCS_HTTPS_EXT.1 | HTTPS Protocol |
| FCS_IV_EXT.1 | InitializationVectorGeneration |
| FCS_RBG_EXT.1 | Random Bit Generation |
| FCS_SRV_EXT.1 | CryptographicAlgorithmServices |
| FCS_SRV_EXT.2 | CryptographicAlgorithm Services |
| FCS_STG_EXT.1 | CryptographicKey Storage |
| FCS_STG_EXT.2 | Encrypted CryptographicKeyStorage |
| FCS_STG_EXT.3 | IntegrityofEncryptedKeyStorage |
| FDP_ACF_EXT.1 | SecurityAccessControlforSystemServices |
| FDP_ACF_EXT.2 | SecurityAccessControlforSystemResources |
| FDP_DAR_EXT.1 | ProtectedDataEncryption |
| FDP_DAR_EXT.2 | Sensitive Data Encryption |
| FDP_IFC_EXT.1 | SubsetInformationFlowControl |
| FDP_STG_EXT.1 | UserDataStorage |
| FDP_UPC_EXT.1/APPS | Inter-TSFUserDataTransferProtection(Applications) |
| FDP_UPC_EXT.1/BLUETOOTH | Inter-TSFUserDataTransferProtection(Bluetooth) |
| FIA_AFL_EXT.1 | AuthenticationFailureHandling |
| FIA_PMG_EXT.1 | Password Management |
| FIA_TRT_EXT.1 | AuthenticationThrottling |
| FIA_UAU_EXT.1 | Authentication for Cryptographic Operation |
| FIA_UAU_EXT.2 | Timing of Authentication |
| FIA_X509_EXT.1 | ValidationofCertificates |
| FIA_X509_EXT.2 | X509 CertificateAuthentication |
| FIA_X509_EXT.3 | RequestValidationofCertificates |
| FMT MOF_EXT.1 | ManagementofSecurityFunctionsBehavior |
| FMT_SMF_EXT.2 | SpecificationofRemediationActions |
| FMT_SMF_EXT.3 | CurrentAdministrator |
| FPT_AEX_EXT.1 | ApplicationAddressSpaceLayoutRandomization |
| FPT_AEX_EXT.2 | MemoryPagePermissions |
| FPT_AEX_EXT.3 | StackOverflowProtection |
| FPT_AEX_EXT.4 | Domain Isolation |
| FPT_AEX_EXT.5 | KernelAddressSpaceLayoutRandomization |
| FPT_BBD_EXT.1 | ApplicationProcessorMediation |

![](figures/p0016_fig1.png)

16 of 100


<a id="page-17"></a><!-- page:17 -->

| Extended SFR | Name |
| --- | --- |
| FPT_JTA_EXT.1 | JTAGDisablement |
| FPT_KST_EXT.1 | Key Storage |
| FPT_ KST_EXT.2 | No Key Transmission |
| FPT KST_EXT.3 | No PlaintextKey Export |
| FPT NOT_EXT.1 | Self-Test Notification |
| FPT_TST_EXT.1 | TSFCryptographicFunctionalityTesting |
| FPT_TST_EXT.2/PREKERNEL | TSF Integrity Checking(Pre-Kernel) |
| FPT_TST_EXT.2/POSTKERNEL | TSFIntegrity Checking(Post-Kernel) |
| FPT_TUD_EXT.1 | TrustedUpdate:TSFVersionQuery |
| FPT_TUD_EXT.2 | TSF UpdateVerification |
| FPT_TUD_EXT.3 | Application Signing |
| FPT_TUD_EXT.6 | Trusted UpdateVerification |
| FTA_SSL_EXT.1 | TSF-andUser-initiatedLockedState |
| FTP_ITC_EXT.1 | Trusted Channel Communication |

#### Table4-PP_MDF_V3.3ExtendedComponents

| Extended SFR | Name |
| --- | --- |
| FCS_CKM_EXT.8 | BluetoothKeyGeneration |
| FIA_BLT_EXT.1 | BluetoothUserAuthorization |
| FIA_BLT_EXT.2 | BluetoothMutualAuthentication |
| FIA_BLT_EXT.3 | Rejection of DuplicateBluetooth Connections |
| FIA_BLT_EXT.4 | Secure Simple Pairing |
| FIA_BLT_EXT.6 | TrustedBluetoothUserAuthorization |
| FIA_BLT_EXT.7 | UntrustedBluetoothUserAuthorization |
| FMT_SMF.1[modified] | SpecificationofManagementFunctions |
| FMT_SMF_EXT.1/BT | Specification of ManagementFunctions |
| FTP_E BLT_EXT.1 | BluetoothEncryption |
| FTP BLT_EXT.2 | PersistenceofBluetoothEncryption |
| FTP BLT_EXT.3/BR | BluetoothEncryptionParameters(BR/EDR) |
| FTP_BLT_EXT.3/LE | Bluetooth Encryption Parameters (LE) |

### Table5-MoD_BT_V1.0ExtendedComponents

| ExtendedSFR | Name |
| --- | --- |
| FCS_TLSC_EXT.1/WLAN | TLS ClientProtocol (EAP-TLSfor WLAN) |
| FCS_TLSC_EXT.2/WLAN | TLS Client Support for Supported Groups Extension (EAP-TLS for WLAN) |
| FCS_WPA_EXT.1 | Supported WPA Versions |
| FIA_PAE_EXT.1 | PortAccess EntityAuthentication |
| FIA_X509_EXT.1/WLAN | X.509CertificateValidation |
| FIA_X509_EXT.2/WLAN | X.509CertificateAuthentication(EAP-TLSforWLAN) |
| FIA_X509_EXT.6 | X.509CertificateStorage andManagement |
| FPT_TST_EXT.3/WLAN | TSF CryptographicFunctionalityTesting(WLAN Client) |
| FTA_WSE_EXT.1 | WirelessNetworkAccess |

### Table6-MOD_WLANC_V1.0ExtendedComponents

| Extended SFR | Name |
| --- | --- |
| FIA_MBE_EXT.1 | Biometricenrolment |
| FIA_MBE_EXT.2 | Qualityofbiometrictemplatesforbiometricenrolment |

![](figures/p0017_fig0.png)


<a id="page-18"></a><!-- page:18 -->

| Extended SFR | Name |
| --- | --- |
| FIA_MBV_EXT.1/PBFPS | Biometricverification |
| FIA_MBV_EXT.1/UDFPS | Biometric verification |
| FIA_MBV_EXT.1/USFPS | Biometricverification |
| FIA_MBV_EXT.2 | Qualityofbiometricsamplesforbiometricverification |
| FIA_MBV_EXT.3 | Presentationattackdetectionforbiometricverification |
| FPT BDP_EXT.1 | Biometric data processing |
| FPT KST_EXT.1[modified] | Key Storage |
| FPT_KST_EXT.2[modified] | No KeyTransmission |
| FPT_PBT_EXT.1 | Protectionofbiometrictemplate |

*Table7-MoD_BI0_V1.1ExtendedComponents*

| Extended SFR | Name |
| --- | --- |
| FCS_TLS_EXT.1 | TLS Protocol |
| FCS_TLSC_EXT.1 | TLS ClientProtocol |
| FCS_TLSC_EXT.2 | TLS ClientSupportforMutualAuthentication |
| FCS_TLSC_EXT.4 | TLS ClientSupportforRenegotiation |
| FCS_TLSC_EXT.5 | TLS ClientSupportforSupported GroupsExtension |

*Table8-PKG_TLS_V1.1ExtendedComponents*

| Extended SFR | Name |
| --- | --- |
| FAU_ALT_EXT.2 | AlertAgents |
| FCS_STG_EXT.4 | CryptographicKey Storage |
| FIA_ENR_EXT.2 | Agent Enrollment of MobileDevice into Management |
| FMT POL_E EXT.2 | AgentTrustedPolicyUpdate |
| FMT SMF_EXT.4 | SpecificationofManagementFunctions |
| FMT UNR_EXT.1 | User UnenrollmentPrevention |
| FTP _ITC_EXT.1(2) | TrustedChannel Communication |

*Table9-MoD_MDM_AGENT_V1.0ExtendedComponents*

| Extended SAR | Name |
| --- | --- |
| ALC_TSU_EXT.1 | Timely Security Updates |

![](figures/p0018_fig0.png)

18 of 100

*Table10-PP_MDF_V3.3ExtendedAssuranceComponents*


<a id="page-19"></a><!-- page:19 -->

## 5 Security Requirements

This section defines the Security Functional Requirements (SFRs) and Security Assurance Requirements (SARs) that serve to represent the security functional claims for the Target of Evaluation (TOE) and to scopetheevaluationeffort.

TheSFRsarefromtheMDF/BT/WLANC/BIO/TLS/MDMAdocuments.Therefinementsandoperations already performed in the MDF/BT/WLANC/BIO/TLS/MDMA are not identified (e.g., highlighted) here, rathertherequirementshavebeencopiedfromtheMDF/BT/WLANC/BIO/TLS/MDMAandanyresidual operations have been completed herein.Of particular note,the MDF/BT/WLANC/BIO/TLS/MDMA made anumberofrefinementsandcompletedsomeoftheSFRoperationsdefinedintheCommonCriteria (CC) and that PP should be consulted to identify those changes if necessary.

The SARs are from the MDF/BT/WLANC/BIO/TLS/MDMA documents, and includes all the relevant SARs. The SARs are effectively refined since requirement-specific'Evaluation Activities' are defined in the MDF/BT/WLANC/BIO/TLS/MDMA thatserve toensure correspondingevaluationswill yield more practical and consistent assurance.The MDF/BT/WLANC/BIO/TLS/MDMA should be consulted for the assurance activity definitions.

### 5.1 TOE Security Functional Requirements

The following table identifies the SFRs that are satisfied by Google Pixel Devices on Android 15 TOE.

| Requirement Class | PP | Requirement Component |
| --- | --- | --- |
| FAU:Security Audit | MOD_MDM_AGENT_V1.0 | FAU_ALT_EXT.2Alert Agents |
| FAU:Security Audit | PP_MDF_V3.3 | FAU_GEN.1AuditDataGeneration |
| FAU:Security Audit | MOD_BT_V1.0 | FAU_GEN.1/BTAuditData Generation(Bluetooth) |
| FAU:Security Audit | MOD_WLANC_V1.0 | FAU_GEN.1/WLANAuditDataGeneration(WirelessLAN) |
| FAU:Security Audit | MOD_MDM_AGENT_V1.0 | FAU_GEN.1(2)Audit Data Generation |
| FAU:Security Audit | PP_MDF_V3.3 | FAU_SAR.1AuditReview |
| FAU:Security Audit | MOD_MDM_AGENT_V1.0 | FAU_SEL.1(2) SecurityAudit EventSelection |
| FAU:Security Audit | PP_MDF_V3.3 | FAU_STG.4PreventionofAuditDataLoss |
| FAU:Security Audit | PP_MDF_V3.3 | FAU_STG.1AuditStorageProtection |
| FCS: Cryptographic Support | PP_MDF_V3.3 | FCS_CKM.1 Cryptographic Key Generation |
| FCS: Cryptographic Support | MOD_WLANC_V1.0 | FCS_CKM.1/WPA CryptographicKey Generation (SymmetricKeysforWPA2/WPA3Connections) |
| FCS: Cryptographic Support | PP_MDF_V3.3 | FCS_CKM.2/UNLOCKED Cryptographic Key Establishment |
| FCS: Cryptographic Support | PP_MDF_V3.3 | FCS_CKM.2/LOCKEDCryptographicKeyEstablishment |
| FCS: Cryptographic Support | MOD_WLANC_V1.0 | FCS_CKM.2/WLAN Cryptographic Key Distribution (Group TemporalKeyforWLAN) |
| FCS: Cryptographic Support | PP_MDF_V3.3 | FCS_CKM_EXT.1 Cryptographic Key Support |
| FCS: Cryptographic Support | PP_MDF_V3.3 | FCS_CKM_EXT.2CryptographicKeyRandomGeneration |
| FCS: Cryptographic Support | PP_MDF_V3.3 | FCS_CKM_EXT.3 Cryptographic Key Generation |
| FCS: Cryptographic Support | PP_MDF_V3.3 | FCS_CKM_EXT.4KeyDestruction |
| FCS: Cryptographic Support | PP_MDF_V3.3 | FCS_CKM_EXT.5 TSFWipe |
| FCS: Cryptographic Support | PP_MDF_V3.3 | FCS_CKM_EXT.6Salt Generation |
| FCS: Cryptographic Support | MOD_BT_V1.0 | FCS_CKM_EXT.8BluetoothKeyGeneration |
| FCS: Cryptographic Support | PP_MDF_V3.3 | FCS_COP.1/ENCRYPTCryptographicoperation |

![](figures/p0019_fig0.png)


<a id="page-20"></a><!-- page:20 -->

| RequirementClass | PP | Requirement Component |
| --- | --- | --- |
|  | PP_MDF_V3.3 | FCS_COP.1/HASH Cryptographic operation |
|  | PP MDF_V3.3 | FCS_COP.1/SIGN Cryptographic operation |
|  | PP MDF_V3.3 | FCS_COP.1/KEYHMACCryptographicoperation |
|  | PP MDF_V3.3 | FCS_COP.1/CONDITION Cryptographic operation |
|  | PP MDF_V3.3 | FCS_HTTPS_EXT.1 HTTPS Protocol |
|  | PP MDF_V3.3 | FCS_IV_EXT.1 InitializationVector Generation |
|  | PP MDF_V3.3 | FCS_RBG_EXT.1RandomBitGeneration |
|  | PP MDF_V3.3 | FCS_SRV_EXT.1 Cryptographic Algorithm Services |
|  | PP MDF_V3.3 | FCS_SRV_EXT.2CryptographicAlgorithmServices |
|  | PP_I MDF_V3.3 | FCS_STG_EXT.1 CryptographicKey Storage |
|  | PP_MDF_V3.3 | FCS_STG_EXT.2Encrypted CryptographicKeyStorage |
|  | PP_MDF_V3.3 | FCS_STG_EXT.3IntegrityofEncryptedKeyStorage |
|  | MOD_MDM_AGENT_V1.0 | FCS_STG_EXT.4CryptographicKeyStorage |
|  | PKG_TLS_V1.1 | FCS_TLS_EXT.1TLSProtocol |
|  | PKG_TLS_V1.1 | FCS_TLSC_EXT.1TLSClientProtocol |
|  | PKG_TLS_V1.1 | FCS_TLSC_EXT.4TLSClientSupportforRenegotiation |
|  | PKG_TLS_V1.1 | FCS_TLSC_EXT.2TLS ClientSupportfor Mutual Authentication |
|  | PKG_TLS_V1.1 | FCS_TLSC_EXT.5 TLS ClientSupport forSupported Groups Extension |
|  | MOD_WLANC_V1.0 | FCS_TLSC_EXT.1/WLAN TLS Client Protocol (EAP-TLS for WLAN) |
|  | MOD_WLANC_V1.0 | FCS_TLSC_EXT.2/WLANTLSClientSupportforSupported GroupsExtension(EAP-TLSforWLAN) |
|  | MOD_WLANC_V1.0 | FCS_WPA_EXT.1 Supported WPA Versions |
| FDP:User Data Protection | PP_MDF_V3.3 | FDP_ACF_EXT.1Security AccessControlforSystem Services |
| FDP:User Data Protection | PP_MDF_V3.3 | FDP_ACF_EXT.2 Security AccessControlforSystem Resources |
| FDP:User Data Protection | PP_MDF_V3.3 | FDP_DAR_EXT.1ProtectedData Encryption |
| FDP:User Data Protection | PP_MDF_V3.3 | FDP_DAR_EXT.2SensitiveDataEncryption |
| FDP:User Data Protection | PP_MDF_V3.3 | FDP_IFC_EXT.1 Subset InformationFlow Control |
| FDP:User Data Protection | PP_MDF_V3.3 | FDP_STG_EXT.1 User Data Storage |
| FDP:User Data Protection | PP_MDF_V3.3 | FDP_UPC_EXT.1/APPSInter-TSFUserDataTransfer Protection (Applications) |
| FDP:User Data Protection | PP_MDF_V3.3 | FDP_UPC_EXT.1/BLUETOOTHInter-TSFUserDataTransfer Protection(Bluetooth) |
| FIA:Identification& Authentication | PP_MDF_V3.3 | FIA_AFL_EXT.1AuthenticationFailure Handling |
| FIA:Identification& Authentication | MOD_BT_V1.0 | FIA_BLT_EXT.1BluetoothUserAuthorization |
| FIA:Identification& Authentication | MOD_BT_V1.0 | FIA_BLT_EXT.2BluetoothMutual Authentication |
| FIA:Identification& Authentication | MOD_BT_V1.0 | FIA_BLT_EXT.3Rejectionof DuplicateBluetooth Connections |
| FIA:Identification& Authentication | MOD _BT_V1.0 | FIA_BLT_EXT.4 Secure SimplePairing |
| FIA:Identification& Authentication | MOD_BT_V1.0 | FIA_BLT_EXT.6TrustedBluetoothUserAuthorization |
| FIA:Identification& Authentication | MOD _BT_V1.0 | FIA_BLT_EXT.7UntrustedBluetoothUserAuthorization |
| FIA:Identification& Authentication | MOD_MDM_AGENT_V1.0 | FIA_ENR_EXT.2AgentEnrollmentofMobileDeviceinto Management |
| FIA:Identification& Authentication | MOD_BIO_V1.1 | FIA_MBE_EXT.1Biometricenrolment |

![](figures/p0020_fig0.png)


<a id="page-21"></a><!-- page:21 -->

| Requirement Class | PP | Requirement Component |
| --- | --- | --- |
|  | MOD_BIO_V1.1 | FIA_MBE_EXT.2Qualityofbiometrictemplatesfor biometricenrolment |
|  | MOD_BIO_V1.1 | FIA_MBV_EXT.1/PBFPSBiometricverification |
|  | MOD_BIO_V1.1 | FIA_MBV_EXT.1/UDFPSBiometricverification |
|  | MOD_BIO_V1.1 | FIA_MBV_EXT.1/USFPSBiometricverification |
|  | MOD_BIO_V1.1 | FIA_MBV_EXT.2Qualityofbiometricsamplesforbiometric verification |
|  | MOD_BIO_V1.1 | FIA_MBV_EXT.3Presentationattackdetectionfor biometricverification |
|  | MOD_WLANC_V1.0 | FIA_PAE_EXT.1PortAccessEntityAuthentication |
|  | PP_MDF_V3.3 | FIA_PMG_EXT.1PasswordManagement |
|  | PP_MDF_V3.3 | FIA_TRT_EXT.1AuthenticationThrottling |
|  | PP_MDF_V3.3 | FIA_UAU.5MultipleAuthenticationMechanisms |
|  | PP_MDF_V3.3 | FIA_UAU.6/CREDENTIALRe-Authentication(Credential Change) |
|  | PP_MDF_V3.3 | FIA_UAU.6/LOCKED Re-Authentication(TSFLock) |
|  | PP_MDF_V3.3 | FIA_UAU.7Protected AuthenticationFeedback |
|  | PP_MDF_V3.3 | FIA_UAU_EXT.1 Authentication for Cryptographic Operation |
|  | PP_MDF_V3.3 | FIA_UAU_EXT.2 Timing of Authentication |
|  | PP_MDF_V3.3 | FIA_X509_EXT.1Validation ofCertificates |
|  | PP_MDF_V3.3 | FIA_X509_EXT.3RequestValidationof Certificates |
|  | PP_MDF_V3.3 | FIA_X509_EXT.2X509CertificateAuthentication |
|  | MOD_WLANC_V1.0 | FIA_X509_EXT.1/WLANX.509CertificateValidation |
|  | MOD_WLANC_V1.0 | FIA_X509_EXT.2/WLANX.509CertificateAuthentication (EAP-TLS for WLAN) |
|  | MOD_WLANC_V1.0 | FIA_x509_EXT.6X.509CertificateStorage and Management |
| FMT:Security Management | PP_MDF_V3.3 | FMT_MOF_EXT.1ManagementofSecurityFunctions Behavior |
| FMT:Security Management | MOD_MDM_AGENT_V1.0 | FMT_POL_EXT.2 AgentTrusted Policy Update |
| FMT:Security Management | PP_MDF_V3.3 | FMT_SMF.1SpecificationofManagementFunctions |
| FMT:Security Management | MOD_BT_V1.0 | FMT_SMF_EXT.1/BTSpecification of Management Functions |
| FMT:Security Management | MOD_WLANC_V1.0 | FMT_SMF.1/WLANSpecificationofManagementFunctions (WLAN Client) |
| FMT:Security Management | PP_MDF_V3.3 | FMT_SMF_EXT.2SpecificationofRemediationActions |
| FMT:Security Management | PP_MDF_V3.3 | FMT_SMF_EXT.3CurrentAdministrator |
| FMT:Security Management | MOD_MDM_AGENT_V1.0 | FMT_SMF_EXT.4SpecificationofManagementFunctions |
| FMT:Security Management | MOD_MDM_AGENT_V1.0 | FMT_UNR_EXT.1UserUnenrollmentPrevention |
| FPT:Protection of the TSF | PP_MDF_V3.3 | FPT_AEX_EXT.1 Application Address SpaceLayout Randomization |
| FPT:Protection of the TSF | PP_MDF_V3.3 | FPT_AEX_EXT.2MemoryPagePermissions |
| FPT:Protection of the TSF | PP_MDF_V3.3 | FPT_AEX_EXT.3Stack OverflowProtection |
| FPT:Protection of the TSF | PP_MDF_V3.3 | FPT_AEX_EXT.4DomainIsolation |
| FPT:Protection of the TSF | PP_MDF_V3.3 | FPT_AEX_EXT.5Kernel AddressSpaceLayout Randomization |

![](figures/p0021_fig0.png)


<a id="page-22"></a><!-- page:22 -->

![](figures/p0022_fig0.png)

Table11-TOESecurityFunctionalComponents

| Requirement Class | PP | Requirement Component |
| --- | --- | --- |
| Requirement Class | PP_MDF_V3.3 | FPT_BBD_EXT.1ApplicationProcessor Mediation |
| Requirement Class | MOD_BIO_V1.1 | FPT_BDP_EXT.1 Biometric data processing |
| Requirement Class | PP_MDF_V3.3 | FPT_JTA_EXT.1 JTAG Disablement |
| Requirement Class | PP_MDF_V3.3& MOD_BIO_V1.1 | FPT_KST_EXT.1Key Storage |
| Requirement Class | PP_MDF_V3.3& MOD_BIO_V1.1 | FPT_KST_EXT.2 NoKey Transmission |
| Requirement Class | PP_MDF_V3.3 | FPT_KST_EXT.3 No Plaintext Key Export |
| Requirement Class | PP_MDF_V3.3 | FPT_NOT_EXT.1Self-Test Notification |
| Requirement Class | MOD_BIO_V1.1 | FPT_PBT_EXT.1Protection of biometric template |
| Requirement Class | PP_MDF_V3.3 | FPT_STM.1 Reliable time stamps |
| Requirement Class | PP_MDF_V3.3 | FPT_TST_EXT.1 TSF Cryptographic Functionality Testing |
| Requirement Class | PP_MDF_V3.3 | FPT_TST_EXT.2/PREKERNEL TSFIntegrity Checking(Pre- Kernel) |
| Requirement Class | PP_MDF_V3.3 | FPT_TST_EXT.2/POSTKERNELTSFIntegrityChecking(Post- Kernel) |
| Requirement Class | MOD_WLANC_V1.0 | FPT_TST_EXT.3/WLAN TSF Cryptographic Functionality Testing(WLAN Client) |
| Requirement Class | PP_MDF_V3.3 | FPT_TUD_EXT.1Trusted Update:TSFVersionQuery |
| Requirement Class | PP_MDF_V3.3 | FPT_TUD_EXT.2TSFUpdateVerification |
| Requirement Class | PP_MDF_V3.3 | FPT_TUD_EXT.3 Application Signing |
| Requirement Class | PP_MDF_V3.3 | FPT_TUD_EXT.6TrustedUpdateVerification |
| FTA:TOE Access | PP_MDF_V3.3 | FTA_SSL_EXT.1 TSF-and User-initiated Locked State |
| FTA:TOE Access | PP_MDF_V3.3 | FTA_TAB.1 DefaultTOEAccessBanners |
| FTA:TOE Access | MOD_WLANC_V1.0 | FTA_WSE_EXT.1Wireless NetworkAccess |
| FTP:Trusted Path/Channels | MOD_BT_V1.0 | FTP_BLT_EXT.1 Bluetooth Encryption |
| FTP:Trusted Path/Channels | MOD_BT_V1.0 | FTP_BLT_EXT.2Persistenceof BluetoothEncryption |
| FTP:Trusted Path/Channels | MOD_BT_V1.0 | FTP_BLT_EXT.3/BRBluetoothEncryptionParameters (BR/EDR) |
| FTP:Trusted Path/Channels | MOD_BT_V1.0 | FTP_BLT_EXT.3/LE BluetoothEncryptionParameters(LE) |
| FTP:Trusted Path/Channels | MOD_WLANC_V1.0 | FTP_ITC.1/WLANTrustedChannelCommunication (Wireless LAN) |
| FTP:Trusted Path/Channels | PP_MDF_V3.3 | FTP_ITC_EXT.1TrustedChannelCommunication |
| FTP:Trusted Path/Channels | MOD_MDM_AGENT_V1.0 | FTP_ITC_EXT.1(2)TrustedChannelCommunication |
| FTP:Trusted Path/Channels | MOD_MDM_AGENT_V1.0 | FTP_TRP.1(2) Trusted Path(forEnrollment) |

### 5.1.1 Security Audit (FAU)

### 5.1.1.1 MOD_MDM_AGENT_V1.0:FAU_ALT_EXT.2AgentAlerts

### FAU_ALT_EXT.2.1

TheMDMAgentshallprovide analertvia thetrustedchannel totheMDMServerinthe event of any of the following audit events:

- successful application of policies to a mobile device,

- [receiving] periodic reachability events,


<a id="page-23"></a><!-- page:23 -->

#### FAU_ALT_EXT.2.2

The MDM Agent shall queue alerts if the trusted channel is not available.

## 5.1.1.2 PP_MDF_V3.3:FAU_GEN.1 AuditDataGeneration

### FAU_GEN.1.1

- [no otherevents].

The TSF shall be able to generate an audit record of the following auditable events:

- Start-upandshutdownoftheauditfunctions

- Allauditableeventsforthe[notselected]levelofaudit

- [Alladministrativeactions

- Start-up and shutdown of the OS

- Insertionorremovalofremovablemedia

- Specificallydefined auditableeventsinTable2ofthePP_MDF_V3.3

- [no additional auditable events]

| Requirement | Audit Event | Content |
| --- | --- | --- |
| FAU_GEN.1 | Start-up and shutdown of the audit functions |  |
| FAU_GEN.1 | Alladministrative actions |  |
| FAU_GEN.1 | Start-upandshutdownoftheRich OS |  |
| FAU_GEN.1 |  |  |
| FAU_SAR.1 |  |  |
| FAU_STG.1 |  |  |
| FAU_STG.4 |  |  |
| FCS_CKM.1 | [None]. |  |
| FCS_CKM.2/UNLOCKED |  |  |
| FCS_CKM.2/LOCKED |  |  |
| FCS_CKM_EXT.1 | [None] |  |
| FCS_CKM_EXT.2 |  |  |
| FCS_CKM_EXT.3 |  |  |
| FCS_CKM_EXT.4 |  |  |
| FCS_CKM_EXT.5 | [None] |  |
| FCS_CKM_EXT.6 |  |  |
| FCS_COP.1/ENCRYPT |  |  |
| FCS_COP.1/HASH |  |  |
| FCS_COP.1/SIGN |  |  |
| FCS_COP.1/KEYHMAC |  |  |
| FCS_COP.1/CONDITION |  |  |
| FCS_IV_EXT.1 |  |  |
| FCS_SRV_EXT.1 |  |  |
| FCS_STG_EXT.1 | Import ordestructionofkey. | Identity of key.Role and identity of requestor. |
| FCS_STG_EXT.1 | [None] |  |
| FCS_STG_EXT.2 |  |  |

![](figures/p0023_fig0.png)


<a id="page-24"></a><!-- page:24 -->

*Table12-PP_MDF_V3.3AuditEvents*

The TSF shall record within each audit record at least the following information:

- Dateand timeoftheevent

- Type of event

- Subject identity

- The outcome (success or failure) of the event

- AdditionalinformationinTable12-PP_MDF_V3.3AuditEventsfromTable2(ofthe PP_MDF_V3.3)

-  [no additional information]

(TD0724 applied)

![](figures/p0024_fig0.png)

| Requirement | Audit Event | Content |
| --- | --- | --- |
| FCS_STG_EXT.3 | Failuretoverifyintegrityofstored key. | Identity of keybeingverified. |
| FDP_ACF_EXT.1 |  |  |
| FDP_DAR_EXT.1 | [None] |  |
| FDP_DAR_EXT.2 | [None] |  |
| FDP_IFC_EXT.1 |  |  |
| FDP_STG_EXT.1 | Additionorremovalofcertificate fromTrust AnchorDatabase. | Subjectnameofcertificate. |
| FIA_PMG_EXT.1 |  |  |
| FIA_TRT_EXT.1 |  |  |
| FIA_UAU.5 |  |  |
| FIA_UAU.7 |  |  |
| FIA_UAU_EXT.1 |  |  |
| FIA_X509_EXT.1 | FailuretovalidateX.509v3 certificate. | Reasonforfailureofvalidation. |
| FIA_X509_EXT.2 |  |  |
| FMT_MOF_EXT.1 |  |  |
| FPT_AEX_EXT.1 |  |  |
| FPT_AEX_EXT.2 |  |  |
| FPT_AEX_EXT.3 |  |  |
| FPT_JTA_EXT.1 |  |  |
| FPT_KST_EXT.1 |  |  |
| FPT KST _EXT.2 |  |  |
| FPT KST_EXT.3 |  |  |
| FPT_NOT_EXT.1 | [None] | [Noadditionalinformation] |
| FPT_STM.1 |  |  |
| FPT_TST_EXT.1 | Initiation ofself-test. |  |
| FPT_TST_EXT.1 | Failure ofself-test. | [Noadditionalinformation] |
| FPT_TST_EXT.2/PREKERNEL | Start-up of TOE. |  |
| FPT_TST_EXT.2/PREKERNEL | [None] | [Noadditionalinformation] |
| FPT_TUD_EXT.1 |  |  |
| FTA_SSL_EXT.1 |  |  |
| FTA_TAB.1 |  |  |

### FAU_GEN.1.2


<a id="page-25"></a><!-- page:25 -->

## 5.1.1.3 MOD_BT_V1.O:FAU_GEN.1/BT Audit Data Generation(Bluetooth)

## FAU_GEN.1.1/BT

TheTSF shall be able to generate an audit record of the following auditable events:

- Start-up and shutdown of the audit functions

- All auditable eventsforthe[not specified] level of audit

- [Specifically defined auditableeventsintheAuditableEventstable(of the MOD_BT_V1.0 showninTable13-MOD_BT_V1.0AuditEvents]

| Requirement | Audit Event | Content |
| --- | --- | --- |
| FCS_CKM_EXT.8 |  |  |
| FIA_BLT_EXT.1 | Failed user authorization of Bluetooth device. | User authorization decision (e.g., user rejected connection, incorrect pin entry). |
| FIA_BLT_EXT.1 | Faileduserauthorizationforlocal BluetoothService. | [last[2]octetsofthe]BD_ADDR and[no otherinformation]. Bluetoothprofile.Identityoflocal servicewith[serviceID]. |
| FIA_BLT_EXT.2 | InitiationofBluetoothconnection. | [last[2]octetsofthe]BD_ADDR and[no otherinformation]. |
| FIA_BLT_EXT.2 | FailureofBluetoothconnection. | Reasonforfailure. |
| FIA_BLT_EXT.4 |  |  |
| FIA_BLT_EXT.6 |  |  |
| FIA_BLT_EXT.7 |  |  |
| FTP_BLT_EXT.1 |  |  |
| FTP_BLT_EXT.2 |  |  |
| FTP_BLT_EXT.3/BR |  |  |
| FTP_BLT_EXT.3/LE |  |  |

#### FAU_GEN.1.2/BT

TheTSFshall recordwithineach auditrecord atleastthefollowinginformation:

- Dateand timeoftheevent

- Type of event

- Subject identity

- Theoutcome(success orfailure)of the event

- For each audit event type,based on the auditable event definitions of thefunctional components included in thePP/ST, [Additional information in the AuditableEvents table(of the MOD_BT_V1.0)]

#### (TD0707&TD0645applied)

5.1.1.4 MOD_WLANC_V1.O:FAU_GEN.1/WLAN Audit Data Generation (Wireless LAN)

## FAU_GEN.1.1/WLAN

The TSF shall [invoke platform-provided functionality] to generate an audit record of thefollowingauditableevents:

![](figures/p0025_fig0.png)


<a id="page-26"></a><!-- page:26 -->

- Startup and shutdown of the audit functions;

- All auditable eventsforthe[notspecified]levelof audit; and

- [all auditableeventsformandatorySFRsspecified inTable2andselected SFRsin Table5(of the MOD_WLANC_V1.0 shown inTable 14-MOD_WLANC_V1.0Audit Events)]

| Requirement | Audit Event | Content |
| --- | --- | --- |
| FAU_GEN.1/WLAN |  |  |
| FCS_CKM.1/WPA |  |  |
| FCS_CKM.2/WLAN |  |  |
| FCS_TLSC_EXT.1/WLAN | FailuretoestablishanEAP-TLS session. | Reason for failure. Non-TOE endpoint of connection. |
| FCS_TLSC_EXT.1/WLAN | Establishment/terminationofan EAP-TLS session. | Non-TOE endpoint of connection. |
| FCS_TLSC_EXT.2/WLAN |  |  |
| FCS_WPA_EXT.1 |  |  |
| FIA_PAE_EXT.1 |  |  |
| FIA_X509_EXT.1/WLAN | FailuretovalidateX.509v3 certificate. | Reasonforfailure ofvalidation. |
| FIA_X509_EXT.2/WLAN |  |  |
| FIA_X509_EXT.6 | Attemptstoload certificates. |  |
| FIA_X509_EXT.6 | Attemptstorevoke certificates. |  |
| FMT_SMF.1/WLAN |  |  |
| FPT_TST_EXT.3/WLAN | Execution ofthissetofTSFself- tests. | (Done as part of FPT_TST_EXT.1) |
| FPT_TST_EXT.3/WLAN | [None]. | [None]. |
| FTA_WSE_EXT.1 | All attemptsto connectto access points. | For each accesspointrecord the [Complete SSID and MAC] of the MACAddress Success and failures (including reason for failure). |
| FTP_ITC.1/WLAN | Allattemptstoestablishatrusted channel. | Identificationofthenon-TOE endpoint of the channel. |

#### FAU_GEN.1.2/WLAN

The [ToEPlatform] shall record within each audit record at least the following information:

- Date and time of the event, type of event, subject identity, (if relevant) the outcome (success or failure) of the event; and

- For each audit event type, based on the auditable event definitions of the functional componentsincluded in the PP-Module/ST, [Additional Audit Record Contents as MOD_WLANC_V1.0 Audit Events)]

![](figures/p0026_fig0.png)


<a id="page-27"></a><!-- page:27 -->

## FAU_GEN.1.2(2)

Refinement:The[ToEplatform] shall record within each MDM Agent audit record at least the following information:

- a.Date and time of the event, type of event, subject identity, (if relevant) the outcome MOD_MDM_AGENT_V1.0showninTable15-MOD_MDM_AGENT_V1.0Audit Events);and

- For each audit event type, based on the auditable event definitions of the functional components included in the PP-Module/ST, [no other information].

(TD0660 applied)

![](figures/p0027_fig0.png)

## 5.1.1.5 MOD_MDM_AGENT_V1.O:FAU_GEN.1(2) Audit Data Generation(MDM Agent)

## FAU_GEN.1.1(2)

Refinement:The MDM Agent shall[invoke platform-provided functionality] to generate an MDM Agent audit record of the following auditable events:

- Startup and shutdownoftheMDMAgent;

- All auditable eventsfor[notspecified] level of audit; and

- [MDM policy updated,any modificationcommanded bytheMDMServer,specifically defined auditableevents listed inTable1(oftheMOD_MDM_AGENT_V1.0shownin Table15-MOD_MDM_AGENT_V1.0AuditEvents,and[nootherevents]].

| Requirement | Auditable Events | Additional Audit Record Contents |
| --- | --- | --- |
| FAU_ALT_EXT.2 | Success/failure ofsending alert. | No additionalinformation. |
| FAU_GEN.1(2) | None. | N/A |
| FAU_SEL.1(2) | Allmodificationsto the audit configurationthatoccurwhilethe audit collectionfunctions are operating. | No additional information. |
| FCS_STG_EXT.4/ FCS_STG_EXT.1(2) | None. |  |
| FCS_TLSC_EXT.1 | FailuretoestablishaTLSsession. | Reasonfor failure. |
| FCS_TLSC_EXT.1 | Failure to verify presented identifier. | Presentedidentifierandreference identifier. |
| FCS_TLSC_EXT.1 | Establishment/terminationofa TLS session. | Non-TOE endpoint of connection. |
| FIA_ENR_EXT.2 | Enrollment in management. | ReferenceidentifierofMDM Server. |
| FMT_POL_EXT.2 | Failure of policy validation. | Reasonforfailureofvalidation. |
| FMT_SMF_EXT.4 | Outcome(Success/failure)of function. | No additional information. |
| FMT_UNR_EXT.1.1 | [Attempttounenroll] | Noadditionalinformation. |
| FTP_ITC_EXT.1(2) | Initiationandterminationof trusted channel. | Trusted channel protocol. Non- TOE endpoint of connection. |


<a id="page-28"></a><!-- page:28 -->

## 5.1.1.6 PP_MDF_V3.3:FAU_SAR.1 AuditRevieW

#### FAU_SAR.1.1

### FAU_SAR.1.2

The TSF shall provide the audit records in a manner suitable for the user to interpret the information.

## 5.1.1.7 MOD_MDM_AGENT_V1.O:FAU_SEL.1(2) SecurityAuditEventSelection

### FAU_SEL.1.1(2)

The TSF shall provide[the administrator] with the capability to read [all audited events andrecordcontents]fromtheauditrecords.

events to be audited from the set of all auditable events based on the following attributes:

- [event type]

- [successof auditablesecurity events,failure of auditablesecurity events,[no other attributes]].

## 5.1.1.8 PP_MDF_V3.3:FAU_STG.1 Audit StorageProtection

### FAU_STG.1.1

### FAU_STG.1.2

The TSF shall be able to [prevent] unauthorized modifications to the stored audit recordsin the audit trail.

## 5.1.1.9 PP_MDF_V3.3:FAU_STG.4PreventionofAuditDataLoss

#### FAU_STG.4.1

The TSF shall [overwrite the oldest stored audit records] if the audit trail is full.

## 5.1.2 Cryptographic Support (FCS)

## 5.1.2.1 PP_MDF_V3.3:FCS_CKM.1 Cryptographic Key Generation

### FCS_CKM.1.1

The TSF shall protect the stored audit records in the audit trail from unauthorized deletion.

The TSF shall generate asymmetric cryptographic keys in accordance with a specified cryptographickey generation algorithm [

- [FIPSPUB186-5,“DigitalSignatureStandard(DSS)",AppendixB.3],

- ECCschemesusing["NISTcurves"P-384and[P-256,P-521]that meet the following:[FIPSPUB186-5,"Digital SignatureStandard(DSS)",AppendixB.4]]

1.

(TD0871 applied)

![](figures/p0028_fig0.png)


<a id="page-29"></a><!-- page:29 -->

## 5.1.2.2 for WPA2/WPA3Connections)

#### FCS_CKM.1.1/WPA

The TSF shall generate symmetric cryptographic keys in accordance with a specified cryptographickey generation algorithm[PRF-384 and[PRF-512,PRF-704](as defined in IEEE 802.11-2012]] and specified key sizes[256bits and[128bits,192 bits]]using a Random Bit Generator as specified in FCS_RBG_EXT.1.

## 5.1.2.3 PP_MDF_V3.3:FCS_CKM.2/UNLOCKED Cryptographic Key Establishment

### FCS_CKM.2.1/UNLOCKED

The TSF shall perform cryptographickey establishment in accordance with a specified cryptographic key establishment method [

- ·[RsA-basedkey establishmentschemes] that meet thefollowing[

- NIST Special Publication 800-56B,"Recommendation for Pair-Wise Key EstablishmentSchemesUsingIntegerFactorizationCryptography"]

- [Ellipticcurve-basedkeyestablishmentschemes] thatmeetthefollowing:[NiST SpecialPublication800-56A Revision3,"RecommendationforPair-WiseKey EstablishmentSchemesUsingDiscreteLogarithmCryptography"]

].

## 5.1.2.4 PP_MDF_V3.3:FCS_CKM.2/LOCKED Cryptographic Key Establishment

### FCS_CKM.2.1/LOCKED

The TSF shall perform cryptographic key establishment in accordance with a specified cryptographic key establishment method: [

- [RSA-based keyestablishmentschemes] thatmeetthefollowing:[NisTSpecial Publication800-56B,"RecommendationforPair-WiseKeyEstablishmentSchemes Using IntegerFactorization Cryptography"]

] for the purposes of encrypting sensitive data received while the device is locked.

## 5.1.2.5 MOD_WLANC_V1.0:FCS_CKM.2/WLAN Cryptographic Key Distribution(Group Temporal Key for WLAN)

#### FCS_CKM.2.1/WLAN

The TSF shall decrypt Group Temporal Key in accordance with a specified cryptographic keydistributionmethod[AESKeyWrap(as defined inRFC3394)inanEAPOL-Key frame (asdefinedinIEEE802.11-2012forthepacketformatandtimingconsiderations]and does not expose the cryptographic keys.

## 5.1.2.6 PP_MDF_V3.3:FCS_CKM_EXT.1 Cryptographic Key Support

### FCS_CKM_EXT.1.1

TheTSFshall support[immutablehardware]REKswith a[symmetric]key of strength [256 bits].

![](figures/p0029_fig0.png)


<a id="page-30"></a><!-- page:30 -->

#### FCS_CKM_EXT.1.2

EachREKshall behardware-isolatedfrom theOSon theTSFinruntime.

#### FCS_CKM_EXT.1.3

## 5.1.2.7 PP_MDF_V3.3:FCS_CKM_EXT.2 Cryptographic Key Random Generation

### FCS_CKM_EXT.2.1

All DEKs shall be [

- randomly generated

]with entropy corresponding tothe security strength of AES key sizes of [256] bits.

## 5.1.2.8 PP_MDF_V3.3:FCS_CKM_EXT.3 CryptographicKey Generation

#### FCS_CKM_EXT.3.1

The TSF shall use [

- asymmetricKEKsof[128bits]securitystrength,

- strengthofthekeysencryptedbytheKEK

].

#### FCS_CKM_EXT.3.2

The TSF shall generate all KEKs using one of the following methods:

- Derive the KEK from a Password Authentication Factor according to FCS_COP.1.1/CONDITIONand

[

1.

## 5.1.2.9 PP_MDF_V3.3:FCS_CKM_EXT.4Key Destruction

### FCS_CKM_EXT.4.1

The TSF shall destroy cryptographic keys in accordance with the specified cryptographic keydestructionmethods:

- by clearing the KEK encrypting the target key

- in accordance with the following rules

- O Forvolatilememory,thedestructionshallbeexecutedbyasingledirect overwrite[consisting of zeroes].

- GeneratetheKEKusing anRBGthatmeetsthisprofile(asspecified in FCS_RBG_EXT.1)

- GeneratetheKEKusingakeygenerationschemethatmeetsthisprofile(as specified in FCS_CKM.1)

- Combine theKEKfromotherKEKsin a way thatpreservestheeffectiveentropy of each factor by[concatenating thekeys and using a KDF(as described inSP800108), encrypting one key with another]

![](figures/p0030_fig0.png)


<a id="page-31"></a><!-- page:31 -->

#### FCS_CKM_EXT.4.2

The TSF shall destroy all plaintext keying material and critical security parameters when no longer needed.

## 5.1.2.10 PP_MDF_V3.3:FCS_CKM_EXT.5 TSF Wipe

### FCS_CKM_EXT.5.1

The TSF shall wipe all protected data by [

- Cryptographically erasing the encryptedDEKsortheKEKsinnon-volatilememory byfollowingtherequirementsinFCS_CKM_EXT.4.1

- OverwritingallPDaccordingtothefollowingrules:

- O ForEEPRoM,thedestructionshallbeexecutedbyasingledirectoverwrite consistingofapseudorandompatternusingtheTSF'sRBG(asspecifiedin FCS_RBG_EXT.1), followed by a read-verify.

- Forflashmemory,thatisnotwear-leveled,thedestructionshallbeexecuted [by a blockerase thaterases thereferencetomemory thatstores data aswell as the data itself].

- Forflashmemory,that iswear-leveled,thedestructionshall beexecuted[by a blockerase].

- Fornon-volatilememoryotherthanEEPROMandflash,thedestructionshall beexecutedbyasingledirectoverwritewitharandompatternthatis changed before each write.].

### FCS_CKM_EXT.5.2

The TSF shall perform a power cycle on conclusion of the wipe procedure.

### 5.1.2.11 PP_MDF_V3.3:FCS_CKM_EXT.6SaltGeneration

#### FCS_CKM_EXT.6.1

TheTSFshallgenerateall saltsusinganRBG thatmeetsFCS_RBG_EXT.1.

### 5.1.2.12 MOD_BT_V1.O:FCS_CKM_EXT.8BluetoothKeyGeneration

#### FCS_CKM_EXT.8.1

The TSF shall generate public/private ECDH key pairs every [time a connection between devices is established].

![](figures/p0031_fig0.png)

- O Fornon-volatileEEPROM,thedestructionshallbeexecutedbyasingledirect overwrite consisting of a pseudo random pattern using the TSF's RBG (as specified in FCS_RBG_EXT.1), followed by a read-verify.

- O executed[byablockerasethaterasesthereferencetomemorythatstores dataaswellasthedataitself].

- O For non-volatile flash memory, that is wear-leveled, the destruction shall be executed[byablockerase].

- Fornon-volatilememoryotherthanEEPROMandflash,thedestructionshallbe executed by a single direct overwrite with a random pattern that is changed before each write.


<a id="page-32"></a><!-- page:32 -->

### 5.1.2.13 PP_MDF_V3.3:FCS_COP.1/ENCRYPT Cryptographic operation

#### FCS_COP.1.1/ENCRYPT

The TSF shall perform [encryption/decryption] in accordance with a specified cryptographicalgorithm:

- AES-CBC(as defined in FIPS PUB 197,and NIST SP 800-38A) mode

- AES-CCMP(asdefined inFIPSPUB197,NISTSP800-38Cand IEEE802.11-2012),and

- ]

]

and cryptographic key sizes [128-bit key sizes and [256-bit key sizes]].

### 5.1.2.14 PP_MDF_V3.3:FCS_COP.1/HASH Cryptographic operation

#### FCS_COP.1.1/HASH

The TSF shall perform [cryptographic hashing] in accordance with a specified cryptographic algorithm [SHA-1 and [SHA-256, SHA-384, SHA-512]] and message digest sizes [160 and [256 bits, 384 bits, 512 bits]] that meet the following: [FIPS Pub 180-4].

## 5.1.2.15 PP_MDF_V3.3:FCS_COP.1/SIGN Cryptographic operation

## FCS_COP.1.1/SIGN

The TSF shall perform [cryptographic signature services(generation and verification)] in accordance with a specified cryptographic algorithm [

- [RSA schemes] using cryptographic key sizes of [2048-bit or greater] that meet the

- [ECDSAschemes]using["NISTcurves"P-384and[P-256,P-521]] thatmeetthe following:[FIPSPUB186-5,"DigitalSignatureStandard(DSS)",Section5]

].

(TD0871 applied)

5.1.2.16

5PP_MDF_V3.3:FCS_COP.1/KEYHMAC Cryptographicoperation

### FCS_COP.1.1/KEYHMAC

TheTSFshallperform[keyed-hashmessageauthentication]inaccordancewitha Specifiedcryptographicalgorithm[HMAC-SHA-1and[HMAC-SHA-256,HMAC-SHA-384, HMAC-SHA-512]] and cryptographickey sizes[160,256,384,512] and message digest Hash Message Authentication Code",and FiPS Pub180-4,"SecureHashStandard"].

## 5.1.2.17  PP_MDF_ V3.3:FCS_COP.1/CONDITION Cryptographic operation

### FCS_COP.1.1/CONDITION

![](figures/p0032_fig0.png)

- AESKeyWrap(KW)(asdefined inNISTSP800-38F)

- AES-GCM(asdefinedinNISTSP800-38D)

- AES-XTS(asdefinedinNISTSP800-38E)mode

- AES-GCMP-256(asdefinedinNISTSP800-38DandIEEE802.11ac-2013)


<a id="page-33"></a><!-- page:33 -->

The TSF shall perform conditioningin accordance with a specified cryptographic algorithm HMAC-[SHA-256] using a salt, and [key stretching with scrypt]] and output

### 5.1.2.18 PP_MDF_V3.3:FCS_HTTPS_EXT.1 HTTPS Protocol

### FCS_HTTPS_EXT.1.1

TheTSF shall implement the HTTPS protocol that complies withRFC 2818.

#### FCS_HTTPS_EXT.1.2

Transport Layer Security (TLS), version 1.1].

#### FCS_HTTPS_EXT.1.3

TheTSFshall notify the application and[notestablish the connection] if thepeer certificateisdeemedinvalid.

## 5.1.2.19 PP_MDF_V3.3:FCS_IV_EXT.1InitializationVectorGeneration

#### FCS_IV_EXT.1.1

The TSF shall generate IVs in accordance with[Table 11: References and IV Requirements for NiST-approved Cipher Modes].

### 5.1.2.20 PP_MDF_V3.3:FCS_RBG_EXT.1 RandomBitGeneration

#### FCS_RBG_EXT.1.1

The TSF shall perform all deterministic random bit generation services in accordance with NIST Special Publication 800-9OA using [HMAC_DRBG (any), CTR_DRBG (AES)].

#### FCS_RBG_EXT.1.2

The deterministicRBGshall beseeded by an entropy source that accumulates entropy from[TSF-hardware-based noise source] with a minimum of [256bits] of entropy at least equal to the greatest security strength(according toNisT SP 800-57) of the keys and hashes that it will generate.

### FCS_RBG_EXT.1.3

The TSF shall be capable of providing output of the RBG to applications running on the TSF thatrequestrandombits.

## 5.1.2.21 PP_MDF_V3.3:FCS_SRV_EXT.1 Cryptographic Algorithm Services

### FCS_SRV_EXT.1.1

The TSF shall provide a mechanism for applications to request the TSF to perform the following cryptographic operations: [

- All mandatory and [selected algorithms] in FCS_CKM.2/LOCKED

- The following algorithms in FCS_COP.1/ENCRYPT: AES-CBC, [AES-GCM]

- Allselected algorithms inFCS_COP.1/SIGN

- All mandatory and selected algorithms in FCS_COP.1/HASH

- All mandatory and selected algorithms in FCS_COP.1/KEYHMAC

- [All mandatory and [selected algorithms] in FCS_CKM.1]

![](figures/p0033_fig0.png)


<a id="page-34"></a><!-- page:34 -->

### 5.1.2.22 PP_MDF_V3.3:FCS_SRV_EXT.2 Cryptographic Algorithm Services

#### FCS_SRV_EXT.2.1

TheTSFshallprovideamechanismforapplicationstorequesttheTSFtoperformthe following cryptographic operations: [

- Algorithms in FCS_COP.1/ENCRYPT

- Algorithms in FCS_COP.1/SIGN

J by keys stored in the secure key storage.

## 5.1.2.23 PP_MDF_V3.3:FCS_STG_EXT.1 Cryptographic Key Storage

#### FCS_STG_EXT.1.1

The TSF shall provide[mutable hardware²,software-based] securekey storage for asymmetric private keys and [symmetric keys, persistent secrets].

## FCS_STG_EXT.1.2

The TSF shall be capable of importing keys or secretsinto the secure key storage upon requestof[theuser,theadministrator]and[applicationsrunningontheTsF].

### FCS_STG_EXT.1.3

The TSF shall be capable of destroying keys or secrets in the secure key storage upon request of [the user, the administrator].

### FCS_STG_EXT.1.4

The TSF shall have the capability to allow only the application that imported the key or secret the use of thekey orsecret.Exceptionsmay only be explicitly authorized by [a common application developer].

### FCS_STG_EXT.1.5

The TSF shall allow only the application that imported the key or secret to request that the key or secret be destroyed. Exceptions may only be explicitly authorized by [a commonapplicationdeveloper].

## 5.1.2.24 PP_MDF_V3.3:FCS_STG_EXT.2 Encrypted Cryptographic Key Storage

#### FCS_STG_EXT.2.1

The TSF shall encrypt all DEKs, KEKs, [WPA2/WPA3 PSK, Bluetooth Keys] and [all software-basedkeystorage]byKEKsthatare[

- ProtectedbytheREKwith[

- encryption by aKEK chaining from a REK

- encryptionbyaKEKthatisderivedfromaREK]

- ProtectedbytheREKandthepasswordwith[

- O encryptionby aKEKchaining toa REKand thepassword-derivedorbiometricunlockedKEK

[^]: 2 Does not apply to the Pixel 6 Pro/6/6a

![](figures/p0034_fig0.png)


<a id="page-35"></a><!-- page:35 -->

1.

#### FCS_STG_EXT.2.2

DEKs, KEKs, [WPA2/WPA3 PSK, Bluetooth Keys] and [all software-based key storage] shall be encrypted using one of the following methods: [

- usingaSP800-56Bkeyestablishmentscheme

- using AESin the[GCM,CCM mode]

1.

## 5.1.2.25 PP_MDF_V3.3:FCS_STG_EXT.3 Integrity of Encrypted Key Storage

### FCS_STG_EXT.3.1

The TSF shall protect the integrity of any encrypted DEKs and KEKs and [long-term trusted channelkey material, all software-basedkey storage]by[

- [GCM,CCM] cipher modeforencryption according toFCS_STG_EXT.2 ].

#### FCS_STG_EXT.3.2

The TSF shall verify the integrity of the[MAc] of the stored key prior to use of the key.

## 5.1.2.26 MOD_MDM_AGENT_V1.0:FCS_STG_EXT.4 Cryptographic Key Storage

### FCS_STG_EXT.4.1

The MDM Agent shall use the platform provided key storage for all persistent secret and private keys.

## 5.1.2.27 PKG_TLS_V1.1:FCS_TLS_EXT.1 TLS Protocol

#### FCS_TLS_EXT.1.1

The product shall implement [

- TLSasaclient

1.

### 5.1.2.28 PKG_TLS_V1.1:FCS_TLSC_EXT.1 TLSClient Protocol

### FCS_TLSC_EXT.1.1

The product shall implement TLS 1.2(RFC 5246) and [no earlierTLS versions] as a client thatsupports theciphersuites[

- TLS_RSA_WITH_AES_128_GCM_SHA256asdefined inRFC5288,

- TLS_RSA_WITH_AES_256_GCM_SHA384asdefined inRFC5288,

- TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256asdefined inRFC5289,

- TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384asdefinedinRFC5289,

- TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256asdefinedinRFC5289,

- TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384asdefinedinRFC5289

] and also supports functionality for [

![](figures/p0035_fig0.png)

- O encryptionby aKEKthatisderivedfromaREKandthepassword-derivedor biometric-unlockedKEk]


<a id="page-36"></a><!-- page:36 -->

1.

### FCS_TLSC_EXT.1.2

TheTSFshallverifythatthepresentedidentifiermatchesthereferenceidentifier accordingtoRFC6125.

#### FCS_TLSC_EXT.1.3

TheTSFshall notestablishatrustedchannelif theservercertificateisinvalid[

- withnoexceptions ].

(TD0442 applied)

5.1.2.29 PKG_TLS_V1.1:FCS_TLSC_EXT.2 TLS Client Support for Mutual Authentication

#### FCS_TLSC_EXT.2.1

5.1.2.30 PKG_TLS_V1.1:FCS_TLSC_EXT.4 TLS Client Support for Renegotiation

#### FCS_TLSC_EXT.4.1

TLSextensioninaccordancewithRFC5746.

## 5.1.2.31 PKG_TLS_V1.1:FCS_TLSC_EXT.5 TLS Client Support for Supported Groups Extension

### FCS_TLSC_EXT.5.1

The product shall present the Supported Groups Extension in the Client Hello with the supported groups [

- secp256r1,

- secp384r1

1.

## 5.1.2.32

### FCS_TLSC_EXT.1.1/WLAN

The product shall implement TLS 1.2 (RFC 5246) and [TLS 1.1 (RFC 4346)] in support of the EAP-TLS protocol as specified in RFC 5216 supporting the following cipher suites: [

- TLS_RSA_WITH_AES_128_CBC_SHAasdefined inRFC5246,

- TLS_RSA_WITH_AES_256_GCM_SHA384asdefinedinRFC5288,

- TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256asdefined inRFC5289,

- TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384asdefinedinRFC5289,

- TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256asdefined inRFC5289,

- TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384asdefinedinRFC5289

].

![](figures/p0036_fig0.png)

- mutualauthentication

- sessionrenegotiation


<a id="page-37"></a><!-- page:37 -->

#### FCS_TLSC_EXT.1.2/WLAN

The TSF shall generate random values used in the EAP-TLS exchange using the RBG specified in FCS_RBG_EXT.1.

#### FCS_TLSC_EXT.1.3/WLAN

The TSF shall use X509 v3 certificates as specified in FIA_X509_EXT.1/WLAN.

#### FCS_TLSC_EXT.1.4/WLAN

The TSFshall verify that the server certificate presented includes theServer Authentication purpose (id-kp 1 with OID 1.3.6.1.5.5.7.3.1) in the extendedKeyUsage field.

#### FCS_TLSC_EXT.1.5/WLAN

The TSF shall allow an authorized administrator to configure the list of CAs that are allowedtosignauthenticationservercertificatesthatareacceptedbytheTOE.

## 5.1.2.33 MOD_WLANC_V1.O:FCS_TLSC_EXT.2/WLAN TLS Client Support for Supported Groups Extension (EAP-TLS for WLAN)

#### FCS_TLSC_EXT.2.1/WLAN

The TSF shall present the Supported Groups Extension in the Client Hello with the following NiST curves:[secp256r1, secp384r1].

## 5.1.2.34 MOD_WLANC_V1.0:FCS_WPA_EXT.1 Supported WPA Versions

#### FCS_WPA_EXT.1.1

TheTSFshall supportWPA3and[WPA2]securitytype.

#### 5.1.3 User Data Protection (FDP)

## 5.1.3.1 PP_MDF_V3.3:FDP_ACF_EXT.1 Security Access Control for System Services

### FDP_ACF_EXT.1.1

The TSF shall provide a mechanism to restrict the system services that are accessible to an application.

## FDP_ACF_EXT.1.2

The TSF shall provide an access control policy that prevents [application, groups of applications] from accessing [all] data stored by other [application, groups of common application developer(for sharingbetween applications),no one(forsharing betweenpersonal andenterpriseprofiles)].

## 5.1.3.2 PP_MDF_V3.3:FDP_ACF_EXT.2 Security Access Control for System Resources

#### FDP_ACF_EXT.2.1

The TSF shall provide a separate[address book, calendar,[keychain]] for each application group and only allow applications within that process group to access the resource. Exceptions may only be explicitly authorized for such sharing by [the administrator (for address book), no one (for calendar, keychain)].

![](figures/p0037_fig0.png)


<a id="page-38"></a><!-- page:38 -->

## 5.1.3.3 PP_MDF_V3.3:FDP_DAR_EXT.1ProtectedDataEncryption

#### FDP_DAR_EXT.1.1

Encryptionshall coverallprotected data.

#### FDP_DAR_EXT.1.2

Encryption shall be performed using DEKs with AES in the [xTS] mode with key size [256] bits.

## 5.1.3.4 PP_MDF_V3.3:FDP_DAR_EXT.2 SensitiveData Encryption

### FDP_DAR_EXT.2.1

The TSF shall provide a mechanism for applications to mark data and keys as sensitive.

#### FDP_DAR_EXT.2.2

TheTSF shall use an asymmetrickey scheme to encrypt and store sensitive data received while theproductislocked.

### FDP_DAR_EXT.2.3

The TSF shall encrypt any stored symmetric key and any stored privatekey of the asymmetric keys used for the protection of sensitive data according to [FCS_STG_EXT.2.1 selection 2].

#### FDP_DAR_EXT.2.4

TheTSFshall decrypt thesensitive data that was received whileinthelocked state upon transitioning to the unlocked state using the asymmetric key scheme and shall reencrypt that sensitive data using the symmetrickey scheme.

## 5.1.3.5 PP_MDF_V3.3:FDP_IFC_EXT.1 Subset Information Flow Control

### FDP_IFC_EXT.1.1

TheTSFshall[provide aninterfacewhichallowsaVPNclienttoprotectall IPtraffic usingIPsec] with the exception of IP traffic needed to manage the VPN connection, and [trafficneeded todetermineifthenetworkconnectionhasconnectivitytotheinternet andresponsestolocalIcMPechorequestsonthelocalsubnet],whentheVPNis enabled.

## 5.1.3.6 PP_MDF_V3.3:FDP_STG_EXT.1User Data Storage

#### FDP_STG_EXT.1.1

The TSF shall provide protected storage for the Trust Anchor Database.

## 5.1.3.7 PP_MDF_V3.3:FDP_UPC_EXT.1/APPS Inter-TSF User Data Transfer Protection (Applications)

### FDP_UPC_EXT.1.1/APPS

The TSF shall provide a means for non-TSF applications executing on the TOE to use [

- Mutually authenticated TLS as defined in the Functional Package for Transport Layer Security (TLS), version 1.1,

- HTTPS

]pue

![](figures/p0038_fig0.png)


<a id="page-39"></a><!-- page:39 -->

#### nootherprotocol

]] to provide a protected communication channel between the non-TSF application and anotherITproductthatislogicallydistinctfromothercommunicationchannels, provides assured identification of its end points, protects channel data from disclosure, anddetectsmodificationofthechanneldata.

#### FDP_UPC_EXT.1.2/APPS

The TSF shall permit the non-TSF applications to initiate communication via the trusted channel.

## 5.1.3.8 PP_MDF_V3.3:FDP_UPC_EXT.1/BLUETOOTH Inter-TSF User Data Transfer Protection (Bluetooth)

#### FDP_UPC_EXT.1.1/BLUETOOTH

The TSF shall provide a means for non-TSF applications executing on the TOE to use [

- BluetoothBR/EDRin accordancewiththePP-ModuleforBluetooth,version1.0, and[

- BluetoothLEinaccordancewiththePP-ModuleforBluetooth,version1.0

]]to provide a protected communication channel between the non-TSF application and another IT product that is logically distinct from other communication channels, provides assured identification of its end points, protects channel data from disclosure, anddetectsmodificationofthechanneldata.

#### FDP_UPC_EXT.1.2/BLUETOOTH

The TSF shall permit the non-TSF applications to initiate communication via the trusted channel.

### 5.1.4 Identification and Authentication (FlA)

## 5.1.4.1 PP_MDF_V3.3:FIA_AFL_EXT.1 AuthenticationFailureHandling

## FIA_AFL_EXT.1.1

The TSF shall consider password and [no other mechanism] as critical authentication mechanisms.

### FIA_AFL_EXT.1.2

The TSF shall detect when a configurable positive integer within[0 and 5o] of[nonunique]unsuccessfulauthenticationattemptsoccurrelatedtolastsuccessful authenticationforeachauthenticationmechanism.

### FIA_AFL_EXT.1.3

The TSF shall maintain the number of unsuccessful authentication attempts that have occurreduponpoweroff.

## FIA_AFL_EXT.1.4

Whenthedefinednumberofunsuccessfulauthenticationattemptshasexceeded the maximum allowed for a given authentication mechanism, all future authentication attempts will be limited to other available authentication mechanisms, unless the given mechanismisdesignatedasacriticalauthenticationmechanism.

### FIA_AFL_EXT.1.5

![](figures/p0039_fig0.png)


<a id="page-40"></a><!-- page:40 -->

When the defined number of unsuccessful authentication attempts for the last available authentication mechanism or single critical authentication mechanism has been surpassed,theTSFshallperformawipeofallprotected data.

#### FIA_AFL_EXT.1.6

The TSF shall increment the number of unsuccessful authentication attempts prior to notifyingtheuserthatthe authenticationwasunsuccessful.

## 5.1.4.2 MOD_BT_V1.O:FIA_BLT_EXT.1BluetoothUserAuthorization

#### FIA_BLT_EXT.1.1

TheTSF shall require explicit user authorizationbefore pairingwith a remote Bluetooth device.

## 5.1.4.3 MOD_BTV1.O:FIA_BLT_EXT.2BluetoothMutualAuthentication

#### FIA_BLT_EXT.2.1

datatransferovertheBluetoothlink.

## 5.1.4.4 MOD_BT_V1.O:FIA_BLT_EXT.3 Rejection of Duplicate Bluetooth Connections

## FIA_BLT_EXT.3.1

The TSF shall discard pairing and session initialization attempts from a Bluetooth device address (BD_ADDR) to which an active session already exists.

## 5.1.4.5 MOD_BT_V1.O:FIA_BLT_EXT.4 SecureSimplePairing

#### FIA_BLT_EXT.4.1

The TOE shall support Bluetooth Secure Simple Pairing,both in the host and the controller.

### FIA_BLT_EXT.4.2

The TOE shall support Secure SimplePairing during the pairing process.

## 5.1.4.6 MOD_BT_V1.O:FIA_BLT_EXT.6Trusted BluetoothUserAuthorization

#### FIA_BLT_EXT.6.1

The TSF shall require explicit user authorization before granting trusted remote devices access to services associated with the followingBluetooth profiles: [oPP, MAP].

## 5.1.4.7 MOD_BT_V1.O:FIA_BLT_EXT.7Untrusted BluetoothUser Authorization

#### FIA_BLT_EXT.7.1

TheTSFshall require explicit user authorizationbefore granting untrusted remote devices access to services associated with the following Bluetooth profiles: [oPP, MAP].

## 5.1.4.8 MOD_MDM_AGENT_V1.O:FIA_ENR_EXT.2 AgentEnrollmentof MobileDevice into Management

#### FIA_ENR_EXT.2.1

![](figures/p0040_fig0.png)


<a id="page-41"></a><!-- page:41 -->

The MDMAgentshall record the referenceidentifierof theMDM Server during the enrollmentprocess.

## 5.1.4.9 MOD_BIO_V1.1:FIA_MBE_EXT.1Biometric enrolment

#### FIA_MBE_EXT.1.1

TheTSFshallprovideamechanismtoenrolanauthenticatedusertothebiometric system.

(TD0714 applied)

## 5.1.4.10 MOD_BIO_V1.1:FIA_MBE_EXT.2 Quality of biometric templates for biometric enrolment

#### FIA_MBE_EXT.2.1

TheTSF shall only use biometric samples of sufficient quality for enrolment.Sufficiency of sample data shall be determined by measuring samplewith[the ability to meet the Android15CDDClass3biometricrequirements].

## 5.1.4.11 MOD_BIO_V1.1:FIA_MBV_EXT.1/PBFPSBiometricverification

This applies to the Pixel 9 Pro Fold, Tablet, Fold devices.

FIA_MBV_EXT.1.1/PBFPS

The TSF shall provide a biometric verification mechanism using [fingerprint].

### FIA_MBV_EXT.1.2/PBFPS

The TSF shall provide a biometric verification mechanism with the [FAR] not exceeding [1:50,ooo] for the upper bound of [95%] confidence interval and, [FRR] not exceeding [3%]fortheupperboundof[95%]confidenceinterval.

## 5.1.4.12 MOD_BIO_V1.1:FIA_MBV_EXT.1/UDFPSBiometricverification

This applies to the Pixel 8 Pro/8/8a, 7 Pro/7/7a, 6 Pro/6/6a devices.

FIA_MBV_EXT.1.1/UDFPS

The TSF shall provide a biometric verification mechanism using [fingerprint].

### FIA_MBV_EXT.1.2/UDFPS

The TSF shall provide a biometric verification mechanism with the [FAR] not exceeding [1:50,oo0] for the upper bound of [95%] confidence interval and, [FRR] not exceeding [3%] for the upper bound of [95%] confidence interval.

## 5.1.4.13 MOD_BIO_V1.1:FIA_MBV_EXT.1/USFPSBiometricverification

This applies to the Pixel 9 Pro XL/9 Pro/9 devices.

FIA_MBV_EXT.1.1/USFPS

The TSF shall provide a biometric verification mechanism using [fingerprint].

### FIA_MBV_EXT.1.2/USFPS

The TSF shall provide a biometric verification mechanism with the [FAR] not exceeding [1:50,ooo] for the upper bound of [95%] confidence interval and, [FRR] not exceeding [3%] fortheupperboundof[95%]confidenceinterval.

![](figures/p0041_fig0.png)


<a id="page-42"></a><!-- page:42 -->

## 5.1.4.14 MOD_BIO_V1.1:FIA_MBV_EXT.2 Quality of biometric samples for biometric verification

#### FIA_MBV_EXT.2.1

The TSF shall only use biometric samples of sufficient quality for verification. Sufficiency of sample data shall be determined by measuring samplewith[the ability to meet the Android15CDDClass3biometricrequirements].

## 5.1.4.15 MOD_BlO_V1.1:FIA_MBV_EXT.3Presentation attack detectionfor biometric verification

#### FIA_MBV_EXT.3.1

The TSF shall provide a biometric verification mechanism with the IAPAR not exceeding [7%] to prevent use of artificial presentation attack instruments from being successfully verified.

## 5.1.4.16 MOD_WLANC_V1.O:FIA_PAE_EXT.1 Port AccessEntity Authentication

#### FIA_PAE_EXT.1.1

TheTSF shall conform toIEEEStandard 8O2.1XforaPortAccessEntity(PAE)in the "Supplicant" role.

## 5.1.4.17 PP_MDF_V3.3:FIA_PMG_EXT.1Password Management

#### FIA_PMG_EXT.1.1

TheTSFshallsupportthefollowingforthePasswordAuthenticationFactor:

- 1.Passwords shall be able to be composed of any combination of [upper and lower case letters], numbers, and special characters: [! @ #$%^&*() [=+ - _^~ \/ ]}[ {"";:/?.>,<]

- Password length up to [16] characters shall be supported.

### 5.1.4.18 PP_MDF_V3.3:FIA_TRT_EXT.1AuthenticationThrottling

### FIA_TRT_EXT.1.1

between incorrect authentication attempts]forall authenticationmechanisms selected in FIA_UAU.5.1. The minimum delay shall be such that no more than 10 attempts can be attempted per 500 milliseconds.

## 5.1.4.19 PP_MDF_V3.3:FIA_UAU.5MultipleAuthenticationMechanisms

### FIA_UAU.5.1

### FIA_UAU.5.2

The TSF shall authenticate any user's claimed identity according to the[following rules: Toauthenticateunlocking thedeviceimmediately afterboot(firstunlockafter reboot):

![](figures/p0042_fig0.png)

TheTSFshallprovidepasswordand[biometricinaccordancewiththeBiometric EnrollmentandVerification,version1.1]tosupportuser authentication.


<a id="page-43"></a><!-- page:43 -->

![](figures/p0043_fig0.png)

- Userpasswordsarerequired afterreboottounlocktheuser'sCredentialencrypted (CEfiles)andkeystorekeys.Biometricauthenticationisdisabled immediately after boot.

To authenticate unlocking the device after device lock (not following a reboot):

- TheToEverifiesusercredentials(password orfingerprint)via thegatekeeperor fingerprinttrusted application(runninginsidetheTrusted ExecutionEnvironment, TEE),whichcomparesthe entered credentialtoa derivedvalueortemplate.

To changeprotected settings orissue certain commands:

- TheToErequires password aftera reboot,when changing settings(Screenlock, Fingerprint,andSmartLocksettings),andwhenfactoryresetting.

1.

## 5.1.4.20 PP_MDF_V3.3:FIA_UAU.6/CREDENTIAL Re-Authentication(Credential Change)

#### FIA_UAU.6.1/CREDENTIAL

TheTSFshallre-authenticatetheuserviathePasswordAuthenticationFactorunderthe conditions [attempted change to any supported authentication mechanisms].

## 5.1.4.21 PP_MDF_V3.3:FIA_UAU.6/LOCKEDRe-Authentication(TSFLock)

### FIA_UAU.6.1/LOCKED

TheTSFshallre-authenticatetheuserviaanauthenticationfactordefinedin FIA_UAU.5.1undertheconditionsTSF-initiatedlock,user-initiatedlock,[noother conditions].

### 5.1.4.22 PP_MDF_V3.3:FIA_UAU.7Protected AuthenticationFeedback

### FIA_UAU.7.1

The TSF shall provide only [obscured feedback to the device's display] to the user while the authenticationisinprogress.

### 5.1.4.23 PP_MDF_V3.3:FIA_UAU_EXT.1AuthenticationforCryptographicOperation

### FIA_UAU_EXT.1.1

TheTSFshallrequiretheusertopresentthePasswordAuthenticationFactorpriorto decryption of protected data and encrypted DEKs,KEKs and [all software-based key storage] at startup.

## 5.1.4.24 PP_MDF_V3.3:FIA_UAU_EXT.2 Timing of Authentication

### FIA_UAU_EXT.2.1

TheTSF shall allow[[

- Takescreenshots(storedinternally)

- Make emergency calls

- Receive calls

- Takepictures(stored internally)-unlessthecamerawasdisabled

- Turn theTOE off


<a id="page-44"></a><!-- page:44 -->

- RestarttheTOE

- PlaceToEintolockdownmode

- Adjustscreenbrightness

- Seenotifications(notethatsomenotificationsidentifyactions,forexampleto viewascreenshot;however,selectingthosenotificationshighlightsthepassword prompt and require the password to accessthat data)

- Configure sound,vibrate,ormute

- Changekeyboardinputmethod

- Accesswidgets(withoutauthentication):

- Internettoggle(Wi-FiandMobile/Cellulardata)

- Bluetooth toggle

- AirplaneModetoggle

- Flashlighttoggle

- Do not disturb toggle

- Autorotatetoggle

- Sound(on,mute,vibrate)

- Night light filtertoggle

- Live captions toggle

- Battery Saver toggle

- Hotspot toggle(using whathas alreadybeen configured)

- Color inversion toggle

- DataSavertoggle

- Dark Theme toggle

- One-handed mode toggle

- Extra dimtoggle

- Font Size toggle

- Screensavertoggle

- Colorcorrection toggle

- Calculator app

】on behalf of the user to be performed before the user is authenticated.

#### FIA_UAU_EXT.2.2

The TSF shall require each user to be successfully authenticated before allowing any other TSF-mediated actions on behalf of that user.

## 5.1.4.25 PP_MDF_V3.3:FIA_X509_EXT.1 Validation of Certificates

### FIA_X509_EXT.1.1

TheTSF shall validate certificates in accordance with the following rules:

- RFC5280certificatevalidationandcertificatepathvalidation.

- The certificate path must terminate with a certificate in the Trust Anchor Database.

![](figures/p0044_fig0.png)


<a id="page-45"></a><!-- page:45 -->

### FIA_X509_EXT.1.2

TheTSFshallonlytreatacertificateasaCAcertificateifthebasicConstraintsextension is present and the CA flag is set to TRUE.

### 5.1.4.26 PP_MDF_V3.3:FIA_X509_EXT.2X509CertificateAuthentication

### FIA_X509_EXT.2.1

TheTSFshall useX.509v3certificatesasdefined byRFC5280tosupportauthentication (TLS), version 1.1, HTTPS, [no other protocol]] and [no additional uses].

#### FIA_X509_EXT.2.2

WhentheTSFcannotestablishaconnectiontodeterminetherevocationstatusofa certificate,theTSFshall[notacceptthecertificate].

## 5.1.4.27 PP_MDF_V3.3:FIA_X509_EXT.3 RequestValidation of Certificates

### FIA_X509_EXT.3.1

TheTSFshallprovide acertificatevalidationservicetoapplications.

#### FIA_X509_EXT.3.2

TheTSFshall respond to therequesting applicationwith the successorfailure of the validation.

## 5.1.4.28 MOD_WLANC_V1.0:FIA_X509_EXT.1/WLANX.509CertificateValidation

![](figures/p0045_fig0.png)

- The TSF shall validate a certificate path by ensuring the presence of the basicConstraints extension, that the CA flag is set to TRUE for all CA certificates, and that anypath constraints are met.

- TheTSFshallvalidatethatanyCAcertificateincludescaSigningpurposeinthekey usage field.

- TheTSF shall validate the revocation status of the certificate using[OcsP as specified in RFC6960].

- The TSF shall validate the extendedKeyUsage field according to the following rules:

- O Certificates used fortrusted updates and executable codeintegrity verification shall have the Code Signing purpose (id-kp 3 with OlD 1.3.6.1.5.5.7.3.3) in the extendedKeyUsagefield

- ServercertificatespresentedforTLSshallhavetheServerAuthentication purpose (id-kp 1 with OID 1.3.6.1.5.5.7.3.1) in the extendedKeyUsage field.

- O (RA) purp0se (id-kp-cmcRA with OID 1.3.6.1.5.5.7.3.28) in the extendedKeyUsagefield.[conditional]

- O Client certificates presented for TLS shall have the Client Authentication purpose (id-kp 2 with OID 1.3.6.1.5.5.7.3.2) in the extendedKeyUsage field.

- OCSP certificates presented for OcSP responses shall have the OcSP Signing O purpose (id-dp 9 with OlD 1.3.6.1.5.5.7.3.9) in the extendedKeyUsage field. [conditional]


<a id="page-46"></a><!-- page:46 -->

TheTSFshall validate certificates for EAP-TLSin accordance with the following rules:

- RFC5280certificatevalidationandcertificatepathvalidation

- ThecertificatepathmustterminatewithacertificateintheTrustAnchorDatabase

- The TSF shall validate a certificate path by ensuring the presence of the basicConstraints extension and that the CA flag is set to TRUE for all CA certificates

- The TSF shall validate the extendedKeyUsage field according to the following rules:

- Server certificatespresented for TLSshall have theServerAuthentication

- Client certificates presented for TLS shall have the Client Authentication purpose (id-kp 2 with OID 1.3.6.1.5.5.7.3.2) in the extendedKeyUsage field.

#### FIA_X509_EXT.1.2/WLAN

TheTSFshallonlytreatacertificateasaCAcertificateifthebasicConstraintsextension is present and the CA flag is set to TRUE.

## 5.1.4.29 MOD_WLANC_V1.0:FIA_X509_EXT.2/WLAN X.509 Certificate Authentication(EAP-TLS for WLAN)

#### FIA_X509_EXT.2.1/WLAN

TheTSFshalluseX.509v3certificatesasdefinedbyRFC5280tosupport[[authentication forEAP-TLSexchanges]].

### 5.1.4.30 MOD_WLANC_V1.0:FIA_X509_EXT.6 Certificate Storage and Management

#### FIA_X509_EXT.6.1

TheTSFshall[invoke[software-based key storage] to store and protect]certificate(s) from unauthorized deletion and modification.

### FIA_X509_EXT.6.2

TheTSFshall[relyon[theTOEcertificatemanagementsystem]toloadX.509v3 certificatesinto[software-basedkeystorage]]forusebytheTSF.

#### 5.1.5 Security management (FMT)

## 5.1.5.1 PP_MDF_V3.3:FMT_MOF_EXT.1 Management of Security Functions Behavior

### FMT_MOF_EXT.1.1

TheTSFshallrestricttheabilitytoperformthefunctionsin[column4ofTable16SecurityManagementFunctions]to theuser.

### FMT_MOF_EXT.1.2

The TSF shall restrict the ability to perform the functions [in column 6 of Table 16 Security Management Functions] to the administrator when the device is enrolled and according to the administrator-configured policy.

## 5.1.5.2 MOD_MDM_AGENT_V1.O:FMT_POL_EXT.2 Agent Trusted Policy Update

### FMT_POL_EXT.2.1

The MDM Agent shall only accept policies and policy updates that are digitally signed by

![](figures/p0046_fig0.png)


<a id="page-47"></a><!-- page:47 -->

#### FMT_POL_EXT.2.2

The MDM Agent shall not install policies if the signature check fails.

(TD0755 applied)

## 5.1.5.3 PP_MDF_V3.3:FMT_SMF.1 Specification of Management Functions

### FMT_SMF.1.1

(In the last four columns, M = Mandatory and I = Implemented, to denote which options are available for anymanagementfunction.)

| # | Management Function | Implemented | User Only | Admin | Admin Only |
| --- | --- | --- | --- | --- | --- |
| 1. | configure password policy: Minimum password length Minimumpassword complexity Maximumpasswordlifetime The administratorcanconfigure therequiredpassword characteristics(minimum length,complexity,and lifetime)usingtheAndroid MDMAPIs. Length:an integer value of characters(password range is 4-16 characters, values below that range are treated as 4, values above that range are treated as 16) Complexity: Unspecified,Something-nospecificrequirementsforthepassword Numeric- numbers are required in the password (can be all numbers, or anythingthathasnumbersinit) Numeric_Complex- same as Numeric, but no repeating or sequential numeric characters above 3 are allowed(e.g.4444,1234,2468) Alphabetic-letters or symbols are required in the password (can be all letters, or anything with letters/symbols in it) | M |  | M | M |

![](figures/p0047_fig0.png)


<a id="page-48"></a><!-- page:48 -->

| # | Management Function | Implemented | User Only | Admin | Admin Only |
| --- | --- | --- | --- | --- | --- |
| 2. | configure sessionlocking policy: Screen-lockenabled/disabled Screenlocktimeout Numberofauthenticationfailures | M |  | M | M |
|  | The administrator can configure the session locking policy using the Android MDM APIs. Screen lock timeout: an integer number of milliseconds before the TOE locks. An integer number(-9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 [negative integers and zero means no lockout]). |  |  |  |  |
|  | [negativeintegers and zeromeansnolimit])of failuresbefore a wipe actionis initiated. This only applies to password authentication, biometric attempts do not increment this counter. enable/disabletheVPNprotection: | M |  |  |  |
| 3. | Both users (using the TOE's settings UI) and administrator (using the TOE's MDM traffic. The User can set up VPN protection, but if an admin enables VPN protection, the user cannot disable it. |  |  |  |  |
|  | The administrator (using the TOE's MDM APIs) can configure a VPN client for a group ofapplicationsthroughthecreationofaworkprofile.TheVPNclientforthework |  |  |  |  |
|  | profilewill be associatedwith allthe applicationsincluded intheworkprofile. enable/disable[Bluetooth,NFC] enable/disable[Wi-Fi, cellular] | M M |  |  |  |
|  | The administrator(using theTOE's MDMAPls)can manageBluetoothradio.The user cannotoverridetheadministratorsetting. |  |  |  |  |
| 4. | TheNFC,Wi-Fiand cellularradios canbedisabledbythe administrator(usingthe TOE's MDMAPls),but theuser(usingtheTOE's settings UI) is able to override this and turn the radios back on. |  |  |  |  |
|  | The radios are initialized during the initial power-up sequence. If the radio is |  |  |  |  |
|  | supposed tobeoff(bysetting),it willbeturned offaftertheinitial check. |  |  |  |  |

![](figures/p0048_fig0.png)


<a id="page-49"></a><!-- page:49 -->

| # | Management Function | Implemented | User Only | Admin | AdminOnly |
| --- | --- | --- | --- | --- | --- |
| 5. | enable/disable[microphone,camera]: Across device, [on a per-app basis] An administratorcanenable/disable thedevice'smicrophoneviaanMDMAPl.Once themicrophonehasbeen disabled,theuser cannotre-enableituntil the administratorenablesit. In the user's settings, a user can view a permission by type (i.e. camera, microphone). Permission manager -> <camera/microphone>) and revoking any applications. | M M |  |  |  |
| 6. | transitiontothelockedstate Both users (using the TOE's settings Ul) and administrators (using the TOE's MDM APls) can transition theTOEinto a locked state. | M |  | M |  |
| 7. | TSFwipeofprotected data Both users (using the TOE's settings Ul) and administrators (using the TOE's MDM APls)canforce theTOEtoperform afullwipe(factoryreset)of data. | M |  | M |  |
| 8. | configure application installation policyby:[ restricting thesourcesof applications, denying installation of applications] The administrator(using the TOE's MDM APls) can configure the TOE so that applications cannot be installed and can also block the use of the Google Market Place. | M |  | M | M |
| 9. | importkeys or secrets into the secure key storage Both users (using the TOE's settings Ul) and administrators (using the TOE's MDM APls)canimportsecretkeysintothesecurekey storage. | M |  |  |  |
| 10. | destroyimportedkeysorsecretsand[nootherkeysorsecrets]inthesecurekey storage Both users and administrators(using theTOE's MDMAPls)can destroy secret keysin thesecurekey storage. | M |  |  |  |
| 11. | importX.509v3certificatesintotheTrustAnchorDatabase Both users(using theTOE's settingsUl)and administrators(using theTOE's MDM APls)canimportX.509v3certificatesintotheTrustAnchorDatabase. | M |  | M |  |

![](figures/p0049_fig0.png)


<a id="page-50"></a><!-- page:50 -->

| # | Management Function | Implemented | User Only | Admin | AdminOnly |
| --- | --- | --- | --- | --- | --- |
| 12. | removeimportedX.509v3certificatesand[nootherX.509v3certificates]intheTrust AnchorDatabase Bothusers(using the TOE'ssettings Ul) and administrators(using the TOE'sMDM APls) can remove imported X.509v3 certificates from theTrust Anchor Database as wellas disableanyoftheTOE'sdefaultRoot CAcertificates(inthe lattercase,theCA certificate still residesintheTOE'sread-only systempartition;however,theTOEwill treatthatRootCAcertificate and any certificatechainingtoitasuntrusted). | M |  |  |  |
| 13. | enrolltheTOEinmanagement TOEuserscan enroll theTOEinmanagement accordingtotheinstructionsspecificto agivenMDM.Presumablyanyenrollmentwouldinvolve atleastsomeuserfunctions | M |  |  |  |
| 14. | remove applications Bothusers(using the TOE'ssettings UI) and administrators(using the TOE's MDM APls) can uninstall user and administrator installed applications (and the associated application data) on the TOE. | M |  | M |  |
| 15. | updatesystemsoftware Userscancheckforupdates and cause thedevicetoupdateif anupdateis available. AnadministratorcanuseMDMAPlstoquerytheversionoftheTOEandquerythe | M |  | M |  |
| 16. | install applications Bothusers and administrators(using theTOE's MDM APls) caninstall applications on the TOE. | M |  | M |  |
| 17. | remove Enterprise applications An administrator(using theTOE'sMDMAPls)canuninstall Enterpriseinstalled applications on the TOE. | M |  | M |  |
| 18. | enable/disabledisplaynotificationinthelockedstateof:[ allnotifications] Notificationscanbeconfigured todisplayinthefollowingformats: Users&administrators:show all notification content Users:hidesensitivecontent Users&administrators:hidenotificationsentirely If the administrator sets any of the above settings, the user cannot change it. | M |  |  |  |
| 19. | enable data-atrestprotection TheTOEalwaysencryptsitsuserdatastorage. | M |  |  |  |

![](figures/p0050_fig0.png)


<a id="page-51"></a><!-- page:51 -->

| # | Management Function | Implemented | User Only | Admin | Admin Only |
| --- | --- | --- | --- | --- | --- |
| 20. | enableremovablemedia'sdata-at-restprotection The device does notsupport internallyinstalledremovable media. | M |  |  |  |
| 21. | enable/disablelocationservices: Across device [no other method] The administrator (using the TOE's MDM APls) can enable or disable location services. AnadditionalMDMAPIcanprohibitTOEusers'abilitytoenableanddisablelocation services. | M |  |  |  |
| 22. | enable/disabletheuseof[BiometricAuthenticationFactor] The administrator(using the TOE's MDM APls) can enable or disable the biometric services (individually for each possible supported modality). |  |  |  |  |
| 23. | configurewhethertoallowordisallowestablishmentof[assignment:configurable trusted channelinFTP_ITC_EXT.1.1orFDP_UPC_EXT.1.1/APPS]if thepeer orserver certificate is deemed invalid. |  |  |  |  |
| 24. | enable/disable all datasignalingover[assignment:listofexternallyaccessible hardwareports] |  |  |  |  |
| 25. | enable/disable[Bluetoothtethering] The administrator (using the TOE's MDM APls) can enable/disable all tethering methods(i.e.all ornone disabled). The TOE acts as a server (acting as an access point, a USB Ethernet adapter, and as a Bluetooth Ethernet adapter respectively) in order to share its network connection with another device. |  |  |  |  |
| 26. | enable/disabledevelopermodes The administrator (using the TOE's MDM APls) can disable Developer Mode. Unlessdisabledbytheadministrator,TOEuserscanenableanddisableDeveloper Mode. |  |  |  |  |
| 27. | enable/disablebypassoflocaluserauthentication N/A-Itisnotpossibletobypasslocal user authforthisTOE |  |  |  |  |
| 28. | wipeEnterprisedata An administrator(using theTOE'sMDMAPls)canremoveEnterprise applications and theirdata.Theusercanfactoryresetthedevicetoremove all Enterpriseapplications and associated data. |  |  |  |  |
| 29. | approve [selection: import, removal] by applications of X.509v3 certificates in the TrustAnchorDatabase |  |  |  |  |
| 30. | configurewhethertoallowordisallowestablishmentofatrustedchanneliftheTSF cannotestablishaconnectiontodeterminethevalidityofacertificate |  |  |  |  |

![](figures/p0051_fig0.png)


<a id="page-52"></a><!-- page:52 -->

| # | Management Function | Implemented | User Only | Admin | Admin Only |
| --- | --- | --- | --- | --- | --- |
| 31. | enable/disablethecellularprotocolsusedtoconnecttocellularnetworkbase stations An administratoror useris abletoblockthe abilitytouse2Gnetworks. |  |  |  |  |
| 32. | read auditlogskeptbytheTSF Onlythe administratoris abletoread theSecurityLog,butevents trackedthrough logcat maybereadbya user (based onthesettingin #26). |  |  |  |  |
| 33. | configure [selection: certificate, public-key] used to validate digital signature on applications |  |  |  |  |
| 34. | approve exceptions for shared use of keys or secrets by multiple applications |  |  |  |  |
| 35. | approve exceptions for destruction of keys or secrets by applications that did not importthekeyorsecret |  |  |  |  |
|  | configuretheunlockbanner | M |  |  |  |
| 37. | configurethe auditableitems |  |  |  |  |
| 38. | retrieveTSF-softwareintegrityverificationvalues |  |  |  |  |
| 39. | enable/disable[ USBmassstoragemode] Theadministrator(usingtheTOE'sMDMAPls)canspecifywhetherthedevice can have its storage mounted as USB storage available for read/write (when the device is unlocked)to anotherdevice(suchas a computer).Theusercan alsospecifytoblock |  |  |  |  |
| 40. | enable/disable backup to [selection: all applications, selected applications, selected groups of applications, configuration data] to [selection: locally connected system, remote system] |  |  |  |  |
| 41. | enable/disable[ Hotspot functionality authenticated by[pre-shared key], USBtethering authenticatedby[noauthentication]] The administrator(using the TOE's MDM APIs) can disable the Wi-Fi hotspot and USB tethering. |  |  |  |  |
| 42. | device must be unlocked to establish theinitial tetheringconnection). approve exceptionsforsharing databetween[groups of application] The administrator (using the TOE's MDM APls) can specify grouping of applications to restrictsharingdatabetweenthegroups. |  |  |  |  |
| 43. | place applicationsinto application process groups based on [assignment:enterprise configuration settings] |  |  |  |  |

![](figures/p0052_fig0.png)


<a id="page-53"></a><!-- page:53 -->

![Table16-SecurityManagementFunctions](figures/p0053_fig0.png)
*Table16-SecurityManagementFunctions*

| # | ManagementFunction | Implemented | User Only | Admin | Admin Only |
| --- | --- | --- | --- | --- | --- |
| 44. | unenrolltheTOEfrommanagement The administrator (using the TOE's MDM APIs) or the user (using the TOE's settings Ul)can choosetoremovetheToEfrommanagement. |  |  |  |  |
| 45. | enable/disabletheAlwaysOnVPNprotection Across device [no other method] Theadministrator(usingtheTOE'sMDMAPls)canspecifywhetheraVPNconnection is required for the device to access any network services. The configuration would specify the VPN connection(s) required. |  |  |  |  |
| 46. | revokeBiometrictemplate |  |  |  |  |
| 47. | [assignment:listofothermanagementfunctionstobeprovidedby theTSF] |  |  |  |  |

## 5.1.5.4 MOD_BT_V1.O:FMT_SMF_EXT.1/BT Specification of Management Functions

### FMT_SMF_EXT.1.1/BT

The TSF shall be capable of performing the following Bluetooth management functions:

![](figures/p0053_fig1.png)

| # | Management Function | Implemented | User Only | Admin | Admin Only |
| --- | --- | --- | --- | --- | --- |
| BT-1. | Configure theBluetooth trustedchannel. Disable/enabletheDiscoverable(forBR/EDR)andAdvertising(forLE) modes; | M |  |  |  |
| BT-2. | Change the Bluetooth device name (separately for BR/EDRand LE); |  |  |  |  |
| BT-3. | Provide separate controls for turning the BR/EDR and LE radios on and off; |  |  |  |  |
| BT-4. | Allow/disallowthefollowingadditionalwirelesstechnologiestobeused with Bluetooth: [selection: Wi-Fi, NFC, [assignment: other wireless technologies]]; |  |  |  |  |
| BT-5. | Configure allowable methods of Out of Band pairing (for BR/EDR and LE); |  |  |  |  |
| BT-6. | Disable/enable the Discoverable (forBR/EDR) and Advertising(for LE)modes separately; |  |  |  |  |
| BT-7. | Disable/enable the Connectable mode(for BR/EDR and LE); |  |  |  |  |
| BT-8. | Disable/enable theBluetooth[assignment: list of Bluetooth service and/or profiles available on the OS (for BR/EDR and LE)]: |  |  |  |  |
| BT-9. | Specify minimum level of security for each pairing (for BR/EDR and LE); |  |  |  |  |

*Table17-BluetoothSecurityManagementFunctions*

![](figures/p0053_fig2.png)


<a id="page-54"></a><!-- page:54 -->

> [!NOTE]
> (TD0667 applied)

5.1.5.6 PP_MDF_V3.3:FMT_SMF_EXT.2 Specification of Remediation Actions

### FMT_SMF_EXT.2.1

TheTSF shall offer[wipe of protected data,wipeof sensitive data,removeEnterprise applications,remove all device-stored Enterpriseresource data]upon un-enrollment and [factory reset].

5.1.5.7 PP_MDF_V3.3:FMT_SMF_EXT.3 Current Administrator

![](figures/p0054_fig0.png)

## 5.1.5.5 MOD_WLANC_V1.O:FMT_SMF.1/WLAN Specification of Management Functions (WLAN Client)

#### FMT_SMF_EXT.1.1/WLAN

| # | Management Function | Implemented | Admin | User |
| --- | --- | --- | --- | --- |
| WL-1. | configure security policy for each wireless network: [specifytheCA(s)fromwhichtheTSFwill acceptWLANauthentication server certificate(s)] securitytype authenticationprotocol clientcredentialstobeusedforauthentication | M | M |  |
| WL-2. | specify wireless networks(SSiDs)to which the TSF may connect; An administrator can specify a list of wireless networks to which the TOE may connectand canrestricttheTOEto only allowa connectionto thespecified networks. | M | M |  |
| WL-3. | enable/disable disable wireless network bridging capability (for example, bridging a connectionbetween theWLANandcellularradiostofunction asahotspot) authenticatedby[pre-sharedkey] | M | M |  |
| WL-4. | enable/disable certificate revocation list checking; |  |  |  |
| WL-5. | disable ad hocwirelessclient-to-clientconnection capability |  |  |  |
| WL-6. | disable roaming capability; |  |  |  |
| WL-7. | enable/disable IEEE 802.1X pre-authentication; |  |  |  |
| WL-8. | loadingX.509 certificatesinto theTOE |  |  |  |
| WL-9. | revokeX.509 certificates loaded into theTOE |  |  |  |
| WL-10. | enable/disable and configure PMK caching: setthe amountoftime(inminutes)PMKentriesare cached; set the maximum number of PMKentries that can be cached. |  |  |  |
| WL-11. | configure securitypolicyfor eachwireless network:set wirelessfrequencyband to [selection:2.4 GHz,5 GHz, 6 GHz] |  |  |  |


<a id="page-55"></a><!-- page:55 -->

The TSF shall provide a mechanism that allows users to view a list of currently authorizedadministratorsandthemanagementfunctionsthateachadministratoris authorized toperform.

## 5.1.5.8 MOD_MDM_AGENT_V1.O:FMT_SMF_EXT.4SpecificationofManagementFunctions

#### FMT_SMF_EXT.4.1

TheMDM Agent shall be capable of interactingwith theplatform to perform the followingfunctions:

- [importtheserverpublickey],

- [administrator-provided management functionsin MDF PP],

- [no additional functions].

#### FMT_SMF_EXT.4.2

The MDM Agent shall be capable of performing thefollowingfunctions:

- Enroll in management

- Configure whether users can unenroll from management

- [no other functions].

(TD0755 applied)

### 5.1.5.9 MOD_MDM_AGENT_V1.O:FMT_UNR_EXT.1UserUnenrollmentPrevention

#### FMT_UNR_EXT.1.1

TheMDMAgentshallprovideamechanismtoenforcethefollowingbehavioruponan attemptto unenroll the mobile devicefrom management:[prevent theunenrollment fromoccurring,applyremediationactions].

#### 5.1.6 Protection of the TSF (FPT)

## 5.1.6.1 PP_MDF_V3.3:FPT_AEX_EXT.1 ApplicationAddressSpaceLayout Randomization

#### FPT_AEX_EXT.1.1

### FPT_AEX_EXT.1.2

The base address of any user-space memory mapping will consist of at least 8 unpredictable bits.

## 5.1.6.2 PP_MDF_V3.3:FPT_AEX_EXT.2MemoryPagePermissions

#### FPT_AEX_EXT.2.1

The TSF shall be able to enforce read, write, and execute permissions on every page of physical memory.

## 5.1.6.3 PP_MDF_V3.3:FPT_AEX_EXT.3StackOverflowProtection

## FPT_AEX_EXT.3.1

TSFprocessesthatexecuteinanon-privilegedexecutiondomainontheapplication processor shall implement stack-based buffer overflow protection.

![](figures/p0055_fig0.png)


<a id="page-56"></a><!-- page:56 -->

## 5.1.6.4 PP_MDF_V3.3:FPT_AEX_EXT.4DomainIsolation

## FPT_AEX_EXT.4.1

The TSF shall protect itself from modification by untrusted subjects.

#### FPT_AEX_EXT.4.2

The TSF shall enforce isolation of address space between applications.

## 5.1.6.5 PP_MDF_V3.3:FPT_AEX_EXT.5Kernel AddressSpaceLayoutRandomization

#### FPT_AEX_EXT.5.1

The TSF shall provide address space layout randomization (ASLR) to the kernel.

### FPT_AEX_EXT.5.2

The base address of any kernel-space memory mapping will consist of [13-25] unpredictable bits.

## 5.1.6.6 PP_MDF_V3.3:FPT_BBD_EXT.1 Application Processor Mediation

#### FPT_BBD_EXT.1.1

The TSF shall prevent code executing on any baseband processor (BP) from accessing application processor(AP) resources except when mediated by the AP.

## 5.1.6.7 MOD_BIO_V1.1:FPT_BDP_EXT.1Biometric data processing

### FPT_BDP_EXT.1.1

ProcessingofplaintextbiometricdatashallbeinsidetheSEEinruntime.

### FPT_BDP_EXT.1.2

Transmission of plaintext biometric data between the capture sensor and the SEEshall be isolated from the main computer operating system on the TSF in runtime.

## 5.1.6.8 PP_MDF_V3.3:FPT_JTA_EXT.1 JTAG Disablement

### FPT_JTA_EXT.1.1

The TSF shall [control access by a signing key] to JTAG

## 5.1.6.9 PP_MDF_V3.3 & MOD_BIO_V1.1:FPT_KST_EXT.1 Key Storage

## FPT_KST_EXT.1.1

TheTSF shall not store any plaintext key material or biometricdata inreadable nonvolatile memory.

### 5.1.6.10 PP_MDF_V3.3 & MOD_BIO_V1.1:FPT_KST_EXT.2 No Key Transmission

### FPT_KST_EXT.2.1

TheTSFshallnottransmitanyplaintextkeymaterialorbiometricdataoutsidethe securityboundary of theTOE.

### 5.1.6.11 PP_MDF_V3.3:FPT_KST_EXT.3 No Plaintext Key Export

## FPT_KST_EXT.3.1

The TSF shall ensure it is not possible for the TOE users to export plaintext keys.

![](figures/p0056_fig0.png)


<a id="page-57"></a><!-- page:57 -->

### 5.1.6.12 PP_MDF_V3.3:FPT_NOT_EXT.1 Self-Test Notification

#### FPT_NOT_EXT.1.1

TheTSFshalltransitiontonon-operationalmodeand[nootheractions]whenthe following types of failures occur:

- failuresoftheself-tests

- TSF software integrity verification failures

- [no other failures]

5.1.6.13 MOD_BIO_V1.1:FPT_PBT_EXT.1 Protection ofbiometric template

#### FPT_PBT_EXT.1.1

The TSF shall protect the biometric template[using a password as an additional factor]. (TD0714 applied)

5.1.6.14 PP_MDF_V3.3:FPT_STM.1 Reliable time stamps

### FPT_STM.1.1

The TSF shall be able to provide reliable time stamps for its own use.

5.1.6.15 PP_MDF_V3.3:FPT_TST_EXT.1 TSF Cryptographic Functionality Testing

### FPT_TST_EXT.1.1

The TSF shall run a suite of self-tests during initial start-up (on power on) to demonstrate the correct operation of all cryptographic functionality.

5.1.6.16 PP_MDF_V3.3:FPT_TST_EXT.2/PREKERNEL TSF Integrity Checking (Pre-Kernel)

### FPT_TST_EXT.2.1/PREKERNEL

The TSF shall verify the integrity of [the bootchain up through the ApplicationProcessor OS kernel] stored in mutable media prior to its execution through the use of [an immutablehardwarehashofanasymmetrickey].

5.1.6.17 PP_MDF_V3.3:FPT_TST_EXT.2/POSTKERNEL TSF Integrity Checking (Post-Kernel)

### FPT_TST_EXT.2.1/POSTKERNEL

The TSF shall verify the integrity of [[executable code stored in the /system and /vendor partitions]], stored in mutable media priorto its execution through the use of [an immutablehardwarehashofanasymmetrickey].

5.1.6.18 MOD_WLANC_V1.O:FPT_TST_EXT.3/WLAN TSF Cryptographic Functionality Testing (WLAN Client)

#### FPT_TST_EXT.3.1/WLAN

The [ToE platform] shall run a suite of self-tests during initial start-up (on power on) to demonstrate the correct operation of the TSF.

## FPT_TST_EXT.3.2/WLAN

![](figures/p0057_fig0.png)


<a id="page-58"></a><!-- page:58 -->

The[ToE platform] shall provide the capability to verify the integrity of stored TSF executable code when it is loaded for execution through the use of the TSF-provided cryptographic services.

## 5.1.6.19 PP_MDF_V3.3:FPT_ TUD_EXT.1 Trusted Update: TSF Version Query

#### FPT_TUD_EXT.1.1

The TSF shall provide authorized users the ability to query the current version of the TOEfirmware/software.

## FPT_TUD_EXT.1.2

The TSF shall provide authorized users the ability to query the current version of the hardwaremodel ofthedevice.

## FPT_TUD_EXT.1.3

The TSF shall provide authorized users the ability to query the current version of installed mobile applications.

## 5.1.6.20 PP_MDF_V3.3:FPT_TUD_EXT.2TSFUpdateVerification

#### FPT_TUD_EXT.2.1

The TSF shall verify software updatesto the Application Processor system software and [[baseband processor]] using a digital signature verified by themanufacturer trusted key prior to installing those updates.

#### FPT_TUD_EXT.2.2

The TSF shall [update only by verified software] the TSF boot integrity[key].

## FPT_TUD_EXT.2.3

[matchesanimmutablehardware publickey].

## 5.1.6.21 PP_MDF_V3.3:FPT_TUD_EXT.3ApplicationSigning

### FPT_TUD_EXT.3.1

The TSF shall verify mobile application software using a digital signature mechanism prior to installation.

## 5.1.6.22 PP_MDF_V3.3:FPT_TUD_EXT.6 Trusted UpdateVerification

### FPT_TUD_EXT.6.1

TheTSFshall verify thatsoftware updates to theTSF are a current or laterversion than the current version of the TSF.

#### 5.1.7 TOE Access (FTA)

## 5.1.7.1 PP_MDF_V3.3:FTA_SSL_EXT.1 TSF- and User-initiated Locked State

### FTA_SSL_EXT.1.1

The TSF shall transition to a locked state after a time interval of inactivity.

### FTA_SSL_EXT.1.2

![](figures/p0058_fig0.png)


<a id="page-59"></a><!-- page:59 -->

The TSF shall transition to a locked state after initiation by either the user or the administrator.

## FTA_SSL_EXT.1.3

The TSF shall, upon transitioning to the locked state, perform the following operations:

- Clearing or overwriting display devices, obscuring the previous contents;

- [no other actions].

## 5.1.7.2 PP_MDF_V3.3:FTA_TAB.1Default TOEAccessBanners

### FTA_TAB.1.1

Before establishing a user session, the TSF shall display an advisory warning message regardingunauthorizeduseoftheTOE.

## 5.1.7.3 MOD_WLANC_V1.0:FTA_WSE_EXT.1 Wireless Network Access

#### FTA_WSE_EXT.1.1

TheTSFshallbe ableto attempt connectionsonlyto wireless networks specified as acceptable networks as configured by the administrator in FMT_SMF.1.1/WLAN.

#### 5.1.8 Trusted Path/Channels (FTP)

## 5.1.8.1 MOD_BT_V1.O:FTP_BLT_EXT.1Bluetooth Encryption

## FTP_BLT_EXT.1.1

TheTSFshall enforce the use of encryptionwhentransmitting data over the Bluetooth trusted channelforBR/EDRand[LE].

### FTP_BLT_EXT.1.2

## 5.1.8.2 MOD_BT_V1.O:FTP_BLT_EXT.2 Persistence of Bluetooth Encryption

#### FTP_BLT_EXT.2.1

TheTSF shall[terminate the connection] if theremote device stops encryptionwhile connectedtotheToE.

## 5.1.8.3 MOD_BT_V1.O:FTP_BLT_EXT.3/BR Bluetooth Encryption Parameters(BR/EDR)

#### FTP_BLT_EXT.3.1/BR

The TSF shall set the minimum encryption key size to [128 bits] for [BR/EDR] and not negotiate encryption key sizessmaller than the minimum size.

## 5.1.8.4 MOD_BT_V1.O:FTP_BLT_EXT.3/LE Bluetooth EncryptionParameters(LE)

### FTP_BLT_EXT.3.1/LE

The TSF shall set the minimum encryption key size to [128 bits] for [LE] and not negotiate encryptionkey sizessmallerthantheminimumsize.

## 5.1.8.5 MOD_WLANC_V1.O:FTP_ITC.1/WLANTrustedChannelCommunication(WirelessLAN)

#### FTP_ITC.1.1/WLAN

![](figures/p0059_fig0.png)


<a id="page-60"></a><!-- page:60 -->

TheTSF shalluse 802.11-2012,802.1X,and EAP-TLS toprovide a trusted communication channel between itself and a wireless access point that is logically distinct from other communication channels and provides assured identification of its end points and protection of the channel data from modification or disclosure.

#### FTP_ITC.1.2/WLAN

The TSF shall permit[the TSF] to initiate communication via the trusted channel.

#### FTP_ITC.1.3/WLAN

The TSF shall initiate communication via the trusted channel for[wireless access point connections].

## 5.1.8.6 PP_MDF_V3.3:FTP_ITC_EXT.1TrustedChannel Communication

### FTP_ITC_EXT.1.1

The TSF shall use

- 802.11-2012in accordancewith the[PP-ModuleforWirelessLANClients,version 1.0],

- 802.1X in accordance with the [PP-Module for Wireless LAN Clients, version 1.0],

- EAP-TLSinaccordance with the[PP-ModuleforWirelessLANClients,version1.0],

- mutually authenticated TLSinaccordancewith[theFunctionalPackagefor Transport Layer Security (TLS), version 1.1]

### and [

### LS

J protocols to provide a communication channel between itself and another trusted IT product that is logically distinct from other communication channels,provides assured identification of its end points, protects channel data from disclosure, and detects modificationofthechanneldata.

#### FTP_ITC_EXT.1.2

TheTSFshall permit theTSFtoinitiatecommunicationvia thetrustedchannel.

#### FTP_ITC_EXT.1.3

The TSF shall initiate communication via the trusted channel for wireless access point connections, administrative communication, configured enterprise connections, and [OTA updates].

### 5.1.8.7 MOD_MDM_AGENT_V1.O:FTP_ITC_EXT.1(2)TrustedChannelCommunication

### FTP_ITC_EXT.1.1(2)

Refinement:The TSF shall use[HTTPS] toprovide a communication channel between itself and another trusted IT product that is logically distinct from other communication channels, provides assured identification of its end points, protects channel data from disclosure,and detects modification of the channel data.

## FTP_ITC_EXT.1.2(2)

Refinement:The TSFshall permit the TSF and theMDM Server and[nootherITentities] toinitiatecommunicationviathetrustedchannel

FTP_ITC_EXT.1.3(2)

![](figures/p0060_fig0.png)


<a id="page-61"></a><!-- page:61 -->

#### 5.2.1 Development (ADV)

## 5.2.1.1 ADV_FSP.1 Basic Functional Specification

> [!NOTE]
> #### ADV_FSP.1.1D
> Thedevelopershallprovideafunctionalspecification.
> ADV_FSP.1.2D
> The developer shall provide a tracing from the functional specification to the SFRs.
> ADV_FSP.1.1C
> Thefunctional specification shall describe thepurpose and method of usefor eachSFR- enforcing and SFR-supporting TSFl.
> ADV_FSP.1.2C

![](figures/p0061_fig0.png)

Refinement:The TSF shall initiate communication via the trusted channel for all communication].

## 5.1.8.8 MOD_MDM_AGENT_V1.0:FTP_TRP.1(2) Trusted Path (for Enrollment)

> [!NOTE]
> ### FTP_TRP.1.1(2)
> Refinement: The TSF shall use [HTTPS] to provide a trusted communication path between itself and another trusted IT product that is logically distinct from other communicationpaths and providesassured identification ofitsendpoints and protection of the communicated data from disclosure and detection of modification of the communicated data from [modification,disclosure].
> FTP_TRP.1.2(2)
> Refinement:The TSF shall permit MD users to initiate communication via the trusted path.
> FTP_TRP.1.3(2)
> Refinement: The TSF shall require the use of the trusted path for [[all MD user actions]].

### 5.2 TOE Security Assurance Requirements

The SARs for the TOE are the components as specified in Part 3 of the Common Criteria. Note that the SARs have effectively been refined with the assurance activities explicitly defined in association with both theSFRs and SARs.

| Requirement Class | Requirement Component |
| --- | --- |
| ADV:Development | ADV_FSP.1:BasicFunctionalSpecification |
| AGD:Guidancedocuments | AGD_OPE.1:OperationalUserGuidance |
| AGD:Guidancedocuments | AGD_PRE.1:PreparativeProcedures |
| ALC:Life-cycle support | ALC_CMC.1:Labelling of the TOE |
| ALC:Life-cycle support | ALC_CMS.1: TOE CM Coverage |
| ALC:Life-cycle support | ALC_TSU_EXT.1:Timely Security Updates |
| ATE:Tests | ATE_IND.1:IndependentTesting-Conformance |
| AVA:Vulnerabilityassessment | AVA_VAN.1:Vulnerability Survey |


<a id="page-62"></a><!-- page:62 -->

### ADV_FSP.1.3C

#### ADV_FSP.1.4C

### ADV_FSP.1.1E

### ADV_FSP.1.2E

The evaluatorshall determine that thefunctional specification is an accurate and complete instantiation of the SFRs.

## 5.2.2 Guidance Documents (AGD)

## 5.2.2.1 AGD_OPE.1 Operational User Guidance

#### AGD_OPE.1.1D

#### AGD_OPE.1.1C

#### AGD_OPE.1.2C

#### AGD_OPE.1.3C

### AGD_OPE.1.4C

#### AGD_OPE.1.5C

### AGD_OPE.1.6C

The operational user guidance shall,foreach user role,describe the security measures tobefollowed inordertofulfill thesecurity objectivesforthe operational environment as described in theST.

![](figures/p0062_fig0.png)

The developer shall provide operational user guidance.

The operational user guidance shall describe,for each user role,the user-accessible functions and privileges that should be controlled in a secure processing environment, including appropriate warnings.

Theoperationaluserguidanceshalldescribe,foreachuserrole,howtousethe availableinterfacesprovidedbytheTOEinasecuremanner.

Theoperational userguidanceshall describe,foreachuserrole,theavailablefunctions and interfaces, in particular all security parameters under the control of the user, indicatingsecurevaluesasappropriate.

The operational user guidance shall, for each user role, clearly present each type of security-relevanteventrelativetotheuser-accessiblefunctionsthatneed tobe performed, including changing the security characteristics of entities under the control of the TSF.

The operational user guidance shall identify all possible modes of operation of the TOE (including operation following failure or operational error), their consequences, and implications for maintaining secure operation.

The functional specification shall identify all parameters associated with eachSFRenforcing and SFR-supporting TSFI.

Thefunctionalspecificationshallproviderationalefortheimplicitcategorizationof interfaces asSFR-non-interfering.

The tracing shall demonstrate that the SFRs trace to TSFls in the functional specification.

Theevaluatorshallconfirmthattheinformationprovidedmeetsallrequirementsfor contentandpresentationofevidence.


<a id="page-63"></a><!-- page:63 -->

#### AGD_OPE.1.7C

#### AGD_OPE.1.1E

Theevaluatorshallconfirmthattheinformationprovidedmeetsallrequirementsfor contentandpresentationofevidence.

## 5.2.2.2 AGD_PRE.1 Preparative Procedures

#### AGD_PRE.1.1D

### AGD_PRE.1.1C

#### AGD_PRE.1.2C

### AGD_PRE.1.1E

#### AGD_PRE.1.2E

The evaluator shall apply the preparative procedures to confirm that the TOE can be prepared securelyfor operation.

#### 5.2.3 Life-cycle support (ALC)

## 5.2.3.1 ALC_ CMC.1 Labeling of the TOE

#### ALC_CMC.1.1D

### ALC_CMC.1.1C

#### ALC_CMC.1.1E

Theevaluatorshallconfirmthattheinformationprovidedmeetsallrequirementsfor contentandpresentationofevidence.

## 5.2.3.2 ALC_CMS.1 TOE CM Coverage

> [!NOTE]
> ### ALC_CMS.1.1D
> The developer shall provide a configuration list for the TOE.
> ### ALC_CMS.1.1C
> The configuration list shall include the following: the TOE itself; and the evaluation evidence required by theSARs.
> #### ALC_CMS.1.2C
> The configuration list shall uniquely identify the configuration items.

## ALC_CMS.1.1E

![](figures/p0063_fig0.png)

Theoperationaluserguidanceshallbeclearandreasonable.

The developer shall provide the TOE, including its preparative procedures.

The preparativeprocedures shall describe all thesteps necessaryforsecure acceptance of the delivered ToE in accordance with the developer's delivery procedures.

The preparative procedures shall describe all the steps necessary for secure installation of the TOE and for thesecurepreparationof the operational environment in accordance with the security objectives for the operational environment as described in the ST.

Theevaluatorshallconfirmthattheinformationprovidedmeetsall requirementsfor contentandpresentation ofevidence.

The developer shall provide the TOE and a reference for the TOE.

TheTOEshallbelabelledwithitsuniquereference.


<a id="page-64"></a><!-- page:64 -->

The evaluator shall confirm that the information provided meets all requirements for contentandpresentationofevidence.

## 5.2.3.3 ALC_TSU_EXT.1 Timely Security Updates

#### ALC_TSU_EXT.1.1D

The developer shall provide a description in the TSS of how timely security updates are made to the TOE.

#### ALC_TSU_EXT.1.1C

The description shall include the process for creating and deploying security updates for the TOE software.

#### ALC_TSU_EXT.1.2C

The description shall express the time window as the length of time, in days, between public disclosure of a vulnerability and the public availability of security updates to the TOE.

### ALC_TSU_EXT.1.3C

The description shall include the mechanisms publicly available for reporting security issuespertainingto theTOE.

### ALC_TSU_EXT.1.4C

The description shall include where users can seekinformation about the availability of new updates including details (e.g. CVEidentifiers) of the specific public vulnerabilities correctedbyeachupdate.

### ALC_TSU_EXT.1.1E

The evaluator shall confirm that the information provided meets all requirements for contentandpresentationofevidence.

#### 5.2.4 Tests (ATE)

## 5.2.4.1 ATE_IND.1 Independent Testing-Conformance

> [!NOTE]
> ### ATE_IND.1.1D
> The developer shall provide the TOE for testing.
> ### ATE_IND.1.1C
> The TOE shall be suitable for testing.
> ### ATE_IND.1.1E
> Theevaluatorshall confirmthattheinformationprovidedmeetsall requirementsfor contentandpresentationofevidence.
> ### ATE_IND.1.2E
> The evaluator shall test a subset of the TSFto confirm that the TSFoperates asspecified.

#### 5.2.5 Vulnerability assessment (AVA)

## 5.2.5.1 AVA_VAN.1 Vulnerability Survey

### AVA_VAN.1.1D

The developer shall provide the TOE for testing.

![](figures/p0064_fig0.png)


<a id="page-65"></a><!-- page:65 -->

#### AVA_VAN.1.1C

### AVA_VAN.1.1E

#### AVA_VAN.1.2E

### AVA_VAN.1.3E

The evaluator shall conduct penetration testing, based on the identified potential vulnerabilities,todeterminethattheTOEisresistanttoattacksperformedbyan attacker possessing Basic attack potential.

![](figures/p0065_fig0.png)

65 of100

The TOE shall be suitable for testing.

Theevaluatorshall confirm thattheinformationprovided meets all requirementsfor contentandpresentationofevidence.

The evaluator shall perform a search of public domain sources to identify potential vulnerabilitiesintheTOE.


<a id="page-66"></a><!-- page:66 -->

## TOE Summary Specification

This chapter describes the security functions:

- Security audit

- Cryptographicsupport

- User dataprotection

- Identificationandauthentication

- Security management

- ProtectionoftheTSF

- TOEaccess

- Trustedpath/channels

## 6.1 Security audit

#### MOD_MDM_AGENT_V1.0:FAU_ALT_EXT.2:

TheTOEutilizesaserver-initiatedcommunicationsmechanismforcommunicationstotheMDMServer. registeritsavailabilityandwillthenonlyconnectagainbasedonnotificationsfromtheMDMServer. Whenapolicyisretrieved,theDevicePolicyapplicationwillsend anotificationtobedeliveredbackto the MDM Server to register the successful (or unsuccessful) application of the policy.

IftheconnectiontotheMDMServerisnotavailablewhentheDevicePolicyapplicationattemptsto send a policy status update,the notification will be queued until connectivity is restored at which time the notification will be delivered.A policy status update includes the current status of all policies that If the current status of a policy changes(for example, a password was not in compliance at the time the status update will be changed to note that the current status is now compliant.

non-compliant and then again compliant, only the current state, in this case compliant,would be reported in the queue).

Allconnectionsaremadeoveratrustedchannel.Ifthetrustedchannelisnotavailable,notificationswill be cached until it is available (such as going offline after downloading a policy).

## PP_MDF_V3.3:FAU_GEN.1: MOD_BT_V1.0:FAU_GEN.1/BT: MOD_WLANC_V1.0:FAU_GEN.1/WLAN:

#### MOD_MDM_AGENT_V1.0:FAU_GEN.1(2):

The TOE uses different forms of logs to meet all the required management logging events specified in Table 2 and Table 3 of the PP_MDF_V3.3, Table 2 of the MOD_BT_V1.0 and Table 2 of the MOD_WLANC_V1.0:

![](figures/p0066_fig0.png)


<a id="page-67"></a><!-- page:67 -->

- 1.SecurityLog events

- Logcat events

Eachoftheaboveloggingmethodsaredescribedbelow.

- SecurityLogevents:Afull listofallauditableeventscanbefoundhere: https://developer.android.com/reference/android/app/admin/SecurityLog#constants1.Values found in this list represent SecurityLog keywords used in this logging function along with a descriptionofwhatthelogmeansandanyadditionalinformation/variablespresentintheaudit record.Additionally,thefollowinglinkprovidestheadditionalinformationthatcanbegrabbed whenanMDMrequestsacopyofthelogs: https://developer.android.com/reference/android/app/admin/SecurityLog.SecurityEvent.Each logcontainsakeywordorphrasedescribingtheevent,thedateand timeoftheevent,and further event-specific values that provide success, failure, and other information relevant to the event.

- Logcat events: Similar to SecurityLog events, logcat events contain date,time, and further evenspecific values within thelogs. In addition,logcat events provide a value that maps to a user ID toidentifywhichusercausedtheeventthatgenerated thelog.Finally,logcatevents are its values. Logcat events cannot be exported but can be viewed by an administrator via an MDM agent.

The logs, when full, wrap around and overwrite the oldest log (as the start of the buffer).

The Device Policy application (MDM Agent service) has sufficient permissions to allow it to write events to Logcat.TheWLAN client components areintegrated into the operating system and write directly to the SecurityLog and Logcat (as needed).

ThefollowingtablesenumeratetheeventsthattheTOEaudits:

| Protection Profile | Table |
| --- | --- |
| PP_MDF_V3.3 | Mandatory-Table 12-PP_MDF_V3.3AuditEvents |
| MOD_BT_V1.0 | Table13-MOD_BT_V1.0AuditEvents |
| MOD_WLANC_V1.0 | Table14-MOD_WLANC_V1.0AuditEvents |
| MOD_MDM_AGENT_V1.0 | Table15-MOD_MDM_AGENT_V1.0AuditEvents |

Thedetailsoftheeventsauditedareincludedinsection9oftheAdminGuide.

Someauditrecords,whilelogged,areunavailableto the administratorduetoa numberofreasons.Such auditsandtheirexplanationsareidentifiedbelow:

- (ALL)FAU_GEN.1-Shutdownof the auditfunctions:Uponlog shutdown,the securitylogbuffer isdeallocatedandnolongeravailabletoberead,renderingtheviewingofsuchanaudit unavailablefortheadministratortoview.

- a shutdown of the system clears the audit record that is generated stating that the system is shutting down.

- of audit records. While the self-test success/failure audit is queued up to be logged upon

![](figures/p0067_fig0.png)


<a id="page-68"></a><!-- page:68 -->

securitylogsbeinginitialized.

### PP_MDF_V3.3:FAU_SAR.1:

TheTOE provides anMDM API to allow a Device-Owner MDM agent toread the security logs.

### MOD_MDM_AGENT_V1.0:FAU_SEL.1(2):

The TOE always logs all events into the available services, the SecurityLog or Logcat as specified in FAU_GEN.1.Thisensuresthatevents arealwaysavailableforreviewwheretheycanbefilteredbythe logging service of the MDM Server.

#### PP_MDF_V3.3:FAU_STG.1:

Forsecurity logs,theTOEstores all audit recordsin memory,makingit only accessible to the logd modification of logsalreadypresent in memory,butreading thesecuritylogsclears thebuffer atthe time of the read.

The TOE stores logcat events in memory and only allows access by an administrator via an MDM Agent. The TOE prevents deletion of these logs by any method other than USB debugging (and enabling USB Debuggingtakesthephone outoftheevaluatedconfiguration).

#### PP_MDF_V3.3:FAU_STG.4:

The SecurityLog and logcat are stored in memory in a circular log buffer of 10KB/64KB, respectively. buffer can be configured to and it is limited to the size of the system's memory. Once the log is full, it messagewith each new auditable event.Theselogs persist until either they are overwritten orthe device is restarted.

## 6.2 Cryptographic support

#### PP_MDF_V3.3:FCS_CKM.1:

The TOE provides generation of asymmetric keys including:

| Algorithm | Key/Curve Sizes | Usage |
| --- | --- | --- |
| RSA,FIPS186-5 | 2048/3072/4096 | API/Application&Sensitive DataProtection (FDP_DAR_EXT.2) |
| ECDSA,FIPS186-5 | P-256/384/521 | API/Application |
| ECDHEkeys(notdomainparameters) | P-256/384 | TLS KeyEx (WPA2/WPA3 w/ EAP-TLS & HTTPS) |

tablesin FCS_COP.1 for all of theTOE'S algorithm certificates).The TOE itself does not generate any RSA/ECDSA authentication key pairs for TOE functionality (the user or administrator must load certificates for use with WPA2/WPA3 with EAP-TLS authentication);however,the TOE provides key generates only ECDH key pairs (as BoringSSL does not support DH/DHE cipher suites) and does not

![](figures/p0068_fig0.png)


<a id="page-69"></a><!-- page:69 -->

The TOE will provide a library for application developers to use for Sensitive Data Protection (SDP). This library (class) generates asymmetric RsA keys for use to encrypt and decrypt data that comes to the devicewhileinalockedstate.Anydatareceivedforaspecifiedapplication(thatoptsintoSDPviathis library), is encrypted using the public key and stored until the device is unlocked. The public key stays in memory no matter the state of the device (locked or unlocked). However, when the device is locked, the private key is evicted from memory and unavailable for use until the device is unlocked. Upon unlock, the private key is re-derived and used to decrypt data received and encrypted while locked.

#### MOD_WLANC_V1.0:FCS_CKM.1/WPA:

The TOE adheres to IEEE 802.11-2012for key generation.The TOE's wpa_supplicant provides PRF384, PRF512andPRF704forderivationof128-bit,192-bitand256-bitAESTemporalKeys(usingtheHMAC implementation provided by BoringSSL) and employs its BoringSSL AES-256 DRBG when generating randomvaluesusedintheEAP-TLSand802.114-wayhandshake.TheTOEsupportstheAES-128CCMP and AES-192/AES-256 GCMP encryption modes.The TOE has successfully completed certification Wi-Fi Alliance. The Wi-Fi Alliance maintains a website providing further information about the testing program: http://www.wi-fi.org/certification.

| Device Name | Model Number | Wi-Fi Alliance Certificate Numbers |
| --- | --- | --- |
| Pixel 9 Pro XL | GZC4K,GQ57S,GGX8B | WFA131513 |
| Pixel9 Pro | GEC77,GWVK6,GR83Y | WFA131514 |
| Pixel 9 | GUR25,G1B60,G2YBB | WFA129269 |
| Pixel9ProFold | GGH2X, GC15S | WFA131515 |
| Pixel 9a | GXQ96,GTF7P,G3Y12 | WFA132581 |
| Pixel8Pro | G1NMW,GC3VE | WFA125104 |
| Pixel 8 | GKWS6,G9BQD | WFA127396 |
| Pixel 8a | G5760D,G6GPR,G8HHN | WFA127250 |
| Pixel Tablet | GTU8P | WFA117213 |
| Pixel Fold | G9FPL,G0B96 | WFA124381 |
| Pixel7 Pro | GVU6C,G03Z5,GQML3 | WFA119877,WFA119869 |
| Pixel 7 | GE2AE,GFE4J,GP4BC | WFA119878,WFA119753 |
| Pixel 7a | GWKK3,GHL1X,G82U8,G0DZQ | WFA120585,WFA124403 |
| Pixel6Pro | GF5KQ,G8V0U,GLU0G | WFA113888,WFA113887 |
| Pixel 6 | GR1YH,GB7N6,G9S9B | WFA113889,WFA111718 |
| Pixel 6a | GX7AS,GB62Z,G1AZG,GB17L | WFA117809,WFA117592 |

#### PP_MDF_V3.3:FCS_CKM.2/UNLOCKED:

TheTOEperformskeyestablishmentasaclientduringEAP-TLSandTLSsessionestablishment.Table21AsymmetricKey Generation enumerates theTOE's supported key establishmentimplementations (RSA/ECDH for TLS/EAP-TLS). The RSA key exchange mechanism used in the TLS handshake process

### PP_MDF_V3.3:FCS_CKM.2.1/LOCKED:

The TOE provides an SDP libraryfor applications that uses a hybrid crypto scheme based on 4096-bit RSA based key establishment.Applications can utilize this library toimplementSDPthatencrypts

#### MOD_WLANC_V1.0:FCS_CKM.2/WLAN:

![](figures/p0069_fig0.png)


<a id="page-70"></a><!-- page:70 -->

TheTOEadherestoRFC3394and802.11-2012standardsandunwrapstheGTK(sentencryptedwith the WPA2/WPA3 KEK using AES Key Wrap in an EAPOL-Key frame). The TOE, upon receiving an EAPOL EAPOL-Key type,key data length, EAPOL-Key CCMP descriptor version, and replay counter) to ensure a the Group Temporal Key (GTK).

#### PP_MDF_V3.3:FCS_CKM_EXT.1:

application processor protects the REK by preventing any direct observation of the value and prohibiting anyabilitytomodifyorupdatethevalue.Theapplicationprocessorloadsthefusevalueintoaninternal hardware crypto register and the Trusted Execution Environment (TEE) provides trusted applications the ability to derive KEKs from the REK (using an SP 800-108 KDF to combine the REK with a salt). Additionally,the when the REK is loaded, the fuses for the REK become locked, preventing any further changing or loading of the REK value.The TEE does not allow trusted applications to use the REK for encryptionordecryption,onlytheabilitytoderiveaKEKfromtheREK.TheTOEincludesaTEE application that calls into the TEE in order to derive a KEK from the 256-bit REK/fuse value and then only permits use of the derived KEKfor encryption and decryption as part of the TOEkey hierarchy.More information regarding Trusted Execution Environments maybefound at the GlobalPlatformwebsite.

### PP_MDF_V3.3:FCS_CKM_EXT.2:

the TOE's sensitive data encryption keys or for the Secure Key Storage), the TOE utilizes the AESkeys(either128or256-bit).

Inallcases,theTOEgeneratesDEKsusingacompliantRBGseededwithsufficiententropysoasto ensurethatthegeneratedkeycannotberecoveredwithlessworkthanafullexhaustivesearchofthe key space.

### PP_MDF_V3.3:FCS_CKM_EXT.3:

The TOE takes the user-entered password and conditions/stretches this value before combining the factor with other KEK.

The TOEgenerates all non-derived KEKsusing the RAND_bytes()API call from its BoringSSL AES-256 CTR_DRBG to ensure a full 128/256-bits of strength for asymmetric/symmetric keys, respectively. And

### PP_MDF_V3.3:FCS_CKM_EXT.4:

The TOE clears sensitive cryptographic material (plaintext keys, authentication and biometric data, and locked state (in the case of the Sensitive Data Protection keys). Public keys (such as the one used for SensitiveDataProtection)canremaininmemorywhenthephoneislocked,butallcrypto-related private keys are evicted from memory upon device lock. No plaintext cryptographic material resides in theTOE'sFlashastheTOEencryptsallkeysstoredinFlash.Whenperformingafullwipeofprotected data, the TOE cryptographically erases the protected data by clearing the Data-At-Rest DEK. Because the

![](figures/p0070_fig0.png)


<a id="page-71"></a><!-- page:71 -->

Android Keystore of the TOE resides within the user data partition, the TOE effectively cryptographically erases those keys when clearing the Data-At-Rest DEK. In turn, the TOE clears the Data-At-Rest DEK and Secure Key Storage SEK through a secure direct overwrite (BLKSECDISCARD ioctl) of the wear-leveled Flash memory containing the key followed by a read-verify.

#### PP_MDF_V3.3:FCS_CKM_EXT.5:

The TOE stores all protected data in encrypted form within the user data partition (either protected data orsensitive data).Upon request, the TOE cryptographically erases the Data-At-Rest DEK protecting the user data partition and the SDP Primary KEK protecting sensitive data files in the user data partition, clearsthosekeysfrommemory,reformatsthepartition,and thenreboots.TheToE'sclearingofthe keys follows the requirements of FCs_CKM_EXT.4.

### PP_MDF_V3.3:FCS_CKM_EXT.6:

The TOE generates salt nonces (which are just salt values used in WPA2/WPA3) using its /dev/urandom.

| Salt value and size | RBG origin | Salt storage location |
| --- | --- | --- |
| Userpassword salt(128-bit) | BoringSSL'sAES-256CTR_DRBG | Flashfilesystem |
| TLS client_random (256-bit) | BoringSSL'sAES-256CTR_DRBG | N/A (ephemeral) |
| TLSpre_master_secret(384-bit) | BoringSSL'sAES-256CTR_DRBG | N/A (ephemeral) |
| WPA2/wPA34-wayhandshakesupplicantnonce (SNonce) | BoringSSL's AES-256 CTR_DRBG | N/A (ephemeral) |

### MOD_BT_V1.0:FCS_CKM_EXT.8

PP_MDF_V3.3:FCS_COP.1/ENCRYPT:

PP_MDF_V3.3:FCS_COP.1/HASH:

PP_MDF_V3.3:FCS_COP.1/SIGN:

PP_MDF_V3.3:FCS_COP.1/KEYHMAC:

PP_MDF_V3.3:FCS_COP.1/CONDITION:

The TOE implements cryptographic algorithms in accordance with the following NiST standards and has received the following CAvP algorithm certificates.These algorithms are in software and hardware, depending on the implementation.

The TOE'sBoringSSL Library(version 20240805with bothProcessor AlgorithmAccelerators(PAA) and without PAA) provides the following algorithms as validated on Android 15:

| SFR | Algorithm | Keys | NIST Standard | Cert# |
| --- | --- | --- | --- | --- |
| FCS_CKM.1 | RSAIFCKey Generation | 2048, 3072, 4096 P256, | FIPS 186-5,RSA | A6134 |
| FCS_CKM.2 | RSA-based Key Exchange | P256, | Testedwithknowngood implementation. | A6134 |

![](figures/p0071_fig0.png)


<a id="page-72"></a><!-- page:72 -->

| SFR | Algorithm | Keys | NIST Standard | Cert# |
| --- | --- | --- | --- | --- |
| FCS_COP.1/ENCRYPT | AES CBC,GCM,KW | 128/256 | FIPS197,SP 800-38A/D/F |  |
| FCS_COP.1/HASH | SHA Hashing | 1/256/ 384/512 | FIPS 180-4 |  |
| FCS_COP.1/SIGN | RSA Sign/Verify | 2048, 3072, 4096 | FIPS 186-5,RSA |  |
| FCS_COP.1/SIGN | ECDSA Sign/Verify | P256, P384, P521 | FIPS 186-5,ECDSA |  |
| FCS_COP.1/KEYHMAC | HMAC-SHA1/256/384/512 | 1/256/ 384/512 | FIPS 198-1 & 180-4 |  |
| FCS_RBG_EXT.1 | DRBGBitGeneration | 256 | SP 800-90A(Counter) |  |

The TOE's BoringSSL library has been tested on supported processors for both 64-bit and 32-bit applications, based on support that is enabled on the Pixel device. The Pixel 8 and 9 series devices (all Tensor G3 and Tensor G4 devices) only support 64-bit applications while all other devices support both 64-bitand32-bitapplications.

Android'sLockSettings service(version77561fc30db9aedc1f50f5b07504aa65b4268b88) asvalidated on Android15providestheTOE'sSP800-108keybasedkeyderivationfunctionforderivingKEKs.

| SFR | Algorithm | Keys | NIST Standard | Cert# |
| --- | --- | --- | --- | --- |
| FCS_CKM_EXT.2& FCS_CKM_EXT.3 | LockSettingsserviceKBKDF | 256 | SP 800-108 | A2168 |

The following algorithms used in the TOE are provided by hardware components of the device. As these algorithms are implemented solely in hardware, they do not utilize Android 15 as their operating environment, but provide lower-level services upon which some of the security functionality rests.

The Pixel devices in Table 26 include a Titan security chip, which provides cryptographic algorithm implementations within a secure microprocessor supporting the Android Keystore StrongBox HAL. Table 26 provides a list of the supported chips in the devices (devices not listed do not support the StrongBox such, provides secure key generation, digital signatures, and other cryptographic functions in a mutual hardware Keystore.

| Device | Chip | Hardware | Firmware |
| --- | --- | --- | --- |
| Pixel 9 Pro XL/9 Pro/9/9ProFold/9a | Titan M2 | H1D3M | 1.5.1 |
| Pixel8Pro/8/8a | Titan M2 | H1D3M | 1.3.10 |
| PixelTablet/Fold/ 7 Pro/7/7a | Titan M2 | H1D3M | 1.2.10 |

*Table26-TitanSecurityChipsets*

| SFR | Algorithm | Keys | NIST Standard | Cert# |
| --- | --- | --- | --- | --- |
| FCS_CKM.1 | RSAIFCKey Generation ECDSAECCKeyGeneration | 2048 P256 | FIPS186-5,RSA FIPS 186-5,ECDSA | A6054 |

![](figures/p0072_fig0.png)


<a id="page-73"></a><!-- page:73 -->

| SFR | Algorithm | Keys | NIST Standard | Cert# |
| --- | --- | --- | --- | --- |
| FCS_COP.1/ENCRYPT | AES CBC, GCM | 128/256 | FIPS 197,SP 800-38A/D |  |
| FCS_COP.1/HASH | SHA Hashing | 256 | FIPS 180-4 |  |
| FCS_COP.1/SIGN | RSA Sign/Verify | 2048 | FIPS 186-5,RSA |  |
| FCS_COP.1/SIGN | ECDSASign/Verify | P256 | FIPS186-5,ECDSA |  |
| FCS_COP.1/KEYHMAC | HMAC-SHA | 256 | FIPS 198-1& 180-4 |  |
| FCS_RBG_EXT.1 | DRBGBit Generation | 256 | SP 800-90A (HMAC) |  |
| FCS_CKM_EXT.2& FCS_CKM_EXT.3 | KBKDF | 256 | SP 800-108 |  |

#### Table27-TitanM2withv1.5.1FirmwareCryptographicAlgorithms

| SFR | Algorithm | Keys | NIST Standard | Cert# |
| --- | --- | --- | --- | --- |
| FCS_CKM.1 | RSAIFCKey Generation | 2048 | FIPS 186-5, RSA | A4707 |
| FCS_CKM.1 | ECDSAECCKeyGeneration | P256 | FIPS186-5,ECDSA | A4707 |
| FCS_COP.1/ENCRYPT | AESCBC,GCM | 128/256 | FIPS197,SP800-38A/D | A4707 |
| FCS_COP.1/HASH | SHA Hashing | 256 | FIPS 180-4 | A4707 |
| FCS_COP.1/SIGN | RSASign/Verify | 2048 | FIPS 186-5,RSA | A4707 |
| FCS_COP.1/SIGN | ECDSASign/Verify | P256 | FIPS 186-5,ECDSA | A4707 |
| FCS_COP.1/KEYHMAC | HMAC-SHA | 256 | FIPS198-1& 180-4 | A4707 |
| FCS_RBG_EXT.1 | DRBGBitGeneration | 256 | SP 800-90A (HMAC) | A4707 |
| FCS_CKM_EXT.2& FCS_CKM_EXT.3 | KBKDF | 256 | SP 800-108 | A4707 |

#### Table28-TitanM2withv1.3.10FirmwareCryptographicAlgorithms

| SFR | Algorithm | Keys | NIST Standard | Cert# |
| --- | --- | --- | --- | --- |
| FCS_CKM.1 | RSAIFCKey Generation | 2048 | FIPS 186-5,RSA | A2951 |
| FCS_CKM.1 | ECDSAECCKeyGeneration | P256 | FIPS 186-5,ECDSA | A2951 |
| FCS_COP.1/ENCRYPT | AES CBC, GCM | 128/256 | FIPS 197,SP800-38A/D | A2951 |
| FCS_COP.1/HASH | SHA Hashing | 256 | FIPS 180-4 | A2951 |
| FCS_COP.1/SIGN | RSA Sign/Verify | 2048 | FIPS 186-5, RSA | A2951 |
| FCS_COP.1/SIGN | ECDSASign/Verify | P256 | FIPS 186-5,ECDSA | A2951 |
| FCS_COP.1/KEYHMAC | HMAC-SHA | 256 | FIPS 198-1 & 180-4 | A2951 |
| FCS_RBG_EXT.1 | DRBGBitGeneration | 256 | SP 800-90A (HMAC) | A2951 |
| FCS_CKM_EXT.2& FCS_CKM_EXT.3 | KBKDF | 256 | SP800-108 | A2951 |

#### Table29-TitanM2withv1.2.10FirmwareCryptographicAlgorithms

## The devices have unique Wi-Fi chipsets. All Wi-Fi chipsets provide encryption to meet FCS_COP.1/ENCRYPT.

| Device | Wi-Fi Chipset | Algorithm | Keys | NIST Standard | Cert# |
| --- | --- | --- | --- | --- | --- |
| Pixel 9 Pro XL/9 Pro/9/9ProFold/9a | BCM4390 | AES-CCMP | 128/256 | FIPS 197, SP 800-38C | A4158,A4159 |
| Pixel8Pro/8/8a | BCM4398 | AES-CCMP | 128/256 | FIPS 197, SP 800-38C | A2442,A2509 |
| Pixel Tablet | BCM4389 | AES-CCMP | 128/256 | FIPS 197, SP 800-38C | AES5926,AES |
| Pixel Fold | BCM4389 | AES-CCMP | 128/256 | FIPS 197, SP 800-38C | 5927,AES |
| Pixel7Pro/7 | BCM4389 | AES-CCMP | 128/256 | FIPS 197, SP 800-38C | 5952,AES |
| Pixel6Pro/6/6a | BCM4389 | AES-CCMP | 128/256 | FIPS 197, SP 800-38C | 5953 |
| Pixel 7a | QC6740 | AES-CCMP | 128/256 | FIPS 197, SP 800-38C | AES5663 |

![](figures/p0073_fig0.png)


<a id="page-74"></a><!-- page:74 -->

### Table30-Wi-Fi Chipsets

The Pixel 9 Pro XL/9 Pro/9/9 Pro Fold/9a application processor(Google Tensor G4) provides cryptographic algorithms (marked as SoC). The Google Tensor UFS Inline Storage Engine is version 1.2.1 with hardware sf_crypt_fmp_fx8_v4.2.1 (4.2.1). The Google Trusty TEE is version 12128783 (marked as TEE).

| SFR | Component | Algorithm | Keys | NIST Standard | Cert# |
| --- | --- | --- | --- | --- | --- |
| FCS_COP.1/ENCRYPT | Storage | AESXTS | 256 | FIPS 197,SP 800-38E | A4645 |
| FCS_COP.1/HASH | Storage | SHA Hashing | 256 | FIPS 180-4 | A6282 |
| FCS_COP.1/KEYHMAC | Storage | HMAC-SHA | 256 | FIPS 198-1 & 180-4 | A6282 |
| FCS S_COP.1/ENCRYPT | SoC | AESCBC | 128/256 | FIPS197,SP800-38A | A5649 |
| FCS_COP.1/HASH | SoC | SHA Hashing | 256 | FIPS 180-4 | A5649 |
| FCS_COP.1/KEYHMAC | SoC | HMAC-SHA | 256 | FIPS 198-1 & 180-4 | A5649 |
| FCS_CKM_EXT.2& FCS_CKM_EXT.3 | TEE | KBKDF | 256 | SP800-108 | A5792 |
| FCS_COP.1/ENCRYPT | TEE | AESGCM | 128/256 | FIPS197,SP800-38D | A5792 |
| FCS_COP.1/HASH | TEE | SHA Hashing | 256 | FIPS 180-4 | A5792 |
| FCS_COP.1/KEYHMAC | TEE | HMAC-SHA | 256 | FIPS 198-1& 180-4 | A5792 |

The Pixel 8 Pro/8 application processor (Google Tensor G3) provides cryptographic algorithms (marked sf_crypt_fmp_fx8_v4.2.1 (4.2.1). The Google Trusty TEE is version 10588524 (marked as TEE).

| SFR | Component | Algorithm | Keys | NIST Standard | Cert# |
| --- | --- | --- | --- | --- | --- |
| FCS_COP.1/ENCRYPT | Storage | AESXTS | 256 | FIPS 197,SP 800-38E | A4645 |
| FCS_COP.1/HASH | Storage | SHA Hashing | 256 | FIPS 180-4 | A4644 |
| FCS_COP.1/KEYHMAC | Storage | HMAC-SHA | 256 | FIPS 198-1&180-4 | A4644 |
| FCS_COP.1/ENCRYPT | SoC | AESCBC | 128/256 | FIPS 197,SP 800-38A | A4656 |
| FCS_COP.1/HASH | SoC | SHA Hashing | 256 | FIPS 180-4 | A4656 |
| FCS_COP.1/KEYHMAC | SoC | HMAC-SHA | 256 | FIPS 198-1& 180-4 | A4656 |
| FCS_CKM_EXT.2& FCS_CKM_EXT.3 | TEE | KBKDF | 256 | SP 800-108 | A4402 |
| FCS_COP.1/ENCRYPT | TEE | AESGCM | 128/256 | FIPS197,SP800-38D | A4402 |
| FCS_COP.1/HASH | TEE | SHA Hashing | 256 | FIPS 180-4 | A4402 |
| FCS_COP.1/KEYHMAC | TEE | HMAC-SHA | 256 | FIPS 198-1& 180-4 | A4402 |

The Pixel Tablet, Fold and 7 Pro/7/7a application processor (Google Tensor G2) provides cryptographic algorithms (marked as SoC). The Google Tensor UFS Inline Storage Engine is version 1.0.0 with hardware sf_crypt_fmp_fx8_v4.1.0 (4.1.0). The Go0gle Trusty TEE is version 9004426 (marked as TEE).

| SFR | Component | Algorithm | Keys | NIST Standard | Cert# |
| --- | --- | --- | --- | --- | --- |
| FCS_COP.1/ENCRYPT | Storage | AESXTS | 128/256 | FIPS 197,SP 800-38E | A2937 |
| FCS_COP.1/HASH | Storage | SHA Hashing | 256 | FIPS 180-4 | A2938 |
| FCS_COP.1/KEYHMAC | Storage | HMAC-SHA | 256 | FIPS 198-1 & 180-4 | A2938 |
| FCS_COP.1/ENCRYPT | SoC | AES CBC | 128/256 | FIPS 197,SP 800-38A | A2923 |
| FCS_COP.1/HASH | SoC | SHA Hashing | 256 | FIPS 180-4 | A2923 |
| FCS_COP.1/KEYHMAC | SoC | HMAC-SHA | 256 | FIPS 198-1 & 180-4 | A2923 |

![](figures/p0074_fig0.png)


<a id="page-75"></a><!-- page:75 -->

| SFR | Component | Algorithm | Keys | NIST Standard | Cert# |
| --- | --- | --- | --- | --- | --- |
| FCS_CKM_EXT.2& FCS_CKM_EXT.3 | TEE | KBKDF | 256 | SP800-108 | A2928 |
| FCS_COP.1/ENCRYPT | TEE | AESGCM | 128/256 | FIPS197,SP800-38D | A2928 |
| FCS_COP.1/HASH | TEE | SHA Hashing | 256 | FIPS 180-4 | A2928 |
| FCS_COP.1/KEYHMAC | TEE | HMAC-SHA | 256 | FIPS 198-1& 180-4 | A2928 |

The Pixel 6 Pro/6/6a application processor (Google Tensor) provides cryptographic algorithms (marked asSoC).TheGoogleTensorUFSInlineStorageEngineisversionde8b6c8621;theHashandKeyedHash functions are implemented in software, not hardware (marked as Storage). The Google Trusty TEE is version7623683 (marked asTEE).

| SFR | Component | Algorithm | Keys | NIST Standard | Cert# |
| --- | --- | --- | --- | --- | --- |
| FCS_COP.1/ENCRYPT | Storage | AESXTS | 128/256 | FIPS197,SP 800-38E | A1981 |
| FCS_COP.1/HASH | Storage | SHA Hashing | 256 | FIPS 180-4 | A1981 |
| FCS_COP.1/KEYHMAC | Storage | HMAC-SHA | 256 | FIPS 198-1 & 180-4 | A1981 |
| FCS_COP.1/ENCRYPT | SoC | AESCBC | 128/256 | FIPS 197,SP 800-38A | A1980 |
| FCS_COP.1/HASH | SoC | SHA Hashing | 256 | FIPS 180-4 | A1980 |
| FCS_COP.1/KEYHMAC | SoC | HMAC-SHA | 256 | FIPS 198-1& 180-4 | A1980 |
| FCS_RBG_EXT.1 | SoC | DRBG Bit Generation | 256 | SP 800-90A (Counter) | A1980 |
| FCS_CKM_EXT.2& FCS_CKM_EXT.3 | TEE | KBKDF | 256 | SP 800-108 | A1982 |
| FCS_COP.1/ENCRYPT | TEE | AES GCM | 128/256 | FIPS197,SP800-38D | A1982 |
| FCS_COP.1/HASH | TEE | SHA Hashing | 256 | FIPS 180-4 | A1982 |
| FCS_COP.1/KEYHMAC | TEE | HMAC-SHA | 256 | FIPS198-1&180-4 | A1982 |

The TOE's application processorincludes a source of hardware entropy that the TOE distributes throughout, and the TOE's RBGs make use of that entropy when seeding/instantiating themselves.

The TOE's BoringSSL library supports the TOE's cryptographic Android Runtime (ART) methods (through Android's conscrypt JNl provider) afforded to mobile applications and supports Android user-space processes and daemons (e.g., wpa_supplicant). The TOE's Application Processor provides hardware

The TOE stretches the user's password to create a password-derived key. The TOE stretching function uses a series of steps to increase the memory required for key derivation (thus thwarting GPUacceleration, off-line brute force, and precomputed dictionary attacks) and ensure proper conditioning and stretching of the user's password.

The TOE conditions the user's password using two iterations of PBKDFv2 w HMAC-SHA-256in addition followed by a series of ROMix operations, and finished with a final iteration of PBKDFv2. The ROMix operations increase the memory required forkey derivation, thus thwarting GPU-acceleration(which can greatly decrease the time needed to brute force PBKDFv2 alone)and other custom hardware-based brute force attacks.

The password-derived key is combined with the hardware REK in storage, preventing the ability to perform offline attacks, and online attacks are limited due to the ToE's configuration of the maximum

![](figures/p0075_fig0.png)


<a id="page-76"></a><!-- page:76 -->

no more than 50 incorrect password attempts(with at least 4 character passwords).The use of the password derivation function in combination with the device configuration forces the attacker to only be able to perform an exhaustive key search to unlock the device without access to the password, and then subject to the configured limit of 50 or less attempts before the device is wiped.

The following scrypt diagram shows how the password and salt are used with PBKDFv2 and ROMix to fulfil therequirementsfor password conditioning.

![Figure1-Password Conditioning](figures/p0076_fig0.png)
*Figure1-Password Conditioning*

DaemonValue.

As part of the TLS, the TOE uses SHA with ciphersuites and digital signatures.The TLS ciphersuites operations in a byte-oriented mode and can use SHA-1 (with a 160-bit key)to generate a 160-bit MAC, SHA-256(with a 256-bit key) to generate a 256-bit MAC, SHA-384 (with a 384-bit key)to generate a 384bit MAC and SHA-512 (with a 512-bit key) t0 generate a 512-bit MAC. FIPS 198-1 & 180-4 dictate the block size used, and they specify block sizes/output MAC lengths of 512/160, 512/160, 1024/384, and 1024/512-bits for HMAC-SHA-1,HMAC-SHA-256, HMAC-SHA-384,and HMAC-SHA-512 reSpectively.

### PP_MDF_V3.3:FCS_HTTPS_EXT.1:

The TOE supports the HTTPS protocol (compliant with RFC 2818) so that(mobile and system) applications executing on theTOE can actas HTTPS clients and securely connectto external servers usingHTTPS.AdministratorshavenocredentialsandcannotuseHTTPSorTLStoestablish administrativesessionswiththeTOEastheTOEdoes notprovide anysuchcapabilities.

### PP_MDF_V3.3:FCS_IV_EXT.1:

The TOE generates IVs by reading from /dev/urandom for use with all keys. In all cases, the TOE uses /dev/urandom and generates the IVs in compliance with the requirements of table 11 of PP_MDF_V3.3.

### PP_MDF_V3.3:FCS_RBG_EXT.1:

![](figures/p0076_fig1.png)


<a id="page-77"></a><!-- page:77 -->

The TOE provides a number of different RBGs including:

- 1.AnAES-256 CTR_DRBGin GoogleTensor processorshardware

- present in the system and available to independently developed applications. As such, the TOE itsAES-256CTR_DRBG

- 3.An SHA-256 HMAC_DRBG provided by the Titan security chip

TheTOEinitializesitsAPDRBGwith enough data from itsAPhardware noisesource toensure atleast 256-bits of entropy.TheTOEthen uses itsAPDRBG toseed an entropy daemon that uses theBoringSSL AES-256 CTR_DRBG to provide random bitsfor user space.The entropy daemon starts early in the boot process to ensure availability to the rest of the system.

The TOE seeds its BoringSSL AES-256 CTR_DRBG using 384-bits of data from the entropy daemon, thus ensuring at least 256-bits of entropy. The TOE uses its BoringSSL DRBG for all random generation including salts.

The TOE seeds the Titan security chip SHA-256 HMAC_DRBG with entropy from its hardware noise and then uses the DRBG when generating keys and cryptographic random values.

### PP_MDF_V3.3:FCS_SRV_EXT.1:

of asymmetric keys for signature generation and verification (RSA, ECDSA). The TOE provides access application processor module (user and kernel) APls.

#### PP_MDF_V3.3:FCS_SRV_EXT.2:

The TOE provides applications with APls to perform the functions referenced in FCS_COP.1/ENCRYPT and FCS_COP.1/SIGN.

### PP_MDF_V3.3:FCS_STG_EXT.1:

The TOE provides the user, administrator and mobile applications the ability to import and use storedinfilesusingUiD-basedpermissionsandanAPlvirtualizestheaccess.Additionally,theuserand words, applications with a common developer (and which explicitly declare a shared UuiD in their application manifest) may use and destroy each other's keys located within the Secure Key Storage.

The TOE provides additional protections on keys beyond including key attestation, to allow enterprises phone.

![](figures/p0077_fig0.png)


<a id="page-78"></a><!-- page:78 -->

specify that keys be stored in the Pixel's hardware-based key storage (provided by the Titan M security chip3).

### PP_MDF_V3.3:FCS_STG_EXT.2:

The TOE employs a key hierarchy that protects all DEKs and KEKsby encryption with either the REK or by theREKandpasswordderivedKEK.

values usingAES-256GCM encryption and stores the encrypted valueswithintheirrespective configuration files.

All keys are 256-bits in size. The TOE generates keys using its BoringSSL AES-256 CTR_DRBG (for the Java and native layer), the Titan series security chips SHA-256 HMAC_DRBG (for StrongBox) or the Google Tensor series processors AES-256 CTR_DRBG (for Trusted Applications in TrustZone). By utilizing only 256-bit KEKs, the TOE ensures that all keys are encrypted by an equal or larger sized key.

In the case of Wi-Fi,theTOE utilizes the 802.11-2012KCK and KEKkeys to unwrap(decrypt)the WPA2/WPA3GroupTemporalKeyreceivedfromtheaccesspoint.TheTOEprotectspersistentWi-Fi keys (user certificates and private keys) by storing them in the Android Key Store. The Wi-Fi connection uses AES-CCMP (CCM) to encrypt the wireless traffic.

### PP_MDF_V3.3:FCS_STG_EXT.3:

The TOE protects the integrity of all DEKs and KEKs (including LTTCKM keys) stored in Flash by using authenticated encryption/decryption methods (CcM, GCM).

#### MOD_MDM_AGENT_V1.0:FCS_STG_EXT.4:

The private key used by the TOE to verify policy integrity is stored in the Android Keystore.

## PKG_TLS_V1.1:FCS_TLS_EXT.1: PKG_TLS_V1.1:FCS_TLSC_EXT.1:

### PKG_TLS_V1.1:FCS_TLSC_EXT.2:

The TOE provides mobile applications (through its Android APl) the use of TLS version 1.2 as a client, including support for the selections chosen in section 5 for FCS_TLSC_EXT.1 (and the TOE requires no configurationotherthanusingtheappropriatelibraryAPlsasdescribedintheAdminGuidance).

When an application uses the combined APls provided in the Admin Guide to attempt to establish a trusted channel connection based on TLS or HTTPS, the TOE supports only Subject Alternative Name (SAN)(DNSandIPaddress)asreferenceidentifiers(theTOEdoesnotacceptreferenceidentifiersinthe Common Name[CN]). The TOE supports client (mutual) authentication (only a certificate is required to provide support for mutual authentication).

No additional configuration is needed to allowthe device to usethe supported cipher suites, asonly the claimed cipher suites are supported inthe aforementioned library aseach of the aforementioned ciphersuites are supported on the TOE by default or through the use of the TLS library.

[^]: 3 StrongBox is not available on the Pixel 6Pro/6/6a

![](figures/p0078_fig0.png)


<a id="page-79"></a><!-- page:79 -->

WhiletheTOEsupports theuseofwildcardsinX.509referenceidentifiers(SANonly),theTOEdoesnot supportcertificatepinning.IftheTOEcannotdeterminetherevocationstatusofapeercertificate,the TOErejectsthecertificate andrejects theconnection.

#### PKG_TLS_V1.1:FCS_TLSC_EXT.4:

### PKG_TLS_V1.1:FCS_TLSC_EXT.5:

The TOE in its evaluated configuration and, by design, supports elliptic curves for TLS (P-256 and P-384)

#### MOD_WLANC_V1.0:FCS_TLSC_EXT.1/WLAN:

### MOD_WLANC_V1.0:FCS_TLSC_EXT.2/WLAN:

The TSF supports TLS versions 1.1, and 1.2 and also supports the selected ciphersuites utilizing SHA-1, SHA-256,andSHA-384(seetheselectionsinsection5forFCS_TLSC_EXT.1/WLAN)forusewithEAP-TLS ellipticcurves(P-256&P-384andnoothers)andhasafixedsetofsupportedcurves(thustheadmin cannotandneednotconfigureanycurves).

TheTOEallowstheusertoload and utilizeauthenticationcertificatesforEAP-TLSusedwith WPA3/WPA2.The Android UI

credentials -> Install a certificate -> Wi-Fi certificate allowstheusertoimportanRSA orECDSAcertificateforusewithWi-Fi.

### MOD_WLANC_V1.0:FCS_WPA_EXT.1:

TheTSFsupportWPA2andWPA3securitytypesforWi-Finetworks.

## 6.3 User data protection

## PP_MDF_V3.3:FDP_ACF_EXT.1:

TheToEprovidesamechanismbasedontheuseofassignedpermissionstospecifythelevelofaccess anyapplicationmayhavetoanysystemservice.Asystemservicemayhavemultiplepermissions beseparatecontrolsononeservicewhilebothmaybecombinedintoasinglecontrolonanother must be granted access to the permission by the user.

for Google applications and are not provided for any third party applications) while all the user of the currentAPlLevelis35)willprompttheusertograntthepermissionthefirsttimethepermissionis will be allowed every time the application runs, but if the user only approved the permission for one application.

![](figures/p0079_fig0.png)


<a id="page-80"></a><!-- page:80 -->

Permissions in APl Level 33 are assigned aprotectionLevel based on the implied potential riskto accessing data protected by thepermission.TheprotectionLevel is divided into two types:base permissions and protection flags. Base permissions are associated with the level of risk while the flags aremodifiersthatmayprovidecontextorrefinementofthebasepermission.

- askingfortheuser'sexplicitapproval(thoughtheuseralwayshastheoptiontoreviewthese permissionsbefore installing).

- user data or control over the device that can negatively impact the user. Because this type of displayed to the user and require confirmation before proceeding or some other approach can be takento avoid the user automatically allowing the use ofsuchfacilities.

- s match, the system automatically grants the permission without notifying the user or asking for theuser'sexplicitapproval.

- the protection flags.

An example of a normal permission is the ability to vibrate the device: android.permission.VIBRATE.This permissionallowsanapplicationtomakethedevicevibrate,andanapplicationthatdoesnotrequest

Anexampleofadangerousprivilegewouldbeaccesstolocationservicestodeterminethelocationof the mobile device: android.permission.ACCESS_FINE_LOCATION. The TOE controls access to Dangerous allowedtocontinuerunning.Iftheuserdisapproves,thedevicecontinuestorun,butcannotusethe services protected by the denied permissions. Thereafter, the mobile device grants that application during execution access to the set of permissions declared in its Manifest file.

requests thispermission and that hasbeen signed withthe samedeveloperkeyused to sign the application (1st installed app) declaring the permission (in the case of the example, the Android Frameworkitself).

Anexampleofaninternalpermissionisthe android.permission.SET_DEFAULT_ACCOUNT_FOR_CONTACTS,whichisonlygrantedtosystem applications fulfilling the Contacts app role to allow the default account for new contacts to be set.

![](figures/p0080_fig0.png)


<a id="page-81"></a><!-- page:81 -->

Additionally,Android includes the followingflags that layer atop the base categories(details can be found herehttps://developer.android.com/reference/android/R.attr#protectionLevel):

- companion-thispermissioncanbeautomaticallygranted tothesystemcompaniondevice managerservice.

- configurator - this permission automatically granted to device configurator.

- 4.（ development - this permission can also (optionally) be granted to development applications (e.g., to allow additional location reporting during beta testing).

- incidentReportApprover - this permission designates the app that will approve the sharing of incident reports.

- 6.i

- instant-thispermissioncanbegranted toinstantapps.

- knownSigner-this permission can also be granted if the requesting application is signed by, or has in its signing lineage, any of the certificate digests declared in knownCerts (this allows for maintain access during updates).

- module -this permission can also be granted if the requesting application is included in the mainlinemodule.

- oem - this permission can be granted only if its protection level is signature, the requesting app resides on the OEM partition,and the OEM has allowlisted the app to receive this permission by the OEM.

- pre23 - this permission can be automatically granted to apps that target APl levels below APl level 23 (Android 6.0).

- preinstalled - this permission can be automatically granted to any application pre-installed on permission).

- privileged -this permission can also be granted to any applications installed as privileged apps on the system image. Please avoid using this option, as the signature protection level should be built in to a system image which need to share specific features explicitly because they are being built together.

- recents - this permission will be granted to the recents app.

- role -this permission is managed by role.

- 23 (Android 6.0) and above.

- setup - this permission can be automatically granted to the setup wizard app.

- verifier-this permission can be automatically granted to system apps that verify packages.

![](figures/p0081_fig0.png)


<a id="page-82"></a><!-- page:82 -->

The Android 15 (Level 35) APl (details found here https://developer.android.com/reference/packages) provides services to mobile applications.

WhileAndroidprovidesalargenumberofindividualpermissions,theyaregroupedintocategoriesor featuresthatprovidesimilarfunctionalityforthesimplicity of theuserinteraction.Thesegroupingsdo not affect the permissions themselves; it is only a way to group them together for the user presentation. Table35showsaseriesoffunctionalcategoriescenteredoncommonfunctionality.

| ServiceFeatures | Description |
| --- | --- |
| SensitiveI/ODevices&Sensors | Locationservices,Audio&Videocapture,Bodysensors |
| UserPersonalInformation&Credentials | Contacts,Calendar,Call logs,SMS |
| Metadata&DeviceIDInformation | IMEI, Phone Number |
| DataStorageProtection | Appdata,Appcache |
| SystemSettings&ApplicationManagement | Date time,Reboot/Shutdown,Sleep,Force-close application,AdministratorEnrollment |
| Wi-Fi,Bluetooth,USB Access | Wi-Fi,Bluetooth,USBtethering,debuggingandfiletransfer |
| MobileDeviceManagement&Administration | MDMAPIS |
| Peripheral Hardware | NFC,Camera,Headphones |
| Security&Encryption | Certificate/KeyManagement,Password,Revocationrules |

#### PP_MDF_V3.3:FDP_ACF_EXT.1.2:

Applications with a common developer have the ability to allow sharing of data between their applications.A common applicationdeveloper cansign theirgenerated APKwitha commoncertificate orkeyandsetthepermissionsoftheirapplicationtoallowdatasharing.Whenthedifferent applications' signatures match and the proper permissions are enabled, information can then be shared as needed.

The TOE supports Enterprise profiles toprovide additional separation between application and Personal profiles cannot access each other's secure data,applications,and can have separate device EnterpriseProfile)mayenablecross-profilecontactssearch,inwhichcase,thedeviceownercansearch the address book of the enterprise profile. Please see the Admin Guide for additional details regarding how to set up and use Enterprise profiles. Ultimately, the enterprise profile is under control of the personal profile. The personal profile can decide to remove the enterprise profile, thus deleting all information and applications stored within the enterpriseprofile.However,despite the"control"of the with the personal profile; the enterprise profile MDM must allow for sharing of contacts before any informationcanbeshared.

### PP_MDF_V3.3:FDP_ACF_EXT.2:

TheTOEallowsanadministratortoallowsharingoftheenterpriseprofileaddressbookwiththenormal profile.Eachapplicationgroup(profile)hasitsowncalendaraswellaskeychain(keychainis the collectionofuser[notapplication]keys,and onlytheuser cangranttheuser'sapplications accessto use a given key in the user's keychain), thus Android's personal and work profiles do not share calendar appointmentsnorkeys.

![](figures/p0082_fig0.png)


<a id="page-83"></a><!-- page:83 -->

### PP_MDF_V3.3:FDP_DAR_EXT.1:

TheTOEprovidesData-At-RestAES-256XTShardwareencryptionforalldatastoredontheTOEinthe userdatapartition(whichincludesbothuserdataandTSFdata).TheTOEalsohasTSFdatarelatingto key storage for TSFkeys not stored in the system's Android Key Store.The TOE separately encrypts those TSF keys and data. Additionally, the TOE includes a read-only file system in which the TOE's datapartitionontheinternalFlash(wheretheTOEstoresalluserdataandallapplicationdata),theTOE dedicated applicationprocessorhardware.

## PP_MDF_V3.3:FDP_DAR_EXT.2:

The vendor provides the NIAPSEC libraryfor Sensitive Data Protection(SDP) that application developers mustuse toopt-inforsensitive dataprotection.Thislibrary callsinto theTOEtogenerateanRSAkey that acts as a primary KEK for the SDP encryption process. When an application that has opted-in for SDP receives incoming data while the device is locked, an AES symmetric DEK is generated to encrypt is unlocked,theRSAKEKprivatekeyisre-derived andcanbeusedtodecrypttheAESDEKforeachpiece of information that was stored while the device was locked. For performance reasons SDP-protected dataisusuallydecryptedandre-encryptedaccordingtoFDP_DAR_EXT.1atthenextsuccessfulloginand accessoftheapplication,thoughthisisachoiceoftheapplicationdeveloper(whomayhaveareasonto maintaintheSDP-statusof the data).

The keys for SDP are stored in the keystore (FCS_STG_EXT.1) with the settings setUnlockedDeviceRequiredandsetUserAuthenticationRequiredtoenable.Thesesettingsensurethat sensitivedatacannotbeunlockedexceptoncetheuserisauthenticated totheTOE.

Applicationdatamarkedassensitivewillhaveheaderinformationabouthowthedataisencrypted that willspecifywhetherthedatacanonlybereadthroughtheNlAPSEClibrary(utilizingtheappropriate primary SDP KEK). To the system as a whole, there is no difference between an SDP file and a non-SDP file to avoid calling out where sensitive data islocated;this is specificallylimited to the header data of applications aS per FDP_ACF_EXT.1.2.

### PP_MDF_V3.3:FDP_IFC_EXT.1:

TheTOEwillroutealltrafficotherthantrafficnecessarytoestablishtheVPNconnectiontotheVPN gateway(whenthegateway'sconfigurationspecifiesso)when theAlways-On-VPNisenabled.TheTOE includes aninterceptorkernel modulethatcontrolsinbound and outputpackets.WhenaVPN is active, the interceptor will route all incoming packets to the VPN and conversely route all outbound packets to theVPNbeforetheyareoutput.

whichsendstrafficthatbypassesthefulltunnelVPNconfigurationinordertodetectwhethertheWi-Fi plaintexttraffic),theymaydothisbyfollowingtheinstructionsintheAdminGuide.

Theonlyexceptiontoalltrafficbeingrouted totheVPNisintheinstanceofICMPechorequests.The TOE uses ICMP echo responses on the local subnet to facilitate network troubleshooting and categorizes

![](figures/p0083_fig0.png)


<a id="page-84"></a><!-- page:84 -->

it as a part of ARP.As such,if an ICMP echo request is issued on the subnet the TOE is part of, it will respondwithanICMPechoresponse,butnootherinstancesoftrafficwillberoutedoutsideoftheVPN.

### PP_MDF_V3.3:FDP_STG_EXT.1:

TheTOE'sTrustedAnchorDatabaseconsistsofthebuilt-incertsand anyadditionaluseroradmin/MDM loaded certificates. The built-in certs are individually stored in the device's read-only system image in the/system/etc/security/cacerts directory,and theuser can individually disable certsthrough the Android userinterface:

```
Credentials -> Trusted Credentials
```

Because the built-in CA certificates reside on the read-only system partition, the TOE places a copy of any disabled built-in certificate into the /data/misc/user/x/cacerts-removed/ directory,where'x' represents theuser'snumber(whichstartsat O).TheTOEstoresadded CA certificatesinthe the user's Secure Key Storage (residing in the /data/misc/keystore/user_X/ directory). TheTOE uses Linux file permissions that prevent any mobile application or entity other than the TSF from modifying FMT_MOF_EXT.1.

## PP_MDF_V3.3:FDP_UPC_EXT.1/APPS: PP_MDF_V3.3:FDP_UPC_EXT.1/BLUETOOTH:

securechannelusingTLS,HTTPS,andBluetoothBR/EDRandLE.Additionally,thevendorprovidesthe NIAPSEC libraryfor application developers to use for Hostname Checking,Revocation Checking, and TLS Ciphersuiterestriction.Applicationdevelopersmustutilizethislibrarytoensurethedevicebehavesin Bluetooth respectively:

SSL:

HTTPS:

javax.net.ssl.SSLContext:

https://developer.android.com/reference/iavax/net/ssl/sSLSocket

Developers then need to swap SocketFactory for SecureSocketFactory, part of a private library provided by Google.

Developers can request this library by emailing: niapsec@google.com javax.net.ssl.HttpsURLConnection:

https://developer.android.com/reference/iavax/net/ssl/HttpsURLConnection

Developers then need to swap HTTPSUrlConnections for SecureUrl part of a private library provided by Google.

![](figures/p0084_fig0.png)


<a id="page-85"></a><!-- page:85 -->

#### android.bluetooth:

http://developer.android.com/reference/android/bluetooth/package-summary.html

## 6.4 Identification and authentication

### PP_MDF_V3.3:FIA_AFL_EXT.1:

The TOE maintains in persistent storage, for each user, the number of failed password logins since the last successful login and upon reaching the maximum number of incorrect logins,the ToE performs a full wipeofallprotected data(andinfact,wipesalluserdata).Themaximumnumberoffailed attempts is limited to only counting password attempts, as biometric attempts are not considered critical attempts thatcantriggerawipe.

The administrator can adjust the number of failed login attempts that are allowed for the password unlock screen through an MDM.The possible values range from the default of tenfailed loginsto a value between 0 (deactivate wiping) and 50. When an authentication attempt occurs, the TOE first increments the failed login counter, and then checks thevalidity of the password by providing it to Android'sGatekeeper(whichrunsintheTrustedExecutionEnvironment).

Any visual error to the user about a failed entry is displayed after the validation check.Android's validatingthepassword.Upon successful validation ofthepassword,thiscounteris reset back to zero.If theloginattempt isafailure and the counteris equal orgreater than the specified valuethe devicewill be wiped. By storing the counter persistently, and by incrementing the counter prior to validating it, the TOEensuresacorrecttallyoffailed attemptsevenif itlosespower.

Table 36 liststhe supported biometricfingerprint sensorsfor each device.

| Device: | Ultrasonic | Under Display | Power Button |
| --- | --- | --- | --- |
| Pixel 9 Pro XL/9 Pro/9/9a | X |  |  |
| Pixel8Pro/8/8a |  | X |  |
| PixelTablet |  |  | X |
| Pixel9ProFold/Fold |  |  | X |
| Pixel7Pro/7/7a |  | X |  |
| Pixel6Pro/6/6a |  | X |  |

Additionally,thephone allowstheusertounlockthedeviceusingtheirfingerprint.TheTOE(througha separate counter) allows usersup to 5 attemptsto unlock the device viafingerprint before theTOE completely disables thefingerprint sensor. Once the TOE has disabled the fingerprint unlock entirely, it remains disabled until the user enters their password to unlock the device. Note that restarting the phone at any point disables the fingerprint sensor automatically until the user enters a correct password andunlocksthephone,andthereforeToErestartdisruptionsarenotapplicableforbiometric authenticationmechanisms.

#### MOD_BT_V1.0:FIA_BLT_EXT.1:

TheTOErequiresexplicituserauthorizationbeforeitwillpairwitharemoteBluetoothdevice.When pairing with another device, the TOE requires that the user either confirm that a displayed numeric

![](figures/p0085_fig0.png)


<a id="page-86"></a><!-- page:86 -->

passcode matches betweenthe two devices orthat the user enter(or choose)a numeric passcode that bonded)connectionsareformed.

### MOD_BT_V1.0:FIA_BLT_EXT.2:

The TOE does not allow any data transferswith remote devices that have notbeenpaired or authorized by the user of the TOE. All Bluetooth connections require initial approval by the user in the user interface and cannot be done programmatically. Bluetooth pairing (RFCOMM connections) is completed EXchange)through L2CAP (Logical Link Control and Adaptation Protocol) requires the user to explicitly authorizethetransferviaapopupthatwillbedisplayedtotheuser.

#### MOD_BT_V1.0:FIA_BLT_EXT.3:

The TOE rejects duplicate Bluetooth connections by only allowing a single session per paired device.This ensuresthatwhentheTOEreceivesaduplicatesessionattemptwhiletheTOEalreadyhasanactive sessionwith that device,then theToE ignores the duplicate session.

### MOD_BT_V1.0:FIA_BLT_EXT.4:

thispairingmethodwhentheremotehostalsosupportsit.

### MOD_BT_V1.0:FIA_BLT_EXT.6:

TheTOErequiresexplicituserauthorizationbeforegrantingtrusted(paired)remotedevices accessto services associated with theOPP and MAPBluetoothprofiles.

### MOD_BT_V1.0:FIA_BLT_EXT.7:

The ToE requires explicit user authorization before granting untrusted (unpaired) remote devices access toservicesassociatedwithOPPandMAPBluetoothprofiles.

### MOD_MDM_AGENT_V1.0:FIA_ENR_EXT.2:

MDMServer.AllcommunicationsbetweentheMDMServerand theMDMAgentarehandledthrough thepublicserveratthisaddressandthisaddresscannotbechanged.

### MOD_BIO_V1.1:FIA_MBE_EXT.1:

TheToEprovidesamechanismtoenrolluserbiometricsforauthentication.Theenrollmentprocess devices.

## MOD_BIO_V1.1:FIA_MBE_EXT.2: MOD_BIO_V1.1:FIA_MBV_EXT.2:

The TSF determines the quality of a sample before using it to enroll or verify a user. The fingerprint samplequalityisdeterminedusingthreemeasures.WhiletheAndroid15CDDdoesnotspecifyexactly how thequality measure must be performed,Class3providesstrictrequirements in terms of performance,leadingto themeasureshere.

![](figures/p0086_fig0.png)


<a id="page-87"></a><!-- page:87 -->

The first measure is the completeness of the sample.For example,if the finger is offset from the sensor and only half the sensor acquires an image of the fingerprint, this partial print would be considered insufficient quality, as there is not enough data to make a match. This can also be triggered by events likeatoolightortoohardtouchonthesensor(eitherofwhichcancausepartsofthesensortonot sense the minutia of the fingerprint).

Thesecond measureistheclarityofthesample.Clarityisdeterminedprimarilybyhowclearthe whenafingeris dirty,orif thesensorisblocked,willbeconsidered asinsufficientquality.Repeated attemptswithsimilarresultswilltriggerausernotificationthatthesensororfingermaybedirtysothe usercanconsiderremediation(such aswipingthesensoror washingthefinger).

The third measure is a sufficient number of minutia within the sample. If the sample is complete and clear, then it is checked for a sufficient number of minutia to be used. The system looks for a large numberofdatapointsfromwhichtobuildthetemplateforuse.Whilethereisnotaspecificnumber, the check looks not only at the number but the distribution across the sample. For example if 50 points areneededbut40pointsarefound inonlyhalf theimage thiswouldberejected,thedistributionof the minutia would still cause the sample to fail.

Each of these measures is used independently to determine whether the sample has sufficient quality.

These measures are used on any sample that is collected,regardless of the purpose of the sample (enrollmentorverification).

## MOD_BIO_V1.1:FIA_MBV_EXT.1/PBFPS: MOD_BIO_V1.1:FIA_MBV_EXT.1/UDFPS:

MOD_BIO_V1.1:FIA_MBV_EXT.1/USFPS:

The TOE's fingerprint sensor providesFAR and FRR rates as shownin Table 37.The FAR and FRR rates provide a rating as to the protection provided against "live"attacks where-in a live fingerprint is phone provides a FRRof shown in the table below,along with a rounded up (forthe worse) and mapped ratio.Prior to the rounded rate, the FRR meets the requirements for FIA_BMG_EXT in all cases.

Users have up to 5 attempts to unlock the phone using fingerprint before the fingerprint unlock method is disabledfor30seconds.Afterthe 4thunsuccessful roundofunlockattempts(atotalof20fingerprint attempts), the fingerprint sensor is disabled entirely and the user is prompted for their password. The fingerprintunlockremainsdisableduntil theuserenterstheirpassword.

| Device | Sensor Type | False Accept Rate (FAR) | False Reject Rate (FRR) | Imposter Attack Presentation Accept Rate (IAPAR) |
| --- | --- | --- | --- | --- |
| Pixel 9 Pro XL/9 Pro/9/9a | USFPS | 1:50,000 | 2.5% | 7% |
| Pixel8Pro/8/8a | UDFPS | 1:50,000 | 2.5% | 7% |
| PixelTablet | PBFPS | 1:50,000 | 2.5% | 7% |
| Pixel9ProFold/Fold | PBFPS | 1:50,000 | 2.5% | 7% |
| Pixel7 Pro/7/7a | UDFPS | 1:50,000 | 2.5% | 7% |
| Pixel6Pro/6/6a | UDFPS | 1:50,000 | 2.5% | 7% |

![](figures/p0087_fig0.png)


<a id="page-88"></a><!-- page:88 -->

#### MOD_BIO_V1.1:FIA_MBV_EXT.3:

To provide protection against artefacts (beyond just properly matching a live fingerprint correctly), the TOE'sfingerprint sensorprovides anIAPAR rate not exceeding 7%based on abiometric transaction valid attempt atauthentication.

The PAD mechanism, in addition to the normal quality checks of the biometric sample, checks for additionalinformationinthesamplethatcanbeusedtodetermineifthesampleisfromanimposter. The IAPARismeasured as theSpoof Acceptance Rate asshown inthe Android biometric testing requirementshereatMeasuringBiometricUnlockSecurity.

### MOD_WLANC_V1.0:FIA_PAE_EXT.1:

The TOE can join WPA2-802.1X (802.11i) and WPA3-Enterprise wireless networks requiring EAP-TLS communicatewiththe802.1Xauthenticationserver).

### PP_MDF_V3.3:FIA_PMG_EXT.1:

The TOE authenticates the user through a password consisting of basic Latin characters (upper and lower case,numbers, and the special characters noted in the selection(see the selections in section 5 defaults.TheSmartLockfeatureisnotallowedintheevaluatedconfigurationasthisfeature circumvents the requirements for FlA_PMG_EXT.1 and many others.

### PP_MDF_V3.3:FIA_TRT_EXT.1:

Android'sGateKeeperthrottlingisused topreventbrute-forceattacks.Afterauserentersanincorrect password ora failed biometric, GateKeeper APlsreturn a valuein milliseconds(5ooms default) in which the user must wait before another authentication attempt. Any attempts before the defined amount of time has passed will be ignored by GateKeeper. Gatekeeper also keeps a count of the number of failed prevent brute-force attacks of theTOE.

#### PP_MDF_V3.3:FIA_UAU.5:

The TOE,in its evaluated configuration, allows the user to authenticate using either a password or password to unlock the device.The biometric sensors are disabled until the user enters their password for the first time.

Upondevicelockduringnormaluseofthedevice,theuserhasthe abilitytounlockthephoneeither by about in the FIA_TRT_EXT.1 section. The entered password is compared to a value derived as described in the key hierarchy and key table above (FCS_STG_EXT.2 and FCS_CKM_EXT.3, respectively). FIA_MBV_EXT.1describes thebiometricauthenticationprocess and itssecuritymeasures.

fingerprint templates, Smart Lock settings, etc.) and actions (e.g. factory reset) require the user to enter

![](figures/p0088_fig0.png)


<a id="page-89"></a><!-- page:89 -->

authentication is not accepted to permit the referenced functions.

SmartLockmechanisms(on-bodydetection,trustedplaces,trusted devices,and trustedvoice).

#### PP_MDF_V3.3:FIA_UAU.6/CREDENTIAL:

#### PP_MDF_V3.3:FIA_UAU.6/L0CKED:

Additionally theToE requires the user to confirm their currentpassword when accessing the

menu in the TOE's user interface.The TOE can disable Smart Lock through management controls. Only

### PP_MDF_V3.3:FIA_UAU.7:

TheTOE allows theusertoentertheuser'spassword from thelockscreen.TheTOEwill,bydefault, display the mostrecently entered character of the password briefly or until the user enters the next characterinthepassword,atwhichpointtheToEobscuresthecharacterbyreplacingthecharacter withadotsymbol.Further,theTOEprovidesnofeedbackotherthanwhetherthefingerprintunlock attemptsucceededorfailed.

### PP_MDF_V3.3:FIA_UAU_EXT.1:

As described in FCS_STG_EXT.2, the TOE's key hierarchy requires the user's password in order to derive the KEK_* keys in order to decrypt other KEKs and DEKs. Thus, until it has the user's password, the TOE protected data.

#### PP_MDF_V3.3:FIA_UAU_EXT.2:

The TOE, when configured to require a user password, allows a user to perform the actions assigned in FIA_UAU_EXT.2.1(seeselectionsinsection5forFIA_UAU_EXT.2)withoutfirstsuccessfully authenticating. Choosing the input method allows theuser to select between differentkeyboard devices and saves (to the internal Flash) any screen shots or photos taken from the lock screen, and the TOE provides the user no opportunity to name them or change where they are stored.

Whenconfigured,theusercanalsolaunchGoogleAssistanttoinitiatesomefeaturesofthephone. phonerequirestheusertomanuallyunlockthephonebeforetheactioncanbecompleted.

displayedonthelockscreenuntilaftersuccessfullyauthenticating.Additionally,theTOEprovidesthe user the ability to hide the contents of notifications once a password (or any other locking authenticationmethod)isenabled.

### PP_MDF_V3.3:FIA_X509_EXT.1:

The TOE checks the validity of all imported CA certificates by checking for the presence of the basicConstraints extension and that the CA flagis set to TRUE as the TOEimports the certificate. In addition to the check during import, the checks will be done again at use of the CA certificate.

![](figures/p0089_fig0.png)


<a id="page-90"></a><!-- page:90 -->

The TOE's certificate validation algorithm examines each certificate in the path (starting with the peer's certificate)and firstchecksforvalidityofthatcertificate(e.g.,has thecertificateexpired;orif notyet constraintsextensionforaCAcertificate,orthataservercertificatecontainstheServerAuthentication purpose in the extendedKeyUsage field]), then verifies each certificate in the chain (applying the same rules as above, but also ensuring that the Issuer of each certificate matches the Subject in the next rung "up"in the chain and that the chain ends in a self-signed certificate present in either the TOE's trusted anchor database or matches a specified Root CA), and finally the TOE performs revocation checking for allcertificatesinthechain.

For certificatesimported into the TOE(not CA certificates),the checks on the validity of the certificate basicConstraintswill fail.

### MOD_WLANC_V1.0:FIA_X509_EXT.1/WLAN:

In addition to the checks performed as part of PP_MDF_V3.3:FIA_X509_EXT.1, the TOE verifies the extendedKeyUsageServerAuthenticationpurposeduringWPA2/EAP-TLSnegotiation.

## PP_MDF_V3.3:FIA_X509_EXT.2: MOD_WLANC_V1.0:FIA_X509_EXT.2/WLAN: MOD_WLANC_V1.0:FIA_X509_EXT.6:

The TOE uses X.509v3 certificates during EAP-TLS, TLS, and HTTPS.The TOE comes with a built-in set of defaultTrustedCredentials(Android'ssetoftrustedCAcertificates),andwhiletheusercannotremove anyofthebuilt-indefaultCAcertificates,theusercandisableanyofthosecertificatesthroughtheuser interfacesothatcertificatesissuedbydisabledCA'scannotvalidatesuccessfully.Inaddition,auserand an administrator/MDM can import a newtrusted CA certificate into the Trust Anchor Database (the TOE storesthenewCAcertificateintheSecurityKeyStore).

The certificates that will be used to establish EAP-TLS, TLS or HTTPS connections are stored in the key store specified in FCS_STG_EXT.1.

TheTOEdoesnotestablishTLSconnectionsitself(beyondEAP-TLSusedforWPA2/WPA3Wi-Fi connections),butprovidesaseriesofAPlsthatmobileapplicationscanusetocheckthevalidityofa OCSP]).If,duringtheprocessofcertificateverification,theTOEcannotestablishaconnectionwiththe serveractingastheOcSPResponder,theTOEwill notdeemtheserver'scertificateasvalid andwill not establishaTLSconnectionwiththeserver.

Formobileapplications,theapplicationdeveloperwillspecifywhethertheTOEshouldusetheAndroid systemTrusted CAs,useapplication-specified trusted CAs,oracombinationofthetwo.Inthisway,the TOE alwaysknowswhich trusted CAstouse.

The user or administrator explicitly specifies the trusted CA that the TOE will use for EAP-TLS authenticationoftheserver'scertificatewhencreatinganewEAP-TLSconnection.Thecertificatesare all checked at use.

![](figures/p0090_fig0.png)


<a id="page-91"></a><!-- page:91 -->

TheTOE,when actingas aWPA2/WPA3supplicant usesX.509 certificates for EAP-TLS authentication. theWPA2/WPA3networkandbecausetheTOEcannotdeterminetheIPaddressorhostnameofthe server), the TOE will accept the certificate of the server.

#### PP_MDF_V3.3:FIA_X509_EXT.3:

Applications needing compliant revocation checking must utilize the NIAPSEC library. The NIAPSEC library created by the vendor provides the following functions to allow for certificate path validation and revocation checking:

- public boolean isValid(List<Certificate> certs)

- public Boolean isValid(Certificate cert)

Thefirstfunctionallowsforvalidationandrevocationcheckingagainstalistofcertificates,whilethe FIA_x509_EXT.2/WLAN section for a further explanation on how the TOE handles revocation checking.

## 6.5 Security management

### MOD_MDM_AGENT_V1.0:FMT_POL_EXT.2

The TOE only accepts policies which have been signed with the private key of the MDM Server. The file. If the signature of the file is confirmed, the policy is applied and the MDM Server is notified of the is notified of the failure.

### PP_MDF_V3.3:FMT_MOF_EXT.1:

### PP_MDF_V3.3:FMT_SMF.1:

TheTOEprovidesthemanagementfunctionsdescribedinTable16-SecurityManagementFunctionsin section5.Thetableincludesannotationsdescribingtherolesthathaveaccesstoeachserviceandhow to accesstheservice.TheToEenforcesadministrativeconfiguredrestrictionsbyrejectinguser configuration (through the Ui) when attempted. It is worth noting that the TOE's ability to specify applications to only those applications installed by an MDM Agent).

### MOD_BT_V1.0:FMT_SMF_EXT.1/BT:

The TOE provides the management functions described in Table 17-BluetoothSecurity Management Functionsinsection5.TheTOEenforcesadministrativeconfiguredrestrictionsbyrejectinguser configuration (through the Ul) when attempted.

### MOD_WLANC_V1.0:FMT_SMF_EXT.1/WLAN:

TheTOEprovides the managementfunctions described in Table 18-WLANSecurityManagement Functions in section 5. As with Table 16 - Security Management Functions, the table includes annotationsdescribingtherolesthathaveaccesstoeachserviceandhowtoaccesstheservice.TheTOE enforces administrative configured restrictions by rejecting user configuration (through the Ul) when attempted.

## PP_MDF_V3.3:FMT_SMF_EXT.2:

![](figures/p0091_fig0.png)


<a id="page-92"></a><!-- page:92 -->

applications, and remove all device stored Enterprise resource data upon un-enrollment. The ToE offers MDM agents the ability to wipe protected data (effectively wiping the device) at any time. Similarly, the TOE also offers the ability to remove Enterprise applications and a full wipe of managed profile data of set through the MDM and then passed to the MDM agent to apply (and start the action as specified).

#### PP_MDF_V3.3:FMT_SMF_EXT.3:

TheTOEoffersMDMagentsandtheuserthe eachadminapphasbeengranted.

#### MOD_MDM_AGENT_V1.0:FMT_SMF_EXT.4:

During the enrollment process, the TOE will import the MDM Server public key to be used for verifying the policy signature. This is handled automatically as part of the process and not as a separate function. The certificates necessary for connecting to the MDM Server are already present on the device.

The TOE supports the management functions of the PP_MDF_V3.3 as specified in Table 16 - Security Management Functions, Table 17 - Bluetooth Security Management Functions and Table 18 - WLAN SecurityManagementFunctions.TheToEitselfsupportstheenrollmentintoamanagedconfiguration with an MDM Server but does not provide otherself-management capabilities.

#### MOD_MDM_AGENT_V1.0:FMT_UNR_EXT.1:

When the TOE is unenrolled from management via the MDM Server, the TOE will perform remediation actionstothemanagedapplicationsanddataonthedevice.Theusercannotinitiateunenrollment(the user can perform a factory reset, but cannot unenroll from management). The admin can block the (a factory reset).

## 6.6 ProtectionoftheTSF

## PP_MDF_V3.3:FPT_AEX_EXT.1:

The Linux kernel of the TOE's Android operating system provides address space layout randomization base address of any user-space memory mapping. The random function, though not cryptographic, ensuresthatonecannotpredictthevalueofthebits.

### PP_MDF_V3.3:FPT_AEX_EXT.2:

TheTOEutilizesthe6.1Linuxkernel(https://source.android.com/devices/architecture/kernel/modular- kernels#core-kernel-requirements), whose memory management unit (MMu) enforces read, write, and executepermissionsonallpagesofvirtualmemoryandensuresthatwriteandexecutepermissionsare not simultaneously granted on all memory. The Android operating system sets the ARM No eXecute (XN) circuitryenforcestheXNbits.FromAndroid'sdocumentation

(https://source.android.com/devices/tech/security/index.html),Androidsupports'Hardware-basedNo

![](figures/p0092_fig0.png)


<a id="page-93"></a><!-- page:93 -->

ReferenceManualcontainsadditionaldetailsabouttheMMUofARM-basedprocessors: http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.ddi0487a.f/index.html

### PP_MDF_V3.3:FPT_AEX_EXT.3:

addition to taking advantage of hardware-based No eXecute to prevent code execution on the stack and compile option to enable stack overflow protection and Android takes advantage of hardware-based TSFexecutablebinariesandlibraries.

### PP_MDF_V3.3:FPT_AEX_EXT.4:

The TOE protects itself from modification by untrusted subjects using a variety of methods. The first protection employed by the TOE is a Secure Boot process that uses cryptographic signatures to ensure

The TOE protects its REK by limiting access to only trusted applications within the TEE (Trusted Execution Environment).TheTOEkeymanagerincludesaTEEmodulethatutilizestheREKtoprotectallotherkeys in the key hierarchy. All TEE applications are cryptographically signed, and when invoked at runtime (at the behest of an untrusted application), the TEE will only load the trusted application after successfully verifyingitscryptographicsignature.

sensoristiedtotheTEEsuchthatitcannotbeaccesseddirectlyfromAndroidbutcanonlybedone throughthebiometricsoftwareinside theTEE.AllbiometricdataismaintainedwithintheTEEsuchthat Android is only able to know the result of a biometric process (such as enrollment or verification), and not anyofthedata used in thatprocess itself.

Additionally, the TOE's Android operating system provides 'sandboxing' that ensures that each thirdparty mobile application executes with the file permissions of a unique Linux user ID, in a different and cannot accessthe memory space or files of other applications(notwithstanding access between applicationswith a common application developer).

While the TOE supportsUSSD and MMl codes,they are only available once the userhas authenticated to theTOE through the dialer.Attemptingto access these codes through the emergency dialer will be rejectedasanon-emergencynumber.

The TOE, in its evaluated configuration has its bootloader in the locked state. This prevents a user from installing a new software image via another method than Google's proscribed OTA methods. The TOE allows anoperator to download and install an OTA updatethroughthe systemsettings

OTAupdatefromAndroid'srecoverymode.Inbothcases,theTOEwillverifythedigitalsignatureofthe newOTAbeforeapplyingthenewfirmware.

For the first install of the Common Criteria compliant build,the administrator must unlock the device's bootloaderviathefastbootinterface,"sideload"thecorrectbuild,rebootthephonebacktothe fastboot interface, re-lock the bootloader, and finally start the phone normally. For both the locking and

![](figures/p0093_fig0.png)


<a id="page-94"></a><!-- page:94 -->

unlocking of the bootloader, the device is factory reset as part of the process.This prevents an attacker from modifying or switching the image running on the device to allow access to sensitive data. After this first install of the official build,further updates can be done via normal OTA updates.

### PP_MDF_V3.3:FPT_AEX_EXT.5:

TheTOEmodelsprovideKernelAddressSpaceLayoutRandomization(KASLR)asahardeningfeature to randomizethelocationofkerneldatastructuresateachboot,includingthecorekernelasarandom kernel modules at a random virtual address in the vmalloc area,and mapping system memory at a random virtual address in thelinear area.The entropy used to dictate the randomization is based on the hardware present within the phone.For ARM devices, such as the TOE,13-25 bits of entropy are generated on boot from the DRBG in the Application Processor, from which the starting memory addressisgenerated.

### PP_MDF_V3.3:FPT_BBD_EXT.1:

The TOE's hardware and software architecture ensures separation of the application processor (AP) from the baseband or communications processor(CP) through internal controls of the TOE's SoC, which contains both the AP and the CP.The AP restricts hardware access control through a protection unit that restrictssoftwareaccessfromthebasebandprocessorthroughadedicated'modeminterface'.The protectionunitcombinesthefunctionalityoftheMemoryProtectionUnit(MPU),theRegister ProtectionUnit(RPU),and theAddressProtectionUnit(APU)intoasinglefunctionthatconditionally grants access by a masterto a software defined area of memory,to registers, orto a pre-decoded address region, respectively. The modem interface provides a set of APls (grouped into five categories) toenableahigh-levelOstosendmessagestoaservicedefinedonthemodem/basebandprocessor.The combinationofhardwareandsoftwarerestrictionsensuresthattheToE'sAPpreventssoftware

#### MOD_BIO_V1.1:FPT_BDP_EXT.1:

The complete biometric authentication process happens inside the TEE (including image capture, all whilethesensorsareaccessiblefromwithinAndroid.TheTEEhandlescallsforauthenticationmade from Android with only the success or failure of the match provided back to Android (and when service to check the enrolled templates for a match to the captured image.

### PP_MDF_V3.3:FPT_JTA_EXT.1:

The TOE prevents access to its processor'sJTAG interface by requiring use of a signing key to number (which is different for each mobile device) that has been signed by Google's private key can be used to access a device's JTAG interface.The Google private key corresponds to the Google RSA 2048-bit public key (a SHA-256 hash of which is fused into the TOE's application processor).

### PP_MDF_V3.3&MOD_BIO_V1.1:FPT_KST_EXT.1:

removed),allkeysandbiometricdatastoredintheinternalFlasharewrappedwithaKEK.Pleaserefer

![](figures/p0094_fig0.png)


<a id="page-95"></a><!-- page:95 -->

to section 6.2 of the TSS for further information (including the KEK used) regarding the encryption of keys stored in the internal Flash.As the TOE encrypts all keys stored in Flash, upon boot-up, the TOE

### PP_MDF_V3.3&MOD_BIO_V1.1:FPT_KST_EXT.2:

The TOE itself (i.e., the mobile device) comprises a cryptographic module that utilizes cryptographic the following system-level executables that utilize KEKs: vold, wpa_supplicant, and the Android Key Store.

- 1.voldandapplicationprocessorhardwareprovidesData-At-Restencryptionoftheuserdata

- wpa_supplicantprovidesWPA2/WPA3services

- 3.the Android Key Store application provides key generation, storage, deletion services to mobile applicationsandtouserthroughtheUi

TSF software(the system-level executables)protects those plaintext DEKvaluesin memory both by not FCS_CKM_EXT.4). Note that the TOE does not use the biometric template to encrypt/protect key material(andinsteadonlyreliesupontheuser'spassword).

The TOE also ensures that biometric data used for enrolling and authenticating users can not be The calling program only receives a notice of success of failure about the process.

### PP_MDF_V3.3:FPT_KST_EXT.3:

Android Key Store) as the TOE chains or directly encrypts all KEKs to the REK.

Furthermore, the components of the device are designed to prevent transmission of key material Wi-Fi driver) must have the necessary precursor(s), whether that be a password from the user or file access to key in Flash (for example the encrypted AES key used for encryption of the Flash data the system-level library to obtain the plaintext key value. The system library in turn requests decryption from a component executing inside the trusted execution environment and then directly returns the plaintext key value (assuming that it can successfully decrypt the requested key, as confirmed by the CCM/GCM verification) to the calling system component. That system component will then utilize that component receives the plaintext key value directly from the system library.

For a user's mobile applications, those applications do not have any access to any system-level

![](figures/p0095_fig0.png)


<a id="page-96"></a><!-- page:96 -->

Upon requesting access to a key,the mobile application receives the plaintextkey value back from the system library through the Android APl. Mobile applications do not have access to the memory space of key value to then log or transmit the value off the device.

### PP_MDF_V3.3:FPT_NOT_EXT.1:

When theTOEencountersacriticalfailure(eitheraself-testfailure orTOEsoftwareintegrityverification failure), the TOE attempts to reboot.If the failure persists between boots, the user may attempt to boot totherecoverymode/kerneltowipedataandperformafactoryresetinordertorecoverthedevice.

#### MOD_BIO_V1.1:FPT_PBT_EXT.1:

The TOE requires the user to enter their password to enroll, re-enroll or unenroll any biometric templates.When the user attemptsbiometric authentication to the TOE,the biometric sensor takes an compares the captured image to all the stored templates on the device to determine if there is a match.

#### PP_MDF_V3.3:FPT_STM.1:

The TOE requires time for the Package Manager(which installs and verifies APK signatures and certificates), image verifier, wpa_supplicant, and Android Key Store applications. These TOE components timeasmobileapplicationsneedtheAndroid'SET_TiME'permissiontodoso.Likewise,onlyaprocess with root privilegescan directlymodify the system time using system-level APls.Further,this stored time is used bothforthe time/date tags in audit logs and is used to trackinactivity timeouts that force theTOEinto alocked state.

Bydefault,theTOEusestheCellularCarriertime(obtained throughtheCarrier'snetworktimeserver) asthetrustedtimesource.Theadmincandecidetonotusecellulartimeasthetrustedsourcebut theusersetthedateand time throughtheToE'suserinterfaceanduse theinternal clocktomaintain a local (as opposed to externally checked) trusted time.

### PP_MDF_V3.3:FPT_TST_EXT.1:

The TOE automatically performs known answer power on self-tests (POsT) on its cryptographic algorithmstoensurethattheyarefunctioningcorrectly.Eachcomponentprovidingcryptography Should any of the tests fail, the TOE displays an error message stating "Boot Failure" and halts the boot process, displays an error to the screen, and forces a reboot of the device.

| Algorithm | Implemented in | Description |
| --- | --- | --- |
| AESencryption/decryption | BoringSSL Kernel Storage Application Processor Titan chip | Comparisonofknownanswertocalculatedvalue |
| ECDHkeyagreement | BoringSSL | Comparisonofknownanswertocalculatedvalue |

![](figures/p0096_fig0.png)


<a id="page-97"></a><!-- page:97 -->

| Algorithm | Implemented in | Description |
| --- | --- | --- |
| DRBGrandombitgeneration | BoringSSL ApplicationProcessor Titan chip | Comparisonofknownanswertocalculatedvalue |
| ECDSAsign/verify | BoringSSL | Comparisonofknownanswertocalculatedvalue |
| HMAC-SHA | BoringSSL Kernel Storage ApplicationProcessor Titan chip | Comparisonofknownanswertocalculatedvalue |
| RSA sign/verify | BoringSSL | Comparisonofknownanswertocalculatedvalue |
| SHA hashing | BoringSSL Kernel Storage ApplicationProcessor Titan chip | Comparisonofknown answerto calculatedvalue |

## PP_MDF_V3.3:FPT_TST_EXT.2/PREKERNEL: PP_MDF_V3.3:FPT_TST_EXT.2/POSTKERNEL:

### MOD_WLANC_V1.0:FPT_TST_EXT.3/WLAN:

The TOE ensures a secure boot process in which the TOEverifies the digital signature of the bootloader software for the Application Processor(using a public key whose hash resides in the processor's internal fuses) before transferring control. The bootloader, in turn, verifies the signature of the Linux kernel it loads.This series ofchecks occurfor all boot modes(normal,recovery and fastboot).The recovery and fastbootmodesutilizethesame alternativebootmodebutexposedifferentsoftwaretotheuseronce the boot is complete.

For any boot mode, the TOE performs checking of the entire /system and /vendor partitions through use of Android's dm-verity mechanism (and while the TOE will still operate, it will log any blocks/executables that have been modified). Some limited failures (changes under a block size, depending on the location ofthefailure)canbeautomaticallyself-correctedaspartofthecheckprocess.

dm-verity is a hash table of the block device used forstorage (in this casethe/system and/vendor partitions) where every 4k block has a SHA256.These hashes are then concatenated and every 4k of thathashisagainhashed.Thisisrepeateduntila4kroothashisgenerated(thisisnormally4total kernel. TheWi-Fi components are included in the /system partition and are verified as part of the dmveritycheckofthatpartitionaspartoftheplatformchecks.

### PP_MDF_V3.3:FPT_TUD_EXT.1:

The TOE's user interface provides a method to query the current version of the TOE software/firmware (Androidversion,basebandversion,kernelversion,buildnumber,andsoftwareversion)andhardware (model and version).Additionally,the TOE provides users the ability to review the currently installed apps (including 3rd party 'built-in' applications) and their version.

#### PP_MDF_V3.3:FPT_TUD_EXT.2:

updates) using a public key chaining ultimately to the Root Public Key, a hardware protected key whose

![](figures/p0097_fig0.png)


<a id="page-98"></a><!-- page:98 -->

willfailandtheupdatewillnotbeinstalled.

### PP_MDF_V3.3:FPT_TUD_EXT.3:

The Android OS on the TOE requires that all applications bear a valid signature before Android will install the application.

Additionally, Android allows updates through Google Play updates, including both APK and APEX files. Bothfile types use Android APK signature format and the TOE verifies the accompanying signature prior certificate).APEx files are used to update low level moduleswithin Android that are not traditional applications and as such are not easily able to be updated using a traditional APK. These files both follow thesameformat,structureandsignaturerequirements.

## PP_MDF_V3.3:FPT_TUD_EXT.6:

TheTOEmaintainsamonotonicanti-rollbackcounterusedtosetaminimumversionfortheTOE software.Before a new update can be installed, the version of the new software is compared to the counterversion.Theupdateisallowedonlyiftheversionofthenewsoftwareisequalorgreaterthan thecounter.APExfiles,whichupdatetheTOEsoftwarealsofollowtheanti-rollbackcounterofthe device preventing downgrades.

## 6.7 TOE access

### PP_MDF_V3.3:FTA_SSL_EXT.1:

The TOE transitions to its locked state either immediately after a User initiates a lock by pressing the transition,theTOEwilldisplayalockscreen(theKeyGuardlockscreen)toobscuretheprevious contents and playa"lock sound"toindicate thephone's transition;however,theToE's lockscreen still displaysemail notifications,calendarappointments,userconfigured widgets,textmessagenotifications, the time, date, call notifications,battery life, signal strength,and carrier network.But without authenticatingfirst,ausercannotperformanyrelatedactionsbaseduponthesenotifications(they Timing of Authentication (PP_MDF_V3.3:FIA_UAU_EXT.2).

The administratorcanalsoforce thedeviceintothelocked statethroughtheuseofanMDM.

Note that during power up, the TOE presents the user with an unlock screen stating"unlock for all features and data".Whileatthisscreen,theTOEhas alreadydecrypted DeviceEncrypted(DE)files can only access a subset of device functionality before authenticating (e.g. the user can making an emergency call, receiveincoming calls,receiving alarms,and any other"direct boot"functionality).After the user enters their password, the TOE decrypts the user's CE files within the user data partition and the user has unlocked thefull functionality of the phone.After this initial authentication,upon (re)locking the phone, the TOE presents the user with the previously mentioned KeyGuard lock screen. While locked, the actions described in FlA_UAU_EXT.2.1 are available for the user to utilize.

![](figures/p0098_fig0.png)


<a id="page-99"></a><!-- page:99 -->

### PP_MDF_V3.3:FTA_TAB.1:

The TOE can be configured to display a user-specified message on the Lock screen, and additionally an administratorcanalsosetaLockscreenmessageusinganMDM.

#### MOD_WLANC_V1.0:FTA_WSE_EXT.1:

The TOE allows an administrator to specify (through the use of an MDM) a list of wireless networks (SSIDs) to which the user may direct the TOE to connect to, the security type, authentication protocol, and theclientcredentialstobeusedforauthentication.WhennotenrolledwithanMDM,theTOE allowstheusertocontroltowhichwirelessnetworkstheToEshouldconnect,butdoesnotprovidean explicit listofsuchnetworks,rathertheuser mayscanfor availablewirelessnetwork(or directlyentera specific wireless network), and then connect.Once a user has connected to a wireless network,the TOE willautomaticallyreconnecttothatnetworkwheninrangeandtheuserhasenabledtheToE'sWi-Fi radio.

## 6.8 Trusted path/channels

## MOD_BT_V1.0:FTP_BLT_EXT.1: MOD_BT_V1.0:FTP_BLT_EXT.3/BR: MOD_BT_V1.0:FTP_BLT_EXT.3/LE:

set atthepairing(therequesttochangethesizewillberejected,and theconnectionterminated if this admin cannot configurekey sizes.

#### MOD_BT_V1.0:FTP_BLT_EXT.2:

encryption.

### PP_MDF_V3.3:FTP_ITC_EXT.1:

The TOE provides secured (encrypted and mutually authenticated) communication channels between itself and other trusted IT products through the use of TLS and HTTPS. The TOE provides mobile applications and MDM agent applications access to HTTPS and TLS via published APIs, thus facilitating administrative communication and configured enterprise connections. These APls are accessible to any application that needs anencryptedend-to-end trustedchannel.

TheTOE alsousesTLSconnectionsto download OTA updatesforthe device.

### MOD_WLANC_V1.0:FTP_ITC.1/WLAN:

The TOE provides secured(encrypted and mutually authenticated) communication channels between itself and other trusted ITproducts through the use ofIEEE802.11-2012,802.1X,and EAP-TLS.The TOE permits itself and applications to initiate communicate via the trusted channel, and the TOE initiates communicationsviatheWPA2/WPA3(IEEE802.11-2012,802.1XwithEAP-TLS)trustedchannelfor connectiontoawirelessaccesspoint.

## MOD_MDM_AGENT_V1.0:FTP_ITC_EXT.1(2): MOD_MDM_AGENT_V1.0:FTP_TRP.1(2):

TheTSFusesHTTPSconnectionsforbothenrollmentwiththeMDMServeraswellasforthe communication channel for normal operations.

![](figures/p0099_fig0.png)


<a id="page-100"></a><!-- page:100 -->

## 6.9 Live Cycle

### PP_MDF_V3.3:ALC_TSU_EXT.1:

Google supports a bug filing system for the Android OS outlined here:

https://source.android.com/setup/contribute/report-bugs. This allows developers or users to search for, file, and vote on bugs that need to be fixed. This helps to ensure that all bugs that affect large numbers their bug to Android's website. As such, the user of the device needs to establish a trusted channel web TLS connection from the TOE, then visiting the above web portal to submit the report.

Google also commitstopushingout monthlysecurity updatesforthe Android operating system (including the Java layer and kernel, not including applications). Google provides security updates for at leastthreeyearsfromthedevicelaunch.Thelatestinformationaboutthiscanbefound at https://support.google.com/nexus/answer/4457705(for smartphones) and https://support.g0ogle.com/g0oglepixeltablet/answer/13399216 (for tablets), summarized in Table 39.

| Device | Android updates to | Security patched to |
| --- | --- | --- |
| Pixel9ProXL/9 Pro/9/9ProFold/9a | Aug 2031 | Aug 2031 |
| Pixel 8a | May 2031 | May 2031 |
| Pixel 8 Pro/8 | Oct2030 | Oct2030 |
| Pixel Tablet | Jun 2026 | Jun2028 |
| Pixel Fold | Jun2028 | Jun2028 |
| Pixel 7 Pro/7 | Oct2027 | Oct2027 |
| Pixel 7a | May 2028 | May 2028 |
| Pixel 6 Pro/6 | Oct2026 | Oct2026 |
| Pixel 6a | Jul2027 | Jul2027 |

These systematic updates are designed to address the highest issue problems as quickly as possible and allows Google to ensure their Pixel products remain as safe as possible and any issues are addressed promptly. Google posts Android Security Bulletins with each release showing the patches that are included https://source.android.com/docs/security/bulletin.

for resolving an issue depends on the severity, and can be as rapid as a few days before the update can be deployed for high priority cases. Google maintains a security blog (https://androiddevelopers.googleblog.com/)todisseminateinformationdirectlytothepublic.

![](figures/p0100_fig0.png)

