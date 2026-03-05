---
source: st_samsung/st_samsung.pdf
total_pages: 97
generated: 2026-03-05
---

<a id="page-1"></a><!-- page:1 -->

## Samsung Electronics Co., Ltd. Samsung Galaxy Devices on Android 15 - Spring Security Target

Version: 0.4 07/01/2025

Prepared for:

![](figures/p0001_fig0.png)

Samsung Electronics Co., Ltd.

416 Maetan-3dong, Yeongtong-gu, Suwon-si, Gyeonggi-do, 443-742 Korea

Prepared By:

![](figures/p0001_fig1.png)

www.gossamersec.com


<a id="page-2"></a><!-- page:2 -->

## Table of Contents

- [**1 SecurityTarget Introduction 4**](#page-1) — p.1
- [**1.1**](#page-1) — p.1
- [**1.2**](#page-1) — p.1
- [**1.3**](#page-1) — p.1
- [**1.4**](#page-1) — p.1
  - [1.4.1](#page-1) — p.1
  - [1.4.2](#page-1) — p.1
- [**1 SecurityTarget Introduction 4**](#page-1) — p.1
- [**2.1**](#page-2) — p.2
- [**3 Security Objectives**](#page-3) — p.3
  - [3.1 Security Objectives for the Operational Environment](#page-3) — p.3
- [**4 Extended ComponentsDefinition**](#page-4) — p.4
- [**5 Security Requirements**](#page-5) — p.5
  - [5.1 TOE SecurityFunctional Requirements](#page-5) — p.5
    - [5.1.1 Security Audit(FAU)](#page-5) — p.5
    - [5.1.2 Cryptographic Support (FCS)](#page-5) — p.5
    - [5.1.3 User Data Protection (FDP)](#page-5) — p.5
    - [5.1.4 Identification and Authentication (FIA)](#page-5) — p.5
    - [5.1.5 Security Management (FMT)](#page-5) — p.5
    - [5.1.6 Protection of the TSF (FPT)](#page-5) — p.5
    - [5.1.7 TOE Access (FTA)](#page-5) — p.5
    - [5.1.8 Trusted Path/Channels (FTP)](#page-5) — p.5
  - [5.2 TOESecurityAssuranceRequirements](#page-5) — p.5
    - [5.2.2 Guidance Documents (AGD)](#page-5) — p.5
    - [5.2.3 Life-cycle Support (ALC)](#page-5) — p.5
    - [5.2.4 Tests (ATE)](#page-5) — p.5
    - [5.2.5 Vulnerability Assessment (AVA)](#page-5) — p.5
- [**6 TOE Summary Specification**](#page-6) — p.6
- [**6.1**](#page-6) — p.6
- [**Security Target Reference**](#page-6) — p.6
- [**TOE Reference**](#page-6) — p.6
- [**TOE Overview**](#page-6) — p.6
- [**TOE Description**](#page-6) — p.6
- [**TOE Architecture**](#page-12) — p.12
- [**TOE Documentation**](#page-14) — p.14
- [**Conformance Claims**](#page-15) — p.15
- [**Conformance Claims**](#page-15) — p.15
- [**Conformance Rationale**](#page-16) — p.16
- [**3 Security Objectives**](#page-17) — p.17
  - [3.1 Security Objectives for the Operational Environment](#page-17) — p.17
- [**4 Extended ComponentsDefinition**](#page-18) — p.18
- [**5 Security Requirements**](#page-21) — p.21
  - [5.1 TOE SecurityFunctional Requirements](#page-21) — p.21
    - [5.1.1 Security Audit(FAU)](#page-24) — p.24
    - [5.1.2 Cryptographic Support (FCS)](#page-25) — p.25
    - [5.1.3 User Data Protection (FDP)](#page-35) — p.35
    - [5.1.4 Identification and Authentication (FIA)](#page-38) — p.38
    - [5.1.5 Security Management (FMT)](#page-44) — p.44
    - [5.1.6 Protection of the TSF (FPT)](#page-52) — p.52
    - [5.1.7 TOE Access (FTA)](#page-55) — p.55
    - [5.1.8 Trusted Path/Channels (FTP)](#page-56) — p.56
  - [5.2 TOESecurityAssuranceRequirements](#page-57) — p.57
- [**Development (ADV)**](#page-57) — p.57
    - [5.2.2 Guidance Documents (AGD)](#page-58) — p.58
    - [5.2.3 Life-cycle Support (ALC)](#page-59) — p.59
    - [5.2.4 Tests (ATE)](#page-60) — p.60
    - [5.2.5 Vulnerability Assessment (AVA)](#page-60) — p.60
- [**6 TOE Summary Specification**](#page-61) — p.61
- [**6.1**](#page-61) — p.61
- [**Cryptographic Support**](#page-63) — p.63
- [**User Data Protection**](#page-77) — p.77
- [**Identification and Authentication**](#page-82) — p.82
- [**Security Management**](#page-88) — p.88
- [**Protection of theTSF**](#page-89) — p.89
- [**TOE Access**](#page-94) — p.94
- [**TrustedPath/Channels**](#page-95) — p.95
- [**WorkProfileFunctionality**](#page-95) — p.95

![](figures/p0002_fig0.png)


<a id="page-3"></a><!-- page:3 -->

## List of Tables

Table 1- Glossary.

Table2-EvaluatedDevices

Table 3- Equivalent Devices..

Table 4- Carrier Models....

Table 5-Technical Decisions

Table6-ExtendedSFRsandSARs

Table 7-TOE Security Functional Requirements.

Table 8-Security Management Functions ...

Table 9-Bluetooth Security Management Functions

Table 10 -WLAN Security Management Functions

Table 11 - VPN Security Management Functions ..

Table 12-Audit Events ...

Table13-BluetoothAudit Events

Table14-WLANClientAuditEvents

Table 15- Asymmetric Key Generation per Module

Table16-W-FiAllianceCertificates

Table 17-Salt Creation..

Table 18- BoringSSL Cryptographic Algorithms

Table 19 - Samsung Crypto Extension Cryptographic Algorithms

Table20-KernelVersions

Table 21 - Samsung Kernel Cryptographic Algorithms

Table 22-TEE Environments ..

Table 23 - SCrypto TEE Cryptographic Algorithms...

Table24-HardwareComponents.

Table 25 - Storage Hardware Algorithms

Table26-Wi-Fi HardwareComponents.

Table 27-Wi-Fi ChipAlgorithms ..

Table 28-Mutable Key Storage Components

Table 29 - Mutable Key Storage Cryptographic Algorithms.

Table 30 - SoC Cryptographic Algorithms ...

Table 31 - Key Management Matrix ...

Table 32 - Access Control Categories...

Table33-Devicebiometric sensor..

Table34-Allowed LockScreenAuthenticationMethods.

Table35-SecureBootPublicKeys....

Table 36- Power-up Cryptographic Algorithm Self-Tests.

![](figures/p0003_fig0.png)

9

.12

.16

20

24

.50

.50

51

.51

.62

.62

.62

..63

.65

.67

68

.68

.68

.69

.69

.69

.70

.70

71

.71

.72

.72

72

.76

.79

84

..86

..90

93


<a id="page-4"></a><!-- page:4 -->

## 1 Security Target Introduction

conventions, ST conformance claims, and the ST organization. The TOE consists of the Samsung Galaxy Devices on Android 15 - Spring provided by Samsung Electronics Co., Ltd. The TOE is being evaluated as a Mobile Device.

The Security Target contains thefollowing additional sections:

- Conformance Claims (Section 2)

- Security Objectives (Section 3)

- Extended Components Definition (Section 4)

- SecurityRequirements(Section5)

- TOESummarySpecification (Section 6)

## Acronyms and Terminology

AA Assurance Activity BAF Biometric Authentication Factor CC Common Criteria CCEVS CommonCriteriaEvaluationandValidationScheme EAR Entropy Analysis Report FBE File-based Encryption GUI Graphical User Interface MDM MobileDeviceManagement NFC NearFieldCommunication PAD PresentationAttackDetection PAI Presentation Attack Instrument PCL ProductCompliantList PP Protection Profile REK Root Encryption Key SAR Security Assurance Requirement SFR Security Functional Requirement SOC System on Chip SOF Strength of Function ST Security Target TEE Trusted Execution Environment(TrustZone) TOE Target of Evaluation

## SAMSUNG


<a id="page-5"></a><!-- page:5 -->

> [!NOTE]
> TSF TOESecurityFunctionality
> U.S. UnitedStates
> VR Validation Report

## Glossary

| DeviceLockScreen AndroidLockScreen | TheDeviceLockScreen is theAndroid Oslockscreen. |
| --- | --- |
| File-Based Encryption (FBE) | FBEallowedfilestobeencryptedwithdifferentkeysandunlockedindividuallybased ondifferentauthentication/accesscontrols.Thisisimplemented aspartoftheext4 orf2fsfilesystem(usingfscrypt). |
| Firmware Over-the-air (FOTA) | FirmwareOver-the-airis a termfortheprocessofupdatingthefirmware(operating system and services) onthe device via a wireless connection as opposed to a wired (i.e. USB) connection. |
| PersonalProfile | ThepersonalprofileisthecommonAndroid useronthedevice,suchaswhenthe deviceisfirst setup.Whilethe nameimplies this spaceisforthe end user and not the Enterprise,this canbeconfigured asneeded bytheMDM.Thisisincontrastto a workprofile. |
| WorkProfile | TheworkprofileisasecondprofileonadevicecreatedspecificallybytheMDMand used tosegmententerprisedatafromwhatmaybepersonal data.Theworkprofile maintainsseparateauthenticationtoaccessanyappsordatastoredwithin. |

## Conventions

Thefollowingconventionshavebeenappliedinthisdocument:

- SecurityFunctional Requirements-Part 2 of theCC defines the approved set of operations that maybeapplied tofunctionalrequirements:iteration,assignment,selection,andrefinement.

- oIteration:allowsa componenttobe used more than oncewith varyingoperations.In the ST, iterationisindicatedbyaparentheticalnumberplacedattheendofthecomponent.For exampleFDP_ACC.1(1)and FDP_ACC.1(2)indicate that theSTincludestwoiterations ofthe FDP_AcC.1 requirement.Alternately,a usually descriptive textual extension may be added after a slash (/) character toidentify a specific iteration.For example, iterations of a requirementsuchasFCS_COP.1mightbeidentifiedasFCS_COP.1/HASH and FCS_COP.1/CRYPT.

- Assignment:allows the specification of anidentified parameter.Assignments areindicated usingbold and are surrounded bybrackets(e.g.,[assignment]).Notethatan assignment within a selection would be identified in italics and with embedded bold brackets (e.g., [[selected-assignment]]).

- Selection:allowsthespecificationofoneormoreelementsfromalist.Selectionsare indicated using bold italics and are surrounded by brackets (e.g., [selection]).

- Refinement:allowstheadditionofdetails.Refinements areindicatedusingbold,for additions, and strike-through, for deletions (e.g., "... all objects .." or ".. some big things ..").

- Other sections of the ST-Other sections of the ST use bolding to highlight text of special interest,suchascaptions.

![](figures/p0005_fig0.png)


<a id="page-6"></a><!-- page:6 -->

## 1.1 SecurityTargetReference

> [!NOTE]
> STVersion-Version 0.4
> STDate-07/01/2025
> Proprietary Documentation (sections with additional information are marked with KMD in the section title)
> KMD Title - Samsung Electronics Co., Ltd. Samsung Galaxy Devices on Android 15 -Spring Key Management Description
> KMDVersion-Version0.4
> KMDDate-07/01/2025

## 1.2 TOE Reference

> [!NOTE]
> TOE Identification -Samsung Galaxy Devices on Android 15- Spring
> TOE Developer - Samsung Electronics Co., Ltd.
> Evaluation Sponsor-Samsung Electronics Co., Ltd.

## 1.3 TOE Overview

The Target of Evaluation (TOE) are the Samsung Galaxy Devices on Android 15 -Spring.

## 1.4 TOE Description

TheTOEisamobiledevicebasedonAndroid15withabuilt-inIPsecVPNclientandmodificationsmade to increase the level of security provided to end users and enterprises. The TOE is intended for use as

The TOE includes a Common Criteria mode (or "CC mode") that an administrator can invoke using an MDM. The TOE must meet the following prerequisites in order for an administrator to transition the TOE to and remain in the CC configuration.

- Require a boot and device lock password (swipe, PlN, pattern, accessibility (direction), screen locks are not allowed). Acceptable biometrics are fingerprint for each device.

- The maximum password failure retry policy should be less than orequal to30.

- A screen lock password required to decrypt data on boot.

- Security and audit logging must be enabled.

- External storagemustbeencrypted.

- When CC mode has been enabled, the TOE behaves as follows:

- TheTOEsets the systemwide Android CCmodepropertytobe enabled.

- The TOE prevents loading of custom firmware/kernels and requires all updates occur through FOTA.

- 0The TOE utilizes ACVP/CAVP approved cryptographic ciphers for TLS.

## SAMSUNG


<a id="page-7"></a><!-- page:7 -->

![](figures/p0007_fig0.png)

The TOE includes the ability to create separate profiles part of the Knox Platform.A profile provides a way to segment applications and data into two separate areas on the device, such as a personal area and a work area, each with its own separate apps, data and security policies.For this effort, the TOE was evaluated both without and with profiles created. Thus, the evaluation includes several Knox-specific claims that apply when these profiles are created. The TOE also requires loaded applications must be implemented utilizingtheNlAPSEClibrary.

There are different models of the TOE,theSamsung Galaxy Devices on Android 15, and these models differ in their internal components (as described in the table below). All devices are A64 architecture.

The model numbers of the mobile devices used during evaluation testing are as follows:

| Device Name | Chipset Vendor | SoC | Arch | Kernel | Build Number |
| --- | --- | --- | --- | --- | --- |
| GalaxyS25 Ultra 5G | Qualcomm | Snapdragon 8 Elite (SM8750) | ARMv8 | 6.6 | UP1A.231005.007 |
| GalaxyS24Ultra 5G | Qualcomm | Snapdragon8 Gen 3 | ARMv8 | 6.1 | UP1A.231005.007 |
| Galaxy S24 5G | Samsung | Exynos 2400 | ARMv8 | 6.1 | UP1A.231005.007 |
| Galaxy S23 Ultra 5G | Qualcomm | Snapdragon8 Gen 2 MobilePlatform | ARMv8 | 5.15 | UP1A.231005.007 |
| Galaxy S22 Ultra 5G | Samsung | Exynos 2200 | ARMv8 | 5.10 | UP1A.231005.007 |
| Galaxy S22 5G | Qualcomm | Snapdragon8 Gen 1 MobilePlatform | ARMv8 | 5.10 | UP1A.231005.007 |
| Galaxy S21 Ultra 5G | Samsung | Exynos 2100 | ARMv8 | 5.4 | UP1A.231005.007 |
| Galaxy S21 Ultra 5G | Qualcomm | Snapdragon 888 | ARMv8 | 5.4 | UP1A.231005.007 |
| Galaxy xCover6 Pro | Qualcomm | Snapdragon 778G | ARMv8 | 5.4 | UP1A.231005.007 |
| Galaxy Tab Active5Pro | Qualcomm | Snapdragon 7s Gen 3 | ARMv8 | 6.1 | UP1A.231005.007 |
| Galaxy Tab Active5 | Samsung | Exynos 1380 | ARMv8 | 5.15 | UP1A.231005.007 |
| GalaxyA365G | Samsung | Snapdragon 6 Gen 3 | ARMv8 | 6.6 | UP1A.231005.007 |
| GalaxyA565G | Samsung | Exynos 1580 (S5E8855) | ARMv8 | 6.6 | UP1A.231005.007 |


<a id="page-8"></a><!-- page:8 -->

Inadditiontotheevaluateddevices,Error!Referencesourcenotfound.areclaimedasequivalentwitha noteaboutthedifferencesbetweentheevaluateddevice(firstcolumn)andtheequivalentmodels (noted in the third column with the differences in the fourth column). Equivalence in this table is determinedbytheuseofidenticalprocessors,kernelandbuildnumber,and isnotmadeacross processor types. If a device may be released with different processors around the world, a version of the device with each processor will be tested, and equivalence will be claimed specificallyto similar devices utilizing the same processor.

| EvaluatedDevice | SoC | Equivalent Devices | Differences |
| --- | --- | --- | --- |
| GalaxyS25Ultra5G | Snapdragon8 Elite | Galaxy S25+ 5G | S25Ultra>S25+>S25 in terms of display size |
| GalaxyS25Ultra5G | Snapdragon8 Elite | GalaxyS255G |  |
| Galaxy S24 Ultra 5G | Snapdragon8Gen3 | Galaxy S24+ 5G | S24 Ultra > S24+ > S24 in terms of display size |
| Galaxy S24 Ultra 5G | Snapdragon8Gen3 | GalaxyS245G |  |
| Galaxy S24 Ultra 5G | Snapdragon8Gen3 | GalaxyZ Fold65G | Z Fold6&ZFoldSE&ZFlip6havepowerbutton fingerprint sensor |
| Galaxy S24 Ultra 5G | Snapdragon8Gen3 | Galaxy Z Fold SE |  |
| Galaxy S24 Ultra 5G | Snapdragon8Gen3 | Galaxy Z Flip6 5G |  |
| GalaxyS245G | Exynos 2300 | GalaxyS24+5G | S24 Ultra >S24+>S24 in terms of display size |
| Galaxy S23 UItra 5G | Snapdragon8Gen 2 | Galaxy S23+ 5G | S23Ultra>S23+>S23intermsofdisplay size |
| Galaxy S23 UItra 5G | Snapdragon8Gen 2 | Galaxy S235G |  |
| Galaxy S23 UItra 5G | Snapdragon8Gen 2 | Galaxy Z Fold55G | ZFold55G&ZFlip55Ghavepowerbuttonfingerprint sensor |
| Galaxy S23 UItra 5G | Snapdragon8Gen 2 | Galaxy Z Flip55G |  |
| Galaxy S23 UItra 5G | Snapdragon8Gen 2 | Galaxy TabS9 Ultra | TabS9devicesaretablets(novoicecalling)withSPen |
| Galaxy S23 UItra 5G | Snapdragon8Gen 2 | Galaxy Tab S9+ | TabS9Ultra>TabS9+>TabS9intermsofdisplaysize |
| Galaxy S23 UItra 5G | Snapdragon8Gen 2 | Galaxy Tab S9 | Tab S9 Ultra& Tab S9+have under screen image fingerprint sensor TabS9haspowerbuttonfingerprint sensor |
| GalaxyS22 Ultra5G | Exynos 2200 | Galaxy S22+5G | S22Ultra>S22+>S22interms ofdisplaysize |
| GalaxyS22 Ultra5G | Exynos 2200 | Galaxy S22 5G | S22+& S22 devices have S21 Ultra 5G Wi-Fi chip |
| GalaxyS22 Ultra5G | Exynos 2200 | Galaxy S23 FE | S22Ultra>S23FEintermsofdisplaysize |
| GalaxyS22 Ultra5G | Exynos 2200 | Galaxy S22 5G | S22+&S22deviceshaveS21 Ultra5GWi-Fi chip |
| Galaxy S22 5G | Snapdragon 8 Gen 1 | Galaxy S22 Ultra 5G | S22 Ultra >S22+>S22 in terms of display size |

![](figures/p0008_fig0.png)


<a id="page-9"></a><!-- page:9 -->

| Evaluated Device | SoC | Equivalent Devices | Differences |
| --- | --- | --- | --- |
|  |  | GalaxyS22+5G | S22+& S22 deviceshave S21 Ultra 5GWi-Fi chip |
|  |  | Galaxy TabS8 Ultra | TabS8devices aretablets(novoice calling)withSPen |
|  |  | Galaxy Tab S8+ | TabS8Ultra>TabS8+>TabS8intermsofdisplaysize |
|  |  | GalaxyTabS8 | TabS8Ultra&TabS8+haveunderscreenimage fingerprintsensor TabS8haspowerbuttonfingerprintsensor |
|  |  | Galaxy Z Flip4 5G | Z Flip4&ZFold4have2displays&foldingdisplay |
|  |  | GalaxyZFold4 5G | ZFlip4&ZFold4havepowerbuttonfingerprintsensor |
|  |  | Galaxy S23 FE | S23FE>S22 interms of display |
|  |  | Galaxy S22+5G | S22+& S22deviceshave S21 Ultra5GWi-Fichip |
|  |  | Galaxy Tab S8 Ultra | TabS8 devices are tablets(novoice calling)withS Pen |
|  |  | Galaxy Tab S8+ | TabS8Ultra>TabS8+>TabS7intermsofdisplaysize |
|  |  | GalaxyTabS8 | TabS8 Ultra& TabS8+have under screen image fingerprint sensor Tabs8 has power button fingerprint sensor |
|  |  | Galaxy Z Flip4 5G | ZFlip4&ZFold4have2displays&foldingdisplay |
|  |  | Galaxy Z Fold4 5G | Z Fold4 > Z Flip4 in terms of display size |
| Galaxy S21 UItra 5G | Exynos 2100 | Galaxy S21+5G | S21 Ultra>S21+>S21>S21 FEin terms of display size |
|  |  | Galaxy S21 5G | S21+&S21deviceshaveS20+5GWi-Fi chip |
|  |  | Galaxy S21+ 5G | S21Ultra>S21+>S21>S21FEintermsofdisplaysize |
|  |  | Galaxy S21 5G | S21+& S21 devices have S20+ 5G Wi-Fi chip |
| GalaxyS21Ultra5G | Snapdragon 888 | GalaxyS21 5G FE | ZFold35G&ZFlip35Ghave2displays&folding display |
|  |  | GalaxyZFold35G | Z Fold35G& Z Flip35G have power button fingerprint sensor |
|  |  | GalaxyZFlip35G | ZFold3&ZFlip3haveS22UltraWi-Fichip |
| GalaxyXCover6Pro | Snapdragon 778G | Galaxy Tab Active4Pro | TabActive4Pro is tabletand havebiggerscreensize |
| Galaxy TabActive5 | Exynos1380 | N/A |  |
| Galaxy Tab Active5 Pro | Snapdragon 7s Gen 3 | Galaxy xCover7 Pro | TabActive5Proistabletand havebiggerscreensize |
| GalaxyA565G | Exynos 1580 (S5E8855) | Galaxy TabS10 FE Galaxy Tab S10 FE Plus | TabS10FEandTabS10FEPlusaretabletsandhave biggerscreensize |
| GalaxyA365G | SM6475 | N/A |  |

Foreachdevice,therearespecificmodelsthatarevalidated.Thistableliststhespecificcarriermodels that have the validated configuration (covering both evaluated and equivalent devices).

![](figures/p0009_fig0.png)


<a id="page-10"></a><!-- page:10 -->

> [!NOTE]
> Version: 0.4
> Date:07/01/2025

| Device Name | Chipset Vendor | Chipset Name | Base Model Number | Carrier Models |
| --- | --- | --- | --- | --- |
| Galaxy S25 Ultra 5G | Qualcomm | Snapdragon 8 Elite (SM8750) | SM-S938 | W, Q, B, N, U1, U, Z, SC-52F,SCG32 |
| GalaxyS25+5G | Qualcomm | Snapdragon 8 Elite (SM8750) | SM-S936 | W, U1, U |
| Galaxy S25 5G | Qualcomm | Snapdragon 8 Elite (SM8750) | SM-S931 | W,Q, U1, U,Z, SC- 51F, SCG31 |
| Galaxy S24 Ultra 5G | Qualcomm | Snapdragon 8 Gen 3 (SM8650) | SM-S928 | W,B,Q, N, U1, U, SC52E*,SCG26* |
| Galaxy S24+ 5G | Qualcomm | Snapdragon 8 Gen 3 (SM8650) | SM-S926 | W,U1, U |
| GalaxyS24+5G | Samsung | Exynos2300 | SM-S926 | B, N |
| Galaxy S24 5G | Qualcomm | Snapdragon 8 Gen 3 (SM8650) | SM-S921 | W, Q, U1, U, SC51E*, SCG25* |
| Galaxy S24 5G | Samsung | Exynos2300 | SM-S921 | B,N |
| Galaxy S24 FE | Samsung | Exynos 2400 (S5E9945) | SM-S721 | W, B, N, U1, U, Q, SCG30 |
| Galaxy S23 Ultra 5G | Qualcomm | Snapdragon 8 Gen2 (SM8550) | SM-S918 | W, B, N, U1, U, SC52D*,SCG20* |
| GalaxyS23+5G | Qualcomm | Snapdragon 8 Gen2 (SM8550) | SM-S916 | W, B, N, U1, U |
| GalaxyS235G | Qualcomm | Snapdragon 8 Gen2 (SM8550) | SM-S911 | W, B, N, U1, U, SC51D*,SCG19* |
| GalaxyS23 FE | Qualcomm | Snapdragon 8 Gen 1 (SM8450) | SM-S711 | W, U1, U |
| GalaxyS23FE | Samsung | Exynos 2200 | SM-S711 | B |
| Galaxy S22 Ultra 5G | Samsung | Exynos 2200 | SM-G908 | B |
| GalaxyS22Ultra 5G | Qualcomm | Snapdragon 8 Gen 1 (SM8450) | SM-G908 | W, E, N, U1, U, SC52C*,SCG14* |
| Galaxy S22+5G | Samsung | Exynos 2200 | SM-G906 | B |
| GalaxyS22+5G | Qualcomm | Snapdragon 8 Gen 1 (SM8450) | SM-G906 | W,E, N, U1, U |
| Galaxy S22 5G | Samsung | Exynos 2200 | SM-G901 | B |
| GalaxyS225G | Qualcomm | Snapdragon 8 Gen 1 (SM8450) | SM-G901 | W, E, N, U1, U, SC51C*,SCG13* |
| Galaxy S21 Ultra 5G | Samsung | Exynos 2100 | SM-G998 | B, N |
| Galaxy S21 Ultra 5G | Qualcomm | Snapdragon 888 (SM8350) | SM-G998 | W,U1,U,SC52B* |
| Galaxy S21+ 5G | Samsung | Exynos 2100 | SM-G996 | B, N |
| Galaxy S21+5G | Qualcomm | Snapdragon 888 (SM8350) | SM-G996 | W, U1, U, SCG10* |
| Galaxy S21 5G | Samsung | Exynos 2100 | SM-G991 | B, N |
| Galaxy S21 5G | Qualcomm | Snapdragon 888 (SM8350) | SM-G991 | W,Q,U1,U,SC51B*, SCG09* |

![](figures/p0010_fig0.png)


<a id="page-11"></a><!-- page:11 -->

| Galaxy S21 5G FE | Qualcomm | Snapdragon 888 (SM8350) | SM-G990 | W,W2,B,B2,U1,U3, U,U2 |
| --- | --- | --- | --- | --- |
| GalaxyZFold5 5G | Qualcomm | Snapdragon 8 Gen 2 (SM8550) | SM-F946 | W,B, N, U1,U, SC- 55D,SCG22 |
| Galaxy Z Fold4 5G | Qualcomm | Snapdragon 8+ Gen 1 (SM8475) | SM-F936 | W, B, N, U1, U, SC- 55C*,SCG16* |
| GalaxyZ Fold3 5G | Qualcomm | Snapdragon 888 (SM8350) | SM-F926 | W,B, N, U1,U, SC- 55B*,SCG11* |
| Galaxy Z Flip5 5G | Qualcomm | Snapdragon 8 Gen 2 (SM8550) | SM-F731 | W, B, N, U1, U, SC- 54D,SCG23 |
| Galaxy Z Flip4 5G | Qualcomm | Snapdragon 8+ Gen 1 (SM8475) | SM-F721 | W, B, C, N, U1, U, SC-54C*,SCG17*, |
| Galaxy Z Flip3 5G | Qualcomm | Snapdragon 888(SM8350) | SM-F711 | W, B, N, U1, U, SC- 54B*,SCG12* |
| Galaxy TabS9 Ultra | Qualcomm | Snapdragon 8 Gen 2 (SM8550) | SM-X916 SM-X910 | B,N None |
| Galaxy Tab S9+ | Qualcomm | Snapdragon 8 Gen 2 (SM8550) | SM-X818 SM-X816 SM-X810 | U B None |
| Galaxy Tab S9 | Qualcomm | Snapdragon8 Gen 2 (SM8550) | SM-X716 SM-X710 | B,N None |
| Galaxy Tab S8 Ultra | Qualcomm | Snapdragon 8 Gen 1 (SM8450) | SM-X900 SM-X900 | None None |
| Galaxy Tab S8+ | Qualcomm | Snapdragon 8 Gen 1 (SM8450) | SM-X808 SM-X806 SM-X800 | U B, N, E None |
| Galaxy TabS8 | Qualcomm | Snapdragon 8 Gen 1 (SM8450) | SM-X708 SM-X706 SM-X700 | U B, N None |
| Galaxy xCover6 Pro | Qualcomm | Snapdragon 778G (SM7325) | SM-G736 | W, B, U1, U |
| GalaxyxCover7 Pro | Qualcomm | Snapdragon 7s Gen3 (SM7635) | SM-G766 | W, B, U1, U |
| Galaxy Tab Active5Pro | Qualcomm | Snapdragon 7s Gen 3 (SM7635) | SM-X350 SM-X356 SM-X358 | None B, N U |
| Galaxy Tab Active4Pro | Qualcomm | Snapdragon 778G (SM7325) | SM-T636 SM-T638 | B,N U None |
|  |  |  | SM-T630 SM-X300 | None B, N |
| Galaxy Tab Active5 | Samsung | Exynos 1380(S5E8835) | SM-X306 SM-X308 | U |
| GalaxyA365G | Qualcomm | SM6475 | SM-A366 | B, N, E, U1, U |

![](figures/p0011_fig0.png)


<a id="page-12"></a><!-- page:12 -->

## 1.4.1 TOE Architecture

The TOE combines with a Mobile Device Management solution (note that this evaluation does not include an MDM agent nor server) that enables the Enterprise to watch,control and administer all deployed mobile devices, across multiple mobile service providers as wellasfacilitate secure communicationsthroughaVPN.Thispartnershipprovidesasecuremobileenvironmentthatcanbe managed and controlled by the environment and reduces the risks inherent in any mobile deployment.

Data on the TOE is protected through the implementation of Samsung File-Based Encryption(FBE) that combined with a number of on-device policies including local wipe, remote wipe, password complexity, automatic lock and privileged access to security configurationsto prevent unauthorized access to the device and stored data.

The Knox Platform for Enterprise provides a set of flexible deployment options for work environments. conventioncalled thepersonalprofile andtheworkprofile.Increatingaworkprofile,theEnterprise and ensure they arekept separate from anything the user may do in the personal profile.Another optionfor deployment is Knox Separated Apps, a folder where the Enterprise can isolate a group of applications from the rest of the device, restricting access to shared information, while maintaining seamless accesstotheisolated applicationsfortheuser.

TheSamsungKnoxSoftwareDevelopmentKit(SDk)buildsontopoftheexistingAndroidsecuritymodel byexpandingthecurrentsetofsecurityconfigurationoptionstomorethan6o0configurablepolicies and including additional security functionality such as application allow and block listing.

### 1.4.1.1PhysicalBoundaries

The TOEis a multi-user capable mobile device based on Android 15 that incorporates the Samsung Knox SDK.The TOE does not include the user applications that run on top of the operating system,but does include controls that limit application behavior. The TOE includes an IPsec VPN client integrated into the firmware(asopposedtoadownloadableapplication).WithinanEnterpriseenvironment,theEnterprise can manage the configuration of the mobile device, including the VPN client, through a compliant device management solution.

The TOE communicates and interacts with 802.11-2012 Access Points and mobile data networks to administrativecontroloftheToE.

## SAMSUNG

| GalaxyA565G | Samsung | Exynos 1580 (S5E8855) | SM-A566 | W, B, N, E, U1 |
| --- | --- | --- | --- | --- |
| GalaxyTabS10 FE | Samsung | Exynos 1580 (S5E8855) | SM-X520 SM-X526 SM-X528 | None B U |
| Galaxy Tab S10 FE Plus | Samsung | Exynos 1580 (S5E8855) | SM-X620 SM-X626 | None B |


<a id="page-13"></a><!-- page:13 -->

#### 1.4.1.2LogicalBoundaries

This section summarizes the security functions provided by the Samsung Galaxy Devices on Android 15:

- SecurityAudit

- Cryptographic support

- User data protection

- Identificationandauthentication

- Securitymanagement

- Protection oftheTSF

- TOE access

- Trusted path/channels

## 1.4.1.2.1  Security Audit

The TOE generates logs for a range of security relevant events. The TOE stores the logs locally so they

### 1.4.1.2.2C Cryptographic Support

The TOE includes multiple cryptographic libraries with ACVP certified algorithms for a wide range of cryptographic functions including the following: asymmetrickey generation and establishment, authentication.Thesefunctionsaresupportedwithsuitablerandombitgeneration,keyderivation,salt Theseprimitivecryptographicfunctions areusedtoimplementsecurityprotocolssuchasTLS,EAp-TLS, encryptionkeys)used bytheTOE.Many of thesecryptographicfunctions are also accessible as services to applications running on the TOE.

### 1.4.1.2.3User Data Protection

The TOE controls access to system services by hosted applications,including protection of theTrust Anchor Database.Additionally,the TOE protects user and other sensitive data using encryption so that evenifadeviceisphysicallylost,thedataremainsprotected.Thefunctionalityprovidedbywork that residual information isprotected frompotential reusein accessible objectssuch asnetwork packets.

## 1.4.1.2.4Identification and Authentication

TheTOEsupportsanumberoffeaturesrelatedtoidentificationand authentication.Fromauser TOEisunlocked thepasswordmustbere-enteredtochangethepasswordorre-enrollthebiometric template.PasswordsareobscuredwhenenteredsotheycannotbereadfromtheToE'sdisplay,the frequency of entering passwords is limited and when a configured number of failures occurs, the TOE will be wiped to protect its contents.Passwords canbe constructed using upper and lower case characters,numbers,and special characters and passwords between 4 and 16 characters are supported. TheTOEcanalsobeconfigured toutilizeabiometricauthenticationfactor(fingerprints),tounlockthe

## SAMSUNG


<a id="page-14"></a><!-- page:14 -->

device (Note: This only works after the primary authentication method, password, has been entered after the device powers on).

The TOE can also serve as an 802.1X supplicant and can use X.509v3 and validate certificates for EAPTLS, TLS and IPsec exchanges. The TOE can also act as a client or server in an authenticated Bluetooth pairing.

## 1.4.1.2.5Security Management

The TOE provides all the interfaces necessary to manage the securityfunctions(including the VPN client) identified throughout this Security Target as well as other functions commonly found in mobile devices. Many of the availablefunctions are available tousers of theTOEwhilemany arerestricted to administrators operating through a Mobile Device Management solution once the TOE has been enrolled. Once the TOE has been enrolled and then un-enrolled, it removes all MDM policies and disablesCCmode.

#### 1.4.1.2.6ProtectionoftheTSF

TheTOEimplementsa number of features toprotect itself to ensure thereliability and integrity of its accessibleorexportable.Italsoprovidesitsowntimingmechanismtoensurethatreliabletime information is available (e.g., for log accountability). It enforces read, write, and execute memory page protections, uses address space layout randomization, and stack-based buffer overflow protections to minimizethepotentialtoexploitapplicationflaws.Italsoprotectsitselffrommodificationby applications as well as isolates the address spaces of applications from one another to protect those applications.

The TOEincludes functions to perform self-tests and software/firmware integrity checking so that it operational mode.Italsoincludesmechanisms(i.e.,verificationofthedigital signatureofeachnew image)so thattheTOEitselfcanbeupdatedwhileensuringthattheupdateswill notintroduce applications prior to their installation.

## 1.4.1.2.7 TOE Access

The TOE can be locked, obscuring its display, by the user or after a configured interval of inactivity. The TOE alsohasthe capability to display an advisory message (banner)when usersunlock the TOEfor use.

### 1.4.1.2.8TrustedPath/Channels

TheTOE supportsthe use of802.11-2012,802.1X,EAP-TLS,TLS,HTTPS and IPsectosecure communicationschannelsbetweenitselfandothertrustednetworkdevices.

## 1.4.2 TOE Documentation

- ·SamsungAndroid 15onGalaxyDevicesAdministratorGuide,version9.0.4,July1,2025

## SAMSUNG


<a id="page-15"></a><!-- page:15 -->

![](figures/p0015_fig0.png)

## 2 Conformance Claims

### This TOE is conformant to the following CC specifications:

- Common Criteria for Information Technology Security Evaluation Part 2:Security functional components, Version 3.1, Revision 5, April 2017.

- Part2 Extended

- Common Criteria for Information Technology Security Evaluation Part 3:Security assurance components, Version 3.1 Revision 5, April 2017.

- Part3Extended

- PP-Configuration for Mobile Device Fundamentals, Biometric enrollment and verification -for unlocking the device, Bluetooth, Virtual Private Network (VPN) Clients, and WLAN Clients, Version 1.0, 24 October 2022 (CFG_MDF-BIO-BT-VPNC-WLANC_V1.0)

- The PP-Configuration includes the following components: O

- ■ Base-PP:ProtectionProfileforMobileDeviceFundamentals,Version3.3, (PP_MDF_V3.3)

- PP-Module:PP-Module for Virtual Private Network(VPN)Clients,Version 2.4, (MOD_VPNC_V2.4)

- ■ PP-Module: PP-Module for Bluetooth, Version 1.0, (MOD_BT_V1.0)

- ■ PP-Module for WLAN Client, Version 1.0 (MOD_WLANC_V1.0)

- PP-Module:collaborativePP-ModuleforBiometricenrolmentandverificationfor unlocking the device - [BlOPP-Module], Version 1.1, September 12, 2022 (MOD_CPP_BIO_V1.1)

- Package Claims:

- Functional Package: Functional Package for Transport Layer Security (TLS), Version 1.1, (PKG_TLS_V1.1)

- TechnicalDecisions as of October27,2023:

| TD No. | PP | Applied | Rationale |
| --- | --- | --- | --- |
| 0442 | PKG_TLS_V1.1 | Yes |  |
| 0469 | PKG_TLS_V1.1 | No | Notaserver |
| 0499 | PKG_TLS_V1.1 | Yes |  |
| 0513 | PKG_TLS_V1.1 | Yes |  |
| 0600 | MOD_BT_V1.0 | No | Not using PP_MD_V3.2 |
| 0640 | MOD_BT_V1.0 | Yes |  |
| 0645 | MOD_BT_V1.0 | Yes |  |
| 0647 | MOD_VPNC_V2.4 | Yes |  |
| 0650 | MOD_BT_V1.0 | Yes |  |
| 0662 | MOD_VPNC_V2.4 | Yes |  |
| 0667 | MOD_WLANC_V1.0 | Yes |  |
| 0671 | MOD_BT_V1.0 | Yes |  |
| 0672 | MOD_VPNC_V2.4 | Yes |  |
| 0674 | MOD_WLANC_V1.0 | Yes |  |
| 0677 | PP_MDF_V3.3 | Yes |  |
| 0685 | MOD_BT_V1.0 | Yes |  |

![](figures/p0015_fig1.png)


<a id="page-16"></a><!-- page:16 -->

## 2.1 ConformanceRationale

The ST conforms to the requirements in PP_MDF_V3.3/MOD_BT_V1.0/MOD_WLANC_V1.0/ PKG_TLS_V1.1/MOD_VPNC_V2.4/ MOD_CPP_BIO_V1.1. For simplicity, this shall be referenced as MDF/BT/BIO//WLAN/TLS/VPNC.As explained previously,the security problem definition, security objectives, and security requirements are defined in the PP.

![](figures/p0016_fig0.png)

| TD No. | PP | Applied | Rationale |
| --- | --- | --- | --- |
| 0689 | PP_MDF_V3.3 | Yes |  |
| 0690 | MOD_VPNC_V2.4 | Yes |  |
| 0697 | MOD_VPNC_V2.4 | Yes |  |
| 0700 | MOD_CPP_BIO_V1.1 | Yes |  |
| 0703 | MOD_WLANC_V1.0 | Yes |  |
| 0704 | PP_MDF_V3.3 | Yes |  |
| 0707 | MOD_BT_V1.0 | Yes |  |
| 0710 | MOD_WLANC_V1.0 | Yes |  |
| 0711 | MOD_VPNC_V2.4 | Yes |  |
| 0714 | MOD_CPP_BIO_V1.1 | Yes |  |
| 0724 | PP_MDF_V3.3 | Yes |  |
| 0725 | MOD_VPNC_V2.4 | No | GPOS and ASPP notused |
| 0726 | PKG_TLS_V1.1 | No | Not a server |
| 0739 | PKG_TLS_V1.1 | Yes |  |
| 0753 | MOD_VPNC_V2.4 | No | ASPP not used |
| 0770 | PKG_TLS_V1.1 | No | Nota server |
| 0779 | PKG_TLS_V1.1 | No | Not a server |
| 0788 | MOD_VPNC_V2.4 | Yes |  |
| 0797 | MOD_WLANC_V1.0 | Yes |  |
| 0837 | MOD_WLANC_V1.0 | Yes |  |
| 0844 | PP_MDF_V3.3 | No | Flawremediationnotclaimed |
| 0871 | PP_MDF_V3.3 | Yes |  |
| 0897 | MOD_VPNC_V2.4 | Yes |  |


<a id="page-17"></a><!-- page:17 -->

![](figures/p0017_fig0.png)

## 3 Security Objectives

TheSecurityProblemDefinition maybefound in theMDF/BT/BIO//WLAN/TLS/VPNC and this section reproducesonlythecorrespondingSecurityObjectivesforoperationalenvironmentforreader convenience.TheMDF/BT/BIO//WLAN/TLS/VPNCoffersadditionalinformationabouttheidentified securityobjectives,butthathasnotbeenreproducedhereandtheMDF/BT/BIO//WLAN/TLS/VPNC shouldbeconsulted if thereisinterestinthatmaterial.

In general, the MDF/BT/BIO//WLAN/TLS/VPNC has defined Security Objectives appropriate for Mobile Devices and as such are applicable to the Samsung Galaxy Devices on Android 15 TOE.

### 3.1 Security Objectives for the Operational Environment

- OE.cONFIG(PP_MDF_V3.3)TOEadministratorswillconfiguretheMobileDevicesecurity functions correctly to create the intended security policy.

- OE.NOTIFY(PP_MDF_V3.3) The Mobile User will immediately notify the administrator if the MobileDeviceislostorstolen.

- OE.PRECAUTIoN (PP_MDF_V3.3) The Mobile User exercises precautions to reduce the risk of lossortheftoftheMobileDevice.

- OE.DATA_PROPER_USER(PP_MDF_V3.3)Administratorstakemeasurestoensure thatmobile deviceusersareadequatelyvettedagainstmaliciousintentandaremadeawareofthe expectationsforappropriateuseofthedevice.

- OE.NO_TOE_BYPASS(MOD_WLANC_V1.O)Informationcannotflowbetweenexternal and internal networkslocatedindifferentenclaveswithoutpassingthroughtheTOE.

- all administrator guidance in a trusted manner.

- OE.PROTECTION(MOD_CPP_BIO_V1.1）TheTOEenvironmentshallprovide theSEEtoprotect

- OE.NO_TOE_BYPASS(MOD_VPNC_V2.4)Informationcannotflowontothenetworktowhich theVPNclient'shostisconnectedwithoutpassingthrough theTOE.

- OE.PHYSICAL(MOD_VPNC_V2.4)Physical security,commensuratewith thevalueoftheTOE and thedataitcontains,isassumedtobeprovidedbytheenvironment.

- OE.TRUSTED_CONFIG (MOD_VPNC_V2.4) Personnel configuring the TOE and its Operational environmentwillfollowtheapplicablesecurityconfigurationguidance.

![](figures/p0017_fig1.png)


<a id="page-18"></a><!-- page:18 -->

![](figures/p0018_fig0.png)

4

## Extended Components Definition

All of theextended requirementsin thisSThavebeen drawnfromtheMDF/BT/BIO//WLAN/TLS/VPNC/ BIOO.TheMDF/BT/BIO//WLAN/TLS/VPNC/BIOdefinesthefollowingextendedSFRsandSARsandsince they are not redefined in thisST the MDF/BT/BIO//WLAN/TLS/VPNC/BIO should be consulted for more information concerning those CC extensions.

| Requirement Class | Requirement Component |
| --- | --- |
| FCS: Cryptographic support | FCS_CKM_EXT.1: Cryptographic Key Support |
|  | FCS_CKM_EXT.2: Cryptographic Key Random Generation |
|  | FCS_CKM_EXT.3: Cryptographic Key Generation |
|  | FCS_CKM_EXT.4:KeyDestruction |
|  | FCS_CKM_EXT.5:TSFWipe |
|  | FCS_CKM_EXT.6:Salt Generation |
|  | FCS_CKM_EXT.8:Bluetooth Key Generation |
|  | FCS_HTTPS_EXT.1:HTTPSProtocol |
|  | FCS_IPSEC_EXT.1:IPsec |
|  | FCS_IV_EXT.1:InitializationVector Generation |
|  | FCS_RBG_EXT.1:Random Bit Generation |
|  | FCS_SRV_EXT.1:Cryptographic Algorithm Services |
|  | FCS_SRV_EXT.2: Cryptographic Algorithm Services |
|  | FCS_STG_EXT.1:CryptographicKey Storage |
|  | FCS_STG_EXT.2:Encrypted CryptographicKeyStorage |
|  | FCS_STG_EXT.3:Integrity of EncryptedKeyStorage |
|  | PKG_TLS_V1.1:FCS_TLS_EXT.1:TLSProtocol |
|  | PKG_TLS_V1.1:FCS_TLSC_EXT.1:TLS ClientProtocol |
|  | FCS_TLSC_EXT.2: TLS Client Support for Mutual Authentication |
|  | FCS_TLSC_EXT.2/WLAN:TLS ClientSupportforSupported Groups Extension(EAP-TLS for WLAN) |
|  | PKG_TLS_V1.1:FCS_TLSC_EXT.4TLSClientSupportforRenegotiation |
|  | FCS_TLSC_EXT.5:TLS Client Support forSupported Groups Extension |
|  | FCS_WPA_EXT.1:Supported WPA Versions |
| FDP:User dataprotection | FDP_ACF_EXT.1:Access ControlforSystem Services |
| FDP:User dataprotection | FDP_ACF_EXT.2:AccessControlforSystemResources |
| FDP:User dataprotection | FDP_ACF_EXT.3:SecurityAttributeBased AccessControl |
| FDP:User dataprotection | FDP_DAR_EXT.1: Protected Data Encryption |
| FDP:User dataprotection | FDP_DAR_EXT.2:Sensitive Data Encryption |
| FDP:User dataprotection | FDP_IFC_EXT.1:Subset Information Flow Control |
| FDP:User dataprotection | FDP_IFC_EXT.1:SubsetInformationFlow Control |
| FDP:User dataprotection | FDP_PBA_EXT.1: Storage of Critical Biometric Parameters |
| FDP:User dataprotection | FDP_STG_EXT.1:User Data Storage |
|  | FDP_UPC_EXT.1:Inter-TSFUserDataTransferProtection |
|  | FDP_VPN_EXT.1:Split Tunnel Prevention |
| FIA: Identification and authentication | FIA_AFL_EXT.1:Authentication Failure Handling |
| FIA: Identification and authentication | FIA_BLT_EXT.2:BluetoothMutualAuthentication |
| FIA: Identification and authentication | FIA_BLT_EXT.3:RejectionofDuplicateBluetoothConnections |

![](figures/p0018_fig1.png)


<a id="page-19"></a><!-- page:19 -->

| Requirement Class | Requirement Component |
| --- | --- |
|  | FIA_BLT_EXT.4: Secure Simple Pairing |
|  | FIA_BLT_EXT.6:TrustedBluetoothDeviceUserAuthorization |
|  | FIA_BLT_EXT.7:UntrustedBluetoothDeviceUserAuthorization |
|  | FIA_BMG_EXT.1:Accuracy ofBiometricAuthentication |
|  | FIA_PAE_EXT.1:Port Access Entity Authentication |
|  | FIA_PMG_EXT.1:Password Management |
|  | FIA_TRT_EXT.1: Authentication Throttling |
|  | FIA_UAU_EXT.1:Authentication for Cryptographic Operation |
|  | FIA_UAU_EXT.2: Timing of Authentication |
|  | FIA_UAU_EXT.4:Secondary User Authentication |
|  | FIA_X509_EXT.1:Validation of Certificates |
|  | FIA_X509_EXT.1/WLAN:X.509CertificateValidation |
|  | FIA_X509_EXT.2:X.509 Certificate Authentication |
|  | FIA_X509_EXT.3:RequestValidationofCertificates |
|  | FIA_X509_EXT.6: Certificate Storage and Management |
|  | FIA_MBE_EXT.1:Biometric enrolment |
|  | FIA_MBE_EXT.2 :Fingerprint Quality of biometric templates for biometric enrolment |
|  | FIA_MBV_EXT.1:BMFPSBiometricverification |
|  | FIA_MBV_EXT.1:UDFPS Biometric verification |
|  | FIA_MBV_EXT.2 :Fingerprint Quality of biometric samples for biometricverification |
| FMT: Security management | FMT_MOF_EXT.1:ManagementofSecurityFunctions Behavior |
|  | FMT_SMF.1:Specificationof ManagementFunctions |
|  | FMT_SMF_EXT.2:Specification ofRemediationActions |
|  | FMT_SMF_EXT.3CurrentAdministrator |
|  | FPT_AEX_EXT.1:ApplicationAddressSpaceLayoutRandomization |
|  | FPT_AEX_EXT.2:Memory Page Permissions |
|  | FPT_AEX_EXT.3:StackOverflowProtection |
|  | FPT_AEX_EXT.4:Domain Isolation |
|  | FPT_AEX_EXT.5:Kernel AddressSpace LayoutRandomization |
|  | FPT_AEX_EXT.6:Write orExecute Memory Page Permissions |
|  | FPT_BBD_EXT.1: Application Processor Mediation |
|  | FPT_JTA_EXT.1:JTAG Disablement |
|  | FPT_KST_EXT.1: Key Storage |
| FPT:Protection of the TSF | FPT_KST_EXT.2:No Key Transmission |
|  | FPT_KST_EXT.3: No Plaintext Key Export |
|  | FPT_NOT_EXT.1:Self-Test Notification |
|  | FPT_TST_EXT.1: TSF Cryptographic Functionality Testing |
|  | FPT_TST_EXT.2/PREKERNEL:TSFIntegrity Checking(Pre-kernel) |
|  | FPT_TST_EXT.2/POSTKERNEL:TSFIntegrity Checking(Post-Kernel) |
|  | FPT_TUD_EXT.1:Trusted Update:TSFVersionQuery |
|  | FPT_TUD_EXT.2: TSF Update Verification |
|  | FPT_BDP_EXT.1 Biometric dataprocessing |
|  | FPT_PBT_EXT.1Protectionofbiometrictemplate |
| FTA:TOEaccess | FTASSL_EXT.1:TSF-andUser-initiatedLockedState |

![](figures/p0019_fig0.png)


<a id="page-20"></a><!-- page:20 -->

| Requirement Class | RequirementComponent |
| --- | --- |
|  | FTA_WSE_EXT.1:WirelessNetworkAccess |
|  | FTP_ITC_EXT.1:Trusted Channel Communication |
| ALC:LifeCycleSupport | ALC_TSU_EXT.1:Timely SecurityUpdates |

*Table6-ExtendedSFRsandSARs*

![](figures/p0020_fig0.png)


<a id="page-21"></a><!-- page:21 -->

## 5 Security Requirements

This section defines the Security Functional Requirements (SFRs) and Security Assurance Requirements (SARs) that serve to represent the security functional claims for the Target of Evaluation (TOE) and to scopetheevaluationeffort.

TheSFRshaveallbeendrawnfromtheMDF/BT/BIO//WLAN/TLS/VPNC/BIO.Therefinementsand highlighted)here, rather the requirements have been copied from the MOD_CPP_BlO_V1.1 and any residual operations have been completed herein.Of particular note, the MDF/BT/BIO//WLAN/TLS/VPNC madea numberof refinements and completed some of the SFR operations defined in the Common Criteria (CC) and that PP should be consulted to identify those changes if necessary.

TheSARsarealsodrawnfromtheMDF/BT/BIO//WLAN/TLS/VPNC/BIO.TheSARsareeffectivelyrefined sincerequirement-specific'AssuranceActivities'aredefinedintheMDF/BT/BIO//WLAN/TLS/VPNC/BIO that serve to ensure corresponding evaluations will yield morepractical and consistent assurance than theassurancerequirementsalone.TheMDF/BT/BIO//WLAN/TLS/VPNC/BIOshouldbeconsultedforthe assuranceactivitydefinitions.

### 5.1 TOE Security Functional Requirements

The following table identifies the SFRs that are satisfied by the Samsung Galaxy Devices on Android 15 TOE.

| Requirement Class | Requirement Component |
| --- | --- |
| FAU:SecurityAudit | FAU_GEN.1: Audit Data Generation |
| FAU:SecurityAudit | MOD_BT_V1.0:FAU_GEN.1/BTAuditDataGeneration(Bluetooth) |
| FAU:SecurityAudit | MOD_WLANC_V1.0: FAU_GEN.1/WLAN:Audit Data Generation (Wireless LAN) |
| FAU:SecurityAudit | FAU_SAR.1:AuditReview |
| FAU:SecurityAudit | FAU_STG.1:Audit Storage Protection |
| FAU:SecurityAudit | FAU_STG.4:PreventionofAuditDataLoss |
| FCS: Cryptographic support | FCS_CKM.1: Cryptographic Key Generation |
| FCS: Cryptographic support | MOD_WLANC_V1.0: FCS_CKM.1/WLAN: Cryptographic Key Generation (SymmetricKeysforWPA2/WPA3Connections) |
| FCS: Cryptographic support | MOD_VPNC_V2.4: FCS_CKM.1/VPN: Cryptographic Key Generation (IKE) |
| FCS: Cryptographic support | FCS_CKM.2/UNLOCKED:CryptographicKeyEstablishment |
| FCS: Cryptographic support | FCS_CKM.2/LOCKED: Cryptographic Key Establishment |
| FCS: Cryptographic support | MOD_WLANC_V1.0: FCS_CKM.2/WLAN: Cryptographic Key Distribution (Group Temporal Key for WLAN) |
| FCS: Cryptographic support | FCS_CKM_EXT.1: Cryptographic Key Support |
| FCS: Cryptographic support | FCS_CKM_EXT.2: Cryptographic Key Random Generation |
| FCS: Cryptographic support | FCS_CKM_EXT.3: Cryptographic Key Generation |
| FCS: Cryptographic support | FCS_CKM_EXT.4:KeyDestruction |
| FCS: Cryptographic support | FCS_CKM_EXT.5: TSF Wipe |
| FCS: Cryptographic support | FCS_CKM_EXT.6:SaltGeneration |
| FCS: Cryptographic support | MOD_BT_V1.0:FCS_CKM_EXT.8:BluetoothKey Generation |
| FCS: Cryptographic support | FCS_COP.1/ENCRYPT:Cryptographic operation |

![](figures/p0021_fig0.png)


<a id="page-22"></a><!-- page:22 -->

| Requirement Class | Requirement Component |
| --- | --- |
|  | FCS_COP.1/HASH: Cryptographic operation |
|  | FCS_COP.1/SIGN:Cryptographic operation |
|  | FCS_COP.1/KEYHMAC: Cryptographic operation |
|  | FCS_COP.1/CONDITION:Cryptographicoperation |
|  | FCS_HTTPS_EXT.1:HTTPS Protocol |
|  | MOD_VPN_CLI_V2.3:FCS_IPSEC_EXT.1:IPseC |
|  | FCS_IV_EXT.1: Initialization Vector Generation |
|  | FCS_RBG_EXT.1:Random BitGeneration |
|  | FCS_SRV_EXT.1: Cryptographic Algorithm Services |
|  | FCS_SRV_EXT.2:CryptographicAlgorithmServices |
|  | FCS_STG_EXT.1: Cryptographic Key Storage |
|  | FCS_STG_EXT.2:Encrypted CryptographicKey Storage |
|  | FCS_STG_EXT.3:Integrity of EncryptedKeyStorage |
|  | PKG_TLS_V1.1:FCS_TLS_EXT.1:TLSProtocol |
|  | PKG_TLS_V1.1: FCS_TLSC_EXT.1: TLS Client Protocol |
|  | MOD_WLANC_V1.0: FCS_TLSC_EXT.1/WLAN:TLS Client Protocol(EAP-TLS for WLAN) |
|  | PKG_TLS_V1.1: FCS_TLSC_EXT.2: TLS Client Support for Mutual Authentication |
|  | MOD_WLANC_V1.0:FCS_TLSC_EXT.2/WLAN:TLSClientSupportforSupported GroupsExtension(EAP-TLSforWLAN) |
|  | PKG_TLS_V1.1:FCS_TLSC_EXT.4 TLS Client Support for Renegotiation |
|  | PKG_TLS_V1.1:FCS_TLSC_EXT.5:TLS Client Support for Supported Groups Extension |
|  | MOD_WLANC_V1.0:FCS_WPA_EXT.1:Supported WPA Versions |
| FDP:User data protection | FDP_ACF_EXT.1:AccessControlforSystemServices |
| FDP:User data protection | FDP_ACF_EXT.2:Access Control forSystem Resources |
| FDP:User data protection | FDP_ACF_EXT.3:SecurityAttributeBased AccessControl |
| FDP:User data protection | FDP_DAR_EXT.1: Protected Data Encryption |
| FDP:User data protection | FDP_DAR_EXT.2:Sensitive Data Encryption |
| FDP:User data protection | FDPIFCEXT.1:SubsetInformationFlowControl |
| FDP:User data protection | MOD_VPNC_V2.4:FDP_IFC_EXT.1:SubsetInformationFlow Control |
| FDP:User data protection | FDP_PBA_EXT.1:Storage of Critical BiometricParameters |
| FDP:User data protection | MOD_VPNC_V2.4:FDP_RIP.2:Full Residual InformationProtection |
| FDP:User data protection | FDP_STG_EXT.1:User Data Storage |
| FDP:User data protection | FDP_UPC_EXT.1/APPS:Inter-TSF UserDataTransferProtection(Applications) |
| FDP:User data protection | FDP_UPC_EXT.1/BT:Inter-TSFUserDataTransferProtection(Bluetooth) |
| FDP:User data protection | FDP_VPN_EXT.1:SplitTunnelPrevention |
| FIA:Identification and authentication | FIA_AFL_EXT.1: Authentication Failure Handling |
| FIA:Identification and authentication | MOD_BT_V1.0:FIA_BLT_EXT.1:BluetoothUserAuthorization |
| FIA:Identification and authentication | MOD_BT_V1.0:FIA_BLT_EXT.2:BluetoothMutualAuthentication |
| FIA:Identification and authentication | MOD_BT_V1.0:FIA_BLT_EXT.3:Rejection of DuplicateBluetoothConnections |
| FIA:Identification and authentication | MOD_BT_V1.0: FIA_BLT_EXT.4: Secure Simple Pairing |
| FIA:Identification and authentication | MOD_BT_V1.0:FIA_BLT_EXT.6:Trusted BluetoothDeviceUser Authorization |
| FIA:Identification and authentication | MOD_BT_V1.0:FIA_BLT_EXT.7:UntrustedBluetoothDeviceUserAuthorization |
| FIA:Identification and authentication | FIA_BMG_EXT.1(1):AccuracyofBiometricAuthentication |
| FIA:Identification and authentication | FIA_BMG_EXT.1(2):AccuracyofBiometricAuthentication |

![](figures/p0022_fig0.png)


<a id="page-23"></a><!-- page:23 -->

| Requirement Class | Requirement Component |
| --- | --- |
|  | MOD_WLANC_V1.0:FIA_PAE_EXT.1:PortAccessEntityAuthentication |
|  | FIA_PMG_EXT.1:Password Management |
|  | FIA_TRT_EXT.1:Authentication Throttling |
|  | FIA_UAU.5: Multiple Authentication Mechanisms |
|  | FIA_UAU.6/CREDENTIAL:Re-authenticating(CredentialChange |
|  | FIA_UAU.6/LOCKED:Re-authenticating (TSFLock) |
|  | FIA_UAU.7:Protected AuthenticationFeedback |
|  | FIA_UAU_EXT.1: Authentication for Cryptographic Operation |
|  | FIA_UAU_EXT.2:Timing of Authentication |
|  | FIA_UAU_EXT.4:Secondary User Authentication |
|  | FIA_X509_EXT.1:ValidationofCertificates |
|  | MOD_WLANC_V1.0:FIA_X509_EXT.1/WLAN:X.509CertificateValidation |
|  | FIA_X509_EXT.2:X.509CertificateAuthentication |
|  | MOD_WLANC_V1.0:FIA_X509_EXT.2/WLAN:X.509 Certificate Authentication (EAP-TLS for WLAN) |
|  | FIA_X509_EXT.3:RequestValidationofCertificates |
|  | MOD_WLANC_V1.0:FIA_X509_EXT.6/WLAN:CertificateStorage and Management |
|  | MOD_CPP_BIO_V1.1/FIA_MBE_EXT.1:Biometricenrolment |
|  | MOD_CPP_BIO_V1.1/FIA_MBE_EXT.2:FingerprintQuality ofbiometrictemplates forbiometricenrolment |
|  | MOD_CPP_BIO_V1.1/FIA_MBV_EXT.1/BMFPS:Biometric verification |
|  | MOD_CPP_BIO_V1.1/FIA_MBV_EXT.1/UDFPS:Biometricverification |
|  | MOD_CPP_BIO_V1.1/FIA_MBV_EXT.2/ :Fingerprint Quality of biometric samples forbiometricverification |
| FMT:Security management | FMT_MOF_EXT.1: Management of Security Functions Behavior |
| FMT:Security management | FMT_SMF.1:Specification of ManagementFunctions |
| FMT:Security management | MOD_BT_CLI_V1.0:FMT_SMF_EXT.1/BT:Specification of ManagementFunctions (Bluetooth) |
| FMT:Security management | Functions(WLANClient) |
| FMT:Security management | MOD_VPNC_V2.4: FMT_SMF.1/VPN: Specification of Management Functions - VPN |
| FMT:Security management | FMT_SMF_EXT.2:Specification ofRemediationActions |
| FMT:Security management | FMT_SMF_EXT.3: Current Administrator |
| FPT:ProtectionoftheTSF | FPT_AEX_EXT.1:ApplicationAddressSpaceLayoutRandomization |
| FPT:ProtectionoftheTSF | FPT_AEX_EXT.2:Memory PagePermissions |
| FPT:ProtectionoftheTSF | FPT_AEX_EXT.3:StackOverflowProtection |
| FPT:ProtectionoftheTSF | FPT_AEX_EXT.4:Domain Isolation |
| FPT:ProtectionoftheTSF | FPT_AEX_EXT.5:KernelAddressSpaceLayoutRandomization |
| FPT:ProtectionoftheTSF | FPT_AEX_EXT.6:Write or Execute Memory Page Permissions |
| FPT:ProtectionoftheTSF | FPT_BBD_EXT.1:ApplicationProcessor Mediation |
| FPT:ProtectionoftheTSF | MOD_CPP_BIO_V1.1/FPT_BDP_EXT.1 : Biometric data processing |
| FPT:ProtectionoftheTSF | FPT_JTA_EXT.1:JTAGDisablement |
| FPT:ProtectionoftheTSF | FPT_KST_EXT.1 & MOD_CPP_BIO_V1.1/FPT_KST_EXT.1.Key Storage |
| FPT:ProtectionoftheTSF | FPT_KST_EXT.2 &MOD_CPP_BIO_V1.1/FPT_KST_EXT.2:NoKey Transmission |
| FPT:ProtectionoftheTSF | FPT_KST_EXT.3: No Plaintext Key Export |
| FPT:ProtectionoftheTSF |  |

![](figures/p0023_fig0.png)


<a id="page-24"></a><!-- page:24 -->

| Requirement Class | Requirement Component |
| --- | --- |
|  | FPT_NOT_EXT.1:Self-Test Notification |
|  | MOD_CPP_BIO_V1.1/FPT_PBT_EXT.1:Protectionofbiometrictemplate |
|  | FPT_STM.1:Reliable time stamps |
|  | FPT_TST_EXT.1: TSF Cryptographic Functionality Testing |
|  | MOD_WLANC_V1.0:FPT_TST_EXT.1/WLAN:TSF CryptographicFunctionality Testing (WLAN Client) |
|  | MOD_VPNC_V2.4: FPT_TST_EXT.1/VPN: TSF SeIf-Test (VPN Client) |
|  | FPT_TST_EXT.2/PREKERNEL:TSFIntegrity Checking(Pre-Kernel) |
|  | FPT_TST_EXT.2/POSTKERNEL:TSFIntegrity Checking(Post-Kernel) |
|  | FPT_TUD_EXT.1:Trusted Update:TSF Version Query |
|  | FPT_TUD_EXT.2: TSF Update Verification |
|  | FPT_TUD_EXT.3: Application Signing |
|  | FPT_TUD_EXT.6:Trusted UpdateVerification |
|  | FTA_SSL_EXT.1:TSF-and User-initiated LockedState |
|  | FTA_TAB.1:DefaultTOEAccessBanners |
|  | MOD_WLANC_V1.0:FTA_WSE_EXT.1:Wireless Network Access |
|  | MOD_BT_V1.0:FTP_BLT_EXT.1:Bluetooth Encryption |
| FTA:TOE access | MOD_BT_V1.0:FTP_BLT_EXT.2:Persistence ofBluetooth Encryption |
|  | MOD_BT_V1.0:FTP_BLT_EXT.3/BR:Bluetooth EncryptionParameters(BR/EDR) |
|  | MOD_BT_V1.0:FTP_BLT_EXT.3/LE:Bluetooth EncryptionParameters(LE) |
|  | FTP_ITC_EXT.1:Trusted Channel Communication |

#### 5.1.1 Security Audit (FAU)

- 5.1.1.1 FAU_GEN.1:Audit Data Generation,MOD_BT_V1.0:FAU_GEN.1/BT Audit Data Generation(Bluetooth)&MOD_WLANC_V1.O:FAU_GEN.1/WLAN:AuditData Generation (Wireless LAN)

### FAU_GEN.1.1

TheTSFshallbeabletogenerateanauditrecordofthefollowingauditableevents:

- Start-up and shutdown of the audit functions

- Allauditableeventsforthe[notselected]levelofaudit

- Alladministrative actions

- Start-up and shutdownof theOS

- Insertionor removal of removable media

- Specificallydefined auditableeventsinTable12(fromTable2ofthe PP_MDF_V3.3);

- [Auditrecordsreaching[95]percentageofauditcapacity]

- [SpecificallydefinedauditableeventsaslistedinTable12-AuditEventsfrom Table3ofthePP_MDF_V3.3]

- [AuditableeventsaslistedinTable13-BluetoothAuditEventsfromTable2ofthe MOD_BT_V1.0]

- 10.[Auditable eventsaslisted inTable14-WLAN ClientAudit EventsfromTable2of theMOD_WLANC_V1.0]

![](figures/p0024_fig0.png)


<a id="page-25"></a><!-- page:25 -->

#### FAU_GEN.1.2

TheTSFshallrecordwithineachauditrecord atleastthefollowinginformation:

- Dateand timeoftheevent

- Type of event

- Subject identity

- The outcome (success or failure) of the event

- Additional information in Table 2 (of the PP_MDF_V3.3)

- [Additional informationinTable3(of thePP_MDF_V3.3)]

- [Foreachauditeventtype,basedontheauditableeventdefinitionsofthefunctional componentsincludedinthePP/ST,AdditionalinformationintheAuditableEvents table of the MOD_BT_V1.0] (TD0707 applied)

### 5.1.1.2FAU_SAR.1: Audit Review

#### FAU_SAR.1.1

#### FAU_SAR.1.2

The TSF shall provide the audit records in a manner suitable for the user to interpret the information.

## 5.1.1.3FAU_STG.1: Audit Storage Protection

### FAU_STG.1.1

## FAU_STG.1.2

The TSF shall be able to prevent unauthorized modifications to the stored audit records in the audit trail.

### 5.1.1.4FAU_STG.4: Prevention of Audit Data Loss

### FAU_STG.4.1

TheTSFshalloverwritetheoldeststoredauditrecordsiftheaudittrailisfull.

#### 5.1.2 Cryptographic Support (FCS)

## 5.1.2.1 FCS_CKM.1: Cryptographic Key Generation

### FCS_CKM.1.1

TheTSFshallprovidetheadministratorwiththecapabilitytoreadallauditedevents andrecordcontentsfromtheauditrecords.

The TSF shall protect the stored audit records in the audit trail from unauthorized deletion.

The TSF shall generate asymmetric cryptographic keys in accordance with a specified cryptographic key generation algorithm [

- RSAschemesusing cryptographickey sizes of[2048-bit orgreater] that meetFIPS PUB186-5,"Digital SignatureStandard(DSS)",AppendixB.3

- ECC schemes using [

- "NISTcurves"P-384,and[P-256,P-521] that meetthefollowing:FIPSPUB 1865,"Digital SignatureStandard(DsS)",AppendixB.4,

- FFC schemes using[


<a id="page-26"></a><!-- page:26 -->

1.

## 5.1.2.5 FCS_CKM.2/LOCKED: Cryptographic Key Establishment

#### FCS_CKM.2.1/LOCKED

The TSF shall perform cryptographic key establishment in accordance with a specified cryptographickeyestablishmentmethod:[

![](figures/p0026_fig0.png)

- Revision3,"RecommendationforPair-WiseKeyEstablishmentSchemes UsingDiscreteLogarithmCryptography"],

- ]. (TD0871)

## 5.1.2.2 MOD_WLANC_ V1.0: FCS_CKM.1/WLAN: Cryptographic Key Generation (Symmetric Keys forWPA2/WPA3Connections

### FCS_CKM.1.1/WLAN

The TSF shall generate symmetric cryptographic keys in accordance with a specified cryptographickeygenerationalgorithmPRF-384and[PRF-704](asdefinedinIEEE 802.11-2012) and specified cryptographic key sizes 256 bits and [no other key sizes] usingaRandomBitGeneratorasspecified inFCS_RBG_EXT.1

### 5.1.2.3 MOD_VPNC_V2.4: FCS_CKM.1/VPN: Cryptographic Key Generation (IKE)

### FCS_CKM.1.1/VPN

s usedforIKEpeerauthenticationinaccordancewith:

- FIPSPUB186-5,“Digital SignatureStandard(DSS)",AppendixB.3forRSA schemes;

- FIPSPUB186-5,"DigitalSignatureStandard(DSS)",AppendixB.4forECDSA schemesand implementing"NiSTcurves",P-256,P-384and[P-521]]

and specified cryptographic key sizes equivalent to, or greater than, a symmetric key strength of 112bits.

## 5.1.2.4 FCS_ CKM.2/UNLOCKED: Cryptographic Key Establishment

### FCS_CKM.2.1/UNLOCKED

The TSF shall perform cryptographic key establishment in accordance with a specified cryptographic key establishment method:[

- SpecialPublication800-56ARevision3,"RecommendationforPair-WiseKey EstablishmentSchemesUsingDiscreteLogarithmCryptography",

- RSA-basedkeyestablishmentschemesthatmeetthefollowing[NisTSpecial Publication800-56B,"RecommendationforPair-WiseKeyEstablishmentSchemes UsingIntegerFactorizationCryptography"

- Finitefield-basedkeyestablishmentschemesthatmeetsthefollowing:NiST SpecialPublication800-56ARevision3,"RecommendationforPair-WiseKey EstablishmentSchemesUsingDiscreteLogarithmCryptography"


<a id="page-27"></a><!-- page:27 -->

- RSA-basedkeyestablishmentschemesthatmeetsthefollowing:NisTSpecial Publication800-56B,"RecommendationforPair-WiseKeyEstablishmentSchemes UsingIntegerFactorizationCryptography",

- Ellipticcurve-basedkeyestablishmentschemesthatmeetsthefollowing:[NisT Special Publication800-56A Revision3,"RecommendationforPair-WiseKey EstablishmentSchemesUsingDiscreteLogarithmCryptography"l]

for the purposes of encrypting sensitive data received while the device is locked.

## 5.1.2.6 MOD_WLANC_ V1.0: FCS_CKM.2/WLAN: Cryptographic Key Distribution (Group Temporal Key for WLAN)

#### FCS_CKM.2.1/WLAN

meets the following: [RFC 3394 for AES Key Wrap, 802.11-2012 for the packet format and timing considerations] and does not expose the cryptographic keys.

## 5.1.2.7 FCS_CKM_EXT.1: Cryptographic Key Support

#### FCS_CKM_EXT.1.1

The TSF shall support a [immutable hardware] REK(s) with a [symmetric] key of strength [256 bits].

### FCS_CKM_EXT.1.2

EachREKshallbehardware-isolatedfromtheOSontheTSFinruntime.

#### FCS_CKM_EXT.1.3

Each REK shall be generated by a RBG in accordance with FCS_RBG_EXT.1.

## 5.1.2.8 FCS_CKM_EXT.2: Cryptographic Key Random Generation

#### FCS_CKM_EXT.2.1

All DEKs shall be[

- randomlygenerated(forSDcard encryption)

- fromthecombinationofarandomlygeneratedDEKwithanotherDEKorsaltina waythatpreservestheeffectiveentropyofeachfactorby[concatenatingthe keys and using aKDF(asdescribed inSP800-108)](forFBE)

] with entropy corresponding to the security strength of AES key sizes of [256] bits.

## 5.1.2.9 FCS_CKM_EXT.3: Cryptographic Key Generation

#### FCS_CKM_EXT.3.1

The TSF shall use[

- asymmetricKEKsof[128-bit]securitystrength,

- symmetricKEKsof[256-bit] security strength corresponding to atleast the security strengthofthekeysencryptedbytheKEK

1.

## FCS_CKM_EXT.3.2

TheTSFshallgenerateallKEKsusingoneofthefollowingmethods:


<a id="page-28"></a><!-- page:28 -->

#### FCS_CKM_EXT.4.2

The TSF shall destroy all plaintext keying material and critical security parameters when no longer needed.

## 5.1.2.11 FCS_CKM_EXT.5: TSF Wipe

### FCS_CKM_EXT.5.1

The TSF shall wipe all protected data by [

- Cryptographicallyerasing theencryptedDEKsand/ortheKEKsinnon-volatile memorybyfollowing therequirementsinFCS_CKM_EXT.4.1

- OverwritingallProtectedData accordingtothefollowingrules:

- ForEEPRoM,thedestructionshallbeexecutedbyasingledirectoverwrite consistingofapseudorandompatternusing theTSF'sRBG(asspecified in FCS_RBG_EXT.1,followedbyaread-verify

- DerivetheKEKfromaPasswordAuthenticationFactorusingaccordingto FCS_COP.1.1/CONDITION

![](figures/p0028_fig0.png)

### and [

- Generate theKEK using anRBG that meets thisprofile(as specified in FCS_RBG_EXT.1),

- GeneratetheKEKusingakeygenerationscheme thatmeetsthisprofile(as specified inFCS_CKM.1),

- CombinetheKEKfromotherKEKsinawaythatpreservestheeffectiveentropyof eachfactorby[concatenatingthekeysandusingaKDF(asdescribedinSP800108) (for FBE), encrypting one key with another]].

### 5.1.2.10 FCS_CKM_EXT.4: Key Destruction

#### FCS_CKM_EXT.4.1

The TSFshall destroy cryptographickeys in accordancewith the specified cryptographic key destructionmethods:

- by clearing the KEK encrypting the target key

- in accordancewiththefollowingrules

- O For volatile memory,the destruction shall be executed by a single direct overwrite[consistingofzeroes].

- O Fornon-volatileEEPROM,thedestructionshallbeexecutedbyasingledirect overwrite consisting of a pseudo random pattern using the TSF's RBG(as specified inFCS_RBG_EXT.1),followed bya read-verify.

- Fornon-volatileflashmemory,thatisnotwear-leveled,the destructionshall be executed[by a single direct overwrite consisting of zeros followed by a readverify].

- O For non-volatile flash memory, that is wear-leveled, the destruction shall be executed[byablockerase].

- O Fornon-volatilememoryotherthanEEPROMand flash,thedestructionshallbe executedbyasingledirect overwritewith a randompatternthat ischanged before eachwrite.


<a id="page-29"></a><!-- page:29 -->

1.

#### FCS_CKM_EXT.5.2

The TSF shall perform a power cycle on conclusion of the wipe procedure.

### 5.1.2.12 FCS_CKM_EXT.6:Salt Generation

### FCS_CKM_EXT.6.1

The TSF shall generate all salts using a RBG that meets FCS_RBG_EXT.1.

### 5.1.2.13 MOD_BT_V1.0: FCS_CKM_EXT.8: Bluetooth Key Generation

#### FCS_CKM_EXT.8.1

The TSF shall generate public/private ECDH key pairs every [time a connection between devices is established].

## 5.1.2.14 FCS_COP.1/ENCRYPT: Cryptographic operation

### FCS_COP.1.1/ENCRYPT

TheTSFshall perform encryption/decryptionin accordancewitha specified cryptographic algorithm:

- AES-CBC (as defined in FIPS PUB 197, and NIST SP 800-38A) mode

- AES-CCMP (as defined in FIPS PUB 197, NIST SP 800-38C and IEEE 802.11-2012),

and[

- AES-GCM(asdefinedinNISTSP800-38D),

- AESKeyWrap(KW)(as defined in NISTSP800-38F),

- AES-XTS(asdefinedinNISTSP800-38E)]

and cryptographickey sizes 128-bit key sizes and [256-bitkey sizes].

## 5.1.2.15 FCS_COP.1/HASH: Cryptographic operation

### FCS_COP.1.1/HASH

The TSF shall perform cryptographic hashing in accordance with a specified cryptographic algorithm SHA-1and[SHA-256, SHA-384,SHA-512] and message digest sizes 160 and [256,384, 512] that meet the following:FIPS Pub 180-4.

## 5.1.2.16 FCS_COP.1/SIGN: Cryptographic operation

### FCS_COP.1.1/SIGN

The TSF shall perform cryptographic signature services (generation and verification) in accordancewithaspecifiedcryptographicalgorithm[

## SAMSUNG

- O Forflashmemory,thatisnotwear-leveled,thedestructionshallbeexecuted [by ablockerase thaterases thereferencetomemory thatstoresdata aswell as the data itself].

- O Forflashmemory,thatiswear-leveled,thedestructionshallbeexecuted[bya blockerase].

- O Fornon-volatilememoryotherthanEEPRoMandflash,thedestructionshall beexecutedby asingledirectoverwritewith a randompattern that is changedbeforeeachwrite.


<a id="page-30"></a><!-- page:30 -->

- following:FIPSPUB186-5,“DigitalSignatureStandard(DSS)",Section4,

- following:FIPSPUB186-5,“Digital SignatureStandard(DSS)",Section 5].

## 5.1.2.17 FCS_COP.1/KEYHMAC: Cryptographic operation

### FCS_COP.1.1/KEYHMAC

The TSF shall perform keyed-hash message authentication in accordance with a SpecifiedcryptographicalgorithmHMAC-SHA-1and[HMAC-SHA-256,HMAC-SHA-384, HMAC-SHA-512] and cryptographic key sizes [160, 256, 384, 512-bits] and message Keyed-Hash Message Authentication Code",and FIPS Pub 180-4,"Secure Hash Standard".

## 5.1.2.18 FCS_COP.1/CONDITION: Cryptographic operation

#### FCS_COP.1.1/CONDITION

The TSF shall perform conditioning in accordance with a specified cryptographic algorithm HMAC-[SHA-256] using a salt, and [PDKDF2 with [8192] iterations, [key stretching with scrypt)]], and output cryptographic key sizes [256] that meet the following:[NISTSP800-132(PBKDF2),nostandard(scrypt)].

## 5.1.2.19 FCS_HTTPS_EXT.1: HTTPS Protocol

#### FCS_HTTPS_EXT.1.1

TheTSFshallimplementtheHTTPSprotocolthatcomplieswithRFC2818.

### FCS_HTTPS_EXT.1.2

The TSF shall implement HTTPS using TLS as defined in the Package for Transport Layer Security, version 1.1.

#### FCS_HTTPS_EXT.1.3

deemed invalid.

### 5.1.2.20MOD_VPNC_V2.4:FCS_IPSEC_EXT.1:IPseC

### FCS_IPSEC_EXT.1.1

TheTSFshallimplementtheIPsecarchitectureasspecifiedinRFC4301.

### FCS_IPSEC_EXT.1.2

TheTSFshall implement[tunnel mode].

### FCS_IPSEC_EXT.1.3

The TSF shall have a nominal, final entry in the SPD that matches anything that is otherwiseunmatched,anddiscardsit.

### FCS_IPSEC_EXT.1.4

The TSF shall implement theIPsec protocol ESP as defined by RFC 4303 using the crypt0graphic algorithms AES-GCM-128,AES-GCM-256 as specified in RFC 4106,[AESCBC-128,AES-CBC-256(bothspecifiedbyRFC3602)togetherwithaSecureHash Algorithm(SHA)-basedHMAC].

#### FCS_IPSEC_EXT.1.5

## SAMSUNG


<a id="page-31"></a><!-- page:31 -->

TheTSFshallimplementtheprotocol:[

- IKEv2asdefinedinRFCs7296(withmandatorysupportforNATtraversalas specified in section2.23),RFC8247and [RFC4868forhash functions]].(TD0897 applied)

#### FCS_IPSEC_EXT.1.6

The TSF shall ensure the encrypted payload in the [IKEv2] protocol uses the cryptographicalgorithmsAES-CBC-128,AES-CBC-256asspecifiedinRFC6379and[AESGCM-128,AES-GCM-256asspecifiedinRFC5282].

#### FCS_IPSEC_EXT.1.7

TheTSFshallensure that[

- IKEv2SAlifetimescanbeconfiguredby[VPNGateway]basedon[lengthoftime]; If lengthoftime isused,it mustinclude atleastone option thatis 24hours orlessfor Phase1SAsand8hoursorlessforPhase2SAs.

#### FCS_IPSEC_EXT.1.8

The TSF shall ensure that all IKE protocols implement DH groups 19 (256-bit Random ECP),20 (384-bit RandomECP),and [24(2048-bit M0DPwith 256-bitPOS),14(2048-bit MODP)].

### FCS_IPSEC_EXT.1.9

The TSF shall generate the secret value x used in the IKE Diffie-Hellman key exchange ("x" in g* mod p) using the random bit generator specified in FCS_RBG_EXT.1, and havingalengthofatleast[(224,256,or384)]bits.

### FCS_IPSEC_EXT.1.10

The TSF shall generate nonces used in IKEexchanges in a manner such that the probability that a specific noncevaluewill berepeated during the life a specificIPsec SA is less than 1 in 2^[(112, 128,or 192)].

#### FCS_IPSEC_EXT.1.11

The TSF shall ensure that all IKE protocols perform peer authentication using a [RSA, ECDsA]thatuseX.509v3certificatesthatconformtoRFC4945and[noothermethod].

### FCS_IPSEC_EXT.1.12

TheTSFshallnotestablishanSAifthe[IPaddress,FullyQualifiedDomainName (FQDN)]and[nootherreferenceidentifiertype]containedinacertificatedoesnot match the expected value(s) for the entity attempting to establish a connection.

#### FCS_IPSEC_EXT.1.13

TheTSFshall notestablishanSAif thepresented identifierdoesnotmatchthe configuredreferenceidentifierofthepeer.

#### FCS_IPSEC_EXT.1.14

The[VPNGateway]shallbeabletoensurebydefaultthatthestrengthofthe symmetric algorithm (in terms of the number of bits in the key) negotiated to protect the[IkEv2IKE_SA]connectionisgreater than orequal tothestrengthof thesymmetric algorithm(in terms of the number of bits in the key) negotiated to protect the IKEv2 CHILD_SA] connection.

### 5.1.2.21FCS_IV_EXT.1:InitializationVectorGeneration


<a id="page-32"></a><!-- page:32 -->

The TSF shall generate IVsin accordance with PP_MDF_V3.3 Table 11:References and IV RequirementsforNiST-approvedCipherModes.

### 5.1.2.22FCS_RBG_EXT.1:RandomBitGeneration

#### FCS_RBG_EXT.1.1

The TSF shall perform all deterministic random bit generation services in accordance with NIST Special Publication 8O0-9OA using [Hash_DRBG (any), HMAC_DRBG (any), CTR_DRBG (AES)].

#### FCS_RBG_EXT.1.2

ThedeterministicRBGshallbeseededbyanentropy sourcethataccumulates entropy from[TsF-hardware-based noisesource]with a minimumof[256bits]ofentropy at least equal to the greatest security strength (according to NiST SP 800-57) of the keys and hashes that it will generate.

#### FCS_RBG_EXT.1.3

The TSF shall be capable of providing output of the RBG to applications running on the TSF thatrequestrandombits.

## 5.1.2.23 FCS_SRV_EXT.1: Cryptographic Algorithm Services

#### FCS_SRV_EXT.1.1

following cryptographic operations:

- All mandatory and[selected algorithms] in FCS_CKM.2/LOCKED

- The following algorithms in FCS_COP.1/ENCRYPT: AES-CBC, [AES-GCM]

- All mandatory and selected algorithms in FCS_COP.1/SIGN

- All mandatory and selected algorithms in FCS_COP.1/HASH

- All mandatory and selected algorithms inFCS_COP.1/KEYHMAC

- [No other cryptographic operations].

### 5.1.2.24 FCS_SRV_EXT.2: Cryptographic Algorithm Services

### FCS_SRV_EXT.2.1

TheTSFshallprovideamechanismforapplicationstorequesttheTSFtoperformthe following cryptographic operations:

- Algorithms in FCS_COP.1/ENCRYPT

- Algorithms in FCS_COP.1/SIGN

by keys stored in the secure key storage.

## 5.1.2.25 FCS_STG_EXT.1: Cryptographic Key Storage

### FCS_STG_EXT.1.1

TheTSFshallprovide[mutablehardware(onlyavailableonselectdevices),software-

## FCS_STG_EXT.1.2

The TSF shall be capable of importingkeys/secrets into the secure key storage upon request of[the user,the administrator] and[applications running on theTsF].

## FCS_STG_EXT.1.3

## SAMSUNG


<a id="page-33"></a><!-- page:33 -->

## FCS_STG_EXT.2.2

DEKs,KEKs,[BluetoothandWPA3/WPA2PSKlong-termtrustedchannelkeymaterial and SecurityLogAgent properties(related to SE Android)] and[all software-based key storage] shall be encrypted using one of the following methods: [

- usingaSP800-56Bkeyestablishmentscheme,

- usingAESinthe[GCM,CBCmode]

1.

## 5.1.2.27 FCS_STG_EXT.3: Integrity of Encrypted Key Storage

#### FCS_STG_EXT.3.1

The TSF shall protect theintegrity of any encrypted DEKs and KEKs and [long-term trusted channelkey material,allsoftware-basedkeystorage]by[

- [GCM]ciphermodeforencryptionaccordingtoFCS_STG_EXT.2

- a hash(FCS_COP.1/HASH)ofthestoredkey that is encrypted by akeyprotected by FCS_STG_EXT.2

- a keyed hash (FCS_COP.1/KEYHMAC) using a key protected by a key protected by FCS_STG_EXT.2].

#### FCS_STG_EXT.3.2

The TSF shall verify the integrity of the[MAc] of the stored key prior to use of the key.

![](figures/p0033_fig0.png)

The TSF shall be capable of destroying keys/secrets in the secure key storage upon request of [the user, the administrator].

#### FCS_STG_EXT.1.4

The TSF shall have the capability to allow only the application that imported the key/secret the use of the key/secret. Exceptions may only be explicitly authorized by [a commonapplicationdeveloper].

#### FCS_STG_EXT.1.5

The TSF shall allow only the application that imported the key/secret to request that the key/secret be destroyed. Exceptions may only be explicitly authorized by [a common application developer].

## 5.1.2.26 FCS_STG_EXT.2: Encrypted Cryptographic Key Storage

#### FCS_STG_EXT.2.1

TheTSFshallencryptallDEKs,KEKs[Wi-Fi,Bluetooth,VPN,andSecurityLogAgent properties(related toSE Android)] and[all software-based key storage]byKEKsthat are [

- ProtectedbytheREKwith[

- encryption by a REK,

- encryptionby aKEKthat is derived from a REK],

- ProtectedbytheREKandthepasswordwith[

- encryptionby aREKand thepassword-derivedKEKorbiometric-unlockedKEK,

- O encryptionbyaKEKthatisderivedfromaREKandthepassword-derivedor biometric-unlockedKEk]].


<a id="page-34"></a><!-- page:34 -->

#### 5.1.2.28PKG_TLS_V1.1:FCS_TLS_EXT.1:TLSProtocol

#### FCS_TLS_EXT.1.1

Theproductshallimplement[

- TLS asa client

1.

#### 5.1.2.29PKG_TLS_V1.1:FCS_TLSC_EXT.1:TLSClientProtocol

#### FCS_TLSC_EXT.1.1

Theproductshall implement TLS 1.2(RFC5246) and[no earlier TLSversions] asa client that supportsthe ciphersuites[

- TLS_RSA_WITH_AES_256_GCM_SHA384as defined inRFC5288,

- TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256asdefinedinRFC5289,

- TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384asdefinedinRFC5289,

- TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256asdefinedinRFC5289,

- TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384asdefinedinRFC5289]

and alsosupportsfunctionalityfor[

- mutualauthentication

- sessionrenegotiation

1.

#### FCS_TLSC_EXT.1.2

Theproductshallverifythatthepresentedidentifiermatchesthereferenceidentifier accordingtoRFC6125.

### FCS_TLSC_EXT.1.3

Theproductshallnotestablishatrustedchanneliftheservercertificateisinvalid[

- with no exceptions

].

(TD0442 applied)

### 5.1.2.30 MOD_WLANC_V1.0: FCS_TLSC_EXT.1/WLAN: TLS Client Protocol (EAP-TLS for WLAN)

#### FCS_TLSC_EXT.1.1/WLAN

The TSFshallimplement TLS 1.2(RFC5246)] and[TLS 1.1(RFC4346)]in support of the EAP-TLS protocol as specified in RFC 5216 supporting the following ciphersuites: [

- TLS_RSA_WITH_AES_128_CBC_SHA as defined in RFC 5246,

- TLS_RSA_WITH_AES_256_GCM_SHA384asdefinedinRFC5288,

- TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256asdefinedinRFC5289,

- TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384asdefinedinRFC5289,

- TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256as defined inRFC5289,

- TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384asdefined inRFC5289

1.

### FCS_TLSC_EXT.1.2/WLAN

TheTSFshallgenerate random values used in the EAP-TLS exchange usingtheRBG specified in FCS_RBG_EXT.1.


<a id="page-35"></a><!-- page:35 -->

#### FCS_TLSC_EXT.1.3/WLAN

TheTSFshall useX509v3certificatesasspecifiedinFIA_X509_EXT.1/WLAN.

#### FCS_TLSC_EXT.1.4/WLAN

The TSF shall verify that the server certificate presented includes theServer Authentication purpose (id-kp 1 with OID 1.3.6.1.5.5.7.3.1) in the extendedKeyUsage field.

#### FCS_TLSC_EXT.1.5/WLAN

TheTSFshall allowanauthorizedadministratortoconfigurethelistofCAsthatare allowed to sign authentication server certificates that are accepted by the TOE.

#### FCS_TLSC_EXT.2.1

The product shall support mutual authentication using X.509v3 certificates.

## 5.1.2.32 MOD_WLANC_V1.0: FCS_TLSC_EXT.2/WLAN: TLS Client Support for Supported Groups Extension(EAP-TLSforWLAN)

#### FCS_TLSC_EXT.2.1/WLAN

The TSF shall present the Supported Elliptic Curves Extension in the Client Hello with the following NiST curves: [secp256r1, secp384r1].

## 5.1.2.33 PKG_TLS_V1.1:FCS_TLSC_EXT.4 TLS Client Support for Renegotiation

### FCS_TLSC_EXT.4.1

The product shall support secure renegotiation through use of the "renegotiation_info" TLSextensioninaccordancewithRFC5746

## 5.1.2.34 PKG_TLS_V1.1: FCS_TLSC_EXT.5: TLS Client Support for Supported Groups Extension

### FCS_TLSC_EXT.5.1

The product shall present the Supported Groups Extension in the Client Hello with the supported groups: [

- secp256r1,

- secp384r1

].

## 5.1.2.35 MOD_WLANC_V1.0: FCS_WPA_EXT.1/WLAN: Supported WPA Versions

#### FCS_WPA_EXT.1.1/WLAN

The TSF shall support WPA3 and [WPA2] security type.

#### 5.1.3 User Data Protection (FDP)

## 5.1.3.1FDP_ACF_EXT.1: Access Control for System Services

### FDP_ACF_EXT.1.1

The TSFshall provide a mechanism torestrict the system services that are accessible to an application.

## FDP_ACF_EXT.1.2

## SAMSUNG


<a id="page-36"></a><!-- page:36 -->

## SAMSUNG

The TSF shall provide an access control policy that prevents [application, groups of applications] from accessing [all] data stored by other [application, groups of administrator,a common applicationdeveloper].

## 5.1.3.2 FDP_ACF_EXT.2: Access Control for System Resources

#### FDP_ACF_EXT.2.1

The TSF shall provide a separate [address book, calendar] for each application group and only allow applicationswithin thatprocessgroupto access theresource.Exceptions mayonlybeexplicitlyauthorizedforsuchsharingby[theuser].

### 5.1.3.3FDP_ACF_EXT.3:Security Attribute Based Access Control

#### FDP_ACF_EXT.3.1

The TSF shall enforce an access control policy that prohibits an application from granting bothwrite and executepermission toa file on the device exceptfor[filesstored in the application'sprivatedata folder].

## 5.1.3.4FDP_DAR_EXT.1: Protected Data Encryption

#### FDP_DAR_EXT.1.1

Encryption shall cover all protected data.

### FDP_DAR_EXT.1.2

Encryption shall be performed using DEKs with AES in the [CBC, XTS] mode with key size [256] bits.

## 5.1.3.5 FDP_DAR_EXT.2: Sensitive Data Encryption

### FDP_DAR_EXT.2.1

The TSF shall provide a mechanism for applications to mark data and keys as sensitive.

### FDP_DAR_EXT.2.2

The TSFshall use an asymmetrickey scheme to encrypt and store sensitive data received whiletheproductislocked.

### FDP_DAR_EXT.2.3

The TSF shall encrypt any stored symmetrickey and any stored privatekey of the asymmetrickey(s)usedfortheprotectionofsensitive data accordingto FCS_STG_EXT.2.1 selection 2.

### FDP_DAR_EXT.2.4

TheTSFshalldecryptthesensitivedatathatwasreceivedwhileinthelockedstateupon transitioning to the unlocked state using the asymmetric key scheme and shall reencrypt that sensitive data using the symmetric key scheme.

### 5.1.3.6FDP_IFC_EXT.1: Subset Information Flow Control

## FDP_IFC_EXT.1.1

TheTSF shall[

- provide an interface which allows aVPN client to protect all IP traffic using IPsec,

- provide aVPNclientwhich canprotect all IPtrafficusing IPsec asdefined inthe PP-ModuleforVPNClient


<a id="page-37"></a><!-- page:37 -->

]withtheexceptionofIPtrafficrequiredtoestablishtheVPNconnectionand[captive

### 5.1.3.7MOD_VPNC_V2.4:FDP_IFC_EXT.1:Subset Information Flow Control

#### FDP_IFC_EXT.1.1

TheTSFshallprovideaVPNclientwhichcanprotectallIPtrafficusingIPsecasdefined in thePP-Module forVPN Client with the exception of IP traffic needed tomanage the VPNconnection,and[selection:[captiveportaltrafficneededforcorrectfunctioningof theToE]whentheVPNisenabled.

### 5.1.3.8MOD_VPNC_V2.4: FDP_RIP.2: Full Residual Information Protection

#### FDP_RIP.2.1

The[ToE] shall ensure that any previousinformation content of a resourceis made unavailable upon the[allocation of the resource to] all objects.

## 5.1.3.9FDP_STG_EXT.1: User Data Storage

### FDP_STG_EXT.1.1

TheTSFshallprovideprotectedstoragefortheTrustAnchorDatabase.

#### FDP_UPC_EXT.1.1/APPS

TheTSFshall provide a meansfor non-TSFapplicationsexecutingon theTOEtouse

- Mutually authenticated TLS as defined in the Functional Package for Transport Layer Security (TLS), version 1.1,

- HTTPS,

and [

- IPsec as defined in the PP-Module for Virtual Private Network (VPN) Clients, version2.4

J to provide a protected communication channel between the non-TSF application and another IT product that is logically distinct from other communication channels, provides assured identification of its end points, protects channel data from disclosure, anddetectsmodificationofthechanneldata.

### FDP_UPC_EXT.1.2/APPS

The TSF shall permit the non-TSF applications to initiate communication via the trusted channel.

#### 5.1.3.11FDP_UPC_EXT.1/BT:Inter-TSFUserDataTransferProtection(Bluetooth)

#### FDP_UPC_EXT.1.1/BT

TheTSFshallprovide ameansfornon-TSFapplicationsexecutingontheTOEtouse

- BluetoothBR/EDRinaccordancewiththePP-ModuleforBluetooth, and [

anotherITproductthatislogicallydistinctfromothercommunicationchannels,

![](figures/p0037_fig0.png)


<a id="page-38"></a><!-- page:38 -->

provides assured identification of its end points, protects channel data from disclosure, and detectsmodificationofthechannel data.

### FDP_UPC_EXT.1.2/BT

The TSF shall permit the non-TSF applications to initiate communication via the trusted channel.

### 5.1.3.12 FDP_VPN_EXT.1: Split Tunnel Prevention

#### FDP_VPN_EXT.1.1

TheTSFshallensurethatallIPtraffic(otherthanIPtrafficrequiredtoestablishtheVPN connection)flowthroughtheIPsecVPNclient.

#### 5.1.4 Identification and Authentication (FIA)

## 5.1.4.1 FIA_AFL_EXT.1: Authentication Failure Handling

### FIA_AFL_EXT.1.1

TheTSFshallconsiderpasswordand[noother]ascriticalauthenticationmechanisms.

#### FIA_AFL_EXT.1.2

The TSF shall detect when a configurable positive integer within[1-30] of [non-unique] unsuccessful authentication attempts occur related to last successful authenticationfor eachauthenticationmechanism.

### FIA_AFL_EXT.1.3

TheTSFshallmaintainthenumberofunsuccessfulauthenticationattemptsthathave occurreduponpoweroff.

#### FIA_AFL_EXT.1.4

Whenthedefinednumberofunsuccessfulauthenticationattemptshasexceededthe maximum allowed for a given authentication mechanism, all future authentication attemptswill belimited to other available authentication mechanisms,unlessthe given mechanism isdesignated asa criticalauthenticationmechanism.

### FIA_AFL_EXT.1.5

When the defined number of unsuccessful authentication attemptsforthelast available authenticationmechanismorsinglecriticalauthenticationmechanismhasbeen surpassed, the TSF shall perform a wipe of all protected data.

### FIA_AFL_EXT.1.6

The TSF shall increment the number of unsuccessful authentication attempts prior to notifyingtheuserthattheauthenticationwasunsuccessful.

## 5.1.4.2 MOD_BT_V1.0: FIA_BLT_EXT.1: Bluetooth User Authorization

#### FIA_BLT_EXT.1.1

TheTSFshall require explicit user authorizationbefore pairingwith a remoteBluetooth device.

## 5.1.4.3MOD_BT_V1.0:FIA_BLT_EXT.2:Bluetooth Mutual Authentication

## FIA_BLT_EXT.2.1

## SAMSUNG


<a id="page-39"></a><!-- page:39 -->

The TSF shall require Bluetooth mutual authentication between devices prior to any datatransferovertheBluetoothlink.

### 5.1.4.4MOD_BT_V1.0: FIA_BLT_EXT.3: Rejection of Duplicate Bluetooth Connections

#### FIA_BLT_EXT.3.1

TheTSFshalldiscardpairingandsessioninitializationattemptsfromaBluetoothdevice address(BD_ADDR) to which an active session already exists.

## 5.1.4.5 MOD_BT_V1.0: FIA_BLT_EXT.4: Secure Simple Pairing

#### FIA_BLT_EXT.4.1

The TOE shall support Bluetooth Secure Simple Pairing, both in the host and the controller.

#### FIA_BLT_EXT.4.2

The TOE shall support Secure SimplePairing during thepairing process.

### 5.1.4.6MOD_BT_V1.0:FIA_BLT_EXT.6: Trusted Bluetooth DeviceUser Authorization

#### FIA_BLT_EXT.6.1

The TSFshall require explicit user authorization before grantingtrusted remote devices accesstoservicesassociatedwiththefollowingBluetoothprofiles:[oPP,MAP]

## 5.1.4.7MOD_BT_V1.0: FIA_BLT_EXT.7: Untrusted Bluetooth Device User Authorization

#### FIA_BLT_EXT.7.1

TheTSFshallrequireexplicituserauthorizationbeforegrantinguntrustedremote devices access to services associated with the following Bluetooth profiles:[opP].

## 5.1.4.8 MOD_CPP_BIO_V1.1: FIA_MBE_EXT.1: Biometric enrolment

### FIA_MBE_EXT.1.1

TheTSFshallprovideamechanismtoenrolanauthenticatedusertothebiometric system.

## 5.1.4.9 MOD_CPP_BIO_V1.1: FIA_MBE_EXT.2 :Quality ofbiometric templatesfor biometric enrolment

#### FIA_MBE_EXT.2.1

The TSF shall only use biometric samples of sufficient quality for enrolment.Sufficiency of sample data shall be determined by measuring sample with [developer defined quality assessment method].

### 5.1.4.10 MOD_CPP_BIO_V1.1: FIA_MBV_EXT.1:BMFPS Biometricverification1

### FIA_MBV_EXT.1.1/BMFPS

The TSF shall provide a biometric verification mechanism using [fingerprint].

### FIA_MBV_EXT.1.2/BMFPS

[^]: 1 This applies to the S24 FE, A52, A53

![](figures/p0039_fig0.png)


<a id="page-40"></a><!-- page:40 -->

The TSF shall provide a biometric verification mechanism with the[FAR] not exceeding [1:100,000] for the upper bound of [95%] confidence interval and, [FRR] not exceeding [2%] for the upper bound of [95%] confidence interval.

### 5.1.4.11 MOD_CPP_BIO_V1.1: FIA_MBV_EXT.1: UDFPS Biometric verification2

### FIA_MBV_EXT.1.1/UDFPS

The TSF shall provide a biometric verification mechanism using [fingerprint].

#### FIA_MBV_EXT.1.2/UDFPS

The TSF shall provide a biometric verification mechanism with the [FAR] not exceeding [1:100,000] for the upper bound of [95%] confidence interval and, [FRR] not exceeding [2%] for the upper bound of [95%] confidence interval.

## 5.1.4.12 MOD_CPP_BIO_V1.1: FIA_MBV_EXT.2 Quality of biometric samples for biometric verification

## FIA_MBV_EXT.2.1

The TSF shall only use biometric samples of sufficient quality for verification. Sufficiency of sample data shall be determined by measuring sample with [developer defined quality assessmentmethod].

### 5.1.4.13 MOD_WLANC_V1.0: FIA_PAE_EXT.1: Port Access Entity Authentication

### FIA_PAE_EXT.1.1

TheTSFshallconformtoIEEEStandard802.1XforaPortAccessEntity(PAE)inthe 'Supplicant' role.

### 5.1.4.14FIA_PMG_EXT.1:Password Management

#### FIA_PMG_EXT.1.1

TheTSFshall support thefollowingfor thePassword AuthenticationFactor:

- 1.Passwordsshallbeabletobecomposedofanycombinationof[upperandlower case letters], numbers, and special characters: [! @ #$ % ^& *() + = _ / - '" :;, ?" ~\/<>{}[]}];

- Password length up to [16] characters shall be supported.

### 5.1.4.15 FIA_TRT_EXT.1: Authentication Throttling

#### FIA_TRT_EXT.1.1

The TSF shall limit automated user authentication attempts by [enforcing a delay between incorrect authentication attempts]forall authenticationmechanisms selected in FIA_UAU.5.1. The minimum delay shall be such that no more than 10 attempts can be attempted per 500 milliseconds.

### 5.1.4.16 FIA_UAU.5: Multiple Authentication Mechanisms

### FIA_UAU.5.1

[^]: 2 This applies to Galaxy Z Fold6.


<a id="page-41"></a><!-- page:41 -->

## FIA_UAU.5.2

1.

## 5.1.4.17 FIA_UAU.6/CREDENTIAL:Re-authenticating (Credential Change)

### FIA_UAU.6.1/CREDENTIAL

TheTSFshallre-authenticatetheuserviathePasswordAuthenticationFactorunderthe conditionsattemptedchangetoanysupported authenticationmechanisms.

## 5.1.4.18 FIA_UAU.6/LOCKED: Re-authenticating (TSF Lock)

#### FIA_UAU.6.1/LOCKED

TheTSFshallre-authenticatetheuserviaanauthenticationfactordefinedin FIA_UAU.5.1underthe conditionsTSF-initiated lock,user-initiatedlock,[noother conditions].

#### 5.1.4.19FIA_UAU.7:ProtectedAuthenticationFeedback

#### FIA_UAU.7.1

TheTSFshallprovideonlyobscuredfeedbacktothedevice'sdisplaytotheuserwhile the authentication is in progress.

## 5.1.4.20 FIA_UAU_EXT.1: Authentication for Cryptographic Operation

#### FIA_UAU_EXT.1.1

TheTSFshallrequiretheusertopresentthePasswordAuthenticationFactorpriorto decryptionofprotected data and encrypted DEKs,KEKs and[long-termtrusted channel key material, all software-based key storage] at startup.

## 5.1.4.21 FIA_UAU_EXT.2: Timing of Authentication

### FIA_UAU_EXT.2.1

The TSF shall allow[[

- ·enterpassword or supply biometric authentication factor to unlock

- ·makeemergencycalls

## SAMSUNG

The TSF shall provide password and [fingerprint, hybrid] to support user authentication.

TheTSFshall authenticateanyuser'sclaimedidentityaccordingtothe[followingrules:

- Passwords

- Can be used at any time

- Biometric

- O Can onlybeused

- ■ Whenthereisanenrolledbiometric,

- When the user enables the allow biometrics for unlock feature,

- ■ Thenon-critical biometricfailedlimithasnotbeenreached,and

- At device lock screen (not at the first lock screen after reboot/power-up)

- Hybrid

- For work environments unlock and hybrid authentication factor configured by O the user


<a id="page-42"></a><!-- page:42 -->

- ·receive calls

- ·takepicturesandscreenshots(automaticallynamedandstoredinternallybythe TOE)

- ·seenotifications

- ·configuresound/vibrate/mute

- ·setthevolume(up and down)forvarioussound categories

- AlwaysonDisplay

- ·Flashlight

- ·Donotdisturbtoggle

- ·Autorotate

- ·Sound (on, mute, vibrate)

- ·Accessuserconfigured Edgeapplications(EdgeapplicationsnotavailableonTabS6)

】]onbehalfoftheusertobeperformedbeforetheuserisauthenticated.

#### FIA_UAU_EXT.2.2

TheTSF shall require each usertobe successfully authenticated before allowing any otherTSF-mediatedactionsonbehalfofthatuser.

### 5.1.4.22FIA_UAU_EXT.4:SecondaryUserAuthentication

## FIA_UAU_EXT.4.1

TheTSFshallprovideasecondaryauthenticationmechanismforaccessingEnterprise applicationsandresources.Thesecondaryauthenticationmechanismshall control the encryption of protected and sensitive data belonging toEnterprise applications and shared resources.

## FIA_UAU_EXT.4.2

TheTSFshallrequiretheusertopresentthesecondaryauthenticationfactorpriorto decryptionofEnterpriseapplicationdataandEnterprisesharedresourcedata.

## 5.1.4.23 FIA_X509_EXT.1:Validation of Certificates

### FIA_X509_EXT.1.1

The TSF shall validate certificates in accordancewith the following rules:

- RFC5280certificatevalidationandcertificatepathvalidation

- ThecertificatepathmustterminatewithacertificateintheTrustAnchorDatabase

- TheTSFshall validate a certificatepath by ensuring the presenceof the basicConstraints extension, that the CA flag is set to TRUE for all CA certificates, and that any path constraints are met.

- The TSF shall validate that any CA certificate includes caSigning purpose in thekey usage field

- TheTSFshallvalidatetherevocationstatusofthecertificateusing[ocsPas specifiedinRFC6960(forTLS,HTTPS,EAP-TLS,IPsec),CRLasspecifiedinRFC8603 (forTLS,HTTPS)).

- The TSF shall validate the extendedKeyUsage field according to the following rules:

![](figures/p0042_fig0.png)


<a id="page-43"></a><!-- page:43 -->

#### FIA_X509_EXT.1.2

TheTSFshallonlytreatacertificateasaCAcertificateifthebasicConstraintsextension ispresentand theCAflagissettoTRUE.

### 5.1.4.24MOD_WLANC_V1.0:FIA_X509_EXT.1/WLAN:X.509CertificateValidation

#### FIA_X509_EXT.1.1/WLAN

The TSF shall validate certificates for EAP-TLS in accordance with the following rules:

- RFC5280certificatevalidationandcertificatepathvalidation

- ThecertificatepathmustterminatewithacertificateintheTrustAnchorDatabase

- The TSF shall validate a certificate path by ensuring the presence of the basicConstraintsextensionandthattheCAflagissettoTRUEforallCAcertificates

- TheTSF shall validate the extendedKeyUsage field according to thefollowing rules:

- purpose (id-kp 1 with OlD 1.3.6.1.5.5.7.3.1) in the extendedKeyUsage field

- ClientcertificatespresentedforTLSshallhavetheClientAuthenticationpurpose (id-kp 2 with OlD 1.3.6.1.5.5.7.3.2) in the extendedKeyUsage field.

### FIA_X509_EXT.1.2/WLAN

TheTSFshallonlytreatacertificateasaCAcertificateifthebasicConstraintsextension ispresent and theCAflagissettoTRUE.

#### 5.1.4.25FIA_X509_EXT.2:X.509CertificateAuthentication

#### FIA_X509_EXT.2.1

TheTSFshalluseX.509v3certificatesasdefinedbyRFC5280tosupportauthentication for mutually authenticated TLS as defined in the Package for Transport Layer Security, HTTPS,[IPsecinaccordancewiththePP-ModuleforVPNClient],and[noadditional uses].

#### FIA_X509_EXT.2.2

When theTSF cannotestablish a connection to determine thevalidity of a certificate, theTSFshall[notacceptthecertificate].

![](figures/p0043_fig0.png)

- O Certificatesusedfortrustedupdatesandexecutablecodeintegrityverification shall have the Code Signing purpose (id-kp 3 with OlD 1.3.6.1.5.5.7.3.3) in the extendedKeyUsagefield

- purpose (id-kp 1 with OID 1.3.6.1.5.5.7.3.1) in the extendedKeyUsage field

- Server certificatespresentedfor ESTshall have the CMC RegistrationAuthority O (RA) purpose (id-kp-cmcRA with OID 1.3.6.1.5.5.7.3.28) in the extendedKeyUsage field.[conditional]

- Client certificates presented for TLS shall have the Client Authentication purpose (id-kp 2 with OID 1.3.6.1.5.5.7.3.2) in the EKU field.

- OCSP certificates presented for OcSP responses shall have the OCSP Signing O purpose (id-dp 9 with OID 1.3.6.1.5.5.7.3.9) in the EKU field. [conditional]


<a id="page-44"></a><!-- page:44 -->

## 5.1.4.26 MOD_WLANC_V1.0: FIA_X509_EXT.2/WLAN:X.509 Certificate Authentication(EAP-TLS for WLAN)

#### FIA_X509_EXT.2.1/WLAN

The TSF shall use X.509v3 certificates as defined by RFC 5280 to support authentication for EAP-TLS exchanges.

## 5.1.4.27FIA_X509_EXT.3:RequestValidation ofCertificates

### FIA_X509_EXT.3.1

The TSF shall provide a certificate validation service to applications.

#### FIA_X509_EXT.3.2

The TSF shall respond to the requesting application with the success orfailure of the validation.

### 5.1.4.28 MOD_WLANC_V1.0: FIA_X509_EXT.6:CertificateStorage and Management

### FIA_X509_EXT.6.1/WLAN

The TSF shall [store and protect] to store and protect certificate(s) from unauthorized deletionandmodification.

#### FIA_X509_EXT.6.2/WLAN

TheTSFshall[providethecapabilityforauthorized administratorstoloadX.509v3 certificatesinto theToE]forusebytheTSF.

#### 5.1.5 Security Management (FMT)

## 5.1.5.1FMT_MOF_EXT.1: Management of Security Functions Behavior

### FMT_MOF_EXT.1.1

The TSF shall restrict the ability to perform the functions in column 3 of Table 8 SecurityManagement Functionsto the user.

#### FMT_MOF_EXT.1.2

The TSF shall restrict the ability to perform the functions in column 5 of Table 8 Security Management Functions to the administrator when the device is enrolled and according to the administrator-configured policy.

## 5.1.5.2FMT_SMF.1:Specification of Management Functions

### FMT_SMF.1.1

The TSF shall be capable of performing the functions in column 2 of Table 8-Security ManagementFunctions.


<a id="page-45"></a><!-- page:45 -->

![](figures/p0045_fig0.png)

| Management Function | lemented Mandatory = M Implemented = I | User Only Admin | Admin Only |
| --- | --- | --- | --- |
| 1. configure password policy: a.minimum password length b. minimum password complexity c.maximum password lifetime The administratorcan configure the required password characteristics(minimumlength, complexity,and lifetime)usingtheMDMAPls. There are distinct settings for the passwords used to unlock the personal and work profiles. Length:anintegervalue of characters(0=nominimum) Complexity:Unspecified,Something,Numeric,Alphabetic,Alphanumeric,Complex. Lifetime:aninteger value of days(0=nomaximum) | M | M | M |
| 2. configure session locking policy: a. screen-lockenabled/disabled b. screenlocktimeout C. numberofauthenticationfailures The administrator can configure the session lockingpolicy using theMDM APls.There are distinctsettingsforpersonal andworkprofileinactivity. Theusercan alsoadjusteachofthesessionlockingpoliciesforthepersonalandwork profile;however,if setby the administrator,theuser can only seta more restrictive policy (e.g., setting the device to allow fewer authentication failures than configured by the administrator). | M | M | M |
| Authentication failures:an integer number (O = no limit) 3. enable/disabletheVPNprotection: a.across device b. onaper-appbasis, c. onaper-groupof applicationsprocessesbasis The user can configure and then enable the TOE's VPN to protect traffic across the entire | M |  |  |
| 4.enable/disable[NFC3,Bluetooth,Wi-Fi,and cellularradios] The administrator can disable the radios using the TOE's MDM APls.Once disabled,a user cannotenabletheradio.Theadministratorcannotfullydisable/restrictcellularvoice capabilities. The TOE's radios operate at frequencies of 2.4 GHz (NFC/Bluetooth), 2.4/5 GHz (Wi-Fi),and 850 MHz (4G/LTE). | M |  |  |

![](figures/p0045_fig1.png)


<a id="page-46"></a><!-- page:46 -->

![](figures/p0046_fig0.png)

| Management Function | Mandatory = M Implemented = I | Admin | Admin Only |
| --- | --- | --- | --- |
| 5. enable/disable [camera, microphone]: a.across device d. noothermethod Anadministratormay configure theTOE(throughanMDMagentutilizingtheMDMAPls) toturnoffthecamera andormicrophones.Iftheadministratorhasdisabledeitherthe camera orthe microphones,then the user cannotuse those capture devices. The administrator can also disable the use of the camera or microphone inside a work profile without affecting access to those devices when outside the work profile. | M |  |  |
| 6.transition to thelocked state Both users and administrators (using the MDM APls) can transition the TOE into a locked state. | M | M |  |
| 7.TSF wipe of protected data Both users and administrators (using the MDM APls) can force the TOEto perform a full wipe (factory reset) of data. | M | M |  |
| 8. configure application installation policy by: restrictingthesourcesofapplications b. specifyingasetofallowed applicationsbased on[applicationname,developer signature](anapplicationwhitelist) C. denyinginstallationofapplications TheadministratorusingtheTOE'sMDMAPlscanconfiguretheTOEso thatapplications cannotbeinstalled and can alsoblockthe useofthe GooglePlayStore.There are distinct settingsfordisablingtheinstallationofapplicationsforthepersonal andworkprofile. | M | M | M |
| 9.import keys/secrets into the secure key storage Both users and administrators (using the MDM APls) can import secret keys into the securekey storage. | M |  |  |
| 10.destroyimportedkeys/secrets and[nootherkeys/secrets]inthe securekeystorage Bothusers and administrators(usingtheMDM APls)can destroy secretkeysin the secure key storage. | M |  |  |
| 11. import X.509v3 certificates into the Trust Anchor Database Both users and administrators(using theMDM APls)canimportX.509v3 certificates into theTrustAnchorDatabase. | M | M |  |
| 12. remove imported X.509v3 certificates and [default X.509v3 certificates] in the Trust Anchor Database Bothusers and administrators(usingtheMDM APls)canremoveimported X.509v3 certificatesfromtheTrustAnchorDatabaseaswell asdisable anyoftheTOE'sdefault Root CA certificates (in the latter case, the CA certificate still resides in the TOE's read-only system partition;however,theTOEwill treat that Root CA certificate and any certificate chainingtoitasuntrusted). | M |  |  |

![](figures/p0046_fig1.png)


<a id="page-47"></a><!-- page:47 -->

| Management Function | Mandatory = M Implemented = I dw | Admin | Admin Only |
| --- | --- | --- | --- |
| 13.enroll the TOE in management TOE users can enroll the TOE in management according to the instructions specific to a given MDM. Presumably any enrollment would involve at least some user functions (e.g., install anMDMagentapplication)ontheTOEpriortoenrollment. | M |  |  |
| 14.remove applications Bothusersand administrators(usingtheMDM APls) canuninstall userand administrator installedapplicationsinthepersonalprofileandapplicationsinsideaworkprofile. | M | M |  |
| 15.update systemsoftware Userscancheckforupdatesandcausethedevicetoupdateifanupdateisavailable.An administrator can useMDMAPlstoquerytheversionof theTOEandquerytheinstalled applications and an MDM agent on the TOE could issue pop-ups, initiate updates, block communication, etc.until any necessary updates are completed. Note that the system software coversthe entiremobiledevice(including all workprofilesoftware). | M | M |  |
| 16.install applications Bothusersand administrators(usingtheMDMAPls)caninstallapplicationsinthe personal profile and applications inside a work profile. Only administrators (using the MDM APis) can specify to install applications in a Knox Separated Apps folder. | M | M |  |
| 17.removeEnterpriseapplications Bothusersand administrators(usingtheMDMAPis) canuninstall user and administrator installedapplicationsinthepersonalprofileand applicationsinsideaworkprofile. Applicationsinstalledwithin theworkprofile aremarked asEnterprise(work) applications | M | M |  |
| 18.enable/disable display notificationin thelocked state of: f.all notifications TOEuserscanconfiguretheTOEtoallowordisallownotificationswhileinalockedstate. | M |  |  |
| 19.enabledata-atrestprotection TheToEalwaysencryptsuserdatastorage. | M |  |  |
| 20.enable removablemedia's data-at-rest protection The administrator(using the MDM APls) can configure a removable media encryption policy (on supported devices4). Once enabled, the device will prompt a user to encrypt a newly inserted external SD cards (and the device will then encrypt any files present after whichthedevicecan use theSDCard).If theuser choosesnottoencryptthenewly insertedexternal SDcard,thenthedevicecannot accesstheSDCard.Iftheadministrator hassetthepolicytoforceencryptremovablemedia,thenthesettingsoptiontodecrypt theSDCardisgreyedoutand theusercannotdecrypttheSDCard. | M |  |  |

![](figures/p0047_fig0.png)


<a id="page-48"></a><!-- page:48 -->

![](figures/p0048_fig0.png)

| Management Function | Implemented Mandatory = M Implemented = I | User Only | Admin | Admin Only |
| --- | --- | --- | --- | --- |
| d. no othermethod | M |  |  |  |
|  | M |  |  |  |
| 23.configure whetherto allow/disallow establishment of a trusted channel if the peer/servercertificateisdeemedinvalid. |  |  |  |  |
| 24.enable/disable all data signaling over [assignment: list of externally accessible hardware ports] |  |  |  |  |
| 25.enable/disable[assignment:list of protocolswhere the device acts as a server] |  |  |  |  |
| 26. enable/disable developer modes Theadministrator(usingtheMDMAPls)candisableDeveloperMode. |  |  |  |  |
| 27.enable/disablebypassoflocaluserauthentication |  |  |  |  |
| 28.wipe Enterprise data The TOE work profile provides the ability to remove only Enterprise data versus user data. |  |  |  |  |
| 29. approve [selection: import, removal] by applications of X.509v3 certificates in the Trust Anchor Database |  |  |  |  |
| 30.configurewhetherto allow/disallowestablishmentof a trusted channelif theTSF cannotestablishaconnectiontodeterminethevalidityofacertificate |  |  |  |  |
| 31.enable/disable thecellular protocolsused to connect to cellularnetworkbasestations |  |  |  |  |
| 32.read audit logskept by the TSF |  |  |  |  |
| 33. configure [selection: certificate, public-key] used to validate digital signature on applications |  |  |  |  |
| 34. approve exceptions for shared use of keys/secrets by multiple applications |  |  |  |  |
| 35. approve exceptions for destruction of keys/secrets by applications that did not import the key/secret |  |  |  |  |
| 36.configure theunlockbanner The administrator (using the MDM APls) can define a banner of a maximum of 256 characters to be displayed while the TOE is locked. There is no method for the user to change the banner. |  |  |  |  |
| 37.configure the auditable items |  |  |  |  |
| 38. retrieve TSF-software integrity verification values |  |  |  |  |

![](figures/p0048_fig1.png)


<a id="page-49"></a><!-- page:49 -->

| Management Function | Management Function | Mandatory = M Implemented = I | User Only | Admin | Admin Only |
| --- | --- | --- | --- | --- | --- |
| 39.enable/disable a. USBmassstoragemode | 39.enable/disable a. USBmassstoragemode |  |  |  |  |
|  | 40. enable/disable backup of [selection: all applications, selected applications, selected groups of applications, configuration data] to [selection: locally connected system, remote system] |  |  |  |  |
| 41.enable/disable | a. Hotspotfunctionality authenticated by[pre-sharedkey], b. USBtetheringauthenticated by[passcode] The administrator (using the MDM APls) can disable the wireless hotspot and USB tethering. If enabled by the administrator (and supported by the device5), TOE users can configure: A Wi-Fihotspotwithapre-sharedkey A Bluetoothhotspotwith anotherdevice thathasbeensuccessfullycompleted a Bluetooth pairing (establishing a pre-shared key) A USB tetheringconnectionwhen the user hasfirst authenticated to the device (thetethering connectionwill bemaintained when the device locks,but initial |  |  |  |  |
| 42. approve exceptions for sharing data between[groups of applications] The TOE work profile and Knox Separated Apps folder provide separation between groups of application processes along with the ability to control the ability to share data between thesegroups | 42. approve exceptions for sharing data between[groups of applications] The TOE work profile and Knox Separated Apps folder provide separation between groups of application processes along with the ability to control the ability to share data between thesegroups |  |  |  |  |
|  | 43. place applications into application process groups based on [creating a Knox SeparatedAppsfolder] |  |  |  |  |
|  | 44.unenroll the TOEfrom management |  |  |  |  |
| 45.Enable/disable theAlwaysOnVPNprotection a. across device C. | b. on aper-appbasis, onaper-groupofapplicationsprocessesbasis] |  |  |  |  |
| 46.revokeBiometrictemplate | 46.revokeBiometrictemplate |  |  |  |  |

![](figures/p0049_fig0.png)


<a id="page-50"></a><!-- page:50 -->

![Table8-SecurityManagementFunctions](figures/p0050_fig0.png)
*Table8-SecurityManagementFunctions*

## 5.1.5.3 MOD_BT_CLI_V1.O:FMT_SMF_EXT.1/BT:Specification of ManagementFunctions (Bluetooth)

### FMT_SMF_EXT.1.1/BT

The TSF shall be capable of performing the following Bluetooth management functions:

![Table9-BluetoothSecurityManagementFunctions](figures/p0050_fig1.png)
*Table9-BluetoothSecurityManagementFunctions*

| ManagementFunction Mandatory = M Implemented = I | ManagementFunction Mandatory = M Implemented = I | Implemented | User Only | Admin | Admin Only |
| --- | --- | --- | --- | --- | --- |
| BT1. | ConfiguretheBluetoothtrusted channel. Disable/enabletheDiscoverable(forBR/EDR)andAdvertising(forLE) modes; | M |  |  |  |
| BT2. | Change the Bluetooth device name(separately forBR/EDR and LE); |  |  |  |  |
| BT3. | Provide separate controls for turning the BR/EDR and LE radios on and off; |  |  |  |  |
| BT4. | Allow/disallowthefollowingadditionalwirelesstechnologiestobeusedwith Bluetooth:[NFC]; |  |  |  |  |
| Wi-FiDirectservicestotransferfilescanbeenabled/disabledbythe admin.NFCcan bedisabled andso unabletobeusedforBluetoothpairing. | Wi-FiDirectservicestotransferfilescanbeenabled/disabledbythe admin.NFCcan bedisabled andso unabletobeusedforBluetoothpairing. |  |  |  |  |
| BT5. | Configure allowable methods of Out of Band pairing (for BR/EDR and LE); |  |  |  |  |
| BT6. | Disable/enable the Discoverable (for BR/EDR) and Advertising (for LE) modes separately; |  |  |  |  |
| BT7. | Disable/enable the Connectablemode(forBR/EDR and LE); |  |  |  |  |
| BT8. | Disable/enable the Bluetooth[assignment: list of Bluetooth service and/or profiles available on the OS (forBR/EDRand LE)]; |  |  |  |  |
| BT9. | Specify minimum level of security for each pairing (for BR/EDR and LE); |  |  |  |  |

## 5.1.5.4 MOD_WLANC_ V1.0: FMT_SMF_EXT.1/WLAN: Specification of Management Functions (WLAN Client)

### FMT_SMF_EXT.1.1/WLAN

The TSF shall be capable of performing the following management functions:

![](figures/p0050_fig2.png)


<a id="page-51"></a><!-- page:51 -->

![Table10-WLANSecurityManagementFunctions](figures/p0051_fig0.png)
*Table10-WLANSecurityManagementFunctions*

| ManagementFunction Implemented = 1 | Mandatory = M | mplemented | User Only | Admin | Admin Only |
| --- | --- | --- | --- | --- | --- |
| WL1. a. b. | configure security policy for each wireless network: [specify theCA(s)fromwhichtheTSFwill acceptWLAN authentication server certificate(s)] security type | M |  | M |  |
| WL2. | specify wireless networks(SSiDs)to which the TSFmay connect; | M |  | M |  |
| WL3. | enable/disabledisablewirelessnetworkbridgingcapability(forexample, bridging a connection between theWLAN and cellular radios to function as a hotspot) authenticated by [pre-shared key] | M |  | M |  |
| WL4. | enable/disable certificaterevocationlist checking; |  |  |  |  |
| WL5. | disable ad hocwireless client-to-client connection capability; |  |  |  |  |
| WL6. | disableroamingcapability |  |  |  |  |
| WL7. WL8. | enable/disableIEEE802.1Xpre-authentication loadingX.509 certificatesinto theTOE |  |  |  |  |
| WL9. | revokeX.509certificatesloadedintotheTOE |  |  |  |  |
| WL10. a. b. | enable/disable and configurePMKcaching set the amount of time (in minutes) for which PMK entries are cached set the maximum number ofPMKentries that canbe cached |  |  |  |  |

### 5.1.5.5 MOD_VPNC_V2.4:FMT_SMF.1/VPN:Specification of Management Functions-VPN

#### FMT_SMF.1.1/VPN

The TSF shall be capable of performing the following management functions:

| ManagementFunction | ManagementFunction | Mandatory = M Implemented = I | User Only | Admin Only |
| --- | --- | --- | --- | --- |
| VPN1. | SpecifyVPNgatewaystouseforconnections |  |  |  |
| VPN2. | SpecifyIPsecVPNClientstouseforconnections |  |  |  |
| VPN3. | SpecifyIPsec-capable network devices to usefor connections |  |  |  |
| VPN4. | Specify client credentialstobe used for connections |  |  |  |
| VPN5. | Configurethereferenceidentifier of thepeer |  |  |  |
| VPN6. | [any additional VPNmanagementfunctions] |  |  |  |

### 5.1.5.6FMT_SMF_EXT.2: Specification of Remediation Actions

#### FMT_SMF_EXT.2.1

The TSF shall offer[

- wipe of protected data

- wipeofsensitivedata


<a id="page-52"></a><!-- page:52 -->

- removeEnterpriseapplications

- removealldevice-storedEnterpriseresourcedata

- removeEnterprisesecondaryauthenticationdata

] upon unenrollment and [no other triggers].

### 5.1.5.7FMT_SMF_EXT.3: Current Administrator

#### FMT_SMF_EXT.3.1

The TSF shall provide a mechanism that allows users to view a list of currently authorizedadministratorsandthemanagementfunctionsthateachadministratoris authorized to perform.

#### 5.1.6 Protection of the TSF (FPT)

### 5.1.6.1FPT_AEX_EXT.1: Application Address Space Layout Randomization

#### FPT_AEX_EXT.1.1

TheTSFshall provide address spacelayoutrandomizationASLRto applications.

## FPT_AEX_EXT.1.2

The base address of any user-space memory mapping will consist of at least 8 unpredictablebits.

## 5.1.6.2 FPT_AEX_EXT.2: Memory Page Permissions

#### FPT_AEX_EXT.2.1

The TSF shall be able to enforce read, write, and execute permissions on every page of physical memory.

### 5.1.6.3 FPT_AEX_EXT.3:Stack Overflow Protection

### FPT_AEX_EXT.3.1

TSF processes that execute in a non-privileged execution domain on the application processor shall implement stack-based buffer overflow protection.

## 5.1.6.4FPT_AEX_EXT.4: Domain Isolation

### FPT_AEX_EXT.4.1

The TSF shall protect itself from modification by untrusted subjects.

#### FPT_AEX_EXT.4.2

TheTSFshallenforceisolationofaddressspacebetweenapplications.

## 5.1.6.5 FPT_AEX_ EXT.5: Kernel Address Space Layout Randomization

### FPT_AEX_EXT.5.1

The TSF shall provide address space layout randomization (ASLR) to the kernel.

### FPT_AEX_EXT.5.2

The base address of any kernel-space memory mapping will consist of [6] unpredictable bits.

## 5.1.6.6FPT_AEX_EXT.6:Write or Execute Memory Page Permissions

### FPT_AEX_EXT.6.1

## SAMSUNG


<a id="page-53"></a><!-- page:53 -->

The TSFshall prevent write and execute permissions from being simultaneously granted to any page of physical memory [excluding memory used forJIT (just-in-time) compilation and memory allocatedwith mmap].

## 5.1.6.7 FPT_BBD_EXT.1:ApplicationProcessor Mediation

#### FPT_BBD_EXT.1.1

The TSFshall prevent code executing on any baseband processor(BP)from accessing application processor (AP) resources except when mediated by the AP.

## 5.1.6.8 MOD_CPP_BIO_V1.1:FPT_BDP_EXT.1: Biometric data processing

### FPT_BDP_EXT.1.1

ProcessingofplaintextbiometricdatashallbeinsidetheTEEinruntime.

### FPT_BDP_EXT.1.2

Transmission of plaintext biometric data between the capture sensor and the TEE shall be isolated from the main computer operating system on the TSF in runtime.

### 5.1.6.9FPT_JTA_EXT.1: JTAG Disablement

#### FPT_JTA_EXT.1.1

TheTSF shall[control accessby a signingkey] to JTAG.

## 5.1.6.10 FPT_KST_EXT.1 & MOD_CPP_BIO_V1.1/FPT_KST_EXT.1: Key Storage

### FPT_KST_EXT.1.1

TheTSF shall not store any plaintext key material or biometric data in readable nonvolatile memory.

### 5.1.6.11FPT_KST_EXT.2 & MOD_CPP_BIO_V1.1/FPT_KST_EXT.2:NoKey Transmission

### FPT_KST_EXT.2.1

securityboundary of theTOE.

## 5.1.6.12 FPT_KST_EXT.3: No Plaintext Key Export

### FPT_KST_EXT.3.1

The TSF shall ensure it is not possible for the TOE user(s) to export plaintext keys.

### 5.1.6.13 FPT_NOT_EXT.1:Self-Test Notification

#### FPT_NOT_EXT.1.1

TheTSFshall transition tonon-operational mode and[forceUser authenticationfailure] when the following types of failures occur:

- failures of the self-test(s)

- TSF software integrity verification failures

- [no other failures].

## 5.1.6.14 MOD_CPP_BIO_V1.1/FPT_PBT_EXT.1: Protection of biometric template

![](figures/p0053_fig0.png)


<a id="page-54"></a><!-- page:54 -->

The TSF shall protect the biometric template [using a password as an additional factor].

## 5.1.6.15 FPT_STM.1: Reliable time stamps

#### FPT_STM.1.1

The TSF shall be able to provide reliable time stamps for its own use.

## 5.1.6.16 FPT_TST_EXT.1: TSF Cryptographic Functionality Testing

### FPT_TST_EXT.1.1

The TSF shall run a suite of self-tests during initial start-up (on power on) to demonstrate the correct operation of all cryptographic functionality.

## (WLAN Client)

## FPT_TST_EXT.3.1/WLAN

The [ToE platform] shall run a suite of self-tests during initial start-up (on power on) to demonstrate the correct operation of the TSF.

### FPT_TST_EXT.3.2/WLAN

The[ToEplatform] shall provide the capability to verify the integrity of stored TSF executablecodewhenitisloadedforexecutionthroughtheuseoftheTSF-provided cryptographic services.

## 5.1.6.18 MOD_VPNC_V2.4: FPT_TST_EXT.1/VPN: TSF Self-Test (VPN Client)

### FPT_TST_EXT.1.1/VPN

The[ToE Platform] shall run a suite of self-tests during initial start-up(on power on) to demonstratethecorrectoperationoftheTSF.

## FPT_TST_EXT.1.2/VPN

The [TOE, TOE Platform] shall provide the capability to verify the integrity of stored TSF executable code when it is loaded for execution through the use of the[cryptographic signature and hash for integrity].

## 5.1.6.19 FPT_TST_EXT.2/PREKERNEL: TSF Integrity Checking (Pre-Kernel)

#### FPT_TST_EXT.2.1/PREKERNEL

The TSF shall verify the integrity of the bootchain up through the Application Processor OSkernelstoredinmutablemediapriortoitsexecutionthroughtheuseof[an immutablehardwarehashofanasymmetrickey].

## 5.1.6.20 FPT_TST_EXT.2/POSTKERNEL: TSF Integrity Checking (Post-Kernel)

### FPT_TST_EXT.2.1/POSTKERNEL

The TSF shall verify the integrity of [[the/system partitionJ], stored in mutable media priortoitsexecution through theuse of [hardware-protected hash].

## 5.1.6.21 FPT_TUD_EXT.1: Trusted Update: TSF Version Query

### FPT_TUD_EXT.1.1

The TSFshall provide authorized users the ability to query the current version of the TOEfirmware/software.

## SAMSUNG


<a id="page-55"></a><!-- page:55 -->

#### FPT_TUD_EXT.1.2

The TSF shall provide authorized users the ability to query the current version of the hardwaremodelofthedevice.

#### FPT_TUD_EXT.1.3

The TSF shall provide authorized users the ability to query the current version of installed mobile applications.

## 5.1.6.22FPT_TUD_EXT.2:TSFUpdateVerification

#### FPT_TUD_EXT.2.1

TheTSFshall verify softwareupdatestotheApplicationProcessorsystem software and configuration]]usinga digital signatureverified bythemanufacturer trustedkeyprior to installing those updates.

#### FPT_TUD_EXT.2.2

The TSF shall [update only by verified software] the TSF boot integrity [key, hash].

#### FPT_TUD_EXT.2.3

[matches an immutable hardware public key].

## 5.1.6.23 FPT_TUD_EXT.3: Application Signing

### FPT_TUD_EXT.3.1

The TSF shall verify mobile application software using a digital signature mechanism prior to installation.

## 5.1.6.24FPT_TUD_EXT.6:Trusted UpdateVerification

### FPT_TUD_EXT.6.1

TheTSFshallverifythatsoftwareupdatestotheTSFareacurrentorlaterversionthan thecurrentversionoftheTSF.

#### 5.1.7 TOE Access (FTA)

### 5.1.7.1 FTA_SSL_EXT.1:TSF-and User-initiated Locked State

### FTA_SSL_EXT.1.1

The TSF shall transition to a locked state after a time interval of inactivity.

## FTA_SSL_EXT.1.2

TheTSFshalltransitiontoalockedstateafterinitiationbyeithertheuserorthe administrator.

### FTA_SSL_EXT.1.3

The TSF shall, upon transitioning to the locked state, perform the following operations:

- clearing or overwriting display devices, obscuring the previous contents;

- [no other actions].

## 5.1.7.2 FTA_TAB.1: Default TOE Access Banners

## FTA_TAB.1.1

## SAMSUNG


<a id="page-56"></a><!-- page:56 -->

Before establishing a user session, the TSF shall display an advisory warning message regardingunauthorized useof theTOE.

### 5.1.7.3MOD_WLANC_V1.0: FTA_WSE_EXT.1: Wireless Network Access

#### FTA_WSE_EXT.1.1

TheTSFshall be ableto attempt connectionsonlytowireless networks specified as

#### 5.1.8 Trusted Path/Channels (FTP)

## 5.1.8.1 MOD_BT_V1.0:FTP_BLT_EXT.1:Bluetooth Encryption

#### FTP_BLT_EXT.1.1

The TSFshall enforce theuse of encryption when transmitting data over the Bluetooth trusted channelforBR/EDRand[LE].

#### FTP_BLT_EXT.1.2

The TSF shall use key pairs per FCS_CKM_EXT.8 for Bluetooth encryption.

### 5.1.8.2 MOD_BT_V1.0: FTP_BLT_EXT.2: Persistence of Bluetooth Encryption

## FTP_BLT_EXT.2.1

The TSFshall [restart encryption] if the remote device stops encryption while connected to the TOE.

### 5.1.8.3MOD_BT_V1.0: FTP_BLT_EXT.3/BR:Bluetooth Encryption Parameters (BR/EDR)

#### FTP_BLT_EXT.3.1/BR

The TSF shall set the minimum encryption key size to [128 bits] for [BR/EDR] and not negotiateencryptionkeysizessmallerthantheminimumsize.

## 5.1.8.4 MOD_BT_V1.0: FTP_BLT_EXT.3/LE: Bluetooth Encryption Parameters (LE)

### FTP_BLT_EXT.3.1/LE

The TSF shall set the minimum encryption key size to [128 bits] for [LE] and not negotiate encryptionkey sizes smaller than the minimum size.

### 5.1.8.5FTP_ITC_EXT.1: Trusted Channel Communication

### FTP_ITC_EXT.1.1

The TSF shall use

- 802.11-2012 in accordance with the PP-Module for WLAN Clients, version 1.0,

- 802.1X in accordance with the PP-Module for WLAN Clients, version 1.0,

- EAP-TLSinaccordancewiththePP-ModuleforWLANClients,version1.0,

- mutually authenticated TLS as defined in the Package for Transport Layer Security, version 1.1

## ]pue

- IPsecin accordancewith thePP-ModuleforVPNClient,version2.4,

- HTTPS

J protocols to provide a communication channel between itself and another trusted IT product that is logically distinct from other communication channels, provides assured

![](figures/p0056_fig0.png)


<a id="page-57"></a><!-- page:57 -->

identification of its end points, protects channel data from disclosure, and detects modificationofthechanneldata.

#### FTP_ITC_EXT.1.2

TheTSFshall permit theTSFtoinitiatecommunicationvia thetrustedchannel.

## FTP_ITC_EXT.1.3

TheTSFshall initiate communicationvia the trusted channel forwirelessaccesspoint connections, administrative communication, configured enterprise connections, and [no otherconnections].

### FTP_ITC.1.1/WLAN

TheTSFshalluse802.11-2012,802.1X,and EAP-TLS toprovide atrusted communication channel between itself and a wireless accesspoint that islogically distinct from other communication channels and provides assured identification of its end points and protection of the channel data from modification or disclosure.

#### FTP_ITC.1.2/WLAN

TheTSFshallpermittheTSFtoinitiatecommunicationviathetrustedchannel.

### FTP_ITC.1.3/WLAN

The TSF shall initiate communication via the trusted channel for wireless access point connections.

### 5.2 TOE Security Assurance Requirements

TheSARsareasspecifiedinPart3oftheCommonCriteria.NotethattheSARshaveeffectivelybeen refined with the assurance activities explicitly defined in association with both the SFRs and SARs.

### 5.2.1 Development (ADV)

| 5.2.1.1 | 1ADV_FSP.1:BasicFunctional Specification |
| --- | --- |
| ADV_FSP.1.1d | ADV_FSP.1.1d |
|  | The developer shall provide a functional specification. |
| ADV_FSP.1.2d | ADV_FSP.1.2d |
|  | The developer shall provide a tracing from the functional specification to the SFRs. |
| ADV_FSP.1.1c | ADV_FSP.1.1c |
|  | ThefunctionalspecificationshalldescribethepurposeandmethodofuseforeachSFR- enforcingandSFR-supportingTSFl. |
| ADV_FSP.1.2C | ADV_FSP.1.2C |
|  | The functional specification shall identify all parameters associated with each SFR- enforcing and SFR-supporting TSFl. |
| ADV_FSP.1.3C | ADV_FSP.1.3C |
|  | The functional specification shall provide rationalefor theimplicit categorization of interfaces as SFR-non-interfering. |
| ADV_FSP.1.4c | ADV_FSP.1.4c |
|  | The tracing shall demonstrate that theSFRs trace to TSFlsin the functional specification. |
| ADV_FSP.1.1e | ADV_FSP.1.1e |

## SAMSUNG


<a id="page-58"></a><!-- page:58 -->

#### ADV_FSP.1.2e

The evaluator shall determine that the functional specification is an accurate and complete instantiation of the SFRs.

#### 5.2.2 Guidance Documents (AGD)

## 5.2.2.1 AGD_OPE.1: Operational User Guidance

#### AGD_OPE.1.1d

#### AGD_OPE.1.1c

#### AGD_OPE.1.2C

### AGD_OPE.1.3C

### AGD_OPE.1.4c

#### AGD_OPE.1.5c

### AGD_OPE.1.6c

### AGD_OPE.1.7C

### AGD_OPE.1.1e

Theevaluatorshallconfirmthattheinformationprovidedmeetsallrequirementsfor contentandpresentationofevidence.

## 5.2.2.2 AGD_PRE.1: Preparative Procedures

#### AGD_PRE.1.1d

The developer shall provide operational user guidance.

The operational user guidance shall describe,for each user role, the user-accessible functions and privileges that should be controlled in a secure processing environment, includingappropriatewarnings.

The operational userguidance shall describe,for each user role,how to use the available interfacesprovided by theTOEin a securemanner.

Theoperationaluserguidanceshalldescribe,foreachuserrole,theavailablefunctions and interfaces, in particular all security parameters under the control of the user, indicating secure values as appropriate.

The operational user guidance shall, for each user role, clearly present each type of security-relevanteventrelativetotheuser-accessiblefunctionsthatneed tobe performed, including changing the security characteristics of entities under the control of the TSF.

implicationsformaintainingsecureoperation.

The operational userguidance shall,for each userrole,describe the security measures tobefollowed in order to fulfill the security objectives for the operational environment as describedin theST.

The operational user guidance shall be clear and reasonable.

The developer shall provide the TOE, including its preparative procedures.

### AGD_PRE.1.1c

## SAMSUNG

Theevaluatorshallconfirmthattheinformationprovidedmeetsallrequirementsfor contentandpresentationofevidence.


<a id="page-59"></a><!-- page:59 -->

#### AGD_PRE.1.2C

### AGD_PRE.1.1e

### AGD_PRE.1.2e

The evaluator shall apply the preparative procedures to confirm that the TOE can be prepared securely for operation.

#### 5.2.3 Life-cycle Support (ALC)

## 5.2.3.1 ALC_ CMC.1: Labelling of the TOE

> [!NOTE]
> #### ALC_CMC.1.1d
> The developer shall provide the TOE and a reference for theTOE.
> ### ALC_CMC.1.1c
> TheTOEshallbelabelledwithitsuniquereference.
> ### ALC_CMC.1.1e
> Theevaluatorshallconfirmthattheinformationprovidedmeetsallrequirementsfor contentandpresentationofevidence.

## 5.2.3.2 ALC_CMS.1: TOE CM Coverage

### ALC_CMS.1.1d

## ALC_CMS.1.1c

### ALC_CMS.1.2C

#### ALC_CMS.1.1e

The evaluator shall confirm that the information provided meets all requirements for contentandpresentationofevidence.

### 5.2.3.3 ALC_TSU_EXT.1: Timely Security Updates

#### ALC_TSU_EXT.1.1d

made to the TOE.

### ALC_TSU_EXT.1.1c

The description shall include the process for creating and deploying security updates for the TOE software.

### ALC_TSU_EXT.1.2C

## SAMSUNG

The developer shall provide a configuration list for the TOE.

The configuration list shall include the following: the TOE itself; and the evaluation evidencerequiredby theSARs.

The configuration list shall uniquely identify the configuration items.

Thepreparativeprocedures shall describeall thesteps necessaryforsecure acceptance of the delivered ToE in accordance with the developer's delivery procedures.

Thepreparativeproceduresshalldescribeallthestepsnecessaryforsecureinstallation of the TOE and forthe securepreparation of the operational environment in accordance with the security objectives for the operational environment as described in the ST.

The evaluator shall confirm that the information provided meets all requirements for contentandpresentationofevidence.


<a id="page-60"></a><!-- page:60 -->

The description shall express the time window as the length of time,in days,between public disclosure of a vulnerability and the public availability of security updates to the TOE.

#### ALC_TSU_EXT.1.3C

The description shall include the mechanisms publicly available for reporting security issuespertaining to theTOE.

#### ALC_TSU_EXT.1.4C

The description shall include where users can seek information about the availability of new updates including details (e.g. CVE identifiers) of the specific public vulnerabilities corrected by each update.

### ALC_TSU_EXT.1.1e

The evaluator shall confirm that the information provided meets all requirements for contentandpresentationofevidence.

#### 5.2.4 Tests (ATE)

## 5.2.4.1 ATE_IND.1: Independent Testing - sample

> [!NOTE]
> ### ATE_IND.1.1d
> The developer shall provide the TOE for testing.
> #### ATE_IND.1.1c
> The TOE shall be suitable for testing.
> ### ATE_IND.1.1e
> Theevaluatorshall confirmthattheinformationprovidedmeetsall requirementsfor contentandpresentation ofevidence.
> ### ATE_IND.1.2e
> The evaluator shall test a subset of the TSF to confirm that the TSF operates as specified.

#### 5.2.5 Vulnerability Assessment (AVA)

## 5.2.5.1AVA_VAN.1: Vulnerability Survey

> [!NOTE]
> #### AVA_VAN.1.1d
> The developer shall provide the TOE for testing.
> #### AVA_VAN.1.1c
> The TOE shall be suitable for testing.
> ### AVA_VAN.1.1e
> The evaluator shall confirm that theinformation provided meets all requirements for contentandpresentationofevidence.
> #### AVA_VAN.1.2e
> The evaluator shall perform a search of public domain sources to identify potential vulnerabilitiesin theTOE.
> ### AVA_VAN.1.3e
> The evaluator shall conduct penetration testing, based on the identified potential vulnerabilities,to determine that the TOE is resistant to attacks performed by an attacker possessing Basic attack potential.


<a id="page-61"></a><!-- page:61 -->

![](figures/p0061_fig0.png)

## TOE Summary Specification

This chapter describes the security functions:

- Security audit

- Cryptographic support

- User data protection

- Identificationandauthentication

- Securitymanagement

- Protection oftheTSF

- TOE access

- Trustedpath/channels

## 6.1 Security Audit

### FAU_GEN.1

TOE provides several distinct mechanisms for Security Audit logging - one introduced via KNoX APls, and one introduced from mainline AOsP - Security Log

(https://developer.android.com/reference/android/app/admin/SecurityLog). Some events might only be audited by one of these systems, so the client is encouraged to monitor both. Section 5.1 of the AdministratorGuide describesthefieldsinthe auditrecords.

The following table enumerates the events that the TOE audits including the mechanisms logging it. Requirements marked with "(O)" are from the Additional Auditable Events table of the PP_MDF_V3.3.

| Requirement | Audit Event | Content | Mechanism |
| --- | --- | --- | --- |
| Start-up and shutdown of the FAU_GEN.1 audit functions |  | KNOX |  |
| Alladministrativeactions |  | KNOX | FAU_GEN.1 |
| Start-up and shutdown of the OS and kernel |  | Security Log | FAU_GEN.1 |
| Insertion orremoval of removablemedia |  | Knox | FAU_GEN.1 |
| Failure of key generation activityfor authenticationkeys. |  | Security Log/Knox | FCS_CKM.1 |
| None |  |  | FCS_CKM_EXT.1 |
| None |  |  | FCS_CKM_EXT.5 |
| FCS_STG_EXT.1 Import or destruction of key. | Identity of key.Role and identity of requestor. |  | Security Log/Knox |
| Failure to verify integrity of stored key. |  | Identity of key being verified. Security Log/Knox | FCS_STG_EXT.3 |
| Show success and failure of storage encryptionforthe SD Card. |  | KNOX | FDP_DAR_EXT.1 |
| None |  |  | FDP_DAR_EXT.2 |
| Additionorremoval of FDP_STG_EXT.1 certificatefromTrustAnchor Database. |  | Subject name of certificate. | Security Log |
| FIA_X509_EXT.1 | Failure to validate X.509v3 certificate. | Reason for failure of validation. | KNOX |


<a id="page-62"></a><!-- page:62 -->

### MOD_BT_V1.0: FAU_GEN.1/BT

ThefollowingtableenumeratestheeventsthattheTOEauditsfromTable2:AuditableEventsof the

| Requirement | Audit Event | Content | Mechanism |
| --- | --- | --- | --- |
| FIA_BLT_EXT.1 | Failed user authorization of Bluetooth device. Faileduserauthorizationfor local BluetoothService. | User authorization decision (e.g., user rejected connection, incorrect pin entry). Bluetoothaddressandnameofdevice. Bluetoothprofile.Identityoflocalservice with[selection:profilename] | KNOX KNOX |
| FIA_BLT_EXT.2 | InitiationofBluetooth connection. | Bluetooth address and name of device. | KNOX |
| FIA_BLT_EXT.2 | Failure ofBluetoothconnection. | Reasonforfailure. | KNOX |

#### MOD_WLANC_V1.0:FAU_GEN.1/WLAN

The following table enumerates the events that theTOE audits fromTable 2: Auditable Events of the MOD_WLANC_V1.0.

| Requirement | Audit Event | Content | Mechanism |
| --- | --- | --- | --- |
|  | Failure to establish anEAP-TLSsession. | Reason for failure. | Security Log |
| FCS_TLSC_EXT.1/WLAN | Establishment/terminationofanEAP- TLS session. | Non-TOE endpoint of connection. | Security Log |
| FIA_X509_EXT.1/WLAN | FailuretovalidateX.509v3certificate | Reason for failure | KNOX |
|  | Execution ofthissetofTSFself-tests. | None | KNOX |
| FPT_TST_EXT.1/WLAN | [none]. | [no additional information]. | KNOX |
|  |  | For each access point |  |
| FTA_WSE_EXT.1 | Allattemptstoconnecttoaccess | record the[Complete SSIDandMAC]ofthe MACAddressSuccessand failures(includingreason | Security Log |
|  | Allattemptstoestablishatrusted | Identification of the non- |  |
|  | points. |  |  |
|  |  | for failure) |  |
| FTP_ITC.1/WLAN | channel. | TOE endpoint of the channel. | Security Log |

*Table14-WLANClientAuditEvents*

![](figures/p0062_fig0.png)

| Requirement | Audit Event | Content | Mechanism |
| --- | --- | --- | --- |
| Change of settings. | Role of user that changed setting.Value of new setting. | KNOX | FMT_SMF.1 (0) |
| None |  |  | FPT_NOT_EXT.1 |
| Initiation of self-test.Failure of self-test. | No additional Information | KNOX | FPT_TST_EXT.1 |
| FPT_TST_EXT.2/PRE Start-up of TOE. KERNEL [none] |  | No additional Information. [no additional information] | Security Log |
| Success orfailureofsignature verificationforsoftware updates. |  | KNOX | FPT_TUD_EXT.2 (O) |


<a id="page-63"></a><!-- page:63 -->

#### FAU_SAR.1

The TOE provides the ability for the administrator to export and read the audit log.

#### FAU_STG.1

The TOE stores audit records in a filewithin the file system accessible only toLinuxprocesses with system permissions (effectively the TSF itself and MDM agents using the defined APls). These restrictionspreventtheunauthorizedmodificationordeletionoftheauditrecordsstoredintheaudit files.

### FAU_STG.4

The TOE pre-allocates a file system area(between 10MB and 50MBin size,dependingupon available storage on the device) by creating a /data/system/[admin_uid]_bubble/bubbleFile and directory (/data/system/[admin_uid])inwhichtoarchivecompressedauditlogs.IftheTOElackssufficientspace (atleast1oMB),thentheTOEreturnsafailurecodeinresponsetotheadministrator'sattemptto enabletheAuditLog.Onceenabled,theTOEwritesauditeventsintonodesuntil theyreadagivensize, and thencompressesandarchivestherecords.TheTOEutilizesacircularbufferapproachtohandle when the accumulated,compressed audit events exceed the allocated file system size.When the limit is reached,theToE removes the oldest audit logs,freeing spacefor new records.

## 6.2 Cryptographic Support

### FCS_CKM.1

The TOE supports asymmetric key generation for all types in accordance with FIPS 186-5. The TOE P384 andP-521)keysinBoringSSLand ECDSA(includingP-256,P384andP-521)keysininSCrypto.The andDHkeys,and256-bitECDH/ECDSAkeys.TheTOE'sRSA and ECDSAimplementationshavetheCAVP certificatesdescribedintheFCS_COP.1sectionbelow.

| Cryptographic Library | RSA Generation | DH (FFC) | ECDH (ECC) | EDCSA (ECC) |
| --- | --- | --- | --- | --- |
| BoringSSL (user space) | Yes | Yes | Yes | Yes |
| Kernel Crypto (Kernel) | No | No | No | No |
| SCrypto (TrustZone) | Yes | No | No | Yes |
| ApplicationProcessor | No | No | No | No |

### MOD_WLANC_V1.0:FCS_CKM.1/WLAN

wpa_supplicant provides the PRF384 and PRF704 for WPA3/WPA2 derivation of 128-bit or 256-bit AES 256 DRBG when generating random values used in the EAP-TLS and 802.11 4-way handshake. The TOE (includingWPA3/WPA2 Enterprise) and received Wi-Fi CERTIFIED Interoperability Certificatesfrom the Wi-Fi Alliance. The Wi-Fi Alliance maintains a website providing further information about the testing program: http://www.wi-fi.org/certification.

| Device Name | Model Number | Wi-Fi AllianceCertificateNumbers |
| --- | --- | --- |
| Galaxy S25 UItra 5G | SM-S938X | 133258,133314,133315,133258,133259,133260,133261,133262, 133264,132467 |

![](figures/p0063_fig0.png)


<a id="page-64"></a><!-- page:64 -->

| Device Name | Model Number | Wi-FiAllianceCertificateNumbers |
| --- | --- | --- |
| GalaxyS24Ultra5G | S928x | 127969,128432,128484,128485,128490,128491 |
| GalaxyS24+5G | S928X | 128237,128238,128534,128535,128536,128537 |
| Galaxy 245G | S928x | 128160,128220,128497,128498,128499,128500 |
| GalaxyS23UItra5G | S918x | 121357,122661,122662,123273,123274 |
| GalaxyS23+5G | S916x | 122589,122590,122593,124435,124462 |
| GalaxyS235G | S911x | 121294,122411,122412,123226,123227,124434,124507,124508 |
| GalaxyS23 FE | SM-S711x | 126988,127007,127432,127433,127624,128336 |
| Galaxy S22 Ultra 5G | SM-S908x | 116353,116355,114632,116354,116358,116357,114868 |
| GalaxyS22+5G | SM-S906x | 115270,115305,114633,116454,115308,115307,114782 |
| Galaxy S22 5G | SM-S901x | 116361,114779,116363,116366,116365,114780 |
| Galaxy S21 Ultra 5G | SM-G998x | 103093,103095 |
| Galaxy S21+ 5G | SM-G996x | 102482,103060,102486,109409,109162,109410,109164,103062, 103084,103087 |
| Galaxy S215G | SM-G990x | 102477,103030,102479,103026,103028,103073,103077，103079 |
| Galaxy Tab S8 Ultra | SM-X90x | 117093,117199,117200,117201 |
| Galaxy Tab S8+ | SM-X80x | 115111,117202,117203,117204,117206,118083 |
| Galaxy Tab S8 | SM-X700x | 117138,117267,117268,117269 |
| GalaxyZFold35G | SM-F936x | 112362,113877,112365,112366,113087 |
| Galaxy Z Flip3 5G | SM-F926x | 101504,101502,112311,112329,112263,112237 |
| Galaxy ZFold 4 5G | SM-F936x | 119631,119976,119977,119978,119979,119980,119981,120027,120 147 |
| Galaxy Z Flip 4 5G | SM-F721x | 119746,119748,119749,119750,119752,119755,119847 |
| GalaxyZFold55G | SM-F946 | 125692,126097,126098,126099,126164,126165 |
| Galaxy Z Flip5 5G | SM-F731 | 125544,126061,126063,126223,126224 |
| GalaxyTab S9 Ultra | SM-X916, SM-X910 | 126067,126693,126694,126695 |
| Galaxy Tab S9+ | SM-X818, SM-X816 SM-X810 | 125983,126077,126078,126232 |
| Galaxy Tab S9 | SM-X716 SM-X710 | 126043,126663,126664 |
| GalaxyxCover6Pro | SM-G736x | 119715,119711,119667,119714,119712 |
| GalaxyTabActive5 | SM-X300 SM-X306 SM-X308 | 128997,128998,128999,129000 |
| Galaxy Tab Active5 Pro | SM-X350 SM-X356B SM-X356N SM-X358U | 135729,135730,135731,135333 |
| GalaxyTabActive4Pro | SM-T636x | 103093,103095 |

![](figures/p0064_fig0.png)


<a id="page-65"></a><!-- page:65 -->

| Device Name | Model Number SM-T638x SM-T630x | Wi-FiAllianceCertificateNumbers |
| --- | --- | --- |
| Galaxy S21 Ultra | SM-G998x | 102482,103060,102486,109409,109162,109410,109164,103062, 103084,103087 |
| Galaxy S21+ | SM-G996x | 102477,103030,102479,103026,103028,103073,103077,103079 |
| Galaxy S21 | SM-G990x | 119290,119706,119879 |
| GalaxyS215G FE | SM-G990x | 119290,119706,119879 |
| Galaxy A52 | SM-G78xx | 110242,110243,110475,110613, 110614 |
| GalaxyZ Fold65G | SM-F956x | 125692,126097,126098,126099,126164,126165 |
| Galaxy Z Flip6 5G | SM-F741x | 125544,126061,126063,126223,126224 |
| GalaxyZFold6 A | SM-F958 | 131717 |
| GalaxyA535G | SM-A536 SM-S536 | 117220,117304,117536,117578,117579,117580,117581,117880, 117881,117882,117902,1211138 |
| Galaxy S24 FE | SM-S721x | 131705,132146,132147,132247,132248 |
| Galaxy A365G | SM-A366 | 133887,134088,134087,135641,133836,134035,134036 |
| Galaxy A565G | SM-A566 | 133691,134031,134032,134033 |

#### MOD_VPNC_V2.4:FCS_CKM.1/VPN

The VPN uses the TOE cryptographic libraries to generate asymmetric keys (RSA or ECDSA) for authentication during the IKE key exchange.Note that ECDSA is only supported by IKEv2 connections.

#### FCS_CKM.2/UNLOCKED

The TOE supports RSA (800-56B, aS an initiator only), DHE (FFC 800-56A), and ECDHE (ECC 800-56A) methods in TLS key establishment/exchange. The TOE has CVL KAS and ECDSA CAVP algorithm certificates for Elliptic Curvekey establishment and key generation respectively as described in the FCS_COP.1 section below. Samsung vendor-affirms that the TOE's RSA key establishment follows 80056B.TheTOEimplementationmeetsRFC3526Section3.Theuserandadministratorneedtakeno special configuration of the TOE as the TOE automatically generates thekeys needed for negotiated TLS ciphersuites.Because the TOE only acts as a TLS client, the TOE only performs 800-56B encryption (specifically the encryption of thePre-Master Secret using theServer'sRSApublickey)when participating in TLS_RSA_* based TLS handshakes. Thus, the TOE does not perform 800-56B decryption. However, the TOE's TLS client correctly handles other cryptographic errors (for example, invalid RSA key exchange mechanism is used in the TLS handshake process and during product development, the TOE's implementation undergoes testing to ensureTLS compatibility.

### FCS_CKM.2/LOCKED

For the S25,S24,S23,Tab Active 5 and their equivalent devices,the TOE provides a Sensitive Data key establishment.Applications can utilize this library toimplement SDP that encrypts incoming data received while the phone is locked in a manner compliant with this requirement. For other devices, the

![](figures/p0065_fig0.png)


<a id="page-66"></a><!-- page:66 -->

TOEusesECDHwithaP-256curvekeyestablishmentforprotectionofapplicationsensitivedata receivedwhilethedeviceislocked.

#### MOD_WLANC_V1.0:FCS_CKM.2/WLAN

TheTOEadherestoRFC3394,SP800-38F,and802.11-2012standardsandunwrapstheGTK(sent encrypted with the WPA3/2 KEK using AES Key Wrap in an EAPOL-Key frame). The TOE, upon receiving payload size, EAPOL-Key type, key data length, EAPOL-Key CCMP descriptor version, and replay counter) to ensure a proper EAPOL message and then decrypt the GTK using the KEK, thus ensuring that it does notexposetheGroupTemporalKey(GTK).

#### FCS_CKM_EXT.1

encryptionordecryptionchainingtotheREKareonlyaccessiblethroughtheTrustedExecution Environment, or TEE (TrustZone). The REK lies in a series of 256-bit fuses, programmed during manufacturing.TheTEEdoesnot allowdirectaccesstotheREKbutprovidesservicestoderiveaHEK decryption.

hardware entropy source identical in architecture to that within the TOE. The application processor loadsthefusevalueintoaninternalhardwarecryptoregisterand theTrustedExecutionEnvironment (TEE) provides trusted applications the ability to derive KEKs from the REK (using an SP 800-108 KDF to combinetheREKwithasalt).Additionally,thewhentheREKisloaded,thefusesfortheREKbecome applicationstouse theREKforencryptionordecryption,onlythe abilitytoderiveaKEKfrom theREK. The TOEincludes a TEE application that calls into theTEE in order to derive a KEK from the 256-bit REK/fuse value and then only permits use of the derived KEkfor encryption and decryption as part of access control to the manufacturingroomwhereprogramming takes place as well as video surveillance andaccessonlytospecific,authorized,trustedindividuals)toensurethatthefabricatorcannotaccess anyREKvaluesbetweengenerationandprogramming.

### FCS_CKM_EXT.2 (KMD)

The TOE supports Data Encryption Key (DEK) generation using its approved RBGs for use in SD card encryption.TheTOE RBGs are capable of generating AES 256-bit DEKs in response to applications and services on the device.These canbe accessed through both Android native APls and C APls depending on the library being called.For FBE, the TOE supports using a SP800-108 KDF to concatenate keys

### FCS_CKM_EXT.3(KMD)

The TOE generates KEKs(which are always AES 256-bit keys generated by one of the TOE's DRBGs) profile encryption (normal and sensitive).

The TOE generates a number of different KEKs. In addition to the TSF KEKs, applications may request key generation (through either the Android APls or SCrypto APls within the TEE), and the TOE utilizes its

![](figures/p0066_fig0.png)


<a id="page-67"></a><!-- page:67 -->

### MOD_BT_V1.0:FCS_CKM_EXT.8

The TOE will generate new ECDH key pairs for every pairing attempt.

FCS_COP.1/ENCRYPT

FCS_COP.1/HASH

FCS_COP.1/SIGN

FCS_COP.1/KEYHMAC

FCS_COP.1/CONDITION

The TOE performs cryptographic algorithms in accordance with the following NisT standards and has receivedthefollowingCAVPalgorithmcertificates.

The BoringSSL v1.9 library (withboth Processor Algorithm Accelerators(PAA) and withoutPAA) provides the following algorithms.

![](figures/p0067_fig0.png)

application ultimately chooses whether to use that key as a DEK or a KEK, but it is worth mentioning here, as an application can utilize such a key as a KEK, should it choose.

#### FCS_CKM_EXT.4(KMD)

The TOE destroys all the cryptographic keys (plaintext keys, authentication and biometric data, and other security parameters) when they are no longer in use by the system. The exceptions to this are publickeys(thatprotect theboot chain and software updates) and theREK,whichare never cleared. destroyed by cryptographic erasure through a block erase call to the flash controller for the location where the FBE and SD Card keys are stored.Once these are erased, all keys(and data)stored within the encrypteddatapartitionoftheTOEareconsideredcryptographicallyerased.

### FCS_CKM_EXT.5

The TOEprovides a TOEWipe function that first erases the encrypted DEKs used to encrypt the data partition using a block erase and read verify command to ensure that the UFs blocks containing the encrypted DEKs (FBE and SD card) are now reported as empty. After the encrypted keys have been erased, the TOEwill delete the entire user partition with a block erase command and then reformat the partition.Upon completion of reformattingtheFlash partitionholding user data,theTOEwill perform a power-cycle.

#### FCS_CKM_EXT.6

TheTOE creates salt and nonces(which are just salt values used in WPA3/WPA2)using its AES-256 CTR_DRBG.

| Salt value and size | RBG origin | Salt storage location |
| --- | --- | --- |
| Userpassword salt (256-bit) | BoringSSL'sAES-256CTR_DRBG | Flash file system |
| TLS client_random(256-bit) | BoringSSL'sAES-256CTR_DRBG | N/A (ephemeral) |
| TLSpre_master_secret(384-bit) | BoringSSL'sAES-256CTR_DRBG | N/A (ephemeral) |
| TLSECDHEprivatevalue(256,384,512) | BoringSSL'sAES-256CTR_DRBG | N/A (ephemeral) |
| WPA3/24-wayhandshakesupplicantnonce (SNonce) | BoringSSL'sAES-256CTR_DRBG through wpa_supplicant | N/A (ephemeral) |


<a id="page-68"></a><!-- page:68 -->

| Algorithm | NIST Standard | SFR Reference | Cert# |
| --- | --- | --- | --- |
| AES128/256CBC,GCM,KW | FIPS 197, SP 800- 38A/D/F | FCS_COP.1/ENCRYPT | A6836 |
| CVL ECC-P-256/384/521 | SP 800-56B | FCS_CKM.2/UNLOCKED FCS_CKM.2/LOCKED FCS_CKM_EXT.3 | A6836 |
| DRBGCTR-256 | SP 800-90A | FCS_RBG_EXT.1 | A6836 |
| ECDSA KeyGen/KeyVer/SigGen/SigVer- P-256/384/521 | FIPS 186-5 | FCS_CKM.1 FCS_COP.1/SIGN | A6836 |
| HMACSHA-1/256/384/512 | FIPS 198-1 & 180-4 | FCS_COP.1/KEYHMAC | A6836 |
| RSAKeyGen/SigGen/SigVer- 2048/3072/4096 | FIPS 186-5 | FCS_CKM.1 FCS_COP.1/SIGN | A6836 |
| SHSSHA-1/256/384/512 | FIPS 180-4 | FCS_COP.1/HASH | A6836 |
| RSAKey Establishment | SP 800-56B | FCS_CKM.2/UNLOCKED FCS_CKM.2/LOCKED | Tested with known good implementation |
| FFCSafePrimes | SP 800-56A | FCS_CKM.1 FCS_CKM.2/UNLOCKED | Tested with known good implementation |

The Samsung Crypto Extension v1.0 library provides the following algorithms.

| Algorithm | NIST Standard | SFR Reference | Cert# |
| --- | --- | --- | --- |
| Key-based KDF | SP 800-108 | FCS_CKM_EXT.3 | A933 |

The evaluated devices utilize thefollowing kernels for the Samsung Kernel Cryptographic Module (Kernel Crypto).

| Device | Kernel Version | Kernel Crypto Version |
| --- | --- | --- |
| AIIS25x | 6.6 | 2.5 |
| AIIS24x | 6.1 | 2.4 |
| AIIS23x | 5.15 | 2.3 |
| AI/S22x | 5.10 | 2.2 |
| AI/ S21x | 5.4 | 2.2 |
| XCover6 Pro | 5.4 | 2.2 |
| Tab Active 5 | 5.15 | 2.3 |
| TabActive5Pro | 6.1 | 2.4 |
| GalaxyA365G | 6.6 | 2.5 |
| Galaxy A565G | 6.6 | 2.5 |

The Samsung Kernel Cryptographic ("Kernel Crypto") Module provides the following algorithms. Note that withandwithoutPAAisequivalenttowithandwithoutcryptoextensions.

| Algorithm | NIST Standard | SFR Reference | Cert# |
| --- | --- | --- | --- |
| AES128/256CBC | FIPS197,SP800-38A | FCS_COP.1/ENCRYPT | A6893,A5143,A3242 A1456,A1455,A970,A969 |
| HMAC SHA-1/256 | FIPS198-1&180-4 | FCS_COP.1/KEYHMAC | A6893,A5143,A3242 |


<a id="page-69"></a><!-- page:69 -->

| Algorithm | NIST Standard | SFR Reference | Cert# |
| --- | --- | --- | --- |
|  |  |  | A1456,A1455,A970,A969 |
| DRBGSHA-256HMAC_DRBG | SP 800-90A | FCS_RBG_EXT.1 | A6893,A5143,A3242 |
| DRBGSHA-256HMAC_DRBG | SP 800-90A | FCS_RBG_EXT.1 | A1456,A1455,A970,A969 |
| SHS SHA-1/256 | FIPS 180-4 | FCS_COP.1/HASH | A6893,A5143,A3242 |
| SHS SHA-1/256 | FIPS 180-4 | FCS_COP.1/HASH | A1456,A1455,A970,A969 |

within the TEE on each device.The following table lists the TEE operating systems for each device.

| Device | SoC | TEE OS Version | SCrypto Version |
| --- | --- | --- | --- |
| Galaxy S25 UItra 5G | Snapdragon8 Elite (SM8750) | QSEE 5.29 | 2.9 |
| GalaxyS24 Ultra 5G | Snapdragon 8 Gen 3 Mobile Platform | QSEE 6.1 | 2.7 |
| Galaxy S24 5G | Samsung Exynos 2400 | TEEGRIS 5.0.0 | 2.7 |
| GalaxyTabActive5 | Samsung Exynos 1380 | TEEGRIS5.0.0 | 2.7 |
| GalaxyS23 Ultra 5G | Snapdragon8Gen2MobilePlatform | QSEE 5.24 | 2.7 |
| Galaxy S22Ultra 5G | Samsung Exynos 2200 | TEEGRIS 4.2.1 | 2.6 |
| Galaxy S21 Ultra 5G | Samsung Exynos 2100 | TEEGRIS 4.2 | 2.6 |
| Galaxy S225G | Snapdragon8Gen1MobilePlatform | QSEE 5.16 | 2.6 |
| Galaxy S21 Ultra 5G | QualcommSnapdragon888 | QSEE 5.11 | 2.5 |
| GalaxyXCover6Pro | QualcommSnapdragon778G | QSEE 5.11 | 2.5 |
| GalaxyTabActive5Pro | Snapdragon 7s Gen 3 | QSEE 5.18 | 2.9 |
| GalaxyA365G | Snapdragon 6 Gen 3 | QSEE5.18 | 2.9 |
| GalaxyA565G | Exynos 1580 (S5E8855) | TEEGRIS 6.0.0 | 2.9 |

The Samsung SCrypto TEE library provides the following algorithms. Note that the TOE only performs RSA signing/decryption (using the private key) in the TEE, and performs public key verification/encryption in the normal world usingBoringSSL.

| Algorithm | SFR Reference | Cert# |
| --- | --- | --- |
|  | SFR Reference | A6892,A3243 |
| AESCBC/GCM128/256 | FCS_COP.1/ENCRYPT | A915 |
| AESCBC/GCM128/256 | FCS_COP.1/ENCRYPT | A889 |
| DRBGAES-256 CTR_DRBG |  | A6892,A3243 |
| DRBGAES-256 CTR_DRBG |  | A915 |
| ECDSA KeyGen/KeyVer/SigGen/SigVer P- 256/384/521 |  | A6892,A3243 |
|  |  | A915 |
| HMACSHA-1/256/384/512 |  | A889 |
| RSA KeyGen and SigGen (no verification)2048bits |  | A6892,A3243 |
|  |  | A889 |
|  |  | A6892,A3243 |
| SHSSHA-1/256/384/512 |  |  |
|  |  | A889 |
|  |  | A6892,A3243 |

![](figures/p0069_fig0.png)


<a id="page-70"></a><!-- page:70 -->

| Algorithm | NIST Standard | SFR Reference | Cert# |
| --- | --- | --- | --- |
|  |  |  | A915 |
| KBKDF | SP 800-108 | FCS_CKM_EXT.3 | A6892,A3243 A915 |
|  |  |  | A889 |

The Chipset hardware for storage encryption has various modules that provide cryptographic functions. The modules and versions are listed here. Only discrete modules are listed here.

| Device | Flash Crypto |
| --- | --- |
| All S25x(Qualcomm) | Qualcomm ICE v4.0.3 |
| AllS24x(Qualcomm) | Qualcomm ICE v4.0.2 |
| All S24x(Samsung) Galaxy A56 5G (Samsung) | Samsung sf_crypt_config_fmp_fx_sk_v3.00 |
| AllS23x(Qualcomm) | Qualcomm ICE v4.0.1 |
| All S22x (Samsung) | Samsung FMP v4.0.1 (HW fx8_sk_v1.00) |
| Al/S22x(Qualcomm) | Qualcomm ICE v3.3.0 |
| xCover6Pro(Qualcomm) | Qualcomm ICE v3.2.0 |
| AllS21x(Samsung) | SamsungFMPv3.0(HW FX8_4.10) |
| Al/l S21x(Qualcomm) | Qualcomm ICE v3.2.0 |
| GalaxyTab Active5 (Samsung) | Samsung sf_crypt_config_fmp_fx_sk_v2.00 |
| GalaxyTabActive5Pro(Qualcomm) | Qualcomm ICE v4.2.1 |
| GalaxyA36(Qualcomm) | Qualcomm ICE v4.0.2 |

The storage encryption modules provide thefollowing algorithms.

| Algorithm | NIST Standard | SFR Reference | Cert# |
| --- | --- | --- | --- |
| XTS-AES 256(Exynos FMP) | FIPS197,SP800-38E | FCS_COP.1/ENCRYPT | A6843,A5100 |
|  | FIPS197,SP800-38E | FCS_COP.1/ENCRYPT | A2217,A957 A6458,A6457,A6456, |
| XTS-AES 128/256 (Qualcomm) | FIPS 197,SP 800-38E | FCS_COP.1/ENCRYPT | A2886,A2887,A2116, A2117 |
| XTS-AES 128/256 (Qualcomm) | FIPS 197,SP 800-38E | FCS_COP.1/ENCRYPT | A1658,A1659,A771, A772 |

The devices contain unique Wi-Fi chipsets based on the model of the device. The chipsets are listed here.

| Device | Wi-Fi Chipset | Wi-Fi Chipset Details |
| --- | --- | --- |
| S25 UItra | QualcommWCN7851 | IncorporatesQualcomm's QualcommLithiumAESengine- 256w coreto provide WPA2/WPA3 AESencryption |

![](figures/p0070_fig0.png)


<a id="page-71"></a><!-- page:71 -->

| Device | Wi-Fi Chipset | Wi-Fi Chipset Details |
| --- | --- | --- |
| S24Ultra | QualcommWCN7851 | IncorporatesQualcomm's QualcommLithiumAESengine- 256w core to provide WPA2/WPA3 AESencryption |
| S24+/S24 | QualcommWCN7851 | Incorporates Qualcomm's QualcommLithiumAESengine- 256wcoretoprovideWPA2/WPA3 AESencryption |
| Tab Active 5 | S5N6566X01 | TheSamsungWLAN Cryptographic Acceleratorisahardwaremodule thatprovidesAESsupportforWLAN packet data inmultiple Exynos products |
| S23 Ultra | QualcommWCN7851 | IncorporatesQualcomm's QualcommLithiumAESengine 256wcoretoprovideWPA2/WPA3 AES encryption |
| S23/S23+ | QualcommWCN6856 | IncorporatesQualcomm'sBeryllium AES-256engineIP coretoprovide WPA2/WPA3AESencryption |
| Galaxy xCover6 Pro | QualcommWCN6750 | IncorporatesQualcomm'sBeryllium AES-256engineIPcoretoprovide WPA2/WPA3AESencryption |
| S22 | QualcommWCN6856 | IncorporatesQualcomm'sBeryllium AES-256engineIPcoretoprovide WPA2/WPA3AESencryption |
| S22+/S22 UItra /S21 Ultra | BroadcomBCM4389 | Incorporates CryptoHardware Module aes_core_gcm.vhd rev 6 and Crypto HardwareModule aes_core_gcm_simult_enc_mic.vhd rev6 |
| S21+/S21 | BroadcomBCM4375B1 | Incorporates aes_core_gcm.vhdrev 4 |
| TabActive 5 Pro | QualcommWcN6755 | IncorporatesQualcomm'sBeryllium AES-256engineIPcoretoprovide WPA2/WPA3AESencryption |
| GalaxyA365G | QualcommWCN6755 | IncorporatesQualcomm'sBeryllium AES-256engineIPcoretoprovide WPA2/WPA3AESencryption |
| Galaxy A565G | S5N6566X01 | TheSamsungWLAN Cryptographic Accelerator isa hardwaremodule that provides AES support for WLAN packet datain multiple Exynos products |

TheWi-Fi chipset hardwareprovidesthefollowingalgorithms.

| Algorithm | NIST Standard | SFR Reference | Cert# |
| --- | --- | --- | --- |
| AES128 CCM (QualcommWi-Fi) | FIPS 197, SP 800-38C | FCS_COP.1/ENCRYPT | A3238,5663 |
| AES128 CCM (Broadcom Wi-Fi) | FIPS 197,SP 800-38C | FCS_COP.1/ENCRYPT | 5926,5927,4791 |
| AES 128 CCM (Samsung Wi-Fi) | FIPS 197, SP 800-38C | FCS_COP.1/ENCRYPT | C1623 |

Several devices provide a secure processor for mutable hardware key storage. The devices and chipsets are listed here.

| Device | Mutable Storage Chipset |
| --- | --- |
| All S24x(Samsung) | Smart Secure Platform 7.0 |

![](figures/p0071_fig0.png)


<a id="page-72"></a><!-- page:72 -->

![](figures/p0072_fig0.png)

| Device | Mutable Storage Chipset |
| --- | --- |
| AllS24x(Qualcomm) | Secure Processing Unit 1.3 |
| AllS23x(Qualcomm) | Secure Processing Unit 6.1 |
| AllS22x(Qualcomm) | SecureProcessingUnit5.0 |
| All S22x(Samsung) | SmartSecurePlatform1.2 |
| All S21x(Samsung) | SmartSecurePlatform1.1 |
| All S21x (Qualcomm) | Secure Processing Unit 4.1 |

The chipsets for the mutable hardware key storage provide the following algorithms.

| Algorithm | NIST Standard | SFR Reference | Cert# |
| --- | --- | --- | --- |
| AESCBC/GCM128/256 | FIPS 197, SP 800- 38A/D | FCS_COP.1/ENCRYPT | A4780,A4779,A4445, A4444,A3029,A3030, A2211, A2212 A2148,A2149,A1007, A1006,A840,A836 |
| DRBGHash_DRBG(Qualcomm) | SP 800-90A | FCS_RBG_EXT.1 | A2840,A2028,A774 |
| ECDSA SigGen/SigVer (P- 256/384) | FIPS 186-5 | FCS_COP.1/SIGN | A4780,A4445,A3030, A2212,A2149,A1006,A840 |
| HMACSHA-256/384/512 (Qualcomm) | FIPS198-1&180-4 | FCS_COP.1/KEYHMAC | A4444,A3029,A2211,A1007 |
| HMAC SHA-256 (Exynos) | FIPS 198-1 & 180-4 | FCS_COP.1/KEYHMAC | A4780,A2149,A840 |
| RSA SigGen/SigVer-2048 | FIPS 186-5 | FCS_COP.1/SIGN | A4780,A4445,A3030, A2212,A2149,A1006, A774 |
| SHS SHA-256 | FIPS 180-4 | FCS_COP.1/HASH | A4779,A4444,A3029, A2840,A2211,A2028, A2149,A1007,A840,A774 |

TheSoChardwareprovidesthefollowingalgorithms.

| Algorithm | NIST Standard | SFR Reference | Cert# |
| --- | --- | --- | --- |
| KBKDF (Exynos) | SP800-108 | FCS_CKM_EXT.3 | A6940,A5162,A5161 |
| KBKDF (Exynos) | SP800-108 | FCS_CKM_EXT.3 | A2536,A864 |
| AES 128/256 CBC/GCM (Exynos) | FIPS 197, SP 800- 38A/D | FCS_COP.1/ENCRYPT | A6940,A5162,A5161 |
| AES 128/256 CBC/GCM (Exynos) | FIPS 197, SP 800- 38A/D | FCS_COP.1/ENCRYPT | A2536,A864 |
| SHS SHA-256 (Exynos) | FIPS 180-4 | FCS_COP.1/HASH | A6940,A5162,A5161 |
| SHS SHA-256 (Exynos) | FIPS 180-4 | FCS_COP.1/HASH | A2536,A864 |
| HMACSHA-256 (Exynos) | FIPS 198-1 & 180-4 | FCS_COP.1/KEYHMAC | A6940,A5162,A5161 |
| HMACSHA-256 (Exynos) | FIPS 198-1 & 180-4 | FCS_COP.1/KEYHMAC | A2536,A864 |
| AES 128/256CBC(Qualcomm) | FIPS197,SP800-38A | FCS_COP.1/ENCRYPT | A6448,A4289,A3694 |
| AES 128/256CBC(Qualcomm) | FIPS197,SP800-38A | FCS_COP.1/ENCRYPT | A2908,A2045,A805 |
| DRBGSHA-256Hash_DRBG (Qualcomm) | SP 800-90A | FCS_RBG_EXT.1 | A6453,A4298,A3756, |
| DRBGSHA-256Hash_DRBG (Qualcomm) | SP 800-90A | FCS_RBG_EXT.1 | A2945,A2065,A764 |
| SHS SHA-256(Qualcomm) | FIPS 180-4 | FCS_COP.1/HASH | A6448,A4289,A3694 |
| SHS SHA-256(Qualcomm) | FIPS 180-4 | FCS_COP.1/HASH | A2908,A2045,A805 |


<a id="page-73"></a><!-- page:73 -->

withintheTEEand totheLinuxkernel RNG(primaryinputpool).

Note that kernel-space system applications utilize the cryptographic algorithm implementations in the the case of each cryptographic library,the library itself includes any algorithms required (for example, BoringSSL provides hash functions for use by HMAC and digital signature algorithms).

Keystore utilizes the SCrypto library for all of its cryptographic functionality.

sizes save 224 (e.g., SHA-1, 256, 384,& 512), utilizes the specified block size (512 for SHA-1 and 256,and 1024forSHA-384&512);andoutputsMAClengthsof160,256,384,and512.

The TOE conditions the user's password using a combination of functions to increase the memory requiredforderivationtothwartattacks.Thiscombinationoffunctionsisembeddedinthescrypt algorithm.Scrypt usesthree steps to condition thepassword:

- One PBKDF2 operation (NIST SP 800-132)

- 2.Severalrounds ofROMixoperations

- 3.OnefinalPBKDF2operation(NISTSP800-132)

To unlock the user's keystore,the value generated in the previous step us conditioned further using PBKDF2(NISTSP800-132).Thekeyderivationfunctionuses thevaluederivedfromtheinitialpassword bit KEK.

In both cases of conditioning,the time needed to derive keying material does not impact orlessen the with REK value entirely prevents offline attacks and the TOE's maximum incorrect password login attempts (between 1 and 30 incorrect attempts with 4 character, minimum, passwords) prevents exhaustiveonlineattacks.

TheTOE'salgorithmcertificatesrepresenttheBoringSSL library,Kernel Cryptographicmodule,SCrypto library, Crypto Extensions library and Chipset hardware implementations. These implementations have been tested upon Android 15 running atop both Exynos and Qualcomm ARMv8 chipsets. The TOE's processor devices include hardware XTS-AES (Inline Crypto Engine, ICE) implementations for internal storageencryptionanddecryption.

### FCS_HTTPS_EXT.1

HTTPS.AdministratorshavenocredentialsandcannotuseHTTPSorTLStoestablishadministrative sessionswiththeTOEastheTOEdoesnotprovideanysuchcapabilities.

> [!NOTE]
> MOD_VPNC_V2.4: FCS_IPSEC_EXT.1

![](figures/p0073_fig0.png)


<a id="page-74"></a><!-- page:74 -->

The TOE's VPN Client implements the IPsec protocol as specified in RFC 4301;however,the VPN Client presents as few configuration options as possible to the User in order to minimize the possibility of misconfigurationandreliesupontheGatewaytoenforceorganizationalpolicies,forthingslikethe specificciphersuitesandselectionoftraffictoprotect.Forthisreason,theVPNClientdoesnotsupport editingofitsSPDentries.TheVPNClientwill insertaPROTECTruletoIPsecencryptandsend all TOE traffic to the VPN GW (as the VPN Client ignores the IKEv2 TrafficSelector negotiated between the client andgatewayandalwayssendsalltraffic).

The VPN Client routes all packets through the kernel's IPsec interface (ipsecO) when the VPN is active. Thekernel comparespacketsrouted through this interface to theSPDs configured fortheVPN to determinewhethertoPROTECT,BYPASS,orDISCARDeachpacket.ThevendordesignedtheTOE'sVPN Client, when operating in CC Mode, to allow no SPD configuration and always force all traffic through create an SPD PROTECT rule that matches all traffic. Thus, the kernel will match all packets, subsequentlyencryptthosepackets,andfinallyforwardthemtotheVPNGateway.TheVPNClient of its IPsec implementation. The IKEv2 implementation is conformant with RFCs 5996 and 4307 and supports NAT traversal.

The TOE provides RFC 4106 conformant AES-GCM-128and AES-GCM-256,and RFC 3602 conformant AES-CBC-128 and AES-CBC-256 as encryption algorithms. The TOE Platform also provides SHA-1, SHA256,SHA-384,andSHA-512inadditiontoHMAC-SHA1,HMAC-SHA-256,HMAC-SHA-384,andHMACSHA-512 as integrity/authentication algorithms (producing message digests of 160, 256, 384, and 512bitsinlength)aswell asDiffie-Hellman Groups 14,19,20 and 24.TheVPNutilizesthe algorithmsfrom the BoringSSL and Kernel Cryptographic modules as part of the IKEv2 and IPsec protocols. The encrypted payload for IKEv2 uses AES-CBC-128,AES-CBC-256 as Specified in RFC 6379 and AES-GCM-128 and AESGCM-256 as specified in RFC 5282.The TOE relies upon the VPN Gateway to ensure that by default the of the number of bits in the key) negotiated to protect the IKEv2 CHILD_SA connection.

An administrator can configure theVPN Gateway to limit SA lifetimes based on length of time tovalues thatinclude24hoursforIKESAs and8hoursforIPsecSAs.TheTOEincludeshardcodedlimitsof 10 hoursforanIKESA and3hoursforanIPsecSA.TheTOEandVPNGatewaywill rekeytheirIKEandIPsec SAsaftertheshorterofeither10hoursor3hoursrespectively(theTOE'sfixedlifetimes)orthe administrator specified lifetime configured on the VPN Gateway.

TheVPNClientgeneratesthesecretvaluexusedintheIKEv2Diffie-Hellmankeyexchange('x'ingmod p) using the FIPS validated RBG specified in FCS_RBG_EXT.1 and having possible lengths of 224, 256, or 384bits.Whenarandomnumberisneededforanonce,theprobabilitythataspecificnoncevaluewill be repeated during the life of a specific IPsec SA is less than 1 in 2112, 2128, or 2192.

TheVPN Clientimplements peer authentication using RSA certificates orECDSA certificates that conformtoRFC4945andFIPS186-5.Ifcertificatesareused,theVPNClientensuresthattheIPaddress beenrevoked(usingtheOnlineCertificateStatusProtocol[OcSP]inaccordancewithRFC2560).

The TOE supports a number of different Diffie-Hellman(DH) groups for use in SA negotiation including

![](figures/p0074_fig0.png)


<a id="page-75"></a><!-- page:75 -->

MODP with 256-bit POS). The TOE selects the DH group by selecting the largest group configured by an administrator that is offered by the VPN gateway.

DuringthePeerAuthenticationstageofIPsec,theTOEPlatformwillverifytheauthenticityoftheVPN gateway's X.509v3 certificate by validating the certificate, validating the certificate path, validating the certificate,andvalidatingthattheCAcertificatehasthebasicConstraintsextensionpresentand theCA flagsettotrue.TheTOEwillalsoensurethattheSubjectAlternativeNameIPaddressorDNSnamein certificate, the TOE will refuse to establish an IPsec connection with the VPN gateway.

s greater than or equal to that of the Phase 2/CHILD_SA.

### FCS_IV_EXT.1 (KMD)

The TOE generates IVs for data storage encryption and for key storage encryption.The TOE uses XTS-AES

### FCS_RBG_EXT.1 (KMD)

The TOE provides a number of different RBGs including:

- An AES-256 CTR_DRBG provided by BoringSSL. The TOE provides mobile applications access (throughanAndroidAPl)torandomdatadrawnfromitsAES-256CTR_DRBG

- AnAES-256CTR_DRBGprovidedbySCryptointheTEE

- A SHA-256 HMAC_DRBG provided by Kernel Crypto in the Android kernel (/dev/random or get_random_bytes())

- ·AhardwareSHA-256Hash_DRBGprovidedbytheQualcommApplicationProcessorhardware

The TOEensures that it initializeseachRBGwithsufficient entropy ultimately accumulated from aTOEhardware-based noisesource.TheToEusesitshardware-based noisesourcetofillprimaryinputpool continuouslywithrandomdata thathasfullentropy,and inturn,theTOEdrawsfromthisinputpoolto seedbothitsAES-256CTR_DRBGanditsSHA-256HMAC_DRBG.TheTOEseedseachofitssoftware The SHA-256 Hash_DRBG in the Qualcomm AP is used to generate the REK on first boot.

#### FCS_SRV_EXT.1

#### FCS_SRV_EXT.2(KMD)

The TOE provides applications access to the cryptographic operations including encryption (AES), hashing (SHA), signing and verification (RSA & ECDSA), key hashing (HMAC), password-based keyderivation functions (PKBDFv2 HMAC-SHA-512), generating asymmetric keys for key establishment (RSA and ECDH), and generating asymmetric keys for signature generation and verification (RSA, ECDSA). The hashingfunctionsareimplemented inbyte-oriented mode.TheToE alsoprovidesaccessthrough Android APl methods and through the kernel. The vendor also developed testing applications to enable implementations.

![](figures/p0075_fig0.png)


<a id="page-76"></a><!-- page:76 -->

#### FCS_STG_EXT.1

The TOE provides users, administrators and applications running on the TOE the ability to generate, TOE allows a user or administrator (via the MDM) to import a certificate (in PKCS#12 [PFX] format) and providesapplicationsrunningontheTOEanAPltoimportacertificateorsecretkey.Ineithercase,the TOEwill place thekeyinto theuser'skeystore(and theTOEwill remove thePKCS#12password-based protection if the imported key is a certificate) and doubly encrypt the imported key with DEKs, which in turn areencryptedbyaKEKderivedfromtheuser'sDKEKandaKEKderivedfrom theREK.Alluserand application keys placed into the user's keystore are secured in this fashion.

The userof theTOE can elect to deletekeysfrom thekeystore,as well asto wipe the entire device by the administrator.

The TOE affords applications control (control over use and destruction) of keys that they create or import,and only the common application developer can explicitly authorize access,use,or destruction ofoneapplication'skeybyanyotherapplication.

![Table31-KeyManagementMatrix](figures/p0076_fig0.png)
*Table31-KeyManagementMatrix*

| Entity | Can Import? | Can Destroy? | Allow Other App to Use? | AllowOther App to Destroy? |
| --- | --- | --- | --- | --- |
| User | Yes | Yes |  |  |
| Administrator | Yes | Yes |  |  |
| Mobileapplication | Yes | Yes |  |  |
| Commonapplicationdeveloper |  |  | Yes | Yes |

On the devices with support for mutable hardware storage (see Error!Reference source not found.)the T OEprovidesbothsoftware-based(theAndroidKeystore)andmutablehardware-based(theStrongBox Keystore) key storage. The key storage is implemented in a separate hardware chipset that is part of the implemented in the TEE. The hardware module implements its own cryptographic services internally to the module.

By default, all key storage is handled with the Android Keystore,but an application developer can use the StrongBox keystore by setting a preference to use the hardware keystore instead.When the preference is set to the hardware keystore, the keys will be stored in the mutable hardware and all operations on the keys will be handled inside the hardware.

### FCS_STG_EXT.2(KMD)

The TOE provides protection for all stored keys (i.e.those written to storage media for persistent storage) chained to both the user's password and the REK. All keys are encrypted with AES-GCM or AESCBC (in the case of SD card File EncryptionKeys).All KEKs are 256-bit,ensuring that the TOE encrypts everykeywithanotherkeyofequalorgreaterstrength/size.

In the case of Wi-Fi, the TOE utilizes the 802.11-2012 KCK and KEK keys to unwrap (decrypt) the WPA3/WPA2GroupTemporalKeyreceivedfromtheaccesspoint.Additionally,theTOEprotects persistent Wi-Fi keys(user certificates) by storing them in the Android Keystore.

The TOE also stores the SecurityLogAgent (properties related to the SE Android configuration) in the

FCS_STG_EXT.3

![](figures/p0076_fig1.png)


<a id="page-77"></a><!-- page:77 -->

ThekeyhierarchyshowsAES-256-GCMisusedtoencryptallKEKsotherthanSDCardkeys(whichuses operations fail if the encrypted KEK becomes corrupted.

## PKG_TLS_V1.1: FCS_TLS_EXT.1 PKG_TLS_V1.1: FCS_TLSC_EXT.1 PKG_TLS_V1.1: FCS_TLSC_EXT.2 PKG_TLS_V1.1: FCS_TLSC_EXT.4 PKG_TLS_V1.1: FCS_TLSC_EXT.5

The TOE provides mobile applications (through its Android APl) the use of TLS version 1.2 only as a client, including support for the selected ciphersuites in the selections in section 5.1.2.29. The TOE supports Subject Alternative Name (SAN) (DNS and IP address) as reference identifiers. The TOE supports the supported ciphersuites and evaluated elliptic curves (P-256 and P-384); neither the user curves.TheTOEsupportstheuseofwildcardsinX.509referenceidentifiers(SAN),and theTOEsupports certificate pinning through Android's Network security configuration. This configuration allows a mobile domain and optionally an expiry. With such a configuration, the application will only establish a TLS connectionifoneofthepublickeysinthecertificatepathmatchesa"pinned"keyhash.Afterthe connectivity issues in apps that have not been updated). The TOE includes the 'renegotiation_info' TLS extension in its TLS client hello message.

## MOD_WLANC_V1.0:FCS_TLSC_EXT.1/WLAN MOD_WLANC_V1.0: FCS_TLSC_EXT.2/WLAN MOD_WLANC_V1.0:FCS_WPA_EXT.1/WLAN

TheTSFsupportsTLSversions1.2,and 1.1withclient(mutual)authentication andsupports the ciphersuites in the selections in section 5.1.2.30 for use with EAP-TLS as part of WPA3/2. The TOE, by design, supports the evaluated elliptic curves(P-256 and P-384) and requires/allows no configuration of the supported curves.

## 6.3 User Data Protection

## FDP_ACF_EXT.1 FDP_ACF_EXT.2 FDP_ACF_EXT.3 (KMD)

The TOE provides protectionfor high-level services likelocation,email, calendar in addition to providing individual permissions to which mobile applications can request access. The TOE provides the following base permissions to applications (for APl Level 34):

- installing).

- user data orcontrol over the device thatcan negativelyimpact the user.Because this type of

![](figures/p0077_fig0.png)


<a id="page-78"></a><!-- page:78 -->

to the user and require confirmation beforeproceeding or some other approach can be taken to avoidtheuserautomaticallyallowingtheuseofsuchfacilities.

- withthesamecertificateastheapplicationthatdeclared thepermission.Ifthecertificatesmatch, the system automatically grants the permission without notifying the user orasking forthe user's explicitapproval.

- Internal - a permission that is managed internally by the system and only granted according to the protection flags.

Anexampleofa normalpermissionistheabilitytovibratethedevice:android.permission.VIBRATE.This permissionallowsanapplicationtomakethedevicevibrate,andanapplicationthatdoesnotrequest

An example of a dangerous privilege would be access to location services to determine the location of the mobile device:android.permission.ACCESS_FINE_LOCATION.TheTOEcontrols access toDangerous allowed to continue running. If the user disapproves, the devices continues to run, but cannot use the duringexecutionaccesstothesetofpermissionsdeclaredinitsManifestfile°.

mustdeclareinordertoutilizetheVpnServiceAPlsofthedevice.BecausethepermissionisaSignature requeststhispermission and thathasbeensignedwiththesamedeveloperkeyusedtosignthe Framework itself).

Anexampleofaninternalpermissionisthe android.permission.SET_DEFAULT_ACCOUNT_FOR_CONTACTS,whichisonlygrantedtosystem applicationsfulfillingtheContactsapproletoallowthedefaultaccountfornewcontactstobeset.

- on the system image.Please avoid using this option, as the signature protection level should be permissionflagisusedforcertainspecialsituationswheremultiplevendorshaveapplications built in to a system image which need to share specific features explicitly because they are being built together.

- 2.system - Old synonym for 'privileged'.

[^]: 6 Every Android app has a Manifest file that is at the root of the project. The manifest describes essential information including the permissions that the app needs in orderto access protected parts of the system or other

![](figures/p0078_fig0.png)


<a id="page-79"></a><!-- page:79 -->

- development -this permission can also (optionally) be granted to development applications (e.g., to allow additional location reporting during beta testing).

- appop-this permission is closely associated with an app op for controlling access.

- pre23-this permission can be automatically granted to apps that target APl levels below APl level 23 (Android 6.0).

- 6.

- 7.

- preinstalled - this permission can be automatically granted to any application pre-installed on the system image (not just privileged apps) (the TOE does not prompt the user to approve the permission).

#### TheAndroid15(Level35)APl(detailsfoundhere

https://developer.android.com/reference/packages)providesservicestomobileapplications.

While Android provides a large number of individual permissions,they are grouped into categories or features that provide similar functionality for the simplicity of the user interaction.These groupings do not affect the permissions themselves; it is only a way to group them together for the user presentation. Table32showsaseriesof functional categoriescentered on commonfunctionality.

| Service Features | Description |
| --- | --- |
| SensitiveI/oDevices&Sensors | Location services, Audio & Video capture, Body sensors |
| UserPersonalInformation&Credentials | Contacts, Calendar, Call logs, SMS |
| Metadata&DeviceIDInformation | IMEl,PhoneNumber |
| DataStorageProtection | SD Card,App data,App cache |
| SystemSettings&Application Management | Date time,Reboot/Shutdown, Sleep,Force-close application, AdministratorEnrollment |
| Wi-Fi,Bluetooth,USBAccess | Wi-Fi,Bluetooth,USBtethering,debuggingandfiletransfer |
| MobileDeviceManagement& Administration | MDMAPIS |
| Peripheral Hardware | NFC,Camera,Headphones |
| Security&Encryption | Certificate/KeyManagement,Password,Revocationrules |

Only applicationswitha commonapplicationdeveloper are able to allowsharingof databetween the applications.Commonapplicationsarethosesignedbyacommoncertificateorkeybythedeveloper that have permissions to allow data sharing in their manifest. Application data can only be shared under this scenario.

provides an administrator with the ability to isolate applications from the broader system. Access to folder are restricted from accessing services provided outside the folder, such as sharing services (intents) and data storage.

![](figures/p0079_fig0.png)


<a id="page-80"></a><!-- page:80 -->

#### FDP_DAR_EXT.1

partition and on external media (such as anSD Card)of theTOE.

The TOE uses FBE to encrypt data using XTS-AES-256 using a unique File Content Encryption Key (FCEK) File Name Encryption Key (FNEK) for each file. FBE supports two separate classes of protection, credentialed and device.While each class is encrypted,the difference is whetherthe encryption is chained totheuser'scredentials.Bydefault,all datais stored inthe credentialclass,and applications thatwill store datainthedevice class aredefined duringtheinstallationoftheapplication.Deviceclass data can be accessed as soon as the device has started, including prior to the first user authentication.

Fortheprotectionofdatastoredonexternalmedia(SDCard′),theTOEalsoprovidesAES-256-CBC encryptionofprotecteddatastoredusingFEKs.TheTOEencryptseachindividual filestored ontheSD Card,generatingauniqueFEKforeachfile.

The TOE's system executables, libraries, and their configuration data reside in a read-only file system outside thedatapartition.

#### FDP_DAR_EXT.2(KMD)

For the S25, S24, S23, Tab Active 5, and their equivalent devices, the TOE provides the NIAPSEC library for Sensitive Data Protection (SDP) that application developers must use to opt-in for sensitive data protection.Whendeveloper's opt-inforSDP,all data thatisreceived onthedevice destined forthat application is treated as sensitive. This library calls into the TOE to generate an RSA key that acts as a public key from the master RSA KEK above is then used to encrypt the AES DEK. Once the device is unlocked, the RSA KEK private key is re-derived and can be used to decrypt the AES DEK for each piece ofinformationthatwasstoredwhilethedevicewaslocked.TheTOEthentakesthatdecrypteddataand re-encrypts it following FDP_DAR_EXT.1.

by the administrator through the apps that supportsensitive data storage,and is only availablefor apps that have been designed to support sensitive data.When an application stores data as sensitive data, protected by this mechanism will be encrypted when locked (either directly by the user or via timeout). to receive and store data securely while the environment is locked (such as an email application).

## FDP_IFC_EXT.1 MOD_VPNC_V2.4:FDP_IFC_EXT.1 FDP_VPN_EXT.1

APlsinordertoconfiguretheTOE'sroutingfunctionalitytodirectalltrafficthroughtheVPN.TheTOE alsoincludesanIPsecVPNClientthatensuresalltrafficotherthantrafficnecessarytoestablishtheVPN

[^]: 7 Samsung Galaxy XCover6 Pro, Galaxy Tab Active5 Pro, and Galaxy Tab Active5 support removable media.

![](figures/p0080_fig0.png)


<a id="page-81"></a><!-- page:81 -->

connection (for example, ARP,802.11-2012 traffic, and IKEv2) flows through the VPN.The TOE routes all packets through the kernel's IPsec interface (ipsecO) when the VPN is active. The kernel compares packets routed through thisinterface to theSPDs configured for theVPN to determine whether to PROTECT, BYPASS, or DISCARD each packet.The vendor developed the TOE's VPN, when operating in CC Mode, to allow no configuration and always force all traffic through the VPN. The TOE ignores any IKEv2 trafficselector negotiationswith theVPN GW and will always create anSPDPROTECTrule that matches all traffic. Thus, the kernel will match all packets, subsequently encrypt those packets, and finally forward them to theVPN Gateway.

#### MOD_VPNC_V2.4:FDP_RIP.2

The TOE has been designed to ensure that no residualinformation existsin network packets when the VPN is turned on. When the TOE allocates a new buffer for either an incoming or outgoing a network packet, the new packet data will be used to overwrite any previous data in the buffer. If an allocated buffer exceeds the size of the packet, any additional space will be overwritten (padded) with zeros before the packet is forwarded (to the external network or delivered to the appropriate internal application).

### FDP_STG_EXT.1

The TOE's Trusted Anchor Database consists of the built-in certificates (individually stored in Theusercandisablethebuilt-incertificatesoraddnewcertificatesusingtheTOE'sAndroiduser toload new certificates using the MDM. Disabled default certificates and user added certificates reside inthe/data/misc/user/0/cacerts-removedand/data/misc/user/o/cacertsadded directories respectively.The built-in ones are protected, as they are part of the TSF's read only permissions to prevent modification by mobile applications. The TOE also stores the user-loaded certificatesintheuser'skeystore.

### FDP_UPC_EXT.1/APPS

The TOE provides APls allowing non-TSF applications(mobile applications) the ability to establish a secure channel using IPsec, TLS, and HTTPS. Google provides the NIAPSEC library for application developers to useforHostname Checking,Revocation Checking,and TLS Ciphersuite restriction. Application developers must utilize thislibrary to ensure the devicebehaves in the evaluated configuration.MobileapplicationscanusethefollowingAndroidAPlsforIPsec,TLSandHTTPS respectively:

android.net.VpnService https://developer.android.com/reference/android/net/VpnService.html

com.samsung.android.knox.net.vpn https://seap.samsung.com/api-

references/android/reference/com/samsung/android/knox/net/vpn/package-summary.html javax.net.ssl.SsLContext:

https://developer.android.com/reference/iavax/net/ssl/SSLSocket

Developers then need toswap SocketFactoryfor SecureSocketFactory,part of a private library provided by Google.

![](figures/p0081_fig0.png)


<a id="page-82"></a><!-- page:82 -->

#### FDP_UPC_EXT.1/BT

The TOE provides APls allowing non-TSF applications (mobile applications) the ability to establish a secure channel using BluetoothBR/EDR and Bluetooth LE. Mobile applications can use thefollowing AndroidAPlsforBluetooth:

android.bluetooth http://developer.android.com/reference/android/bluetooth/package-summary.html

## 6.4 Identificationand Authentication

#### FIA_AFL_EXT.1

The TOE maintains two separate lock screens:the device (Android) lock screen and a lock screen for the attemptcounters.

upon reaching the maximum number of incorrect logins the ToEperforms a full wipe of all protected data.Forthedevicelockscreen,thiswould meanafullwipeofalldataonthedevice(afactoryreset), whilefortheworkprofilelockscreenthiswouldremovealldataassociatedwiththeworkprofile.The TOE maintains the number of failed logins across power-cycles (so for example, assuming a configured maximumretryoftenincorrectattempts,ifoneweretoenterfiveincorrectpasswordsandpowercycle loginstoavaluebetweenoneand30throughanMDM.

Foruserswithbiometricsenabled,biometricauthenticationattemptsaremaintained alongwiththe password attempts. In all cases, biometric or hybrid authentication mechanisms are non-critical and

The maximum number of incorrect password authentication attempts canbe configured to a value between1 and30.Themaximumnumberofbiometric attemptsis20(thiscannotbeconfigured separately and this limit only applies to the device lock screen, not the work profile lock screen). The before the TOE will wipe itself. For example, if the counter were set to 15, 10 biometric attempts would be followed by 15 password attempts before the device was wiped. Alternatively, the user might enter 14 incorrect passwords, and then twenty failed biometric authentication attempts followed by a final incorrect password attempt.

TheToE'sworkprofileprovidesitsownlockscreen,whichallowspasswordauthenticationorhybrid authentication(biometricandpassword).Thehybridauthenticationmethodrequirestheuserto orherKnoxbiometricandonlyuponsuccessfullyverifyingtheuser'sbiometric,theToEpromptsthe User for their Knox password, and the user must enter their password.Knox will count the number of incorrect passwords attempted, and wipe the work profile (and its associated data) after the user reachestheconfigurednumberofincorrectattempts.

The TOEvalidates passwords by providing them to Android's Gatekeeper (which runs in the Trusted Execution Environment),and if the presented password fails to validate,the TOE increments the failed

![](figures/p0082_fig0.png)


<a id="page-83"></a><!-- page:83 -->

attemptcounterbeforedisplayingavisualerrortotheuser.TheTOEvalidatesbiometricattempts throughthebiometricservice(whichrunsintheTrustedExecutionEnvironment),and ifthepresented biometric does not match the registered templates,the TOEincrements thefailed attempt counter beforedisplayingavisualerrortotheuser.

#### MOD_BT_V1.0:FIA_BLT_EXT.1

The TOErequires explicit user authorization before it will pair with a remote Bluetooth device.When pairing with another device, the TOE requires that the user either confirm that a displayed numeric passcodematchesbetweenthetwodevicesorthattheuserenter(orchoose)anumericpasscodethat the peer device generates (or must enter).

#### MOD_BT_V1.0:FIA_BLT_EXT.2

The TOE requires explicit user authorization or user authorization before data transfers over the link. When transferring data with another device,theTOErequires that the user mustconfirm an

#### MOD_BT_V1.0:FIA_BLT_EXT.3

The TOE tracks active connections and actively ignores connection attempts from Bluetooth device addressesforwhichtheToEalreadyhasanactiveconnection.

### MOD_BT_V1.0: FIA_BLT_EXT.4

TheTOE'sBluetoothhostandcontrollersupportBluetoothSecureSimplePairingand theTOEutilizes this pairing method when the remote host also supports it.

### MOD_BT_V1.0:FIA_BLT_EXT.6

The TOE requires that OPP and MAP profile connections have explicit user authorization before granting access to trusted remote devices on a per servicebasis(as opposed to a per appbasis).

### MOD_BT_V1.0: FIA_BLT_EXT.7

basis).

> [!NOTE]
> ### FIA_MBE_EXT.1
> FIA_MBE_EXT.2/Fingerprint
> FIA_MBV_EXT.1/BMFPS
> FIA_MBV_EXT.1/UDFPS(KMD)

The TOE provides fingerprint biometric authentication.Table 33 shows which biometric subsystems are availableoneachdevice.

| Device | Sensors |
| --- | --- |
| GalaxyS25(UItra5G,S25+5G,S255G), GalaxyS24(UItra5G,S24+5G,S245G), GalaxyS23(UItra5G,S23+5G,S235G), GalaxyS22(UItra5G,S22+5G,S225G,FE Galaxy S21(UItra, S21+5G, S21 5G) | Ultrasonic |
| GalaxyS23FE Galaxy Tab S9 (Ultra,Tab S9+,Tab S9) GalaxyA365G GalaxyA565G | Optical |
| Galaxy TabS8 (Ultra,TabS8+,TabS8) | Capacitive |

![](figures/p0083_fig0.png)


<a id="page-84"></a><!-- page:84 -->

Samsung Electronics Co.,Ltd.Samsung Galaxy Devices on Android 15-

![Table33-Devicebiometricsensor](figures/p0084_fig0.png)
*Table33-Devicebiometricsensor*

TheTOEprovidesamechanismtoenroll userbiometricsforauthentication.Theenrollmentprocess requirestheuser tohaveapassword setand tobe authenticated successfullypriortobeing abletostart the enrollment process.

The TSF determines the quality of a sample before using it to enroll or verify a user.Thefingerprint systems utilize different sensorsto capture the data,but the data analysis of the quality is common.

In the evaluated configuration,the maximum numberof authentication attempts is 40 before a wipe eventistriggered.Thisisbrokendownintoamaximumof10biometricattemptsand30password attemptsthatcouldbemadebeforeawipeoccurs.Usingthisastheworst-casescenarioleadstoa (SAFAR)calculations.Alldevicesorconfigurationsprovideforfewerattempts(bothpasswordand biometric),and so any resultingSAFAR would belower than this scenario.The last attempt before a wipe must be a password attempt.

passwordminimumlengthis4charactersandthereare93possiblecharactersthatcanbeusedinthe password. This is not claimed since this configuration (i.e. no biometric authentication allowed) would not require FIA_BMG_EXT.1, but is shown here for the overall SAFAR calculations.

whenafingerprintisinuseis1:1,0oobasedonamaximumof10attemptsof thebiometric asnoted in the worst-case scenario.

For all SAFAR calculations the password is considered a critical factor for all combined factor SAFARany calculations asdetailed inPP_MDF_V3.3sectionG.4.Thevalues areacceptedbecause theyarewithin the 1% margin allowed by MOD_BlO_11.

For devices which support fingerprint biometrics, SAFARfingerprint can be used for the calculation of a worst-casescenario.


<a id="page-85"></a><!-- page:85 -->

Whenusingthehybrid authenticationmechanism,theusermustenteracorrectbiometricfactorand thenacorrectpasswordinordertosuccessfullyunlocktheworkprofile.

The SAFAR when a hybrid mechanism is in use is equal to SAFARpassword. The maximum number of biometric attempts when using hybrid is 50,but eventually the biometric factor must be entered correctlyand thenonemustalwaysenteracorrectpassword.Giventhepotentialmaximum50 discounted in calculatingtheSAFAR.The password minimum length is 4 characters and there are 93 possible characters that can be used in the password.

ThebiometricFAR/FRRvaluesaretestedinternallybytwoindependentgroupsusingdifferent methodologies.Thefirstsetoftestsare"offline"inthataspeciallyconfigured deviceisconnected toa testharnessandusedtoenrollbiometricsamplesforstorage.Thetestharnessthenusesthesamplesto runthroughnumerouscombinationsofthesamplestodetermineFAR/FRRresultsthatareusedtotune the algorithms controlling the biometric system. Once testing is complete a second set of tests are

All devices with different hardware combinationsthatcould affect the biometric subsystem are tested. For example,boththe Exynos and Qualcomm versionsof the mobile devices are tested individually since process and so are repeated continually during the development process.

### MOD_WLANC_V1.0:FIA_PAE_EXT.1

TheTOEcanjoinWPA2-802.1X(802.11i)andWPA3-EnterprisewirelessnetworksrequiringEAP-TLS authentication,actingasaclient/supplicant(andinthatroleconnecttothe802.11accesspointand communicatewiththe802.1Xauthenticationserver).

### FIA_PMG_EXT.1

and thespecialcharactersnotedintheselection(seesection5.1.4.14))forauthenticationtoalllock screens(seeTable34).Ondeviceswithabootlockscreen,theTOEusesthesameconfigurationforboth characters.The TOE defaults to requiring passwords to have a minimum of four characters that contain

### FIA_TRT_EXT.1

The TOE allows users to authenticate through external ports (either a USB keyboard or a Bluetooth keyboard paired in advance of the login attempt). If not using an external keyboard, a user must authenticatethroughthestandardUserInterface(usingtheTOEtouchscreen).TheTOElimitsthe number of authentication attemptsthrough theUlto nomore than five attemptswithin30seconds (irrespective ofwhatkeyboard the operator uses).Thusif the current[the nth] and priorfour authentication attempts have failed,and the n-4th attempt was less than 30 second ago,the TOE will prevent any further authentication attempts until 30 seconds has elapsed.Note as well that the TOE will

![](figures/p0085_fig0.png)


<a id="page-86"></a><!-- page:86 -->

wipeitselfwhenitreachesthemaximumnumberofunsuccessfulauthenticationattempts(asdescribed in FIA_AFL_EXT.1 above).

## FIA_UAU.5

TheTOEallowsthefollowingauthenticationmethodsatthedifferentlockscreensinCCmode.The templates.Table34showswhich authenticationmethodsare available ateachlock screen.

![Table34-AllowedLockScreenAuthenticationMethods](figures/p0086_fig0.png)
*Table34-AllowedLockScreenAuthenticationMethods*

TheTOEprohibitsotherauthenticationmechanismssuchaspatternorswipe.UseofSmartLock mechanisms (on-body detection, trusted places, trusted devices, trusted face, and trusted voice) and PIN can be blocked through management controls. Upon restart or power-up the user can only use a is ableto use one of the configured methods at the devicelockscreen to login and the work profile lock screen.

## FIA_UAU.6/CREDENTIAL FIA_UAU.6/LOCKED

Additionally, the TOE requires the user to confirm their current password when accessing the "Settings>LockscreenandAOD->Screenlockandbiometrics"menuintheTOE'suserinterface.TheTOEcan disable Smart Lock through management controls. Only after entering their current user password can theuserthenelecttochangetheirpassword.

### FIA_UAU.7

The TOE's two lock screens (device lock screen, and work profile lock screen), by default, briefly display themostrecentlyenteredpasswordcharacterandthenobscuresthecharacterbyreplacingthe displayed character with a dot symbol. The user can configure the TOE's behavior for the device lock screen so that it does not briefly display the last typed character; however, the TOE always briefly displays thelast entered character for the work profilelock screen.Additionally,the TOE's device lock attempt.

#### FIA_UAU_EXT.1

The TOE's Key Hierarchy requires the user's password in order to derive the sHEK in order to decrypt otherKEKs and DEKs.Thus,until it has the user's password,theTOE cannot decrypt the DEKutilized by FBEtodecryptprotecteddata.

#### FIA_UAU_EXT.2

The TOE, when configured to require user authentication (as is the case in CC mode), allows only those

The Galaxy TabS6 devices do notsupport Edge applications, and are not available on these devices.


<a id="page-87"></a><!-- page:87 -->

## FIA_X509_EXT.1 MOD_WLANC_V1.0:FIA_X509_EXT.1/WLAN

basicConstraintsextensionandthattheCAflagissettoTRUEastheTOEimportsthecertificateintothe TOE'sTrustAnchorDatabase.IftheTOEdetectstheabsenceofeithertheextensionorflag,theTOEwill import the certificate as a user public key and add it to the keystore(not the Trust Anchor Database). TheTOE also checksforthepresence of the basicConstraints extension and CA flagineach CAcertificate eachcertificateinthepath(startingwiththepeer'scertificate)andfirstchecksforvalidityofthat certificate(e.g.,hasthecertificateexpired?orisitnotyetvalid?whetherthecertificatecontainsthe appropriate X.509 extensions [e.g., the CA flag in the basic constraints extension for a CA certificate, or thataservercertificatecontainstheServerAuthenticationpurposeintheextendedKeyUsagefield]), thenverifieseachcertificateinthechain(applyingthesamerulesasabove,butalsoensuringthatthe Issuer of each certificate matches the Subject in the next rung"up"in the chain and that the chain ends inaself-signedcertificatepresentineithertheToE'strusted anchordatabaseormatchesaspecified RootCA),andfinally theTOEperformsrevocation checkingforall certificatesinthechain.

## FIA_X509_EXT.2 MOD_WLANC_V1.0:FIA_X509_EXT.2/WLAN

### MOD_WLANC_V1.0:FIA_X509_EXT.6/WLAN

successfully. In addition, a user can import a new trusted CA certificate into the Keystore or an

TheTOEdoesnotestablishTLSorHTTPSconnectionsitself(beyond EAP-TLSused forWPA3/WPA2Wi-Fi revocationastherevocationserversarenotavailableuntil aftertheEAP-TLSconnectionisestablished. peercertificateandwillnotestablishthetrustedconnectionifthepeercertificatecannotbeverified (includingvalidity,certificationpath,andrevocation[throughCRLandOcSP]).

The VPN requires that for each VPN profile, the user specify the client certificate the TOE will use (the certificate must have been previously imported into the keystore) and specify the CA certificate to which theserver'scertificatemustchain.TheVPN thususes thespecifiedcertificatewhenattemptingto theIdentification(ID)Payloadreceivedfromtheserveragainstthecertificatesentbytheserver,and if theDNofthecertificatedoesnotmatchtheID,thentheTOEdoesnotestablishtheconnection.

The TOE supports both CRL and OCSP configurations for revocation checking. Only one of these will be used at a time (even if both are configured). OcSP takes precedence over CRL if a certificate provides information for checkingboth.The process of checking the revocation status of a certificate depends on the configuration on the device set by the admin.

If OcSPisconfigured(and if theAuthorityInformationAccess,AlA,extensionispresent),OcSPwill be usedtocheckthestatus.IfthecertificatelacksAlA,orifOcSPisnotconfiguredonthedevicetheTOE

![](figures/p0087_fig0.png)


<a id="page-88"></a><!-- page:88 -->

attemptstodeterminerevocationstatususingCRLs,if thecertificateincludesaCRLDistributionPoint (CDP).IftheTOEcannotestablishaconnectionwiththeserveractingastheCDPorOCSPserver,ordoes notreceiveapositiveconfirmationfromtheOcSPserver,theTOEwilldeemtheserver'scertificateas invalid andnotestablishaTLSconnectionwiththeserver.NotethattheVPNonlychecksOCSPfor revocation(ifitisconfigured onthedevice).

#### FIA_X509_EXT.3

chain from a certificate to a trust anchor). This class is also recommended to be used by third-party certificatestotheAndroidSystemTrustAnchorDatabase(anchorsshouldberetrieved andprovidedto PKIXParameters used by CertPathValidator). The available APls may be found here:

http://developer.android.com/reference/java/security/cert/package-summary.html

## 6.5 Security Management

## FMT_MOF_EXT.1 FMT_SMF.1

The TOE provides the management functions described in Table 8 - Security Management Functions. The table includes annotations describing the rolesthat have access toeach service and howto access theservice.TheTOEenforcesadministrativeconfiguredrestrictionsbyrejectinguserconfiguration (throughtheUi)whenattempted.ItisworthnotingthattheTOE'sabilitytospecifyauthorized application repositories takes the form of allowing enterprise applications (i.e., restricting applications to only those applications installed by an MDM Agent).

### MOD_BT_CLI_V1.0: FMT_SMF_EXT.1/BT

Functions.Thetableincludesannotationsdescribingtherolesthathaveaccesstoeachserviceandhow to access the service.The TOE enforces administrative configured restrictions by rejecting user configuration(through theUi)when attempted.

Wi-Fi Direct can be blocked topreventBluetooth HighSpeed accessbetween devices and NFC access can be blocked to prevent out of band pairing.

#### MOD_WLANC_V1.0:FMT_SMF_EXT.1/WLAN

Functions.Thetableincludesannotationsdescribingtherolesthathaveaccesstoeachserviceandhow to access the service.TheTOE enforces administrative configured restrictions by rejecting user configuration (through the Ul) when attempted.

#### MOD_VPNC_V2.4:FMT_SMF.1/VPN

The TOE provides the management functions described in Table 11 - VPN Security Management protocols and authentication techniques, and the crypto period for session keys.

Platform'skeystore)fortheTOEtousetoauthenticatetotheVPNgatewayduringIPsecpeer authenticationaswellasanX.509v3certificatetouseastheCAcertificate.

## SAMSUNG


<a id="page-89"></a><!-- page:89 -->

#### FMT_SMF_EXT.2

AusercanunenrollanMDMagentfrom thedeviceinoneoftwoways.First,ausercanrevoke the fashion, the device will remove the work profile, the work profile's applications and data. In effect, this translatestotheselectionsofwipingallsensitivedata(allworkprofiledata),removingallEnterprise and/orfingerprint).

user can only unenroll by wiping the entire device.By doing this, the user causes the device to wipe all data)aswellasremoveMDMpoliciesanddisablingCCmode(asthedevicereturnstofactorydefaults).

#### FMT_SMF_EXT.3

The TOE provides the userwith the ability to see all apps installed on the device that have administrative disabled)and thepermissionstheapphasonthedevice.

## 6.6 ProtectionoftheTSF

### FPT_AEX_EXT.1

The Linux kernel of the TOE's Android operating system provides address space layout randomization utilizing a non-cryptographickernel randomfunction toprovide8 unpredictablebits to thebase address cannotpredictthevalueofthebits.

#### FPT_AEX_EXT.2

### FPT_AEX_EXT.6

The T0E's Android 15 operating system utilizes 6.6/6.1/5.15/5.10 Linux kernels, whose memory management unit(MMu) enforces read,write, and execute permissions on all pages of virtual memory and ensures that write and execute permissions are not simultaneously granted on all memory (exceptions are only made for Dalvik JIT compilation).The Android operating system sets the ARM ProcessorenforcestheXNbits.FromAndroid'ssecuritydocumentation

(https://source.android.com/security/), Android supports"Hardware-based No eXecute (Nx) to prevent codeexecutiononthestackandheap".SectionD.5oftheARMv8ArchitectureReferenceManual containsadditionaldetailsabouttheMMUofARM-basedprocessors:

http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.ddi0487a.f/index.html.

#### FPT_AEX_EXT.3

The TOE's Android operating system provides explicit mechanisms to prevent stack buffer overruns (enabling-fstack-protector)inadditiontotakingadvantageofhardware-basedNoeXecutetoprevent executablebinariesandlibraries.

FPT_AEX_EXT.4

## SAMSUNG


<a id="page-90"></a><!-- page:90 -->

The TOE protects itself from modification by untrusted subjects using a variety of methods. The first protectionemployedbytheToEisaSecureBootprocessthatusescryptographicsignaturestoensure theauthenticityandintegrityofthebootloaderandkernelsusingdatafusedintothedeviceprocessor.

TheTOE's Secure Boot process employs a series of publickeystoform achain of trustthat operates as follows. The Application Processor (AP) contains the hash of the Secure Boot Public Key (a key embeddedintheendofthesignedbootloaderimage),anduponverifyingtheSBPKattachedtothe bootloader image, to ensure its integrity and authenticity before transitioning execution to the bootloader. The bootloader, in turn, contains the Image Signing Public Key (ISPK), which the bootloader will use to verify the signature on either kernel image (primary kernel image or recovery kernel image). The signing key type and hash type used are listed in Table 35 - Secure Boot Public Keys.

| Device | Signing Key | Hash |
| --- | --- | --- |
| AllS25/S24x/S22x/AllS21x(allprocessors) | ECDSAP384 | SHA-256 |
| Allotherdevices | RSA 2048 | SHA-256 |

NotethatwhenconfiguredforCommonCriteriamode,theTOEonlyacceptsupdatestotheTOEvia FOTA;however,whennotconfiguredforCCmode,theTOEallowsupdatesthroughthebootloader's ODINmode.TheprimarykernelincludesanembeddedFOTAPublicKey,whichtheTOEusestoverify the authenticity and integrity of FOTA update signatures (which contain a PKCS 2.1 PSS RSA 2048 w/ SHA-256signature).

The TOE protects access to the REK and derived HEK to only trusted applications* within the TEE (TrustZone).TheTOEkeymanagerincludesaTEEmodulethatutilizestheHEKtoprotectallotherkeys in the key hierarchy. All TEE applications are cryptographically signed, and when invoked at runtime (at the behest of an untrusted application),the TEEwill only load the trusted application after successfully verifying its cryptographic signature. Furthermore, the device encryption library checks the integrity of Daemon before servicing any requests. Without this TEE application, no keys within the TOE (including keys for ScreenLock, the keystore, and user data) can be successfully decrypted, and thus are useless.

sensoristiedtotheTEEsuchthatitcannotbeaccesseddirectlyfromAndroidbutcanonlybedone throughthebiometricsoftwareinsidetheTEE.AllbiometricdataismaintainedwithintheTEEsuchthat Android is only able toknow the result of a biometric process (such as enrollment or verification), and notanyofthedatausedinthatprocessitself.

ThethirdprotectionistheTOE'sinternalSecurityManagerwatchdogservice.TheSecurityManager managestheCC modeof theTOEbylookingforunsignedkernelsorfailuresfrom other,noncryptographicchecksonsystemintegrity,and upondetectionofafailureineither,disablestheCCmode useless.

Finally, the TOE's Android OS provides"sandboxing" that ensures each non-system mobile application

[^]: 8 A TrustZone application is a trusted application that executes in a hardware-isolated domain.

![](figures/p0090_fig0.png)


<a id="page-91"></a><!-- page:91 -->

utilizesharedmemory,butnotdirectlyaccessthememoryofanotherapplication)orfilesandcannot accessthememoryspaceorfilesofsystem-levelapplications.

#### FPT_AEX_EXT.5

TheTOEprovidesKernel AddressSpace Layout Randomization to ensure that thebase address of kernel-space memory mappings consist of six (6) unpredictable bits. This ensures that at each boot, the location of kernel data structuresincluding the corekernel begins at a random physical address, mapping the core kernel at a random virtual address in the vmalloc area, loading kernel modules at a random virtual address in the vmalloc area, and mapping system memory at a random virtual address in the linear area.

#### FPT_BBD_EXT.1

The TOE's hardware and software architecture ensures separation of the application processor (AP) from the baseband or communications processor (CP). While the AP and CP are part of the same SoC, they are separate physical components within the SoC with no shared components between them (such as memory) and communicate via a non-shared bus (i.e. no other chips can communicate via this bus). Froma software perspective,the AP and CP communicate logically through the Android Radio Interface Layer(RIL)daemon.Thisdaemon,whichexecutesontheAP,coordinatesallcommunicationbetween mobilearchitectureprovidesonlytheRlLdaemoninterface,theCPhasnomethodtoaccessthe resourcesofthesoftwareexecutingontheAP.

#### MOD_CPP_BIO_V1.1:FPT_BDP_EXT.1(KMD)

processing and match determination).All software inthebiometricsystemisinside theTEE boundary, whilethesensorsareaccessiblefromwithinAndroid.TheTEEhandlescallsforauthenticationmade fromAndroidwithonlythesuccessorfailureofthematchprovidedbacktoAndroid(andwhen service to check the enrolled templates for a match to the captured image.

### FPT_JTA_EXT.1

The TOE prevents access to its processor's JTAG interface by only enabling JTAG when the TOE has a special image written to its bootloader/TEE partitions. That special image must be signed by the processor's fuses).

#### FPT_KST_EXT.1 (KMD)

usercommandstheTOEtopowerdown,theTOErebootsitself,orbatteryisremoved),allkeysand

FPT_KST_EXT.2 (KMD)

![](figures/p0091_fig0.png)


<a id="page-92"></a><!-- page:92 -->

The TOE utilizes a cryptographic library consisting of an implementation of BoringSSL, the Kernel Crypto module, the SCrypto module, and the following system-level executables that utilize KEKs: fscrypt (on devices with FBE), eCryptfs, wpa_supplicant, and the keystore.

byensuringthatonlyauthenticatedentitiescanrequestutilizationoftheREK.Furthermore,theTOE TSFsoftware(thesystem-levelexecutables)protectsthoseplaintextDEKvaluesinmemorybothbynot FCS_CKM_EXT.4). Note again that the TOE does not use the user's biometric fingerprint to encrypt/protect key material (and instead only relies upon the user's password).

TheTOEalsoensuresthatbiometricdatausedforenrollingandauthenticatinguserscannotbe biometricactions,butthe dataresultingfrom that actionis notprovided backtothe callingprogram. The calling program only receives a notice of success of failure about the process.

#### FPT_KST_EXT.3(KMD)

The TOE does not provide any way to export plaintext DEKs orKEKs (including all keys stored in the keystore)astheTOEchainsallKEKstotheHEK/REK.

#### FPT_NOT_EXT.1

WhentheTOEencountersaself-testfailureorwhentheTOEsoftwareintegrityverificationfails,the TOE transitions to a non-operational mode.The user may attempt to power-cycle the TOE to see if the failure condition persists, and if it does persist, the user may attempt to boot to the recovery mode/kerneltowipedataandperformafactoryresetinordertorecoverthedevice.

### MOD_CPP_BIO_V1.1:FPT_PBT_EXT.1 (KMD)

The TOE requires the user to enter their password to enroll, re-enroll or unenroll anybiometric templates.WhentheuserattemptsbiometricauthenticationtotheToE,thebiometricsensortakesan imageofthepresentedbiometricforcomparisontotheenrolledtemplates.Thebiometricsystem comparesthecapturedimagetoallthestoredtemplatesonthedevicetodetermineifthereisamatch

### FPT_STM.1

asmobile applicationsneed the Android"SET_TiME"permissiontodoso.Likewise,onlyaprocesswith canalsomanuallysetthetimethroughtheToE'suserinterface.

#### FPT_TST_EXT.1

thattheyarefunctioningcorrectly.Thekernelitselfperformsknownanswertestsonitscryptographic algorithms toensure they areworking correctlyand theSecurityManagerserviceinvokes the self-tests of BoringSSL at start-up to ensure that those cryptographic algorithms are working correctly. The Chipsethardwareperformsapower-upself-testtoensurethatitsAESimplementationisworking,as does the TEE SCrypto cryptographic library. Should any of the tests fail, the TOE will reboot to see if that willcleartheerror.

![](figures/p0092_fig0.png)


<a id="page-93"></a><!-- page:93 -->

| Algorithm | Implemented in | Description |
| --- | --- | --- |
| AES encryption/ decryption | BoringSSL,SCrypto,Kernel Crypto, Chipset hardware | Comparison of known answer to calculated valued |
| ECDHkey agreement | BoringSSL | Comparisonofknownanswertocalculatedvalued |
| DRBG random bit generation | BoringSSL, SCrypto, Kernel Crypto | Comparison of known answer to calculated valued |
| ECDSA sign/verify | BoringSSL, SCrypto | Signoperationfollowedbyverify |
| HMAC-SHA | BoringSSL, SCrypto, Kernel Crypto | Comparison of known answer to calculated valued |
| RSA sign/verify | BoringSSL,SCrypto | Comparisonofknownanswertocalculatedvalued |
| SHA hashing | BoringSSL,SCrypto,Kernel Crypto | Comparisonofknownanswertocalculatedvalued |

## MOD_WLANC_V1.0:FPT_TST_EXT.1/WLAN MOD_VPNC_V2.4:FPT_TST_EXT.1/VPN

The TOE platform performs the previously mentioned self-tests to ensure the integrity of the WLAN client (wpa_supplicant) and the VPN client (libcharon.so) in addition to the cryptographic libraries used by the clients.

## FPT_TST_EXT.2/PREKERNEL FPT_TST_EXT.2/POSTKERNEL

The TOE ensures a secure boot process in which the TOEverifies the digital signature of the bootloader software for the Application Processor (using a public key whose hash resides in the processor's internal fuses) before transferring control. The bootloader, in turn, verifies the signature of the Linux kernel (either the primary or the recovery kernel) it loads.

Once the kernel has been loaded,the TOEuses dm-verity in ElO mode to protect the integrity of the system partition.After verifying the digital signature of the dm-verity hash tree(using the same public key that verifies the kernel image), the TOE will reject the loading of file system blocks where the integrity does not match, and return an I/O error (as if the block were unreadable).

#### FPT_TUD_EXT.1

The TOE's user interface provides a method to query the current version of the TOE software/firmware (Androidversion,basebandversion,kernelversion,buildnumber,andsecuritysoftwareversion)and hardware (model and version). Additionally, the TOE provides users the ability to review the currently installed apps (including 3rd party"built-in"applications) and their version.

### FPT_TUD_EXT.2(KMD)

When in CC mode, the TOE verifies all updates to the TOE software using a public key (FOTA public key) chainingultimatelytotheSecureBootPublicKey(SBPK),ahardwareprotectedkeywhoseSHA-256hash resides inside the application processor (note that when not in CC mode, the TOE allows updates to the TOE software through theDownload mode of the bootloader).After verifying an update's FOTA signature, the TOE will then install those updates to the TOE.

The application processing verifies the bootloader's authenticity and integrity (thus tying the bootloader and subsequent stages to a hardware root of trust:the SHA-256 hash of the SBPK,which cannot be reprogrammed afterthe"write-enable"fuse,hasbeenblown).

The Android OS on the TOE requires that all applications bear a valid signature before Android will install the application.

![](figures/p0093_fig0.png)


<a id="page-94"></a><!-- page:94 -->

#### FPT_TUD_EXT.3

The TOE requires that all applications be signed before they can be installed. Android uses a file format called APK topackagethe applicationinstallation.Thecontentsof theAPKarehashed and thensigned, the APK SignatureScheme in use).

signedbeforeapprovingtheinstallation.

Inadditiontothehashcheck,thereareseveralrulesrelatedtothecontentsoftheSigningBlockwhich can be found here:https://source.android.com/security/apksigning/v3.

#### FPT_TUD_EXT.6(KMD)

TheTOEmaintainsamonotonicversioncounterfortheTOEsoftware.Beforeanewupdatecanbe installed,theversionofthenewsoftwareisverifiedtotheversioncounter.Ifthenewimageisolder thanthecurrentversion,theupdatewillberejected andnotinstalled;onlyversionnumbersthatare equal toorgreaterthanthecurrentlysetnumbercanbeinstalledonthedevice.

### ALC_TSU_EXT

Samsungprovidesawebportalforreportingpotentialsecurityissues

(https://security.samsungmobile.com/securityReporting.smsb) with instructions about how to securely contact and communicate withSamsung.As an Android OEM, alsoworks with Google on reported secure.

pointtheupdateisprovidedtothewirelesscarriers.Thedeliverytimeforresolvinganissuedependson the severity, and can be as rapid as a few days before the carrier handoff for high priority cases.The wirelesscarriersperformadditionalteststoensuretheupdateswillnotadverselyimpacttheirnetworks weeks to asmuch as two months(depending on the type and severity of the update) toberolled out to customers.However,theCarriersalsoreleasemonthlyMaintenanceReleasesinordertoaddress security-critical issues, and Samsung itself maintains a security blog

(https://security.samsungmobile.com) in order to disseminate information directly to the public.

Furtherinformation about updates ishandled through the carrier release notes.Issues reported to Google directly arehandled throughGoogle'snotificationprocesses.

## 6.7 TOE Access

### FTA_SSL_EXT.1

TheTOEtransitionstoitslockedstateeitherimmediatelyafterauserinitiatesalockbypressingthe powerbuttonorafter aconfigurableperiodofinactivity.Aspartof thattransition,theTOEwill displaya lock screen to obscure the previous contents;however,the ToE's lock screen still allows a user to perform the functions listed in section 5.1.4.21 before authenticating. However, without authenticating first, a user cannot perform any related actions based upon these notifications (for example,they incoming phone call.

![](figures/p0094_fig0.png)


<a id="page-95"></a><!-- page:95 -->

OnpoweruptheTOEbootstothedevicelockscreen.Onthefirstboot,theusercanonlymake emergency calls, receive calls,enter their password or see notifications from apps that do not require user authentication(apps that have requested the use of Device Encrypted^storage during installation).

#### FTA_TAB.1

The TOE can be configured by an administrator to display a message on the lock screen using an MDM.

#### MOD_WLANC_V1.0:FTA_WSE_EXT.1

The TOE allows an administrator to specify (using an MDM) a list of wireless networks (SSIDs) to which theusermaydirecttheTOEtoconnect.WhennotenrolledwithanMDM,theTOEallowstheuserto controltowhichwirelessnetworkstheToEshouldconnect,butdoesnotprovideanexplicitlistofsuch networks,rathertheusermayscanforavailablewirelessnetwork(ordirectlyenteraspecificwireless network),and thenconnect.Onceauserhasconnectedtoawirelessnetwork,theToEwill

## 6.8 TrustedPath/Channels

> [!NOTE]
> ## MOD_BT_V1.0:FTP_BLT_EXT.1 MOD_BT_V1.0:FTP_BLT_EXT.3/BR MOD_BT_V1.0:FTP_BLT_EXT.3/LE

The TOE provides support for both Bluetooth BR/EDR and Bluetooth LE connections.The TSF ensures connection).

#### MOD_BT_V1.0:FTP_BLT_EXT.2

Since the TOE requires an encrypted connection between itself and another Bluetooth device, if the remotedevicestopsencryption,theTSFwillforcetheterminationoftheconnection.Anewconnection shouldre-establishtheencryptedchannel (and if not,theconnectionwill notbesuccessful).

## FTP_ITC_EXT.1 MOD_WLANC_V1.0:FTP_ITC.1/WLAN

The TOE provides secured(encrypted and mutually authenticated) communication channels between itself and other trusted ITproducts through the use of802.11-2012,802.1X,and EAP-TLS,TLS,HTTPS andIPsec.TheTOEpermitsitselfand applicationstoinitiatecommunicationsviathetrustedchannel, and theToEinitiatescommunicationviathetrustedchannelforconnectiontoawirelessaccesspoint. TheTOEprovidesaccesstoTLSandHTTPSviapublishedAPlsthatareaccessibletoanyapplicationthat needsanencryptedend-to-end trustedchannel.TheTOEalsomeetsthePP-ModuleforVirtualPrivate Network(VPN)Clients.

## 6.9 Work Profile Functionality

This section specifically enumeratesthefunctionality specifically provided when a work profilehasbeen created.

#### FDP_ACF_EXT.1.2

The TOE,through a combination of Android's multi-user capabilities and Security Enhancements(SE) for Android,providestheabilitytocreateanisolatedprofilewithinthedevice.Withinaworkprofile a applications outside the work profile cannot see, share or even copy data to those inside the work profile and vice versa. Exceptions to the boundary (such as allowing a copy operation) must be

![](figures/p0095_fig0.png)


<a id="page-96"></a><!-- page:96 -->

configured by the administrator via policy. Furthermore, the work profile boundary policy can control withintheworkprofiletoaccessthoseservices.

#### FIA_AFL_EXT.1

The work profile maintains, in flash, the number of failed logins since the last successful login, and upon reaching the maximum number of incorrect logins, the work profile performs a full wipe of data protected by Knox (i.e. data inside the work profile). An administrator can adjust the number of failed loginsforthehybridandpasswordloginmechanismfromthedefaultoftwentyfailedloginstoavalue betweenoneandthirtythroughanMDM.

#### FIA_UAU_EXT.4(KMD)

#### FIA_UAU.5

The work profile allows the user to authenticate using a password, or a hybrid method requiring both a biometricand thepasswordatthesametime.TheTOEprohibitsotherauthenticationmechanisms,such as pattern, PiN, or biometric by themselves.

#### FIA_UAU.6/LOCKED

Theworkprofilerequirestheusertoentertheirpasswordinordertounlocktheworkprofile. Additionally, the work profile requires the user to confirm their current password when accessing the "Knox Settings -> Knox unlock method" menu in the work profile user interface. Only after entering their

#### FIA_UAU.7

Theworkprofileallowstheusertoentertheuser'spasswordfromthelockscreen.Theworkprofilewill, the next character in the password, at which point the work profile obscures the character by replacing the characterwith a dotsymbol.

The work profile can also be configured for hybrid authentication. In this case the user is prompted to attemptisunsuccessful,theuserispromptedagaintoenterthebiometric.Tosuccessfullylogin,botha validbiometricandthecorrectpasswordmustbeentered.

#### FMT_MOF_EXT.1&

#### FMT_SMF_EXT.1

Theworkprofilegrantstheadminadditionalcontrolsovertheworkprofilebeyondthoseavailableto the device as a whole. The primary additional control is over sharing data to and from the work profile.

The control over the camera and microphone within the work profile only affects accessto those resourcesinsidetheworkprofile,notoutsidetheworkprofile.Ifeitheroftheseisdisabledoutsidethe workprofilethentheywill notbeavailablewithintheworkprofile,evenif theyareenabled.

whole.Specific differences of the impact of a work profile function are noted inTable 8-Security ManagementFunctions.

FTA_SSL_EXT.1

![](figures/p0096_fig0.png)


<a id="page-97"></a><!-- page:97 -->

The work profile transitions to itslocked state eitherimmediately after a user initiates a lock by pressing theworkprofilelockbuttonfromthenotificationbarorafteraconfigurableperiodofinactivity,and as partofthattransition,theworkprofilewilldisplayalockscreentoobscurethepreviouscontents.When the work profile is locked, it can still display calendar appointments and other notifications allowed by theadministratortobeshown outside theworkprofile(inthenotificationarea).However,without

The work profile timeout is independent of the TOE timeout and as such can be set to different values.

![](figures/p0097_fig0.png)

