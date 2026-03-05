---
source: ppmdf_v33/ppmdf_v33.pdf
total_pages: 173
generated: 2026-03-05
---

<a id="page-1"></a><!-- page:1 -->

## Mobile Device Fundamentals

![](figures/p0001_fig0.png)


<a id="page-2"></a><!-- page:2 -->

## Revision History

| Version |  | 1DateComment |
| --- | --- | --- |
| 1.0 | 2013-I 10-21 | Initial Release |
| 1.1 | 2014- 01-12 | Typographical changes and additional clarifications in application notes.Removed assignment from FCS_TLS_EXT.1 and limited testing to those ciphersuites in both FCS_TLS_EXT.1 and FCS_TLS_EXT.2. |
| 2.0 | 2015-1 09-14 | Included changes based on Technical Rapid Response Team Decisions. Clarified many ：requirements and evaluation activities.Mandated objective requirements: ·Application Access Control (FDP_ACF_EXT.1.2) ·VPN Information Flow Control(FDP_IFC_EXT.1) Addednewobjectiverequirements: ·Suite B cryptography for IEEE 802.11 ·Certificate enrollment ·Protection of additional key material types ·Heap overflow protection ·Bluetoothrequirements ·Cryptographic operation services for applications ·Remote Attestation (FPT_NOT_EXT.1) |

- 3.0 2015-1 Included changes based on Technical Rapid Response TeamDecisions.

09-17 Clarifiedmanyrequirements and evaluation activities.

Mandatedobjectiverequirements:

- ·Generation of AuditRecords (FAU_GEN.1)

- ·Audit Storage Protection (FAU_STG.1)

- ·LockScreen DAR(FDP_DAR_EXT.2)

- ·Audit Storage Overwrite (FAU_STG.4)

- ·DiscardBluetooth ConnectionAttempts fromBluetoothAddresses withExisting Connection (FIA_BLT_EXT.3)

- ·JTAG Disablement (FPT _JTA)

Addednew objectiverequirements:

- ·Application Backup

- ·BiometricAuthenticationFactor

- ·Access Control

- ·User Authentication

- ·Bluetooth Encryption

WLANclientrequirementsmoved toExtendedPackageforWLANClient.

BYODUseCase

Added SFRs to support BYOD Use Case

Updated key destruction SFR

- 3.1 2017- Included changes based on Technical Rapid Response Team Decisions and incorporated 04-05 Technical Decisions.

Modifiedbiometricrequirements:

- FIA_UAU.5 - Added iris, face, voice and vein as supported modalities, in addition to fingerprint (allowed in version 3)

- FIA_BMG_EXT.1.2 - SAFAR was changed to an assignment of a SAFAR no greater than 1:500.

- ·FIA_BMG_EXT.1.1 - Clarified AA to specify that vendor evidence is acceptable and expectations of evidence provided.

- ·FIA_AFL_EXT.1 - Updated to allow each biometric modality to utilize an individual or shared counter.

FCS_TLSC_EXT.1.1 - Removed TLS ciphersuites that utilized SHA1 and updated optional ciphersuites tobeuniformed acrossPPs.

FCS_STG_EXT.2.2 - Modified to require long term trusted channel key material be encrypted by an approved method.


<a id="page-3"></a><!-- page:3 -->

- FIA_UAU_EXT.1.1 -Modified to allow the long term trusted channel key material to be available prior to password being entered at start-up. 3.2 2021Removed TLS SFRs and utilized TLS Functional Package 04-15 RemovedBluetoothSFRsandutilizedBluetoothModule.BluetoothSFRmovedto ImplementationDependent. FPT_TUD_EXT.4.2 renumbered to FPT_TUD_EXT.5.1 3.3 2022Integrated Biometrics cPP Module,Included changes based on Technical Rapid Response 09-12 TeamDecisions and open issuesfrom GitHub. ·Removed biometric definitionsfromTech Terms ·Removed FDP_PBA ·Removed FIA_BMG ·Updated FIA_UAU.5 to support bio cPP module · Moved FTA_TAB.1 to mandatory · Moved FAU_SAR.1 to mandatory ·Added ECD ·UpdatedWLANClientreferencefromExtendedPackagetoModule · Removed Diffie-Hellman group 14 selection from FCS_CKM.1.1 and FCS_CKM.2.1/UNLOCKED

## Contents

```
Introduction 1.1 Objectives of Document 1.2Terms 1.2.1 Common Criteria Terms 1.2.2 Technical Terms 1.3 ScopeofDocument 1.4 Intended Readership 1.5 TOE Overview 1.6 TOE Usage 2 Conformance Claims 3 SecurityProblemDescription 3.1 Threats 3.2 Assumptions 3.3 OrganizationalSecurityPolicies 4 SecurityObjectives 4.1 Security Objectives for the TOE 4.2 Security Objectivesfor the Operational Environment 4.3 Security Objectives Rationale 5 Security Requirements 5.1 SecurityFunctionalRequirements 5.1.1 AuditableEvents forMandatorySFRs 5.1.2 Class:SecurityAudit (FAU) 5.1.3 Class: Cryptographic Support (FCS) 5.1.4 Cryptographic Storage (FCS_STG_EXT) 5.1.5 Class:User Data Protection (FDP) 5.1.6 Class:Identification and Authentication (FIA) 5.1.7 Class: Security Management (FMT) 5.1.8 Class:Protection ofthe TSF (FPT) 5.1.9 Class:TOE AcceSs (FTA) 5.1.10 Class:Trusted Path/Channels (FTP) 5.1.11 TOE Security Functional Requirements Rationale 5.2 Security Assurance Requirements 5.2.1 Class ASE:Security Target 5.2.2 Class ADV:Development 5.2.3 Class AGD:Guidance Documentation 5.2.4 Class ALC: Life-cycle Support 5.2.5 Class ATE:Tests 5.2.6 ClassAVA:VulnerabilityAssessment Appendix A － OptionalRequirements A.1Strictly Optional Requirements A.1.1 Class:Identification and Authentication (FIA) A.2Objective Requirements A.2.1 Class: Security Audit (FAU) A.2.2 Class: Cryptographic Support (FCS) A.2.3 Class:User Data Protection (FDP) A.2.4 Class:Identification and Authentication (FIA) A.2.5 Class: Security Management (FMT) A.2.6 Class:Protection of the TSF (FPT) A.3Implementation-dependent Requirements A.3.1Bluetooth A.3.1.1( Class:User Data Protection (FDP) Appendix B Selection-basedRequirements B.1 Class: Cryptographic Support (FCS)
```


<a id="page-4"></a><!-- page:4 -->

          - [Class:User Data Protection (FDP)](#page-129) — p.129
          - [Class:Protection of the TSF (FPT)](#page-130) — p.130
            - [Class:Identification and Authentication (FIA)](#page-115) — p.115
            - [Class: Security Management (FMT)](#page-73) — p.73
          - [Design Description](#page-164) — p.164
    - [H.3 Personally-owned device for personal and enterprise use H.4](#page-167) — p.167


<a id="page-5"></a><!-- page:5 -->

## 1 Introduction

## 1.1objectivesofDocument

The scope of this Protection Profile (PP) is to describe the security functionality of mobile devices in terms of [CC] and to define functional and assurance requirements for such devices.

## 1.2 Terms

ThefollowingsectionslistCommonCriteriaandtechnologytermsusedinthisdocument.

## 1.2.1CommonCriteriaTerms

| Assurance | GroundsforconfidencethataTOEmeetstheSFRs[CC]. |
| --- | --- |
| Base Protection Profile (Base- PP) | ProtectionProfileusedas abasistobuild aPP-Configuration. |
| Collaborative Protection Profile (cPP) | A ProtectionProfiledevelopedbyinternational technical communities and approvedby multiple schemes. |
| Common Criteria (CC) | Common Criteria for Information Technology Security Evaluation (International Standard ISO/IEC 15408). |
| Common Criteria Testing Laboratory | Within the context of the Common CriteriaEvaluation and ValidationScheme (CCEVS),an IT security evaluation facility accredited by the National Voluntary Laboratory AccreditationProgram(NVLAP) and approved by the NIAPValidation Body to conduct Common Criteria-based evaluations. |
| Common Evaluation Methodology (CEM) | Common Evaluation Methodology for Information Technology Security Evaluation. |
| Distributed TOE |  |
| Extended Package (EP) | A deprecated document form for collecting SFRs that implement a particular protocol, technology, or functionality. See Functional Packages. |
| Functional Package (FP) | A document that collects SFRs for a particular protocol, technology, orfunctionality. |
| Operational Environment (OE) | Hardware and software that are outside the TOE boundary that support the TOE functionality and security policy. |
| Protection Profile (PP) | Animplementation-independentsetofsecurityrequirementsfor a category ofproducts. |
| Protection Profile Configuration (PP- Configuration) | A comprehensive set of security requirementsfor a product type that consists of at least oneBase-PPand atleastonePP-Module. |
| Protection (PP-Module) | An implementation-independent statement of security needs for a TOE type complementary Profile Moduleto one or more Base-PPs. |
| Security Assurance Requirement (SAR) | A requirementtoassure thesecurityoftheTOE. |
| Security Functional Requirement (SFR) | ArequirementforsecurityenforcementbytheTOE |
| Security Target (ST) | A set of implementation-dependent security requirements for a specific product. |
| Target of | Theproduct under evaluation. |


<a id="page-6"></a><!-- page:6 -->

> [!NOTE]
> ## TOE Security Functionality (TSF)
> The security functionality of the product under evaluation.

TOE Summary A description of how a TOE satisfies the SFRs in an ST. Specification (TSS)

## 1.2.2TechnicalTerms

| AddressSpace Layout (ASLR) | eAn anti-exploitation feature, which loads memory mappings into unpredictable locations. ASLR makes it more difficult for an attacker to redirectcontrol to code that theyhave Randomizationintroducedintothe addressspaceofaprocessorthekernel. |
| --- | --- |
| Administrator | The Administrator is responsible for management activities,including setting the policy thatis appliedbytheenterpriseon theMobileDevice.This administratorislikelytobe acting remotely and could be the Mobile Device Management (MDM) Administrator acting through an MDM Agent. If the device is unenrolled,the user is the administrator. |
| Auxiliary Boot Modes | Auxiliarybootmodesarestatesinwhichthedeviceprovidespowertooneormore components toprovide an interfacethat enables an unauthenticated user tointeractwith either a specificcomponentor several components that exist outsideofthe device'sfully authenticated,operational state. |
| Biometric Factor (BAF) | Authentication factor, which uses biometric sample, matched to a biometric authentication Authentication template to help establish identity. |
| Common Application Developer | Application developers(or software companies) often produce many applications under the same name.Mobile devices often allow shared resources by such applications where otherwiseresourceswouldnotbeshared. |
| Critical Security Parameter (CSP) | Security-related information whose disclosure or modification can compromise the security of a cryptographic module or authentication system. |
| Data | Program/application or data files that are stored or transmitted by a server or Mobile Device (MD). |
| Data Encryption Key (DEK) | A key used to encrypt data-at-rest. |
| Developer Modes | Developer modes arestates in which additional services are available to a userin order to provide enhanced system accessfor debugging of software. |
| Encrypted Software Keys | These keys are stored in the main file system encrypted by another key and can be changed and sanitized. |
| Enrolled State | The state in which the MobileDevice is managed with active policy settings from the administrator. |
| Enterprise Data | Enterprise data is any data residing in the enterprise servers, or temporarily stored on Mobile Devices to which the Mobile Device user is allowed access according to security |
| Ephemeral Keys | Thesekeys are stored involatilememory. |
| File Encryption Key (FEK) | A DEK used to encrypt a file or a director when File Encryption is used. FEKs are unique to each encrypted file or directory. |
| Hardware- Isolated Keys | The OS can only access these keys by reference, if at all, during runtime. |
| Hybrid Authentication | Ahybridauthenticationfactoris onewhereauserhastosubmitacombinationofa biometric sample and a PIN or password and both must pass. If either factor fails, the entire attemptfails.Theusershall notbemade aware ofwhichfactorfailed,ifeitherfails. |
| Immutable Hardware Key | Thesekeys are stored ashardware-protected rawkey and cannot be changed or sanitized. |
| Key Chaining | The method of using multiple layers of encryption keys to protect data. A top layer key encrypts a lower layer key, which encrypts the data; this method can have any number of |


<a id="page-7"></a><!-- page:7 -->

|  | layers. |
| --- | --- |
| Key Encryption Key (KEK) | A key used to encrypt other keys,such as DEKs or storage that contains keys. |
| Locked State | Powered on but most functionality is unavailable for use. User authentication is required to access functionality. |
| MDM Agent | The MDM Agent is installed on a Mobile Device as an application or is part of the Mobile Device's OS.The MDM Agent establishes a secure connection back to the MDM Server controlled by the administrator. |
| Minutia Point | Friction ridge characteristics that are used toindividualize a fingerprint image.Minutia are the points where friction ridges begin, terminate, or split into two or more ridges. In |
| Mobile Device (MD) | Adevicewhichiscomposedofahardwareplatform anditssystemsoftware.Thedevice typically provides wireless connectivity and may include software for functions like secure messaging,email,web,VPN(VirtualPrivateNetwork)connection,andVoIP(Voice over IP), for access to the protected enterprise network, enterprise data and applications, and for communicating to other Mobile Devices. |
| Mobile Device Management (MDM) | mobile devices. This system consists of two primary components: the MDM Server and the MDM Agent. |
| Mobile Device User (User) | ontheusecase,thiscanbethedeviceowneroranindividualauthorizedbythedevice owner. |
| Modality (Biometrics) | A type or class of biometric system, such as fingerprint recognition, facial recognition, iris recognition,voicerecognition,signature/sign,and others. |
| Mutable Hardware Key | These keys are stored as hardware-protected raw key and can be changed or sanitized. |
| Operating System (OS) | Softwarethatrunsatthehighestprivilegelevelandcandirectlycontrolhardware resources. Modern Mobile Devices typically have at least two primary operating systems: one, which runs on the application processor and one, which runs on the cellular baseband processor. The OS of the application processor handles most user interactions and provides theexecutionenvironmentfor apps.The OSofthecellularbasebandprocessorhandles communicationswiththecellularnetworkandmaycontrolotherperipherals.Theterm OS, without context, may be assumed to refer to the Os of the application processor. |
| PIN Authentication Factor | A PINisasetofnumericor alphabeticcharactersthatmaybeused inadditionto a 1biometric factortoprovide a hybrid authentication factor.Atthis time it is not considered asastand-aloneauthenticationmechanism.APINisdistinctfromapasswordinthatthe allowed characterset and requiredlengthof aPINistypicallysmallerthan thatof a password as it is designed to be input quickly. |
| Password Authentication Factor | A type of authentication factor requiring the user to provide a secret set of characters to 1gainaccess. |
| State | Powered OffThe device hasbeen shut down such that no TOE function can be performed. |
| Protected Data (PD) | Protecteddata is all non-TSFdata,including alluser orenterprisedata.Some or allofthis data maybe considered sensitive data aswell. |
| Root Encryption Key (REK) | A key tied tothe deviceused to encrypt otherkeys. |
| SensitivedataS | Sensitive data shall be identified in the TSS section of the Security Target (ST) by the ST author.Sensitivedataisasubsetor alloftheProtecteddata.Sensitivedatamayinclude all user or enterprise data or may be specific application data such as emails,messaging, documents, calendar items, and contacts. Sensitive data is protected while in the locked state (FDP_DAR_EXT.2). |
| Software Keys | The OS access therawbytes of thesekeys duringruntime. |
| TSF Data | Data for the operation of the TSF upon which the enforcement of the requirements relies. |
| Trust Anchor Database | A list of trusted root Certificate Authority certificates. |
| Unenrolled State | The state in which the Mobile Device is not managed. |


<a id="page-8"></a><!-- page:8 -->

Powered on and device functionality is available for use.Implies user authentication has occurred (when so configured).

Verification (Biometrics)

A taskwhere thebiometric system attempts to confirm anindividual's claimed identityby templates.

### 1.3ScopeofDocument

ThescopeoftheProtectionProfilewithinthedevelopmentandevaluationprocessisdescribedinthe Common Criteria for Information Technology Security Evaluation[CC]. In particular,a PP defines the IT s tobeofferedbythatTOE tomeetstatedrequirements[CC].

### 1.4IntendedReadership

The target audiences of this PP areMobile Device developers, CC consumers,evaluators and schemes.

### 1.5TOEOverview

ThisassurancestandardspecifiesinformationsecurityrequirementsforMobileDevicesforuseinan enterprise.AMobileDeviceinthecontextofthisassurancestandardisadevice,whichiscomposedof a hardware platform and its system software.The device typically provides wireless connectivity and may include software for functions like secure messaging,email, web,VPN connection,and VoIP (Voice over IP), for access totheprotected enterprise network,enterprise data and applications,andfor communicating to otherMobileDevices.

Figure1 illustrates the network operating environment of theMobileDevice.

![Figure1:MobileDeviceNetworkEnvironment](figures/p0008_fig0.png)
*Figure1:MobileDeviceNetworkEnvironment*

Examples ofa"Mobile Device"that should claim conformance to this Protection Profile include smartphones, tablet computers,and otherMobileDeviceswith similar capabilities.

keystorageservicesto supportthe secure operation of applicationson thedevice.Additional security features such as security policy enforcement, application mandatory access control, anti-exploitation features,

This assurance standard describesthese essential security services provided bytheMobileDevice and serves asafoundationfor asecuremobilearchitecture.ThewirelessconnectivityshallbevalidatedagainstthePPModuleforWirelessLANClients,version1.0.If themobiledevice containsBluetoothfunctionality(i.e.,has Bluetoothhardware),theBluetoothconnectivity shallbe evaluated against thePP-ModuleforBluetooth, version 1.0.As illustrated in Figure 2, it is expected that a typical deployment would also include either thirdparty or bundled components.Whether these components are bundled as part of the Mobile Device by the manufacturer or developed by a third-party,they must be separately validated against the related assurance standards such as the PP-Module for MDM Agent,PP-Module forVPN Client,PP-Module forVVoIP, and cPPModuleforBiometrics.Itistheresponsibilityofthearchitectoftheoverallsecuremobilearchitectureto ensure validation of these components.Additional applications that may come pre-installed on the Mobile email client and webbrowser.


<a id="page-9"></a><!-- page:9 -->

## 1.6 TOE Usage

that list those selections,assignments,and objective requirements that best support the use cases identified requireadditionalconfigurationandapplicationstoachievethedesiredsecurity.Aselectionoftheseuse casesiselaboratedbelow.

usecases.Readers can expect those requirements tobemademandatoryin a future revision of this protection profile, and industry should aim to include that security functionality in products in the near-term.

As of publication of this version of theProtectionProfile,meeting the requirements in Section 5 Security Requirementsisnecessaryforallusecases.

## [USECAsE1]Enterprise-owneddeviceforgeneral-purpose enterpriseuseand limitedpersonal use

Anenterprise-owneddeviceforgeneral-purposebusinessuseiscommonlycalledCorporatelyOwned, PersonallyEnabled(COPE).Thisusecaseentailsasignificantdegreeofenterprisecontrolover configuration and,possibly, software inventory. The enterprise elects to provide users with Mobile Devices and additional applications (such as VPN or email clients) in order to maintain control of their Enterprisedataandsecurityoftheirnetworks.UsersmayuseInternetconnectivitytobrowsethewebor control of the enterprise.

For changes to included SFRs, selections,and assignments required for this use case, see H.1 Enterprise-owned device for general-purpose enterprise use and limited personal use.

## [USECAsE2]Enterprise-owneddeviceforspecialized,highsecurityuse

Anenterprise-owneddevicewithintentionallylimitednetworkconnectivity,tightlycontrolled communicate via its Wi-Fi or cellular radios with the enterprise-run network,which may not even permit connectivity to theInternet.Use of the device may entail compliance with policies that are more information. As in the previous case, the enterprise will look for additional applications providing enterpriseconnectivityandservicestohaveasimilarlevelofassuranceastheplatform. ForchangestoincludedSFRs,selections,andassignmentsrequired for thisuse case,seeH.2

Enterprise-owned device for specialized, high security use.

## [USECAsE3]Personally-owneddeviceforpersonalandenterpriseuse

Apersonally-owneddevicethatisusedforbothpersonalactivitiesandenterprisedataiscommonly called BringYour Own Device (BYOD).The device may be provisioned for access to enterprise resources after significant personal usage has occurred.Unlikein the enterprise-owned cases,the enterprise is limitedinwhatsecuritypolicies itcanenforcebecause theuser purchased the deviceprimarilyfor personal use and is unlikely to accept policies that limit thefunctionality of the device.However,because the enterprise allows the user full (or nearly full) access to the enterprise network,the enterprise will require their own security controls to ensure that enterprise resources are protected from potential threats posed by the personal activities on the device. These controls could potentially be enforced by a activities,orbyathird-partyapplicationthatprovidesaccesstoenterpriseresourcesandleverages securitycapabilitiesprovidedbythemobiledevice.Basedupontheoperationalenvironmentandthe acceptableriskleveloftheenterprise,thosesecurityfunctionalrequirementsoutlinedinSection5 SecurityRequirements of this PP along with theselections in theUse Case3 template defined in

For changes to included SFRs, selections, and assignments required for this use case, see H.3

![](figures/p0009_fig0.png)

MobileDevice

*Figure2:OptionalAdditionalMobileDeviceComponents*


<a id="page-10"></a><!-- page:10 -->

Personally-owneddeviceforpersonal andenterpriseuse.

## [USECAsE4]Personally-owneddeviceforpersonalandlimitedenterpriseuse

A personally-owned device that is used for both personal activities and enterprise data is commonly calledBringYour OwnDevice(BYOD).Thisdevicemaybeprovisionedforlimited accesstoenterprise resources such as enterprise email.Because the user does not have full access to the enterprise or enterprise may want secure email and webbrowsing with assurance that the servicesbeing provided to those clients by the Mobile Device are not compromised.Based upon the operational environment and the acceptablerisklevelof the enterprise,those securityfunctional requirements outlined inSection 5 SecurityRequirements of thisPP are sufficientfor thesecureimplementationof thisBYODuse case.


<a id="page-11"></a><!-- page:11 -->

## 2 Conformance Claims

## ConformanceStatement

AnSTmustclaimexactconformancetothisPP,asdefinedintheCCandCEMaddendaforExact Conformance, Selection-based SFRs,and Optional SFRs (dated May 2017).

ThefollowingPP-ModulesareallowedtobespecifiedinaPP-Configurationwith thisPP.

- ·PP-ModuleforVirtualPrivateNetwork(VPN)Clients,version2.4

- PP-ModuleforBluetooth,version1.0

- PP-Module for Mobile Device Management Agent,version 1.0

- PP-ModuleforWirelessLAN Clients,version 1.0

- BiometricEnrollment andVerification,version 1.1

#### CCConformanceClaims

This PP is conformant toParts 2 (extended) and 3 (conformant) of Common Criteria Version 3.1,Revision 5.

#### PPClaim

#### PackageClaim

This PP is Functional Package for Transport Layer Security (TLS), version 1.1 Conformant.


<a id="page-12"></a><!-- page:12 -->

## 3 Security Problem Description

### 3.1 Threats

Mobile devices are subject to the threats of traditional computer systems along with those entailed by their mobile nature.The threats considered in this PP are those of network eavesdropping,network attacks, physical access,malicious or flawed applications,persistent presence, and backup as detailed in the following sections.

#### T.NETWORK_EAVESDROP

An attackerispositioned on a wireless communicationschannel orelsewhere on the network infrastructure. Attackers may monitor and gain access to data exchanged between the Mobile Device and other endpoints.

#### T.NETWORKATTACK

Anattackerispositionedonawirelesscommunicationschannelorelsewhereonthenetwork infrastructure.AttackersmayinitiatecommunicationswiththeMobileDevice oraltercommunications s alsoinclude malicious webpages or email attachments,which are usually delivered to devices over the network.

#### T.PHYSICAL_ACCESS

An attacker,with physical access,may attempt to access user data on the Mobile Device including credentials.Thesephysicalaccessthreatsmayinvolveattacks,whichattempttoaccessthedevice through external hardware ports,impersonate the user authentication mechanisms, through its user interface,and also through direct and possibly destructive access to its storage media.Note:Defending against device re-use after physical compromise is out of scope for this ProtectionProfile.

#### T.MALICIOUS_APP

Applications loaded onto the MobileDevice may include malicious or exploitable code.This code could be included intentionally or unknowingly by the developer, perhaps as part of a software library. Malicious apps may attempt to exfiltrate data to which they have access.They may also conduct attacks againsttheplatform'ssystemsoftware,whichwillprovidethemwithadditionalprivilegesandtheability to conduct further malicious activities. Malicious applications may be able to control the device's sensors (GPS,camera,microphone) to gather intelligence about the user's surroundings even when those attackeraccesstoperformnetwork-basedorphysicalattacksthatotherwisewouldhavebeenprevented

#### T.PERSISTENT_PRESENCE

Persistentpresenceonadevicebyanattackerimpliesthatthedevicehaslostintegrityandcannot regain it.The device has likelylost thisintegrity due to some other threat vector,yet the continued controlledbyanadversaryaswellasbyitslegitimateowner.

## 3.2Assumptions

Thespecific conditionslistedbelow areassumed toexistin theTOE's OperationalEnvironment.These includeboth practical realities in the development of the TOE security requirements and the essential environmentalconditionsontheuseoftheToE.

#### A.CONFIG

It is assumed that theTOE's securityfunctions are configured correctlyin a manner to ensure that the TOE security policies will be enforced on all applicable network traffic flowing among the attached networks.

#### A.NOTIFY

It is assumed that themobile user will immediately notifythe administrator if theMobileDeviceislost or stolen.

#### A.PRECAUTION

It is assumed that themobile user exercises precautions toreduce theriskofloss or theftof theMobile Device.

#### A.PROPER_USER

Mobile Device users are not willfully negligent or hostile, and use the device within compliance of a reasonableEnterprisesecuritypolicy.

### 3.3OrganizationalSecurityPolicies

ThisdocumentdoesnotdefineanyadditionalOsPs.


<a id="page-13"></a><!-- page:13 -->

## 4 SecurityObjectives

## 4.1SecurityObjectivesfortheToE

#### O.PROTECTED_COMMS

To address the networkeavesdropping(T.NETWORK_EAVESDROP)and network attack (T.NETWORK_ATTACK) threats described in Section 3.1 Threats, concerning wireless transmission of EnterpriseanduserdataandconfigurationdatabetweentheTOEandremotenetworkentities, conformantTOEswilluseatrustedcommunicationpath.TheTOEmustbecapableofcommunicating using mutually authenticated TLS,EAP-TLS,HTTPS,802.1X, and 802.11-2012.The TOE may optionally communicateusing thesestandardprotocols:IPsec,mutually-authenticated DTLS,orBluetooth.These protocolsarespecifiedbyRFCsthatofferavarietyofimplementationchoices.Requirementshavebeen interoperability and resistance to cryptographic attack.

While conformant TOEs must support all of the choices specified in the ST including any optional SFRs defined in this PP, they may support additional algorithms and protocols. If such additional mechanisms are not evaluated,guidance must be given to the administrator to make clear the fact that they were not evaluated.

#### O.STORAGE

ToaddresstheissueoflossofconfidentialityofuserdataintheeventoflossofaMobileDevice (T.PHYSICAL_ACCESS), conformant TOEs will use data-at-rest protection.The TOE will be capable of encrypting data and keys stored on the device and will preventunauthorized access toencrypted data.

#### O.CONFIG

TOEs will provide the capability to configure and apply security policies defined by the user and the Enterprise Administrator.If Enterprise security policies are configured these must be applied in precedence of user specified security policies.

#### O.AUTH

ToaddresstheissueoflossofconfidentialityofuserdataintheeventoflossofaMobileDevice (T.PHYSICAL_ACCESS), users are required to enter an authentication factor to the device prior to accessing protected functionality and data. Some non-sensitive functionality (e.g., emergency calling, automaticallylockfollowing a configured period of inactivityin an attempt toensure authorization will berequiredintheeventofthedevicebeinglostorstolen.

Authentication of the endpoints of a trusted communicationpathis requiredfor network access to ensure attacks are unable to establish unauthorized network connections to undermine the integrity of the device.

RepeatedattemptsbyausertoauthorizetotheTSFwillbelimitedorthrottledtoenforceadelay betweenunsuccessful attempts.

#### O.INTEGRITY

ToensuretheintegrityoftheMobileDeviceismaintainedconformantTOEswillperformself-teststo

To address theissueof an application containingmalicious orflawedcode(T.MALICIOUS_APP),the integrity of downloaded updates to software/firmware willbeverified prior to installation/execution of the object on theMobileDevice.In addition,the TOE will restrict applications to only have access to the system services and data they arepermitted tointeractwith.The TOEwill further protect against memorylayout.

#### O.PRIVACY

In a BYOD environment(use cases 3 and 4),a personally-owned mobile device is used for both personal monitorandenforcesecuritypoliciesonthedevice.However,theprivacyofthepersonalactivitiesand datamustbeensured.Inaddition,sincetherearelimitedcontrolsthattheenterprisecanenforceonthe personal side, separation of personal and enterprise data is needed.This will protect against the T.MALICIOUS_APP and T.PERSISTENT_PRESENCE threats.

## 4.2SecurityobjectivesfortheOperationalEnvironment

Thefollowing security objectives for the operational environment assist the OSin correctlyproviding its

#### OE.CONFIG

TOE administrators will configure the Mobile Device security functions correctly to create the intended securitypolicy

#### OE.NOTIFY

TheMobileUserwillimmediatelynotifytheadministratoriftheMobileDeviceislostorstolen.


<a id="page-14"></a><!-- page:14 -->

#### OE.PRECAUTION

ThemobiledeviceuserexercisesprecautionstoreducetheriskoflossortheftoftheMobileDevice.

#### OE.DATAPROPERUSER

Administratorstakemeasurestoensurethatmobiledeviceusersareadequatelyvettedagainstmalicious intent andaremadeawareoftheexpectationsfor appropriateuseofthedevice.

## 4.3SecurityObjectivesRationale

This section describes how the assumptions,threats,and organizational security policies map to the security objectives.

| Threat, Assumption, or OSP | Security Objectives |  |
| --- | --- | --- |
| T.NETWORK EAVESDROP | O.PROTECTED COMMS | The threat T.NETWORK_EAVESDROP is countered by O.PROTECTED_COMMS as this provides the capability to maintaintheconfidentialityofdatathat aretransmittedoutsideof theTOE. |
| T.NETWORK EAVESDROP | O.CONFIG | The threat T.NETWORK_EAVESDROPis countered by O.CONFIG as thisprovidesasecureconfigurationofthemobiledevicetoprotect data that it processes. |
| T.NETWORK EAVESDROP | O.AUTH | The threat T.NETWORK_EAVESDROP is countered by O.AUTH as thisprovidesauthenticationoftheendpointsofatrusted communication path. |
| T.NETWORK ATTACK | O.PROTECTED COMMS | The threatT.NETWORK_ATTACK is countered by O.PROTECTED_COMMS as this provides the capability to communicateusing one(ormore)standardprotocols as a meansto maintaintheconfidentialityofdatathataretransmittedoutsideof theTOE. |
| T.NETWORK ATTACK | O.CONFIG | The threat T.NETWORK_ATTACK is countered by O.CONFIG as this providesasecureconfigurationofthemobiledevicetoprotectdata that it processes. |
| T.NETWORK ATTACK | O.AUTH | ThethreatT.NETWORK_ATTACKiscounteredbyO.AUTHasthis provides authentication of the endpointsof a trusted communication path. |
| T.PHYSICAL ACCESS | O.STORAGE | The threat T.PHYSICAL_ACCESS is countered by O.STORAGE as this authentication keys to ensure the confidentiality of data that it stores. |
| T.PHYSICAL ACCESS | O.AUTH | The threat T.PHYSICAL_ACCESS is countered by O.AUTH as this provides the capability to authenticate the user prior to accessing protectedfunctionality and data. |
| T.MALICIOUS APP | O.PROTECTED COMMS | The threat T.MALICIOUS_APP is countered by O.PROTECTED_COMMS as this provides the capability to communicateusing one(ormore)standardprotocols as a means to maintain the confidentialityof data that are transmittedoutside of the TOE. |
| T.MALICIOUS APP | O.CONFIG | The threat T.MALICIOUS_APP is countered by O.CONFIG as this providesthe capability to configure and apply securitypolicies to ensure the Mobile Device can protect user and enterprise data that it maystoreorprocess. |
| T.MALICIOUS APP | O.AUTH | The threat T.MALICIOUS_APP is countered by O.AUTH as this provides the capability to authenticate the user and endpoints of a trusted path to ensure they are communicating with an authorized entity with appropriate privileges. |
| T.MALICIOUS APP | O.INTEGRITY | ThethreatT.MALICIOUS_APPiscounteredbyO.INTEGRITYasthis provides the capability to perform self-tests to ensure the integrity of criticalfunctionality,software/firmware and datahasbeen maintained. |
| T.MALICIOUS APP | O.PRIVACY | ThethreatT.MALICIOUS_APPiscounteredbyO.PRIVACYasthis provides separation and privacy between user activities. |
| T.PERSISTENT | O.INTEGRITY | The threat T.PERSISTENT_PRESENCE is countered by O.INTEGRITY |


<a id="page-15"></a><!-- page:15 -->

| PRESENCE |  | asthisprovidesthecapabilitytoperformself-teststoensurethe integrity of criticalfunctionality,software/firmware anddatahas been maintained. |
| --- | --- | --- |
|  | O.PRIVACY | The threat T.PERSISTENT_PRESENCE is countered by O.PRIVACY as thisprovidesseparationandprivacybetweenuser activities. |
| A.CONFIG | OE.CONFIG | TheoperationalenvironmentobjectiveOE.CONFIGisrealized throughA.CONFIG. |
| A.NOTIFY | OE.NOTIFY | The operational environment objective OE.NOTIFY is realized throughA.NOTIFY. |
| A.PRECAUTION | OE.PRECAUTION | The operational environmentobjective OE.PRECAUTIONis realized throughA.PRECAUTION. |
| A.PROPER USER | OE.DATA PROPER_USER | TheoperationalenvironmentobjectiveOE.DATA_PROPER_USERis realized throughA.PROPER_USER. |


<a id="page-16"></a><!-- page:16 -->

## 5 Security Requirements

This chapter describes the security requirements which have tobe fulfilled by the product under evaluation. Those requirements comprise functional components fromPart 2 and assurance components fromPart 3 of [CC].The following conventions are used forthe completion of operations:

- ·Refinement operation (denoted bybold text or strikethrough text):Is used to add details to a requirement(includingreplacing an assignmentwith a morerestrictive selection)or toremove part of therequirement that is made irrelevant through the completion of another operation,and thusfurther restricts a requirement.

- ·Selection (denoted by italicized text): Is used to select one or more options provided by the [CC] in stating a requirement.

- Iteration operation: Is indicated by appending the SFR name with a slash and unique identifier

- Assignment operation (denoted by italicized text): Is used to assign a specific value to an unspecified parameter, such as the length of a password. Showing the value in square brackets indicates assignment.

## 5.1 SecurityFunctional Requirements

### 5.1.1AuditableEventsforMandatorySFRs

| Requirement | AuditableEvents | Additional AuditRecord Contents |
| --- | --- | --- |
| FAU_GEN.1 | No events specified | N/A |
| FAU_SAR.1 | No events specified | N/A |
| FAU_STG.1 | No events specified | N/A |
| FAU_STG.4 | No events specified | N/A |
| FCS_CKM.1 | [selection,choose one of: Failureofkeygeneration activity forauthenticationkeys,None] | No additional information |
| FCS_CKM.2/UNLOCKED | No events specified | N/A |
| FCS_CKM.2/LOCKED | No events specified | N/A |
| FCS_CKM_EXT.1 | [selection,choose one of: generationofaREK,none] | No additional information |
| FCS_CKM_EXT.2 | No events specified | N/A |
| FCS_CKM_EXT.3 | No events specified | N/A |
| FCS_CKM_EXT.4 | No events specified | N/A |
| FCS_CKM_EXT.5 | [selection,choose one of: Failure ofthe wipe,none] | No additional information |
| FCS_CKM_EXT.6 | No events specified | N/A |
| FCS COP.1/ENCRYPT | No events specified | N/A |
| FCS_COP.1/HASH | No events specified | N/A |
| FCS_COP.1/SIGN | No events specified | N/A |
| FCS_COP.1/KEYHMAC | No events specified | N/A |
| FCS_COP.1/CONDITION | No events specified | N/A |
| FCS_IV_EXT.1 | No events specified | N/A |
| FCS_SRV_EXT.1 | No events specified | N/A |
| FCS_STG_EXT.1 | Import or destruction of key | Identity of key,role and identity of requester |
| FCS_STG_EXT.1 | [selection,choose one of: Exceptionstouseanddestruction rules, none ］ | Identity of key, role and identity of requester |
| FCS_STG_EXT.2 | No events specified | N/A |


<a id="page-17"></a><!-- page:17 -->

| FCS_STG_EXT.3 | Failure to verify integrity of stored key | Identity of key being verified |
| --- | --- | --- |
| FDP_ACF_EXT.1 | No events specified | N/A |
| FDP_DAR_ EXT.1 | [selection, choose one of: Failure to encrypt/decrypt data, none] | No additional information |
| FDP_DAR_EXT.2 | [selection,choose one of: Failureto encrypt/decrypt data, none] | No additional information |
| FDP_IFC_EXT.1 | No events specified | N/A |
| FDP_STG_EXT.1 | Additionorremovalofcertificate from Trust AnchorDatabase | Subject name of certificate. |
| FIA_PMG_EXT.1 | No events specified | N/A |
| FIA_TRT_EXT.1 | No events specified | N/A |
| FIA_UAU.5 | No events specified | N/A |
| FIA_UAU.7 | No events specified | N/A |
| FIA_UAU_EXT.1 | No events specified | N/A |
| FIA_X509_EXT.1 | Failure to validate X.509v3 certificate | Reasonforfailureofvalidation |
| FIA_X509_EXT.2 | No events specified | N/A |
| FMT_MOF_EXT.1 | No events specified | N/A |
| FPT_AEX_EXT.1 | No events specified | N/A |
| FPT_AEX_EXT.2 | No events specified | N/A |
| FPT_AEX_EXT.3 | No events specified | N/A |
| FPT_JTA_EXT.1 | No events specified | N/A |
| FPT KST EXT.1 | No events specified | N/A |
| FPT_KST_EXT.2 | No events specified | N/A |
| FPT_KST_EXT.3 | No events specified | N/A |
| FPT_NOT_EXT.1 | [selection, choose one of: MeasurementofTSFsoftware, none] | [selection,choose one of:Integrity verificationvalue,Noadditional information] |
| FPT_STM.1 | No events specified | N/A |
| FPT_TST_EXT.1 | Initiation ofself-test | No additional information |
| FPT_TST_EXT.1 | Failure of self-test | [selection,chooseone of:Algorithm thatcausedthefailure,Noadditional information] |
| FPT_TST_EXT.2/PREKERNEL | Start-up of TOE | No additional information |
| FPT_TST_EXT.2/PREKERNEL | [selection, choose one of: Detectedintegrityviolation,none 1 | [selection,choose one of:TheTSF codefilethatcaused theintegrity violation,Noadditionalinformation] |
| FPT_TUD_EXT.1 | No events specified | N/A |
| FTA_SSL_EXT.1 | No events specified | N/A |
| FTA_TAB.1 | No events specified | N/A |

#### Table3:AdditionalAuditEvents

| Requirement | AuditableEvents | AdditionalAuditRecordContents |
| --- | --- | --- |
| FAU_SEL.1 | Allmodificationstothe auditconfigurationthat occurwhile the audit collectionfunctions are | Noadditionalinformation |


<a id="page-18"></a><!-- page:18 -->

|  | operating |  |
| --- | --- | --- |
| FCS_CKM_EXT.7 | No events specified | N/A |
| FCS_HTTPS_EXT.1 | Failure of the certificate validity check. | ·Issuer Name and Subject Name of certificate ·[selection,choose one of:User's authorizationdecision,Noadditional information] |
| FCS_RBG_EXT.1 | Failure of the randomizationprocess | No additional information |
| FCS_RBG_EXT.2 | No events specified | N/A |
| FCS_RBG_EXT.3 | No events specified | N/A |
| FCS_SRV_EXT.2 | No events specified | N/A |
| FDP_ACF_EXT.1 | No events specified | N/A |
| FDP_ACF_EXT.2 | No events specified | N/A |
| FDP_ACF_EXT.3 | No events specified | N/A |
| FDP_BCK EXT.1 | No events specified | N/A |
| FDP_UPC_EXT.1/APPS | Application initiation of trusted channel | Name of application.Trusted channel protocol.Non-TOEendpointofconnection |
| FDPUPCEXT.1/BLUETOOTH | Application initiation of trusted channel | Name of application.Trusted channel protocol.Non-TOE endpoint of connection |
| FIA_AFL_EXT.1 | Excess of authentication failure limit | Authentication factor used |
| FIA_UAU.6/LOCKED | User changes Password Authentication Factor | No additionalinformation |
| FIA UAU EXT.2 | Action performed before authentication. | No additional information |
| FIA_UAU_EXT.4 | No events specified | N/A |
| FIA_X509_EXT.2 | Failure to establish connectiontodetermine revocation status | No additional information |
| FIA_X509_EXT.3 | No events specified | N/A |
| FIA_X509_EXT.4 | GenerationofCertificate Enrollment Request | IssuerandSubjectnameofESTServer. Method of authentication.Issuer and Subject name of certificate used to authenticate. Contentof CertificateRequestMessage |
|  | Success or failure of enrollment | Issuer and Subject name of added certificate or reasonforfailure |
|  | Update of EST Trust Anchor Database | Subject name of added Root CA |
| FIA_X509_EXT.5 | No events specified | N/A |
| FMT_SMF.1 | Initiation of policy update | Policy name |
| FMT_SMF.1 | Change of settings | Role of user that changed setting,Value of new setting |
| FMT_SMF.1 | Success or failure of function | Role ofuser thatperformedfunction, Function performed,Reason forfailure |
| FMT_SMF.1 | Initiationofsoftware update Initiation of application | Version of update |
| FMT_SMF.1 | installation or update | Name and version of application |
| FMT_SMF_EXT.2 | Unenrollment,Initiation of unenrollment | IdentityofadministratorRemediationaction performed,failure of accepting command to unenroll |


<a id="page-19"></a><!-- page:19 -->

| FMT_SMF_EXT.3 | No events specified | N/A |
| --- | --- | --- |
| FPT_AEX_EXT.4 | No events specified | N/A |
| FPT_AEX_EXT.5 | No events specified | N/A |
| FPT AEX EXT.6 | No events specified | N/A |
| FPT_AEX_EXT.7 | No events specified | N/A |
| FPT_BBDEXT.1 | No events specified | N/A |
| FPT_BLT_EXT.1 | No events specified | N/A |
| FPT NOT EXT.2 | No events specified | N/A |
| FPT_TST_EXT.2/POSTKERNEL | [selection, choose one of:Detectedintegrity violation,None ］ | [selection,chooseoneof:TheTSFcode filethatcausetheintegrityviolation,No additionalinformation] |
| FPT_TST_EXT.3 | No events specified | N/A |
| FPT_TUD_EXT.2 | Success or failure of signature verification for software updates | No additional information |
| FPT_TUD_EXT.3 | Success or failure of signature verification for applications | No additional information |
| FPT_TUD_EXT.4 | No events specified | N/A |
| FPT_TUD_EXT.5 | No events specified | N/A |
| FPT_TUD_EXT.6 | No events specified | N/A |
| FTP_ITC_EXT.1 | Initiation and termination oftrusted channel | Trusted channel protocol, non-TOE endpoint of connection |

## 5.1.2 Class:SecurityAudit(FAU)

### FAU_GEN.1AuditDataGeneration

FAU_GEN.1.1

TheTSFshallbeabletogenerateanauditrecordofthefollowingauditable events:

- 1.Start-upand shutdown of the auditfunctions

- 2.Allauditableeventsforthe[notselected]levelofaudit

- 3.Alladministrativeactions

- 4.Start-up and shutdown oftheOS

- 5.Insertion orremovalofremovablemedia

- 6.Specifically defined auditable eventsinTable 2

- 7.[selection:Auditrecordsreaching[assignment:integervalueless than1oo]percentageofauditcapacity,Specificallydefined auditableeventsinTable3,[assignment:otherauditableevents derivedfromthisProtectionProfilel,noadditionalauditableevents 1

ApplicationNote:Administrator actions aredefined asfunctionslabeled as mandatory for FMT_MOF_EXT.1.2 (i.e.'M-MM'inTable 7).If the TSF does not support removable media,number 4 is implicitly met.

The TSF must generate an audit record for all events contained in Table 2. GeneratingauditrecordsforeventsinTable3iscurrentlyobjective.Itis acceptable toinclude individual SFRs fromTable 3 in the ST,without including the entirety of Table 3.

### Table 2ApplicationNote:

FPT_TST_EXT.1 -Audit of self-tests is required only at initial start-up. Since the FPT_NOT_EXT.1,thisis consideredequivalentevidencetoan auditrecordfor thefailure of aself-test.

FDP_DAR_EXT.1-"None" must be selected,if the TOE utilizes whole volume encryptionfor protected data,since it is notfeasibleto audit when the


<a id="page-20"></a><!-- page:20 -->

## FAU_GEN.1.2

encryption/decryptionfails.If theTOEutilizesfile-based encryptionfor protected data and auditswhen this encryption/decryptionfails,thenthat auditableeventshouldbeselected.

## Table3ApplicationNote:

If theauditeventforFMT_SMF.1is included intheST,it is acceptablefor the initiationofthesoftwareupdatetobeauditedwithoutindicatingtheoutcome (successorfailure)oftheupdate.

ValidationGuidelines:

#### Rule #1

The TSF shall record within each audit record at least the following information:

- 1.Date and time oftheevent

- 2.Type of event

- 3.Subject identity

- 4.The outcome(success orfailure)ofthe event

- 5.AdditionalinformationinTable2

- 6.[selection:AdditionalinformationinTable3,noadditional information]

Application Note:The subject identity is usually the process name/ID.The 'error'.

Ifnoadditionalauditableeventsisselectedinthesecondselection of FAU_GEN.1.1,then no additional information must be selected.

ForeachauditeventselectedfromTable3inFAUGEN.1.1ifadditional informationis required tobe recorded within the audit record,it should be included in this selection.

Validation Guidelines:

#### Rule #1

![](figures/p0020_fig0.png)

#### EvaluationActivitiesV

#### FAU_GEN.1

TheevaluatorshallchecktheTSSandensurethatitlistsalloftheauditableeventsandprovides aformatforauditrecords.Eachauditrecordformattypemustbecovered,alongwithabrief descriptionofeachfield.Theevaluatorshallchecktomakesurethateveryauditeventtype mandatedbythePPisdescribedandthatthedescriptionofthefieldscontainstheinformation required in FAU_GEN.1.2.

Theevaluatorshallalsomakeadeterminationoftheadministrativeactionsthatarerelevantin thecontextofthisPPincludingthoselistedintheManagementsection.Theevaluatorshall examinetheadministrativeguideandmakeadeterminationofwhichadministrativecommands arerelatedtotheconfiguration(includingenablingordisabling)ofthemechanisms implementedintheTOE that arenecessary toenforcetherequirementsspecifiedinthePP.The evaluatorshalldocumentthemethodologyorapproachtakenwhiledeterminingwhichactionsin theadministrativeguidearesecurityrelevantwithrespecttothisPP.Theevaluatormay performthisactivityaspartoftheactivitiesassociatedwithensuringtheAGD_OPEguidance satisfiestherequirements.

TheevaluatorshalltesttheTOE'sabilitytocorrectlygenerateauditrecordsbyhavingtheTOE generateauditrecords fortheevents listed in theprovided tableand administrative actions. Thisshouldincludeallinstancesofanevent.Theevaluatorshalltestthatauditrecordsare generatedfortheestablishmentandterminationofachannelforeachofthecryptographic protocolscontainedintheST.Foradministrativeactions,theevaluatorshalltestthateach actiondeterminedbytheevaluatorabovetobesecurityrelevantinthecontextofthisPPis auditable.Whenverifyingthetestresults,theevaluatorshallensuretheauditrecordsgenerated duringtestingmatchtheformatspecifiedintheadministrativeguide,andthatthefields specified in FAU_GEN.1.2 are contained in each audit record.

providediscorrectverifiesthatAGD_OPE.1is satisfiedandshouldaddress theinvocationofthe administrativeactionsthatareneededtoverifytheauditrecordsaregeneratedasexpected.


<a id="page-21"></a><!-- page:21 -->

#### FAU_SAR.1AuditReview

FAU_SAR.1.1

TheTSFshallprovide[theadministrator]withthecapabilitytoread[all audited eventsandrecordcontents]fromtheauditrecords.

ApplicationNote:The administratormusthave access toread theauditrecord, perhaps through an API or via an MDM Agent, which transfers the local records storedon theTOEto theMDMServerwheretheenterpriseadministratormay view them.If this requirement is included in the ST, function 32 must be included in the selection of FMT_SMF.1.

FAU_SAR.1.2

The TSF shall provide the audit records in a manner suitable for the user to interpret the information.

![](figures/p0021_fig0.png)

### Evaluation Activities √

#### FAU_SAR.1

TherearenoTSSevaluationactivitiesforthiscomponent.

Therearenoguidanceevaluationactivitiesforthiscomponent.

of FMT_SMF.1.

## FAU_STG.1AuditStorageProtection

FAU_STG.1.1

TheTSFshallprotectthestoredauditrecordsintheaudittrailfrom unauthorizeddeletion.

FAU_STG.1.2

TheTSFshallbeableto[prevent]unauthorizedmodificationstothestoredaudit recordsinthe audit trail.

![](figures/p0021_fig1.png)

#### EvaluationActivities

#### FAU_STG.1

### SSL

TheevaluatorshallensurethattheTSSliststhelocationofalllogsandtheaccesscontrolsof thosefilessuchthatunauthorizedmodificationanddeletionareprevented.

Therearenoguidanceevaluationactivitiesforthiscomponent.

- ·Test1:Theevaluatorshallattempttodeletetheaudittrailinamannerthattheaccess controlsshouldprevent(asanunauthorizeduser)andshallverifythattheattemptfails.

- ·Test2:Theevaluatorshallattempttomodifytheaudittrailinamannerthattheaccess controlsshouldprevent(asanunauthorizedapplication)andshallverifythattheattempt fails.

### FAU_STG.4PreventionofAuditDataLoss

FAU_STG.4.1

TheTSFshall[overwritetheoldeststoredauditrecords]and[assignment:other actions-tobe-taken in-case of audit storagefailure]iftheaudittrailisfull.

![](figures/p0021_fig2.png)

#### EvaluationActivities

#### FAU_STG.4

TheevaluatorshallexaminetheTSStoensurethatitdescribesthesizelimitsontheaudit records,thedetectionofafullaudittrail,andtheactionstakenbytheTSFwhentheaudittrail isfull.Theevaluatorshallensurethattheactionsresultsinthedeletionoroverwriteofthe oldeststoredrecord.


<a id="page-22"></a><!-- page:22 -->

Therearenoguidanceevaluationactivitiesforthiscomponent.

Therearenotestevaluationactivitiesforthiscomponent.

## 5.1.3 Class: Cryptographic Support (FcS)

This section describeshowkeys are generated,derived,combined,released and destroyed.There are two major types of keys:DEKs and KEKs.(A REK is considered a KEK.)DEKs are used to protect data (as in the DAR protection described in FDP_DAR_EXT.1 and FDP_DAR_EXT.2).KEKs are used to protect other keys DEKs,other KEKs,and other types of keys stored by the user or applications.The following diagram shows an examplekeyhierarchy toillustrate the concepts of this profile.This exampleis not meant as an approved design,butSTauthorswillbeexpectedtoprovideadiagramillustratingtheirkeyhierarchyinorderto demonstratethattheymeettherequirementsofthisprofile.Pleasenoteifbiometricinaccordancewiththe BiometricEnrollment andVerification,version 1.1 is selected inFIA_UAU.5.1,eachBAFclaimed in FIA_MBV_EXT.1.1 in the Biometric Enrollment and Verification, version 1.1 shall be illustrated in the key hierarchy diagram,to include a description of when and how the BAF is used to release keys. If hybrid is selected in FIA_UAU.5.1,meaning that a PIN or password must be used in conjunction with the BAF,this interaction shall be included.

![Figure3:AnIllustrativeKeyHierarchy](figures/p0022_fig0.png)
*Figure3:AnIllustrativeKeyHierarchy*

### FCS_CKM.1CryptographicKeyGeneration

FCS_CKM.1.1

TheTSF shall generate asymmetric cryptographickeysin accordancewith a specified cryptographickey generation algorithm[selection:

- ·RSAschemesusingcryptographickeysizesof[assignment:2048-bitor greater]thatmeet[FIPSPUB186-4,"DigitalSignatureStandard(DSS)", AppendixB.3]

- ·ECCschemesusing:[selection:

- o"NISTcurves"P-384and[selection:P-256,P-521,noother curves]thatmeetthefollowing:[FIPSPUB186-4,"DigitalSignature Standard(DSS)",AppendixB.4]

- oCurve25519schemesthatmeetthefollowing:[RFC7748]

].

ApplicationNote:TheSTauthormustselectallkeygenerationschemesused forkeyestablishmentandentityauthentication.Whenkeygenerationisusedfor

1

- ·FFCschemesusing:[selection:

- ocryptographickeysizesof2048-bitorgreaterthatmeetthe following[FIPSPUB186-4,"Digital SignatureStandard(DSS)", AppendixB.1]

- o"safe-prime"groups that meet the following:[NIST Special Publication800-56ARevision3,"RecommendationforPair-WiseKey EstablishmentSchemesUsingDiscreteLogarithmCryptography"]

1


<a id="page-23"></a><!-- page:23 -->

key establishment, the schemes inFCS_CKM.2/UNLOCKED and selected cryptographic protocols must match the selection.Whenkey generation is used for entity authentication, the public key may be associated with an X.509v3 certificate.

If theTOEactsasareceiverintheRSAkeyestablishmentscheme,theTOEdoes not need to implement RSA key generation.

Curve25519 can onlybeused forECDH and in conjunctionwith FDP_DAR_EXT.2.2.

![](figures/p0023_fig0.png)

#### EvaluationActivities

![](figures/p0023_fig1.png)


<a id="page-24"></a><!-- page:24 -->

evaluatorshallsubmitthegeneratedkeypairstothepublickeyverification(PKV)functionofa knowngoodimplementation.

### FIPS186-4PublicKeyVerification(PKV)Test

ForeachsupportedNISTcurve,i.e.P-256,P-384andP-521,theevaluatorshallgenerate10 modifyfiveofthepublickeyvaluessothattheyareincorrect,leavingfivevaluesunchanged(i.e. correct).Theevaluator shallobtaininresponseaset of10PASS/FAILvalues.

#### KeyGenerationforCurve25519

Theevaluatorshallrequiretheimplementationundertest(IUT)togenerate10private/public keypairs.Theprivatekeyshallbegenerated as specifiedinRFC7748using an approved randombitgenerator(RBG)andshallbewritteninlittle-endianorder(leastsignificantbyte first).Todeterminecorrectness,theevaluatorshallsubmitthegeneratedkeypairstothepublic

Note:Assuming thePKVfunctionofthegoodimplementationwill(usinglittle-endianorder):

- a.Confirmtheprivateandpublickeysare32-bytevalues

- c.Confirm themost significantbitofthelastbyteis zero

- b.Confirmthethreeleastsignificantbits ofthefirstbyteoftheprivatekeyarezero

- d.Confirmthesecondmostsignificantbitofthelastbyteisone

- e.Calculate the expected publickey from the privatekey and confirm it matchesthe supplied public key

Theevaluatorshallgenerate10private/publickeypairsusingthekeygenerationfunctionofa knowngoodimplementationandmodify5ofthepublickeyvaluessothattheyareincorrect, leavingfivevaluesunchanged(i.e.correct).Theevaluator shallobtaininresponseasetof10 PASS/FAILvalues.

## KeyGenerationforFinite-FieldCryptography(FFC)

TheParameter generation specifies 2ways(or methods)to generate the cryptographic prime q and the field prime p:

TheevaluatorshallverifytheimplementationoftheParametersGenerationandtheKey testverifiestheabilityoftheTSFtocorrectlyproducevaluesforthefieldprimep,the theprivatekeyxandpublickey y.

## CryptographicandFieldPrimes:

- ·Primesqandpshallbothbeprovableprimes

- ·Primesq andfieldprimepshall bothbeprobableprimes

#### CryptographicGroupGenerator:

- ·Generatorgconstructedthroughaverifiableprocess

- ·Generatorgconstructedthroughanunverifiableprocess

TheKeygenerationspecifies2waystogeneratetheprivatekeyx:

## Private Key:

- ·len(q)bitoutput ofRBG where 1 <=x<=q-1

- ·len(q)+ 64 bit output of RBG,followed by a mod q-1 operation where 1<=x<=q-1

ThesecuritystrengthoftheRBGmustbeatleastthatofthesecurityofferedbytheFFC parameter set.

Totestthecryptographicandfieldprimegenerationmethodfortheprovableprimesmethodor generationroutinewithsufficientdatatodeterministicallygeneratetheparameterset.

For eachkeylength supported,the evaluatorshall havethe TSF generate25parameter sets and keypairs.Theevaluator shallverify thecorrectness of theTSF'simplementationby comparing valuesgeneratedbytheTSFwiththosegeneratedfromaknowngoodimplementation. Verificationmustalso confirm

- ·g!= 0,1

- ·q divides p-1

- ·g~qmodp=1

- ·g~x mod p = y

foreachFFCparametersetandkeypair.


<a id="page-25"></a><!-- page:25 -->

### FCS_CKM.2/UNLOCKEDCryptographicKeyEstablishment

FCS_CKM.2.1/UNLOCKED

The TSF shall perform cryptographickey establishmentin accordance with a specified cryptographickeyestablishmentmethod[selection:

- ·[RSA-basedkeyestablishmentschemes]thatmeetthefollowing[selection:

- oNISTSpecialPublication800-56B,"RecommendationforPair-WiseKey EstablishmentSchemesUsingIntegerFactorizationCryptography"

- oRSAES-PKCS1-v1_5 as specified inSection7.2of RFC 8017,"PublicSpecificationsVersion2.2"

].

ApplicationNote:TheSTauthormustselectallkeyestablishmentschemes used forthe selected cryptographicprotocols and anyRSA-based key establishment schemes that maybe used to satisfy FDP_DAR or FCS_STG.Also, FCS_TLSC_EXT.1 requires ciphersuites that use RSA-based key establishment schemes.

TheRSA-basedkey establishment schemes are described in Section 9 ofNIST SP 800-56B;however, Section 9 relies on implementation of other sections in SP 800-56B.If the TOE only acts as a receiver in theRSAkey establishment scheme,the TOE does not need to implement RSA key generation.

Theellipticcurvesusedforthekeyestablishmentschememustcorrelatewith the curves specified in FCS_CKM.1.1.

Thedomainparametersusedforthefinitefield-basedkeyestablishmentscheme are specified by the key generation according to FCS_CKM.1.1. The finite fieldbasedkeyestablishmentschemesthatconformtoNISTSP800-56ARevision3 correspond to the"safe-prime" groups selection in FCS_CKM.1.1.

![](figures/p0025_fig0.png)

#### EvaluationActivitiesV

#### FCS_CKM.2/UNLOCKED

Theevaluatorshallensurethatthesupportedkeyestablishmentschemescorrespondtothekey generation schemes identified inFCS_CKM.1.1.If theST specifies more than one scheme,the evaluatorshallexaminetheTSStoverifythatitidentifiestheusageforeachscheme.

theTOEtousetheselectedkeyestablishmentschemes.

EvaluationActivityNote:Thefollowingtestsrequirethedevelopertoprovideaccesstoatest platformthatprovidestheevaluatorwithtoolsthataretypicallynotfoundonfactoryproducts.

Theevaluatorshallverifytheimplementationofthekeyestablishmentschemessupportedby theToEusingtheapplicabletestsbelow.

## SP800-56ARevision3KeyEstablishmentSchemes

TheevaluatorshallverifyaTOE'simplementationofSP800-56ARevision3keyestablishment schemesusingthefollowingFunctionandValiditytests.Thesevalidationtestsforeachkey schemeaccordingtothespecificationsintheRecommendation.Thesecomponentsincludethe calculationoftheDLCprimitives(thesharedsecretvalueZ)andthecalculationofthederived keyingmaterial (DKM)via theKeyDerivationFunction(KDF).Ifkey confirmationissupported, theevaluatorshallalsoverifythatthecomponentsofkeyconfirmationhavebeenimplemented correctly,using thetestprocedures describedbelow.This includes theparsing oftheDKM,the generation of MACdata and the calculation of MacTag.

### FunctionTest

TheFunctiontestverifiestheabilityoftheTOEtoimplementthekeyagreementschemes

1

- ·[Ellipticcurve-basedkeyestablishmentschemes]thatmeetthefollowing: [NISTSpecialPublication800-56ARevision3,"RecommendationforPairWiseKeyEstablishmentSchemesUsingDiscreteLogarithmCryptography"]

- ·[Finitefield-basedkey establishmentschemes]thatmeetthefollowing: [NISTSpecialPublication800-56ARevision3,"RecommendationforPairWiseKeyEstablishmentSchemesUsingDiscreteLogarithmCryptography"]


<a id="page-26"></a><!-- page:26 -->

correctly.Toconductthistesttheevaluatorshallgenerateorobtaintestvectorsfromaknown goodimplementationoftheTOEsupportedschemes.Foreachsupportedkeyagreement scheme-keyagreementrolecombination,KDFtype,and,ifsupported,keyconfirmationrole-key confirmationtypecombination,thetestershallgenerate10setsoftestvectors.Thedataset consistsofonesetofdomainparametervalues(FFC)ortheNISTapprovedcurve(ECC)per10 setsofpublickeys.Thesekeys arestatic,ephemeralorbothdependingontheschemebeing tested.

TheevaluatorshallobtaintheDKM,thecorrespondingTOE'spublickeys(staticorephemeral), theMAC tags,and any inputs used in theKDF, such as the Other Informationfield OI and TOE id fields.

IftheTOEdoesnotuseaKDFdefinedinSP800-56ARevision3,theevaluatorshallobtainonly thepublickeysandthehashedvalueofthesharedsecret.

TheevaluatorshallverifythecorrectnessoftheTSF'simplementationofagivenschemeby usingaknowngoodimplementationtocalculatethesharedsecretvalue,derivethekeying materialDKM,andcomparehashesorMACtagsgeneratedfromthesevalues.

Ifkeyconfirmationissupported,theTSFshallperformtheaboveforeachimplemented approved MAC algorithm.

#### ValidityTest

TheValiditytestverifiestheabilityoftheTOEtorecognizeanotherparty'svalidandinvalidkey agreementresultswithorwithoutkeyconfirmation.Toconductthistest,theevaluatorshall agreementimplementationtodeterminewhicherrorstheTOEshouldbeabletorecognize.The evaluatorgeneratesasetof24(FFC)or30(ECC)testvectorsconsistingofdatasetsincluding public/privatekeypairs,MacTag,and anyinputs used intheKDF,suchastheotherinfoand TOE id fields.

TheevaluatorshallinjectanerrorinsomeofthetestvectorstotestthattheToErecognizes invalidkeyagreementresults causedbythefollowingfieldsbeingincorrect:thesharedsecret valueZ,theDKM,theotherinformationfieldOI,thedatatobeMACed,orthegenerated MacTag.IftheTOEcontainsthefullorpartial(onlyECC)publickeyvalidation,theevaluator publickeysandtheTOE'sstaticprivatekeytoassuretheTOEdetectserrorsinthepublickey validationfunctionorthepartialkeyvalidationfunction(inECConly).Atleasttwoofthetest vectorsshallremainunmodifiedandthereforeshouldresultinvalidkeyagreementresults(they should pass).

TheTOEshallusethesemodifiedtestvectorstoemulatethekeyagreementschemeusingthe correspondingparameters.The evaluator shall comparetheToE'sresultswiththeresults using aknowngoodimplementationverifyingthattheToEdetectstheseerrors.

#### SP800-56BKeyEstablishmentSchemes

TheevaluatorshallverifythattheTSSdescribeswhethertheTOEactsasasender,arecipient, orbothforRSA-basedkeyestablishmentschemes.

IftheToEactsasasender,thefollowingevaluationactivityshallbeperformedtoensurethe Toconductthistesttheevaluatorshallgenerateorobtaintestvectorsfromaknowngood implementationoftheTOEsupportedschemes.Foreachcombinationofsupportedkey establishmentschemeanditsoptions(withorwithoutkeyconfirmationifsupported,foreach supportedkeyconfirmationMACfunctionifkeyconfirmationissupported,andforeach supportedmaskgenerationfunctionifKTS-OAEPissupported),thetestershallgenerate10sets oftestvectors.EachtestvectorshallincludetheRSApublickey,theplaintextkeyingmaterial, anyadditionalinputparametersifapplicable,theMacKeyandMacTagifkeyconfirmationis incorporated,andtheoutputtedciphertext.Foreachtestvector,theevaluatorshallperforma keyestablishmentencryptionoperationontheToEwiththesameinputs(incaseswherekey confirmationisincorporated,thetestshallusetheMacKeyfromthetestvectorinsteadofthe randomlygeneratedMacKeyusedinnormaloperation)andensurethattheoutputtedciphertext isequivalenttotheciphertextinthetestvector.

IftheToEactsasareceiver,thefollowingevaluationactivitiesshallbeperformedtoensurethe properoperationofeveryTOEsupportedcombinationofRSA-basedkeyestablishmentscheme: ToconductthistesttheevaluatorshallgenerateorobtaintestvectorsFCS_CKM.2.1/LOCKED fromaknowngoodimplementationoftheTOEsupportedschemes.Foreachcombinationof supportedkeyestablishmentschemeanditsoptions(withourwithoutkeyconfirmationif supported,foreachsupportedkeyconfirmationMACfunctionifkeyconfirmationissupported, generate10setsoftestvectors.EachtestvectorshallincludetheRSAprivatekey,theplaintext wherekeyconfirmationisincorporated,andtheoutputtedciphertext.Foreachtestvector,the evaluatorshallperformthekeyestablishmentdecryptionoperationontheTOEandensurethat theoutputtedplaintextkeyingmaterial(KeyData)isequivalenttotheplaintextkeyingmaterial inthetestvector.Incaseswherekeyconfirmationisincorporated,theevaluatorshallperform thekeyconfirmationstepsandensurethattheoutputtedMacTagisequivalenttotheMacTagin thetestvector.


<a id="page-27"></a><!-- page:27 -->

TheevaluatorshallensurethattheTSSdescribeshowtheTOEhandlesdecryptionerrors.In accordancewithNISTSpecialPublication8oo-56B,theTOEmustnotrevealtheparticularerror thatoccurred,eitherthroughthecontentsofanyoutputtedorloggederrormessageorthrough timingvariations.IfKTS-OAEPissupported,theevaluatorshallcreateseparatecontrived ciphertextvaluesthattriggereachofthethreedecryptionerrorchecksdescribedinNIST SpecialPublication800-56Bsection7.2.2.3,ensurethateachdecryptionattemptresultsinan error,andensurethatany outputtedorloggederrormessageisidenticalforeach.IfKTS-KEMKWSissupported,theevaluatorshallcreateseparatecontrivedciphertextvaluesthattrigger 7.2.3.3,ensurethateachdecryptionattemptresultsinanerror,andensurethatanyoutputted orloggederrormessageisidenticalforeach.

## RSAES-PKCS1-v1_5KeyEstablishmentSchemes

TheevaluatorshallverifythecorrectnessoftheTSF'simplementationofRSAES-PKCS1-v1_5by usingaknowngoodimplementationforeachprotocol selectedinFTP_ITC_EXT.1thatuses RSAES-PKCS1-v1_5.

## FFCSchemesusing"safe-prime"groups

TheevaluatorshallverifythecorrectnessoftheTSF'simplementationof"safe-prime"groupsby usingaknowngoodimplementationforeachprotocolselectedinFTP_ITC_EXT.1thatuses "safe-prime"groups.Thistestmustbeperformedforeach"safe-prime"group thateachprotocol uses.

### FCS_CKM.2/LOCKEDCryptographicKeyEstablishment

FCS_CKM.2.1/LOCKED

specified cryptographic key establishment method: [selection:

- ·[RSA-basedkeyestablishmentschemes]thatmeetthefollowing:[NIST SpecialPublication800-56B,"RecommendationforPair-WiseKey

- ·[Elliptic curve-basedkeyestablishmentschemes]that meet thefollowing: [selection:

- oNISTSpecialPublication800-56ARevision3,"Recommendation forPair-WiseKeyEstablishmentSchemesUsingDiscrete LogarithmCryptography"

1

- ·[Finitefield-basedkeyestablishmentschemes]thatmeetthefollowing: [NISTSpecialPublication800-56ARevision3,"RecommendationforPairWiseKeyEstablishmentSchemesUsingDiscreteLogarithmCryptography"]

## Jfor thepurposes ofencrypting sensitive data received while the device is locked.

ApplicationNote:TheRSA-basedkeyestablishmentschemesaredescribed in Section9ofNISTSP800-56B;however,Section9reliesonimplementationof othersectionsinSP800-56B.IftheTOEactsasareceiverintheRSAkey

Theellipticcurvesusedforthekeyestablishmentschememustcorrelatewith the curves specified inFCS_CKM.1.1.

The domainparameters usedforthefinitefield-basedkey establishmentscheme are specified by the key generation according to FCS_CKM.1.1.

![](figures/p0027_fig0.png)

#### Evaluation Activities

#### FCS_CKM.2/LOCKED

TherearenoTSSevaluationactivitiesforthiscomponent.

Therearenoguidanceevaluationactivitiesforthiscomponent.

- 。RFC7748,"EllipticCurvesforSecurity"


<a id="page-28"></a><!-- page:28 -->

ThetestforSP800-56ARevision3andSP800-56Bkeyestablishmentschemesisperformedin associationwithFCS_CKM.2/UNLOCKED.

#### Curve25519KeyEstablishmentSchemes

TheevaluatorshallverifyaTOE'simplementationofthekeyagreementschemeusingthe followingFunctionandValiditytests.Thesevalidationtestsforeachkeyagreementscheme thespecification.ThesecomponentsincludethecalculationofthesharedsecretKand thehash of K.

### Function Test

TheFunctiontestverifiestheabilityoftheTOEtoimplementthekeyagreementschemes correctly.Toconductthistesttheevaluatorshallgenerateorobtaintestvectorsfromaknown good implementation of theTOEsupportedschemes.Foreachsupportedkey agreementrole static,ephemeralorbothdependingontheschemebeingtested.

Theevaluatorshallobtain thesharedsecretvalueK,and thehashof K.

TheevaluatorshallverifythecorrectnessoftheTSF'simplementationofagivenschemeby usingaknowngoodimplementationtocalculatethesharedsecretvalueKandcomparethe hashgeneratedfromthisvalue.

#### ValidityTest

TheValiditytestverifiestheabilityoftheTOEtorecognizeanotherparty'svalidandinvalidkey agreementresults.Toconductthistest,theevaluatorgeneratesasetof30testvectors consistingofdatasetsincludingtheevaluator'spublickeysandtheTOE'spublic/privatekey pairs.

TheevaluatorshallinjectanerrorinsomeofthetestvectorstotestthattheToErecognizes invalidkeyagreementresultscausedbythefollowingfieldsbeingincorrect:thesharedsecret valueKorthehashofK.Atleasttwoofthetestvectorsshallremainunmodifiedandtherefore shouldresultinvalidkeyagreementresults(theyshouldpass).

TheToEshallusethesemodifiedtestvectorstoemulatethekeyagreementschemeusingthe correspondingparameters.TheevaluatorshallcomparetheToE'sresultswiththeresultsusing

### FCS_CKM_EXT.1 Cryptographic Key Support

FCS_CKM_EXT.1.1

FCS_CKM_EXT.1.2

FCS_CKM_EXT.1.3

TheTSFshallsupport[selection:immutablehardware,mutablehardware] REKs with a[selection:symmetric,asymmetric]key of strength[selection: 112 bits,128 bits, 192 bits, 256 bits ].

EachREKshallbehardware-isolatedfrom theOSontheTSFinruntime.

Each REK shall be generated by an RBG in accordance with FCS_RBG_EXT.1.

ApplicationNote:Either asymmetric or symmetrickeysare allowed;theST author makes the selection appropriate for the device.Symmetric keys must be of size 128 or 256 bits in order to correspond with FCS_COP.1/ENCRYPT. Asymmetric keys may be of any strength corresponding to FCS_CKM.1.

Therawkeymaterialof"immutablehardware"REKsiscomputationally processed by hardware and software cannot access the raw key material.Thus if immutablehardware isselected inFCS_CKM_EXT.1.1 itimplicitlymeets FCS_CKM_EXT.7. If mutable hardware is selected in FCS_CKM_EXT.1.1, FCS_CKM_EXT.7must be included in the ST.

private/undocumentedAPIexists,isnotsufficienttomeetthisrequirement.

The RBG used to generate a REK maybe an RBG native to the hardwarekey container or maybe an off-device RBG.If performed by an off-device RBG,the devicemanufacturermust notbe ableto access a REK after themanufacturing process has been completed.The Evaluation Activities for these two cases differ.

![](figures/p0028_fig0.png)


<a id="page-29"></a><!-- page:29 -->

### FCS_CKM_EXT.1

TheevaluatorshallreviewtheTSStodeterminethataREKissupportedbytheTOE,thatthe TSSincludesadescriptionoftheprotectionprovidedbytheTOEforaREK,andthattheTSS includesadescriptionofthemethodofgenerationofaREK.

TheevaluatorshallverifythatthedescriptionoftheprotectionofaREKdescribeshowany reading,import,andexportofthatREKisprevented.Forexample,ifthehardwareprotecting theREKisremovable,thedescriptionshould includehowotherdevicesarepreventedfrom readingtheREK.TheevaluatorshallverifythattheTSSdescribeshow levelprocessesfromreadingtheREKwhileallowingencryption/decryption/derivationbythe key.

TheevaluatorshallverifythatthedescriptionincludeshowtheOsispreventedfromaccessing thememorycontainingREKkeymaterial,whichsoftwareisallowedaccesstotheREK,howany othersoftwareintheexecutionenvironmentispreventedfromreadingthatkeymaterial,and whatothermechanismspreventtheREKkeymaterialfrombeingwrittentosharedmemory locationsbetweentheOsandtheseparateexecutionenvironment.

IfkeyderivationisperformedusingaREK,theevaluatorshallensurethattheTSSdescription approvedderivationmodeandkeyexpansionalgorithm accordingtoFCS_CKM_EXT.3.2.

TheevaluatorshallverifythatthegenerationofaREKmeetstheFCS_RBG_EXT.1.1and FCS_RBG_EXT.1.2requirements:

- FCS_RBG_EXT.1is invoked,and whether a separate instance of theRBG is used forREKs.

- ·IfREKsis/aregeneratedoff-device,theTSSshallincludeevidencethattheRBGmeets FCS_RBG_EXT.1.ThiswilllikelynecessitateasecondsetofRBGdocumentationequivalent tothedocumentationprovidedfortheRBGEvaluationActivities.Inaddition,theTSSshall describethemanufacturingprocess thatpreventsthedevicemanufacturerfrom accessing anyREKs.

Therearenoguidanceevaluationactivitiesforthiscomponent.

Therearenotestevaluationactivitiesforthiscomponent.

## FCS_CKM_EXT.2 CryptographicKey Random Generation

FCS_CKM_EXT.2.1

AllDEKsshallbe[selection:

- ·randomlygenerated

- ·fromthecombinationofarandomlygeneratedDEKwithanotherDEKor saltinawaythatpreservestheeffectiveentropyofeachfactorby [selection:usinganxoRoperation,concatenatingthekeysandusinga KDF(asdescribedinSP800-108),concatenating thekeysand usingaKDF (asdescribedinSP800-56C)]

J with entropy corresponding to the security strength of AESkey sizes of [selection:128,256]bits.

ApplicationNote:TheintentofthisrequirementistoensurethattheDEK cannot be recovered with less work than a full exhaust of the key space for AES. The key generation capability of the TOE uses an RBG implemented on the TOE device (FCS_RBG_EXT.1).Either 128-bit or 256-bit(orboth)are allowed;the ST author makes the selection appropriate for the device.A DEK is used in addition to theKEK so that authenticationfactors canbe changed without having to reencrypt all of the user data on the device.

The ST author selects all applicable DEK generation types implemented by the TOE.

secretgeneratedduringakeyestablishmentscheme.TheRandomness Extraction step as described inSection5of SP800-56Cis followedbyKey Expansion using thekey derivation functions defined in SP 800-108(as describedinSection6ofSP800-56C).

![](figures/p0029_fig0.png)


<a id="page-30"></a><!-- page:30 -->

#### FCS_CKM_EXT.2

Theevaluatorshallensurethatthedocumentationoftheproduct'sencryptionkeymanagement is detailedenoughthat,afterreading,theproduct'skeymanagementhierarchyisclearandthat ensurethatthedocumentationincludesbothanessayandoneormorediagrams.Notethatthis mayalsobedocumentedasseparateproprietaryevidenceratherthanbeingincludedintheTSS.

TheevaluatorshallalsoexaminethekeyhierarchysectionoftheTSStoensurethatthe formationofallDEKsisdescribedandthatthekeysizesmatchthatdescribedbytheSTauthor. TheevaluatorshallexaminethekeyhierarchysectionoftheTSStoensurethateachDEKis generated orcombinedfromkeys ofequal or greatersecuritystrengthusing oneoftheselected methods.

- ·IfthesymmetricDEKisgeneratedbyanRBG,theevaluatorshallreviewtheTSSto determinethatitdescribeshow thefunctionality describedbyFCS_RBG_EXT.1isinvoked. Theevaluator uses thedescriptionoftheRBGfunctionalityinFCS_RBG_EXT.1or documentationavailablefortheoperationalenvironmenttodeterminethatthekeysize beingrequestedisgreaterthanorequaltothekeysizeandmodetobeusedforthe encryption/decryptionofthedata.

- ·IftheDEKisformedfromacombination,theevaluatorshallverifythattheTSSdescribes themethodofcombinationandthatthismethodiseitheranXORoraKDFtojustifythat theeffectiveentropyofeachfactorispreserved.Theevaluatorshallalsoverifythateach combinedvaluewasoriginallygeneratedfromanApprovedDRBGdescribedin FCS_RBG_EXT.1.

- ·IfconcatenatingthekeysandusingaKDF(asdescribedinSP800-56C)isselected,the evaluatorshallensuretheTSSincludesadescriptionoftherandomnessextractionstep.

ThedescriptionmustincludehowanapproveduntruncatedMACfunctionisbeingusedforthe randomnessextractionstepandtheevaluatormustverifytheTssdescribesthattheoutput length(inbits)oftheMACfunctionis atleast aslargeasthetargetedsecurity strength(inbits) oftheparametersetemployedbythekeyestablishmentscheme(seeTables1-3ofSP800-56C).

ThedescriptionmustincludehowtheMACfunctionbeingusedfortherandomnessextraction stepisrelatedtothePRFusedinthekeyexpansionandverifytheTSSdescriptionincludesthe correctMACfunction:

- (with thesamehashfunctionhash)is usedasthePRFinthekeyexpansionstep.

- ·IfanAES-CMAC(withkeylength128,192,or256bits)isusedintherandomness step.

- ·Thedescriptionmustincludethelengths ofthesaltvaluesbeingusedintherandomness extractionstepandtheevaluatorshallverifytheTSSdescriptionincludescorrectsalt lengths:

- ·If anHMAC-hashisbeingusedastheMAC,thesaltlengthcanbeanyvalueuptothe maximumbitlengthpermittedforinputtothehashfunctionhash.

- ·If anAES-CMACisbeingusedastheMAC,thesaltlengthshallbethesamelengthas the AESkey(i.e.128,192,or256bits).

(conditional)IfaKDFisused,theevaluatorshallensurethattheTSSincludesadescriptionof thekeyderivationfunctionandshallverifythekeyderivationusesanapprovedderivationmode andkeyexpansionalgorithmaccordingtoSP800-108orSP800-56C.

TheevaluatorusesthedescriptionoftheRBGfunctionalityinFCS_RBG_EXT.1or generated or combined is identical to thekey size and mode to be used forthe encryption/decryptionofthedata.

IfaKDFisused,theevaluatorshallperformoneormoreofthefollowingteststoverifythe correctnessofthekeyderivationfunction,dependingonthemodes thataresupported.Table4

*Table4:NotationsusedinSP800-108andSP800-56C*

DataFields

Notations

|  | SP 800-108 | SP 800-56C |
| --- | --- | --- |
| Pseudorandomfunction | PRF | PRF |
| Counter length | r | r |
| LengthofoutputofPRF | h | h |
| Length ofderivedkeying materialL |  | L |


<a id="page-31"></a><!-- page:31 -->

| Lengthofinputvalues | llength | llength |
| --- | --- | --- |
| PseudorandominputvaluesI | K1 (key derivation key)Z (shared secret) |  |
| Pseudorandomsaltvalues | n/a | S |
| RandomnessextractionMAC | n/a | MAC |

### CounterModeTests:

Theevaluatorshall determinethefollowingcharacteristicsofthekey derivationfunction:

- ·One ormorepseudorandomfunctions that aresupportedbytheimplementation(PRF).

- ·Oneormoreofthevalues{8,16,24,32}thatequalthelengthofthebinaryrepresentation of the counter (r).

- ·Thelength(in bits)ofthe outputofthePRF(h).

- ·Minimum andmaximumvaluesforthelength(inbits)ofthe derivedkeyingmaterial (L). Thesevaluescanbeequalifonly onevalue of L is supported.Thesemustbeevenly divisible by h.

- ·UptotwovaluesofLthatareNOTevenlydivisiblebyh.

- ·Location of the counter relative to fixed input data:before,after, orin the middle.

- oCounterbeforefixed input data:fixed inputdata stringlength(inbytes),fixed input data string value.

- oCounterinthemiddleoffixedinputdata:lengthofdatabeforecounter(inbytes), lengthofdata aftercounter(inbytes),valueofstringinputbeforecounter,valueof string input after counter.

- oCounter afterfixed input data:fixedinputdata stringlength(inbytes),fixed input data stringvalue.

- ·Thelength(I_length)oftheinputvaluesI.

ForeachsupportedcombinationofI_length,MAC,salt,PRF,counterlocation,valueofr,and valueofL,theevaluatorshallgenerate10testvectorsthatincludepseudorandominputvalues I,andpseudorandomsaltvalues.Ifthereis onlyonevalueof Lthatisevenlydivisiblebyh,the evaluatorshallgenerate20testvectorsforit.Foreachtestvector,theevaluatorshallsupply thisdatatotheTOEinordertoproducethekeyingmaterialoutput.

Theresultsfromeachtestmayeitherbeobtainedbytheevaluatordirectlyorbysupplyingthe inputstotheimplementerandreceivingtheresultsinresponse.Todeterminecorrectness,the evaluatorshallcomparetheresultingvaluestothoseobtainedbysubmittingthesameinputsto aknowngoodimplementation.

#### FeedbackModeTests:

Theevaluatorshalldeterminethefollowingcharacteristicsofthekeyderivationfunction:

- ·Oneormorepseudorandomfunctionsthataresupportedbytheimplementation(PRF).

- ·Thelength(inbits)oftheoutputofthePRF(h).

- ·Minimum andmaximumvaluesforthelength(inbits)ofthe derivedkeyingmaterial (L). Thesevaluescanbeequal ifonly onevalueof Lis supported.Thesemustbeevenlydivisible byh.

- ·UptotwovaluesofLthatareNOTevenlydivisiblebyh.

- ·Whetherornotacounterisused,andifso:

- ·Whether ornotzero-lengthIVsaresupported.

- oOneormoreofthevalues{8,16,24,32}thatequalthelengthofthebinary representationofthecounter(r).

- oLocation of the counter relative to fixed input data:before,after, or in the middle.

- ■Counterbeforefixedinputdata:fixedinputdatastringlength(inbytes),fixed inputdatastringvalue.

- ·Counterinthemiddleoffixedinputdata:lengthofdatabeforecounter(inbytes), lengthof data after counter(inbytes),valueof stringinputbeforecounter,value ofstringinputaftercounter.

- ·Counter afterfixed input data:fixed input data stringlength (in bytes),fixed input data string value.

- ·Thelength(I_length)oftheinputvaluesI.

ForeachsupportedcombinationofI_length,MAC,salt,PRF,counterlocation(ifacounteris used),valueofr(ifacounterisused),andvalueofL,theevaluatorshallgenerate1otest vectorsthatincludepseudorandominputvaluesIandpseudorandomsaltvalues.IftheKDF andtheotherfivewillusezero-lengthIVs.Ifzero-lengthIVsarenotsupported,eachtestvector willbeaccompaniedby anpseudorandomIV.If thereisonly onevalueof L thatisevenly divisiblebyh,theevaluatorshallgenerate20testvectorsforit.

Foreachtestvector,theevaluatorshallsupplythisdatatotheTOEinordertoproducethe keyingmaterialoutput.Theresultsfromeachtestmayeitherbeobtainedbytheevaluator directlyorbysupplyingtheinputstotheimplementerandreceivingtheresultsinresponse.To determinecorrectness,theevaluatorshallcomparetheresultingvaluestothoseobtainedby submittingthesameinputstoaknowngoodimplementation.


<a id="page-32"></a><!-- page:32 -->

#### DoublePipelineIterationModeTests:

Theevaluatorshalldeterminethefollowingcharacteristicsofthekeyderivationfunction:

- ·Thelength(inbits)oftheoutputofthePRF(h).

- ·Minimum andmaximumvaluesforthelength(inbits)ofthederivedkeyingmaterial(L). ThesevaluescanbeequalifonlyonevalueofLissupported.Thesemustbeevenlydivisible byh.

- ·UptotwovaluesofLthatareNOTevenlydivisiblebyh.

- ·Whetherornotacounterisused,and ifso:

- oOneormoreofthevalues{8,16,24,32}thatequal thelengthofthebinary representationofthecounter(r).

- oLocation ofthe counter relativeto fixed input data:before,after,orin the middle.

- ·Counterbeforefixed input data:fixed inputdata stringlength(inbytes),fixed inputdatastringvalue.

- ■Counterafterfixedinputdata:fixedinputdatastringlength(inbytes),fixedinput datastringvalue.

- ·Counterinthemiddleoffixedinput data:lengthofdatabeforecounter(inbytes), lengthofdata aftercounter(inbytes),valueof stringinputbeforecounter,value ofstringinputaftercounter.

- ·Thelength(I_length)oftheinputvalues I.

ForeachsupportedcombinationofI_length,MAC,salt,PRF,counterlocation(ifacounteris used),valueofr(ifacounterisused),andvalueofL,theevaluatorshallgenerate10test vectorsthatincludepseudorandominputvaluesI,andpseudorandomsaltvalues.Ifthereisonly onevalueofLthatisevenlydivisiblebyh,theevaluatorshallgenerate20testvectorsforit.

Foreachtestvector,theevaluatorshallsupplythisdatatotheTOEinordertoproducethe keyingmaterialoutput.Theresultsfromeachtestmayeitherbeobtainedbytheevaluator directlyorbysupplyingtheinputstotheimplementerandreceivingtheresultsinresponse.To determinecorrectness,theevaluatorshallcomparetheresultingvaluestothoseobtainedby submittingthesameinputstoaknowngoodimplementation.

## FCS_CKM_EXT.3CryptographicKeyGeneration

FCS_CKM_EXT.3.1

FCS_CKM_EXT.3.2

The TSF shall use[selection:

- ·asymmetricKEKsof[assignment:securitystrengthgreaterthanorequal to112bits]securitystrength

- ·symmetricKEKsof[selection:128-bit,256-bit]securitystrength correspondingto at least the security strengthof thekeys encrypted by the KEK

].

ApplicationNote:The ST author selects all applicableKEK types implemented by the TOE.

TheTSFshallgenerateallKEKsusingoneof thefollowingmethods:

- ·DerivetheKEKfromaPasswordAuthenticationFactoraccordingto FCS_COP.1.1/CONDITIONand

#### [selection:

- ·Generate theKEKusinganRBGthatmeetsthisprofile(asspecifiedin FCS_RBG_EXT.1)

- ·GeneratetheKEKusingakeygenerationschemethatmeetsthisprofile(as specified in FCS_CKM.1)

- ·CombinetheKEKfromotherKEKsinaway thatpreservestheeffective entropyofeachfactorby[selection:usinganXORoperation, concatenatingthekeysandusingaKDF(asdescribedinSP800-108), concatenatingthekeysandusingaKDF(asdescribedinSP800-56C), encryptingonekeywithanother]

J.

ApplicationNote:The conditioning ofpasswordsis performed in accordance withFCS_COP.1/CONDITION

It is expected that key generation derived from conditioning, using an RBG or generation scheme, and through combination, will each be necessary to meet the requirements set out in this document.In particular,Figure 3 has KEKs of each type:KEK_3 is generated, KEK_1 is derived from a Password Authentication Factor,and KEK_2 is combined from two KEKs. In Figure 3, KEK_3 may either be a symmetric key generated from an RBG or an asymmetric key generated using a key generation scheme according toFCS_CKM.1. If combined, the ST author should describe which method of combination is used in ordertojustifythattheeffectiveentropyofeachfactorispreserved. secretgeneratedduringakeyestablishmentscheme.TheRandomness ExtractionstepasdescribedinSection5ofSP800-56CisfollowedbyKey Expansion using the key derivation functions defined in SP 800-108(as


<a id="page-33"></a><!-- page:33 -->

describedinSection6of SP800-56C).

![](figures/p0033_fig0.png)

### Evaluation Activities√

![](figures/p0033_fig1.png)


<a id="page-34"></a><!-- page:34 -->

Therearenoguidanceevaluationactivitiesforthiscomponent.

IfaKDFisused,theevaluatorshallperformoneormoreofthefollowingteststoverifythe correctnessofthekeyderivationfunction,dependingonthemodesthataresupported.Table5 mapsthedatafieldstothenotationsusedinSP800-108andSP800-56C.

*Table5:NotationsusedinSP800-108andSP800-56C*

DataFields

|  | SP 800-108 | SP 800-56C |
| --- | --- | --- |
| Pseudorandomfunction | PRF | PRF |
| Counterlength | r | r |
| LengthofoutputofPRF | h | h |
| Lengthof derived keying material |  | L |
| Lengthofinputvalues | I_length | Ilength |
| PseudorandominputvaluesI | K1 (key derivation key)Z (shared secret) |  |
| Pseudorandomsaltvalues | n/a | S |
| RandomnessextractionMAC | n/a | MAC |

#### CounterModeTests:

Theevaluatorshalldeterminethefollowingcharacteristicsofthekeyderivationfunction:

- ·One or morepseudorandomfunctions thatare supportedby theimplementation(PRF).

- ·Oneormoreofthevalues{8,16,24,32}thatequalthelengthofthebinaryrepresentation of the counter (r).

- ·Thelength(inbits)oftheoutputofthePRF(h).

- ·Minimum andmaximumvaluesforthelength(inbits)ofthederivedkeyingmaterial(L). Thesevaluescanbeequalifonly onevalueofLis supported.Thesemustbeevenly divisible byh.

- ·UptotwovaluesofLthatareNOTevenlydivisiblebyh.

- ·Location of the counter relativetofixed input data:before,after,orin themiddle.

- oCounterbefore fixedinput data:fixed input data stringlength(inbytes),fixed input data string value.

- oCounterafterfixed input data:fixed input data stringlength(inbytes),fixed input data stringvalue.

- oCounterinthemiddleoffixedinputdata:lengthofdatabeforecounter(inbytes), lengthof data aftercounter(inbytes),valueofstringinputbeforecounter,valueof stringinputaftercounter.

- ·Thelength (I_length)of theinput values I.

ForeachsupportedcombinationofI_length,MAC,salt,PRF,counterlocation,valueofr,and valueofL,theevaluatorshallgenerate10testvectorsthatincludepseudorandominputvalues I,andpseudorandomsaltvalues.IfthereisonlyonevalueofLthatisevenlydivisiblebyh,the evaluatorshallgenerate20testvectorsforit.Foreachtestvector,theevaluatorshallsupply thisdatatotheTOEinordertoproducethekeyingmaterialoutput.

Theresultsfromeachtestmayeitherbeobtainedbytheevaluatordirectlyorbysupplyingthe inputstotheimplementerandreceivingtheresultsinresponse.Todeterminecorrectness,the evaluatorshallcomparetheresultingvaluestothoseobtainedbysubmittingthesameinputsto aknowngoodimplementation.

### FeedbackModeTests:

Theevaluatorshalldeterminethefollowingcharacteristicsofthekeyderivationfunction:

- ·One or more pseudorandom functions that are supported by theimplementation(PRF).

- ·Thelength(inbits)oftheoutputofthePRF(h).

- Thesevaluescanbeequalifonly onevalueof Lis supported.Thesemustbeevenlydivisible by h.

- ·UptotwovaluesofLthatareNOTevenlydivisiblebyh.

- ·Whetherornotacounterisused,and ifso:

- ·Whetherornotzero-lengthIVsaresupported.

- oOne or more of the values {8,16, 24,32} that equal the length of the binary

Notations representation ofthe counter(r).


<a id="page-35"></a><!-- page:35 -->

- oLocation of the counter relative to fixed input data: before, after, or in the middle.

- Counterbeforefixedinput data:fixed input data stringlength(inbytes),fixed inputdatastringvalue.

- ·Counterinthemiddleoffixedinputdata:lengthofdatabeforecounter(inbytes), length of data aftercounter(in bytes),value of stringinputbefore counter,value ofstringinputaftercounter.

- ·Counterafterfixedinput data:fixedinputdatastringlength(inbytes),fixedinput datastringvalue.

- ·Thelength(I_length)oftheinputvaluesI.

ForeachsupportedcombinationofI_length,MAC,salt,PRF,counterlocation(ifacounteris used),valueofr(ifacounterisused),andvalueofL,theevaluatorshallgenerate10test vectorsthatincludepseudorandominputvaluesIandpseudorandomsaltvalues.IftheKDF supportszero-lengthIVs,fiveofthesetestvectorswillbeaccompaniedbypseudorandomIVs andtheotherfivewillusezero-lengthIVs.Ifzero-lengthIVsarenotsupported,eachtestvector willbeaccompaniedbyanpseudorandomIV.IfthereisonlyonevalueofLthatisevenly divisiblebyh,theevaluatorshallgenerate20testvectorsforit.

Foreachtestvector,theevaluatorshallsupplythisdatatotheTOEinordertoproducethe keyingmaterialoutput.Theresultsfromeachtestmayeitherbeobtainedbytheevaluator directly or by supplying the inputsto theimplementer and receiving_theresults in response.To determinecorrectness,theevaluatorshallcomparetheresultingvaluestothoseobtainedby submittingthesameinputstoaknowngoodimplementation.

#### DoublePipelineIterationModeTests:

Theevaluatorshalldeterminethefollowingcharacteristicsofthekeyderivationfunction:

- ·One ormorepseudorandomfunctionsthat aresupportedbytheimplementation(PRF).

- ·Thelength(inbits)ofthe output ofthePRF(h).

- ·Minimumandmaximumvaluesforthelength(inbits)ofthe derivedkeyingmaterial(L). ThesevaluescanbeequalifonlyonevalueofLissupported.Thesemustbeevenlydivisible byh.

- ·Upto twovaluesofLthatareNOTevenly divisiblebyh.

- ·Whetherornota counteris used,and if so:

- oOneormoreofthevalues{8,16,24,32}thatequalthelengthofthebinary representationofthecounter(r).

- oLocation of the counter relative to fixed input data:before,after,orin the middle.

- ■Counter before fixed input data:fixed input data stringlength(in bytes),fixed inputdatastringvalue.

- ·Counter after fixed input data:fixed input data stringlength(inbytes),fixed input datastringvalue.

- ·Counterin themiddleof fixed input data:lengthofdatabeforecounter(inbytes), ofstringinputaftercounter.

- ·Thelength (I_length)of the input values I.

ForeachsupportedcombinationofI_length,MAC,salt,PRF,counterlocation(ifacounteris used),valueofr(ifacounterisused),andvalueofL,theevaluatorshallgenerate1otest vectorsthatincludepseudorandominputvaluesI,andpseudorandomsaltvalues.Ifthereisonly onevalueofL thatisevenlydivisiblebyh,theevaluatorshallgenerate20testvectorsforit.

Foreachtestvector,theevaluatorshallsupplythisdatatotheTOEinordertoproducethe keyingmaterialoutput.Theresultsfromeachtestmayeitherbeobtainedbytheevaluator determinecorrectness,theevaluatorshallcomparetheresultingvaluestothoseobtainedby submitting thesameinputstoaknowngoodimplementation.

## FCS_CKM_EXT.4KeyDestruction

FCS_CKM_EXT.4.1

cryptographic key destruction methods:

- ·By clearing the KEK encrypting the target key

- ·Inaccordancewiththefollowingrules

- oFor volatile memory,the destruction shall be executed by a single directoverwrite[selection:consistingofapseudorandompattern usingtheTSF'sRBG,consistingofzeros].

- oFornon-volatileEEPROM,thedestructionshallbeexecutedbyasingle direct overwrite consisting of a pseudorandom patternusing the TSF's RBG (as specified in FCS_RBG_EXT.1), followed by a read-verify.

- oFor non-volatile flash memory, that is not wear-leveled, the destruction shallbeexecuted[selection:byasingledirectoverwriteconsistingof referencetomemorythatstoresdataaswellasthedataitself].


<a id="page-36"></a><!-- page:36 -->

- oFor non-volatile flash memory,that is wear-leveled,the destruction shall be executed[selection:by a single direct overwrite consisting of zeros,byablockerase]. oFor non-volatile memory other than EEPROM and flash, the destructionshallbeexecutedbyasingledirectoverwritewitha randompatternthatis changedbeforeeachwrite. ApplicationNote:The clearing indicated above applies to eachintermediate storage area for plaintext key or cryptographic critical security parameter (i.e. any storage,such as memory buffers,that is included in the path of such data) upon the transfer of the key or cryptographic critical security parameter to another location. Becauseplaintextkeymaterialisnotallowedtobewrittentonon-volatile memory (FPT_KST_EXT.1), the second selection only applies to key material written to volatile memory. FCS_CKM_EXT.4.2 TheTSFshalldestroy allplaintextkeyingmaterialandcriticalsecurity parameterswhennolongerneeded. ApplicationNote:For the purposes of this requirement,plaintextkeying material refers to authentication data,passwords,secret/private symmetric keys, private asymmetric keys, data used to derive keys, values derived from passwords,etc. FCS_CKM_EXT.4.1. There aremultiplesituationsinwhichplaintextkeyingmaterialisnolonger necessary,includingwhen theTOEispoweredoff,whenthewipefunction is performed,whentrustedchannelsaredisconnected,whenkeyingmaterialisno longerneededbythetrustedchannelpertheprotocol,andwhentransitioningto thelockedstate(forthosevaluesderivedfromthePasswordAuthentication Factor or that key material which is protected by the password-derived or s (or key material used to derive those keys) protecting sensitive data received in the locked state, "no longer needed" includes"while in the locked state." Trusted channels may include TLS,HTTPS,DTLS,IPsec VPNs,Bluetooth BR/EDR, and Bluetooth LE.The plaintext keying material for these channels includes (but is not limited to) master secrets,and Security Associations (SAs). If REKs are processed in a separate execution environment on the same ApplicationProcessor as the OS,REK key material mustbe cleared from RAM immediatelyafteruse,andatleast,mustbewipedwhenthedeviceislocked,as

theREKispartofthekeyhierarchyprotectingsensitivedata.

![](figures/p0036_fig0.png)

### Evaluation Activities √

FCS_CKM_EXT.4 TSS TheevaluatorshallchecktoensuretheTSSlistseachtypeofplaintextkeymaterial(DEKs, software-basedkeystorage,KEKs,trustedchannelkeys,passwords,etc.)anditsgenerationand storagelocation. TheevaluatorshallverifythattheTSSdescribeswheneachtypeofkeymaterialiscleared(for example,onsystempoweroff,onwipefunction,ondisconnectionoftrustedchannels,whenno longerneededbythetrustedchannelpertheprotocol,whentransitioningtothelockedstate, andpossiblyincludingimmediately afteruse,whileinthelockedstate,etc.). Theevaluatorshallalsoverifythat,foreachtypeofkey,thetypeofclearingprocedurethatis performed(cryptographicerase,overwritewithzeros,overwritewithrandompattern,orblock erase)islisted.Ifdifferenttypesofmemoryareusedtostorethematerialstobeprotected,the evaluatorshallchecktoensurethattheTSSdescribestheclearingprocedureintermsofthe memoryinwhichthedataarestored. Guidance Therearenoguidanceevaluationactivitiesforthiscomponent. Tests EvaluationActivityNote:Thefollowingtestsrequirethedevelopertoprovideaccesstoatest platformthatprovidestheevaluatorwithtoolsthataretypicallynotfoundonfactoryproducts. Foreachsoftwareandfirmwarekeyclearingsituation(includingonsystempoweroff,onwipe function,ondisconnectionoftrustedchannels,whennolongerneededbythetrusted channel


<a id="page-37"></a><!-- page:37 -->

![](figures/p0037_fig0.png)

## FCS_CKM_EXT.5TSFWipe

FCS_CKM_EXT.5.1

TheTSFshallwipeallprotecteddataby[selection:

- ·Cryptographically erasing theencryptedDEKs ortheKEKsinnon-volatile memorybyfollowingtherequirementsinFCS_CKM_EXT.4.1

- ·OverwritingallPDaccordingto thefollowingrules:

- oForEEPROM,thedestructionshallbeexecutedbyasingledirect overwriteconsistingofapseudorandompatternusingtheTSF'sRBG (asspecifiedinFCS_RBG_EXT.1,followedbyaread-verify.

- oForflash memory,thatis notwear-leveled,the destruction shall be executed[selection:byasingledirectoverwriteconsistingofzeros memorythatstores dataaswell asthedataitself].

- oForflashmemory,thatiswear-leveled,thedestructionshallbe executed[selection:byasingledirectoverwriteconsistingofzeros,


<a id="page-38"></a><!-- page:38 -->

1.

ApplicationNote:Protecteddataisallnon-TSFdata,includingalluser or enterprise data.Some or all ofthis data maybe considered sensitive data as well.

FCS_CKM_EXT.5.2

![](figures/p0038_fig0.png)

### Evaluation Activities

### FCS_CKM_EXT.5

Theevaluator shall checktoensuretheTSSdescribeshowthedeviceiswiped,thetype of clearingprocedurethatisperformed(cryptographiceraseoroverwrite)and,ifoverwriteis performed,theoverwriteprocedure(overwritewithzeros,overwritethreeormoretimesbya differentalternatingpattern,overwritewithrandompattern,orblockerase).

Ifdifferenttypesofmemoryareusedtostorethedatatobeprotected,theevaluatorshallcheck toensurethattheTSSdescribestheclearingprocedureintermsofthememoryinwhichthe dataarestored(forexample,datastoredonflashareclearedbyoverwritingoncewithzeros, whiledatastoredontheinternalpersistentstoragedeviceareclearedbyoverwritingthree timeswitharandompatternthatis changedbeforeeachwrite).

TheevaluatorshallverifythattheAGDguidancedescribeshowtoenableencryption,ifitisnot enabledbydefault.AdditionallytheevaluatorshallverifythattheAGDguidancedescribeshow toinitiatethewipecommand.

EvaluationActivityNote:Thefollowingtestmayrequirethedevelopertoprovideaccesstoa testplatformthatprovidestheevaluatorwithtoolsthataretypicallynotfoundonconsumer MobileDeviceproducts.

- ·Test6:Theevaluatorshallperformoneofthefollowingtests.Thetestbeforeandafterthe wipecommandshallbeidentical.Thistestshallberepeatedforeachtypeofmemoryused tostorethedatatobeprotected.

- oTest6.1:ForFile-basedMethods: TheevaluatorshallenableencryptionaccordingtotheAGDguidance.Theevaluator shallcreateauserdata(protecteddataorsensitivedata)file,forexample,byusingan application.Theevaluatorshalluseatoolprovidedbythedevelopertoexaminethis datastoredinmemory(forexample,byexaminingadecryptedfiles).Theevaluator shallinitiatethewipecommandaccordingtotheAGDguidanceprovidedfor FMT_SMF.1.Theevaluatorshalluseatoolprovidedbythedevelopertoexaminethe samedatalocationinmemorytoverifythatthedatahasbeenwipedaccordingtothe methoddescribedintheTSS(forexample,thefilesarestillencryptedandcannotbe accessed).

- oTest 6.2:ForVolume-basedMethods:

- TheevaluatorshallenableencryptionaccordingtotheAGDguidance.Theevaluator shall createauniquedata string,forexample,byusingan application.Theevaluator shalluseatoolprovidedbythedevelopertosearchdecrypteddatafortheunique string.TheevaluatorshallinitiatethewipecommandaccordingtotheAGDguidance providedforFMT_SMF.1.Theevaluatorshalluseatoolprovidedby thedeveloperto searchforthesameuniquestringindecryptedmemorytoverifythatthedatahas beenwipedaccordingtothemethoddescribedintheTsS(forexample,thefilesare stillencryptedandcannotbeaccessed).

- ·Test 7:Theevaluatorshall cause thedevicetowipeandverifythatthewipeconcludeswith apowercycle.

### FCS_CKM_EXT.6SaltGeneration

FCS_CKM_EXT.6.1

byablockerase].

- oFornon-volatilememoryotherthanEEPROMandflash,the destructionshallbeexecutedbyasingledirectoverwritewitha randompatternthatischangedbeforeeachwrite.

ApplicationNote:Thisrequirementrefers only tosaltgeneration.In the examples given, a salt may be used as part of the scheme/algorithm. Requirements on nonces or ephemeralkeys are provided elsewhere,if needed. The list below is provided for clarity, in order to give examples of where the TSF


<a id="page-39"></a><!-- page:39 -->

maybe generating cryptographic salts; it is not exhaustive noris it intended to mandateimplementation of all of these schemes/algorithms.Cryptographicsalts are generated for various uses including:

- ·RSASSA-PSSsignature generation

- ·ECDSA signature generation

- ·DSA signature generation

- ·DH statickey agreementscheme

- ·PBKDF

- ·KeyAgreementScheme in NIST SP 800-56B

- ·AES GCM

### Evaluation Activities

## FCS_CKM_EXT.6

TheevaluatorshallverifythattheTSScontainsadescriptionregardingthesaltgeneration, includingwhichalgorithmsontheToErequiresalts.Theevaluatorshallconfirmthatthesaltis generatedusing anRBGdescribedinFCS_RBG_EXT.1.ForPBKDFderivationofKEKs,this evaluationactivitymaybeperformedinconjunctionwithFCS_CKM_EXT.3.2.

Therearenoguidanceevaluationactivitiesforthiscomponent.

Therearenotestevaluationactivitiesforthiscomponent.

## FCS_COP.1/ENCRYPTCryptographicOperation

FCS_COP.1.1/ENCRYPT

TheTSFshall perform[encryption/decryption]in accordancewith a specified cryptographic algorithm:[

- ·AES-CBC(as definedinFIPSPUB197,andNIST SP800-38A)mode

- ·AES-CCMP(asdefinedinFIPSPUB197,NISTSP800-38CandIEEE 802.11-2012),and

- ·[selection:

- oAESKeyWrap(KW)(as definedinNISTSP800-38F) oAESKeyWrapwithPadding (KWP)(asdefinedinNISTSP800-38F) oAES-GCM(asdefinedinNISTSP800-38D) oAES-CCM(asdefinedinNISTSP800-38C) oAES-XTS(asdefinedinNISTSP800-38E)mode oAES-CCMP-256(asdefinedinNISTSP800-38CandIEEE802.11ac2013) oAES-GCMP-256(asdefinedinNISTSP800-38DandIEEE802.11ac2013) onoothermodes 1

]andcryptographickeysizes[128-bitkeysizes and[selection:256-bitkey sizes,no otherkey sizes I].

ApplicationNote:For the first selection,theST author should choose the mode ormodes inwhichAES operates.Forthesecond selection,theST author should choose thekey sizes that are supported by thisfunctionality.128-bit CBC and CCMP are required in order to comply with the PP-Module for Wireless LAN Clients, version 1.0.

Note that to comply with the PP-Module for Wireless LAN Clients, version 1.0, AES CCMP (which uses AES in CCM as specified in SP 800-38C)with cryptographickeysizeof128bitsmustbeimplemented.If CCMisonly implemented to support CCMPfor WLAN, AES-CCM does not need be selected. Optionally,AES-CCMP-256 orAES-GCMP-256with cryptographickey size of 256 bitsmaybeimplemented.

![](figures/p0039_fig0.png)

## Evaluation Activities √

```
FCS_COP.1/ENCRYPT TSS TherearenoTSSevaluationactivitiesforthiscomponent. Guidance Therearenoguidanceevaluationactivitiesforthiscomponent.
```


<a id="page-40"></a><!-- page:40 -->

EvaluationActivityNote:Thefollowingtestsrequirethedevelopertoprovideaccesstoatest platformthatprovidestheevaluatorwithtoolsthataretypicallynotfoundonfactoryproducts.

### AES-CBCTests

- ·Test8:AES-CBCKnownAnswerTests

TherearefourKnownAnswerTests(KATs),describedbelow.InallKATs,theplaintext, ciphertext,andIVvaluesshallbe128-bitblocks.Theresultsfromeachtestmayeitherbe obtainedbytheevaluatordirectlyorbysupplyingtheinputstotheimplementerand the resulting values to those obtained by submitting the sameinputs toaknown good implementation.

- oTest 8.1:KAT-1.To test the encrypt functionality of AES-CBC, the evaluator shall supplyasetof10plaintextvaluesandobtaintheciphertextvaluethatresultsfrom allzeros.Fiveplaintextvaluesshallbeencryptedwitha128-bitall-zeroskey,andthe otherfive shall be encryptedwith a 256-bit all-zeroskey.

TotestthedecryptfunctionalityofAES-CBC,theevaluatorshallperformthesametest asforencrypt,using10ciphertextvaluesasinputandAES-CBCdecryption.

- oTest 8.2:KAT-2.To test theencryptfunctionality ofAES-CBC,theevaluator shall supplyasetof1okeyvaluesandobtaintheciphertextvaluethatresultsfromAESCBCencryptionofanall-zerosplaintextusingthegivenkeyvalueandanIVofall zeros.Fiveofthekeysshallbe128-bitkeys,andtheotherfiveshallbe256-bitkeys.

TotestthedecryptfunctionalityofAES-CBC,theevaluatorshallperform thesametest asforencrypt,usinganall-zerociphertextvalueasinputandAES-CBCdecryption.

- oTest 8.3:KAT-3.To test the encrypt functionality ofAES-CBC,theevaluatorshall supplythetwosetsofkeyvaluesdescribedbelowandobtaintheciphertextvaluethat resultsfromAESencryptionofanall-zerosplaintextusingthegivenkeyvalueandan IVofallzeros.Thefirstsetofkeysshallhave128128-bitkeys,andthesecondset shallhave256256-bitkeys.Keyiineachsetshallhavetheleftmostibitsbeonesand the rightmost N-i bits be zeros, foriin [1,N].

TotestthedecryptfunctionalityofAES-CBC,theevaluatorshallsupplythetwosetsof keyandciphertextvaluepairsdescribedbelowandobtaintheplaintextvaluethat resultsfromAES-CBCdecryptionofthegivenciphertextusingthegivenkey andanIV ofallzeros.Thefirstsetofkeyorciphertextpairsshallhave128128-bitkeyor ciphertextpairs,andthesecondsetofkeyorciphertextpairsshallhave256256-bit keyorciphertextpairs.Keyiineachsetshallhavetheleftmostibitsbeonesandthe rightmost N-i bits bezeros,foriin[1,N].The ciphertextvalue in eachpair shall be the value thatresultsin an all-zerosplaintextwhen decryptedwith its correspondingkey.

- oTest 8.4:KAT-4.Totest the encrypt functionality ofAES-CBC,the evaluator shall supplythesetof128plaintextvaluesdescribedbelowandobtainthetwociphertext valuesthatresultfromAES-CBCencryptionofthegivenplaintextusinga128-bitkey valueofallzeroswithanIVofallzerosandusinga256-bitkeyvalueofallzeroswith anIVofallzeros,respectively.Plaintextvalueiineachsetshallhavetheleftmosti bitsbeonesandtherightmost128-ibitsbezeros,foriin[1,128].

TotestthedecryptfunctionalityofAES-CBC,theevaluatorshallperformthesametest asforencrypt,usingciphertextvaluesofthesameformastheplaintextintheencrypt testasinputandAES-CBCdecryption.

- ·Test9:AES-CBCMulti-BlockMessageTest

Theevaluatorshall testtheencryptfunctionalitybyencrypting ani-blockmessagewhere1 <i<=1o.Theevaluatorshallchooseakey,anIVandplaintextmessageoflengthiblocks andencryptthemessage,using themodetobetested,withthechosenkey andIV.The ciphertextshallbecomparedtotheresultofencryptingthesameplaintextmessagewith thesamekeyandIVusingaknowngoodimplementation.

Theevaluatorshallalsotestthedecryptfunctionalityforeachmodebydecryptinganiblockmessagewhere1<i<=1o.Theevaluatorshallchooseakey,anIVandaciphertext messageoflengthiblocksanddecryptthemessage,usingthemodetobetested,with the chosenkey andIV.Theplaintextshallbecomparedtotheresultofdecryptingthesame

- ·Test10:AES-CBCMonteCarloTestS

Theevaluatorshall test theencryptfunctionality using asetof 2o0plaintext,IV,andkey 3tuples.100oftheseshalluse128bitkeys,and100shalluse256bitkeys.Theplaintextand IVvaluesshallbe128-bitblocks.Foreach3-tuple,1o00iterationsshallberunasfollows:


<a id="page-41"></a><!-- page:41 -->

```
#Input:PT,IV,Key for i=1 to1000:if i ==1:CT[1]= AES-CBC-Encrypt(Key,IV，PT）PT=IV else:CT[i]=AES-CBC-Encrypt(Key，PT）PT = CT[i-1]
```

The ciphertext computed in the 100oth iteration (i.e.CT[100o]) is the result for that trial. Thisresultshallbecomparedtotheresultofrunning1oooiterationswiththesamevalues usingaknowngoodimplementation.

Theevaluatorshalltestthedecryptfunctionalityusingthesametestasforencrypt,

#### AES-CCMTests

- ·Test11:Theevaluatorshalltestthegeneration-encryptionanddecryption-verification functionalityofAES-CCMforthefollowinginputparameterandtaglengths:

## 128bitand256bitkeys

Twopayloadlengths.Onepayloadlengthshallbetheshortestsupportedpayload length,greater than orequal tozerobytes.The otherpayloadlengthshall bethe longestsupportedpayloadlength,less thanorequalto32bytes(256bits).

Twoorthreeassociateddatalengths.OneassociateddatalengthshallbeO,if supported payload length,less than orequal to 32bytes(256bits).If the implementation supports an associated data length of 216 bytes, an associated data length of 216 bytes shall be tested.

Nonce lengths.All supported noncelengths between7and 13 bytes,inclusive,shall betested.

Tag lengths.All supported tag lengths of4,6,8,10, 12,14 and 16 bytes shall be tested.

Totest thegeneration-encryptionfunctionality of AES-CCM,the evaluatorshall perform the followingfourtests:

- oTest11.1:ForEACHsupportedkeyandassociateddatalengthandANYsupported value and10pairs of associateddata andpayloadvalues and obtain theresulting ciphertext.

- data,nonceandtaglength,theevaluatorshall supplyonekeyvalue,onenoncevalue and10pairsofassociateddataandpayloadvaluesandobtaintheresultingciphertext.

- oTest 11.3:ForEACH supportedkey andnoncelengthand ANYsupported associated data,payloadandtaglength,theevaluatorshallsupplyonekeyvalueand10 associateddata,payloadandnoncevalue3-tuplesandobtaintheresultingciphertext.

- data,payloadandnoncelength,theevaluatorshallsupplyonekeyvalue,onenonce valueand10pairsofassociateddataandpayloadvaluesandobtaintheresulting ciphertext.

Todeterminecorrectnessineachoftheabovetests,theevaluatorshallcomparethe ciphertextwith theresultofgeneration-encryptionofthesameinputswithaknowngood implementation.

Totestthedecryption-verificationfunctionalityofAES-CCM,forEACHcombinationof evaluatorshallsupplyakeyvalueand15nonce,associateddataandciphertext3-tuples andobtaineitheraFAILresultoraPASSresultwiththedecryptedpayload.Theevaluator shall supply10 tuples that shouldFAIL and5that shouldPASSperset of 15.

#### AES-GCMTest

TheevaluatorshalltesttheauthenticatedencryptfunctionalityofAES-GCMforeach combinationofthefollowinginputparameterlengths:

## 128bitand256bitkeys

multipleof128bits,if supported.Theotherplaintext lengthshallnotbeaninteger multipleof128bits,ifsupported.


<a id="page-42"></a><!-- page:42 -->

anon-zerointegermultipleof128bits,ifsupported.OneAADlengthshallnotbean integermultipleof128bits,ifsupported.

TwoIVlengths.If96bitIVissupported,96bitsshallbeoneofthetwoIVlengths tested.

- ·Test12:Theevaluatorshalltesttheencryptfunctionalityusingasetof10key,plaintext, AAD,andIVtuplesforeachcombinationofparameterlengthsaboveandobtainthe ciphertextvalueandtagthatresultsfromAES-GCMauthenticatedencrypt.Eachsupported evaluatorortheimplementationbeingtested,aslongasitisknown.

- ·Test13:Theevaluatorshalltestthedecryptfunctionalityusingasetof10key,ciphertext, tag,AAD,andIV5-tuplesforeachcombinationofparameterlengthsaboveandobtain a Pass/FailresultonauthenticationandthedecryptedplaintextifPass.Thesetshallinclude fivetuplesthatPassandfivethatFail.

Theresultsfromeachtestmayeitherbeobtainedbytheevaluatordirectlyorbysupplying theinputstotheimplementerandreceivingtheresultsinresponse.Todetermine correctness,theevaluatorshallcomparetheresultingvaluestothoseobtainedby submitting the sameinputstoaknowngood implementation.

#### XTS-AESTest

- ·Test14:Theevaluatorshalltest theencryptfunctionalityofXTS-AESforeachcombination ofthefollowinginputparameterlengths:

## 256bit(forAES-128)and512bit(forAES-256)keys

Threedataunit(i.e.plaintext)lengths.Oneof thedataunit lengthsshall be a nonzerointegermultipleof128bits,ifsupported.Oneofthedataunitlengthsshallbean integermultipleof128bits,ifsupported.Thethirddataunitlengthshallbeeitherthe longest supported data unit lengthor216bits,whicheveris smaller.

ciphertextthatresultsfromXTS-AESencrypt.

The evaluator may supply a data unit sequence number instead of the tweak value if the implementationsupportsit.Thedataunitsequencenumberisabase-10numberranging between0and255thatimplementationsconverttoatweakvalueinternally.

- ·Test15:TheevaluatorshalltestthedecryptfunctionalityofXTS-AESusingthesametestas forencrypt,replacingplaintextvalueswith ciphertextvalues andXTS-AESencryptwith XTS-AES decrypt.

### AESKeyWrap(AES-KW)andKeyWrapwithPadding(AES-KWP)Test

- ·Test16:TheevaluatorshalltesttheauthenticatedencryptionfunctionalityofAES-KWfor EACHcombinationofthefollowinginputparameterlengths:

## 128and256bitkeyencryptionkeys(KEKs)

Threeplaintextlengths.Oneoftheplaintextlengthsshallbetwosemi-blocks(128 bits).Oneoftheplaintextlengthsshallbethreesemi-blocks(192bits).Thethirddata semi-blocks(4096bits).

usingasetof1ookeyandplaintextpairsandobtaintheciphertextthatresultsfromAESKW authenticated encryption.To determine correctness,the evaluatorshall usethe AESKWauthenticated-encryptionfunctionofaknowngoodimplementation.

- ·Test17:Theevaluatorshalltesttheauthenticated-decryptionfunctionalityofAES-KW ciphertextvaluesandAES-KWauthenticated-encryptionwithAES-KWauthenticateddecryption.

- ·Test18:The evaluator shall test the authenticated-encryption functionality ofAES-KWP usingthesametestasforAES-KWauthenticated-encryptionwiththefollowingchangein thethreeplaintextlengths:

- o One plaintext length shall be one octet. One plaintext length shall be 20 octets (160 bits).

- oOneplaintextlengthshallbethelongestsupportedplaintextlengthlessthanorequal to512octets (4096bits).

- ·Test19:Theevaluatorshalltesttheauthenticated-decryptionfunctionalityofAES-KWP usingthesametestasforAES-KWPauthenticated-encryption,replacingplaintextvalues withciphertextvaluesandAES-KWPauthenticated-encryptionwithAES-KWP authenticated-decryption.


<a id="page-43"></a><!-- page:43 -->

### FCS_COP.1/HASHCryptographicOperation

FCS_COP.1.1/HASH

The TSF shall perform[cryptographic hashing] in accordance with a specified cryptographic algorithm[SHA-1and[selection:SHA-256,SHA-384,SHA-512, nootheralgorithms]]andmessagedigestsizes[160and[selection:256bits, 384bits,512bits,no other message digest sizes J] thatmeet the following:[FIPS Pub 180-4].

s is stronglydiscouragedas theremayberiskin acceptingthesesignatures.It is expected that vendors will implement SHA-2 algorithms in accordance with SP 800-131A.

SHA-1 is currently required in order to comply with the PP-Module for Wireless updated protocols that support the SHA-2 family;until updated protocols are SP800-131A.

The intent of this requirement is to specify the hashing function.The hash selectionmust support themessage digest size selection.Thehash selection should be consistent with the overall strength of the algorithm used (for example, SHA 256 for 128-bit keys).

The TSFhashingfunctions canbeimplementedin oneoftwomodes.Thefirst modeisthebyteorientedmode.InthismodetheTSFonlyhashesmessagesthat tobehashed is divisibleby8.Thesecond modeis thebitoriented mode.In this modetheTSFhashesmessagesof arbitrarylength.TheTSFmayimplement either bit-oriented or byte-oriented; both implementations are not required.

Validation Guidelines:

Rule#2

Rule #3

Rule #4

### Evaluation Activities√

## FCS_COP.1/HASH

TheevaluatorshallcheckthattheassociationofthehashfunctionwithotherTSFcryptographic evaluatorshallcheckthattheTSSindicatesifthehashingfunctionisimplementedinbitorientedorbyte-orientedmode.

TheevaluatorcheckstheAGDdocumentstodeterminethatanyconfigurationthatisrequiredto bedonetoconfigurethefunctionalityfortherequiredhashsizesispresent.

EvaluationActivityNote:Thefollowingtestsrequirethedevelopertoprovideaccesstoatest platformthatprovidestheevaluatorwithtoolsthataretypicallynotfoundonfactoryproducts.

Theevaluatorshallperformallofthefollowingtestsforeachhashalgorithmimplementedby theTSFandusedtosatisfytherequirementsofthisPP.Astherearedifferenttestsforeach mode,anindicationisgiveninthefollowingsectionsforthebitorientedvs.thebyteoriented tests.

- ·Test20:ShortMessagesTest:Bit-orientedMode Theevaluators devise aninputsetconsistingofm+1messages,wheremistheblocklength ofthehashalgorithm.ThelengthofthemessagesrangessequentiallyfromOtombits.The messagetextshallbepseudorandomlygenerated.Theevaluatorscomputethemessage digestforeachofthemessagesandensurethatthecorrectresultisproducedwhenthe messagesareprovidedtotheTSF.

- ·Test21:ShortMessagesTest:Byte-orientedMode Theevaluatorsdeviseaninputsetconsistingof m/8+1messages,wheremistheblock lengthofthehashalgorithm.ThelengthofthemessagesrangesequentiallyfromOtom/8 bytes,witheachmessagebeinganintegralnumberofbytes.Themessagetextshall be pseudorandomlygenerated.Theevaluatorscomputethemessagedigestforeachofthe


<a id="page-44"></a><!-- page:44 -->

messagesandensurethatthecorrectresultisproducedwhenthemessagesareprovided to the TSF.

- ·Test22:SelectedLongMessagesTest:Bit-orientedMode Theevaluators deviseaninputsetconsistingofmmessages,wheremistheblocklength of the hash algorithm.The length of the ith message is 512 + 99*i,where 1 ≤i≤ m.The messagetextshallbepseudorandomlygenerated.Theevaluatorscomputethemessage digestforeachofthemessagesandensurethatthecorrectresultisproducedwhenthe messagesareprovided to the TSF.

- ·Test23:SelectedLongMessagesTest:Byte-orientedMode Theevaluatorsdeviseaninputsetconsistingofm/8messages,wheremistheblocklength of the hash algorithm.Thelength of the ith message is 512+ 8*99*i,where 1≤i≤ m/8.The messagetextshallbepseudorandomlygenerated.Theevaluatorscomputethemessage digestforeachofthemessagesandensurethatthecorrectresultisproducedwhenthe messages areprovided to the TSF.

- ·Test24:PseudorandomlyGeneratedMessagesTest:Byte-orientedMode Thistestisforbyteorientedimplementationsonly.Theevaluatorsrandomlygenerateaseed thatisnbitslong,wherenisthelengthofthemessagedigestproducedbythehash functiontobetested.Theevaluatorsthenformulateasetof1oomessagesandassociated digestsbyfollowingthealgorithmprovidedinFigure1ofSHAVS.Theevaluatorsthen ensurethatthecorrectresultisproducedwhenthemessagesareprovidedtotheTSF.

## FCS_COP.1/SIGNCryptographicOperation

FCS_COP.1.1/SIGN

The TSF shallperform[cryptographic signature services(generation and verification)]in accordancewith aspecified cryptographic algorithm[selection:

- ·[RSAschemes]usingcryptographickeysizesof[2048-bitorgreater]that meet thefollowing:[FIPSPUB186-4,"DigitalSignatureStandard(DSS)", Section4]

- ·[ECDSAschemes]using["NISTcurves"P-384and[selection:P-256,P521,no other curvesl] that meet the following:[FIPS PUB 186-4,"Digital SignatureStandard(DsS)",Section5]

].

ApplicationNote:TheST authorshouldchoosethealgorithmimplemented to perform digital signatures; if more than one algorithm is available, this requirementshouldbeiteratedtospecifythefunctionality.Forthealgorithm specify the parameters that are implemented for that algorithm.

![](figures/p0044_fig0.png)

### Evaluation Activities√

#### FCS_COP.1/SIGN

TherearenoTSSevaluationactivitiesforthiscomponent.

Therearenoguidanceevaluationactivitiesforthiscomponent.

EvaluationActivityNote:Thefollowingtestsrequirethedevelopertoprovideaccesstoatest platformthatprovidestheevaluatorwithtoolsthataretypicallynotfoundonfactoryproducts.

- ·Test25:[conditional]IfECDSAschemesisselectedinFCS_COP.1.1/SIGN

- oTest25.1:ECDSAFIPS186-4SignatureGenerationTest ForeachsupportedNISTcurve(i.e.P-256,P-384andP-521)andSHAfunctionpair, theevaluatorshallgenerate101024-bitlongmessagesandobtainforeachmessagea evaluatorshallusethesignatureverificationfunctionofaknowngood implementation.

- oTest25.2:ECDSAFIPS186-4SignatureVerificationTest ForeachsupportedNIST curve(i.e.P-256,P-384andP-521)andSHAfunctionpair, theevaluatorshallgenerateasetof101024-bitmessage,publickeyandsignature tuplesandmodifyoneofthevalues(message,publickeyorsignature)infiveofthe10 tuples.Theevaluatorshallobtaininresponseasetof10PASS/FAILvalues.

- ·Test26:[conditional]IfRSAschemesisselectedinFCS_COP.1.1/SIGN

- oTest26.1:SignatureGenerationTest


<a id="page-45"></a><!-- page:45 -->

TheevaluatorshallverifytheimplementationofRSASignatureGenerationbytheTOE usingtheSignatureGenerationTest.Toconductthistesttheevaluatormustgenerate orobtain10messagesfromatrustedreferenceimplementationforeachmodulus size/SHA combinationsupportedby theTSF.TheevaluatorshallhavetheTOEuse theirprivatekeyandmodulusvaluetosignthesemessages.

TheevaluatorshallverifythecorrectnessoftheTSF'ssignatureusingaknowngood

- oTest26.2:SignatureVerificationTest

TheevaluatorshallperformtheSignatureVerificationtesttoverifytheabilityofthe TOEtorecognizeanotherparty'svalidandinvalidsignatures.Theevaluatorshall introducingerrorsin some ofthepublickeyse,messages,IRformat,or signatures. TheTOEattemptstoverifythesignaturesandreturnssuccessorfailure.

Theevaluatorshallusethesetestvectorstoemulatethesignatureverificationtest usingthecorrespondingparametersandverifythattheTOEdetectstheseerrors.

## FCS_COP.1/KEYHMACCryptographicOperation

FCS_COP.1.1/KEYHMAC

The TSFshall perform[keyed-hash message authentication]in accordancewith a specified cryptographic algorithm[HMAC-SHA-1and[selection:HMAC-SHA256,HMAC-SHA-384,HMAC-SHA-512,nootheralgorithms]andcryptographic sizes160and[selection:256,384,512,noother]bits thatmeetthe following:[FIPS Pub 198-1,"TheKeyed-Hash Message Authentication Code", andFIPSPub180-4,"SecureHashStandard"].

ApplicationNote:Theselectioninthisrequirementmustbeconsistentwith thekey size specified forthe size of thekeys used in conjunction with thekeyedhash message authentication.HMAC-SHA-1 is currently required in order to comply with the PP-Module for Wireless LAN Clients,version 1.0.

![](figures/p0045_fig0.png)

## Evaluation Activities √

### FCS_COP.1/KEYHMAC

TheevaluatorshallexaminetheTSStoensurethatitspecifiesthefollowingvaluesusedbythe

Therearenoguidanceevaluationactivitiesforthiscomponent.

EvaluationActivityNote:Thefollowingtestsrequirethedevelopertoprovideaccesstoatest platformthatprovidestheevaluatorwithtoolsthataretypicallynotfoundonfactoryproducts.

Foreachofthesupportedparametersets,theevaluatorshallcompose15setsoftestdata.Each setshallconsistofakeyandmessagedata.TheevaluatorshallhavetheTSFgenerateHMAC tagsforthesesetsoftestdata.TheresultingMACtagsshallbecomparedtotheresultof

## FCS_COP.1/CONDITIONCryptographicOperation

FCS_COP.1.1/CONDITION

TheTSFshallperformconditioninginaccordancewithaspecified cryptographic algorithm HMAC-[selection:SHA-256,SHA-384,SHA-512] usingasalt,and[selection:PBKDF2with[assignment:numberof iterations]iterations,[assignment:keystretchingfunction],noother function] and output cryptographic key sizes [selection: 128, 256]that meetthefollowing:[selection:NISTSP800-132,nostandard].

Application Note: The key cryptographic key sizes in the third selection should be made to correspond to the KEK key sizes selected in FCS_CKM_EXT.3.

Thispasswordmustbeconditionedintoastringofbitsthatforms thesubmask to be used as input into the KEK.Conditioning can be performed using one of the used is selected bytheST author.If selected,NIST SP800-132requiresthe use of a pseudorandom function(PRF) consisting of HMAC with an approved hash function.TheST authorselectsthehashfunctionused,alsoincludes the appropriate requirements for HMAC and the hash function.


<a id="page-46"></a><!-- page:46 -->

AppendixAofNISTSP800-132recommendssettingtheiteration countinorder to increase the computation needed to derive akeyfrom a password and, therefore,increasetheworkloadofperformingadictionaryattack.

![](figures/p0046_fig0.png)

#### EvaluationActivities

#### FCSCOP.1/CONDITION

TheevaluatorshallcheckthattheTSSdescribesthemethodbywhichthepasswordisfirst encodedandthenfedtotheSHAalgorithmandverifytheSHAalgorithmmatchesthefirst selection.

Ifakey stretching function,suchas PBKDF2,is selected the settingsforthe algorithm(padding, blocking,etc.)shallbedescribed.TheevaluatorshallverifythattheTSScontainsadescription ofhowtheoutputofthehashfunctionorkeystretchingfunctionisusedtoformthesubmask thatwillbeinputinto thefunction andisthesamelength astheKEKasspecifiedin FCS_CKM_EXT.3.

Ifanymanipulationofthekeyisperformedinformingthesubmaskthatwillbeusedtoformthe KEK,thatprocessshallbedescribedintheTSS.

Therearenoguidanceevaluationactivitiesforthiscomponent.

Therearenotestevaluationactivitiesforthiscomponent.Noexplicittestingoftheformationof thesubmaskfromtheinputpasswordisrequired.

### FCS_HTTPS_EXT.1HTTPSProtocol

FCS_HTTPS_EXT.1.1

FCS_HTTPS_EXT.1.2

FCS_HTTPS_EXT.1.3

TheTSFshallimplementtheHTTPSprotocolthatcomplieswithRFC2818.

The TSF shall implement HTTPS using TLS as defined in[the Functional PackageforTransport LayerSecurity(TLS),version1.1].

ApplicationNote:TheFunctionalPackageforTransportLayerSecurity(TLS), version1.1 mustbeincludedintheST,with thefollowingselectionsmade:

- ·FCS_TLS_EXT.1:

- oTLS mustbe selected

- oClientmustbeselected

The TSF shall notify the application and [selection: not establish the connection, requestapplicationauthorizationtoestablishtheconnection,nootheraction]if thepeercertificateis deemed invalid.

date,andtherevocationstatusinaccordancewithRFC5280.

If notestablish the connection is selected then"withno exceptions"must be selected for FCS_TLSC_EXT.1.3 in the FunctionalPackage for Transport Layer Security(TLS),version 1.1.Ifrequest application authorizationtoestablish the connection is selected then"except when override is authorized"must be selectedforFCS_TLSC_EXT.1.3in thePackageforTransportLayerSecurity.If no otheraction is selectedeitherselection canbemadeinFCS_TLSC_EXT.1.3.

FMT_SMF.1 Function 23 configures whether to allow or disallow the establishmentof a trusted channel if thepeer certificateis deemed invalid.

Validation Guidelines:

Rule #5

Rule #6

![](figures/p0046_fig1.png)

#### EvaluationActivities

FCS_HTTPS_EXT.1

TherearenoTSSevaluationactivitiesforthiscomponent.


<a id="page-47"></a><!-- page:47 -->

Therearenoguidanceevaluationactivitiesforthiscomponent.

- ·Test27:TheevaluatorshallattempttoestablishanHTTPSconnectionwithawebserver, observethetrafficwithapacketanalyzer,andverifythattheconnectionsucceeds and that thetrafficisidentifiedasTLSorHTTPS.

Othertests are performed in conjunction with testing in theFunctional Package for Transport Layer Security (TLS), version 1.1.

Certificatevalidityshallbetestedinaccordancewithtestingperformedfor FIA_X509_EXT.1,andtheevaluatorshallperformthefollowingtest:

- ·Test28:Theevaluatorshalldemonstratethatusingacertificatewithoutavalid certificationpathresultsinanapplicationnotification.Usingtheadministrativeguidance, theevaluatorshallthenloadacertificateorcertificatestotheTrustAnchorDatabase neededtovalidatethecertificatetobeusedinthefunction,anddemonstratethatthe functionsucceeds.Theevaluatorthenshalldeleteoneofthecertificates,andshowthatthe applicationisnotifiedof thevalidationfailure.

#### FCS_IV_EXT.1InitializationVectorGeneration

FCS_IV_EXT.1.1

TheTSF shall generateIVsin accordancewith[Table11:References and IV RequirementsforNIST-approvedCipherModes].

ApplicationNote:Table11lists therequirementsfor composition of IVs accordingtotheNISTSpecialPublicationsforeachciphermode.The composition of IVs generated for encryption according to a cryptographic protocol is addressed by the protocol. Thus, this requirement addresses only IVs generated for key storage and data storage encryption.

![](figures/p0047_fig0.png)

### Evaluation Activities √

#### FCS_IV_EXT.1

TheevaluatorshallexaminethekeyhierarchysectionoftheTSStoensurethattheencryption ofallkeysisdescribedandtheformationoftheIVsforeachkeyencryptedbythesameKEK meets FCS_IV_EXT.1.

Therearenoguidanceevaluationactivitiesforthiscomponent.

Therearenotestevaluationactivitiesforthiscomponent.

### FCS_RBG_EXT.1RandomBitGeneration

FCS_RBG_EXT.1.1

### FCS_RBG_EXT.1.2

#### FCS_RBG_EXT.1.3

TheTSFshallperformalldeterministicrandombitgenerationservicesin accordancewithNIST SpecialPublication 800-90A using[selection: Hash_DRBG (any),HMAC_DRBG (any),CTR_DRBG (AES)].

The deterministicRBGshallbe seededby anentropy sourcethat accumulates entropyfrom[selection:asoftware-basednoisesource,TSF-hardware-based noisesource]with a minimum of[selection:128bits,256bits]ofentropy at least equalto the greatest security strength(according toNIST SP 800-57）of thekeys andhashesthatitwill generate.

The TSF shallbe capable of providing output of theRBG to applications running on the TSF that request randombits.

ApplicationNote:SP800-90Acontains three differentmethodsofgenerating random numbers; each of these,in turn,depends on underlying cryptographic primitives (hash functions/ciphers). The ST author will select the function used, and include the specific underlying cryptographic primitives used in the requirement or in the TSS.While any of the identified hash functions (SHA-224, SHA-256,SHA-384,SHA-512)are allowed forHash_DRBG or HMAC_DRBG,only


<a id="page-48"></a><!-- page:48 -->

AES-basedimplementationsfor CTR_DRBG are allowed. The ST author must also ensure that any underlying functions are included in the baselinerequirementsfortheTOE. HealthtestingoftheDRBGsisperformedinconjunctionwiththeself-tests required in FPT_TST_EXT.1.1. For the selection in FCS_RBG_EXT.1.2,the ST author selects the appropriate number of bits of entropy that corresponds to the greatest security strength of the algorithms included in the ST.Security strength is defined in Tables 2 and 3 of NIST SP 800-57A.For example,if the implementation includes 2048-bit RSA SHA-256(securitystrength256bits),thentheSTauthorwouldselect256bits. TheSTauthormayselecteithersoftwareorhardwarenoisesources.Ahardware deterministic rule,due to its physical nature.In other words,a hardware based noise source generates sequences of random numbers from a physical process thatcannotbepredicted.Forexample,asampledringoscillatorconsistsof an odd number ofinverter gates chained into aloop,with an electrical pulse traveling from inverter toinverter around the loop. The inverters are not clocked,so theprecise timerequiredfora complete circuit around theloop inverter on the line to the next inverter. This variance results in an approximate naturalfrequency that contains drift and jitter over time.The output of the ring oscillatorconsistsoftheoscillatingbinaryvaluesampled ataconstantratefrom one of the inverters-a rate that is significantly slower than the oscillator's natural frequency.

![](figures/p0048_fig0.png)

### Evaluation Activities√

![](figures/p0048_fig1.png)


<a id="page-49"></a><!-- page:49 -->

generated/selectedbytheevaluator.

Nonce:Ifanonceissupported(CTR_DRBGwithnoDerivationFunctiondoesnotusea nonce),thenoncebitlengthisone-halftheseedlength.

Personalizationstring:Thelengthofthepersonalizationstringmustbeseedlength.If theimplementationonlysupportsonepersonalizationstringlength,thenthesamelength canbeusedforbothvalues.Ifmorethanonestringlengthissupport,theevaluatorshall usepersonalizationstringsoftwodifferentlengths.Iftheimplementationdoesnotusea personalizationstring,novalueneedstobesupplied.

asthepersonalizationstringlengths.

### FCS_SRV_EXT.1CryptographicAlgorithmServices

FCS_SRV_EXT.1.1

The TSF shall provide a mechanism for applications to request the TSF to perform the following cryptographic operations: [

- ·Allmandatoryand[selection:selectedalgorithms,selectedalgorithms FCS_CKM.2/LOCKED

- ·ThefollowingalgorithmsinFCS_COP.1/ENCRYPT:AES-CBC,[selection: AES Key Wrap,AES Key Wrap with Padding,AES-GCM,AES-CCM, no other modes]

- ·AllselectedalgorithmsinFCS_COP.1/SIGN

- ·Allmandatory andselectedalgorithmsinFCS_COP.1/HASH

- ·Allmandatory andselectedalgorithmsinFCS_COP.1/KEYHMAC

- ·[selection:

- oAllmandatoryand[selection:selectedalgorithms,selectedalgorithms withtheexceptionofECCovercurve25519-basedalgorithms]in

```
FCS_CKM.1 oTheselectedalgorithmsinFCS_COP.1/CONDITION oNoothercryptographicoperations ].
```

ApplicationNote:Foreachof thelistedFCScomponentsinthebulletedlist, the intent is that the TOE will make available all algorithms specified for that component in the ST.For example,if for FCS_COP.1/HASH the ST author selects SHA-256,thentheTOEwouldhavetomakeavailableaninterfacetoperform SHA-1 (the "mandatory" portion of FCS_COP.1/HASH) and SHA-256 (the "selected"portion ofFCS_COP.1/HASH).

The exception is for FCS_COP.1/ENCRYPT.The TOE is not required to make available AES_CCMP,AES_XTS,AES_GCMP-256,orAES_CCMP_256even though they may be implemented to perform TSF-related functions.It is acceptable forthe platform to notprovide AESKey Wrap (KW) and AESKey Wrap with Padding (KWP)to applications even if selected in FCS_COP.1/ENCRYPT.However,the ST author is expected to select AES-GCM or AES-CCM if it is selected in the STfor theFCS_COP.1/ENCRYPT component.

![](figures/p0049_fig0.png)

#### Evaluation Activities

#### FCS_SRVEXT.1

TheevaluatorshallverifythattheAPIdocumentationprovidedaccordingtoSection5.2.2Class ADV:Developmentincludesthesecurityfunctions(cryptographicalgorithms)describedinthese requirements.

TherearenoTSSevaluationactivitiesforthiscomponent.

Therearenoguidanceevaluationactivitiesforthiscomponent.

Theevaluatorshallwrite,orthedevelopershallprovideaccessto,anapplicationthatrequests cryptographicoperationsbytheTSF.Theevaluatorshallverifythattheresultsfromthe operationmatchtheexpectedresultsaccordingtotheAPIdocumentation.Thisapplicationmay beusedtoassistinverifyingthecryptographicoperationEvaluationActivitiesfortheother algorithmservicesrequirements.


<a id="page-50"></a><!-- page:50 -->

## 5.1.4CryptographicStorage(FCS_STG_EXT)

The following requirements describe how keys are protected.All keys must ultimately be protected by a REK, and may optionallybeprotected by theuser's authenticationfactor.Eachkey's confidentiality and integrity must be protected.This section also describes the secure key storage services tobe provided by theMobile Device for use by applications and users,applying the samelevel of protection forthese keys askeys internal to the OS.

## FCS_STG_EXT.1 CryptographicKeyStorage

FCS_STG_EXT.1.1

#### FCS_STG_EXT.1.2

#### FCS_STG_EXT.1.3

#### FCS_STG_EXT.1.4

## FCS_STG_EXT.1.5

TheTSFshallprovide[selection:mutablehardware,software-based]secure key storagefor asymmetricprivatekeys and[selection:symmetrickeys, persistentsecrets,nootherkeys].

ApplicationNote:AhardwarekeystorecanbeexposedtotheTSFthrougha and Bluetooth.

Immutablehardware is considered outside of thisrequirement and will be coveredelsewhere.

If the secure key storage is implemented in software that is protected as required by FCS_STG_EXT.2,the ST author must select software-based. If software-based is selected,the ST author must select all software-based key storage inFCS_STG_EXT.2.1.

Support for secure key storage for all symmetrickeys and persistent secrets will be required in future revisions.

Validation Guidelines:

#### Rule #7

The TSF shall be capable of importing keys or secrets into the securekey storage uponrequest of[selection:theuser,theadministrator]and[selection: applications running on the TSF,no other subjects ].

ApplicationNote:If theSTselects only theuser,theST authormust select function 9 in FMT_MOF_EXT.1.1.

The TSF shallbe capable of destroying keys orsecrets in the secure key storage uponrequest of[selection:theuser,theadministrator].

ApplicationNote:If the ST selects the user,the ST author mustselectfunction 10 in FMT_MOF_EXT.1.1.

key or secret the use of thekey or secret.Exceptions may onlybe explicitly authorizedby[selection:theuser,theadministrator,acommonapplication developer].

ApplicationNote:If the ST selects the user or the administrator,the ST author must also select 34 in FMT_SMF.1.1.If the ST selects the user, the ST author mustselectfunction34inFMT_MOF_EXT.1.1.

The TSF shall allow only the application that imported thekey or secret to request that thekey orsecretbedestroyed.Exceptions may onlybeexplicitly authorizedby[selection:theuser,theadministrator,acommonapplication developer].

ApplicationNote:If the ST selects theuser orthe administrator,the ST author mustalsoselectfunction35inFMT_SMF.1.1.If theSTselectsonlytheuser,the ST author must selectfunction35inFMT_MOF_EXT.1.1.

Validation Guidelines:

Rule #10

Rule #11

### Evaluation Activities√

#### FCS_STG_EXT.1

TheevaluatorshallverifythattheAPIdocumentationprovidedaccordingtoSection5.2.2Class ADV:Developmentincludesthesecurityfunctions(import,use,anddestruction)describedin


<a id="page-51"></a><!-- page:51 -->

![](figures/p0051_fig0.png)

## FCS_STG_EXT.2 Encrypted CryptographicKeyStorage

FCS_STG_EXT.2.1

The TSF shall encrypt all DEKs,KEKs,[assignment:any long-term trusted channelkeymaterial]and[selection:allsoftware-basedkeystorage,noother keys ] by KEKs that are[selection:

- ·ProtectedbytheREKwith[selection:

- oencryption by a REK

- oencryption by a KEK that is derived from a REK

- oencryptionby aKEKchainingfromaREK

】

- ·ProtectedbytheREKandthepasswordwith[selection:

- oencryptionbyaREKandthepassword-derivedKEK


<a id="page-52"></a><!-- page:52 -->

#### FCS_STG_EXT.2.2

```
oencryptionbyaKEKchainingtoaREKandthepassword-derivedor biometric-unlockedKEK oencryptionbyaKEKthatisderivedfromaREKand thepasswordderivedorbiometric-unlockedKEK 1 ].
```

ApplicationNote:TheSTauthormustselectallsoftware-basedkeystorageif software-basedisselectedinFCS_STG_EXT.1.1.IftheSTauthorselectsmutable hardware in FCS_STG_EXT.1.1, the secure key storage is not subject to this requirement.REKsarenotsubjecttothisrequirement.

A REK and the password-derivedKEK maybe combined toform a combined KEK (as describedinFCS_CKM_EXT.3)in order tomeet thisrequirement.

Software-basedkey storagemustbeprotected by thepassword orbiometric and REK.

All keys must ultimately be protected by a REK. In particular, Figure 3 has KEKs REK and the password-derived KEK" case and would be appropriate for sensitive data, DEK_2 meets the"encryption by a KEK chaining from a REK"case and REK" case and is not considered a sensitive key, and K_2 meets the "encryption by aKEKchainingtoaREKandthepassword-derivedorbiometric-unlocked KEK" case and is considered a sensitive key.

Long-term trusted channel key material includes Wi-Fi (PSKs), IPsec (PSKs and client certificates)and Bluetooth keys.These keys must not be protected by the password,as they may be necessary in the locked state.For clarity,the ST TOE .At a minimum, a TOE must support at least Wi-Fi and Bluetooth keys.

Validation Guidelines:

#### Rule #7

DEKs,KEKs,[assignment:anylong-term trusted channelkey material] and usingoneofthefollowingmethods:[selection:

- ·usingaSP800-56Bkeyestablishmentscheme

- ·usingAES in the[selection:KeyWrap(KW) mode,KeyWrapwithPadding (KWP)mode,GCM,CCM,CBCmode]

1.

ApplicationNote:TheSTauthorselectswhichkeyencryptionschemes are used by the TOE.This requirementrefers only toKEKs as defined this PPand doesnotrefer tothoseKEKsspecifiedinotherstandards.TheST authormust FCS_STG_EXT.2.1.

![](figures/p0052_fig0.png)

### Evaluation Activities √

### FCS_STG_EXT.2

TheevaluatorshallreviewtheTSStodeterminethattheTSSincludeskeyhierarchydescription oftheprotectionofeachDEKfordata-at-rest,ofsoftware-basedkeystorage,oflong-term trustedchannelkeys,andofKEKrelatedtotheprotectionoftheDEKs,long-termtrusted channelkeys,andsoftware-basedkeystorage.Thisdescriptionmustincludeadiagram illustratingthekeyhierarchyimplementedbytheTOEinordertodemonstratethatthe implementationmeetsFCS_STG_EXT.2.Thedescriptionshallindicatehowthefunctionality described byFCS_RBG_EXT.1is invoked togenerateDEKs(FCS_CKM_EXT.2),thekey size (FCS_CKM_EXT.2 and FCS_CKM_EXT.3)for each key,how each KEK is formed (generated, derived,orcombined accordingtoFCS_CKM_EXT.3),theintegrityprotectionmethodforeach encryptedkey(FCS_STG_EXT.3),and theIVgenerationforeachkeyencryptedbythesameKEK (FCS_IV_EXT.1).Moredetail foreachtaskfollows thecorrespondingrequirement.

Theevaluatorshallalsoensurethatthedocumentationoftheproduct'sencryptionkey managementisdetailedenoughthat,afterreading,theproduct'skeymanagementhierarchyis clearandthatitmeetstherequirementstoensurethekeysareadequatelyprotected.The evaluatorshallensurethatthedocumentationincludesbothanessayandoneormorediagrams. Notethatthismay alsobedocumentedasseparateproprietaryevidenceratherthanbeing includedintheTSS.

TheevaluatorshallexaminethekeyhierarchydescriptionintheTSSsectiontoverifythateach


<a id="page-53"></a><!-- page:53 -->

DEK andsoftware-storedkeyis encrypted according toFCS_STG_EXT.2.

Therearenoguidanceevaluationactivitiesforthiscomponent.

Therearenotestevaluationactivitiesforthiscomponent.

## FCS_STG_EXT.3IntegrityofEncryptedKeyStorage

FCS_STG_EXT.3.1

#### FCS_STG_EXT.3.2

The TSF shall protect the integrity of any encrypted DEKs and KEKs and [selection:long-termtrustedchannelkeymaterial,allsoftware-basedkey storage,nootherkeys]by[selection:

- ·[selection:GCM,CCM,KeyWrap,KeyWrapwithPadding]ciphermode forencryptionaccordingtoFCS_STG_EXT.2

- ·a hash (FCS_COP.1/HASH) of the stored key that is encrypted by a key protected byFCS_STG_EXT.2

- ·akeyedhash(FCS_COP.1/KEYHMAC)using akey protectedbyakey protected by FCS_STG_EXT.2

- ·animmediateapplicationofthekeyfordecryptingtheprotecteddata followedbyasuccessfulverificationofthedecrypteddatawithpreviously knowninformation

- adigitalsignatureofthestoredkeyusinganasymmetrickeyprotected accordingtoFCS_STG_EXT.2

].

ApplicationNote:TheST authormust assign thesameLong-term trusted channel key material assigned in FCS_STG_EXT.2.1.

TheTSFshallverifytheintegrityofthe[selection:hash,digitalsignature,MAC J of the stored key prior to use of the key.

ApplicationNote:Thisrequirementisnot applicabletoderivedkeysthat are not stored. It is not expected that a single key will be protected from corruption by multiple of these methods;however,a product may use one integrityprotection method for one type of key and a different method for other types of keys.The explicit Evaluation Activities for each of the options will be addressed

Key Wrapping must be implemented per SP800-38F.

![](figures/p0053_fig0.png)

#### Evaluation Activities √

## FCS_STG_EXT.3

TheevaluatorshallexaminethekeyhierarchydescriptionintheTSSsectiontoverifythateach encryptedkeyisintegrityprotectedaccordingtooneoftheoptionsinFCS_STG_EXT.3.

Theevaluatorshallalsoensurethatthedocumentationoftheproduct'sencryptionkey managementisdetailedenoughthat,afterreading,theproduct'skeymanagementhierarchyis clearandthatitmeetstherequirementstoensurethekeysareadequatelyprotected.The evaluatorshallensurethatthedocumentationincludesbothanessayandoneormorediagrams. Notethatthismay alsobedocumentedasseparateproprietaryevidenceratherthanbeing includedintheTSS.

Therearenoguidanceevaluationactivitiesforthiscomponent.

Therearenotestevaluationactivitiesforthiscomponent.

### 5.1.5Class:UserDataProtection(FDP)

A subset of the User DataProtection focuses on protecting Data-At-Rest, namely FDP_DAR_EXT.1 and and sensitive data.Table 6 addresses thelevel of protection required for each level of data-at-rest.

#### Table6:ProtectionofDataLevels


<a id="page-54"></a><!-- page:54 -->

### Data Level ProtectionRequired

| TSF Data | TSF data does not require confidentiality, but does require integrity protection. (FPT_TST_EXT.2/PREKERNEL) |
| --- | --- |
| Protected Data | Protected data is encrypted while powered off. (FDP_DAR_EXT.1) |
| Sensitive Data | Sensitive data is encrypted while in the locked state, in addition to while powered off. (FDP_DAR_EXT.2) |

All keys,protected data,and sensitive data must ultimately be protected by the REK.Sensitive data must be protectedbythepasswordinadditiontotheREK.Inparticular,Figure3hasKEKsprotectedaccordingto these requirements:DEK_1 would be appropriate for sensitive data,DEK_2 would notbe appropriate for sensitive data, K_1 is not considered a sensitive key, and K_2 is considered a sensitive key.

Theserequirementsinclude a capability for encryptingsensitive data received whilein thelocked state, which maybe considered a separate sub-category of sensitivedata.This capabilitymaybe met by akey transport scheme(RSA)by using a publickeyto encrypt the DEK while protecting the corresponding private key with a password-derived or biometric-unlocked KEK.

sensitive data asymmetricpair(theprivatekey of whichis protectedby a password-derived orbiometricunlocked KEK) and an asymmetric pairfor the received sensitive data tobe stored.In orderto store the sensitive data,the device-wide publickey and data privatekey are used to generate a shared secret,which canbe used as aKEKor a DEK.The data privatekey and shared secret are cleared after the data is encrypted and the data public key stored.Thus,nokey material is available in the locked state to decrypt the newly storeddata.Uponunlock,thedevice-wideprivatekeyisdecrypted andisusedwitheachdatapublickey to regeneratethesharedsecretanddecryptthestoreddata.Figure 4,below,illustratesthisscheme.

![Figure4:KeyAgreementSchemeforEncryptingReceivedSensitiveDataintheLockedState](figures/p0054_fig0.png)
*Figure4:KeyAgreementSchemeforEncryptingReceivedSensitiveDataintheLockedState*

#### FDP_ACF_EXT.1AccessControlforSystemServices

FDP_ACF_EXT.1.1

TheTSFshallprovide a mechanismtorestrictthe systemservicesthatare accessibletoan application.

ApplicationNote:Examplesofsystemservicestowhichthisrequirement applies include:

- ·Obtain data from camera and microphone input devices

- ·Obtain current devicelocation

- ·Retrieve credentialsfrom system-wide credentialstore

- ·Retrievecontactslist/addressbook


<a id="page-55"></a><!-- page:55 -->

#### FDP_ACF_EXT.1.2

- ·Retrieve storedpictures

- ·Retrieve textmessages

- ·Retrieveemails

- ·Retrievedeviceidentifierinformation

- ·Obtain networkaccess

The TSF shall provide an access control policy that prevents[selection: application,groups ofapplications]fromaccessing[selection:all,private]data stored byother[selection:application,groups ofapplications].Exceptionsmay onlybe explicitly authorized for such sharing by[selection:the user, the administrator,acommonapplicationdeveloper,noone].

Personal.Applications installed by the user default to being in the Personal application group unless otherwise designated by the administratorinfunction 43 of FMT_SMF.1.1.Applications installed by the administrator default to being designated by the administrator in function 43 of FMT_SMF.1.1. It is acceptable for the same application tohave multiple instances installed,each in different application groups.Private data is defined as data that is accessible only by the application that wrote it.Private data is distinguished from data that an application may,by design,write to shared storage areas.

If groups of applications is selected, FDP_ACF_EXT.2 must be included in the ST.

![](figures/p0055_fig0.png)

#### EvaluationActivitiesV

### FDP_ACF_EXT.1.1

TheevaluatorshallensuretheTSSlistsallsystemservicesavailableforusebyanapplication. TheevaluatorshallalsoensurethattheTSSdescribeshowapplicationsinterfacewiththese systemservices,andmeansbywhichthesesystemservices areprotectedbytheTSF.

TheTSSshall describewhichofthefollowingcategorieseachsystemservicefallsin:

- 1.Noapplicationsareallowedaccess

- 2.Privilegedapplicationsareallowedaccess

- 3.Applicationsareallowedaccessbyuserauthorization

- 4.Allapplicationsareallowedaccess

PrivilegedapplicationsincludeanyapplicationsdevelopedbytheTSFdeveloper.TheTSSshall describehowprivileges aregrantedtothird-party applications.Forbothtypes ofprivileged applications,theTSSshall describehow andwhen theprivilegesareverified and how theTSF preventsunprivilegedapplicationsfromaccessingthoseservices.

Foranyservicesforwhichtheusermaygrantaccess,theevaluatorshallensurethattheTSS identifieswhethertheuserispromptedforauthorizationwhentheapplicationisinstalled,or duringruntime.Theevaluatorshallensurethattheoperationaluserguidancecontains instructionsforrestrictingapplicationaccesstosystemservices.

Therearenoguidanceevaluationactivitiesforthiselement.

EvaluationActivityNote:Thefollowingtestsrequirethevendortoprovideaccesstoatest platformthatprovidestheevaluatorwithtoolsthataretypicallynotfoundonconsumerMobile Device products.

Theevaluatorshallwrite,orthedevelopershallprovide,applicationsforthepurposesofthe followingtests.

- ·Test32:Foreachsystemservicetowhichnoapplicationsareallowedaccess,theevaluator shallattempttoaccessthesystemservicewithatestapplicationandverifythatthe applicationisnotabletoaccess thatsystemservice.

- ·Test 33:For each system service to which only privileged applications are allowed access, theevaluatorshallattempttoaccessthesystemservicewithanunprivilegedapplication applicationcanaccesstheservice.

- ·Test34:Foreachsystemservicetowhichtheusermaygrantaccess,theevaluatorshall attempttoaccessthesystemservicewithatestapplication.Theevaluatorshallensurethat eitherthesystemblockssuchaccessesorpromptsforuser authorization.Thepromptfor userauthorizationmayoccuratruntimeoratinstallationtime,andshouldbeconsistent


<a id="page-56"></a><!-- page:56 -->

withthebehaviordescribedintheTSS.

- ·Test35:ForeachsystemservicelistedintheTSSthatisaccessiblebyallapplications,the evaluatorshalltestthatanapplicationcanaccessthatsystemservice.

### FDP_ACF_EXT.1.2

TheevaluatorshallexaminetheTSStoverifythatitdescribeswhichdatasharingispermitted betweenapplications,whichdatasharingisnotpermitted,andhowdisallowedsharingis prevented.Itispossibletoselectboth"applications"and"groups ofapplications",inwhich case theTSSisexpectedtodescribethedatasharingpoliciesthatwouldbeappliedineachcase.

Therearenoguidanceevaluationactivitiesforthiselement.

- ·Test36:Theevaluatorshallwrite,orthedevelopershallprovide,twoapplications,onethat savesdatacontainingauniquestringandtheother,whichattemptstoaccessthatdata.If groups ofapplications is selected,the applicationsshall beplaced into different groups.If applicationisselected,theevaluatorshallinstallthetwoapplications.Ifprivateisselected, theapplicationshallnotwritetoadesignatedsharedstoragearea.Theevaluatorshall

Iftheuserisselected,theevaluatorshallgrantaccessastheuserandverifythatthe secondapplicationisabletoaccessthestoreduniquestring.

Iftheadministratorisselected,theevaluatorshallgrantaccessastheadministratorand verify that thesecondapplicationis abletoaccessthestoreduniquestring.

Ifacommonapplicationdeveloperisselected,theevaluatorshallgrantaccesstoan, applicationwithacommonapplicationdevelopertothefirst,andverifythattheapplication is abletoaccess thestoreduniquestring.

### FDP_DAR_EXT.1ProtectedDataEncryption

> [!NOTE]
> FDP_DAR_EXT.1.1
> Encryptionshallcoverallprotecteddata.
> ApplicationNote:Protected data is all non-TSFdata,including alluser or enterprise data.Some or all of this data maybe considered sensitive data as well.
> ## FDP_DAR_EXT.1.2
> Encryption shall be performed using DEKs with AES in the [selection: XTS, CBC,GCM]mode withkey size[selection:128,256]bits.
> Application Note: IVs must be generated in accordance with FCS_IV_EXT.1.1.

### Evaluation Activities√

## FDP_DAR_EXT.1

TheevaluatorshallverifythattheTSSsectionoftheSTindicateswhichdataisprotectedbythe DARimplementationandwhatdataisconsideredTSFdata.Theevaluatorshallensurethatthis dataincludesallprotecteddata.

TheevaluatorshallreviewtheAGDguidancetodeterminethatthedescriptionofthe beyondconfigurationandprovidingtheauthenticationcredential.Theevaluatorshall also reviewtheAGDguidancetodeterminethattheconfigurationdoesnotrequiretheuserto identifyencryptiononaper-filebasis.

EvaluationActivityNote:Thefollowingtestrequiresthedevelopertoprovideaccesstoatest platformthatprovidestheevaluatorwithtoolsthataretypicallynotfoundonconsumerMobile Device products.

- ·Test37:TheevaluatorshallenableencryptionaccordingtotheAGDguidance.The evaluatorshallcreateuserdata(non-system)eitherbycreatingafileorbyusingan application.Theevaluatorshalluseatoolprovidedbythedevelopertoverifythatthisdata FIA_UAU_EXT.1.


<a id="page-57"></a><!-- page:57 -->

### FDP_DAR_EXT.2 Sensitive Data Encryption

FDP_DAR_EXT.2.1

FDP_DAR_EXT.2.2

FDP_DAR_EXT.2.3

FDP_DAR_EXT.2.4

TheTSF shall provide a mechanism for applications to markdata and keys as sensitive.

ApplicationNote:Data andkeys thathavebeenmarked assensitivewillbe subjecttocertainrestrictions(through otherrequirements)inboth thelocked andunlockedstatesoftheMobileDevice.Thismechanismallows anapplication to choose those data and keysunderits control tobe subject to those requirements.

s will default to the "sensitive" marking, requiring an explicit "non-sensitive" marking rather than an explicit"sensitive" marking.

The TSF shall use an asymmetrickey scheme to encrypt and store sensitive data received while the product is locked.

Application Note: Sensitive data is encrypted according to FDP_DAR_EXT.1.2. The asymmetrickey schememustbeperformed in accordancewith FCS_CKM.2/LOCKED.

Theintentofthisrequirementistoallow thedevicetoreceivesensitivedata whilelocked and to store thereceived data insuch a way as toprevent unauthorizedpartiesfromdecryptingitwhileinthelockedstate.Ifonlyasubset of sensitive data may be received in thelocked state,this subset must be described inthe TSS.

Keymaterialmustbeclearedwhennolongerneededaccordingto FCS_CKM_EXT.4. For keys (or key material used to derive those keys) protecting sensitive data received in thelocked state,"nolonger needed"includes"while in thelocked state."Forexample,in thefirstkey scheme,thisincludes theDEK protecting thereceived data as soon as the datais encrypted.Inthe second key scheme this includes theprivatekey forthe data asymmetric pair,the generated shared secret, and any generated DEKs. Of course,both schemes require that a privatekey of an asymmetric pair(theRSA privatekey and the device-wide privatekey,respectively)be cleared when transitioning to thelocked state.

the asymmetrickeys used for the protection of sensitive data according to [FCS_STG_EXT.2.1selection2].

ApplicationNote:Symmetrickeysused toencryptsensitivedatawhilethe TSF is in the unlocked state must be encrypted with (or chain to a KEK encrypted with) the REK and password-derived orbiometric-unlocked KEK.A stored privatekey of the asymmetrickey schemefor encrypting datain thelocked state must be encrypted with(or chain to a KEK encrypted with) the REK and password-derived or biometric-unlocked KEK.

TheTSFshalldecryptthesensitivedatathatwasreceivedwhileinthelocked stateupontransitioningtotheunlockedstateusingtheasymmetrickeyscheme andshallre-encryptthatsensitivedatausingthesymmetrickeyscheme.

![](figures/p0057_fig0.png)

### Evaluation Activities

## FDP_DAR_EXT.2.1 TSS

TheevaluatorshallverifythattheTSSincludesadescriptionofwhichdatastoredbytheTSF (suchasbynativeapplications)istreatedassensitive.Thisdatamayincludeallorsomeuseror enterprisedataandmustbespecificregardingthelevelofprotectionofemail,contacts, calendarappointments,messages,and documents.

TheevaluatorshallexaminetheTSStodeterminethatitdescribesthemechanismthatis provided for applications touse to mark data andkeys as sensitive.This description shall also data andkeys thatarenot(forinstance,tagging,segregation in a"special"areaof memory or container,etc.).

Therearenoguidanceevaluationactivitiesforthiselement.


<a id="page-58"></a><!-- page:58 -->

Theevaluatorshallenableencryptionofsensitivedataandrequireuser authentication accordingtotheAGDguidance.Theevaluatorshalltrytoaccessandcreatesensitivedata(as definedintheSTandeitherbycreatingafileorusinganapplicationtogeneratesensitivedata) inordertoverifythatnootheruserinteractionisrequired.

### FDP_DAR_EXT.2.2

TheevaluatorshallreviewtheTSSsectionoftheSTtodeterminethattheTSSincludesa descriptionoftheprocessofreceivingsensitivedatawhilethedeviceisinalockedstate.The evaluatorshallalsoverifythatthedescriptionindicatesifsensitivedatathatmaybereceivedin thelockedstateistreateddifferentlythansensitivedatathatcannotbereceivedinthelocked state.Thedescriptionshallincludethekeyschemeforencryptingandstoringthereceiveddata, whichmustinvolveanasymmetrickeyandmustpreventthesensitivedata-at-restfrombeing decryptedbywipingallkeymaterialusedtoderiveorencryptthedata(asdescribedinthe applicationnote).Theintroductiontothissectionprovidestwodifferentschemesthatmeetthe requirements,butothersolutionsmayaddressthisrequirement.

Therearenoguidanceevaluationactivitiesforthiselement.

TheevaluatorshallperformthetestsinFCS_CKM_EXT.4forallkeymaterialnolongerneeded whileinthelockedstateandshallensurethatkeysfortheasymmetricschemeareaddressedin thetestsperformedwhentransitioningtothelockedstate.

#### FDP_DAR_EXT.2.3

TheevaluatorshallverifythatthekeyhierarchysectionoftheTSSrequiredfor FCS_STG_EXT.2.1includes thesymmetricencryptionkeys(DEKs)used toencryptsensitive data.TheevaluatorshallensurethattheseDEKsareencryptedbyakeyencryptedwith(or chaintoaKEKencryptedwith)theREKandpassword-derivedorbiometric-unlockedKEK.

TheevaluatorshallverifythattheTSSsectionoftheSTthatdescribestheasymmetrickey schemeincludestheprotection of any privatekeys of the asymmetricpairs.Theevaluator shall ensurethatanyprivatekeysthatarenotwipedandarestoredbytheTSFarestoredencrypted byakeyencryptedwith(or chaintoaKEKencryptedwith)theREKandpassword-derived or biometric-unlockedKEK.

Theevaluatorshallalsoensurethatthedocumentationoftheproduct'sencryptionkey managementisdetailedenoughthat,afterreading,theproduct'skeymanagementhierarchyis clearandthatitmeetstherequirementstoensurethekeysareadequatelyprotected.The evaluatorshallensurethatthedocumentationincludesbothanessayandoneormorediagrams. Notethatthismayalsobedocumentedasseparateproprietaryevidenceratherthanbeing includedintheTSS.

Therearenoguidanceevaluationactivitiesforthiselement.

Therearenotestevaluationactivitiesforthiselement.

#### FDP_DAR_EXT.2.4

TheevaluatorshallverifythattheTSSsectionoftheSTthatdescribestheasymmetrickey schemeincludesadescriptionoftheactionstakenbytheTSFforthepurposesofDARupon transitioningtotheunlockedstate.Theseactionsshallminimallyincludedecryptingallreceived datausingtheasymmetrickeyschemeandre-encryptingwiththesymmetrickeyschemeused tostoredatawhilethedeviceisunlocked.

Therearenoguidanceevaluationactivitiesforthiselement.

Therearenotestevaluationactivitiesforthiselement.


<a id="page-59"></a><!-- page:59 -->

- ·provideaninterfacewhichallowsaVPNclienttoprotectallIPtrafficusing IPsec

- ·provideaVPNclientwhichcanprotectallIPtrafficusingIPsecasdefined inthePP-ModuleforVirtualPrivateNetwork(VPN)Clients,version 2.4

[selection:[assignment:trafficneededforcorrectfunctioningoftheTOE],no othertraffic],whentheVPNisenabled.

throughtheVPNconnectionand theVPNmustnot split-tunnel."IPtraffic needed forcorrectfunctioning of theTOE"comprises traffic that would prevent the TOE from proper operation if it was either blocked by or routed through the VPN.EnablingtheVPNmeansthattheVPNclienthasbeenactivatedbythe user.If theVPN tunnelgetsinterrupted,then no"Data Plane"traffic should be sentwithouttheVPNtunnelbeingre-establishedortheuserdisablingtheVPN client.

If no native IPsec client is validated or third-party VPN clients may also implementthe required Information Flow Control, the first option must be selected.In these cases, the TOE provides an API to third-party VPN clients that allowthemtoconfigure theTOE'snetworkstacktoperformtherequired Information Flow Control.

The ST author must select the second option if the TSF implements a nativeVPN client (IPsec is selected inFTP_ITC_EXT.1.1).Thus the TSF mustbe validated against the PP-Module for Virtual Private Network (VPN) Clients,version 2.4 and theSTauthormustalsoincludeFDP_IFC_EXT.1fromthePP-ModuleforVirtual Private Network(VPN) Clients,version 2.4.

It is optional for theVPN client to be configured to be always-on per FMT_SMF.1 Function 45.Always-on means the establishment of anIPsec trusted channel to allow any communication by theTSF.

![](figures/p0059_fig0.png)

### Evaluation Activities

#### FDP_IFC_EXT.1

TheevaluatorshallverifythattheTSSsectionoftheSTdescribestheroutingofIPtraffic throughprocessesontheTSFwhenaVPNclientisenabled.Theevaluatorshallensurethatthe descriptionindicateswhichtrafficdoesnotgo throughtheVPNandwhichtrafficdoes.The evaluatorshallverifythataconfigurationexistsforeachbasebandprotocolinwhichonlythe andperhapsHTTPSorDNStraffic)orneededforthecorrectfunctioningoftheTOEisnot encapsulatedbytheVPNprotocol(IPsec).TheevaluatorshallverifythattheTSSsection describesanydifferencesintheroutingofIPtrafficwhenusinganysupportedbaseband protocols (e.g.Wi-Fi or, LTE).

Theevaluatorshall verifythat one(ormore)ofthefollowing optionsis addressedbythe documentation:

- ·ThedescriptionaboveindicatesthatifaVPNclientisenabled,allconfigurationsrouteall DataPlanetrafficthroughthetunnelinterfaceestablishedbytheVPNclient.

- ·TheAPIdocumentationincludesasecurityfunctionthatallowsaVPNclienttospecifythis routing.

- ·TheAGDguidancedescribeshowtheuseroradministratorcanconfiguretheTSFtomeet thisrequirement.

- ·Test38:IftheSTauthoridentifiesanydifferencesintheroutingbetweenWi-Fiandcellular protocols,theevaluatorshallrepeatthistestwithabasestationimplementingoneofthe identifiedcellularprotocols.

Step1:TheevaluatorshallenableaWi-FiconfigurationasdescribedintheAGDguidance (as requiredbyFTP_ITC_EXT.1).Theevaluatorshalluseapacketsniffingtoolbetweenthe wirelessaccesspointandanInternet-connectednetwork.Theevaluatorshallturnonthe sniffingtool andperformactionswiththedevicesuchasnavigatingtowebsites,using providedapplications,andaccessingotherInternetresources.Theevaluatorshallverify thatthesniffingtool capturesthetrafficgeneratedbytheseactions,turnoffthesniffing tool,andsavethesessiondata.

Step 2:The evaluator shall configure an IPsecVPN client that supports the routing specifiedinthisrequirement,andifnecessary,configurethedevicetoperformtherouting specifiedas describedin theAGDguidance.Theevaluatorshallensurethetest network is capableofsendinganytrafficidentifiedasexceptions.Theevaluatorshallturnonthe sniffingtool,establishtheVPNconnection,andperformthesameactionswiththedeviceas performedinthefirststep,aswellasensuringthatallexceptiontrafficisgenerated.The evaluatorshallverifythatthesniffingtoolcapturestrafficgeneratedbytheseactions,turn offthesniffingtool,andsavethesessiondata.


<a id="page-60"></a><!-- page:60 -->

Step3:Theevaluatorshallexaminethetrafficfrombothsteponeandsteptwotoverify thatallDataPlanetrafficisencapsulatedbyIPsec,modulotheexceptionsidentifiedinthe SFR(ifapplicable).ForeachexceptionlistedintheSFR,theevaluatorshallverifythatthat trafficisallowedoutsideoftheVPNtunnel.TheevaluatorshallexaminetheSecurity ParameterIndex(SPl)valuepresentintheencapsulatedpacketscapturedinSteptwofrom theTOEtotheGatewayandshallverifythisvalueisthesameforallactionsusedto generatetrafficthroughtheVPN.NotethatitisexpectedthattheSPIvalueforpackets fromtheGatewaytotheTOEisdifferentthantheSPIvalueforpacketsfromtheTOEtothe Gateway.TheevaluatorshallbeawarethatIPtrafficonthecellularbasebandoutsideof theIPsectunnelmaybeemanatingfromthebasebandprocessorandshallverifywiththe

Step4:(Conditional:IfICMPisnotlistedaspartoftheIPtrafficneededforthecorrect functioningoftheTOE)TheevaluatorshallperformanICMPechofromtheTOEtotheIP addressofanotherdeviceonthelocalwirelessnetworkandshallverifythatnopacketsare sentusingthesniffingtool.TheevaluatorshallattempttosendpacketstotheTOEoutside theVPNtunnel(i.e.notthroughtheVPNgateway),includingfromthelocalwireless network,andshallverifythattheTOEdiscardsthem.

## FDP_STG_EXT.1UserDataStorage

FDP_STG_EXT.1.1

TheTSFshallprovideprotectedstoragefortheTrustAnchorDatabase.

### Evaluation Activities

#### FDP_STG_EXT.1

TheevaluatorshallensuretheTSSdescribestheTrustAnchorDatabaseimplementedthat containcertificatesusedtomeettherequirementsofthisPP.Thisdescriptionshallcontain informationpertainingtohowcertificatesareloadedintothestore,andhowthestoreis protectedfromunauthorizedaccess(forexample,UNIXpermissions)inaccordancewiththe permissions established in FMT_SMF.1 and FMT_MOF_EXT.1.1.

Therearenoguidanceevaluationactivitiesforthiscomponent.

Therearenotestevaluationactivitiesforthiscomponent.

FDP_UPC_EXT.1.1/APPS

The TSF shall provide a means for non-TSF applications executing on the TOE to use [

- ·Mutuallyauthenticated TLSasdefinedintheFunctionalPackagefor TransportLayer Security (TLS),version 1.1,

- ·HTTPS,

#### and[selection:

- ·mutually authenticatedDTLSasdefinedintheFunctionalPackagefor TransportLayerSecurity(TLS),version1.1

- ·IPsecasdefinedinthePP-ModuleforVirtualPrivateNetwork(VPN) Clients, version 2.4

- ·nootherprotocol

1]toprovideaprotectedcommunicationchannelbetweenthenon-TSF application and another IT product that is logically distinct from other communication channels,provides assuredidentification ofitsendpoints, protects channel datafrom disclosure,and detectsmodification of the channel data.

ApplicationNote:Theintentofthisrequirementisthatoneoftheselected protocols is available for useby user applications running on the device for use inconnectingtodistant-endservicesthatarenotnecessarilypartofthe enterprise infrastructure.It should be noted that the FTP_ITC_EXT.1 requires that all TSF communicationsbe protected using the protocols indicated in that requirement,so theprotocolsrequiredbythis componentride"on top of"those listed in FTP_ITC_EXT.1.


<a id="page-61"></a><!-- page:61 -->

It should also be noted that some applications are part of the TSF,and FTP_ITC_EXT.1 requires that TSF applications be protected by at least one of theprotocols infirst selectioninFTP_ITC_EXT.1.It isnotrequired tohave two differentimplementations of a protocol, or two different protocols,to satisfy both this requirement (for non-TSF apps) and FTP_ITC_EXT.1 (for TSF apps), as long as the services specified areprovided.

TheST authormustlistwhichtrustedchannelprotocolsareimplementedby the Mobile Device for use by non-TSF apps.

The TSF must be validated against requirements from the Functional Package for Transport Layer Security (TLS), version 1.1, with the following selections made:

- ·FCS_TLS_EXT.1:

- o TLS is selected

- oClient is selected

- ·FCS_TLSC_EXT.1.1:

- oThe cipher suites selected must correspond with the algorithms and hash functions allowed in FCS_COP.1.

- oMutualauthenticationmustbeselected

- ·FCS_TLSC_EXT.1.3

- oWithno exceptions is selected.

IfmutuallyauthenticatedDTLSasdefinedintheFunctionalPackagefor Transport Layer Security (TLS), version 1.1 is selected, the TSF must be Security(TLS),version 1.1,with thefollowing selections made:

- ·FCS_TLS_EXT.1:

- oDTLS is selected

- oClientis selected

- ·FCS_DTLSC_EXT.1.1:

- oThe cipher suites selected must correspond with the algorithms and hash functions allowed in FCS_COP.1.

- oMutualauthenticationmustbeselected

- ·FCSDTLSCEXT.1.3

- oWith no exceptions is selected.

If theST authorselectsIPsecasdefinedinthePP-ModuleforVirtualPrivate Network(VPN)Clients,version 2.4,theTSFmustbevalidated againstthePPModuleforVirtualPrivateNetwork(VPN)Clients.

FDP_UPC_EXT.1.2/APPS

The TSF shall permit thenon-TSF applications to initiate communicationvia the trusted channel.

![](figures/p0061_fig0.png)

#### Evaluation Activities √

#### FDPUPCEXT.1/APPS

TheevaluatorshallverifythattheAPIdocumentationprovidedaccordingtoSection5.2.2Class ADV:Developmentincludesthesecurityfunctions(protectionchannel)describedinthese requirements,andverifythattheAPIsimplementedtosupportthisrequirementincludethe appropriatesettings/parameterssothattheapplicationcanbothprovideandobtainthe informationneededtoassuremutualidentificationoftheendpointsofthecommunicationas requiredbythiscomponent.

TheevaluatorshallexaminetheTSStodeterminethatitdescribesthatallprotocolslistedinthe TSSarespecifiedandincludedintherequirementsintheST.

Theevaluatorshallconfirmthattheoperationalguidancecontainsinstructionsnecessaryfor configuring theprotocolsselectedforusebythe applications.

EvaluationActivityNote:Thefollowingtestrequiresthedevelopertoprovideaccesstoatest platformthatprovidestheevaluatorwithtoolsthataretypicallynotfoundonconsumerMobile


<a id="page-62"></a><!-- page:62 -->

Deviceproducts.

Theevaluatorshallwrite,orthedevelopershallprovideaccessto,anapplicationthatrequests protectedchannelservicesbytheTSF.Theevaluatorshallverifythattheresultsfromthe protectedchannelmatchtheexpectedresultsaccordingtotheAPIdocumentation.This applicationmaybeusedtoassistinverifyingtheprotectedchannelEvaluationActivitiesforthe protocolrequirements.Theevaluatorshallalsoperformthefollowingtests:

- ·Test39:Theevaluatorsshallensurethattheapplicationisabletoinitiatecommunications withanexternalITentityusingeachprotocolspecifiedintherequirement,settingupthe connectionsasdescribedintheoperationalguidanceandensuringthatcommunicationis successful.

- ·Test40:Theevaluatorshallensure,foreachcommunicationchannelwithanauthorizedIT entity,thechanneldataarenotsentinplaintext.

### 5.1.6 Class:ldentification and Authentication (FlA)

## FIA_AFL_EXT.1AuthenticationFailureHandling

FIA_AFL_EXT.1.1

FIA_AFL_EXT.1.2

TheTSFshallconsiderpasswordand[selection:biometricinaccordancewith theBiometricEnrollmentandVerification,version1.1,hybrid,noother mechanism]as criticalauthenticationmechanisms.

Application Note:A critical authentication mechanism is one in which countermeasuresaretriggered(i.e.wipeofthedevice)whenthemaximum number of unsuccessful authentication attempts is exceeded,rendering the otherfactorsunavailable.

If noadditional authenticationmechanisms areselected inFIA_UAU.5.1,thenno selected inFIA_UAU.5.1,then it must onlybe selected inFIA_AFL_EXT.1.1 if surpassing the authenticationfailure threshold forbiometricdata causes a countermeasuretobetriggeredregardlessof thefailurestatus oftheother authentication mechanisms.

If the TOE implements multiple Authentication Factorinterfaces(for example,a DAR decryption interface, a lock screen interface, an auxiliary boot mode interface), this component applies to all available interfaces. For example,a password is a critical authentication mechanism regardless of if it is being entered at theDAR decryptioninterface or at alock screen interface.

The TSFshall detectwhen a configurablepositiveinteger within[assignment: rangeofacceptablevaluesforeachauthenticationmechanism]of[selection: unique,non-unique」unsuccessful authentication attemptsoccurrelated tolast successfulauthenticationforeach authenticationmechanism.

ApplicationNote:Thepositiveintegers is configured according to FMT_SMF.1.1 function 2.

An unique authentication attempt is defined as any attempt to verify a password orbiometricsample,inwhichtheinputis differentfromaprevious attempt. "unique"mustbeselectediftheauthenticationsystemincrementsthecounter onlyforuniqueunsuccessfulauthenticationattempts.Forexample,ifthesame incorrectpasswordisattemptedtwicetheauthenticationsystemincrementsthe counter once."non-unique"mustbe selectedif the authentication system incrementsthecounterforeachunsuccessfulauthenticationattempt,regardless of if the input is unique.For example,if the same incorrect password is attemptedtwicetheauthenticationsystemincrementsthecountertwice.

If hybrid authentication (i.e.a combination of biometric and pin/password) is even if both the biometric and pin/password were incorrect.

If the TOE supports multiple authentication mechanisms per FIA_UAU.5.1,this component applies to all authentication mechanisms.It is acceptable for each authenticationmechanismtoutilizeanindependentcounterorformultiple authentication mechanisms toutilize a shared counter.The interactionbetween theauthenticationfactorsinregardstothe authenticationcountermustbein accordancewithFIA_UAU.5.2.

If theTOEimplementsmultipleAuthenticationFactorinterfaces(forexample,a DARdecryptioninterface,alockscreeninterface,anauxiliarybootmode interface), this component applies to all available interfaces. However, it is acceptableforeachAuthenticationFactorinterfacetobeconfigurablewitha differentnumberofunsuccessfulauthenticationattempts.


<a id="page-63"></a><!-- page:63 -->

#### FIA_AFL_EXT.1.3

FIA_AFL_EXT.1.4

FIA_AFL_EXT.1.5

TheTSF shall maintain the number ofunsuccessful authentication attempts that haveoccurred uponpoweroff.

ApplicationNote:TheTOEmayimplementanAuthenticationFactorinterface thatprecedesanotherAuthenticationFactorinterfaceinthebootsequence(for example,avolumeDARdecryptioninterfacewhichprecedes thelockscreen interface)beforetheusercanaccessthedevice.Inthissituation,becausethe usermust successfully authenticate to the first interface to access the second, the number of unsuccessful authentication attempts need not be maintained for the second interface.

Whenthe defined number of unsuccessful authentication attemptshas exceeded the maximum allowed for a given authentication mechanism, all future authenticationattemptswillbelimitedtootheravailableauthentication mechanisms,unless the given mechanism is designated as a critical authenticationmechanism.

ApplicationNote:InaccordancewithFIA_AFL_EXT.1.3,thisrequirementalso applies after the TOE is powered off and powered back on.

Whenthedefinednumberofunsuccessfulauthenticationattemptsforthelast available authenticationmechanism or single critical authentication mechanism hasbeensurpassed,theTSFshallperform awipeof allprotecteddata.

Protecteddataisallnon-TSFdata,includingalluserorenterprisedata.Some or allofthisdatamaybeconsideredsensitivedataaswell.

If the TOE implements multiple Authentication Factor interfaces (for example, a DARdecryptioninterface,alockscreeninterface,anauxiliarybootmode interface), this component applies to all available interfaces.

FIA_AFL_EXT.1.6 TheTSFshallincrementthenumberofunsuccessfulauthenticationattempts prior to notifying the user that the authentication was unsuccessful.

ApplicationNote:Thisrequirementis toensure that if power iscut to the device directly after an authentication attempt,the counter will be incremented to reflect that attempt.

![](figures/p0063_fig0.png)

### Evaluation Activities

#### FIA_AFL_EXT.1

TheevaluatorshallensurethattheTSSdescribesthatavaluecorrespondingtothenumberof unsuccessfulauthenticationattemptssincethelastsuccessfulauthenticationiskeptforeach AuthenticationFactorinterface.Theevaluatorshallensurethatthisdescriptionalsoincludesif andhowthisvalueismaintainedwhentheToElosespower,eitherthroughagracefulpowered offoranungracefullossofpower.Theevaluatorshallensurethatifthevalueisnotmaintained, theinterfaceis afteranotherinterfaceinthebootsequenceforwhichthevalueismaintained.

IftheToEsupportsmultipleauthenticationmechanisms,theevaluatorshallensurethatthis descriptionalsoincludeshowtheunsuccessfulauthenticationattemptsforeachmechanism selectedinFIA_UAU.5.1ishandled.TheevaluatorshallverifythattheTSSdescribesifeach authenticationmechanismutilizesitsowncounterorifmultipleauthenticationmechanisms utilizeasharedcounter.Ifmultipleauthenticationmechanismsutilizeasharedcounter,the evaluatorshallverifythattheTSSdescribesthisinteraction.

TheevaluatorshallconfirmthattheTSSdescribeshowtheprocessusedtodetermineifthe authenticationattemptwassuccessful.Theevaluatorshallensurethatthecounterwouldbe updatedevenifpowertothedeviceiscutimmediatelyfollowingnotifyingtheTOEuserifthe authenticationattemptwassuccessfulornot.

TheevaluatorshallverifythattheAGDguidancedescribeshowtheadministratorconfiguresthe maximumnumberofuniqueunsuccessfulauthenticationattempts.

- ·Test41:Theevaluatorshallconfigurethedevicewithallauthenticationmechanisms selectedinFIA_UAU.5.1.Theevaluatorshallperformthefollowingtestsforeachavailable authenticationinterface:

Test1a:TheevaluatorshallconfiguretheTOE,accordingtotheAGDguidance,with a lockedstateandenterincorrectpasswordsuntilthewipeoccurs.Theevaluatorshallverify thatthenumberofpasswordentriescorrespondstotheconfiguredmaximumandthatthe wipeisimplemented.


<a id="page-64"></a><!-- page:64 -->

Test1b:[conditional]IftheTOEsupportsmultipleauthenticationmechanismstheprevious thecriticalauthenticationmechanismswillcausethedevicetowipeandthatwhenthe maximumnumberofunsuccessfulauthenticationattemptsforanon-criticalauthentication mechanismisexceeded,thedevicelimitsauthenticationattemptstootheravailable authenticationmechanisms.Ifmultipleauthenticationmechanismsutilizeasharedcounter, thentheevaluatorshallverifythatthemaximumnumberofunsuccessfulauthentication attemptscanbereachedbyusingeachindividualauthenticationmechanismanda combinationofallauthenticationmechanismsthatsharethecounter.

- ·Test42:Theevaluatorshallrepeattestone,butshallpoweroff(byremovingthebattery,if thatthetotalnumberofunsuccessfulauthenticationattemptsforeachauthentication mechanismcorrespondstotheconfiguredmaximumandthatthecriticalauthentication mechanismscausethedevicetowipe.Alternatively,ifthenumberofauthenticationfailures isnotmaintainedfortheinterfaceundertest,theevaluatorshallverifythatuponbooting theToEbetweenunsuccessfulauthenticationattemptsanotherauthenticationfactor interfaceispresentedbeforetheinterfaceundertest.

### FIA_PMG_EXT.1 Password Management

FIA_PMG_EXT.1.1

TheTSFshallsupportthefollowingforthePasswordAuthenticationFactor:

- 1.Passwords shall be able tobe composed of any combination of[selection: characters]],numbers,and specialcharacters:[selection:"!","@","#", "$","%", "^", "&", "*", "(",")",[assignment: other characters] ];

- 2.Passwordlengthup to[assignment:aninteger greaterthan orequalto14] charactersshallbesupported.

ApplicationNote:Whilesome corporatepoliciesrequirepasswords of14 characters orbetter,the use of a REKforDAR protection and key storage protection and the anti-hammer requirement(FIA_TRT_EXT.1) addresses the threat of attackers with physical access using much smaller and less complex passwords.

Latinlettersoranotherassignedcharactersetcontainingatleast52characters. Theassignedcharactersetmustbewelldefined:eitheraccordingtoan internationalencodingstandard(suchasUnicode)ordefinedintheassignment by theSTauthor.TheSTauthor alsoselectsthespecialcharactersthatare s supportedusingtheassignment.

![](figures/p0064_fig0.png)

### Evaluation ActivitiesV

### FIA_PMG_EXT.1

TherearenoTSSevaluationactivitiesforthiscomponent.

Theevaluatorshallexaminetheoperationalguidancetodeterminethatitprovidesguidanceto securityadministratorsonthecompositionofstrongpasswords,andthatitprovidesinstructions onsettingtheminimumpasswordlength.Theevaluatorshallalsoperformthefollowingtests. Notethatoneormoreofthesetestscanbeperformedwithasingletestcase.

- ·Test43:Theevaluatorshallcomposepasswordsthateithermeettherequirements,orfail tomeettherequirements,insomeway.Foreachpassword,theevaluatorshallverifythat theTOEsupportsthepassword.Whiletheevaluatorisnotrequired(norisitfeasible)to testallpossiblecompositionsofpasswords,theevaluatorshallensurethatallcharacters, rulecharacteristics,andaminimumlengthlistedintherequirementaresupported,and justifythesubsetofthosecharacterschosenfortesting.


<a id="page-65"></a><!-- page:65 -->

TheTSFshalllimitautomateduserauthenticationattemptsby[selection: preventingauthenticationviaanexternalport,enforcingadelaybetween incorrectauthenticationattempts]forallauthenticationmechanismsselectedin FIA_UAU.5.1.Theminimumdelayshallbesuch that nomorethan10attempts canbeattemptedper5o0milliseconds.

ApplicationNote:The authentication throttling applies to all authentication mechanismsselected inFIA_UAU.5.1.Theuser authentication attemptsin this requirementareattemptstoguesstheAuthenticationFactor.Thedevelopercan implement the timing of the delays in therequirements using unequal or equal timingofdelays.Theminimumdelayspecifiedinthisrequirementprovides defenseagainstbruteforcing.

![](figures/p0065_fig0.png)

#### Evaluation ActivitiesV

### FIA_TRT_EXT.1

TheevaluatorshallverifythattheTSSdescribesthemethodbywhichauthenticationattempts arenotabletobeautomated.TheevaluatorshallensurethattheTSSdescribeseitherhowthe TSFdisablesauthenticationviaexternalinterfaces(otherthantheordinaryuserinterface)or howauthenticationattemptsaredelayedinordertoslowautomatedentryandshallensurethat thisdelaytotalsatleast5o0millisecondsover10attemptsforallauthenticationmechanisms selectedinFIA_UAU.5.1.

Therearenoguidanceevaluationactivitiesforthiscomponent.

Therearenotestevaluationactivitiesforthiscomponent.

#### FIA_UAU.5MultipleAuthenticationMechanisms

FIA_UAU.5.1

FIA_UAU.5.2

TheTSFshallprovidepasswordand[selection:biometricinaccordance withtheBiometricEnrollmentandVerification,version1.1,hybrid,no othermechanism]tosupportuserauthentication.

ApplicationNote:TheTSFmustsupport aPasswordAuthenticationFactor and may optionallyimplement a BAF.A hybrid authenticationfactoris where a user hastosubmitacombinationofPIN/passwordandbiometricsamplewhereboth havetopass and ifeitherfailstheuserisnotmadeawareofwhichfactorfailed.

If biometric in accordance with the Biometric Enrollment and Verification, version1.1orhybridisselected,thentheTSFmustbevalidatedagainst requirements from the Biometric Enrollment and Verification, version 1.1.

Ifhybridisselected,biometricinaccordancewiththeBiometricEnrollmentand Verification,version1.1doesnotneedtobeselected,butshouldbeselected if thebiometric authentication canbeused independent of thehybrid authentication,i.e.withouthavingtoenteraPIN/password.

The Password Authentication Factor is configured according to FIA_PMG_EXT.1.

The TSF shall authenticate any user's claimed identity according to the [assignment:rulesdescribinghoweachauthenticationmechanismselectedin FIA_UAU.5.1providesauthentication].

ApplicationNote:Rules regarding how the authentication factors interact in termsofunsuccessfulauthenticationarecoveredinFIA_AFL_EXT.1.

![](figures/p0065_fig1.png)

### Evaluation Activities

#### FIA_UAU.5

TheevaluatorshallensurethattheTSSdescribeseachmechanismprovidedtosupportuser authenticationandtherulesdescribinghowtheauthenticationmechanismsprovide authentication.

Specifically,forallauthenticationmechanismsspecifiedinFIA_UAU.5.1,theevaluatorshall ensurethattheTSSdescribestherulesastohoweachauthenticationmechanismisused. Examplerulesarehowtheauthenticationmechanismauthenticatestheuser(i.e.howdoesthe


<a id="page-66"></a><!-- page:66 -->

TSFverifythatthecorrectpasswordorbiometricsamplewasentered),theresultofasuccessful authentication(i.e.istheuserinputusedtoderiveorunlockakey)andwhichauthentication mechanismcanbeusedatwhichauthenticationfactorinterfaces(i.e.iftherearetimes,for example,afterareboot,thatonlyspecificauthenticationmechanismscanbeused).Ifmultiple BAFs areclaimed inFIA_MBV_EXT.1.1in theBiometricEnrollment andVerification,version1.1, theinteractionbetweentheBAFsmustbedescribed.Forexample,whetherthemultipleBAFs canbeenabledatthesametime.

Theevaluatorshallverifythatconfigurationguidanceforeachauthenticationmechanismis addressedin theAGDguidance.

- ·Test44:ForeachauthenticationmechanismselectedinFIA_UAU.5.1,theevaluatorshall enablethatmechanismandverifythatitcanbeusedtoauthenticatetheuseratthe specifiedauthenticationfactorinterfaces.

- ·Test45:Foreachauthenticationmechanismrule,theevaluatorshallensurethatthe authenticationmechanismsbehaveaccordingly.

### FIA_UAU.6/CREDENTIALRe-Authenticating(CredentialChange)

FIA_UAU.6.1/CREDENTIAL

TheTSFshallre-authenticatetheuserviathePasswordAuthentication Factorundertheconditions[attemptedchangetoanysupportedauthentication mechanisms].

ApplicationNote:Thepasswordauthenticationfactormustbeenteredbefore either thepassword or biometric authentication factor,if selected in FIA_UAU.5.1,canbe changed.

#### EvaluationActivitiesV

#### FIA_UAU.6.1/CREDENTIAL

TherearenoTSSevaluationactivitiesforthiselement.

Therearenoguidanceevaluationactivitiesforthiselement.

- ·Test46:TheevaluatorshallconfiguretheTSFtousethePasswordAuthenticationFactor accordingtotheAGDguidance.TheevaluatorshallchangePasswordAuthenticationFactor accordingtotheAGDguidanceandverifythattheTSFrequirestheentryofthePassword AuthenticationFactorbeforeallowingthefactortobechanged.

- ·Test47:[conditional]IfbiometricinaccordancewiththeBiometricEnrollmentand Verification,version1.1is selected inFIA_UAU.5.1,foreachBAFclaimed in FIA_MBV_EXT.1.1intheBiometricEnrollmentandVerification,version1.1theevaluator shallconfiguretheTSFtousetheBAF,whichincludesconfiguring thePassword AuthenticationFactorbeforeallowingtheBAFtobechanged.

- ·Test48:[conditional]IfhybridisselectedinFIA_UAU.5.1,theevaluatorshallconfigurethe TSFtousetheBAFandPINorpassword,whichincludesconfiguringthePassword PasswordAuthenticationFactorbeforeallowingthefactortobechanged.

## FIA_UAU.6/LOCKEDRe-Authenticating(TSFLock)

FIA_UAU.6.1/LOCKED

TheTSFshallre-authenticatetheuserviaanauthenticationfactordefined inFIA_UAU.5.1undertheconditionsTSF-initiatedlock,user-initiatedlock, [assignment:other conditions].

thepassword(ataminimum),biometricauthenticationorhybridauthentication mechanismscanbeused tounlockthedevice.TSF-initiatedanduser-initiated locking is described in FTA_SSL_EXT.1.

![](figures/p0066_fig0.png)

#### EvaluationActivities


<a id="page-67"></a><!-- page:67 -->

#### FIAUAU.6.1/LOCKED

TherearenoTSSevaluationactivitiesforthiselement.

Therearenoguidanceevaluationactivitiesforthiselement.

- ·Test49:TheevaluatorshallconfiguretheTSFtotransitiontothelockedstateafteratime ofinactivity(FMT_SMF.1)accordingtotheAGDguidance.Theevaluatorshallwaituntilthe TSFlocksandthenverifythattheTSFrequirestheentryofthePasswordAuthentication Factorbeforetransitioningtotheunlockedstate.

- ·Test50:[conditional]IfbiometricinaccordancewiththeBiometricEnrollmentand Verification,version 1.1 is selected inFIA_UAU.5.1,foreachBAFclaimed in FIA_MBV_EXT.1.1intheBiometricEnrollmentandVerification,version1.1theevaluator shallrepeatTest1verifyingthattheTSFrequirestheentryoftheBAFbeforetransitioning to the unlocked state.

- ·Test51:[conditional]If hybridis selected inFIA_UAU.5.1,theevaluatorshallrepeat Test 1 verifyingthattheTSFrequirestheentryoftheBAFandPIN/passwordbeforetransitioning to the unlocked state.

- Test53:[conditional]IfbiometricinaccordancewiththeBiometricEnrollmentand Verification,version1.1is selectedinFIA_UAU.5.1,foreachBAFclaimed in FIA_MBV_EXT.1.1intheBiometricEnrollmentandVerification,version1.1theevaluator shallrepeatTest52verifyingthattheTSFrequirestheentryoftheBAFbefore transitioningtotheunlockedstate.

- ·Test52:Theevaluatorshallconfigureuser-initiatedlockingaccordingtotheAGDguidance. TheevaluatorshalllocktheTSFand thenverifythattheTSFrequirestheentryofthe PasswordAuthenticationFactorbeforetransitioningtotheunlockedstate.

- ·Test54:[conditional]IfhybridisselectedinFIA_UAU.5.1,theevaluator shall repeatTest 52verifyingthattheTSFrequirestheentryoftheBAFandPIN/passwordbefore transitioningtotheunlockedstate.

#### FIA_UAU.7ProtectedAuthenticationFeedback

FIA_UAU.7.1

TheTSFshallprovideonly[obscuredfeedbacktothedevice'sdisplay]tothe user while the authentication is in progress.

ApplicationNote:Thisappliestoallauthenticationmethodsspecifiedin FIA_UAU.5.1.The TSFmaybriefly(1 second orless)displayeach character or password must be obscured by default.

If biometric in accordance with the Biometric Enrollment and Verification, version 1.1 is selected in FIA_UAU.5.1, the TSF must not display sensitive information regarding anyBAF that could aid an adversary in identifying or spoofing the respective biometric characteristics of a givenhuman user.While it is truethatbiometric samples,bythemselves,are notsecret,the analysis performedbytherespectivebiometricalgorithms,aswellasoutputdatafrom thesebiometricalgorithms,is consideredsensitiveandmustbekeptsecret. Whereapplicable,theTSFmustnotrevealormakepublicthereasonsfor authenticationfailure.

![](figures/p0067_fig0.png)

#### Evaluation Activities

#### FIA_UAU.7

TheevaluatorshallensurethattheTSSdescribesthemeansofobscuringtheauthentication entry,forallauthenticationmethodsspecifiedinFIA_UAU.5.1.

TheevaluatorshallverifythatanyconfigurationofthisrequirementisaddressedintheAGD guidanceandthatthepasswordisobscuredbydefault.

- ·Test55:Theevaluatorshallenterpasswordsonthedevice,includingatleastthePassword AuthenticationFactoratlockscreen,andverifythatthepasswordisnotdisplayedonthe device.

- ·Test56:[conditional]IfbiometricinaccordancewiththeBiometricEnrollmentand Verification,version1.1isselectedinFIA_UAU.5.1,foreachBAFclaimedin FIA_MBV_EXT.1.1intheBiometricEnrollmentandVerification,version1.1theevaluator


<a id="page-68"></a><!-- page:68 -->

algorithmsareperformed，theevaluatorshallverifythatsensitiveimages,audio,orother informationidentifyingtheuserarekeptsecretandarenotrevealedtotheuser. Additionally,theevaluatorshallproduceabiometricsamplethatfailstoauthenticateand arenotrevealedtotheuser.ItisacceptablefortheBAFtostatethatitwasunableto physicallyreadthebiometricsample,forexample,ifthesensorisuncleanorthebiometric samplewasremovedtooquickly.However,specificsregardingwhy thepresented biometric samplefailedauthenticationshallnotberevealedtotheuser.

## FIA_UAU_EXT.1AuthenticationforCryptographicOperation

FIA_UAU_EXT.1.1

TheTSFshallrequiretheusertopresentthePasswordAuthenticationFactor prior to decryption of protected data and encrypted DEKs,KEKs and [selection: keys] at startup.

ApplicationNote:Theintentofthisrequirementistopreventdecryptionof protected databeforetheuserhasauthorized tothedeviceusing thePassword Authentication Factor.The Password Authentication Factor is also required in order derive thekey used to decrypt sensitive data,which includes softwarebased securekeystorage.

![](figures/p0068_fig0.png)

### Evaluation Activities √

#### FIA_UAU_EXT.1

TheevaluatorshallverifythattheTSSsectionoftheSTdescribestheprocessfordecrypting protecteddataandkeys.Theevaluatorshallensurethatthisprocessrequirestheusertoentera PasswordAuthenticationFactorand,inaccordancewithFCS_CKM_EXT.3,derivesaKEK,which isusedtoprotectthesoftware-basedsecurekeystorageand(optionally)DEKsforsensitive data,inaccordancewithFCS_STG_EXT.2.

Therearenoguidanceevaluationactivitiesforthiscomponent.

EvaluationActivityNote:Thefollowingtestrequirethedevelopertoprovideaccesstoatest platformthatprovidestheevaluatorwithtoolsthataretypicallynotfoundonconsumerMobile Deviceproducts.

- ·Test57:Theevaluatorshallenableencryptionofprotecteddataandrequireuser authenticationaccordingtotheAGDguidance.Theevaluatorshallwrite,orthedeveloper shallprovideaccessto,anapplicationthatincludesauniquestringtreatedasprotected data.

Theevaluatorshallrebootthedevice,useatoolprovidedbydevelopertosearchforthe uniquestringwithintheapplicationdata,andverifythattheuniquestringcannotbefound. TheevaluatorshallenterthePasswordAuthenticationFactortoaccessfulldevice applicationdata,andverifythattheuniquestringcanbefound.

- ·Test58:[conditional]TheevaluatorshallrequireuserauthenticationaccordingtotheAGD guidance. The evaluator shall store a key in the software-based secure key storage.

Theevaluatorshalllockthedevice,useatoolprovidedbydevelopertoaccessthekey withinthestoreddata,andverifythatthekeycannotberetrievedoraccessed.The evaluatorshallenterthePasswordAuthenticationFactortoaccessfulldevicefunctionality, useatoolprovidedbydevelopertoaccessthekey,andverifythatthekeycanberetrieved or accessed.

- ·Test59:[conditional]Theevaluatorshallenableencryptionofsensitivedataandrequire userauthenticationaccordingtotheAGDguidance.Theevaluatorshallwrite,orthe developer shall provide access to,an application that includesa unique string treated as sensitivedata.

Theevaluatorshalllockthedevice,useatoolprovidedbydevelopertoattempttoaccess theuniquestringwithintheapplicationdata,andverifythattheuniquestringcannotbe found.TheevaluatorshallenterthePasswordAuthenticationFactortoaccessfulldevice functionality,useatoolprovidedbydevelopertoaccesstheuniquestringwithinthe


<a id="page-69"></a><!-- page:69 -->

### FIA_UAU_EXT.2TimingofAuthentication

FIA_UAU_EXT.2.1

FIA_UAU_EXT.2.2

TheTSFshallallow[selection:[assignment:listofactions],noactions]on behalf of the user tobe performed before the user is authenticated.

TheTSFshallrequire each usertobe successfully authenticatedbefore allowing any other TSF-mediated actions onbehalf of that user.

ApplicationNote:The securityrelevant actions allowedby unauthorized users inlockedstatemustbelisted.Ataminimumtheactionsthatcorrespondtothe functionsavailabletotheuserinFMT_SMF.1andare allowedbyunauthorized users in locked state should be listed.For example,if the user can enable/disable thecameraperfunction5ofFMT_SMF.1andunauthorizeduserscantake a picture when the device is in locked state,this action must be listed.

![](figures/p0069_fig0.png)

#### Evaluation Activities

#### FIA_UAU_EXT.2

TheevaluatorshallverifythattheTSSdescribestheactionsallowedbyunauthorizedusersin thelockedstate.

Therearenoguidanceevaluationactivitiesforthiscomponent.

Theevaluatorshallattempttoperformsomeactionsnotlistedintheselectionwhilethedevice isinthelockedstateandverifythatthoseactionsdonotsucceed.

### FIA_X509_EXT.1X.509ValidationofCertificates

FIA_X509_EXT.1.1

The TSF shall validate certificates in accordance with the followingrules:

- ·RFC5280certificatevalidationandcertificatepathvalidation.

- ·Thecertificatepathmust terminatewith acertificateintheTrustAnchor Database.

- ·The TSF shall validate that any CA certificate includes caSigning purpose in the key usage field.

- ·The TSF shall validate a certificate pathby ensuring the presence of the basicConstraints extension, that the CA flag is set to TRUE for all CA certificates, and that any path constraints are met.

- ·The TSF shall validate the revocation status of the certificate using [selection:OCSPasspecifiedinRFC6960,CRLaSspecifiedinRFC5759, anOCSPTLSStatusRequestExtension(OCSPstapling)asspecifiedinRFC 6066,OCSPTLSMulti-CertificateStatusRequestExtension(i.e.,OCSP Multi-Stapling)as specifiedinRFC6961].

- ·The TSF shall validate the extendedKeyUsage field according to the following rules:

- oCertificates usedfortrusted updates and executablecodeintegrity verification shall have the Code Signing Purpose (id-kp 3 with OID 1.3.6.1.5.5.7.3.3)in the extendedKeyUsage field.

- oServer certificatespresentedfor TLSshall havetheServer Authentication purpose (id-kp 1 with OID 1.3.6.1.5.5.7.3.1) in the extendedKeyUsagefield.

- oServercertificatespresentedforESTshallhavetheCMCRegistration theextendedKeyUsagefield.[conditional]

- oClient certificates presented for TLS shall have the Client Authentication purpose (id-kp 2 with OID 1.3.6.1.5.5.7.3.2) in the extendedKeyUsagefield.

- oOCSP certificates presented for OCSP responses shall have the OCSP Signing purpose (id-kp 9 with OID 1.3.6.1.5.5.7.3.9) in the extendedKeyUsagefield.[conditional]

ApplicationNote:FIA_X509_EXT.1.1 lists the rules for validating certificates. TheSTauthormustselectwhetherrevocationstatusisverifiedusingOCSPor certificate validation.If other certificate types are validated,either OCSP or CRL should be claimed.The PP-Module for Wireless LAN Clients,version 1.0, to whichaMDF TOEmustalsoconform,requiresthatcertificatesareusedfor EAP-TLS;this use requires that the extendedKeyUsage rules are verified.


<a id="page-70"></a><!-- page:70 -->

FIA_X509_EXT.1.2

Certificatesmayoptionallybeusedfortrustedupdatesofsystemsoftwareand applications (FPT_TUD_EXT.2) and for integrity verification (FPT_TST_EXT.2(1)) and,if implemented,must be validated to contain the CodeSigning purpose extendedKeyUsage.

While FIA_X509_EXT.1.1 requires that the TOE perform certain checks on the certificatepresentedbyaTLSserver,therearecorrespondingchecksthatthe "Client Authentication"and that the key agreement bit (for the Diffie-Hellman ciphersuites)orthekeyenciphermentbit(forRSAciphersuites)beset. CertificatesobtainedforusebytheTOEwillhavetoconformtothese requirementsinordertobeusedintheenterprise.Thischeckisrequired to support EAP-TLS for the PP-Module for Wireless LAN Clients, version 1.0.

TheTSFshallonlytreatacertificateasaCAcertificateifthebasicConstraints extensionispresent and theCA flagissettoTRUE.

processed bythe TSF and restricts thecertificates that maybe added to the Trust Anchor Database.

#### Evaluation Activities

#### FIA_X509_EXT.1

TheevaluatorshallensuretheTSSdescribeswherethecheckofvalidityofthecertificatestakes place.TheevaluatorensurestheTsSalsoprovidesadescriptionofthecertificatepath validationalgorithm.

Therearenoguidanceevaluationactivitiesforthiscomponent.

evaluationactivities,includingtheusecasesinFIA_X509_EXT.2.1andFIA_X509_EXT.3.The thoserules.Theevaluatorshallcreateachainofatleastfourcertificates:thenodecertificateto betested,twoIntermediateCAs,andtheself-signedRootCA.

- ·Test60:Theevaluatorshalldemonstratethatvalidatingacertificatewithoutavalid certificationpathresultsinthefunctionfailing,foreachofthefollowingreasons,inturn:

- certificate,

- oBy setting thebasicConstraintsfieldin anissuingcertificatetohaveCA=False,

- oByomittingthebasicConstraintsfieldinoneoftheissuingcertificates,

- oByomittingtheCAsigningbitofthekeyusagefieldinanissuingcertificate,and

- oBysettingthepathlengthfieldofavalidCAfieldtoavaluestrictlylessthanthe certificatepath.

TheevaluatorshallthenestablishavalidcertificatepathconsistingofvalidCAcertificates, anddemonstratethatthefunctionsucceeds.Theevaluatorshallthenremovetrustinoneof theCAcertificates,andshowthatthefunctionfails.

- ·Test61:Theevaluatorshalldemonstratethatvalidatinganexpiredcertificateresultsinthe function failing.

- ·Test 62:The evaluator shall test thatthe TOE can properlyhandlerevoked certificatesconditionalonwhetherCRL,OCSP,OSCPstapling,orOCSPmulti-staplingis selected;if multiplemethodsareselected,thenthefollowingtestsshallbeperformedforeachmethod:

Theevaluatorshalltestrevocationofthenodecertificate.

TheevaluatorshallalsotestrevocationoftheintermediateCAcertificate(i.e.the intermediateCA certificateshouldberevokedby theroot CA).Forthe test of theWLAN usecase,onlypre-storedCRLsareused.IfOCSPstaplingperRFC6066istheonly supportedrevocationmethod,thistestisomitted.

Theevaluatorshallensurethatavalidcertificateisused,andthatthevalidationfunction succeeds.Theevaluatorthenattemptsthetestwithacertificatethathasbeenrevoked(for eachmethodchosenintheselection)toensurewhenthecertificateisnolongervalidthat thevalidationfunctionfails.

- ·Test63:IfanyOCSPoptionisselected,theevaluatorshallconfiguretheOCSPserveror useaman-in-the-middletooltopresentacertificatethatdoesnothavetheOCSPsigning purposeandverifythatvalidationoftheOCSPresponsefails.IfCRLasspecifiedinRFC


<a id="page-71"></a><!-- page:71 -->

5759isselected,theevaluatorshallconfiguretheCAtosignaCRLwithacertificatethat doesnothavethecRLsignkeyusagebitset,andverifythatvalidationoftheCRLfails.

- ·Test64:Theevaluatorshallmodifyanybyteinthefirsteightbytesofthecertificateand demonstratethatthecertificatefailstovalidate(thecertificatewillfailtoparsecorrectly).

- ·Test65:Theevaluatorshallmodifyanybitinthelastbyteofthesignaturealgorithmofthe certificateanddemonstratethatthecertificatefailstovalidate(thesignatureonthe certificatewillnotvalidate).

- ·Test66:Theevaluatorshall modifyanybyteinthepublickeyofthecertificate and demonstratethatthecertificatefailstovalidate(thesignatureonthecertificatewillnot validate).

- ·Test 67:

- oTest 67.1:(Conditional on support for EC certificates as indicated in FCS_COP.1(3)). Theevaluatorshallestablishavalid,trustedcertificatechainconsistingofanECleaf certificate,anECIntermediateCAcertificatenotdesignatedasatrustanchor,andan ECcertificatedesignatedasatrustedanchor,wheretheellipticcurveparameters are specifiedasanamedcurve.TheevaluatorshallconfirmthattheTOEvalidatesthe certificatechain.

- oTest 67.2:(Conditional on support for EC certificates as indicated in FCS_COP.1(3)). TheevaluatorshallreplacetheintermediatecertificateinthecertificatechainforTest 8awithamodifiedcertificate,wherethemodifiedintermediateCAhasapublickey informationfieldwheretheECparametersusesanexplicitformatversionofthe EllipticCurveparametersinthepublickeyinformationfieldoftheintermediateCA certificatefromTest8a,andthemodifiedIntermediateCAcertificateissignedbythe trustedECrootCA,buthavingnootherchanges.TheevaluatorshallconfirmtheTOE treatsthecertificateasinvalid.

#### FIAX509_EXT.2X.509CertificateAuthentication

FIA_X509_EXT.2.1

FIA_X509_EXT.2.2

The TSF shalluseX.509v3certificates as defined byRFC 5280 to support authenticationfor[mutuallyauthenticatedTLSasdefinedintheFunctional PackageforTransportLayerSecurity(TLS),version1.1,HTTPS,[selection: IPsecinaccordancewiththePP-ModuleforVirtualPrivateNetwork(VPN) Clients,version2.4,mutuallyauthenticatedDTLSasdefinedintheFunctional PackageforTransportLayerSecurity(TLS),version1.1,nootherprotocol]]and [selection:codesigningforsystemsoftwareupdates,codesigningformobile applications,codesigningforintegrityverification,[assignment:otheruses], noadditionaluses].

ApplicationNote:TheSTauthor'sfirstselectionmustmatchtheselection of FDP_UPC_EXT.1.1/APPS and FTP_ITC_EXT.1.1.

Certificatesmay optionallybeusedfor trusted updates ofsystem software (FPT_TUD_EXT.2.3)and mobile applications(FPT_TUD_EXT.6.1)and for integrity verification (FPT_TST_EXT.2.1/PREKERNEL and FPT_TST_EXT.3.1). If codesigningforsystemsoftwareupdatesorcodesigningformobileapplications is selected FPT_TUD_EXT.4.1 mustbe included in the ST.

If code signing for integrity verification is selected FPT_TST_EXT.3.1 must be included in the ST.

If FPT_TUD_EXT.5.1 is included in the ST, code signing for mobile applications must be included in the selection.

WhentheTSFcannotestablishaconnectiontodeterminetherevocationstatus ofacertificate,theTSFshall[selection:allowtheadministratortochoose whethertoacceptthecertificateinthesecases,allowtheusertochoose whethertoacceptthecertificateinthesecases,acceptthecertificate,not acceptthecertificate].

ApplicationNote:TheTOEmustnotacceptthecertificateifitfailsanyofthe other validationrulesinFIA_X509_EXT.1.However,often a connectionmust be establishedtoperformaverificationoftherevocationstatusofacertificateeithertodownloadaCRLortoperformOCSP.Theselectionisusedtodescribe thebehaviorintheeventthatsuchaconnectioncannotbeestablished(for example,duetoanetworkerror).If theTOEhasdeterminedthecertificateis valid according to all other rules in FIA_X509_EXT.1, the behavior indicated in the selectionmust determine the validity.If allow the administratorto choose or allow the userto choose the administrator-configured or user-configured option isselected,theSTauthormustalsoselectfunction30inFMT_SMF.1.


<a id="page-72"></a><!-- page:72 -->

The TOE maybehave differently depending on the trusted channel;for example, mayacceptthecertificateeventhoughcertificatesarenotacceptedforother channels. The ST author should select all applicable behaviors.

Validation Guidelines:

Rule #8

Rule #9

![](figures/p0072_fig0.png)

#### EvaluationActivitiesV

#### FIA_X509_EXT.2

TheevaluatorshallchecktheTSStoensurethatitdescribeshow theTOEchooseswhich theoperatingenvironmentsothattheTOEcanusethecertificates.

TheevaluatorshallexaminetheTSStoconfirmthatitdescribesthebehavioroftheTOEwhena connectioncannotbeestablishedduringthevaliditycheckofacertificateusedinestablishinga trustedchannel.Theevaluatorshallverifythatanydistinctionsbetweentrustedchannelsare described.

Iftherequirementthattheadministratorisabletospecifythedefaultaction,thentheevaluator shallensurethattheoperationalguidancecontainsinstructionsonhowthisconfigurationaction is performed.

Theevaluatorshallperformthefollowingtestforeachtrustedchannel:

- ·Test68:Theevaluatorshalldemonstratethatusingavalidcertificatethatrequires certificatevalidationcheckingtobeperformedinatleastsomepartbycommunicatingwith anon-TOEITentity.TheevaluatorshallthenmanipulatetheenvironmentsothattheTOE isunabletoverifythevalidityofthecertificate,andobservethattheactionselectedin FIA_X509_EXT.2.2isperformed.Iftheselectedactionisadministrator-configurable,then theevaluatorshallfollowtheoperationalguidancetodeterminethatallsupported administrator-configurableoptionsbehaveintheirdocumentedmanner.

### FIA_X509_EXT.3RequestValidationofCertificates

FIA_X509_EXT.3.1

FIA_X509_EXT.3.2

The TSF shall provide a certificate validation service to applications.

TheTSFshallrespondtotherequestingapplicationwiththesuccessorfailure of the validation.

Application Note: In order to comply with all of the rules in FIA_X509_EXT.1, multipleAPI callsmayberequired; all of these calls should be clearly documented

![](figures/p0072_fig1.png)

### Evaluation Activities √

#### FIA_X509_EXT.3

TheevaluatorshallverifythattheAPIdocumentationprovidedaccordingtoSection5.2.2Class ADV:Developmentincludesthesecurityfunction(certificatevalidation)describedinthis requirement.Thisdocumentationshallbeclearastowhichresultsindicatesuccessandfailure.

TherearenoTSSevaluationactivitiesforthiscomponent.

Therearenoguidanceevaluationactivitiesforthiscomponent.

Theevaluatorshallwrite,orthedevelopershallprovideaccessto,anapplicationthatrequests certificatevalidationbytheTSF.Theevaluatorshallverifythattheresultsfromthevalidation matchtheexpectedresultsaccordingtotheAPIdocumentation.Thisapplicationmaybeused to verifythatimport,removal,modification,andvalidationareperformedcorrectlyaccordingto


<a id="page-73"></a><!-- page:73 -->

## 5.1.7Class:SecurityManagement(FMT)

Both the user and the administrator may manage the TOE.This administratoris likely to be acting remotely and could be the Mobile Device Management (MDM) Administrator acting through an MDM Agent.

The Administrator is responsiblefor management activities,including setting the policy that is applied by the enterpriseontheMobileDevice.Thesemanagementfunctionsarelikelytobeadifferentsetthanthose administrator are listed in FMT_MOF_EXT.1.1.Management functions for which the administrator may adopt a policy that restricts the user from performing that function are listed in FMT_MOF_EXT.1.2.

Table 7 compares the management functions required by this Protection Profile in the following three requirements (FMT_MOF_EXT.1.1, FMT_MOF_EXT.1.2, and FMT_SMF.1).

## FMT_MoF_EXT.1ManagementofSecurityFunctionsBehavior

FMT_MOF_EXT.1.1

FMT_MOF_EXT.1.2

The TSF shall restrict the ability toperform thefunctions[in column 4 of Table 7] to the user.

ApplicationNote:Thefunctions thathavean"M"inthefourthcolumnare mandatoryforthis component,thus arerestrictedto theuser,meaningthatthe administrator cannotmanage thosefunctions.Thefunctions thathave an"O"in thefourthcolumnareoptionalandmaybeselected;andthosefunctionswitha "-" are not applicable and may not be selected. The ST author should select those security management functions that only the user may perform (i.e.the ones the administratormaynotperform).

The ST author may not select the same function in both FMT_MOF_EXT.1.1 and FMT_MOF_EXT.1.2.A function cannot contain an"M"inboth column 4 and column 6.

The ST author mayuse a table in the ST,indicating with clear demarcations(to beaccompaniedbyanindex)thosefunctionsthatarerestricted totheuser (column 4).The ST author should iterate a row to indicate any variations in the selectable sub-functions or assigned values with respect to the values in the columns.

For functions that are mandatory, any sub-functions not in a selection are also non-selectablesub-functionsinan optionalfunction,allsub-functions outside a selectionmustbeimplementedinorderfor thefunctiontobelisted.

TheTSF shall restrict the ability toperform thefunctions[in column 6of Table 7]totheadministratorwhenthedeviceisenrolledandaccordingtothe administrator-configuredpolicy.

Application Note:As long as the device is enrolled in management, the administrator(of the enterprise)must be guaranteed thatminimum security functions of the enterprise policy are enforced.Further restrictive policies can beappliedatanytimebytheuseronbehalfoftheuserorotheradministrators.

component; the functions that have an"O"in the sixth column are optional and may be selected; and those functions with a"-" in the sixth are not applicable andmaynotbeselected.

The ST author may not select the same function in both FMT_MOF_EXT.1.1 and FMT_MOF_EXT.1.2.

TheST author should selectthose securitymanagementfunctions that the administrator may restrict. The ST author may use a table in the ST, indicating with clear demarcations (tobe accompanied by an index) those functions that areandarenotimplementedwithAPIsfortheadministrator(asin column 5). Additionally,theSTauthorshoulddemarcatewhichfunctionstheuseris prevented from accessing or performing (as in column 6). The ST author should iterate a row toindicate any variations in the selectable sub-functions or assignedvalueswithrespecttothevaluesinthecolumns.

For functions that are mandatory, any sub-functions not in a selection are also mandatoryandanyassignmentsmustcontainatleastoneassignedvalue.For non-selectable sub-functions in an optional function, all sub-functions outside the selectionmustbeimplementedinorderfor thefunctiontobelisted.


<a id="page-74"></a><!-- page:74 -->

### FMT_MOF_EXT.1.1

TheevaluatorshallverifythattheTSSdescribesthosemanagementfunctionsthatmay onlybe performedbytheuserandconfirmthattheTSSdoesnotincludeanAdministratorAPIforanyof thesemanagementfunctions.This activitywill beperformedin conjunctionwithFMT_SMF.1.

Therearenoguidanceevaluationactivitiesforthiselement.

Therearenotestevaluationactivitiesforthiselement.

### FMT_MOF_EXT.1.2

TheevaluatorshallverifythattheTSSdescribesthosemanagementfunctionsthatmaybe performed by the Administrator,toinclude how the useris preventedfrom accessing, performing,or relaxing thefunction(if applicable),andhow applications/APIs areprevented frommodifyingtheAdministratorconfiguration.TheTSSalsodescribesanyfunctionalitythatis affected by administrator-configured policy and how.This activitywill beperformed in conjunction withFMT_SMF.1.

Therearenoguidanceevaluationactivitiesforthiselement.

- ·Test69:TheevaluatorshallusethetestenvironmenttodeploypoliciestoMobileDevices.

- ·Test7o:Theevaluatorshallcreatepolicieswhichcollectivelyincludeallmanagement functionswhicharecontrolledbythe(enterprise)administratorandcannotbe overridden/relaxedbytheuserasdefinedinFMT_MOF_EXT.1.2.Theevaluatorshall apply thesepoliciestodevices,attempttooverride/relaxeachsettingbothastheuser(ifasetting is available)andasanapplication(ifanAPIis available),andensurethattheTSFdoesnot administrator.

- ·Test71:Additionaltesting offunctionsprovided tothe administrator areperformedin conjunctionwiththetestingactivitiesforFMT_SMF.1.1.

#### FMT_SMF.1SpecificationofManagementFunctions

FMT_SMF.1.1

The TSF shallbe capableof performing thefollowingmanagementfunctions:

#### Table7:ManagementFunctions

> [!NOTE]
> Status Markers:
> M - Mandatory

| # | Management Function |  | Only |  | Impl.User Admin Admin Only |
| --- | --- | --- | --- | --- | --- |
| 1 | configure password policy: ·Minimum password length ·Minimum password complexity ·Maximum password lifetime | M |  | M | M |
| 2 | configure session locking policy: ·Screen-lockenabled/disabled ·Screenlock timeout ·Number ofauthenticationfailures | M |  | M | M |
| 3 | enable/disabletheVPNprotection: ·Across device [selection: ·on a per-app basis ·on a per-group of applications processes basis | M | 0 | O | O |

![](figures/p0074_fig0.png)


<a id="page-75"></a><!-- page:75 -->

|  | ·no other method |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| 4 | enable/disable [assignment: list of all radios] | M |  | 0 | 0 |
| 5 | enable/disable[assignment:listofaudio orvisualcollectiondevices]: ·Across device [selection: · on a per-app basis ·on a per-group of applications processesbasis ·no other method | M |  | 0 | 0 |
| 6 | transitiontothelockedstate | M |  | M |  |
| 7 | TSF wipe of protected data | M |  | M |  |
| 8 | configure application installation policy by [selection: ·restrictingthe sourcesof applications ·specifyingasetofallowed applicationsbased on [assignment:application characteristics](an application allowlist) ·denying installation of applications | M |  | M | M |
| 9 | import keys or secrets into the secure key storage | M |  | 0 |  |
| 10 | destroy imported keys or secrets and [selection:no otherkeys orsecrets, [assignment:listofothercategoriesof keys or secrets]]inthe securekey storage | M |  |  |  |
| 11 | importX.509v3certificatesintotheTrust Anchor Database | M |  | M | 0 |
| 12 | removeimportedX.509v3certificates and[selection:nootherX.509v3 certificates,[assignment:listofother categoriesofX.509v3certificates]]in theTrustAnchorDatabase | M | 0 | 0 |  |
| 13 | enrollthe TOEinmanagement | M |  | 0 |  |
| 14 | remove applications | M |  | M |  |
| 15 | update system software | M |  | M | O |
| 16 | install applications | M |  | M |  |
| 17 | remove Enterprise applications | M |  | M |  |
| 18 | enable/disabledisplaynotificationinthe locked state of:[selection: ·emailnotifications ·calendarappointments ·contactassociatedwith phone call notification ·textmessagenotification [assignment:otherapplication- basednotifications] ·all notifications | M |  |  | 0 |
| 19 | enable data-at rest protection | M |  |  |  |
| 20 | enableremovablemedia's data-at-rest | M |  |  |  |


<a id="page-76"></a><!-- page:76 -->

#### protection

| 21 | enable/disablelocationservices: ·Across device [selection: ·on a per-app basis ·on a per-group of applications processes basis ·noothermethod | M |  | 0 |  |
| --- | --- | --- | --- | --- | --- |
| 22 | enable/disable theuse of[selection: BiometricAuthenticationFactor,Hybrid AuthenticationFactor] | 0 | 0 | O | O |
| 23 | configure whether to allow or disallow establishment of[assignment: configurabletrustedchannelin FTP_ITC_EXT.1.1or FDP_UPC_EXT.1.1/APPS]if the peer or server certificate is deemed invalid. | 0 | 0 | O | O |
| 24 | enable/disable alldatasignaling over [assignment:listofexternallyaccessible hardware ports] | 0 | 0 | 0 | 0 |
| 25 | enable/disable [assignment: list of protocols where the device acts as a server] | 0 | 0 | 0 | 0 |
| 26 | enable/disabledevelopermodes | 0 | 0 | 0 |  |
| 27 | enable/disable bypass of local user authentication | 0 | 0 | 0 | 0 |
| 28 | wipe Enterprise data | 0 |  | 0 |  |
| 29 | approve [selection: import, removal ] by applications of X.509v3 certificates in the Trust Anchor Database | 0 | 0 | 0 | 0 |
| 30 | configurewhethertoallowordisallow establishmentofatrustedchannelifthe TSF cannot establish a connection to determinethevalidityofacertificate | 0 | 0 | 0 | 0 |
| 31 | enable/disable the cellular protocols used toconnecttocellularnetworkbase stations | 0 | 0 | 0 | 0 |
| 32 | read audit logs kept by the TSF |  |  |  |  |
| 33 | configure[selection:certificate,public- key ] used to validate digital signature on applications |  | O | O | 0 |
| 34 | approve exceptionsfor shared use of keys or secrets by multiple applications |  |  |  |  |
| 35 | approve exceptions for destruction of keys or secrets by applications that did not import the key or secret | 0 | 0 | 0 | 0 |
| 36 | configure the unlock banner | M |  | O |  |
| 37 | configure the auditable items | 0 |  | 0 | 0 |
| 38 | retrieve TSF-software integrity verificationvalues |  | O | 0 |  |
| 39 | enable/disable[selection: ·USB mass storage mode USBdatatransferwithoutuser authentication ·USBdatatransferwithout authentication oftheconnecting system | 0 | 0 | 0 | 0 |


<a id="page-77"></a><!-- page:77 -->

| 406 | enable/disablebackupof[selection:all applications,selected applications, selectedgroupsofapplications, configuration data]to[selection:locally connected system,remote system] | 0 | 0 | O | O |
| --- | --- | --- | --- | --- | --- |
| 41 | enable/disable[selection: ·Hotspot functionality authenticated by [selection:pre-shared key, passcode,no authentication] USBtetheringauthenticatedby [selection:pre-shared key, passcode,noauthentication] | O | O | O | O |
| 42 | approve exceptionsforsharingdata between[selection:applications,groups ofapplications] | 0 | O | O | 0 |
| 43 | place applicationsintoapplicationgroups based on[assignment:enterprise configurationsettings] | 0 | 0 | O | 0 |
| 44 | unenroll theTOEfrommanagement | 0 | 0 | 0 | 0 |
| 45 | enable/disable the Always OnVPN protection: | 0 | O | 0 | 0 |
|  | 46revokeBiometric template | 0 | O | 0 | 0 |
| 47 | [assignment:list ofothermanagement functionstobeprovidedbytheTSF] | 0 | 0 | 0 | 0 |

Application Note: Table 7 compares the management functions required by thisProtectionProfile.

The first column lists the managementfunctions identified in the PP.

In the following columns:

- ·‘M' means Mandatory

- ·‘O'meansOptional/Objective

- ·'-' means that no value (M or O) can be assigned

The third column ("Impl.")indicates whether the function is to be implemented. The ST author should select which Optional functions are implemented.

Thefourth column("User Only")indicates functions that are toberestricted to the user (i.e.not available to the administrator).

Thefifthcolumn("Admin")indicatesfunctions thatare availableto the administrator.Thefunctionsrestrictedtotheuser(column4)cannotalsobe availabletotheadministrator.Functionsavailabletotheadministratorcanstill be available to the user,aslong as the function is not restricted to the administrator(column 6).Thus,if the TOE must offer these functions to the administratorto perform,the fifth column must be selected.

Thesixthcolumn(FMT_MOF_EXT.1.2)indicateswhether thefunction is tobe restricted to the administrator when the deviceis enrolled and the administrator applies theindicated policy.If thefunctionis restricted to the administrator the function is not available to the user.This does not prevent the user from modifying a setting to make the function stricter,but the user cannot undo the configurationenforcedby the administrator.

The ST author may use a table in the ST,listing only those functions that are implemented.For functions that are mandatory, any sub-functions not in a assignedvalue.Forfunctionsthatareoptionalandcontainanassignmentor selection,atleastonevaluemustbeassigned/selectedtobeincludedintheST. For non-selectable sub-functions in an optional function, all sub-functions must beimplementedin orderforthefunctiontobeincluded.Forfunctionswith a "per-app basis" sub function and an assignment, the ST author must indicate which assigned features are manageable on a per-app basis and which are not by iterating the row.


<a id="page-78"></a><!-- page:78 -->

### Function-specificApplicationNotes:

Functions 3,5,and 21 must be implemented on a device-wide basis but may which the configuration includes thelist of applications or groups of applications towhichtheenable/disableapplies.

configuration of the VPN Client itself (with information such as VPN Gateway, certificates,andalgorithms)isaddressedbythePP-ModuleforVirtualPrivate Network (VPN) Clients, version 2.4. The administrator options should only be listediftheadministratorcanremotelyenable/disabletheVPNconnection.

Function 3 optionally allows the VPN to be configured per-app or per-groups of apps. If this configuration is selected, it does not void FDP_IFC_EXT.1.Instead FDP_IFC_EXT.1 is applied to the application or group of applications the VPN is applied to. In other words, all traffic destined for the VPN-enabled application or group of applications,must travel through the VPN,but traffic not destined for VPNis configured acrossthedeviceFDP_IFC_EXT.1applies toall trafficand the VPNmustnotsplittunnel.

Theassignmentinfunction 4consistsofallradiospresentontheTSF,such as Wi-Fi,cellular,NFC,BluetoothBR/EDR,andBluetoothLE,whichcanbeenabled and disabled.In the future,if both Bluetooth BR/EDR and Bluetooth LE are Disablementofthecellularradiodoesnotimplythattheradiomaynotbe enabled in order to place emergency phone calls;however, it is notexpected that a device in"airplane mode",where all radios are disabled, will automatically (without authorization) turn on the cellular radio to place emergency calls.

The assignment in function 5 consists of at least one audio or visual device, such ascameraandmicrophone,whichcanbeenabledanddisabledbyeitherthe user oradministrator.Disablementofthemicrophonedoesnotimplythatthe microphone may not be enabled in order to place emergency phone calls. If certaindevicesareabletoberestrictedtotheenterprise(eitherdevice-wide, users,thenthisfunctionshouldbeiteratedinthetablewiththe appropriate tableentries.

Regarding functions 4 and 5,disablement of a particular radio or audio/visual devicemustbeeffectiveassoonastheTOEhaspower.Disablementmustalso apply when the TOE is booted into auxiliary boot modes,for example,associated with updates or backup. If the TOE supports states in which security management policy is inaccessible,for example,due to data-at-rest protection, it disabled by default whilein these states.That these devices are disabled during auxiliarybootmodesdoesnotimplythatthedevice(particularlythecellular radio)may not be enabled in order to perform emergency phone calls.

Wipeofthe TSF(function 7)is performed according toFCS_CKM_EXT.5. Protected data is all non-TSF data,including all user or enterprise data.Some or allofthisdatamaybeconsideredsensitivedataaswell.

Theselectioninfunction8allowstheSTauthortoselectwhichmechanisms are availabletotheadministratorthroughtheMDMAgenttorestrictthe applicationswhichtheusermayinstall.TheSTauthormuststateif application allowlist is applied device-wide or if it canbe specified to apply to either the Enterprise orPersonalapplications.

- ·If the administratorcanrestrictthesourcesfromwhich applicationscanbe installed,the ST author selects"restricting the sources of applications".

- ·If the administrator can specify a allowlist of allowed applications, the ST author selects "application allowlist". The ST author should list any application characteristics (e.g.name,version,or developer)based on whichtheallowlistcanbeformed.

- ·If the administrator can prevent the user from installing additional applications, the ST author selects "denying installation of applications".

In the future, function 12 may require destruction or disabling of any default trusted CA certificates,excepting those CAcertificates necessaryfor continued operation ofthe TSF,such as the developer's certificate.At this time,the ST author mustindicatein the assignment whether pre-installed or any other categoryofX.509v3certificatesmayberemovedfromtheTrustAnchor Database. includesthepoliciestobeappliedtothedevice.Itisacceptablefortheuser approval notice to require the user to intentionally opt to view the policies (for example, by "tapping" on a "View" icon) rather than listing the policies in full in the notice. Forfunction15,the administrator capabilityto update the system software may be limited to causing a prompt to the user to update rather than the ability to initiate the update itself.As the administrator is likely tobe acting remotely, he/she would be unaware of inopportune situations, such as low power, which maycausetheupdatetofailandthedevicetobecomeinoperable.Theusercan architectswillbecognizantofthislimitationandwillenforcenetworkaccess controls in order to enforce enterprise-critical updates. Function16 addressesbothinstallationandupdate.Thisprotectionprofiledoes not distinguishbetween installation and update of applications because mobile installationduring anapplicationupdate. For function 17,"Enterprise applications"are those applications that belong to administrator(includingautomaticinstallationbytheadministratorafterbeing function43ofFMT_SMF.1.1. If thedisplayofnotificationsinthelockedstateissupported,theconfiguration of these notifications (function 18) must be included in the selection. Function19mustbeincludedintheselectionif data-at-restprotectionisnot natively enabled. Function 20 is implicitly met if the TSF does not support removable media. Forfunction 21,locationservicesincludelocationinformationgatheredfrom GPS,cellular,and Wi-Fi. Function 22mustbeincluded in theSTifthe TOEcontains aBAF.Thisselection mustcorrespondwith theselectionmadeinFIA_UAU.5.1.Ifbiometricin accordancewiththeBiometricEnrollment andVerification,version1.1 is selected inFIA_UAU.5.1,"BiometricAuthenticationFactor"mustbeselected andtheuseror adminmusthavetheoptiontodisabletheuseofit.If multiple BAFsareclaimedinFIAMBV_EXT.1.1intheBiometricEnrollmentand Verification, version 1.1, this applies to all different modalities. If hybrid is selectedinFIA_UAU.5.1itmustbeselectedandtheuseroradminmusthave theoptiontodisabletheuseofit. Function 23mustbeincludedintheSTif thefunctionisconfigurableonthe TOEforanyofthetrustedchannelseithermandatedorselectedin FTP_ITC_EXT.1.1 or FDP_UPC_EXT.1.1/APPS.The configuration canbe different depending on the specific trusted channel(s) and they must be filled in for the assignment. The assignmentinfunction 24 consists of all externally accessiblehardware ports, such as USB,the SD card, and HDMI,whose data transfer capabilities can beenabledanddisabledbyeithertheuseroradministrator.Disablementofdata transferover anexternalportmustbeeffectiveduringandafterbootintothe normal operative mode of the device.If the TOE supports states in which configured security managementpolicy is inaccessible,for example,due to dataat-restprotection,itis acceptabletomeetthisrequirementbyensuringthat data transfer is disabled by default while in these states.Each of the ports may be enabled or disabled separately. The configuration policy need not disable all ports together. In the case of USB, charging is still allowed if data transfer capabilitieshavebeendisabled. Theassignmentinfunction 25consistsof allprotocolswheretheTSFactsas a server,whichcanbeenabled anddisabledbyeithertheuser oradministrator. Function 26must beincluded in the selection if developer modes are supported by the TSF. Function27mustbeincludedintheselectionifbypassoflocaluser authentication,such as a"Forgot Password",password hint,or remote authenticationfeature,issupported. Function 29 must be included in the selection if the TSF allows applications, otherthantheMDMAgents,toimportorremoveX.509v3certificatesfromthe Trust Anchor Database.The MDM Agent is considered the administrator. This validations. The function only applies to situations where the application modifiesthedevice-wideTrustAnchorDatabase,affectingthevalidations


<a id="page-80"></a><!-- page:80 -->

performed by the TSF for other applications. The user or administrator may be provided the ability to globally allow or deny any application requests in order to meetthisrequirement. Function 30 must be included in the ST if "administrator-configured option"is selection inFIA_X509_EXT.2.2. Function33should beincluded in theselection if FPT_TUD_EXT.5.1 isincluded intheST and the configurable optionis selected. Function 34 should beincluded in the selection if user or administrator is selected inFCS_STG_EXT.1.4. Function35shouldbeincludedintheselectioniftheuseror theadministratoris selected inFCS_STG_EXT.1.5. Function37must beincluded in the selection if FAU_SEL.1 is included in the ST. Forfunction 41,hotspotfunctionalityreferstotheconditioninwhichthemobile device is serving as an access point to other devices,not the connection of the TOEtoexternalhotspots. Functions 42and 43correspond toFDP_ACF_EXT.1.2. For function 44,FMT_SMF_EXT.2.1 specifies actions tobe performed when the TOE is unenrolled from management. Function45mustbeincluded intheST if IPsec isselected inFTP_ITC_EXT.1 and the nativeIPsecVPN client canbe configured to be Always-On.Always-On is definedaswhentheTOEhasanetworkconnectiontheVPNattemptsto connect,all data leaving the device uses theVPNwhen theVPN is connected andnodataleavesthatdevicewhentheVPNisdisconnected.Theconfiguration of the VPN Client itself (with information such as VPN Gateway, certificates, and algorithms)isaddressedbythePP-ModuleforVirtualPrivateNetwork(VPN) Clients, version 2.4. Validation Guidelines: Rule#8 Rule #9 Rule #10 Rule #11

#### Evaluation Activities

![](figures/p0080_fig0.png)


<a id="page-81"></a><!-- page:81 -->

![](figures/p0081_fig0.png)


<a id="page-82"></a><!-- page:82 -->

![](figures/p0082_fig0.png)


<a id="page-83"></a><!-- page:83 -->

![](figures/p0083_fig0.png)


<a id="page-84"></a><!-- page:84 -->

![](figures/p0084_fig0.png)


<a id="page-85"></a><!-- page:85 -->

![](figures/p0085_fig0.png)


<a id="page-86"></a><!-- page:86 -->

![](figures/p0086_fig0.png)


<a id="page-87"></a><!-- page:87 -->

![](figures/p0087_fig0.png)


<a id="page-88"></a><!-- page:88 -->

TheevaluatorshallconfiguretheVPNasAlways-Onandperform thefollowingtests:

- ·Test91:TheevaluatorshallverifythatwhentheVPNisconnectedalltrafficisrouted throughtheVPN.ThistestisperformedinconjunctionwithFDP_IFC_EXT.1.1.

- ·Test93:TheevaluatorshallverifythattheTOEhasnetworkconnectivityandthattheVPN isestablished.Theevaluatorshalldisablenetworkconnectivity(i.e.AirplaneMode)and verifythattheVPNdisconnects.Theevaluatorshallre-establishnetworkconnectivityand verifythattheVPNautomaticallyreconnects.

- ·Test92:TheevaluatorshallverifythatwhentheVPNisnotestablished,thatnotraffic leavesthedevice.TheevaluatorshallensurethattheTOEhasnetworkconnectivityand thattheVPNisestablished.Theevaluatorshalluseapacketsniffingtooltocapturethe trafficleavingtheTOE.TheevaluatorshalldisabletheVPNconnectionontheserverside. Theevaluatorshallperformactionswiththedevicesuchasnavigatingtowebsites,using providedapplications,andaccessingotherInternetresourcesandverifythatnotraffic leavesthedevice.

#### Function46[CONDITIONAL]

TheevaluatorshallverifythattheTSSdescribestheproceduretorevokeabiometriccredential storedontheTOE.

TheevaluatorshallconfiguretheTOEtouseBAFandconfirmthatthebiometriccanbeusedto authenticatetothedevice.Theevaluatorshallrevokethebiometriccredential'sabilityto authenticatetotheTOEandconfirmthatthesameBAFcannotbeusedtoauthenticatetothe device.

## Function47[CONDITIONAL] TSS

TheevaluatorshallverifythattheTSSdescribesallassignedsecuritymanagementfunctions andtheirintendedbehavior.

Theevaluatorshalldesignandperformteststodemonstratethatthefunctionmaybeconfigured andthattheintendedbehaviorofthefunctionisenactedbytheTOE.

#### FMT_SMF_EXT.2SpecificationofRemediationActions

FMT_SMF_EXT.2.1

The TSF shall offer[selection:wipe of protected data,wipe ofsensitive data, removeEnterpriseapplications,removealldevice-storedEnterpriseresource data,removeEnterprisesecondaryauthenticationdata,[assignment:listother availableremediationactions]]uponunenrollmentand[selection: [assignment:otheradministrator-configuredtriggers],noothertriggers].

ApplicationNote:UnenrollmentmayconsistofremovingtheMDMagentor removingtheadministrator'spolicies.Thefunctionsintheselectionare remediation actions that TOE may provide (perhaps via APIs) to the administrator(perhapsviaanMDMagent)thatmaybeperformedupon unenrollment."Enterprise applications"refers to applications that are in the Enterprise application group. "Enterprise resource data"refers to all stored Enterprisedata and the separateresources that are availableto theEnterprise ST,then"remove all device-stored Enterprise resource data"must be selected, and is defined tobe all resources selected in FDP_ACF_EXT.2.1.If authentication data"mustbeselected.If FIA_UAU_EXT.4.1is notincluded in the ST,then"removeEnterprise secondary authentication data"cannotbe selected. Enterprisesecondaryauthenticationdataonlyreferstoanydatastoredonthe TOEthatisspecificallyusedaspartofasecondaryauthenticationmechanismto authenticate access toEnterprise applications and shared resources.Material thatis usedfor the TOE'sprimary authentication mechanism or otherpurposes sharedresourcesshouldnotberemoved.

Protecteddataisall non-TSFdata,includingalluser orenterprisedata.Some or all of this data maybe considered sensitive data as well.If wipe of protected dataisselected itisassumedthatthesensitivedataiswipedaswell.However,if wipe of sensitive data is selected,it does not imply that all non-TSF data (protecteddata)iswiped.Ifwipeofprotecteddataorwipeofsensitivedatais selected the wipe must be in accordance with FCS_CKM_EXT.5.1.Thus cryptographically wiping the device is an acceptableremediation action.

![](figures/p0088_fig0.png)


<a id="page-89"></a><!-- page:89 -->

#### FMT_SMF_EXT.2

TheevaluatorshallverifythattheTSSdescribesallavailableremediationactions,whentheyare theTSSdescribeshowtheremediationactionsareprovidedtotheadministrator.

Therearenoguidanceevaluationactivitiesforthiscomponent.

Theevaluatorshallusethetestenvironmenttoiterativelyconfigurethedevicetoperformeach remediationactionintheselection.Theevaluatorshallconfiguretheremediationactionperhow theTSSstatesitisprovidedtotheadministrator.ThetestenvironmentcouldbeaMDMagent application,butcanalsobeanapplicationwithadministratoraccess.

## 5.1.8Class:ProtectionoftheTSF(FPT)

### FPT_AEX_EXT.1ApplicationAddressSpaceLayoutRandomization

FPT_AEX_EXT.1.1

FPT_AEX_EXT.1.2

TheTSFshallprovideaddressspacelayoutrandomizationASLRtoapplications.

unpredictable bits.

ApplicationNote:The 8unpredictablebits maybeprovidedby the TSFRBG (as specified in FCS_RBG_EXT.1) but is not required.

![](figures/p0089_fig0.png)

### Evaluation Activities

#### FPTAEX_EXT.1

TheevaluatorshallensurethattheTSSsectionoftheSTdescribeshowthe8bitsaregenerated

Therearenoguidanceevaluationactivitiesforthiscomponent.

EvaluationActivityNote:Thefollowingtestrequirethedevelopertoprovideaccesstoatest platformthatprovidestheevaluatorwithtoolsthataretypicallynotfoundonconsumerMobile Device products.

- ·Test94:Theevaluatormust select 3appsincludedwith theTSF.Thesemustincludeany webbrowserormailclientincludedwiththeTSF.Foreachoftheseapps,theevaluator shall launchthe same appon twoseparateMobileDevices ofthe sametypeand compare all memory mapping locations.Theevaluatormustensurethatnomemorymappings are placed in thesamelocationonboth devices.

Iftherare(atmost1/256)chanceoccursthattwomappingsarethesameforasingleapp andnotthesamefortheothertwoapps,theevaluatorshallrepeatthetestwiththatappto verifythatinthesecondtestthemappingsaredifferent.

## FPT_AEX_EXT.2 Memory Page Permissions

FPT_AEX_EXT.2.1

The TSF shall be able to enforce read,write,and execute permissions on every page of physical memory.

![](figures/p0089_fig1.png)

### Evaluation Activities

### FPT_AEX_EXT.2

Theevaluatorshall ensurethattheTSSdescribesofthememorymanagementunit(MMU),and ensuresthatthisdescriptiondocumentstheabilityoftheMMUtoenforceread,write,and executepermissions onallpages ofvirtual memory.

Therearenoguidanceevaluationactivitiesforthiscomponent.


<a id="page-90"></a><!-- page:90 -->

Therearenotestevaluationactivitiesforthiscomponent.

#### FPT_AEX_EXT.3StackOverflowProtection

FPT_AEX_EXT.3.1

TSFprocessesthatexecuteinanon-privilegedexecutiondomainonthe application processor shall implement stack-based buffer overflow protection.

Application Note:A"non-privileged execution domain"refers to the user mode (as opposed to kernel mode,for instance) of the processor.While not all TSF processes mustimplement such protection,it is expected that most of the processes (to include libraries used by TSF processes) do implement buffer overflowprotections.

![](figures/p0090_fig0.png)

#### Evaluation Activities √

#### FPTAEX_EXT.3

TheevaluatorshalldeterminethattheTSScontainsadescriptionofstack-basedbufferoverflow protectionsimplementedintheTSFsoftwarewhichrunsinthenon-privilegedexecutionmodeof theapplicationprocessor.Theexactimplementationofstack-basedbufferoverflowprotection willvarybyplatform.Exampleimplementationsmaybeactivatedthroughcompileroptionssuch as"-fstack-protector-all","-fstack-protector",and"/GS"flags.Theevaluatorshallensurethatthe TSScontainsaninventoryofTSFbinariesandlibraries,indicatingthosethatimplementstackbasedbufferoverflowprotectionsaswell asthosethatdonot.TheTSSmustprovidearationale forthosebinariesandlibrariesthatarenotprotectedinthismanner.

Therearenoguidanceevaluationactivitiesforthiscomponent.

Therearenotestevaluationactivitiesforthiscomponent.

### FPT_AEX_EXT.4DomainIsolation

FPT_AEX_EXT.4.1

FPT_AEX_EXT.4.2

TheTSFshallprotectitselffrommodificationbyuntrustedsubjects.

TheTSF shall enforce isolation of address spacebetween applications.

ApplicationNote:InadditiontotheTSFsoftware(e.g.,kernelimage,device drivers,trusted applications)that resides in storage,the execution context (e.g., address space, processor registers, per-process environment variables) of the software operating in a privileged mode of the processor (e.g.,kernel),as well as the context of the trusted applications is to be protected.In addition to the software,anyconfigurationinformationthatcontrolsorinfluencesthebehavior of theTSFisalsotobeprotectedfrommodificationbyuntrustedsubjects.

Configuration information includes,but is not limited to,user and administrative managementfunctionsettings,WLANprofiles,andBluetoothdatasuchasthe service-levelsecurityrequirementsdatabase.

Untrusted subjects include untrusted applications;unauthorized userswhohave accesstothe devicewhilepowered off,ina screen-locked state,orwhenbooted intoauxiliarybootmodes;and,unauthorizedusersoruntrustedsoftwareor hardware which may have access to the device over a wired interface,either whenthedeviceisinascreen-lockedstateorbootedintoauxiliarybootmodes.

![](figures/p0090_fig1.png)

### Evaluation Activities √

#### FPTAEX_EXT.4

TheevaluatorshallensurethattheTSSdescribesthemechanismsthatareinplacethat preventsnon-TSFsoftwarefrommodifyingtheTSFsoftwareorTSFdatathatgovernsthe behavior of the TSF.These mechanisms could rangefrom hardware-based means (e.g. "executionrings"andmemorymanagementfunctionality);tosoftware-basedmeans(e.g. boundarycheckingofinputstoAPIs).Theevaluatordeterminesthatthedescribedmechanisms appearreasonabletoprotecttheTSFfrommodification.


<a id="page-91"></a><!-- page:91 -->

TheevaluatorshallensuretheTSSdescribeshowtheTSFensuresthattheaddressspacesof applicationsarekeptseparatefromoneanother.

TheevaluatorshallensuretheTSSdetailstheUSSDandMMIcodesavailablefromthedialerat thelockedstateorduringauxiliarybootmodesthatmayalterthebehavioroftheTSF.The evaluatorshallensurethatthisdescriptionincludesthecode,theactionperformedbytheTSF, andajustificationthattheactionsperformeddonotmodifyuserorTSFdata.IfnoUSSDor MMIcodesareavailable,theevaluatorshallensurethattheTSSprovidesadescriptionofthe methodbywhichactionsprescribedbythesecodes areprevented.

TheevaluatorshallensuretheTSSdocumentsanyTSFdata(includingsoftware,execution context,configurationinformation,andauditlogs)whichmaybeaccessedandmodifiedovera wiredinterfaceinauxiliarybootmodes.Theevaluatorshallensurethatthedescriptionincludes data,whichismodifiedinsupportofupdateorrestoreofthedevice.Theevaluatorshallensure thatthisdocumentationincludestheauxiliarybootmodesinwhichthedatamaybemodified, themethodsforenteringtheauxiliarybootmodes,thelocationofthedata,themannerinwhich data may bemodified,the data format andpackagingnecessarytosupport modification,and softwareorhardwaretools,ifany,whicharenecessaryformodifyingthedata.

TheevaluatorshallensurethattheTSSprovidesadescriptionofthemeansbywhich unauthorized and undetectedmodification(thatis,excluding cryptographically verified updates perFPT_TUD_EXT.2)of theTSF data overthewired interfacein auxiliarybootsmodesis prevented.The lack of publicly availabletoolsis not sufficient justification.Examples of digitalsignatureorhash,disablingtheauxiliarybootmodes,andaccesscontrolmechanisms thatpreventwritingtofilesorflashingpartitions.

Therearenoguidanceevaluationactivitiesforthiscomponent.

EvaluationActivityNote:Thefollowingtestsrequirethevendortoprovideaccesstoatest platformthatprovidestheevaluatorwithtoolsthataretypicallynotfoundonconsumerMobile Deviceproducts.In addition,thevendorprovides alist offiles(e.g.,systemfiles,libraries, configurationfiles,auditlogs)thatmakeuptheTSFdata.Thislistcouldbeorganizedby folders/directories(e.g.,/usr/sbin,/etc),aswellasindividualfilesthatmayexistoutsideofthe identifieddirectories.

- ·Test95:Theevaluator shall createandloadanappontotheMobileDevice.Thisappshall attempttotraverseoverallfilesystemsandreportanylocationstowhichdatacanbe writtenoroverwritten.Theevaluatormustensurethatnoneoftheselocationsarepartof anotheruntrustedapplication'simage/data.Forexample,itisacceptableforatrusted photoeditorapptohaveaccesstothedatacreatedbythecameraapp,butacalculator application shall nothave access to thepictures.

- ·Test96:Foreachavailableauxiliarybootmode,theevaluatorshallattempttomodifyaTSF fileoftheirchoosingusingthesoftwareorhardwaretoolsdescribedintheTSS.The evaluatorshallverifythatthemodificationfails.

#### FPTJTA_EXT.1JTAGDisablement

FPT_JTA_EXT.1.1

TheTSF shall[selection:disableaccess throughhardware,control accessby a signingkey]toJTAG.

ApplicationNote:Thisrequirementmeansthat accesstoJTAGmustbe disabled either throughhardware or restricted throughtheuse of asigningkey.

![](figures/p0091_fig0.png)

### Evaluation Activities√

### FPT JTA_EXT.1

Ifdisableaccessthroughhardwareisselected:

TheevaluatorshallexaminetheTSStodeterminethelocationoftheJTAGportsontheTSF,to includethe orderoftheports (i.e.Data In,Data Out,Clock,etc.).

#### Ifcontrolaccessbyasigningkeyisselected:

TheevaluatorshallexaminetheTSStodeterminehowaccesstotheJTAGiscontrolledbya signingkey.TheevaluatorshallexaminetheTSStodeterminewhentheJTAGcanbeaccessed, i.e.whathas the access tothe signingkey.

Therearenoguidanceevaluationactivitiesforthiscomponent.


<a id="page-92"></a><!-- page:92 -->

EvaluationActivityNote:Thefollowingtestrequiresthedevelopertoprovideaccesstoatest

If disableaccess throughhardwareis selected:

TheevaluatorshallconnectapacketanalyzertotheJTAGports.Theevaluatorshallquerythe JTAGportforitsdeviceIDandconfirmthatthedeviceIDcannotberetrieved.

## FPT_KST_EXT.1KeyStorage

FPT_KST_EXT.1.1

The TSF shall not store any plaintext key material in readable non-volatile memory.

ApplicationNote:Theintention of this requirement is that theTOEwill not writeplaintextkeyingmaterial topersistentstorage.Forthepurposes of this requirement,keying materialrefers to authentication data,passwords, secret/private symmetric keys, private asymmetric keys, data used to derive keys, etc.These values must be stored encrypted.

This requirement also applies to any value derived from passwords. Thus, the TOE cannot store plaintext password hashes for comparison purposes before protected data is decrypted,and the TOE should usekey derivation and decryption toverify thePassword Authentication Factor.

If hybrid is selected in FIA_UAU.5.1 keying material also refers to the PIN/password used as part of the hybrid authentication.

![](figures/p0092_fig0.png)

### Evaluation Activities √

## FPT_KST_EXT.1

TheevaluatorshallconsulttheTSSsectionoftheSTinperformingtheEvaluationActivitiesfor thisrequirement.

Inperformingtheirreview,theevaluatorshalldeterminethattheTSScontainsadescriptionof the activitiesthathappen onpower-up andpassword authenticationrelatingto thedecryption of DEKs,stored keys,and data.

Theevaluatorshallensurethatthedescriptionalsocovershowthecryptographicfunctionsin KEKs,DEKs,andstoredkeysareunwrapped,saved,andusedbytheTOEsoastoprevent plaintextfrombeingwrittentonon-volatilestorage.TheevaluatorshallensurethattheTSS describes,foreachpower-downscenariohowtheToEensuresthatallkeysinnon-volatile storagearenotstoredinplaintext.

TheevaluatorshallensurethattheTSSdescribeshowotherfunctionsavailableinthesystem (e.g.,regeneration ofthekeys)ensurethatnounencryptedkeymaterialispresentinpersistent storage.

TheevaluatorshallreviewtheTSStodeterminethatitmakesacasethatkeymaterialisnot writtenunencryptedtothepersistentstorage.

Therearenoguidanceevaluationactivitiesforthiscomponent.

Therearenotestevaluationactivitiesforthiscomponent.

### FPT_KST_EXT.2NoKeyTransmission

FPT_KST_EXT.2.1

The TSF shall not transmit any plaintext key material outside the security boundary of theTOE.

plaintextkey information to a service thattransmits theinformation off-device. For the purposes of this requirement, key material refers to keys,passwords, and other material that is used to derive keys.

If hybrid is selected in FIA_UAU.5.1 keying material also refers to the


<a id="page-93"></a><!-- page:93 -->

PIN/password used as part of the hybrid authentication.

In the future, this requirement will apply to symmetric and asymmetric private keys stored in the TOE securekey storage where applications are outside the boundary of the TOE.Thus, the TSF will be required to provide cryptographic key operations (signature, encryption, and decryption) on behalf of applications (FCS_SRV_EXT.2.1) that have access to those keys.

![](figures/p0093_fig0.png)

### EvaluationActivitiesV

### FPT_KST_EXT.2

TheevaluatorshallconsulttheTSSsectionoftheSTinperformingtheEvaluationActivitiesfor thisrequirement.TheevaluatorshallensurethattheTSSdescribestheTOEsecurityboundary. The cryptographic modulemay very well be a particularkernel module,the OperatingSystem, theApplicationProcessor,oruptotheentireMobileDevice.

Inperformingtheirreview,theevaluatorshalldeterminethattheTSScontainsadescriptionof the activities that happen on power-up and password authentication relating to the decryption of DEKs,stored keys,and data.

TheevaluatorshallensurethattheTSSdescribeshowotherfunctionsavailableinthesystem (e.g.,regenerationofthekeys)ensurethatnounencryptedkeymaterialistransmittedoutside thesecurityboundaryoftheTOE.

TheevaluatorshallreviewtheTSStodeterminethatitmakesacasethatkeymaterialisnot transmittedoutsidethesecurityboundaryoftheTOE.

Therearenoguidanceevaluationactivitiesforthiscomponent.

Therearenotestevaluationactivitiesforthiscomponent.

### FPT_KST_EXT.3NoPlaintextKeyExport

FPT_KST_EXT.3.1

The TSF shall ensure it is not possible for the TOE users to export plaintext keys.

ApplicationNote:Plaintextkeys include DEKs,KEKs,and allkeys stored in the securekey storage(FCS_STG_EXT.1).Theintentof this requirementis to theTOEuser or administrator.

![](figures/p0093_fig1.png)

### Evaluation Activities

### FPT_KST_EXT.3

TheST authorwillprovidea statement oftheirpolicyforhandlingandprotectingkeys.The evaluatorshallchecktoensuretheTSSdescribesapolicyinlinewithnotexportingeither plaintextDEKs,KEKs,orkeysstoredinthesecurekeystorage.

Therearenoguidanceevaluationactivitiesforthiscomponent.

Therearenotestevaluationactivitiesforthiscomponent.

### FPT_NOT_EXT.1Self-TestNotification

FPT_NOT_EXT.1.1

TheTSFshalltransitiontonon-operationalmodeand[selection:logfailuresin theauditrecord,notifytheadministrator,[assignment:otheractions],noother actions] when the following types of failures occur:

- ·failures of the self-tests

- ·TSF software integrity verification failures

- ·[selection:nootherfailures,[assignment:otherfailures]]

![](figures/p0093_fig2.png)

### Evaluation Activities


<a id="page-94"></a><!-- page:94 -->

#### FPT_NOT_EXT.1

TheevaluatorshallverifythattheTSSdescribescriticalfailuresthatmayoccurandtheactions tobetakenuponthesecriticalfailures.

Therearenoguidanceevaluationactivitiesforthiscomponent.

EvaluationActivityNote:Thefollowingtestrequirethedevelopertoprovideaccesstoatest platformthatprovidestheevaluatorwithtoolsthataretypicallynotfoundonconsumerMobile Device products.

- ·Test97:Theevaluatorshalluseatoolprovidedbythedevelopertomodifyfilesand processesinthesystemthatcorrespondtocriticalfailuresspecifiedinthesecondlist.The evaluatorshallverifythatcreatingthesecriticalfailurescausesthedevicetotakethe remediationactionsspecifiedinthefirstlist.

## FPT_STM.1ReliableTimeStamps

FPT_STM.1.1

TheTSF shall be able toprovidereliable time stampsfor its ownuse.

![](figures/p0094_fig0.png)

#### Evaluation ActivitiesV

#### FPT_STM.1

TheevaluatorshallexaminetheTSStoensurethatitlistseachsecurityfunctionthatmakesuse oftime.TheTSSprovidesadescriptionofhowthetimeismaintainedandconsideredreliablein thecontextofeachofthetimerelatedfunctions.Thisdocumentationmustidentifywhetherthe TSFusesaNTPserverorthecarrier'snetworktimeastheprimarytimesources.

Theevaluatorexaminestheoperationalguidancetoensureitdescribeshowtosetthetime.

- ·Test98:Theevaluatorusestheoperationalguidetosetthetime.Theevaluatorshallthen useanavailableinterfacetoobservethatthetimewassetcorrectly.

## FPT_TST_EXT.1TSFCryptographicFunctionalityTesting

FPT_TST_EXT.1.1

The TSF shall run a suite of self-tests during initial start-up(on power on) to demonstrate the correct operation of all cryptographic functionality.

ApplicationNote:Thisrequirementmaybemetbyperformingknownanswer tests or pair-wise consistency tests.The self-tests must be performed before the cryptographicfunctionality is exercised(for example,during the initialization of a process thatutilizes thefunctionality).

The cryptographic functionality includes the cryptographic operations in FCS_COP,the key generation functions in FCS_CKM, and the random bit generation in FCS_RBG_EXT.

![](figures/p0094_fig1.png)

### Evaluation ActivitiesV

#### FPT_TST_EXT.1

TheevaluatorshallexaminetheTSStoensurethatitspecifiestheself-teststhatareperformed atstart-up.ThisdescriptionmustincludeanoutlineofthetestproceduresconductedbytheTSF (e.g.,ratherthan saying"memoryistested",adescriptionsimilarto"memoryistested by writingavaluetoeachmemorylocationandreadingitbacktoensureitisidenticaltowhatwas written"shallbeused).TheTSSmustincludeanyerrorstatesthattheyTSFmayenterwhen self-testsfail,andtheconditionsandactionsnecessarytoexittheerrorstatesandresume normaloperation.TheevaluatorshallverifythattheTSSindicatestheseself-testsarerunat

Theevaluatorshallinspectthelistofself-testsintheTSSandverifythatitincludesalgorithm


<a id="page-95"></a><!-- page:95 -->

Therearenoguidanceevaluationactivitiesforthiscomponent.

Therearenotestevaluationactivitiesforthiscomponent.

### FPT_TST_EXT.2/PREKERNELTSFIntegrityChecking(Pre-Kernel)

FPT_TST_EXT.2.1/PREKERNEL

TheTSFshallverifytheintegrityof[thebootchainupthroughtheApplication ProcessorOSkernel]storedinmutablemediapriortoitsexecutionthroughthe useof[selection:adigitalsignatureusinganimmutablehardwareasymmetric key,animmutablehardwarehashofanasymmetrickey,animmutablehardware hash,a digital signatureusingahardware-protected asymmetrickey].

ApplicationNote:Thebootchainof the TSF is thesequence of firmware and software,including ROM,bootloaders, and kernel, which ultimately result in loading the kernel on the Application Processor, regardless of which processor executes thatcode.Executable codethatwouldbeloaded after thekernelis coveredinFPT_TST_EXT.2/POSTKERNEL.

nature: a hardware-protected public key,hash of an asymmetric key, or hash maybeused toverify themutablebootloader codewhich contains akey orhash usedbythebootloadertoverifythemutableOSkernelcode,whichcontains a key or hash to verify the next layer of executable code, and so on.

The cryptographic mechanism used to verify the (initial)mutable executable codemustbeprotected,suchasbeingimplementedinhardwareorinread-only memory (ROM).

![](figures/p0095_fig0.png)

### Evaluation ActivitiesV

### FPT_TSTEXT.2/PREKERNEL

TheevaluatorshallverifythattheTSSsectionoftheSTincludesadescriptionoftheboot procedures,includingadescriptionoftheentirebootchain,ofthesoftwarefortheTSF's ApplicationProcessor.Theevaluatorshallensurethatbeforeloadingthebootloadersforthe operatingsystemandthekernel,allbootloaders andthekernelsoftwareitselfis cryptographicallyverified.Foreach additionalcategory of executablecodeverifiedbefore execution,theevaluatorshallverifythatthedescriptionintheTSSdescribeshowthatsoftware iscryptographicallyverified.

TheevaluatorshallverifythattheTSScontainsajustificationfortheprotectionofthe cryptographickeyorhash,preventingitfrombeingmodifiedbyunverifiedorunauthenticated affordedtothemechanismperformingthecryptographicverification.

TheevaluatorshallverifythattheTSSdescribeseachauxiliarybootmodeavailableontheTOE duringthebootprocedures.Theevaluatorshallverifythat,foreachauxiliarybootmode,a descriptionofthecryptographicintegrityoftheexecutedcodethroughthekernelisverified beforeeachexecution.

Therearenoguidanceevaluationactivitiesforthiscomponent.

EvaluationActivityNote:Thefollowingtestsrequirethevendortoprovideaccesstoatest platformthatprovidestheevaluatorwithtoolsthataretypicallynotfoundonconsumerMobile Deviceproducts.

Theevaluatorshallperformthefollowingtests:

- ·Test99:TheevaluatorshallperformactionstocauseTSFsoftwaretoloadandobservethat theintegritymechanismdoesnotflaganyexecutablesascontainingintegrityerrorsand thattheToEproperlyboots.

- ·Test1oo:TheevaluatorshallmodifyaTSFexecutablethatisintegrityprotectedandcause thatexecutabletobesuccessfullyloadedbytheTSF.Theevaluatorobservesthatan integrityviolationistriggeredandtheTOEdoesnotboot.(Caremustbetakensothatthe integrityviolationisdeterminedtobethecauseofthefailuretoloadthemodule,andnot thefactthatthemodulewasmodifiedsothatitwasrenderedunabletorunbecauseits formatwascorrupt).


<a id="page-96"></a><!-- page:96 -->

- ·Test101:[conditional]IftheSTauthorindicatesthattheintegrityverificationisperformed usingapublickey,theevaluatorshallverifythattheupdatemechanismincludesa certificatevalidationaccordingtoFIA_X509_EXT.1.Theevaluatorshalldigitallysignthe TSFexecutablewithacertificatethatdoesnothavetheCodeSigningpurposeinthe thattheintegrityverificationsucceeds.Ideally,thetwocertificatesshouldbeidentical exceptfortheextendedKeyUsagefield.

## FPT_TUD_EXT.1 TSFVersionQuery

FPT_TUD_EXT.1.1

FPT_TUD_EXT.1.2

FPT_TUD_EXT.1.3

The TSF shall provide authorized users the ability to query the current version of theTOEfirmware/software.

The TSF shall provide authorized users the ability to query the currentversion of thehardwaremodelofthedevice.

ApplicationNote:Thecurrentversion of thehardwaremodel of the deviceis anidentifierthatissufficienttoindicate(intandemwithmanufacturer documentation)thehardwarewhichcomprisesthedevice.

The TSF shall provide authorized users the ability to query the currentversion of installed mobile applications.

ApplicationNote:Thecurrentversion of mobile applications is the name and published version number of each installed mobile application.

![](figures/p0096_fig0.png)

#### Evaluation Activities √

#### FPT_TUD_EXT.1

TheevaluatorshallestablishatestenvironmentconsistingoftheMobileDeviceandany supportingsoftwarethatdemonstratesusageofthemanagementfunctions.Thiscanbetest softwarefromthedeveloper,areferenceimplementationofmanagementsoftwarefromthe developer,orothercommerciallyavailablesoftware.TheevaluatorshallsetuptheMobile Deviceandtheothersoftwaretoexercisethemanagementfunctionsaccordingtotheprovided guidance documentation.

TherearenoTSSevaluationactivitiesforthiscomponent.

Therearenoguidanceevaluationactivitiesforthiscomponent.

- ·Test102:UsingtheAGDguidanceprovided,theevaluator shalltestthattheadministrator andusercanquery:

- oThecurrentversionoftheTSFoperatingsystemandanyfirmwarethatcanbeupdated separately

- oThehardwaremodeloftheTSF

- oThecurrentversionofallinstalledmobileapplications

Theevaluatormustreviewmanufacturerdocumentationtoensurethatthehardwaremodel identifierissufficienttoidentifythehardwarewhichcomprisesthedevice.

## FPT_TUD_EXT.2TSFUpdateVerification

FPT_TUD_EXT.2.1

software and [selection:[assignment: other processor system software], no otherprocessorsystemsoftware]usinga digital signatureverifiedbythe

Application Note: The digital signature mechanism is implemented in accordance with FCS_COP.1.1/SIGN.

At this time,this requirement does notrequire verification of software updates to the software operating outside the ApplicationProcessor.

Any change, via a supported mechanism, to software residing in non-volatile storage is deemed a software update.Thus,this requirement applies toTSF softwareupdatesregardlessofhowthesoftwarearrivesorisdeliveredtothe


<a id="page-97"></a><!-- page:97 -->

## FPT_TUD_EXT.2.2

#### FPT_TUD_EXT.2.3

device.This includes over-the-air (OTA) updates as well as partition images containingsoftwarewhichmaybedeliveredtothedeviceoverawiredinterface.

TheTSFshall[selection:never update,updateonlybyverified software]the TSFbootintegrity[selection:key,hash ].

ApplicationNote:Thekey orhashupdatedvia thisrequirementis used for verifyingsoftwarebeforeexecutioninFPT_TST_EXT.2/PREKERNEL.Thekey or hash is verified as a part of the digital signature on an update, and the software which performs the update of thekey or hash is verified by FPT_TST_EXT.2/PREKERNEL.

updates[selection:isvalidated toapublickeyin theTrust AnchorDatabase, matches animmutablehardwarepublickey].

ApplicationNote:TheST author mustindicate themethod bywhich the signingkeyforsystemsoftwareupdatesislimitedand,ifselected in FPT_TUD_EXT.2.3, must indicate how this signing key is protected by the hardware.

If certificates areused,certificates arevalidatedforthepurpose of software updates in accordance with FIA_X509_EXT.1 and should be selected in FIA_X509_EXT.2.1.Additionally,FPT_TUD_EXT.4 must beincluded in the ST.

### Evaluation Activities√

## FPT_TUD_EXT.2 TSS

TheevaluatorshallverifythattheTSSsectionoftheSTdescribesallTSFsoftwareupdate mechanismsforupdatingthesystemsoftware.Theevaluatorshallverifythatthedescription failsiftheverificationfails.Theevaluatorshallverifythatallsoftwareandfirmwareinvolvedin updating theTSFisdescribed and,if multiplestages andsoftware areindicated,thatthe signatureverificationoftheupdateareidentified.

TheevaluatorshallverifythattheTSSdescribesthemethodbywhichthedigitalsignatureis verifiedandthatthepublickeyusedtoverifythesignatureiseitherhardware-protectedoris validatedtochaintoapublickeyintheTrustAnchorDatabase.Ifhardware-protectionis selected,theevaluatorshallverifythatthemethodofhardware-protectionisdescribedandthat theST authorhasjustifiedwhy thepublickeymaynotbemodifiedby unauthorizedparties.

[conditional]IftheSTauthorindicatesthatsoftwareupdatestosystemsoftwarerunningon otherprocessorsisverified,theevaluatorshallverifythattheseotherprocessorsarelistedin theTsSandthatthedescriptionincludesthesoftwareupdatemechanismfortheseprocessors, ifdifferentthantheupdatemechanismforthesoftwareexecutingontheApplicationProcessor.

[conditional]IftheSTauthorindicatesthatthepublickeyisusedforsoftwareupdatedigital validationaccordingtoFIA_X509_EXT.1andacheckfortheCodeSigningpurposeinthe extendedKeyUsage.

Therearenoguidanceevaluationactivitiesforthiscomponent.

Theevaluatorshallverifythatthedeveloperhasprovidedevidencethatthefollowingtestswere performedforeachavailableupdatemechanism:

- ·Test103:Thetestershalltrytoinstallanupdatewithoutthedigitalsignatureandshall verifythatinstallationfails.Thetestershallattempttoinstallanupdatewithdigital signature,andverifythatinstallationsucceeds.

- verifythatinstallationfails.Thetestershallattempttoinstallanupdatesignedwith the allowedkeyandverifythatinstallationsucceeds.

- ·Test105:[conditional]Thetestershalldigitallysigntheupdatewithaninvalidcertificate andverifythatupdateinstallationfails.Thetesterattempttoinstallanupdatethatwas digitallysigned usingavalidcertificate and a certificatethat containsthepurpose and verifythattheupdateinstallationsucceeds.

- ·Test1o6:[conditional]Thetestershallrepeatthesetestforthesoftwareexecutingoneach processorlistedinthefirstselection.Thetestershallattempttoinstallanupdatewithout thedigitalsignatureandshallverifythatinstallationfails.Thetestershallattempttoinstall


<a id="page-98"></a><!-- page:98 -->

## FPT_TUD_EXT.3ApplicationSigning

FPT_TUD_EXT.3.1

The TSF shall verify mobile application software using a digital signature mechanismpriortoinstallation.

Application Note: This requirement does not necessitate an X.509v3 certificate or certificatevalidation.X.509v3certificates and certificatevalidation are addressed in FPT_TUD_EXT.5.1.

![](figures/p0098_fig0.png)

### Evaluation ActivitiesV

## FPT_TUD_EXT.3

TheevaluatorshallverifythattheTSSdescribeshowmobileapplicationsoftwareisverifiedat installation.Theevaluatorshallensurethatthismethodusesadigitalsignature.

Therearenoguidanceevaluationactivitiesforthiscomponent.

EvaluationActivityNote:Thefollowingtestdoesnothavetobetestedusingthecommercial application store.

- ·Test107:Theevaluatorshallwrite,orthedeveloper shallprovideaccessto,anapplication. The evaluatorshall trytoinstall thisapplicationwithoutadigitallysignature andshall verifythatinstallationfails.Theevaluatorshallattempttoinstalladigitallysigned application,andverifythatinstallationsucceeds.

## 5.1.9 Class:TOE Access (FTA)

## FTA_SSL_EXT.1TSF-andUser-initiatedLockedState

FTA_SSL_EXT.1.1

FTA_SSL_EXT.1.2

FTA_SSL_EXT.1.3

The TSF shall transition to alocked state after a time interval ofinactivity.

TheTSFshall transition to alockedstate afterinitiationby eithertheuser or the administrator.

The TSF shall,upon transitioning to the locked state,perform the following operations:

- ·Clearing or overwriting display devices,obscuring the previous contents;

- ·[assignment:Otheractionsperformedupontransitioningto thelocked state].

ApplicationNote:The time interval of inactivity is configured using FMT_SMF.1 function 2.The user/administrator-initiated lock is specified in FMT_SMF.1 function 6.

![](figures/p0098_fig1.png)

### EvaluationActivitiesV

## FTA_SSL_EXT.1

TheevaluatorshallverifytheTSSdescribestheactionsperformedupontransitioningtothe locked state.

TheevaluationshallverifythattheAGDguidancedescribesthemethodofsettingtheinactivity interval andof commanding a lock.Theevaluator shallverify thattheTSSdescribesthe informationallowedtobedisplayedtounauthorizedusers.

- ·Test1o8:TheevaluatorshallconfiguretheTSFtotransitiontothelockedstateafteratime ofinactivity(FMT_SMF.1)according totheAGDguidance.Theevaluatorshallwaituntil the TSFlocksandverifythatthedisplayisclearedoroverwrittenandthattheonlyactions allowedinthelockedstateareunlocking thesession and thoseactionsspecifiedin FIA_UAU_EXT.2.


<a id="page-99"></a><!-- page:99 -->

- ·Test1o9:TheevaluatorshallcommandtheTSFtotransitiontothelockedstateaccording totheAGDguidanceasboththeuserandtheadministrator.Theevaluatorshallwaituntil theTSFlocksandverifythatthedisplayisclearedoroverwrittenandthattheonlyactions allowedinthelockedstateareunlockingthesessionandthoseactionsspecifiedin FIA_UAU_EXT.2.

#### FTA_TAB.1DefaultTOEAccessBanners

FTA_TAB.1.1

Before establishing a user session,the TSF shall display an advisory warning messageregardingunauthorizeduseoftheTOE.

ApplicationNote:Thisrequirementmaybemetwiththe configuration of eithertextor animagecontainingthetextofthedesiredmessage.TheTSFmust minimally display this information at startup,but may also display the information at every unlock. The banner is configured according to FMT_SMF.1 function 36.

![](figures/p0099_fig0.png)

#### EvaluationActivities

#### FTA_TAB.1

TheTSSshalldescribewhenthebannerisdisplayed.

Therearenoguidanceevaluationactivitiesforthiscomponent.

Theevaluatorshallalsoperformthefollowingtest:

- ·Test11o:Theevaluatorfollowstheoperationalguidancetoconfigureanoticeandconsent warningmessage.TheevaluatorshallthenstartuporunlocktheTSF.Theevaluatorshall verifythatthenoticeandconsentwarningmessageisdisplayedineachinstancedescribed in the TSS.

## 5.1.10Class:TrustedPath/Channels(FTP)

#### FTP_ITC_EXT.1TrustedChannelCommunication

FTP_ITC_EXT.1.1

The TSF shall use

- ·802.11-2012in accordance with the[PP-ModuleforWirelessLAN Clients, version 1.0],

- ·802.1Xinaccordancewiththe[PP-ModuleforWirelessLANClients, version 1.0],

- EAP-TLSin accordancewiththe[PP-ModuleforWirelessLAN Clients, version 1.0],

- ·Mutually authenticated TLSin accordancewith[theFunctionalPackagefor Transport Layer Security(TLS),version 1.1]

### and [selection:

- ·IPsecinaccordancewiththePP-ModuleforVirtualPrivateNetwork(VPN) Clients,version2.4

- ·mutuallyauthenticatedDTLSasdefinedintheFunctionalPackagefor TransportLayerSecurity(TLS),version1.1

- ·HTTPS

] protocols toprovide a communication channel between itself and another trusted IT product that islogically distinctfrom other communication channels, provides assured identification of its end points,protects channel data from disclosure,and detects modification ofthe channel data.

ApplicationNote:Theintentofthemandatoryportion of the above requirementisto use thecryptographicprotocolsidentified in therequirement toestablishandmaintainatrustedchannelbetweentheTOEandanaccess point, VPN Gateway,or other trusted IT product.

The ST author must list which trusted channel protocols are implemented by the Mobile Device.

The TSF must be validated against thePP-Module forWireless LAN Clients, version 1.0 to satisfy the mandatory trusted channels of 802.11-2012,802.1X, and EAP-TLS.


<a id="page-100"></a><!-- page:100 -->

FTP_ITC_EXT.1.2

FTP_ITC_EXT.1.3

Tosatisfythemandatorytrustedchannelof TLSandifmutuallyauthenticated DTLS is selected,the TSF must be validated against theFunctionalPackage for TransportLayerSecurity(TLS),version 1.1,with the followingselections made:

- ·FCS_TLS_EXT.1:

- oEither TLS orDTLS is selected as appropriate

- oClientisselected

- ·FCS_TLSC_EXT.1.1 or FCS_DTLSC_EXT.1.1 (as appropriate):

- hash functions allowed in FCS_COP.1.

- oMutualauthenticationmustbeselected

- ·FCS_TLSC_EXT.1.3 or FCS_DTLSC_EXT.1.3 (as appropriate):

- oWithno exceptions is selected.

If the ST author selects IPsec,the TSF must be validated against thePP-Module for Virtual Private Network (VPN) Clients, version 2.4.

AppendixB-Selection-based Requirements contains the requirements for implementingeachoftheotheroptionaltrustedchannelprotocols.TheST authormustincludethesecurityfunctionalrequirementsforthetrustedchannel protocol selected in FTP_ITC_EXT.1 in the mainbody of the ST.

Assured identification of endpointsisperformed according tothe authentication mechanismsusedbythelistedtrustedchannelprotocols.

Validation Guidelines:

Rule #13

Rule #14

TheTSF shall permit theTSF toinitiate communication via the trusted channel.

TheTSFshallinitiatecommunicationviathetrustedchannelforwirelessaccess point connections,administrative communication,configured enterprise connections,and[selection:OTA updates,no other connections].

![](figures/p0100_fig0.png)

#### Evaluation Activities√

#### FTP_ITC_EXT.1

TheevaluatorshallexaminetheTSStodeterminethatitdescribesthedetailsoftheTOE connectingto accesspoints,VPNGateways,andothertrustedITproductsinterms ofthe proceduresthatmightnotbereflectedinthespecifications.Theevaluatorshallalsoconfirm thatallprotocolslistedintheTSSarespecifiedandincludedintherequirementsintheST.

IfOTAupdatesareselected,theTSSshalldescribewhichtrustedchannelprotocolisinitiatedby theTOEandisusedforupdates.

Theevaluatorshallconfirmthattheoperationalguidancecontainsinstructionsforestablishing theconnectiontoaccesspoints,VPN Gateways,andothertrustedITproducts.

Theevaluatorshallalsoperformthefollowingtestsforeachprotocollisted:

- ·Test111:Theevaluatorshallensure,foreachcommunicationchannelwithanauthorizedIT entity,thechanneldataarenotsentinplaintextandthataprotocolanalyzeridentifiesthe trafficastheprotocolundertesting.

- ·Test112:[conditional]IfIPsecisselected,theevaluatorshallensurethattheTOEisableto initiatecommunicationswithaVPNGateway,settinguptheconnectionsasdescribedin theoperationalguidanceandensuringthatcommunicationissuccessful.

- ·Test113:[conditionaljifOTAupdatesareselected,theevaluatorshalltriggeranupdate s successful.

- ensurethattheTOEisabletoinitiatecommunicationswithatrustedITproductusingthe protocol,settinguptheconnectionasdescribedintheoperationalguidanceandensuring thatthecommunicationissuccessful.


<a id="page-101"></a><!-- page:101 -->

### 5.1.l1ToESecurityFunctionalRequirementsRationale

The following rationale provides justification for each security objective for the TOE, showing that the SFRs are suitabletomeet and achievethe securityobjectives:

| Objective | Addressed by | Rationale |
| --- | --- | --- |
| O.PROTECTED COMMS | FCS_CKM.1 | FCS_CKM.1 supports the objective by defining the key generation algorithms that are used for protected communications. |
|  | FCS_CKM.2/UNLOCKED | FCS_CKM.2/UNLOCKED supports the objective by defining thekey establishment algorithms that are used for protected communications. |
|  | FCS_COP.1/ENCRYPT | FCS_COP.1/ENCRYPT supports the objective by requiringtheTSFtoimplementsymmetricencryption algorithms that are used in support of protected communications. |
|  | FCS_COP.1/HASH | FCS_COP.1/HASH supports the objective by requiring the TSF to implement hash algorithms that are used in support of protected communications. |
|  | FCS_COP.1/SIGN | FCS_COP.1/SIGN supports the objective by requiring the TSF to implement digital signature algorithms that areused insupport ofprotected communications. |
|  | FCS_COP.1/KEYHMAC | FCS_COP.1/KEYHMAC supports the objective by requiring the TSF to implement HMAC algorithms that areusedinsupportofprotectedcommunications. |
|  | FCS_DTLSC_EXT.1 (TLS Package) | FCS_DTLSC_EXT.1 supports the objective by defining theTOE'simplementationof DTLSasaclientifthis protocol is used for protected communications. |
|  | FCSDTLSC_EXT.2(TLS Package) | FCS_DTLSC_EXT.2 supports the objective by defining the TOE'simplementation of mutually-authenticated DTLS as a client if this protocol is used for protected communications. |
|  | FCS_HTTPS_EXT.1 | FCS_HTTPS_EXT.1 supports the objective by defining theTOE'simplementation ofHTTPSifthisprotocol is used for protected communications. |
|  | FCS_RBG_EXT.1 | FCS_RBG_EXT.1 supports the objective by requiring the TSF toimplement deterministicrandombit generation algorithms that are used in support of protected communications. |
|  | FCS_RBG_EXT.2 (Objective) | FCS_RBG_EXT.2 supports the objective by requiring the TSFtosavetheDRBGstatebetweenrebootstoensure availability of this service. |
|  | FCS_RBG_EXT.3 (Objective) | FCS_RBG_EXT.3 supports the objective by defining the TSF'simplementationoftheSP800-90APersonalization String for applications that require this. |
|  | FCS_SRV_EXT.1 | FCS_SRV_EXT.1 supports the objective by defining the cryptographic services that the TSF must make available to third-party applications, which includes those that cansupportprotected communications. |
|  | FCS_SRV_EXT.2 (Objective) | FCS_SRV_EXT.2 supports the objective by requiring the TSF to make keys in its secure key storage available for use in encryption and signing operations. |
|  | FCS_TLSC_EXT.1 (TLS Package) | FCS_TLSC_EXT.1 supports the objective by defining the TOE'simplementationofTLSas aclientforprotected communications. |
|  | FCS_TLSC_EXT.2(TLS Package) | FCS_TLSC_EXT.2 supports the objective by defining the TOE'simplementationofmutually-authenticated TLS as a clientforprotected communications. |
|  | FCS_TLSC_EXT.3(TLS Package) | FCS_TLSC_EXT.3 supports the objective by requiring the TSF to support the TLS signature algorithms extension as part of establishing TLS protected communications. |


<a id="page-102"></a><!-- page:102 -->

|  | FDP_BLT_EXT.1 (Objective) | FDP_BLT_EXT.1 supports the objective by limiting the applications that are authorized touse theBluetooth interface,which may include a trusted channel. |
| --- | --- | --- |
|  | FDP_IFC_EXT.1 | FDP_IFC_EXT.1 supports the objective by requiring the TSF tohave eitherits ownIPsecVPNclient orinterface that allows a third-party VPN client to be deployed on it. |
|  | FDP_STG_EXT.1 | FDP_STG_EXT.1 supports the objective by requiring the TSFtoimplementaprotectedkeystoragethatcanbe used toprotectpersistentkeys used for protected communicationsfrom disclosure. |
|  | FDP_UPC_EXT.1/APPS | FDP_UPC_EXT.1/APPS supports the objective by defining the protected communications channels that it allows third-party applications to invoke. |
|  | FDP_UPC_EXT.1/BLUETOOTH | FDP_UPC_EXT.1/BLUETOOTH supports the objective by defining theBluetooth interfaces that it allows third- party applications to invoke. |
|  | FIA_X509_EXT.1 | FIA_X509_EXT.1 supports the objective by defining the rules the TSF uses to determine if a presented X.509 certificate is valid. |
|  | FIA_X509_EXT.2 | FIA_X509_EXT.2 supports the objective by requiring the TSFtoenumerateitsusesofX.509certificates (including protected communications) and its behavior whenacertificate'srevocationstatusisundetermined. |
|  | FIA_X509_EXT.3 | FIA_X509_EXT.3 supports the objective by requiring the TSF to provide a certificate validation service to third- party applications. |
|  | FIA_X509_EXT.4 (Objective) | FIA_X509_EXT.4 supports the objective by defining the implementationofESTasamethodbywhichtheTSF can obtain anX.509certificateforits ownuse. |
|  | FIA_X509_EXT.5 (Objective) | FIA_X509_EXT.5 supports the objective by defining the implementation of Certificate RequestMessages as a methodbywhich theTSFcan obtainanX.509certificate for its own use. |
|  | FPT_BLT_EXT.1 (Objective) | FPT_BLT_EXT.1 supports the objective by requiring the TSF to disable certainBluetooth profiles when they are inactive such that explicit user authorization is required to re-enable them. |
|  | FTP_ITC_EXT.1 | FTP_ITC_EXT.1 supports the objective by defining the protected communications protocols that the TSF implements. |
| O.STORAGE | FCSCKM.2/LOCKED | FCS_CKM.2/LOCKED supports the objective by defining thekeyestablishmentmechanismusedforkeysthat protect data at rest when the TOE is in a locked state. |
|  | FCS_CKM_EXT.1 | FCS_CKM_EXT.1 supports the objective by defining the TOE's root encryption key that is used to protect data at rest. |
|  | FCS_CKM_EXT.2 | FCS_CKM_EXT.2 supports the objective by defining how the TSF creates data encryption keys that are used to protect data at rest. |
|  | FCS_CKM_EXT.3 | FCS_CKM_EXT.3 supports the objective by defining the key encryption keys the TOE uses to protect data at rest and how they are created. |
|  | FCS_CKM_EXT.4 | FCS_CKM_EXT.4 supports the objective by requiring the TSF to destroy keys and key material that could otherwisebe used to compromise data at rest. |
|  | FCS_CKM_EXT.5 | FCS_CKM_EXT.5 supports the objective by defining the mechanism the TSF uses to perform a wipe operation thatsecurelydestroysdataatrest. |
|  | FCS_CKM_EXT.6 | FCS_CKM_EXT.6 supports the objective by requiring the TSF to use secure salts when performing cryptographic operations that require them. |
|  | FCS_CKM_EXT.7 (Sel-Based) | FCS_CKM_EXT.7 supports the objective by ensuring that |


<a id="page-103"></a><!-- page:103 -->

O.CONFIG

|  | the TOE's root encryption key cannot be disclosed. |
| --- | --- |
| FCS_COP.1/ENCRYPT | FCS_COP.1/ENCRYPT supports the objective by defining a symmetric encryption/decryptionfunctionthat can be usedtoprotectdataatrest. |
| FCS_COP.1/HASH | FCS_COP.1/HASH supports the objective by defining a hash function that can be used to protect data at rest. |
| FCS_COP.1/SIGN | FCS_COP.1/SIGN supports the objective by defining a digitalsignaturefunctionthatcanbeusedtoprotect data at rest. |
| FCS_COP.1/KEYHMAC | FCS_COP.1/KEYHMAC supports the objective by defining an HMAC function that can be used to protect data at rest. |
| FCS_COP.1/CONDITION | FCS_COP.1/CONDITION supports the objective by defining a key derivation function that can be used to protect data at rest. |
| FCS_IV_EXT.1 | FCS_IV_EXT.1 supports the objective by ensuring that any IVs the TSF generates for AES keys are generated in an appropriate manner based on the relevant standards. |
| FCS_RBG_EXT.1 | FCS_RBG_EXT.1 supports the objective by defining random bit generation function that canbe used to protect data at rest. |
| FCS_STG_EXT.1 | FCS_STG_EXT.1 supports the objective by requiring the TSF to implement a hardware or software key store to protect key data at rest. |
| FCS_STG_EXT.2 | FCS_STG_EXT.2 supports the objective by defining the confidentiality mechanismused to protect stored key datafromunauthorizeddisclosure. |
| FCS_STG_EXT.3 | FCS_STG_EXT.3 supports the objective by defining the integritymechanismusedtoprotectstoredkeydata from unauthorized modification. |
| FDP_ACF_EXT.3 (Objective) | FDP_ACF_EXT.3 supports the objective by ensuring that the TSF does not permit write and execute permissions onstoreddatatobegranted simultaneously. |
| FDP_DAR_EXT.1 | FDP_DAR_EXT.1 supports the objective by requiring the TSF to encrypt all sensitive data using data encryption keys. |
| FDP_DAR_EXT.2 | FDP_DAR_EXT.2 supports the objective by requiring the TSFtoprovideamechanismtomarkdataassensitiveso that it can be subject to encryption. |
| FIA_UAU_EXT.1 | FIA_UAU_EXT.1 supports the objective by requiring the presentation of a valid authorization factor in order to decrypt sensitive data at rest. |
| FPT_KST_EXT.1 | FPT_KST_EXT.1 supports the objective by requiring the TSF to prevent the storage of plaintextkey data in readable non-volatile memory. |
| FPT_KST_EXT.2 | FPT_KST_EXT.2 supports the objective by requiring the TSF to prevent any transmission of plaintext key material outside of the TOE boundary. |
| FPT_KST_EXT.3 | FPT_KST_EXT.3 supports the objective by requiring the |
| FPT_JTA_EXT.1 | FPT_ JTA_EXT.1 supports the objective by requiring the TSF to enforce access controls againstJTAG so that this interface cannotbe usedto disclose data atrest. |
| FMT_MOF_EXT.1 | FMT_MOF_EXT.1 supports the objective by specifying the TSF management functions that an end user is authorized toperform. |
| FMT_SMF.1 | FMT_SMF.1 supports the objective by defining the TSF management functions and the users or roles that are authorized toinvokethem. |
| FMT_SMF_EXT.2 | FMT_SMF_EXT.2 supports the objective by defining the |


<a id="page-104"></a><!-- page:104 -->

|  |  | configuration actions that the TSFperforms automaticallyuponunenrollmentfrommobiledevice management. |
| --- | --- | --- |
|  | FTA_TAB.1 | FTA_TAB.1 supports the objective by requiring the TSF todisplayawarningbanner tousers thatgoverns authorized usage of the TOE. |
| O.AUTH | FIA_AFL_EXT.1 | FIA_AFL_EXT.1 supports the objective by defining the authenticationmechanisms that are subjecttolockout behavior and how the TSF handles repeated failed authentication attempts. |
|  | FIA_PMG_EXT.1 | FIA_PMG_EXT.1 supports the objective by defining the minimum quality threshold for passwords that the TSF must enforce. |
|  | FIA_TRT_EXT.1 | FIA_TRT_EXT.1 supports the objective by enforcing an authenticationthrottlingmechanismthatlimitstherate atwhichauthenticationattemptscanbemadetothe TOE. |
|  | FIA_UAU_EXT.1 | FIA_UAU_EXT.1 supports the objective by requiring the TSF to be provided with a valid password before access to protected data is granted. |
|  | FIA_ UAU_EXT.2 | FIA_UAU_EXT.2 supports the objective by defining the TOEfunctions thatcanbe accessed without authentication such thatall otherservices require authentication. |
|  | FIA_UAU_EXT.4 (Optional) | FIA_UAU_EXT.4 supports the objective by defining a secondaryauthenticationmechanismforEnterprise resources. |
|  | FIA_UAU.5 | FIA_UAU.5 supports the objective by defining all authentication factors the TSF supports and rules for howtheseauthenticationfactorsareusedtogainaccess to the TSF. |
|  | FIA_UAU.6/CREDENTIAL | FIA_UAU.6/CREDENTIAL supports the objective by requiring the TSF to re-authenticate users with their password prior to allowing them to change any other authentication data. |
|  | FIA_UAU.6/LOCKED | FIA_UAU.6/LOCKED supports the objective by requiring the TSF to re-authenticate users with avalid credential prior to allowing a locked device to be unlocked. |
|  | FIA_UAU.7 | FIA_UAU.7 supports the objective by ensuring that TSF does not disclose user authentication data as it is being input to the TOE. |
|  | FIA_X509_EXT.2 | FIA_X509_EXT.2 supports the objective by defining the functionsforwhichtheTSFusesX.509certificatesas an authenticationmechanism. |
|  | FTA_SSL_EXT.1 | FTA_SSL_EXT.1 supports the objective by requiring the TSFtoensurethatanidleusersessionisterminated after a given period of time. |
| O.INTEGRITY | FAU GEN.1 | FAU_GEN.1 supports the objective by requiring the TSF torecordactionsperformed againstittoestablisha record of potential malicious activity. |
|  | FAU_SAR.1 | FAU_SAR.1 supports the objective by requiring the TSF toprovideamechanismtoreviewthestoredauditdata so administrators can diagnose the root cause of malicious usage. |
|  | FAU_SEL.1 (Objective) | FAU_SEL.1 supports the objective by allowing the TSF to restrictthe audit records that are generated so that records unrelated to potential malicious usage can be suppressed. |
|  | FAU_STG.1 | FAU_STG.1 supports the objective by ensuring that a malicious user cannot tamper with audit records by modifying or deleting them. |
|  | FAU_STG.4 | FAU_STG.4 supports the objective by ensuring the |


<a id="page-105"></a><!-- page:105 -->

|  | availability of audit records. |
| --- | --- |
| FCS_COP.1/HASH | FCS_COP.1/HASH supports the objective by requiring theTSF toimplementhash algorithms thatcanbe used to assert and verify integrity. |
| FCS_COP.1/SIGN | FCS_COP.1/SIGN supports the objective by requiring the TSF toimplement digital signature algorithms that can be used to assert and verify integrity. |
| FDP_ACF_EXT.1 | FDP_ACF_EXT.1 supports the objective by requiring the TSF to maintain the integrity of its system services by limiting theentities thatcan access them. |
| FDP_ACF_EXT.3 (Objective) | FDP_ACF_EXT.3 supports the objective by requiring the TSFtoensurethatwritablefilescannotbeexecutedand viceversa,suchthatarbitrarycodeorscripts cannotbe executed to compromise the integrity of the TOE. |
| FPT_AEX_EXT.1 | FPT_AEX_EXT.1 supports the objective by requiring the TSF to implement ASLR to prevent a compromise of the TSF. |
| FPT_AEX_EXT.2 | FPT_AEX_EXT.2 supports the objective by requiring the TSF to enforce permissions against memory pages to prevent a compromise of the TSF. |
| FPT_AEX_EXT.3 | FPT_AEX_EXT.3 supports the objective by requiring the TSF to implement stack overflow protection to prevent a compromise of the TSF. |
| FPT_AEX_EXT.4 | FPT_AEX_EXT.4 supports the objective by requiring the TSF to enforce address space separation toprevent a compromise of the TSF. |
| FPT_AEX_EXT.5 (Objective) | FPT_AEX_EXT.5 supports the objective by requiring the TSF to implement ASLR to prevent a compromise of the TSF. |
| FPT_AEX_EXT.6 (Objective) | FPT_AEX_EXT.6 supports the objective by requiring the TSFtoensurethatwritablefilescannotbeexecutedand vice versa, such that arbitrary code or scripts cannot be executedtocompromisetheintegrityoftheTOE. |
| FPT _AEX_EXT.7 (Objective) | FPT_AEX_EXT.7 supports the objective by requiring the TSF to implement heap overflow protection to prevent a compromise of the TSF. |
| FPT_BBD_EXT.1 (Objective) | FPT_BBD_EXT.1 supports the objective by ensuring that isolationbetween the TOE'sbaseband processor and application processoris enforced so that access to the baseband processor is strictly controlled. |
| FPT NOT_EXT.1 | FPT_NOT_EXT.1 supports the objective by requiring the TSF to take some action to prevent its integrity in the event of various failure conditions. |
| FPT_NOT_EXT.2 (Objective) | FPT_NOT_EXT.2 supports the objective by requiring the TSF to makeits integrity verification values availablefor thepurposeofremoteattestation. |
| FPT_STM.1 | FPT_STM.1 supports the objective by ensuring accurate system time data is applied to audit logs. |
| FPT_TST_EXT.1 | FPT_TST_EXT.1 supports the objective by defining the self-tests that the TSF performs to validate its own integrity. |
| FPT_TST_EXT.2/PREKERNEL | FPT_TST_EXT.2/PREKERNEL supports the objective by requiring the TSF to verify the integrity of its bootchain prior to kernel load. |
| FPTTSTEXT.2/POSTKERNEL (Objective) | FPT_TST_EXT.2/POSTKERNEL supports theobjectiveby requiring the TSF to verify the integrity of stored executable code prior to its execution. |
| FPT_TST_EXT.3 (Sel-Based) | FPT_TST_EXT.3 supports the objective by requiring the TSF toblock code execution if its code signing certificate is invalid. |


<a id="page-106"></a><!-- page:106 -->

|  | FPT_TUD_EXT.1 | FPT_TUD_EXT.1 supports the objective by allowing users to determine the version of the TOE's hardware, software/firmware, and installed applications. |
| --- | --- | --- |
|  | FPT_TUD_EXT.2 | FPT_TUD_EXT.2 supports the objective by requiring the TSF to validate the integrity of software updates prior to installing them. |
|  | FPT_TUD_EXT.3 | FPT_TUD_EXT.3 supports the objective by requiring the TSF to validate the integrity of third-party applications prior to installing them. |
|  | FPT_TUD_EXT.4 (Sel-Based) | FPT_TUD_EXT.4 supports the objective by requiring the TSF toblockinstallation ofcodeifitsassociatedcode signing certificate is invalid. |
|  | FPT_TUD_EXT.5 (Objective) | FPT_TUD_EXT.5 supports the objective by specifying the X.509certificatethattheTSFusestoverifyapplications prior to their installation. |
|  | FPT_TUD_EXT.6 (Objective) | FPT_TUD_EXT.6 supports the objective by preventing theTSFfrombeingrolledbacktoanearlierversionthat may have known vulnerabilities that were subsequently patched. |
| O.PRIVACY | FDP_ACF_EXT.1 | FDP_ACF_EXT.1 supports the objective by enforcing restrictionsonservicesthatcouldcompromiseuser privacy if accessed inappropriately. |
|  | FDP _ACF _EXT.2 (Sel-Based) | FDP_ACF_EXT.2 supports the objective by requiring the TSF to provide separate user data stores for application groups so that the privacy of that data can be maintained. |
|  | FDP_BCK_EXT.1 (Objective) | FDP_BCK_EXT.1 supports the objective by allowing data tobe excluded from backup operations that could compromise user privacy if disclosed. |
|  | FMT_SMF.1 | FMT_SMF.1 supports the objective by requiring the TSF toimplementmanagementfunctionsthatcontrolthe extenttowhichuserdataiscollectedanddisseminated. |
|  | FMT_SMF_EXT.3 (Objective) | FMT_SMF_EXT.3 supports the objective by requiring the TSFtoidentifyitsauthorizedadministratorssothata userknowstheextenttowhichvariousadministrators have accessto the device. |

### 5.2SecurityAssuranceRequirements

TheSecurity Objectives inSection 4Security Objectiveswere constructed to address threats identified in Functional Requirements are a formal instantiation of the Security Objectives. The PP identifies the Security AssuranceRequirements(SARs)toframetheextenttowhichtheevaluatorassessesthedocumentation applicable for the evaluation and performs independent testing.

This section lists the set of SARsfrom CC part 3 that are required in evaluations against this PP.Individual EvaluationActivitiestobeperformedarespecifiedbothinSection5.1SecurityFunctionalRequirementsas well asinthis section.

The general model for evaluation of TOEs against STs written to conform to thisPPis as follows:

After the ST has been approved for evaluation,the ITSEF will obtain the TOE, supporting environmental IT, and the administrative/user guidesfor the TOE.TheITSEF is expected to perform actions mandated by the CommonEvaluationMethodology(CEM)fortheASEandALCSARs.TheITSEFalsoperformstheEvaluation ActivitiescontainedwithinSection5.1SecurityFunctionalRequirements,whichareintendedtobean intheTOE.TheEvaluationActivitiesthatarecapturedinSection5.1SecurityFunctionalRequirementsalso PP.

TheTOESecurityAssuranceRequirements areidentified in Table9.

*Table9:SecurityAssuranceRequirements*


<a id="page-107"></a><!-- page:107 -->

|  | Extended ComponentsDefinition (ASE_ECD.1) |
| --- | --- |
|  | Basic Functional Specification (ADV_FSP.1) |
| Guidance Documents (AGD) | Security Objectives for the Operational Environment(ASE_OBJ.1) |
|  | Stated Security Requirements (ASE_REQ.1) |
|  | Security Problem Definition (ASE_SPD.1) |
|  | TOE Summary Specification (ASE_TSS.1) |
| Development (ADV) |  |
|  | Operational User Guidance (AGD_OPE.1) |
|  | Preparative Procedures (AGD_PRE.1) |
| Life Cycle Support (ALC) | Labeling of the TOE (ALC_CMC.1) |
|  | TOE CM Coverage (ALC_CMS.1) |
| Tests (ATE) | Timely Security Updates (ALC_TSU_EXT) |
|  | Independent Testing - Sample (ATE_IND.1) |
|  | Vulnerability Assessment (AVA)Vulnerability Survey (AVA_VAN.1) |

## 5.2.1ClassASE:SecurityTarget

TheSTis evaluated asperASE activities defined in the CEMforASE_CCL.1,ASE_ECD.1,ASE_INT.1, ASE_OBJ.1,ASE_REQ.1,ASE_SPD.1,andASE_TSS.1.Inaddition,theremaybeEvaluationActivitiesspecified TSS that are specific to the TOE technology type.

### 5.2.2 Class ADV: Development

The designinformation about the TOE is contained in the guidance documentation available to the enduser public.

#### ADV_FSP.1BasicFunctionalSpecification

Thefunctional specification describes the TOE Security Functions Interface(TSFIs).It is not necessary tohave a formal or complete specification of these interfaces.Additionally,because TOEs conformingtothisPPwillnecessarilyhaveinterfacestotheOperationalEnvironmentthatarenot directly invokable by TOE users, there is little point specifying that such interfaces be described in and of themselves since only indirect testing of such interfaces may be possible.For this PP, the activities for this family should focus on understanding the interfaces presented in the TSS in responsetothefunctionalrequirementsandtheinterfacespresentedintheAGDdocumentation.No additional"functional specification"documentationis necessary to satisfy the evaluation activities specified.

Theinterfacesthatneed tobeevaluated arecharacterized throughtheinformationneeded to performthe evaluation activities listed,rather than as an independent,abstractlist.

### Developeractionelements:

ADV_FSP.1.1D

The developer shall provide a functional specification.

The developer shall provide a tracing from thefunctional specification to the SFRs.

ApplicationNote:Asindicatedintheintroductiontothissection,thefunctional specification is comprised of the information contained in the AGD_OPE, AGD_PRE,and the API informationthat is provided to application developers, including the APIs that require privilege to invoke.

Thedevelopermayreference awebsite accessibleto applicationdevelopers and the evaluator.The API documentation must include those interfaces required in this profile. The API documentation must clearly indicate to which products and versionseachavailablefunctionapplies.

The evaluation activities in the functional requirements point to evidence that should existinthe documentation and TSSsection;since these are directly associated with the SFRs, the tracing in element ADV_FSP.1.2D is implicitly already done and no additional documentation is necessary.

ADV_FSP.1.2D


<a id="page-108"></a><!-- page:108 -->

| ADV_FSP.1.1C | The functional specification shall describe the purpose and method of use for |
| --- | --- |
| ADV_FSP.1.2C | Thefunctionalspecificationshallidentifyallparametersassociatedwitheach SFR-enforcingandSFR-supportingTSFI. |
| ADV_FSP.1.3C | Thefunctional specification shallproviderationalefor theimplicit categorization of interfaces as SFR-non-interfering. |
| ADV_FSP.1.4C | The tracing shall demonstrate that the SFRs trace to TSFIs in the functional specification. |
| Evaluatoractionelements: | Evaluatoractionelements: |
| ADV_FSP.1.1E | The evaluator shall confirm that the information provided meets all requirements for content and presentation of evidence. |
| ADV_FSP.1.2E | completeinstantiationoftheSFRs. |

![](figures/p0108_fig0.png)

### Evaluation ActivitiesV

#### ADVFSP.1

TherearenospecificevaluationactivitiesassociatedwiththeseSARs,exceptensuringthe informationisprovided.Thefunctionalspecificationdocumentationisprovidedtosupportthe evaluationactivitiesdescribedinSection5.1SecurityFunctionalRequirements,andother activitiesdescribedforAGD,ATE,andAVASARs.Therequirementsonthecontentofthe functionalspecificationinformationisimplicitlyassessedbyvirtueoftheotherevaluation activitiesbeingperformed;iftheevaluatorisunabletoperformanactivitybecausethereis insufficientinterfaceinformation,thenanadequatefunctionalspecificationhasnotbeen provided.

### 5.2.3 Class AGD: Guidance Documentation

TheguidancedocumentswillbeprovidedwiththeST.GuidancemustincludeadescriptionofhowtheIT personnel verifies that the Operational Environment can fulfill its role for the security functionality. The documentation should be in an informal style and readable by the IT personnel.

Guidance must be provided for every operational environment that the product supports as claimed in the ST. This guidance includes:

- ·Instructions to successfully install the TSF in that environment

- ·Instructions tomanage the security of the TSF as a product and as a component of thelarger operational environment

- ·Instructions toprovide a protected administrative capability

### AGD_OPE.1OperationalUserGuidance

## Developeractionelements:

AGD_OPE.1.1D

Thedevelopershallprovideoperationaluserguidance.

ApplicationNote:The operationaluser guidancedoesnothavetobe contained in a single document. Guidance to users, administrators and application developers can be spread among documents or webpages.Where appropriate, the guidance documentation is expressed in the eXtensible Configuration

Ratherthanrepeatinformationhere,thedevelopershouldreviewtheevaluation activitiesfor this componentto ascertain thespecifics ofthe guidancethat the the preparation of acceptable guidance.

#### Contentandpresentationelements:

AGD_OPE.1.1C

Theoperationaluserguidanceshalldescribe,foreachuserrole,theuseraccessiblefunctions and privilegesthat should be controlledin a secure processing environment, including appropriate warnings.


<a id="page-109"></a><!-- page:109 -->

Application Note: User and administrator (e.g., MDM agent), and application developer are tobe considered in the definition of user role.

| AGD_OPE.1.2C | Theoperationaluserguidanceshalldescribe,foreachuserrole,howtousethe available interfaces provided by the TOE in a secure manner. |
| --- | --- |
| AGD_OPE.1.3C | The operational user guidance shall describe,for each user role,the available functions and interfaces, in particular all security parameters under the control of the user,indicating secure values as appropriate. |
| AGD_OPE.1.4C | The operational user guidance shall,for each user role,clearly present each type of security-relevant eventrelative tothe user-accessiblefunctions thatneed to be performed, including changing the security characteristics of entities under thecontroloftheTSF. |
| AGD_OPE.1.5C | The operational user guidance shall identify all possible modes of operation of the OS (including operation following failure or operational error), their |
| AGD_OPE.1.6C | The operational user guidance shall,foreachuserrole,describethe security measures tobe followed in order tofulfill thesecurity objectives for the operational environment as described in the ST. |
| AGD_OPE.1.7C | The operational user guidance shall be clear and reasonable. |

### Evaluator action elements:

AGD_OPE.1.1E

The evaluatorshall confirm that theinformationprovided meets all requirements forcontentandpresentationofevidence.

![](figures/p0109_fig0.png)

### Evaluation Activities

#### AGD_OPE.1

Someofthecontentsoftheoperationalguidanceareverifiedbytheevaluationactivitiesin Section5.1SecurityFunctionalRequirementsandevaluationoftheTOEaccordingtothe [CEM].Thefollowingadditionalinformationisalsorequired.

versionnumbers.Ifanythirdpartyvendorsarepermittedtoinstallapplicationsbeforepurchase bytheenduserorenterprise,theseapplicationsshallalsobelisted.

Theoperationalguidanceshallcontaininstructionsforconfiguringthecryptographicengine associatedwiththeevaluatedconfigurationoftheTOE.Itshallprovideawarningtothe administratorthatuseofothercryptographicengineswasnotevaluatednortestedduringthe CCevaluationoftheTOE.

The documentation mustdescribe theprocessforverifyingupdatestotheToEbyverifying a digitalsignature.Theevaluatorshallverifythatthisprocessincludesthefollowingsteps:

- ·Instructionsforobtaining theupdateitself.This shouldincludeinstructionsformaking the

- ·Instructionsforinitiatingtheupdateprocess,aswellasdiscerningwhethertheprocess wassuccessfulorunsuccessful.Thisincludesgenerationofthehash/digitalsignature.

TheTOEwill likelycontainsecurityfunctionalitythatdoesnotfallinthescopeofevaluation underthisPP.Theoperationalguidanceshallmakeitcleartoanadministratorwhichsecurity functionalityiscoveredbytheevaluationactivities.

### AGD_PRE.1PreparativeProcedures

## Developeractionelements:

AGD_PRE.1.1D

ThedevelopershallprovidetheTOE,includingitspreparativeprocedures.

ApplicationNote:Aswiththe operational guidance,thedevelopershould look to theevaluationactivities todetermine therequired contentwithrespect to preparative procedures.

#### Contentandpresentationelements:


<a id="page-110"></a><!-- page:110 -->

acceptance of the delivered TOE in accordance with the developer's delivery procedures.

AGD_PRE.1.2C

Thepreparativeprocedures shall describe all the stepsnecessaryforsecure installation of theTOE andfor thesecurepreparation of the operational environmentin accordancewith thesecurity objectivesforthe operational environmentasdescribedin theST.

#### Evaluatoractionelements:

AGD_PRE.1.1E

AGD_PRE.1.2E

Theevaluatorshallconfirm thattheinformationprovided meets allrequirements forcontentandpresentationofevidence.

TheevaluatorshallapplythepreparativeprocedurestoconfirmthattheOScan be prepared securely for operation.

![](figures/p0110_fig0.png)

#### EvaluationActivities

#### AGD_PRE.1

Asindicatedintheintroductionabove,therearesignificantexpectationswithrespectto the documentation—especiallywhenconfiguringtheoperationalenvironmenttosupportTOE functionalrequirements.Theevaluatorshallchecktoensurethattheguidanceprovidedforthe TOEadequatelyaddressesallplatformsclaimedfortheTOEintheST.

## 5.2.4 ClassALC:Life-cycleSupport

At the assurance level provided for TOEs conformant to this PP,life-cycle support is limited to end-uservisible aspects ofthelife-cycle,rather than an examination of the TOEvendor's development and configuration managementprocess.This is notmeant to diminish the critical role that a developer's practices playincontributingtotheoveralltrustworthinessofaproduct;rather,itisareflectionontheinformationto bemadeavailableforevaluation atthisassurancelevel.

#### ALC_CMC.1LabelingoftheTOE

This componentis targeted atidentifying theTOEsuch thatit canbedistinguished from other products or versions from the same vendor and can be easily specified when being procured by an end user.

## Developeractionelements:

ALC_CMC.1.1D

The developer shall provide the TOE and a reference for the TOE.

#### Contentandpresentationelements:

ALC_CMC.1.1C

TheTOEshallbelabeledwithauniquereference.

#### Evaluatoractionelements:

ALC_CMC.1.1E

Theevaluatorshallconfirmthattheinformationprovidedmeets allrequirements for contentandpresentationofevidence.

![](figures/p0110_fig1.png)

### Evaluation Activities

### ALC_CMC.1

TheevaluatorshallchecktheSTtoensurethatitcontainsanidentifier(suchasaproduct name/versionnumber)thatspecificallyidentifiestheversionthatmeetstherequirementsofthe ST.Further,theevaluatorshallchecktheAGDguidanceandTOEsamplesreceivedfortesting toensurethattheversionnumberisconsistentwiththatintheST.Ifthevendormaintainsa websiteadvertisingtheToE,theevaluatorshallexaminetheinformationonthewebsiteto

## ALC_CMS.1 TOE CM Coverage

s evaluationactivitiesarecoveredbytheevaluationactivitieslistedforALC_CMC.1.

### Developer action elements:

ALC_CMS.1.1D

The developershall provide a configuration listfor the TOE.


<a id="page-111"></a><!-- page:111 -->

#### Contentandpresentationelements:

ALC_CMS.1.1C

Theconfigurationlistshallincludethefollowing:theTOEitself;and the evaluationevidencerequiredbytheSARs.

ALC_CMS.1.2C

The configuration list shall uniquely identify the configuration items.

#### Evaluatoractionelements:

ALC_CMS.1.1E

Theevaluatorshallconfirmthattheinformationprovidedmeetsallrequirements for content and presentation of evidence.

limited totheinformationintheSTcoupledwiththeguidanceprovidedto administrators and users under the AGD requirements.By ensuring that the TOE isspecificallyidentifiedandthatthisidentificationis consistentin theSTandin

Life-cycle support is targeted aspects of the developer's life-cycle and instructions to providers of applications for the developer's devices,rather than anin-depth examination of the TSF manufacturer's development and configuration management process.This is not meant to diminish the critical rolethatadeveloper'spracticesplayincontributingtotheoverall trustworthinessofaproduct;rather,it's areflectionontheinformationtobe madeavailableforevaluation.

![](figures/p0111_fig0.png)

#### EvaluationActivities

#### ALC_CMS.1

Theevaluatorshallensurethatthedeveloperhasidentified(inpublic-facingdevelopment developingapplicationsforthedeveloper'splatform.Foreachofthesedevelopment environments,thedevelopershallprovideinformationonhowtoconfiguretheenvironmentto ensure that buffer overflow protection mechanismsin the environments are invoked (e.g., compilerandlinkerflags).Theevaluatorshallensurethatthisdocumentationalsoincludesan indicationofwhethersuchprotectionsareonbydefault,orhavetobespecificallyenabled.

TheevaluatorshallensurethattheTSFisuniquelyidentified(withrespecttootherproducts from theTSFvendor),and that documentationprovidedbythe developerin associationwiththe

## ALC_TSU_EXT.1TimelySecurityUpdates

This component requires the TOE developer,in conjunctionwith any other necessaryparties,to provide information as to how the end-user devices are updated to address security issues in a timely manner. The documentation describes the process of providing updates to the public from the time a securityflawisreported/discovered,tothetimeanupdateisreleased.Thisdescriptionincludes the available to the public.

## Developeractionelements:

ALC_TSU_EXT.1.1D

The developer shall provide a description in the TSSof how timely security updates are made to the TOE.

#### Contentandpresentationelements:

ALC_TSU_EXT.1.1C

ALC_TSU_EXT.1.2C

The description shall include theprocess for creating and deployingsecurity updates forthe TOE software.

Note:The software tobe described includes the operating systems of the application processor and thebaseband processor, as well as any firmware and applications.The process descriptionincludes the TOE developer processes as well as any third-party (carrier)processes.The process description includes each deployment mechanism (e.g., over-the-air updates, per-carrier updates, downloaded updates).

The description shall express the time window as the length of time,in days, between public disclosure of a vulnerability and the public availability of security updates to the TOE.


<a id="page-112"></a><!-- page:112 -->

ALC_TSU_EXT.1.3C

ALC_TSU_EXT.1.4C

Note:The total length of timemaybe presented as a summation of theperiods of time that each party (e.g., TOE developer, mobile carrier) on the critical path consumes. The time period until public availability per deployment mechanism maydiffer;eachis described.

The description shall include the mechanisms publicly available for reporting securityissuespertainingtotheTOE.

Note:The reporting mechanism could include web sites,email addresses, as well as a means to protect the sensitive nature of the report (e.g.,public keys that could be used to encrypt the details of a proof-of-concept exploit).

Thedescriptionshallincludewhereuserscanseekinformationaboutthe public vulnerabilities corrected by each update.

Note:The purpose of providing this information is so that users and enterprises can determine which devices are susceptible to publiclyknownvulnerabilities so that they canmake appropriate risk decisions, such as limiting access to enterpriseresourcesuntil updates areinstalled.

### Evaluatoractionelements:

ALC_TSU_EXT.1.1E

The evaluator shall confirm that the information provided meets all requirements forcontentandpresentationofevidence.

![](figures/p0112_fig0.png)

#### Evaluation Activities V

#### ALC_TSU_EXT.1

TheevaluatorshallverifythattheTSScontainsadescriptionofthetimelysecurityupdate processusedbythedevelopertocreateanddeploysecurityupdates.Theevaluatorshallverify thatthis description addresses theTOE OS,thefirmware,andbundled applications,each.The evaluatorshall alsoverifythat,inadditiontotheTOEdeveloper'sprocess,anycarrierorother third-partyprocessesarealsoaddressedinthedescription.Theevaluatorshallalsoverifythat eachmechanismfordeploymentofsecurityupdatesisdescribed.

Theevaluatorshallverifythat,foreachdeploymentmechanismdescribedfortheupdate process,theTSSlistsatimebetweenpublicdisclosureofavulnerabilityandpublicavailability of days.

Theevaluatorshallverifythatthisdescriptionincludesthepubliclyavailablemechanisms (includingeitheranemailaddressorwebsite)forreportingsecurityissuesrelatedtotheTOE. Theevaluatorshallverifythatthedescriptionofthismechanismincludesamethodfor website.

Theevaluatorshallverifythatthedescriptionincludeswhereuserscanseekinformationabout theavailabilityofnewsecurityupdatesincludingdetailsofthespecificpublicvulnerabilities correctedbyeachupdate.Theevaluatorshallverifythatthedescriptionincludestheminimum amountoftimethattheToEisexpectedtobesupportedwithsecurityupdates,and theprocess bywhichuserscanseekinformationaboutwhentheToEisnolongerexpectedtoreceive security updates.

### 5.2.5ClassATE:Tests

Testingisspecifiedforfunctionalaspectsofthesystemaswellasaspectsthattakeadvantageofdesign or implementationweaknesses.TheformerisdonethroughtheATE_INDfamily,whilethelatteristhroughthe AVA_VANfamily.Attheassurancelevel specifiedinthisPP,testingisbasedonadvertisedfunctionalityand interfaces with dependency on the availability of design information.One of the primary outputs of the evaluationprocessisthetestreportasspecifiedinthefollowingrequirements.

Since many of the APIs are not exposed at the userinterface (e.g., touch screen),the ability to stimulate the necessaryinterfacesrequires a developer'stestenvironment.This test environmentwill allow the evaluator, for example,to access APIs and view file system information that is not available on consumer Mobile Devices.

#### ATE_iND.1IndependentTesting-Conformance

TestingisperformedtoconfirmthefunctionalitydescribedintheTSSaswellastheadministrative (including configuration and operational) documentation provided. The focus of the testing is to confirm that the requirements specified in Section5.1 SecurityFunctional Requirements being met, although some additional testing is specified for SARs inSection5.2SecurityAssurance Requirements.The Evaluation Activities identify the additional testing activities associated with these components.The evaluator produces a test report documentingthe planfor and results of testing,as well as coverage arguments focused on theplatform/TOE combinationsthat are claiming conformance to this PP.


<a id="page-113"></a><!-- page:113 -->

#### Developeractionelements:

ATE_IND.1.1D

Thedevelopershall providetheTOEfortesting.

#### Contentandpresentationelements:

ATE_IND.1.1C

TheTOEshallbesuitablefortesting.

#### Evaluatoractionelements:

ATE_IND.1.1E

Theevaluatorshall confirmthat theinformationprovidedmeets allrequirements forcontentandpresentationofevidence.

ATE_IND.1.2E

The evaluatorshall test a subset of the TSF to confirm that the TSFoperates as specified.

![](figures/p0113_fig0.png)

#### EvaluationActivities

#### ATE_IND.1

Theevaluatorshallprepareatestplanandreportdocumentingthetestingaspectsofthe thisPP'sEvaluationActivities.Whileitisnotnecessarytohaveonetest casepertestlistedin an evaluationactivity,theevaluatormustdocumentinthetestplanthateachapplicabletesting

Thetestplanidentifiestheplatformstobetested,andforthoseplatformsnotincludedinthe testplanbutincludedintheST,thetestplanprovidesajustificationfornottestingthe platforms.Thisjustificationmustaddressthedifferencesbetweenthetestedplatformsandthe untestedplatforms,andmakeanargumentthatthedifferencesdonotaffectthetestingtobe performed.Itisnotsufficienttomerelyassertthatthedifferenceshavenoaffect;rationalemust beprovided.Ifallplatforms claimedintheSTaretested,thennorationaleisnecessary.

Thetestplandescribesthecompositionofeachplatformtobetested,andanysetupthatis necessarybeyondwhatiscontainedintheAGDdocumentation.Itshouldbenotedthatthe evaluatorisexpectedtofollowtheAGDdocumentationforinstallationandsetupofeach platformeitheraspartofatestorasastandardpre-testcondition.Thismayincludespecialtest drivers ortools.Foreachdriverortool,anargument(notjustanassertion)shouldbeprovided thatthedriverortoolwillnotadverselyaffecttheperformanceofthefunctionalitybytheTOE cryptographicalgorithmsimplementedbythisenginearethosespecifiedbythisPPandusedby thecryptographicprotocolsbeingevaluated(IPsec,TLS/HTTPS,SSH).

Thetestplanidentifieshigh-leveltestobjectivesaswellasthetestprocedurestobefollowedto achievethoseobjectives.Theseproceduresincludeexpectedresults.Thetestreport(which couldjustbeanannotatedversionofthetestplan)detailstheactivitiesthattookplacewhenthe testprocedureswereexecuted,andincludestheactualresultsofthetests.This shallbea cumulativeaccount,soiftherewasatestrunthatresultedinafailure;afixinstalled;andthena successfulre-run ofthetest,thereportwould showa"fail"and"pass"result(and the supporting details),and not just the"pass"result.

## 5.2.6ClassAVA:VulnerabilityAssessment

For the current generation of this protection profile,the evaluationlabis expected to survey open sources to discover what vulnerabilities have been discovered in these types of products.In most cases,these vulnerabilitieswill require sophisticationbeyond that of abasic attacker.Until penetration tools are created anduniformlydistributedtotheevaluationlabs,theevaluatorwillnotbeexpectedtotestforthese vulnerabilitiesintheTOE.Thelabswillbeexpectedtocommentonthelikelihoodofthesevulnerabilities given the documentation provided by the vendor.This information will be used in the development of penetration testing tools and for the development of future protectionprofiles.

## AVA_VAN.1VulnerabilitySurvey

### Developeractionelements:

AVA_VAN.1.1D

The developershall providetheTOEfor testing.

#### Contentandpresentationelements:

AVA_VAN.1.1C


<a id="page-114"></a><!-- page:114 -->

TheTOEshallbesuitablefor testing.

## Evaluatoractionelements:

AVA_VAN.1.1E

AVA_VAN.1.2E

The evaluator shall confirm thatthe information provided meets all requirements forcontentandpresentationofevidence.

Theevaluatorshallperformasearchofpublicdomainsourcestoidentify potential vulnerabilities in the TOE.

ApplicationNote:PublicdomainsourcesincludetheCommonVulnerabilities

AVA_VAN.1.3E

The evaluatorshall conductpenetrationtesting,based on theidentifiedpotential vulnerabilities,todeterminethattheTOEisresistanttoattacksperformedby an attackerpossessingBasicattackpotential.

![](figures/p0114_fig0.png)

### Evaluation Activities √

#### AVAVAN.1

Theevaluatorshallgenerateareporttodocumenttheirfindingswithrespecttothis requirement.Thisreportcouldphysicallybepartoftheoveralltestreportmentionedin ATE_IND,oraseparatedocument.Theevaluatorperformsasearchofpublicinformationtofind vulnerabilitiesthathavebeenfoundinmobiledevicesandtheimplementedcommunication protocolsingeneral,aswellasthosethatpertaintotheparticularTOE.Theevaluator documentsthesourcesconsultedandthevulnerabilitiesfoundinthereport.

Foreachvulnerabilityfound,theevaluatoreitherprovidesarationalewithrespecttoitsnonapplicability,ortheevaluatorformulatesatest(usingtheguidelinesprovidedinATE_IND)to confirmthevulnerability,ifsuitable.Suitabilityisdeterminedbyassessingtheattackvector neededtotakeadvantageofthevulnerability.Ifexploitingthevulnerabilityrequiresexpert skills and an electron microscope,forinstance,thenatestwould notbe suitable and an appropriatejustificationwouldbeformulated.


<a id="page-115"></a><!-- page:115 -->

## Appendix A - Optional Requirements

Asindicated intheintroductionto thisPP,thebaselinerequirements(those thatmustbeperformed bythe TOE) are contained in the body of this PP. This appendix contains three other types of optional requirements that may be included in the ST, but are not required in order to conform to this PP. However, applied the TOE implementing any function.If the TOE fulfills any of these requirements or supports a certain functionality,thevendoris encouraged toincludetheSFRsintheST,but arenotrequired inorder to conform to this PP.

The second type(A.2 ObjectiveRequirements)are objectiverequirements that describe security functionality notyetwidelyavailableincommercialtechnology.Therequirementsarenotcurrentlymandatedinthebody of thisPP,butwillbeincluded in thebaselinerequirementsinfutureversions of thisPP.Adoptionbyvendors isencouragedandexpectedassoon aspossible.

particular function.If the TOE fulfills any of these requirements, the vendor must either add the related SFR or disablethefunctionalityfor theevaluatedconfiguration.

## A.1StrictlyOptionalRequirements

### A.1.1 Class: Identification and Authentication (FiA)

## FIA_UAU_EXT.4 Secondary User Authentication

FIA_UAU_EXT.4.1

FIA_UAU_EXT.4.2

The TSF shall provide a secondary authenticationmechanismfor accessing shall control accessto theEnterprise application and shared resources and shall Enterprise applications and shared resources.

ApplicationNote:For theBYODuse case,Enterprise applications and data mustbeprotectedusingadifferentpasswordthantheuserauthenticationto gain access to the personal applications and data, if configured.

This requirement must be included in theST if the TOE implements a container Enterprise applications andresources.

The TSFshallrequire theuser topresent thesecondary authenticationfactor prior to decryption of Enterprise application data and Enterprise shared resource data.

ApplicationNote:The intent of this requirement is toprevent decryption of beforetheuserhasauthenticatedtothedeviceusingthesecondary authenticationfactor.Enterprise shared resource data consists of the FDP_ACF_EXT.2.1 selections.

![](figures/p0115_fig0.png)

### Evaluation ActivitiesV

### FIA_UAU_EXT.4.1

TherearenoTSSevaluationactivitiesforthiselement.

Therearenoguidanceevaluationactivitiesforthiselement.

separatelyperformedforthesecondaryauthenticationmechanism(inadditiontoactivities performedfortheprimaryauthenticationmechanism).Therequirementsare:

FIA_UAU.6/CREDENTIAL,FIA_UAU.6/LOCKED,FIAPMGEXT.1,FIA_TRTEXT.1,FIA_UAU.7, #21,and#36.

Additionally,FIA_AFL_EXT.1mustbemet,except thatinFIA_AFL_EXT.1.2theseparatetestis applicationdata andallEnterprisesharedresourcedata."


<a id="page-116"></a><!-- page:116 -->

#### FIAUAUEXT.4.2

TheevaluatorshallverifythattheTSSsectionoftheSTdescribes theprocessfordecrypting Enterpriseapplicationdataandsharedresourcedata.Theevaluatorshallensurethatthis processrequirestheusertoenteranAuthenticationFactorand,inaccordancewith FCS_CKM_EXT.3, derives a KEK which is used to protect the software-based secure key storage and(optionally)DEKsforsensitivedata,inaccordancewithFCS_STG_EXT.2.

Therearenoguidanceevaluationactivitiesforthiselement.

Therearenotestevaluationactivitiesforthiselement.

## A.2ObjectiveRequirements

### A.2.1 Class:SecurityAudit(FAU)

### FAU_SEL.1SelectiveAudit

FAU_SEL.1.1

TheTSFshallbeabletoselectthesetofeventstobeauditedfromthesetofall auditableeventsbasedonthefollowingattributes:[selection:

- ·[event type]

- ·[successofauditablesecurityevents

- ·failureofauditablesecurityevents

- ·[assignment:otherattributes]]

1.

ApplicationNote:Theintentof thisrequirementis toidentify allcriteriathat can be selected totrigger an audit event.This canbe configured through an interfaceontheTSFfor auser oradministrator toinvoke.FortheST author,the assignmentisused tolistanyadditionalcriteriaor"none".

![](figures/p0116_fig0.png)

#### EvaluationActivities

### FAU_SEL.1

TherearenoTSSevaluationactivitiesforthiscomponent.

Theevaluatorshallreviewtheadministrativeguidancetoensurethattheguidanceitemizesall eventtypes,aswellasdescribesallattributesthataretobeselectableinaccordancewiththe requirement,toincludethoseattributeslistedintheassignment.Theadministrativeguidance shallalsocontaininstructionsonhowtosetthepre-selectionaswellasexplainthesyntax(if present)for multi-valuepre-selection.Theadministrative guidance shall aiso identify those audit recordsthatarealwaysrecorded,regardlessoftheselectioncriteriacurrentlybeingenforced.

Theevaluatorshallalsoperformthefollowingtests:

- ·Test115:Foreachattributelistedintherequirement,theevaluatorshalldeviseatestto showthatselectingtheattributecausesonlyauditeventswiththatattribute(orthosethat arealwaysrecorded,asidentifiedintheadministrativeguidance)toberecorded.

- ·Test116:[conditional]IftheTSFsupportsspecificationofmorecomplexauditpre-selection criteria(e.g.,multipleattributes,logicalexpressionsusingattributes)thentheevaluator shalldevisetestsshowingthatthiscapabilityiscorrectlyimplemented.Theevaluatorshall also,inthetestplan,provideashortnarrativejustifyingthesetoftestsasrepresentative andsufficienttoexercisethecapability.

## A.2.2Class:CryptographicSupport(FcS)

#### FCS_RBG_EXT.2RandomBitGeneratorStatePreservation

FCS_RBG_EXT.2.1

The TSF shall save the state ofthe deterministicRBG at power-off,and shall use this state as input to the deterministicRBG atstartup.


<a id="page-117"></a><!-- page:117 -->

ApplicationNote:Thecapability to add thestate saved atpower-off asinput to the RBGprevents an RBG that is slow to gather entropyfrom producing the protections provided when the state is stored (or a requirement for any such protection), it is assumed that the state is'known', and therefore cannot contributeentropytotheRBG,butcanintroduceenoughvariationthatthe initialRBGvaluesarenotpredictableandexploitable.

![](figures/p0117_fig0.png)

#### EvaluationActivities

### FCS_RBG_EXT.2

TheevaluationactivityforthisrequirementiscapturedintheRBGdocumentationforAppendix F-EntropyDocumentationAndAssessment.Theevaluatorshallverifythatthedocumentation describeshowthestateisgeneratedsoastobeavailableforthenextstartup,howthestateis usedasinputtotheDRBG,andanyprotectionmeasuresusedforthestatewhiletheTOEis powered off.

Therearenoguidanceevaluationactivitiesforthiscomponent.

Therearenotestevaluationactivitiesforthiscomponent.

## FCS_RBG_EXT.3SupportforPersonalizationString

FCS_RBG_EXT.3.1

TheTSFshallallowapplicationstoadddatatothedeterministicRBGusingthe PersonalizationStringasdefinedinSP800-90A.

ApplicationNote:As specifiedinSP800-90A,theTSF mustnotcount data Thus,the TSF must not allow the only input to the RBG seed tobe from an application.

![](figures/p0117_fig1.png)

#### EvaluationActivities

#### FCS_RBG_EXT.3

TheevaluatorshallverifythatthisfunctionisincludedasaninterfacetotheRBGinthe documentationrequiredbyAppendixF-EntropyDocumentationAndAssessmentand thatthe behavioroftheRBGfollowingacalltothisinterfaceisdescribed.Theevaluatorshallalsoverify thatthedocumentationoftheRBGdescribestheconditionsofuseandpossiblevaluesforthe PersonalizationStringinputtotheSP800-90AspecifiedDRBG.

TherearenoTSSevaluationactivitiesforthiscomponent.

Therearenoguidanceevaluationactivitiesforthiscomponent.

- ·Test117:Theevaluatorshallwrite,orthedevelopershallprovide,anapplicationthatadds datatotheRBGviathePersonalizationString.Theevaluatorshallverifythattherequest succeeds.

## FCS_SRV_EXT.2 CryptographicKeyStorageServices

FCS_SRV_EXT.2.1

TheTSF shall provide a mechanismfor applications torequest the TSF to perform the following cryptographic operations: [

- ·AlgorithmsinFCS_COP.1/ENCRYPT

- ·AlgorithmsinFCS_COP.1/SIGN

Jbykeys stored in the securekey storage.

ApplicationNote:The TOEwill,therefore,berequired toperform cryptographic operations onbehalf of applications using thekeys stored in the TOE's securekeystorage.

![](figures/p0117_fig2.png)

#### EvaluationActivities


<a id="page-118"></a><!-- page:118 -->

#### FCS_SRV_EXT.2

TheevaluatorshallverifythattheAPIdocumentationforthesecurekeystorageincludesthe cryptographicoperationsbythestoredkeys.

TherearenoTSSevaluationactivitiesforthiscomponent.

Therearenoguidanceevaluationactivitiesforthiscomponent.

Theevaluatorshallwrite,orthedevelopershallprovideaccessto,anapplicationthatrequests cryptographicoperationsofstoredkeysbytheTSF.Theevaluatorshallverifythattheresults fromtheoperationmatchtheexpectedresultsaccordingtotheAPIdocumentation.The evaluatorshallusetheseAPIstotestthefunctionalityofthesecurekeystorageaccordingtothe EvaluationActivitiesinFCS_STG_EXT.1.

### A.2.3Class:UserDataProtection(FDP)

## FDP_ACF_EXT.3SecurityAttributeBasedAccessControl

FDP_ACF_EXT.3.1

[selection:filesstoredintheapplication'sprivatedatafolder,noexceptions].

![](figures/p0118_fig0.png)

### Evaluation ActivitiesV

#### FDP_ACFEXT.3

TherearenoTSSevaluationactivitiesforthiscomponent.

Therearenoguidanceevaluationactivitiesforthiscomponent.

EvaluationActivityNote:Thefollowingtestsrequirethedevelopertoprovideaccesstoatest platformthatprovidestheevaluatorwithtoolsthataretypicallynotfoundonconsumerMobile Device products.

- ·Test118:Theevaluatorshallwrite,orthedevelopershallprovide,anapplicationthat attemptstostoreafilewithbothwriteandexecutepermissions.Iftheselectionis"no exceptions",thentheevaluatorshallverifythatthisactionfailsandthatthepermissionson thefilearenotsimultaneouslywriteandexecute.Iftheselectionis"application'sprivate datafolder",thentheevaluatorshallensurethattheattempttostorethefileisoutsideof theapplication'sprivatedatafolder.

- ·Test119:Theevaluatorshalltraversethefilesystemexaminingthepermissiononeach TSFfiletoverifythatnofilehasbothwriteandexecutepermissionsset.Iftheselectionis "application'sprivatedatafolder",thenonlyfilesoutsideofthisfolderneedtobeexamined bytheevaluatorforthistest.

## FDP_BCK_EXT.1ApplicationBackup

FDP_BCK_EXT.1.1

The TSF shall provide a mechanism for applications to mark[selection:all application data, selected application data」to be excluded from device backups.

ApplicationNote:Devicebackupsinclude anymechanismbuiltinto the TOE that allows stored application data to be extracted over a physical port or sent over the network, but does not include any functionality implemented by a specific application itself if the application is not included in the TOE.Thelack of a public/documented API for performing backups,when a private/undocumented APIexists,is not sufficienttomeet this requirement.

### Evaluation Activities

#### FDP_BCK_EXT.1

TherearenoTSSevaluationactivitiesforthiscomponent.


<a id="page-119"></a><!-- page:119 -->

Therearenoguidanceevaluationactivitiesforthiscomponent.

Ifallapplicationdataisselected,theevaluatorshallinstallanapplicationthathasmarkedallof itsapplicationdatatobeexcludedfrombackups.Theevaluatorshallcausedatatobeplaced andverifythatthebackupfailsorthattheapplication'sdatawasnotincludedinthebackup.

Ifselected application datais selected,the evaluatorshall install an application that hasmarked selectedapplicationdatatobeexcludedfrombackups.Theevaluatorshallcausedatacovered by"selectedapplicationdata"tobeplacedintotheapplication'sstoragearea.Theevaluator shallattempttobackupthatselectedapplicationdataandverifythateitherthebackupfailsor thattheselecteddataisexcludedfromthebackup.

## FDP_BLT_EXT.1Limitation ofBluetoothDeviceAccess

FDP_BLT_EXT.1.1

The TSF shall limit the applications that may communicate with a particular pairedBluetooth device.

ApplicationNote:Notevery applicationwithprivilegestouseBluetoothshould bepermitted to communicatewitheverypairedBluetooth device.Forexample, connection may communicate with the device, orit may strictly tie the paired devicetothefirstapplicationthatmakesasocketconnectiontothedevice following initial pairing.Additionally,for more flexibility,the TSF may choose to provide theuser with away toselectwhich applicationson thedevicemay communicatewith or observe communicationswith each pairedBluetooth device.

![](figures/p0119_fig0.png)

#### EvaluationActivities

#### FDP_BLT_EXT.1

TheevaluatorshallensurethattheTSSdescribesthemechanismusedtopreventunrestricted accesstopairedBluetoothdevices(ortheircommunicationdata)byeveryapplicationwith accesstotheBluetoothsystemserviceontheTOE.Theevaluatorshallverifythatthismethod maycommunicatewiththepairedBluetoothdevice.

Theevaluatorshallverify that theAGDcontainsthestepstoconfigurewhich applications are allowedtocommunicatewithagivenBluetoothperipheral.

TheevaluatorshallestablishaBluetoothconnectionwithanyperipheral.Theevaluatorshall verifythatanapplicationthatisallowedtocommunicatewiththeBluetoothperipheralisableto andthatanapplicationthatisnotallowedtocommunicatewiththatBluetoothperipheralis unabletocommunicatewiththeperipheral.

### A.2.4Class:IdentificationandAuthentication(FlA)

## FIA_X509_EXT.4X509CertificateEnrollment

FIA_X509_EXT.4.1

FIA_X509_EXT.4.2

FIA_X509_EXT.4.3

FIA_X509_EXT.4.4

TheTSFshallusetheEnrollmentoverSecureTransport(EST)protocolas specifiedinRFC 7030 torequestcertificate enrollmentusing thesimple enrollmentmethoddescribed inRFC 7030Section4.2.

TheTSF shallbe capable of authenticatingEST requestsusing an existing certificate and corresponding private key as specified by RFC 7030 Section 3.3.2.

TheTSF shallbe capable of authenticatingEST requestsusingHTTPBasic Authentication with a username and password as specified by RFC 7030 Section 3.2.3.

The TSF shall perform authentication of theEST server using anExplicit Trust


<a id="page-120"></a><!-- page:120 -->

FIA_X509_EXT.4.5

FIA_X509_EXT.4.6

FIA_X509_EXT.4.7

FIA_X509_EXT.4.8

AnchorfollowingtherulesdescribedinRFC 7030,section3.6.1.

Application Note:EST also uses HTTPS as specified in FCS_HTTPS_EXT.1 to Database dedicated to EST operations is described as Explicit Trust Anchors in RFC7030.

inRFC7030Section4.4.

The TSF shall be capable of updating its EST-specific Trust Anchor Database using the "Root CA Key Update" process described in RFC 7030 Section 4.1.3.

TheTSFshallgenerateaCertificateRequestMessageforESTasspecifiedin RFC 2986 and be able toprovidethefollowing information in the request:public key and[selection:device-specificinformation,Common Name,Organization, OrganizationalUnit,Country].

Application Note:The publickey referenced is the public key portion of the public-private key pair generated by the TOE as specified in FCS_CKM.1.

TheTSFshallvalidatethechainofcertificatesfromtheRootCAcertificatein the TrustAnchorDatabase to theESTServer CAcertificateuponreceivingaCA CertificatesResponse.

![](figures/p0120_fig0.png)

### Evaluation Activities

#### FIA_X509_EXT.4

TherearenoTSSevaluationactivitiesforthiscomponent.

Theevaluatorshallchecktoensurethattheoperationalguidancecontainsinstructionson requestingcertificatesfromanESTserver,includinggeneratingaCertificateRequestMessage.

Theevaluatorshallalsoperformthefollowingtests.Othertestsareperformedinconjunction withtheevaluationactivitylistedinthePackageforTransportLayerSecurity.

- ·Test120:TheevaluatorshallusetheoperationalguidancetocausetheTOEtorequest certificateenrollmentfromanESTserverusingthesimpleenrollmentmethoddescribedin RFC7030Section4.2,authenticatingthecertificaterequesttotheserverusinganexisting certificateandprivatekeyasdescribedbyRFC7030Section3.3.2.Theevaluatorshall confirmthattheresultingcertificateissuccessfullyobtainedandinstalledintheTOEkey store.

- ·Test121:TheevaluatorshallusetheoperationalguidancetocausetheTOEtorequest certificateenrollmentfromanESTserverusingthesimpleenrollmentmethoddescribedin RFC7030Section4.2,authenticatingthecertificaterequesttotheserverusingausername andpasswordasdescribedbyRFC7030Section3.2.3.Theevaluatorshallconfirmthatthe

- ·Test122:TheevaluatorshallmodifytheESTservertoreturnacertificatecontaininga differentpublickeythanthekeyincludedintheToE'scertificaterequest.Theevaluator shallusetheoperationalguidancetocausetheTOEtorequestcertificateenrollmentfrom anESTserver.TheevaluatorshallconfirmthattheTOEdoesnotaccepttheresulting certificatesincethepublickeyintheissuedcertificatedoesnotmatchthepublickeyinthe certificaterequest.

- ·Test123:TheevaluatorshallconfiguretheESTserveroruseaman-in-the-middletoolto DatabasebutnotitsEST-specificTrustAnchorDatabase.TheevaluatorshallcausetheTOE torequestcertificateenrollmentfromtheESTserver.Theevaluatorshallverifythatthe

- ·Test124:TheevaluatorshallconfiguretheESTserveroruseaman-in-the-middletoolto presentan invalidcertificate.The evaluatorshall cause theTOEto requestcertificate enrollmentfromtheESTserver.Theevaluatorshallverifythattherequestisnotsuccessful TheevaluatorshallconfiguretheESTserveroruseaman-in-the-middletooltopresenta certificatethatdoesnothavetheCMCRApurposeandverifythatrequeststotheEST serverfail.Thetestershallrepeatthetestusingavalidcertificateandacertificatethat


<a id="page-121"></a><!-- page:121 -->

- ·Test125:TheevaluatorshalluseapacketsniffingtoolbetweentheTOEandanESTserver. enrollmentfromanESTserver.TheevaluatorshallverifythattheESTprotocolinteraction expectedtodecrypttheconnectionbutratherobservethatthepacketsconformtotheTLS protocolformat.

- ·Test126:TheevaluatorshallusetheoperationalguidancetocausetheTOEtorequesta server-providedprivatekeyandcertificatefromanESTserver.Theevaluatorshallconfirm thattheresulting privatekey and certificate are successfully obtained and installed inthe TOE key store.

- ·Test127:TheevaluatorshallmodifytheESTserverto,inresponsetoaserver-provided privatekeyandcertificaterequest,returnaprivatekeythatdoesnotcorrespondwiththe publickeyinthereturnedcertificate.Theevaluatorshallusetheoperationalguidanceto confirmthattheTOEdoesnotaccepttheresultingprivatekeyandcertificatesincethe privatekeyandpublickeydonotcorrespond.

- ·Test128:Theevaluator shall configure theEST servertoprovidea"RootCAKeyUpdate" as describedinRFC7030Section4.1.3.TheevaluatorshallcausetheTOEtorequestCA certificatesfromtheESTserverandshallconfirmthattheEST-specificTrustAnchor Databaseisupdatedwiththenewtrustanchor.

- ·Test129:Theevaluatorshall configuretheESTservertoprovidea"RootCAKeyUpdate" asdescribedinRFC7030Section4.1.3,butshallmodifypartoftheNewWithOld Databaseisnotupdatedwiththenewtrust anchorsincethesignaturedidnotverify.

- ·Test130:TheevaluatorshallusetheoperationalguidancetocausetheTOEtogeneratea certificaterequestmessage.Theevaluatorshallcapturethegeneratedmessageandensure thatitconformstotheformatspecifiedbyRFC2986.Theevaluatorshallconfirmthatthe certificaterequestprovidesthepublickey andotherrequiredinformation,includingany necessaryuser-inputinformation.

## FIA_X509_EXT.5X.509CertificateRequests

FIA_X509_EXT.5.1

TheTSFshall generatea CertificateRequestMessage as specified inRFC 2986 [selection:device-specificinformation,CommonName,Organization, OrganizationalUnit,Country].

ApplicationNote: The publickey referenced in FIA_X509_EXT.5.1 is the public key portion of the public-private key pair generated by the TOE as specified in with the CA for the certificate request/response messages.

AsEnrollmentoverSecure Transport(EST)isanewstandard thathasnotyet beenwidelyadopted,thisrequirementisincludedasaninterimobjective requirement in order to allow developers to distinguish those products which have do have the ability to generate Certificate Request Messages but do not yet implement EST.

FIA_X509_EXT.5.2

The TSF shall validate the chain of certificates from the Root CA upon receiving theCACertificateResponse.

![](figures/p0121_fig0.png)

### Evaluation Activities √

#### FIA_X509_EXT.5

IftheSTauthorselects"device-specificinformation",theevaluatorshallverifythattheTSS containsadescriptionofthedevice-specificfieldsusedincertificaterequests.

Theevaluatorshallchecktoensurethattheoperationalguidancecontainsinstructions on generatingaCertificateRequestMessage.IftheSTauthorselects"CommonName", "Organization","OrganizationalUnit",or"Country",theevaluatorshallensure thatthis guidance includesinstructionsforestablishingthesefieldsbeforecreatingthecertificaterequest message.


<a id="page-122"></a><!-- page:122 -->

Theevaluatorshallalsoperformthefollowingtests:

- ·Test131:TheevaluatorshallusetheoperationalguidancetocausetheTOEtogeneratea certificaterequestmessage.Theevaluatorshallcapturethegeneratedmessageandensure thatitconformstotheformatspecified.Theevaluatorshallconfirmthatthecertificate requestprovidesthepublickey andotherrequiredinformation,including anynecessary user-inputinformation.

- ·Test132:Theevaluatorshalldemonstratethatvalidatingacertificateresponsemessage withoutavalidcertificationpathresultsinthefunctionfailing.Theevaluatorshallthen loadacertificateorcertificatesastrustedCAsneededtovalidatethecertificateresponse message,anddemonstratethatthefunctionsucceeds.Theevaluatorshallthendeleteone ofthecertificates,andshowthatthefunctionfails.

## A.2.5 Class:Security Management(FMT)

## FMT_SMF_EXT.3CurrentAdministrator

FMT_SMF_EXT.3.1

The TSF shall provide a mechanism that allowsusers toviewa list of currently administratoris authorizedtoperform.

![](figures/p0122_fig0.png)

### Evaluation Activities√

### FMT_SMF_EXT.3

TherearenoTSSevaluationactivitiesforthiscomponent.

Therearenoguidanceevaluationactivitiesforthiscomponent.

TheevaluatorshallcausetheTOEtobeenrolledintomanagement.Theevaluatorshallthen invokethismechanismandverifytheabilitytoviewthatthedevicehasbeenenrolled,andview

## A.2.6Class:ProtectionoftheTSF(FPT)

## FPT_AEX_EXT.5KernelAddressSpaceLayoutRandomization

FPT_AEX_EXT.5.1

FPT_AEX_EXT.5.2

The TSF shall provide address space layout randomization (ASLR) to the kernel.

The base address of any kernel-space memory mapping will consist of

ApplicationNote:The unpredictablebitsmaybeprovided by theTSF RBG(as specified in FCS_RBG_EXT.1).

![](figures/p0122_fig1.png)

### Evaluation ActivitiesV

#### FPTAEXEXT.5

TheevaluatorshallensurethattheTSSsectionoftheSTdescribeshowthebitsaregenerated andprovidesajustificationastowhythosebitsareunpredictable.

Therearenoguidanceevaluationactivitiesforthiscomponent.

EvaluationActivityNote:Thefollowingtestrequirethedevelopertoprovideaccesstoatest platformthatprovidestheevaluatorwithtoolsthataretypicallynotfoundonconsumerMobile Device products.

- ·Test133:TheevaluatorshallreboottheTOEsixtimes.Foreachofthesereboots,the evaluatorshallexaminememorymappinglocationsofthekernel.Theevaluatormust ensurethatforatleastfiverebootsthememorymappingsarenotplacedinthesame locationonbothdevices.


<a id="page-123"></a><!-- page:123 -->

### FPT_AEX_EXT.6WriteorExecuteMemoryPagePermissions

FPT_AEX_EXT.6.1

The TSF shall prevent write and execute permissions frombeing simultaneously granted to any page of physical memory [selection:with no exceptions, [assignment:specificexceptions]].

Application Note:Memory used for just-in-time (JIT) compilation is anticipated exception is permitted.It is expected that the memorymanagement unit will transition the system to a non-operational state if any violation is detected in kernel memory space.

![](figures/p0123_fig0.png)

#### Evaluation Activities√

#### FPT_AEX_EXT.6

TheevaluatorshallensurethattheTSSdescribeshowtheoperatingsystemoftheapplication write and execute permissions on any page of memory(with only specified exceptions).The evaluator shallensure thattheTSsdescribeshowsuchprocessesareunabletorequestpages of memorywithsuchpermissions,andhowtheyareunabletochangepermissionstobothwrite andexecuteonanypagesalreadyallocatedtothem.

Therearenoguidanceevaluationactivitiesforthiscomponent.

Therearenotestevaluationactivitiesforthiscomponent.

### FPT_AEX_EXT.7HeapOverflowProtection

FPT_AEX_EXT.7.1

TheTSFshallincludeheap-basedbufferoverflowprotectionsintheruntime

ApplicationNote:Theseheap-basedbuffer overflowprotections areexpected to ensure the integrity of heapmetadata such as memory addresses or offsets recorded by the heap implementation to manage memory blocks. This includes chunkheaders,look-asidelists,andotherdatastructuresusedtotrackthestate andlocation of memoryblocksmanaged by theheap.

![](figures/p0123_fig1.png)

### Evaluation Activities√

### FPT_AEX_EXT.7

TheevaluatorshallverifythattheTSSenumeratestheheapimplementationsprovidedto userspaceprocesses.TheevaluatorshallensurethattheTSSlistsalltypesofheapmetadata andidentifieshow theintegrityofeachtypeofmetadataisensured.Theevaluatorshallensure thattheTSSidentifiesallfieldswithineachtypeofmetadataandidentifieshowtheintegrityof thesefieldsisensured.TheevaluatorshallverifythattheTSSidentifiesthemannerinwhichan errorconditionisenteredwhenaheapoverflowisdetectedandtheresultingactionstakenby the TSF.

Therearenoguidanceevaluationactivitiesforthiscomponent.

Foreachheapimplementation,theevaluatorshallwrite,orthedevelopershallprovideaccess to,anapplication,whichallocatesmemoryfromtheheapandthenwritesarbitrarydata significantlybeyondtheendoftheallocatedbuffer.Theevaluatorshallattempttoexecutethis applicationandverifythatthewriteisnotallowed.

## FPT_BBD_EXT.1ApplicationProcessorMediation

FPT_BBD_EXT.1.1

The TSF shall prevent code executing on any baseband processor (BP) from

> [!NOTE]
> ApplicationNote:Theseresourcesinclude:

- ·Volatile and non-volatile memory


<a id="page-124"></a><!-- page:124 -->

- ·Control of and data from integrated and non-integrated peripherals (e.g. USB controllers,touch screen controllers,LCD controller, codecs)

- ·Control of and data from integrated and non-integrated I/O sensors (e.g. sensors)

Mobile devices arebecoming increasingly complex having an application baseband processors thathandle cellular andother wirelessnetwork connectivity.

- ·The application processor within most modern Mobile Devices is a system on a chip (SoC) that integrates, for example, CPU/GPU cores and memory interface electronics into a single,power-efficient package.

- ·Baseband processors are becoming increasingly complex themselves delivering voice encoding alongside multiple independent radios (LTE, WiFi, Bluetooth, FM, GPS) in a single package containing multiple CPUs and DSPs.

Thus,thebasebandprocessorsintheserequirementsincludesuchintegrated SoCs and include anyradioprocessors(integratedor not)ontheMobileDevice.

All otherrequirementsmostly,exceptwherenoted,applytofirmware/software on the application processor, but future requirements (notably, all Integrity, processors andbasebandprocessors.

![](figures/p0124_fig0.png)

### Evaluation Activities √

### FPT_BBD_EXT.1

TheevaluatorshallensurethattheTSSsectionoftheSTdescribesatahighlevelhowthe processors on the Mobile Device interact,including which bus protocols they use to communicate,anyotherdevices operatingonthatbus(peripheralsandsensors),and identificationofanysharedresources.Theevaluatorshallverifythatthedesigndescribedinthe TSSdoesnotpermitanyBPsfromaccessinganyoftheperipheralsandsensorsorfrom accessingmainmemory(volatileandnon-volatile)usedbytheAP.Inparticular,theevaluator shallensurethatthedesignpreventsmodificationofexecutablememoryoftheAPbytheBP.

Therearenoguidanceevaluationactivitiesforthiscomponent.

Therearenotestevaluationactivitiesforthiscomponent.

#### FPT_BLT_EXT.1LimitationofBluetoothProfileSupport

FPT_BLT_EXT.1.1

TheTSFshalldisablesupportfor[assignment:listofBluetoothprofiles] Bluetooth profiles when they are not currentlybeing used by an application on theMobile Device,and shall require explicit user action to enable them.

ApplicationNote:SomeBluetoothservicesincurmore serious consequences if unauthorized remote devicesgain access tothem.Such services should be protectedbymeasureslikedisablingsupportforthe associatedBluetoothprofile unlessitisactivelybeingusedbyanapplicationontheMobileDevice(inorder to prevent discovery by a Service Discovery Protocol search), and then requiring be further appropriate to require additional user action before granting a remote deviceaccesstothatservice.

For example, it may be appropriate to disable the OBEX Push Profile until a user on the Mobile Device pushes a button in an application indicating readiness to transferanobject.Aftercompletionoftheobjecttransfer,supportfortheOBEX profile should be suspended until the next time the user requests its use.

![](figures/p0124_fig1.png)

#### Evaluation Activities

#### FPTBLTEXT.1

TheevaluatorshallensurethattheTSSlistsallBluetoothprofilesthataredisabledwhilenotin usebyanapplicationandwhichneedexplicituseractioninordertobecomeenabled.


<a id="page-125"></a><!-- page:125 -->

Therearenoguidanceevaluationactivitiesforthiscomponent.

Theevaluatorshallperformthefollowingtests:

- shallattempttodiscoveraserviceassociatedwitha"protected"Bluetoothprofile(as specifiedbytherequirement)on theTOEvia aServiceDiscoveryProtocolsearch.The evaluatorshallverifythattheservicedoesnotappearintheServiceDiscoveryProtocol searchresults.Next,theevaluatorshallattempttogainremoteaccesstotheservicefroma devicethatdoesnotcurrentlyhaveatrusteddevicerelationshipwiththeTOE.The evaluatorshallverifythatthisattemptfailsduetotheunavailabilityoftheserviceand profile.

- ·Test135:TheevaluatorshallrepeatTest1withadevicethatcurrentlyhasatrusteddevice relationshipwiththeTOEandverifythatthesamebehaviorisexhibited.

## FPT_NoT_EXT.2SoftwareIntegrityVerification

FPT_NOT_EXT.2.1

FPT_NOT_EXT.2.2

TheTSFshall[selection:audit,providetheadministratorwith]TSF-software integrityverificationvalues.

andtheseintegrity values aretypically called measurements.Theintegrity valuesarecalculatedfromhashesofcriticalmemoryandvalues,including executable code.TheST authormust selectwhether thesevalues arelogged as a part of FAU_GEN.1.1 or are provided to the administrator.

The TSF shall cryptographically sign all integrity verification values.

ApplicationNote:Theintentof thisrequirementis toprovideassuranceto the administratorthattheresponsesprovidedarefrom theTOEandhavenotbeen modified or spoofed by a man-in-the-middle such as a network-based adversary oramaliciousMDMAgent.

![](figures/p0125_fig0.png)

### Evaluation Activities

### FPT_NOT_EXT.2.1

TheevaluatorshallverifythattheTSSdescribeswhichcriticalmemoryismeasuredforthese integrityvaluesandhowthemeasurementisperformed(includingwhichToEsoftware performsthesegeneratesthesevalues,howthatsoftwareaccessesthecriticalmemory,and whichalgorithmsareused).

Iftheintegrityvaluesareprovidedtotheadministrator,theevaluatorshallverifythattheAGD guidancecontainsinstructionsforretrievingthesevaluesandinformationforinterpretingthem. Forexample,if multiplemeasurements aretaken,whatthosemeasurements areandhow changestothosevaluesrelatetochangesinthedevicestate.

EvaluationActivityNote:Thefollowingtestmayrequirethedevelopertoprovideaccesstoa testplatformthatprovidestheevaluatorwithtoolsthataretypicallynotfoundonconsumer MobileDeviceproducts.

Theevaluatorshallrepeatthefollowingtestforeachmeasurement:

- ·Test136:Theevaluatorshallbootthedeviceinanapprovedstateandrecord the thevalueviaanMDMAgent).Theevaluatorshallmodifythecriticalmemoryorvaluethat ismeasured.Theevaluatorshallbootthedeviceandverifythatthemeasurementchanged.

### FPT_NOT_EXT.2.2

TheevaluatorshallverifythattheTSSdescribeswhichkeytheTSFusestosigntheresponsesto queriesandthecertificateusedtoproveownershipofthekey,andthemethodofassociatingthe certificatewithaparticulardevicemanufacturerandmodel.

Therearenoguidanceevaluationactivitiesforthiscomponent.


<a id="page-126"></a><!-- page:126 -->

Theevaluatorshallperformthefollowingtest:

- ·Test137:Theevaluatorshallwrite,orthedevelopershallprovide,amanagement applicationthatquerieseithertheauditlogsorthemeasurements.Theevaluatorshall verifythattheresponsestothesequeriesaresignedandverifythesignaturesagainstthe TOE's certificate.

#### FPT_TST_EXT.2/POSTKERNELTSFIntegrityChecking(Post-Kernel)

FPT_TST_EXT.2.1/POSTKERNEL

TheTSFshallverifytheintegrity of[selection:all executablecode, [assignment:subsetofexecutablecode]]storedinmutablemediapriortoits executionthroughtheuseof[selection:adigitalsignatureusinganimmutable hardwareasymmetrickey,animmutablehardwarehashofanasymmetrickey, animmutablehardwarehash,adigitalsignatureusingahardware-protected asymmetrickey,hardware-protectedhash].

ApplicationNote:Allexecutablecodecoveredinthisrequirementisexecuted after thekernelisloaded.

If "all executable code in mutable media"is verified, implementation in hardware

Atthistime,theverificationofsoftwareexecutedonotherprocessorsstoredin mutable media is not required; however, it may be added in the first assignment. If all executable code (including bootloaders,kernel, device drivers,pre-loaded applications,user-loaded applications,and libraries)is verified,"all executable codestoredinmutablemedia"shouldbeselected.

![](figures/p0126_fig0.png)

## EvaluationActivities

#### FPTTSTEXT.2/POSTKERNEL

TherearenoTSSevaluationactivitiesforthiscomponent.

Therearenoguidanceevaluationactivitiesforthiscomponent.

TheevaluationactivityshallbecompletedinconjunctionwithFPT_TST_EXT.2/PREKERNELfor allexecutablecodespecified.

## FPT_TUD_EXT.5ApplicationVerification

FPT_TUD_EXT.5.1

verifiedby[selection:abuilt-inX.509v3certificate,aconfiguredX.509v3 certificate].

ApplicationNote:Thebuilt-in certificateisinstalledby themanufacturer either at time of manufacture or as a partof system updates.The configured certificate used to verify the signature is set according to FMT_SMF.1 function 33.

#### Evaluation Activities

### FPT_TUD_EXT.5

TheevaluatorshallverifythattheTSSdescribeshowmobileapplicationsoftwareisverifiedat installation.Theevaluatorshallensurethatthismethodusesadigitalsignaturebyacode signingcertificate.

Therearenoguidanceevaluationactivitiesforthiscomponent.

- ·Test138:Theevaluatorshallwrite,orthedevelopershallprovideaccess to,anapplication. Theevaluatorshalltrytoinstallthisapplicationwithoutadigitallysignatureandshall


<a id="page-127"></a><!-- page:127 -->

verifythatinstallationfails.Theevaluatorshallattempttoinstallanapplicationdigitally signedwithanappropriatecertificate,andverifythatinstallationsucceeds.

- ·Test139:Theevaluatorshalldigitallysigntheapplicationwithaninvalidcertificateand verifythatapplicationinstallationfails.Theevaluatorshalldigitallysigntheapplication witha certificatethatdoesnothavetheCodeSigningpurposeandverifythatapplication installationfails.ThistestmaybeperformedinconjunctionwiththeEvaluationActivities forFIA_X509_EXT.1.

- ·Test140:Ifnecessary,theevaluatorshallconfigurethedevicetolimitthepublickeysthat cansignapplicationsoftwareaccordingtotheAGDguidance.Theevaluatorshalldigitally thatapplicationinstallationfails.Theevaluatorshallattempttoinstallanapplication digitally signedwithan authorized certificate andverify that application installation succeeds.

## FPT_TUD_EXT.6 Trusted Update Verification

FPT_TUD_EXT.6.1

TheTSFshallverifythatsoftwareupdatestotheTSFareacurrentorlater version than the currentversion of theTSF.

Application Note: A later version has a larger version number. The method for distinguishing newer software versions from older versions is determined by the manufacturer.

![](figures/p0127_fig0.png)

## Evaluation ActivitiesV

### FPT_TUD_EXT.6

TheevaluatorshallverifythattheTSSdescribesthemechanismthatpreventstheTSFfrom installingsoftwareupdatesthatareanolderversionthatthecurrentlyinstalledversion.

Therearenoguidanceevaluationactivitiesforthiscomponent.

Theevaluatorshallrepeatthefollowingteststocoverallallowedsoftwareupdatemechanisms as describedintheTSS.Forexample,iftheupdatemechanismreplacesanentirepartition containingmanyseparatecodefiles,theevaluatordoesnotneedtorepeatthetestforeach individual file.

- ·Test141:Theevaluatorshallattempttoinstallanearlierversionofsoftware(as determinedbythemanufacturer).Theevaluatorshallverifythatthisattemptfailsby checkingtheversionidentifiersorcryptographichashes oftheprivilegedsoftwareagainst thosepreviouslyrecordedandcheckingthatthevalueshavenotchanged.

- ·Test142:Theevaluatorshallattempttoinstallacurrentorlaterversionandshallverify thattheupdatesucceeds.

### A.3Implementation-dependentRequirements

## A.3.1 Bluetooth

If the TOE includes Bluetooth hardware,thefollowing SFRs must be claimed: If this is implemented by the TOE, the following requirements must be included in the ST:

- FDP_UPC_EXT.1/BLUETOOTH

### A.3.1.1 Class: User Data Protection (FDP)

### FDP_UPC_EXT.1/BLUETOOTHInter-TSFUserDataTransferProtection(Bluetooth)

FDP_UPC_EXT.1.1/BLUETOOTH

The TSF shall provide a means for non-TSF applications executing on the TOE to use[

- ·BluetoothBR/EDRinaccordancewiththePP-ModuleforBluetooth,version 1.0,

#### and[selection:

- ·BluetoothLEinaccordancewiththePP-ModuleforBluetooth,version1.0

- ·nootherprotocol


<a id="page-128"></a><!-- page:128 -->

1]toprovide aprotected communicationchannel between thenon-TSF application and another IT product that is logically distinct from other communication channels,provides assured identification ofits end points, protects channel data from disclosure,and detects modification ofthe channel data. ApplicationNote:If the TOE includes Bluetoothhardware,this requirement mustbeincludedintheST.TheintentofthisrequirementisthatBluetooth BR/EDR and optionallyBluetooth LE is available for use byuser applications runningonthedeviceforuseinconnectingtodistant-endservicesthatarenot necessarilypartofthe enterpriseinfrastructure.TheST author mustlistwhich trusted channel protocols are implemented by theMobileDevicefor useby nonTSF apps. The TSF must be validated against requirements from thePP-Module for Bluetooth, version 1.0. It should be noted that the FTP_ITC_EXT.1 requires that

all TSF communications be protected using the protocols indicated in that listed in FTP_ITC_EXT.1.

FDP_UPC_EXT.1.2/BLUETOOTH TheTSFshallpermit thenon-TSFapplicationstoinitiatecommunicationvia the trustedchannel.

#### Evaluation Activities

![](figures/p0128_fig0.png)


<a id="page-129"></a><!-- page:129 -->

## Appendix B - Selection-based Requirements

As indicated in the introduction to this PP,the baseline requirements(those that must be performed by the TOE orits underlying platform)are contained in the body of this PP.There are additional requirements based on selectionsin the body of the PP:if certain selections are made,then additional requirementsbelow must be included.

## B.1 Class: Cryptographic Support (FcS)

## FCS_CKM_EXT.7 Cryptographic Key Support (REK)

Theinclusionofthisselection-basedcomponentdependsuponselectionin FCS_CKM_EXT.1.1.

FCS_CKM_EXT.7.1

A REKshall notbe abletoberead from or exported from thehardware.

Application Note: If mutable hardware is selected in FCS_CKM_EXT.1.1, selected in FCS_CKM_EXT.1.1 it implicitly meets FCS_CKM_EXT.7.

The lack of a public/documented API forimporting or exporting, when a private/undocumented API exists,is not sufficient to meet this requirement.

![](figures/p0129_fig0.png)

#### EvaluationActivities

### FCS_CKM_EXT.7

Theevaluationactivityforthiscomponentisperformedinconjunctionwiththeevaluation activity for FCS_CKM_EXT.1.

Therearenoguidanceevaluationactivitiesforthiscomponent.

Therearenotestevaluationactivitiesforthiscomponent.

### B.2Class:UserDataProtection(FDP)

FDP_ACF_EXT.2AccessControlforSystemResources

Theinclusionofthisselection-basedcomponentdependsuponselectionin FDP_ACF_EXT.1.2.

FDP_ACF_EXT.2.1

The TSF shall provide a separate[selection:address book,calendar,keystore, accountcredentialdatabase,[assignment:listofadditionalresources]]for accesstheresource.Exceptions may onlybe explicitly authorizedfor such sharingby[selection:theuser,theadministrator,no one].

Application Note: If groups of applications is selected in FDP_ACF_EXT.1.2, FDP_ACF_EXT.2mustbeincluded in theST.

### Evaluation Activities

### FDP_ACF_EXT.2

TherearenoTSSevaluationactivitiesforthiscomponent.

Therearenoguidanceevaluationactivitiesforthiscomponent.

Foreachselectedresource,theevaluatorshallcausedatatobeplacedintotheEnterprise group'sinstanceofthatsharedresource.Theevaluatorshallinstallanapplicationintothe Personalgroupthatattemptstoaccessthesharedresourceinformationandverifythatitcannot accesstheinformation.


<a id="page-130"></a><!-- page:130 -->

### B.3Class:ProtectionoftheTSF(FPT)

## FPT_TST_EXT.3TSFIntegrityTesting

Theinclusionofthisselection-basedcomponentdependsuponselectionin FIA_X509_EXT.2.1.

FPT_TST_EXT.3.1

TheTSF shall not execute code if the code signing certificateis deemed invalid.

ApplicationNote:Certificatesmay optionallybeusedforcodesigningfor integrity verification (FPT_TST_EXT.2.1/PREKERNEL).If code signing for integrity verification is selected in FIA_X509_EXT.2.1, FPT_TST_EXT.3 must be included in the ST.

Validityisdeterminedbythecertificatepath,theexpirationdate,andthe revocationstatusinaccordancewithRFC5280.

![](figures/p0130_fig0.png)

#### EvaluationActivitiesV

## FPT_TSTEXT.3

TherearenoTSSevaluationactivitiesforthiscomponent.

Therearenoguidanceevaluationactivitiesforthiscomponent.

TestingforthiscomponentisperformedinconjunctionwiththeEvaluationActivitiesfor FPT_TST_EXT.2.1/PREKERNEL.

### FPT_TUD_EXT.4TrustedUpdateVerification

Theinclusionofthisselection-basedcomponentdependsuponselectionin FIA_X509_EXT.2.1.

FPT_TUD_EXT.4.1

The TSF shall not install code if the code signing certificate is deemed invalid.

ApplicationNote:Certificates may optionally be used for code signing of system software updates(FPT_TUD_EXT.2.3) and of mobile applications (FPT_TUD_EXT.5.1). This element must be included in the ST if certificates are usedfor either updateelement.Ifeither codesigningforsystemsoftware updates or code signing for mobile applications is selected in FIA_X509_EXT.2.1, FPT_TUD_EXT.4 must be included in the ST.

Validity is determined by the certificatepath,the expiration date,and the revocation statusin accordancewithRFC5280.

![](figures/p0130_fig1.png)

### Evaluation Activities√

### FPT_TUD_EXT.4

TherearenoTsSevaluationactivitiesforthiscomponent.

Therearenoguidanceevaluationactivitiesforthiscomponent.

TestingforthiscomponentisperformedinconjunctionwiththeEvaluationActivitiesfor FPT_TUD_EXT.2andFPT_TUD_EXT.5.


<a id="page-131"></a><!-- page:131 -->

## Appendix C - Extended Component Definitions

This appendix contains the definitions for all extended requirements specified in the PP.

## C.1ExtendedComponentsTable

All extended components specified in thePParelistedin thistable:

*Table 10:Extended ComponentDefinitions*

### Functional Class

### Functional Components

| Class: Cryptographic Support (FCS) | FCS_CKM_EXT Cryptographic Key Management FCS_HTTPS_EXT HTTPS Protocol FCS_IV_EXTInitializationVector Generation FCS_RBG_EXTRandomBitGeneration FCS_SRV_EXT Cryptographic Algorithm Services FCS_STG_EXT Cryptographic Key Storage |
| --- | --- |
|  | Class:Identification and Authentication(FIA）FIA_AFL_EXT Authentication Failures FIA_PMG_EXT Password Management FIA_TRT_EXT Authentication Throttling FIA_UAU_EXTUserAuthentication FIA_X509_EXTX.509Certificates |
| Class: Protection of the TSF (FPT) | FPT_AEX_EXT Anti-Exploitation Capabilities FPT_BBD_EXT Baseband Processing FPT_BLT_EXT Limitation of Bluetooth Profile Support FPT_JTA_EXT JTAG Disablement FPT_KST_EXT Key Storage FPT_NOT_EXTSelf-TestNotification FPT_TST_EXT TSF Self Test FPT_TUD_EXT TSF Updates |
| Class: Security Management (FMT) | FMT_MOF_EXT Management of Functions in TSF FMT_SMF_EXT Specification of Management Functions |
| Class: TOE Access (FTA) | FTA_SSL_EXT Session Locking and Termination |
| Class: Trusted Path/Channels (FTP) | FTP_ITC_EXT Inter-TSF Trusted Channel |
| Class:User DataProtection (FDP) | FDP_ACF_EXT Access Control Functions FDP_BCK_EXT Application Backup FDP_BLT_EXT Limitation ofBluetoothDeviceAccess FDP_DAR_EXTData-at-RestEncryption FDP_IFC_EXTSubsetInformationFlow Control FDP_STG_EXT User Data Storage FDP_UPC_EXT Inter-TSF User Data Transfer Protection |

### C.2ExtendedComponentDefinitions

## C.2.1 Class:CryptographicSupport(FcS)

This PP defines the following extended components as part of the FCS class originally defined by CC Part 2:

## C.2.1.1 FCS_CKM_EXT CryptographicKey Management

## Family Behavior

This family defines requirements for management of cryptographic keys that are not addressed by FCS_CKM in CC Part 2.

## Component Leveling

![](figures/p0131_fig0.png)


<a id="page-132"></a><!-- page:132 -->

FCS_CKM_EXT.3, Cryptographic Key Generation, requires the TSF to generate and manage the strength of Key Encryption Keys (KEKs). FCS_CKM_EXT.4, Key Destruction, requires the TSF to be able to follow specified rules to destroy plaintext keying material and cryptographic keys when no longer needed. TSF data unreadable. FCS_CKM_EXT.6, Salt Generation, requires the TSF to generate salts in a specified manner. FCS_CKM_EXT.7, Cryptographic Key Support (REK), requires the TSF to prevent the reading or exporting of REKs.

## Management: FCS_CKM_EXT.1

There are no management activities foreseen.

## Audit:FCS_CKM_EXT.1

The following actions should be auditable if FAU_GEN Security audit data generation is included in the PP/ST:

·Generation of a REK.

## FCS_CKM_EXT.1 Cryptographic Key Support

Hierarchical to:No other components. Dependencies to:FCS_RBG_EXT.1 Random Bit Generation

## FCS_CKM_EXT.1.1

The TSF shall support [assignment: description of REKs]

## FCS_CKM_EXT.1.2

EachREKshallbehardware-isolatedfrom theOSontheTSFinruntime.

## FCS_CKM_EXT.1.3

Each REK shall be generated by an RBG in accordance with FCS_RBG_EXT.1.

### Management: FCS_CKM_EXT.2

### Audit:FCS_CKM_EXT.2

Therearenoauditableeventsforeseen.

## FCS_CKM_EXT.2 Cryptographic Key Random Generation

Hierarchical to: No other components. Dependencies to:FCS_RBG_EXT.1 Random Bit Generation

#### FCS_CKM_EXT.2.1

All DEKs shall be[assignment:generationmechanism]with entropy corresponding to the security

## Management: FCS_CKM_EXT.3

There are nomanagement activitiesforeseen.

### Audit:FCS_CKM_EXT.3

There areno auditable eventsforeseen.

## FCS_CKM_EXT.3 CryptographicKey Generation

Hierarchical to:No other components. Dependencies to: FCS_CKM.1 Cryptographic Key Generation FCS_COP.1 Cryptographic Operation FCS_RBG_EXT.1RandomBitGeneration

### FCS_CKM_EXT.3.1

TheTSF shall use[assignment: description of KEKs].

## FCS_CKM_EXT.3.2

The TSF shall generate all KEKs using one of the following methods:


<a id="page-133"></a><!-- page:133 -->

].

### Management:FCS_CKM_EXT.4

There arenomanagement activitiesforeseen.

### Audit:FCS_CKM_EXT.4

Therearenoauditableeventsforeseen.

### FCS_CKM_EXT.4KeyDestruction

> [!NOTE]
> Hierarchical to: No other components.
> Dependencies to:FCS_RBG_EXT.1 Random Bit Generation

## FCS_CKM_EXT.4.1

The TSF shall destroy cryptographic keys in accordance with the specified cryptographic key destruction methods:

- ·By clearing theKEKencrypting the targetkey

- ·In accordance with the following rules

- oForvolatilememory,the destructionshall be executed by a single direct overwrite[selection:

- oFor non-volatile EEPROM, the destruction shall be executed by a single direct overwrite consisting of a pseudo random pattern using the TSF's RBG (as specified in FCS_RBG_EXT.1), followed by a read-verify.

- oFor non-volatile flash memory,that is not wear-leveled, the destruction shall be executed [selection:byasingledirectoverwriteconsistingofzerosfollowedbyaread-verify,byablock erasethaterasesthereferencetomemorythatstoresdataaswellasthedataitself].

- oFor non-volatile flash memory, that is wear-leveled, the destruction shall be executed [selection:bya singledirect overwriteconsistingofzeros,byablockerase].

- oFor non-volatile memory other than EEPROM and flash,the destruction shall be executed by a singledirectoverwritewitharandompatternthatischangedbeforeeachwrite.

## FCS_CKM_EXT.4.2

The TSF shall destroy all plaintext keying material and critical security parameters when no longer needed.

#### Management:FCS_CKM_EXT.5

Thefollowing actions could be considered for themanagementfunctions inFMT:

- ·TSF wipe of protected data.

- ·TSF wipe of enterprise data.

### Audit: FCS_CKM_EXT.5

ThefollowingactionsshouldbeauditableifFAU_GENSecurityauditdatagenerationisincludedinthe PP/ST:

- ·Failure of the wipe.

### FCS_CKM_EXT.5TSFWipe

> [!NOTE]
> Hierarchical to:No other components.
> Dependencies to:FCS_RBG_EXT.1 Random Bit Generation

### FCS_CKM_EXT.5.1

The TSFshall wipe all protected data by[selection:

- ·CryptographicallyerasingtheencryptedDEKsortheKEKsinnon-volatilememorybyfollowingthe requirements in FCS_CKM_EXT.4.1

- ·OverwritingallPDaccordingtothefollowingrules:

- pseudo random pattern using the TSF's RBG (as specified in FCS_RBG_EXT.1, followed by a read-verify.

- oForflashmemory,thatisnotwear-leveled,thedestructionshallbeexecuted[selection:bya s thereferencetomemorythatstoresdataaswellasthedataitself].

- ·Derive theKEK from a Password Authentication Factor according to FCS_COP.1.1 and

### [selection:

- ·Generate theKEK using an RBG that meets this profile(as specified in FCS_RBG_EXT.1)

- ·CombinetheKEKfromotherKEKsinaway thatpreservestheeffectiveentropyofeachfactorby [selection:usinganXORoperation,concatenatingthekeysandusingaKDF(asdescribedinSP withanother]


<a id="page-134"></a><!-- page:134 -->

- oForflashmemory,thatiswear-leveled,thedestructionshallbeexecuted[selection:byasingle directoverwriteconsistingofzeros,byablockerase].

- oFor non-volatilememory otherthan EEPROM and flash,the destruction shall be executed bya singledirectoverwritewitharandompatternthatischangedbeforeeachwrite.

].

## FCS_CKM_EXT.5.2

The TSF shall perform a power cycle on conclusion of the wipe procedure.

### Management: FCS_CKM_EXT.6

There are no management activities foreseen.

### Audit:FCS_CKM_EXT.6

Therearenoauditableeventsforeseen.

## FCS_CKM_EXT.6SaltGeneration

> [!NOTE]
> Hierarchical to: No other components.

Dependencies to: FCS_RBG_EXT.1 Random Bit Generation

### FCS_CKM_EXT.6.1

The TSF shall generate all salts using an RBG that meets FCS_RBG_EXT.1.

## Management:FCS_CKM_EXT.7

There are no management activities foreseen.

## Audit: FCS_CKM_EXT.7

Therearenoauditableeventsforeseen.

## FCS_CKM_EXT.7 Cryptographic Key Support (REK)

> [!NOTE]
> Hierarchical to:No other components.

## FCS_CKM_EXT.7.1

A REK shall not be able to be read from or exported from the hardware.

## C.2.1.2 FCS_HTTPS_EXT HTTPS Protocol

## Family Behavior

This family defines requirements for implementation of the HTTPS protocol.

## Component Leveling

![](figures/p0134_fig0.png)

FCS_HTTPS_EXT.1, HTTPS Protocol, requires the TSF to implement the HTTPS protocol in accordance with the specified standard, using TLS, and notifying the application if invalid.

## Management: FCS_HTTPS_EXT.1

ThefollowingactionscouldbeconsideredforthemanagementfunctionsinFMT:

- ·Configuringwhethertoallowordisallowestablishmentof atrustedchannelifthepeerorserver certificateisdeemedinvalid.

## Audit:FCS_HTTPS_EXT.1

The following actions should be auditable if FAU_GENSecurity audit data generation is included in the PP/ST:

- ·Failureofthecertificatevaliditycheck.

### FCS_HTTPS_EXT.1HTTPSProtocol

Hierarchical to: No other components.

> [!NOTE]
> Dependenciesto:FIA_X509_EXT.1X.509ValidationofCertificates FMT_SMF.1 Specification of Management Functions

### FCS_HTTPS_EXT.1.1

The TSF shall implement the HTTPS protocol that complies with RFC 2818.


<a id="page-135"></a><!-- page:135 -->

### FCS_HTTPS_EXT.1.2

The TSF shall implement HTTPS using TLS as defined in[assignment:specification that defines TLS implementationrequirements].

### FCS_HTTPS_EXT.1.3

The TSF shall notify the application and [assignment: a response] if the peer certificate is deemed invalid.

### C.2.1.3FCS_IV_EXTInitializationVectorGeneration

## FamilyBehavior

## Component Leveling

![](figures/p0135_fig0.png)

FCS_IV_EXT.1, Initialization Vector Generation, requires the TSF to generate IVs in accordance with a set of approved modes.

## Management: FCS_IV_EXT.1

## Audit: FCS_IV_EXT.1

Therearenoauditableeventsforeseen.

#### FCS_IV_EXT.1InitializationVectorGeneration

Hierarchical to: No other components.

Dependencies to: No dependencies.

### FCS_IV_EXT.1.1

The TSF shall generateIVs in accordance with[assignment: standard or specification forIV generation].

### C.2.1.4FCS_RBG_EXTRandomBitGeneration

## FamilyBehavior

This family defines requirements for the generation of random bits.

## Component Leveling

![](figures/p0135_fig1.png)

FCS_RBG_EXT.1, Random Bit Generation, requires the TSF to generate random data with a certain amount ofentropyandinaccordancewithapplicablestandards.

FCS_RBG_EXT.2,Random Bit GeneratorStatePreservation,requires the TSF to save and restore the state of the RBG when powering off and starting up.

a DRBG input parameter.

#### Management:FCS_RBG_EXT.1

There are no management activities foreseen.

## Audit:FCS_RBG_EXT.1

The following actions should be auditable if FAU_GEN Security audit data generation is included in the PP/ST:

- ·Failure of the randomization process.

### FCS_RBG_EXT.1 RandomBit Generation

> [!NOTE]
> Hierarchical to:No other components.

Dependencies to: No dependencies.

## FCS_RBG_EXT.1.1

TheTSFshallperformalldeterministicrandombitgenerationservicesinaccordancewithNISTSpecial


<a id="page-136"></a><!-- page:136 -->

### FCS_RBG_EXT.1.2

The deterministic RBG shall be seeded by an entropy source that accumulates entropy from [assignment: listofsourcesofrandom]witha minimumof[assignment:number ofbits]ofentropy atleastequal to the greatest security strength (according to NIST SP 800-57) of the keys and hashes that it will generate.

### FCS_RBG_EXT.1.3

The TSF shall be capable of providing output of the RBG to applications running on the TSF that request random bits.

> [!NOTE]
> ### Management:FCS_RBG_EXT.2

There are no management activities foreseen.

## Audit:FCS_RBG_EXT.2

Therearenoauditableeventsforeseen.

#### FCS_RBG_EXT.2RandomBitGeneratorStatePreservation

> [!NOTE]
> Hierarchical to: No other components.
> Dependencies to:FCS_RBG_EXT.1 Random Bit Generation

## FCS_RBG_EXT.2.1

The TSF shall save the state of the deterministic RBG at power-off, and shall use this state asinput to the deterministic RBG at startup.

> [!NOTE]
> ## Management:FCS_RBG_EXT.3
> ### Audit:FCS_RBG_EXT.3

There areno auditable events foreseen.

## FCS_RBG_EXT.3Support forPersonalizationString

> [!NOTE]
> Hierarchical to: No other components.
> Dependencies to:FCS_RBG_EXT.1 Random Bit Generation

## FCS_RBG_EXT.3.1

The TSF shall allow applications to add data to the deterministic RBG using the Personalization String as definedinSP800-90A.

### C.2.1.5FCS_SRV_EXTCryptographicAlgorithmServices

## FamilyBehavior

This family defines requirements for the ability of the TOE to make its cryptographic operations available to non-TSFcomponents.

## Component Leveling

![](figures/p0136_fig0.png)

FCS_SRV_EXT.1, Cryptographic Algorithm Services, requires the TSF to have externally-accessible cryptographic services for making algorithm functions available to applications.

FCS_SRV_EXT.2, Cryptographic Key Storage Services, requires the TSF to support its stored keys being

> [!NOTE]
> ## Management: FCS_SRV_EXT.1

There are no management activities foreseen.

### Audit:FCS_SRV_EXT.1

Therearenoauditableeventsforeseen.

### FCS_SRV_EXT.1CryptographicAlgorithmServices

> [!NOTE]
> Hierarchicalto:Noother components.
> Dependencies to: FCS_CKM.1 Cryptographic Key Generation
> FCS_COP.1 Cryptographic Operation

## FCS_SRV_EXT.1.1


<a id="page-137"></a><!-- page:137 -->

The TSF shall provide a mechanism for applications to request the TSF to perform the following FCS_COP.1]

## Management:FCS_SRV_EXT.2

There are no management activities foreseen.

### Audit:FCS_SRV_EXT.2

Therearenoauditableeventsforeseen.

## FCS_SRV_EXT.2 Cryptographic Key Storage Services

> [!NOTE]
> Hierarchical to: No other components. Dependencies to:FCS_COP.1 Cryptographic Operation

## FCS_SRV_EXT.2.1

The TSF shall provide a mechanism for applications to request the TSF to perform the following cryptographic operations:[assignment:cryptographic operations definedbytheTSFinFCS_COP.1] by keys stored in the secure key storage.

### C.2.1.6FCS_STG_EXTCryptographicKeyStorage

## FamilyBehavior

confidentiality,and integrity protections.

## Component Leveling

![](figures/p0137_fig0.png)

FCS_STG_EXT.1, Cryptographic Key Storage, requires the TSF to implement a secure key storage and defines the access restrictions tobe enforced on this.

FCS_STG_EXT.2, Encrypted Cryptographic Key Storage, requires the TSF to implement confidentiality measures to protect the key storage.

FCS_STG_EXT.3, Integrity of Encrypted Key Storage, requires the TSF to implement integrity measures to protect the key storage.

### Management:FCS_STG_EXT.1

Thefollowingactions couldbeconsideredfor themanagementfunctionsinFMT:

- ·Importing keys or secrets into the secure key storage.

- ·Destroying imported keys or secrets in the secure key storage.

- secret

## Audit:FCS_STG_EXT.1

PP/ST:

- Import or destruction of key.

- ·Exceptions to use and destruction rules.

## FCS_STG_EXT.1 CryptographicKey Storage

Hierarchicalto:No other components.

> [!NOTE]
> Dependencies to:[FCS_CKM.1 Cryptographic Key Generation, or FDP_ITC.1 Import of User Data without Security Attributes,or FDP_ITC.2ImportofUserDatawithSecurityAttributes]

FMT_SMR.1 Security Roles

## FCS_STG_EXT.1.1

The TSF shall provide [assignment: storage medium] secure key storage for asymmetric private keys and [assignment:listofsecrets].

### FCS_STG_EXT.1.2

The TSF shall be capable of importing keys or secrets into the secure key storage upon request of [assignment:listofusers]and[assignment:listofothersubjects].


<a id="page-138"></a><!-- page:138 -->

### FCS_STG_EXT.1.3

[selection:theuser,theadministrator].

## FCS_STG_EXT.1.4

the key or secret. Exceptions may only be explicitly authorized by [selection:the user, the administrator, a common application developer].

### FCS_STG_EXT.1.5

The TSF shall allow only the application that imported the key or secret to request that the key or secret be destroyed. Exceptions may only be explicitly authorized by [assignment: list of subjects].

## Management:FCS_STG_EXT.2

There are no management activities foreseen.

#### Audit:FCS_STG_EXT.2

There are no auditable events foreseen.

## FCS_STG_EXT.2 Encrypted Cryptographic Key Storage

Hierarchical to: No other components.

Dependencies to:FCS_COP.1 Cryptographic Operation FCS_STG_EXT.1 Cryptographic Key Storage

### FCS_STG_EXT.2.1

The TSF shall encrypt all DEKs,KEKs,[assignment:any long-term trusted channelkey material] and [assignment:other secrets]byKEKs that are[assignment:protectionmechanism].

### FCS_STG_EXT.2.2

DEKs,KEKs,[assignment:anylong-term trusted channelkey material] and[selection:all softwarebased key storage, no other keys ] shall be encrypted using one of the following methods: [selection:

- ·usingaSP800-56Bkeyestablishmentscheme

- ·using AES in the[selection:Key Wrap(KW)mode,Key WrapwithPadding(KWP)mode,GCM, CCM,CBC mode ]

1.

## Management:FCS_STG_EXT.3

There are no management activities foreseen.

### Audit:FCS_STG_EXT.3

The following actions should be auditable if FAU_GEN Security audit data generation is included in the PP/ST:

- ·Failure to verify the integrity of stored key.

## FCS_STG_EXT.3IntegrityofEncryptedKeyStorage

Hierarchical to:No other components.

Dependencies to:FCS_COP.1 Cryptographic Operation FCS_STG_EXT.2 Encrypted Cryptographic Key Storage

### FCS_STG_EXT.3.1

The TSF shall protect the integrity of any encrypted DEKs and KEKs and [selection: long-term trusted channel key material,all software-basedkey storage,no otherkeys]by[selection:

- ·[selection:GCM,CCM,KeyWrap,KeyWrapwithPadding]cipher mode forencryption according to FCS_STG_EXT.2

- ·a keyed hash (FCS_COP.1) using a key protected bya key protected by FCS_STG_EXT.2

- ·a hash (FCS_COP.1) of the stored key that is encrypted by a key protected by FCS_STG_EXT.2

- ·a digital signature of the stored key using an asymmetric key protected according to FCS_STG_EXT.2

- ·animmediateapplicationofthekeyfordecryptingtheprotecteddatafollowedbyasuccessful

1.

### FCS_STG_EXT.3.2

The TSF shall verify the integrity of the [selection:hash,digital signature,MAC ]of the stored key prior to use of the key.


<a id="page-139"></a><!-- page:139 -->

### C.2.2Class:IdentificationandAuthentication(FlA)

This PP defines the following extended components as part of the FIA class originally defined by CC Part 2:

### C.2.2.1FIA_AFL_EXTAuthenticationFailures

### FamilyBehavior

This family defines requirements for authentication failure handling that are not addressed by the FIA_AFL family in CC Part 2.

## ComponentLeveling

![](figures/p0139_fig0.png)

FIA_AFL_EXT.1, Authentication Failure Handling, requires the TSF be able to manage unsuccessful authentication attempts and limit the number of attempts for each method.

## Management: FIA_AFL_EXT.1

Thefollowing actions could be considered for the managementfunctions in FMT:

- ·Configuration of authentication failure limit.

### Audit:FIA_AFL_EXT.1

The following actions should be auditable if FAU_GEN Security audit data generation is included in the PP/ST:

- ·Exceeding configured authentication failure limit.

## FIA_AFL_EXT.1 Authentication Failure Handling

> [!NOTE]
> Hierarchicalto:Noothercomponents.
> Dependencies to: FCS_CKM_EXT.5 TSF Wipe

FIA_UAU.1 Timing of Authentication

## FIA_AFL_EXT.1.1

TheTSFshall considerpassword and[assignment:listofacceptableauthenticationmechanisms]as critical authentication mechanisms.

## FIA_AFL_EXT.1.2

The TSF shall detectwhen a configurablepositiveinteger within[assignment:range of acceptable valuesforeachauthenticationmechanism]of[selection:unique,non-unique]unsuccessful authentication attempts occurrelated tolast successful authentication for each authentication mechanism.

## FIA_AFL_EXT.1.3

The TSF shall maintain the number of unsuccessful authentication attempts that have occurred upon power off.

## FIA_AFL_EXT.1.4

Whenthedefined numberofunsuccessful authentication attemptshasexceededthemaximumallowedfor a given authentication mechanism,all future authentication attempts willbelimited to other available authentication mechanisms,unless the given mechanism is designated as a critical authentication mechanism.

### FIA_AFL_EXT.1.5

Whenthedefinednumberofunsuccessfulauthenticationattemptsforthelastavailableauthentication mechanism orsinglecritical authenticationmechanismhasbeensurpassed,theTSFshallperform awipe ofallprotecteddata.

## FIA_AFL_EXT.1.6

The TSF shall increment the number of unsuccessful authentication attempts prior to notifying the user that the authentication was unsuccessful.

### C.2.2.2FIA_PMG_EXTPasswordManagement

## Family Behavior

This family defines requirements for the composition of password credentials.

## Component Leveling

![](figures/p0139_fig1.png)


<a id="page-140"></a><!-- page:140 -->

FIA_PMG_EXT.1,Password Management, requires the TSF to enforce characterlength and composition requirements for password credentials.

### Management: FIA_PMG_EXT.1

Thefollowingactions couldbeconsideredforthemanagementfunctionsinFMT:

- Configuring password policy.

### Audit:FIA_PMG_EXT.1

There areno auditable events foreseen.

### FIA_PMG_EXT.1 Password Management

Hierarchical to: No other components.

Dependencies to:FIA_UAU.1 Timing ofAuthentication

## FIA_PMG_EXT.1.1

The TSF shall support the following for the Password Authentication Factor:

- 1.Passwords shall be able tobe composed of any combination of [selection:upper and lower case letters,[assignment:acharactersetofatleast52characters]],numbers,andspecialcharacters: [selection: "!", "@", "#","$","%", "^", "&", "*", "", ")", [assignment: other characters] ];

- 2.Password length up to[assignment: an integer greater than or equal to 14] characters shall be supported.

## C.2.2.3 FIA_TRT_EXTAuthenticationThrottling

## FamilyBehavior

This family defines requirements for prevention of brute-force authentication attempts.

## ComponentLeveling

![](figures/p0140_fig0.png)

FIA_TRT_EXT.1,AuthenticationThrottling,requiresthe TSF tolimit authentication attemptsby number of attempts in a set amount of time.

### Management: FIA_TRT_EXT.1

### Audit: FIA_TRT_EXT.1

Therearenoauditableeventsforeseen.

### FIA_TRT_EXT.1AuthenticationThrottling

Hierarchical to: No other components.

Dependencies to: FIA_UAU.5 Multiple Authentication Mechanisms

### FIA_TRT_EXT.1.1

TheTSFshalllimitautomated userauthenticationattemptsby[selection:preventingauthenticationvia anexternalport,enforcingadelaybetweenincorrectauthenticationattempts]forallauthentication mechanismsselected inFIA_UAU.5.1.Theminimumdelayshallbesuchthatnomorethan10attempts can be attempted per 500 milliseconds.

### C.2.2.4FIA_UAU_EXTUserAuthentication

## Family Behavior

This family defines requirements for user authentication that are not addressed by FIA_UAU in CC Part 2.

## ComponentLeveling

![](figures/p0140_fig1.png)

protection until successful authentication has occurred.

FIA_UAU_EXT.2, Timing of Authentication, requires the TSF to prevent a subject's use of TOE until the user is authenticated.

FIA_UAU_EXT.4,Secondary User Authentication,requires the TSF to enforce the use of a secondary authenticationfactortoaccesscertainuserdata.


<a id="page-141"></a><!-- page:141 -->

### Management:FIA_UAU_EXT.1

#### Audit:FIA_UAU_EXT.1

There are no auditable events foreseen.

## FIA_UAU_EXT.1AuthenticationforCryptographicOperation

Hierarchical to:Noother components.

Dependencies to:FDP_DAR_EXT.1 Protected Data Encryption

FDP_DAR_EXT.2SensitiveDataEncryption

## FIA_UAU_EXT.1.1

The TSF shall require the user to present thePassword Authentication Factor prior to decryption of protected data and encrypted DEKs,KEKs and [selection:long-term trusted channel key material, all software-basedkey storage,nootherkeys] at startup.

### Management:FIA_UAU_EXT.2

The following actions could be considered for the management functions in FMT:

- ·Enabling/disabling display TSF notifications while in the locked state.

- ·Enabling/disabling bypass of local user authentication.

## Audit:FIA_UAU_EXT.2

PP/ST:

- ·Actionperformedbefore authentication.

#### FIA_UAU_EXT.2TimingofAuthentication

> [!NOTE]
> Hierarchical to: No other components.

Dependencies to: No dependencies.

## FIA_UAU_EXT.2.1

TheTSFshallallow[selection:[assignment:listofactions],noactions]onbehalfoftheusertobe performed before the user is authenticated.

## FIA_UAU_EXT.2.2

The TSF shall require each user tobe successfully authenticated before allowing any other TSF-mediated actions on behalf of that user.

## Management: FIA_UAU_EXT.4

Therearenomanagementactivitiesforeseen.

### Audit:FIA_UAU_EXT.4

Therearenoauditableeventsforeseen.

## FIA_UAU_EXT.4 Secondary User Authentication

> [!NOTE]
> Hierarchical to:No other components.
> Dependencies to:FDP_ACF_EXT.2 Access Control for System Resources FIA_UAU.5 Multiple Authentication Mechanisms

### FIA_UAU_EXT.4.1

The TSF shall provide a secondary authentication mechanism for accessing Enterprise applications and resources.The secondary authentication mechanism shall control access to the Enterprise application and to Enterprise applications and shared resources.

## FIA_UAU_EXT.4.2

EnterpriseapplicationdataandEnterprisesharedresourcedata.

### C.2.2.5 FIA_X509_EXTX.509Certificates

## Family Behavior

Thisfamily defines requirements for the management and use of X.509 certificates.


<a id="page-142"></a><!-- page:142 -->

![](figures/p0142_fig0.png)

FIA_X509_EXT.1,X.509 Validation of Certificates, specifies the rules the TSF must follow to determine if a particular X.509 certificate is valid.

FIA_X509_EXT.2,X.509 Certificate Authentication, defines the TSF's usage of X.509 certificates and how it reacts to certificates with undetermined revocation status.

FIA_X509_EXT.3,Request Validation of Certificates,requires the TSF tomake a certificate validation service available to environmental components.

FIA_X509_EXT.4,X509 Certificate Enrollment, requires the TSF toimplement Enrollment over Secure Transport (EST) as a mechanism to obtain X.509 certificates.

FIA_X509_EXT.5,X.509 Certificate Requests,requires the TSF to generate X.509 certificate requests and validate the responses.

## Management: FIA_X509_EXT.1

There are no management activities foreseen.

## Audit:FIA_X509_EXT.1

Thefollowing action isbe auditable:

- ·FailuretovalidateX.509v3certificate.

### FIA_X509_EXT.1X.509ValidationofCertificates

Hierarchical to:No other components.

Dependencies to:FCS_COP.1 Cryptographic Operation

## FIA_X509_EXT.1.1

The TSF shall validate certificates in accordance with the following rules:[assignment:list of rules].

## FIA_X509_EXT.1.2

The TSF shall only treat a certificate as a CA certificate if the basicConstraints extension is present and theCAflagissettoTRUE.

### Management:FIA_X509_EXT.2

Thefollowing actions could be considered for themanagementfunctions inFMT:

- ·Configuringwhether to allow or disallow establishmentof a trusted channelif the TSF cannot establish a connection todetermine thevalidity of a certificate.

## Audit:FIA_X509_EXT.2

The following actions should be auditable if FAU_GEN Security audit data generation is included in the PP/ST:

- ·Failure toestablish connection to determinerevocationstatus.

### FIA_X509_EXT.2X.509CertificateAuthentication

Hierarchical to: No other components.

Dependenciesto:FIA_X509_EXT.1X.509Validationof Certificates FTP_ITC_EXT.1 Trusted Channel Communication

### FIA_X509_EXT.2.1

The TSF shall use X.509v3 certificates as defined by RFC 5280 to support authentication for [assignment:trusted channel protocol] and [selection:code signing for system software updates, code additional uses].

## FIA_X509_EXT.2.2

When the TSF cannot establish a connection to determine the revocation status of a certificate,the TSF shall[assignment:listofacceptableactions].

## Management: FIA_X509_EXT.3

There are no management activities foreseen.


<a id="page-143"></a><!-- page:143 -->

### Audit:FIA_X509_EXT.3

Therearenoauditableeventsforeseen.

### FIA_X509_EXT.3RequestValidationofCertificates

Hierarchical to: No other components.

Dependencies to:FIA_X509_EXT.1 X.509 Validation of Certificates

### FIA_X509_EXT.3.1

TheTSF shall provide a certificatevalidation serviceto applications.

### FIA_X509_EXT.3.2

The TSF shall respond to therequesting application with the success or failure of the validation.

### Management:FIA_X509_EXT.4

There are no management activities foreseen.

## Audit:FIA_X509_EXT.4

The following actions should be auditable if FAU_GEN Security audit data generation is included in the PP/ST:

- ·Generation of Certificate Enrollment Request.

- ·Successorfailureofenrollment.

- ·UpdateofEST TrustAnchorDatabase

### FIA_X509_EXT.4X509CertificateEnrollment

Hierarchical to: No other components.

Dependencies to: FCS_CKM.1 Cryptographic Key Generation

FIA_X509_EXT.1 X.509 Validation of Certificates

## FIA_X509_EXT.4.1

The TSF shall use the Enrollment over Secure Transport(EST) protocol as specified in RFC 7030 to request certificate enrollmentusing the simpleenrollmentmethod described inRFC 7030Section 4.2.

## FIA_X509_EXT.4.2

TheTSFshallbe capableof authenticatingESTrequests using an existing certificate and corresponding

### FIA_X509_EXT.4.3

### FIA_X509_EXT.4.4

The TSF shall perform authentication of the EST server using an Explicit Trust Anchor following the rules describedinRFC7030,section3.6.1.

## FIA_X509_EXT.4.5

The TSF shall be capable of requesting server-provided private keys as specified in RFC 7030 Section 4.4.

### FIA_X509_EXT.4.6

The TSF shall be capable of updating its EST-specific Trust Anchor Database using the "Root CA Key Update" process described in RFC 7030 Section 4.1.3.

### FIA_X509_EXT.4.7

provide the following information in the request:public key and [selection:device-specific information, CommonName,Organization,OrganizationalUnit,Country].

### FIA_X509_EXT.4.8

TheTSFshallvalidatethechainofcertificatesfromtheRootCAcertificateintheTrustAnchorDatabase to the EST Server CA certificate upon receiving a CA Certificates Response.

## Management: FIA_X509_EXT.5

There are no management activities foreseen.

### Audit:FIA_X509_EXT.5


<a id="page-144"></a><!-- page:144 -->

There areno auditable eventsforeseen.

## FIA_X509_EXT.5X.509CertificateRequests

Hierarchical to:No other components.

Dependencies to:FCS_CKM.1 Cryptographic Key Generation

FIA_X509_EXT.1X.509ValidationofCertificates

### FIA_X509_EXT.5.1

the following information in the request:public key_and [selection:device-specific information, Common Name,Organization,Organizational Unit,Country].

### FIA_X509_EXT.5.2

The TSF shall validate the chain of certificates from the Root CA upon receiving the CA Certificate Response.

## C.2.3Class:ProtectionoftheTSF(FPT)

This PP defines the following extended components as part of the FPT class originally defined by CC Part 2:

## C.2.3.1FPT_AEX_EXTAnti-ExploitationCapabilities

## FamilyBehavior

Thisfamily defines requirementsforprotecting against common types of software exploitation techniques.

## Component Leveling

![](figures/p0144_fig0.png)

FPT_AEX_EXT.1, Application Address Space Layout Randomization, requires the TSF to support address space layout randomization (ASLR).

FPT_AEX_EXT.2, Memory Page Permissions, requires the TSF to enforce access permissions on physical memory.

FPT_AEX_EXT.3, Stack Overflow Protection, requires the TSF to implement stack overflow protection.

FPT_AEX_EXT.4, Domain Isolation, requires the TSF to protect itself from untrusted subjects and enforce address space isolation.

FPT_AEX_EXT.5, Kernel Address Space Layout Randomization, requires the TSF to provide ASLR to the kernel.

from being both writable and executable.

FPT_AEX_EXT.7, Heap Overflow Protection, requires the TSF to support heap-based buffer overflow protection.

## Management: FPT_AEX_EXT.1

There are no management activities foreseen.

## Audit:FPT_AEX_EXT.1

Therearenoauditableeventsforeseen.

## FPT_AEX_EXT.1ApplicationAddressSpaceLayoutRandomization

> [!NOTE]
> Hierarchical to:No other components.

Dependencies to: FCS_RBG_EXT.1 Random Bit Generation

## FPT_AEX_EXT.1.1

The TSF shall provide address space layout randomization ASLR to applications.

### FPT_AEX_EXT.1.2

The base address of any user-space memory mapping will consist of at least 8 unpredictable bits.

## Management: FPT_AEX_EXT.2

There are no management activities foreseen.


<a id="page-145"></a><!-- page:145 -->

Audit: FPT_AEX_EXT.2 There are no auditable events foreseen. FPT_AEX_EXT.2 Memory Page Permissions Hierarchical to:No other components. Dependencies to: No dependencies. FPT_AEX_EXT.2.1 The TSF shall be able to enforce read, write, and execute permissions on every page of physical memory. Management:FPT_AEX_EXT.3 There are no management activities foreseen. Audit:FPT_AEX_EXT.3 There are no auditable events foreseen. FPT_AEX_EXT.3StackOverflowProtection Hierarchical to:No other components. Dependencies to: No dependencies. FPT_AEX_EXT.3.1 TSF processes that execute in a non-privileged execution domain on the application processor shall implementstack-basedbufferoverflowprotection. Management: FPT_AEX_EXT.4 Audit:FPT_AEX_EXT.4 There are no auditable events foreseen. FPT_AEX_EXT.4DomainIsolation Hierarchical to:No other components. Dependencies to:No dependencies. FPT_AEX_EXT.4.1 TheTSF shall protect itself from modificationbyuntrusted subjects. FPT_AEX_EXT.4.2 TheTSFshall enforceisolation of address spacebetween applications. Management: FPT_AEX_EXT.5 There are no management activities foreseen. Audit: FPT_AEX_EXT.5 There are no auditable events foreseen. FPT_AEX_EXT.5 Kernel Address Space Layout Randomization Hierarchical to:No other components. Dependencies to: No dependencies. FPT_AEX_EXT.5.1 The TSF shall provide address space layout randomization (ASLR) to the kernel. FPT_AEX_EXT.5.2 The base address of any kernel-space memory mapping will consist of [assignment: number greater than or equal to 4]unpredictablebits. Management: FPT_AEX_EXT.6 Audit: FPT_AEX_EXT.6 There areno auditable events foreseen.


<a id="page-146"></a><!-- page:146 -->

### FPT_AEX_EXT.6WriteorExecuteMemoryPagePermissions

> [!NOTE]
> Hierarchical to:No other components.

Dependencies to: No dependencies.

## FPT_AEX_EXT.6.1

The TSF shall prevent write and execute permissions from being simultaneously granted to any page of physical memory[selection:withno exceptions,[assignment:specificexceptions]].

## Management: FPT_AEX_EXT.7

There are no management activities foreseen.

## Audit: FPT_AEX_EXT.7

There areno auditable eventsforeseen.

## FPT_AEX_EXT.7 Heap Overflow Protection

Hierarchical to: No other components.

Dependencies to: No dependencies.

## FPT_AEX_EXT.7.1

The TSF shall include heap-based buffer overflow protections in the runtime environment it provides to processes that execute on the application processor.

### C.2.3.2FPT_BBD_EXTBasebandProcessing

## FamilyBehavior

This family defines requirements for separation of baseband and application processor execution.

## Component Leveling

![](figures/p0146_fig0.png)

FPT_BBD_EXT.1,Application Processor Mediation, requires the TSF to enforce separation between baseband and application processor execution except through application processor mechanisms.

## Management:FPT_BBD_EXT.1

There are no management activities foreseen.

## Audit:FPT_BBD_EXT.1

There are no auditable events foreseen.

## FPT_BBD_EXT.1ApplicationProcessorMediation

> [!NOTE]
> Hierarchical to:No other components.

Dependencies to: No dependencies.

## FPT_BBD_EXT.1.1

processor (AP) resources except when mediated by the AP.

### C.2.3.3FPT_BLT_EXTLimitationofBluetoothProfileSupport

## Family Behavior

## Component Leveling

![](figures/p0146_fig1.png)

FPT_BLT_EXT.1, Limitation of Bluetooth Profile Support, requires the TSF to maintain a disabled by default posture for Bluetooth profiles.

### Management:FPT_BLT_EXT.1

Therearenomanagementactivitiesforeseen.

### Audit: FPT_BLT_EXT.1

Therearenoauditableeventsforeseen.


<a id="page-147"></a><!-- page:147 -->

### FPT_BLT_EXT.1LimitationofBluetoothProfileSupport

> [!NOTE]
> Hierarchical to: No other components.

Dependencies to: No dependencies.

## FPT_BLT_EXT.1.1

TheTSFshalldisablesupportfor[assignment:list ofBluetoothprofiles]Bluetooth profileswhenthey are not currently being used by an application on the Mobile Device, and shall require explicit user action to enable them.

## C.2.3.4 FPT JTA_EXT JTAG Disablement

## Family Behavior

This family defines requirements for JTAG interface access limitations.

## Component Leveling

![](figures/p0147_fig0.png)

FPT_JTA_EXT.1, JTAG Disablement, requires the TSF to specify the mechanism used to restrict access to its JTAG interface.

## Management: FPT JTA_EXT.1

### Audit:FPTJTA_EXT.1

Therearenoauditableeventsforeseen.

### FPTJTA_EXT.1JTAGDisablement

> [!NOTE]
> Hierarchical to:No other components.
> Dependencies to: No dependencies.
> ## FPT_JTA_EXT.1.1

TheTSFshall[assignment:list access control mechanisms]toJTAG.

## C.2.3.5 FPT_KST_EXT KeyStorage

## FamilyBehavior

Thisfamily defines requirements forprotectingplaintextkeys.

## Component Leveling

![](figures/p0147_fig1.png)

FPT_KST_EXT.1, Key Storage, requires the TSF to avoid storage of plaintext keys in readable memory.

FPT_KST_EXT.2, No Key Transmission, requires the TSF to prevent transmitting plaintext key material to the operational environment.

## Management: FPT_KST_EXT.1

## Audit: FPT_KST_EXT.1

There areno auditable events foreseen.

## FPT_KST_EXT.1 Key Storage

> [!NOTE]
> Hierarchical to: No other components.

Dependencies to: No dependencies.

### FPT_KST_EXT.1.1

The TSF shall not store any plaintext key material in readable non-volatile memory.

## Management: FPT_KST_EXT.2

There are no management activities foreseen.


<a id="page-148"></a><!-- page:148 -->

### Audit:FPT_KST_EXT.2

Therearenoauditableeventsforeseen

### FPT_KST_EXT.2 NoKeyTransmission

Hierarchical to: No other components. Dependencies to: No dependencies.

### FPT_KST_EXT.2.1

The TSF shall not transmit any plaintext key material outside the security boundary of the TOE.

## Management: FPT_KST_EXT.3

There are no management activities foreseen.

#### Audit:FPT_KST_EXT.3

Therearenoauditableeventsforeseen.

### FPT_KST_EXT.3NoPlaintextKeyExport

Hierarchical to: No other components. Dependencies to: No dependencies.

## FPT_KST_EXT.3.1

The TSF shall ensure it is not possible for the TOE users to export plaintext keys.

### C.2.3.6FPT_NOT_EXTSelf-TestNotification

## Family Behavior

This family defines requirements for generation of notifications in response to completed self-tests.

## Component Leveling

![](figures/p0148_fig0.png)

FPT NOT EXT FPT_NOT_EXT.1, Self-Test Notification, requires the TSF to become non-operational when certain failures occur.

verification values.

### Management:FPT_NOT_EXT.1

There are no management activities foreseen.

### Audit:FPT_NOT_EXT.1

PP/ST:

- ·Measurement of TSF software.

### FPT_NOT_EXT.1Self-TestNotification

Hierarchical to:No other components. Dependencies to: FPT_TST_EXT.1 TSF Cryptographic Functionality Testing FPT_TST_EXT.2 TSF Integrity Checking

## FPT_NOT_EXT.1.1

TheTSF shall transition to non-operational mode and [selection:log failures in the audit record,notify the administrator,[assignment: other actions],no other actions] when the following types of failures occur:

- ·failures of the self-tests

- ·TSF software integrity verification failures

- ·[selection:nootherfailures,[assignment:otherfailures]]

### Management:FPT_NOT_EXT.2

Thefollowing actions could be considered for the managementfunctions in FMT:

- ·Retrieval of TSF software integrity verification values.

## Audit:FPT_NOT_EXT.2


<a id="page-149"></a><!-- page:149 -->

There areno auditable events foreseen.

### FPT_NoT_EXT.2SoftwareIntegrityVerification

Hierarchical to: No other components.

Dependencies to:FCS_COP.1 Cryptographic Operation

## FPT_NOT_EXT.2.1

The TSF shall [selection: audit, provide the administrator with ] TSF-software integrity verification values.

### FPT_NOT_EXT.2.2

### C.2.3.7FPT_TST_EXTTSFSeIfTest

## Family Behavior

This family defines requirements for execution of self-tests that are not addressed by FPT_TST in CC Part 2.

## Component Leveling

![](figures/p0149_fig0.png)

FPT_TST_EXT.1, TSF Cryptographic Functionality Testing, requires the TSF to run self-test at start-up to verify correct operation.

associatedcodeisexecuted.

## Management:FPT_TST_EXT.1

There are nomanagement activitiesforeseen.

## Audit:FPT_TST_EXT.1

The following actions should be auditable if FAU_GEN Security audit data generation is included in the PP/ST:

- ·Initiation of self-test.

- ·Failure of self-test.

## FPT_TST_EXT.1 TSF CryptographicFunctionalityTesting

> [!NOTE]
> Hierarchical to: No other components.

Dependencies to: FCS_COP.1 Cryptographic Operation

## FPT_TST_EXT.1.1

The TSF shall run a suite of self-tests during initial start-up (on power on) to demonstrate the correct operation of all cryptographic functionality.

## Management:FPT_TST_EXT.3

### Audit:FPT_TST_EXT.3

Therearenoauditableeventsforeseen.

### FPT_TST_EXT.3TSFIntegrityTesting

Hierarchical to: No other components.

> [!NOTE]
> Dependencies to:FPT_TST_EXT.2 TSF Integrity Checking
> FIA_X509_EXT.1X.509Validation of Certificates
> FIA_X509_EXT.2X.509CertificateAuthentication

### FPT_TST_EXT.3.1

The TSF shall not execute code if the code signing certificate is deemed invalid.

## C.2.3.8 FPT_TUD_EXT TSF Updates

## Family Behavior

This family defines requirements for trusted updates.


<a id="page-150"></a><!-- page:150 -->

![](figures/p0150_fig0.png)

FPT_TUD_EXT.1, TSF Version Query, requires the TSF to provide authorized users the ability to query the versionoftheTOEhardware,TOEsoftware,andinstalledapplications. FPT_TUD_EXT.2, TSF Update Verification,requires the TSF to ensure that system software updates are digitally signed prior to installation. FPT_TUD_EXT.3, Application Signing, requires the TSF to ensure that application software updates are digitally signed prior to installation. FPT_TUD_EXT.4, Trusted Update Verification, requires the TSF to enforce validity of system software's code signing certificate prior toinstallation. FPT_TUD_EXT.5, Application Verification, requires the TSF to enforce validity of application software's code signing certificate prior to installation.

software updates.

## Management: FPT_TUD_EXT.1

There are no management activities foreseen.

### Audit:FPT_TUD_EXT.1

Therearenoauditableeventsforeseen.

## FPT_TUD_EXT.1TSFVersionQuery

Hierarchical to: No other components. Dependencies to: No dependencies.

### FPT_TUD_EXT.1.1

The TSF shall provide authorized users the ability to query the current version of the TOE firmware/software.

## FPT_TUD_EXT.1.2

The TSF shall provide authorized users the ability to query the current version of the hardware model of the device.

## FPT_TUD_EXT.1.3

The TSF shall provide authorized users the ability to query the current version of installed mobile applications.

### Management:FPT_TUD_EXT.2

The following actions could be considered for the management functions in FMT:

- ·Updating of system software.

### Audit:FPT_TUD_EXT.2

The following actions should be auditable if FAU_GEN Security audit data generation is included in the PP/ST:

- ·Success or failure of signature verification for applications.

## FPT_TUD_EXT.2 TSF Update Verification

Hierarchical to: No other components.

Dependencies to: FCS_COP.1 Cryptographic Operation

## FPT_TUD_EXT.2.1

The TSF shall verify software updates to the Application Processor system software and [selection: signature verified by the manufacturer trusted key prior to installing those updates.

### FPT_TUD_EXT.2.2

The TSF shall [selection:neverupdate,update only by verified software]theTSFboot integrity [selection: key,hash ].


<a id="page-151"></a><!-- page:151 -->

### FPT_TUD_EXT.2.3

The TSF shall verify that the digital signature verificationkey used for TSF updates[selection:is Management:FPT_TUD_EXT.3 There are no management activities foreseen. Audit:FPT_TUD_EXT.3 The following actions should be auditable if FAU_GEN Security audit data generation is included in the PP/ST: ·Successorfailure ofsignatureverificationfor applications. FPT_TUD_EXT.3ApplicationSigning Hierarchical to: No other components. Dependenciesto:FIA_X509_EXT.1X.509ValidationofCertificates FIA_X509_EXT.2X.509 Certificate Authentication FPT_TUD_EXT.3.1 The TSF shall verify mobile application software using a digital signature mechanism prior to installation. Management:FPT_TUD_EXT.4 There are no management activities foreseen. Audit:FPT_TUD_EXT.4 There areno auditable events foreseen. FPT_TUD_EXT.4TrustedUpdateVerification Hierarchical to: No other components. Dependenciesto:FIA_X509_EXT.1X.509Validationof Certificates FIA_X509_EXT.2X.509 CertificateAuthentication FPT_TUD_EXT.4.1 The TSF shall not install code if the code signing certificate is deemed invalid. Management:FPT_TUD_EXT.5 The following actions should be auditable if FAU_GEN Security audit data generation is included in the PP/ST: ·Configure certificate or public key used to validate digital signature on applications. Audit:FPT_TUD_EXT.5 Thereareno auditableeventsforeseen. FPT_TUD_EXT.5ApplicationVerification Hierarchical to:No other components. Dependenciesto:FIA_X509_EXT.1X.509ValidationofCertificates FIA_X509_EXT.2X.509CertificateAuthentication FPT_TUD_EXT.5.1 The TSF shall by default only install mobile applications cryptographically verified by [selection: a builtinX.509v3certificate,aconfiguredX.509v3certificate]. Management:FPT_TUD_EXT.6 There are no management activities foreseen. Audit:FPT_TUD_EXT.6 Therearenoauditableeventsforeseen. FPT_TUD_EXT.6 Trusted Update Verification Hierarchical to: No other components. Dependencies to: No dependencies.

## FPT_TUD_EXT.6.1


<a id="page-152"></a><!-- page:152 -->

The TSF shall verify that software updates to theTSF are a current orlater version than the current version of the TSF.

## C.2.4 Class:Security Management(FMT)

This PP defines the following extended components as part of the FMT class originally defined by CC Part 2:

### C.2.4.1 FMT_MoF_EXT Management of Functionsin TSF

### FamilyBehavior

addressed by FMT_MOF in CC Part 2.

## Component Leveling

![](figures/p0152_fig0.png)

access itsmanagementfunctionsto the authorized roles.

### Management: FMT_MOF_EXT.1

Thefollowingactions couldbe considered for themanagementfunctionsinFMT:

### Audit:FMT_MOF_EXT.1

Therearenoauditableeventsforeseen.

## FMT_MoF_EXT.1 Management of Security Functions Behavior

> [!NOTE]
> Hierarchical to:No other components.
> Dependencies to:FMT_SMF.1 Specification of Management Functions

### FMT_MOF_EXT.1.1

functions] to the user.

## FMT_MOF_EXT.1.2

The TSF shall restrict the ability toperform the functions[assignment:reference tolist ofmanagement functions] to the administrator when the device is enrolled and according to the administrator-configured policy.

### C.2.4.2FMT_SMF_EXTSpecificationofManagementFunctions

## FamilyBehavior

Thisfamily definesrequirementsforsecurity-relevantmanagementfunctions that are notaddressed by FMT_SMF in CC Part 2.

## Component Leveling

![](figures/p0152_fig1.png)

FMT_SMF_EXT.2, Specification of Remediation Actions,requires the TSF to automatically perform specific

FMT_SMF_EXT.3, Current Administrator, requires the TSF to provide users with a list of administrators and their specified functions.

## Management:FMT_SMF_EXT.2

The following actions could be considered for the management functions in FMT:

- ·Configuration of thefunctionsthat areperformedinresponsetounenrollmentevent.

### Audit:FMT_SMF_EXT.2

The following actions should be auditable if FAU_GEN Security audit data generation is included in the PP/ST:

- ·Initiation of unenrollment.

- ·Completion of unenrollment.

## FMT_SMF_EXT.2SpecificationofRemediationActions

Hierarchical to:No other components.


<a id="page-153"></a><!-- page:153 -->

Dependencies to:No dependencies.

### FMT_SMF_EXT.2.1

The TSF shall offer [assignment: list of remediation actions] upon unenrollment and [assignment: list of triggers].

## Management: FMT_SMF_EXT.3

### Audit:FMT_SMF_EXT.3

Therearenoauditableeventsforeseen.

## FMT_SMF_EXT.3 Current Administrator

> [!NOTE]
> Hierarchical to: No other components.

Dependencies to:FMT_SMR.1 Security Roles

### FMT_SMF_EXT.3.1

The TSF shall provide a mechanism that allows users to view a list of currently authorized administrators

## C.2.5 Class:TOE Access (FTA)

This PP defines the following extended components as part of the FTA class originally defined by CC Part 2:

## C.2.5.1 FTA_SSL_EXT Session Locking and Termination

## Family Behavior

Part 2.

## Component Leveling

![](figures/p0153_fig0.png)

FTA_SSL_EXT.1,TSF-and User-initiated Locked State,requires the TSF to manage the transition to a locked state and what operations can be performed.

### Management:FTA_SSL_EXT.1

Thefollowing actions couldbe considered for themanagementfunctions inFMT:

- ·Configuring session locking policy.

- ·Transitioning to the locked state.

## Audit:FTA_SSL_EXT.1

There arenoauditable eventsforeseen.

### FTA_SSL_EXT.1TSF-andUser-initiatedLockedState

Hierarchical to: No other components.

Dependencies to:No dependencies.

## FTA_SSL_EXT.1.1

The TSF shall transition to a locked state after a time interval of inactivity.

## FTA_SSL_EXT.1.2

The TSF shall transition to a locked state after initiationby either the user or the administrator.

### FTA_SSL_EXT.1.3

The TSF shall, upon transitioning to the locked state, perform the following operations:

- Clearing or overwriting display devices, obscuring the previous contents;

- ·[assignment:Otheractionsperformedupontransitioningtothelockedstate].

## C.2.6 Class:Trusted Path/Channels(FTP)

This PP defines the following extended components as part of the FTP class originally defined by CC Part 2:

### C.2.6.1 FTP_ITC_EXT Inter-TSF Trusted Channel

## FamilyBehavior

This family defines requirements for trusted channels that are not addressed by FTP_ITC in CC Part 2


<a id="page-154"></a><!-- page:154 -->

## ComponentLeveling

![](figures/p0154_fig0.png)

国

FTP_ITC_EXT.1, Trusted Channel Communication, requires the TSF to manage the communication channel betweenitself and other trustedproducts.

## Management: FTP_ITC_EXT.1

The following actions could be considered for the management functions in FMT:

- ·Configuringtheactionsthatrequiretrustedchannel,if applicable.

- Enabling/disabling communications protocols where the TSF acts as a server.

## Audit:FTP_ITC_EXT.1

The following actions should be auditable if FAU_GEN Security audit data generation is included in the PP/ST:

- ·Initiation and termination of trusted channel.

### FTP_ITC_EXT.1TrustedChannelCommunication

> [!NOTE]
> Hierarchical to:No other components.

Dependencies to:Nodependencies.

## FTP_ITC_EXT.1.1

The TSF shall use

- ·802.11-2012 in accordance with [assignment: requirements or standards defining implementation of this protocol],

- ·EAP-TLS in accordance with [assignment: requirements or standards defining implementation of this protocol],

- ·802.1Xinaccordancewith[assignment:requirements orstandardsdefiningimplementation ofthis protocol],

- ·Mutually authenticated TLS in accordance with [assignment: requirements or standards defining implementationofthisprotocol]

and [assignment: other protocols] protocols to provide a communication channel between itself and another trusted IT product that is logically distinct from other communication channels,provides assured identification of its end points,protects channel data from disclosure,and detects modification of the channel data.

## FTP_ITC_EXT.1.2

The TSF shall permit the TSF to initiate communication via the trusted channel.

## FTP_ITC_EXT.1.3

The TSF shallinitiate communication via the trusted channel for wireless access point connections, administrative communication,configured enterprise connections,and[selection:OTA updates,no other connections ].

#### C.2.7Class:UserDataProtection(FDP)

This PP defines the following extended components as part of the FDP class originally defined by CC Part 2:

## C.2.7.1FDP_ACF_EXTAccessControlFunctions

## Family Behavior

This family defines the rules for access control functions that are not addressed by the FDP_ACF family in CC Part 2.

## ComponentLeveling

![](figures/p0154_fig1.png)

ownservices.

FDP_ACF_EXT.2,Access Control for System Resources,requires the TSF tobe able to provide separate copies of system resources for different application groups.

FDP_ACF_EXT.3, Security Attribute Based Access Control,requires the TSF to enforce policies on

## Management:FDP_ACF_EXT.1


<a id="page-155"></a><!-- page:155 -->

The following actions could be considered for the management functions in FMT:

- ·Enabling/disabling location services.

- ·Enabling/disabling data signaling over externally-accessible hardware ports.

### Audit: FDP_ACF_EXT.1

There areno auditable events foreseen.

### FDP_ACF_EXT.1AccessControlforSystemServices

Hierarchical to: No other components.

Dependencies to:FMT_SMR.1 Security Roles

## FDP_ACF_EXT.1.1

## FDP_ACF_EXT.1.2

[selection:all,private]data stored by other[assignment:list ofsubjects].Exceptionsmay onlybe explicitly authorized forsuchsharingby[assignment:list of authorized subjects].

## Management:FDP_ACF_EXT.2

The following actions could be considered for the management functions in FMT:

- ·Approving exceptions for sharing data between applications or groups of applications.

### Audit:FDP_ACF_EXT.2

There areno auditable events foreseen.

## FDP_ACF_EXT.2AccessControlforSystemResources

> [!NOTE]
> Hierarchical to:No othercomponents.
> Dependenciesto:FDP_ACF_EXT.1AccessControlforSystemServices FMT_SMR.1 Security Roles

## FDP_ACF_EXT.2.1

The TSF shall provide a separate[selection: address book, calendar, keystore,account credential database,[assignment:listofadditionalresources]]foreachapplicationgroupandonlyallow applicationswithin thatprocess group to access theresource.Exceptions may onlybe explicitly authorized for such sharing by [selection:the user, the administrator,no one ].

## Management:FDP_ACF_EXT.3

There arenomanagement activitiesforeseen.

## Audit:FDP_ACF_EXT.3

Therearenoauditableeventsforeseen.

## FDP_ACF_EXT.3 Security Attribute Based Access Control

Hierarchical to: No other components.

Dependencies to: No dependencies.

## FDP_ACF_EXT.3.1

The TSF shall enforce an access control policy that prohibits an application from granting both write and datafolder,noexceptions].

## C.2.7.2FDP_BCK_EXTApplicationBackup

### FamilyBehavior

This family defines requirements for managing device backups.

## Component Leveling

FDPBCKEXT

FDP_BCK_EXT.1, Application Backup, requires the TSF to be able to determine which data to include in backup operations.


<a id="page-156"></a><!-- page:156 -->

### Management:FDP_BCK_EXT.1

Thefollowing actions couldbe considered for themanagementfunctions inFMT:

- ·Enable/disable backup of certain applications to a local or remote system.

## Audit: FDP_BCK_EXT.1

There areno auditableeventsforeseen

## FDP_BCK_EXT.1 Application Backup

> [!NOTE]
> Hierarchical to: No other components.

Dependencies to: No dependencies.

## FDP_BCK_EXT.1.1

The TSF shall provide a mechanism for applications to mark[assignment:list of data categories]tobe excluded from device backups.

#### C.2.7.3FDP_BLT_EXTLimitationofBluetoothDeviceAccess

## Family Behavior

This family defines requirements for managing Bluetooth devices.

## Component Leveling

![](figures/p0156_fig0.png)

国

FDP_BLT_EXT.1,Limitation of Bluetooth Device Access,requires the TSF to manage which applications communicate with Bluetooth devices.

## Management: FDP_BLT_EXT.1

There arenomanagementactivitiesforeseen.

### Audit:FDP_BLT_EXT.1

There areno auditableevents foreseen.

### FDP_BLT_EXT.1 LimitationofBluetoothDeviceAccess

> [!NOTE]
> Hierarchical to: No other components.

Dependencies to: No dependencies.

#### FDP_BLT_EXT.1.1

### C.2.7.4FDP_DAR_EXTData-at-RestEncryption

## Family Behavior

This family defines requirements for implementation of data-at-rest protection.

## Component Leveling

![](figures/p0156_fig1.png)

FDP_DAR_EXT.1, Protected Data Encryption, requires the TSF to be able to protect all data with a chosen method of encryption.

FDP_DAR_EXT.2, Sensitive Data Encryption, requires the TSF to protect the Trust Anchor Database.

#### Management:FDP_DAR_EXT.1

The following actions could be considered for the management functions in FMT:

- ·Enabling data-at-rest protection.

- ·Enabling removable media's data-at-rest protection.

## Audit:FDP_DAR_EXT.1

PP/ST:

- ·Failure to encrypt/decrypt data.

## FDP_DAR_EXT.1ProtectedDataEncryption


<a id="page-157"></a><!-- page:157 -->

Hierarchical to:No other components.

Dependencies to: FCS_COP.1 Cryptographic Operation

### FDP_DAR_EXT.1.1

Encryption shall cover all protected data.

## FDP_DAR_EXT.1.2

Encryption shall be performed using DEKs with AES in the [assignment: list of AES modes] mode with key size [assignment: list of acceptable key sizes] bits.

## Management: FDP_DAR_EXT.2

Thefollowing actions could be considered for the managementfunctions in FMT:

- ·Importing X.509v3 certificates into the Trust Anchor Database.

- ·Approving import and removal by applications of X.509v3 certificates in the Trust Anchor Database.

- ·Removing imported X.509v3 certificates from the Trust Anchor Database.

## Audit:FDP_DAR_EXT.2

PP/ST:

- ·AdditionorremovalofcertificatefromTrustAnchorDatabase

### FDP_DAR_EXT.2SensitiveDataEncryption

Hierarchical to: No other components.

Dependencies to:FCS_COP.1 Cryptographic Operation FCS_CKM.2 Cryptographic Key Establishment

FCS_STG_EXT.2 Encrypted Cryptographic Key Storage

### FDP_DAR_EXT.2.1

The TSF shall provide a mechanism for applications to mark data and keys as sensitive.

### FDP_DAR_EXT.2.2

The TSF shall use an asymmetric key scheme to encrypt and store sensitive data received while the product is locked.

## FDP_DAR_EXT.2.3

The TSF shall encrypt any stored symmetric key and any stored private key of the asymmetric keys used

### FDP_DAR_EXT.2.4

The TSF shall decrypt the sensitive data thatwasreceived whilein thelocked state upon transitioning to symmetric key scheme.

### C.2.7.5FDP_IFC_EXTSubsetInformationFlowControl

### FamilyBehavior

This family defines requirements for handling of information flows that are not addressed by FDP_IFC in CC Part 2.

## Component Leveling

![](figures/p0157_fig0.png)

FDP_IFC_EXT.1, Subset Information Flow Control, requires the TSF tobe able to support the use of an IPsecVPNtoprotectdata intransit.

### Management:FDP_IFC_EXT.1

The following actions could be considered for the management functions in FMT:

- ·Enabling/disablingVPNprotection

- Enabling/disabling Always On VPN protection.

### Audit:FDP_IFC_EXT.1

There arenoauditableeventsforeseen.

### FDP_IFC_EXT.1SubsetInformationFlowControl

Hierarchical to: No other components.


<a id="page-158"></a><!-- page:158 -->

### FDP_IFC_EXT.1.1

The TSF shall [selection:

- ·provide aninterfacewhich allowsaVPNclienttoprotect all IPtrafficusingIPsec

- ·provideaVPNclientwhichcanprotectallIPtrafficusingIPsecasdefinedinthePP-Modulefor VirtualPrivateNetwork(VPN)Clients,version2.4

]withtheexceptionofIPtrafficneededtomanagetheVPNconnection,and[selection:[assignment: trafficneededforcorrectfunctioningoftheTOE],noothertraffic],when theVPNis enabled.

### C.2.7.6FDP_STG_EXTUserDataStorage

### FamilyBehavior

This family defines requirements for managing data storage.

## Component Leveling

![](figures/p0158_fig0.png)

FDP_STG_EXT.1,User Data Storage,requires the TSF tobe able to label, encrypt, store,and decrypt sensitive data and keys.

### Management:FDP_STG_EXT.1

### Audit:FDP_STG_EXT.1

PP/ST:

- ·Failure to encrypt/decrypt data.

### FDP_STG_EXT.1UserDataStorage

Hierarchical to:No other components.

Dependencies to:FCS_COP.1 CryptographicOperation FCS_CKM.2 Cryptographic Key Establishment

FCS_STG_EXT.2 Encrypted Cryptographic Key Storage

## FDP_STG_EXT.1.1

The TSF shall provide protected storage for the Trust Anchor Database.

#### C.2.7.7FDP_UPC_EXTInter-TSFUserDataTransferProtection

## FamilyBehavior

This family defines requirements for the use of trusted channel protocols to protect user data.

## Component Leveling

![](figures/p0158_fig1.png)

FDP_UPC_EXT.1,Inter-TSFUserDataTransferProtection,requirestheTSFtobe abletoprotect communication channelsbetweenproducts using a chosen secure method.

## Management: FDP_UPC_EXT.1

There are no management activities foreseen.

### Audit:FDP_UPC_EXT.1

The following actions should be auditable if FAU_GEN Security audit data generation is included in the PP/ST:

- ·Application initiation of trusted channel.

## FDP_UPC_EXT.1 Inter-TSF User Data Transfer Protection

> [!NOTE]
> Hierarchical to:No other components.
> Dependencies to:FTP_ITC_EXT.1 Trusted Channel Communication

### FDP_UPC_EXT.1.1

The TSFshall provide a meansfor non-TSF applications executing on the TOE touse[assignment:data transferprotocol]toprovideaprotected communicationchannelbetweenthenon-TSF application and anotherITproductthatislogicallydistinctfromother communication channels,providesassured identification of its end points,protects channel data from disclosure,and detects modification of the channeldata.


<a id="page-159"></a><!-- page:159 -->

### FDP_UPC_EXT.1.2

The TSF shall permit the non-TSF applications to initiate communication via the trusted channel.


<a id="page-160"></a><!-- page:160 -->

## Appendix D - Validation Guidelines

This appendix contains"rules"specified by the PPAuthors thatindicate whether certain selections require the making of other selections in order for a Security Target to be valid.For example, selecting"HMAC-SHA-

This appendix contains only such"rules" as have been defined by the PP Authors,and does not necessarily representallsuchdependenciesinthedocument.

## Rule #1

> [!NOTE]
> From FAU GEN.1.1:
> IF
> From FAU_GEN.1.2:
> THEN

## Rule #2

> [!NOTE]
> ## CHOICEJ1
> FromFCS_COP.1.1/HASH:
> ### DECISIONJ
> #### CHOICE J2
> From FCS_COP.1.1/HASH:
> Do not choose:
> *SHA-256
> Do not choose:
> *256bits

## Rule #3

> [!NOTE]
> #### CHOICE K1
> FromFCS_COP.1.1/HASH:
> *select SHA-384
> *select 384 bits
> #### DECISION K
> #### CHOICE K2
> From FCS_COP.1.1/HASH:
> Do not choose:
> Do not choose:

## Rule #4

> [!NOTE]
> ### CHOICE L1
> FromFCS_COP.1.1/HASH:
> * select SHA-512
> * select 512 bits
> #### DECISIONL
> #### CHOICE L2
> FromFCS_COP.1.1/HASH:
> Do not choose:
> Do not choose:

## Rule #5

IF

FromFCS_HTTPS_EXT.1.3:

- *select notestablish the connection


<a id="page-161"></a><!-- page:161 -->

![](figures/p0161_fig0.png)

From theFunctionalPackageforTransportLayerSecurity(TLS):

FromFCSTLSC EXT.1.3:

- *select with no exceptions

## Rule #6

IF

FromFCS_HTTPS_EXT.1.3:

*select request application authorization to establish the connection

![](figures/p0161_fig1.png)

From the FunctionalPackage forTransport LayerSecurity(TLS):

FromFCSTLSCEXT.1.3:

*select except when override is authorized

## Rule #7

IF

From FCS STG EXT.1.1:

* select software-based

![](figures/p0161_fig2.png)

From FCS STG EXT.2.1:

*selectallsoftware-basedkeystorage

## Rule #8

IF

FromFIA_X509_EXT.2.2:

*select allowthe administratortochoose

![](figures/p0161_fig3.png)

> [!NOTE]
> From FMT SMF.1.1:
> Include 30 in the ST

## Rule #9

IF

From FIA X509 EXT.2.2:

*selectallowtheusertochoose

![](figures/p0161_fig4.png)

From FMT SMF.1.1:

Include30in the ST

## Rule#10

IF

```
From FCS_STG_EXT.1.5: *selectthe user
```

![](figures/p0161_fig5.png)

> [!NOTE]
> From FMT SMF.1.1:
> Include 35 in the ST

## Rule #11

IF

FromFCS_STG_EXT.1.5:

*select the administrator

![](figures/p0161_fig6.png)

From FMT SMF.1.1:

Include35intheST

## Rule#12

From the Functional Package for Transport Layer Security (TLS):

From FCS_TLS_EXT.1.1:

[^]: * select TLS as a client


<a id="page-162"></a><!-- page:162 -->

From FCS TLSC EXT.1.1:

- *selectmutualauthentication

FromFCS_TLSC_EXT.1.3:

- *select with no exceptions

## Rule #13

> [!NOTE]
> FromFTP_ITC_EXT.1.1:
> IF

From theFunctionalPackage for Transport LayerSecurity(TLS):

From FCS TLS EXT.1.1:

THEN

* select DTLS as a client

From FCS_DTLSC_EXT.1.1:

FromFCS DTLSC EXT.1.3:

- *selectmutual authentication

- *select with no exceptions

## Rule #14

IF

> [!NOTE]
> From FTP_ITC_EXT.1.1:

*selectIPsec

![](figures/p0162_fig0.png)

IncludethePP-ModuleforVirtualPrivateNetwork(VPN)Clients,version2.4moduleintheST


<a id="page-163"></a><!-- page:163 -->

## Appendix E - Implicitly Satisfied Requirements

This appendixlists requirementsthat should be considered satisfied by products successfully evaluated against this PP.These requirements are not featured explicitly as SFRs and should notbe included in the ST. They are notincluded as standalone SFRs because it would increase the time, cost, and complexity of

This information benefits systems engineering activities which call for inclusion of particular security controls.EvaluationagainstthePPprovidesevidencethatthesecontrolsarepresentandhavebeen evaluated.

#### Requirement

#### RationaleforSatisfaction

| FAU_SEL.1 - SelectiveAudit | FAU_SEL.1 has a dependency on FMT_MTD.1 since configuration of audit data is a subset of managing TSF data. This dependency is met by FMT_SMF.1, which defines "configure the auditable items" as a management function and specifies the roles that may perform this, consistent with how FMT_MTD.1 would typically satisfy the dependency. |
| --- | --- |
| FCS_CKM.1 - Cryptographic Key Generation | FCS_CKM.1 has a dependency on FCS_CKM.4 for the subsequent destruction of any keys that the TSF generates.This dependency is met by the extended SFR FCS_CKM_EXT.4, which serves the same purpose. |
| FCS_CKM.1 - Cryptographic Key Generation | FCS_CKM.1 has a dependency on FCS_CKM.4 for the subsequent destruction of any keys that the TSF generates. This dependency is met by the extended SFR FCS_CKM_EXT.4, which serves the same purpose as its CC Part 2 equivalent. |
| FCS_CKM.2 - Cryptographic Key Establishment | Both iterations of FCS_CKM.2 have a dependency on FCS_CKM.4 for the subsequent destruction of any keys that the TSF establishes.This dependency is metby the extendedSFRFCS_CKM_EXT.4,whichservesthesamepurposeasits CCPart 2 equivalent. |
| FCS_COP.1 - Cryptographic Operation | All iterations of FCS_COP.1 have a dependency on FCS_CKM.4 for the subsequent destruction of any residual key material the TSF creates as part of the operation. This dependencyismetbytheextendedSFRFCS_CKM_EXT.4,whichservesthesame purpose as its CC Part 2 equivalent. |
| FCS_STG_EXT.1 - Cryptographic Key Storage | FCS_STG_EXT.1 has a dependency on FMT_SMR.1 for the management roles that are authorized to manage thefunctionality defined by the requirement. This dependency is met by FMT_SMF.1, which implicitly defines separate management roles for the TSF. |
| FDP_ACF_EXT.1 - Access Control for System Services | FDP_ACF_EXT.1 has a dependency on FMT_SMR.1 for the management roles that are authorized to manage the functionality defined by the requirement. This dependency is met by FMT_SMF.1, which implicitly defines separate management roles for the TSF. |
| FDP_ACF_EXT.2 -Access Control for System Resources | FDP_ACF_EXT.2 has a dependency on FMT_SMR.1 for the management roles that are authorized tomanage thefunctionality defined by therequirement.This dependency is met by FMT_SMF.1, which implicitly defines separate management roles for the TSF. |
| Authentication | FIA_AFL_EXT.1 - FIA_AFL_EXT.1 has a dependency on FIA_UAU.1 since handling of authentication failures is not possible without an authentication mechanism. This dependency is met by Failure Handlingthe extended SFR FIA_UAU_EXT.1, which serves the same purpose as its CC Part 2 equivalent. |
| FIA_PMG_EXT.1 - Password Management | FIA_PMG_EXT.1 has a dependency on FIA_UAU.1 since composition of authentication credentials is not possible without an authentication mechanism.This dependency is met by the extended SFR FIA_UAU_EXT.1, which serves the same purpose as its CC Part 2 equivalent. |
| FIA_UAU.7 - Protected Authentication Feedback | FIA_UAU.7 has a dependency on FIA_UAU.1 since protected authentication feedback is notpossiblewithout an authenticationmechanism.Thisdependencyismetby the extended SFR FIA_UAU_EXT.1, which serves the same purpose as its CC Part 2 equivalent. |
| - Current Administrator | FMT_SMF_EXT.3FMT_SMF_EXT.3 has a dependency on FMT_SMR.1 through its reference to management roles in the requirement text. This dependency is met by FMT_SMF.1, which implicitly defines separate management roles for the TSF. |


<a id="page-164"></a><!-- page:164 -->

## Appendix F - Entropy Documentation And Assessment

The documentation of the entropy source should be detailed enough that, after reading, the evaluator will thoroughly understand the entropy source and why it can be relied upon to provide entropy. This conditions,andhealthtesting.ThisdocumentationisnotrequiredtobepartoftheTSS.

### F.iDesignDescription

Documentation shall include the design of the entropy source as a whole, including the interaction of all entropy source components.It will describe the operation of the entropy source toinclude how it works,how entropy is produced, and how unprocessed (raw)data can be obtained from within the entropy source for testing purposes. The documentation should walk through the entropy source design indicating where the random comes from, where it is passed next, any post-processing of the raw outputs (hash, XOR, etc.), if/where it is stored, and finally, how it is output from the entropy source. Any conditions placed on the process (e.g.,blocking) should also be described in the entropy source design.Diagrams and examples are encouraged.

This design must alsoinclude a description of the content of the securityboundary of the entropy source and a description of how the security boundary ensures that an adversary outside the boundary cannot affect the entropyrate.

Ifimplemented,thedesigndescriptionshallincludeadescriptionofhowthird-partyapplicationscanadd entropyto theRBG.A description of anyRBGstate savingbetweenpower-off andpower-on shall beincluded.

## F.2 EntropyJustification

Thereshouldbeatechnicalargumentforwheretheunpredictabilityinthesourcecomesfromandwhythere distribution andjustificationfor that distribution giventheparticularsource is oneway todescribethis).This argument will include a description of the expected entropy rate and explain how you ensure that sufficient entropy is going into the TOE randomizer seeding process. This discussion will be part of a justification for why the entropy source can be relied upon to produce bits with entropy.

The entropy justification shall not include any data added from any third-party application or from any state saving between restarts.

### F.3OperatingConditions

Documentation will also include the range of operating conditions under which the entropy source is expected to generate random data.It will clearly describe the measures thathavebeen taken in the system design to ensure the entropy source continues to operate under those conditions.Similarly,documentation shall describe the conditions under which the entropy source is known to malfunction or become inconsistent. Methodsusedtodetectfailureordegradationofthesourceshallbeincluded.

## F.4 HealthTesting

More specifically, all entropy source health tests and their rationale will be documented. This will include a description of the health tests, the rate and conditions under which each health test is performed (e.g., at startup, continuously,or on-demand),the expected results for each health test, and rationale indicating why each testisbelieved tobe appropriatefordetecting one or morefailures in the entropy source.


<a id="page-165"></a><!-- page:165 -->

## Appendix G - Initialization Vector Requirements for NisT-Approved Cipher Modes

| CipherMode |  | ReferenceIVRequirements |
| --- | --- | --- |
| Electronic Codebook (ECB) | SP 800- 38A | No IV |
| Counter (CTR) | SP 800- 38A | "Initial Counter" shall be non-repeating. No counter value shall be repeated across multiple messages with the same secret key. |
| Cipher Block Chaining (CBC) | SP 800- 38A | IVs shall be unpredictable. Repeating IVs leak information aboutwhether the first one or moreblocks areshared between two messages, so IVs should be non-repeating in such situations. |
| Output Feedback (OFB) | SP 800- 38A | invoking the cipher on anotherIV. |
| Cipher Feedback (CFB) | SP 800- 38A | IVs should be non-repeating as repeating IVs leak information about the first plaintext block and about common shared prefixes in messages. |
| XEX (XOR Encrypt XOR) Tweakable Block Cipher with Ciphertext Stealing (XTS) | SP 800- 38E | No IV. Tweak values shall be non-negative integers,assigned integer. |
| Cipher-basedMessage Authentication Code (CMAC) | SP 800- 38B | No IV |
| Key Wrap and Key Wrap with Padding | SP 800- 38F | No IV |
| Counter with CBC-Message Authentication Code (CCM) | SP 800- 38C | No IV. Nonces shall be non-repeating. |
| GaloisCounterMode(GCM) | SP 800- 38D | IV shall be non-repeating. The number of invocations of GCM shall not exceed 232fora givensecretkey unless an implementation only uses 96-bit IVs (default length). |


<a id="page-166"></a><!-- page:166 -->

## Appendix H - Use Case Templates

## H.1 Enterprise-owned device for general-purpose enterprise use and limited personaluse

> [!NOTE]
> Theconfigurationfor[USECASE1]Enterprise-owneddevicefor general-purposeenterpriseuseandlimited personalusemodifiesthebaserequirementsasfollows: FromFCS_STG_EXT.1.2: Do not choose: * the user FromFMT_SMF.1.1: Include21in theST Include 25 in the ST and : *for the 1st assignment,Include personal Hotspot connections in the assignment Include 36in the ST Include 39 in the ST and : * select USB mass storage mode Include 41 in the ST and : * select USB tethering ·IncludeFPTBBDEXT.1in theST ·IncludeFPT_TST_EXT.2/POSTKERNELinST. FromFPT_TST_EXT.2.1/POSTKERNEL: *select all executable code ·IncludeFPT_TUD_EXT.5intheST

## H.2 Enterprise-owned devicefor specialized, high security use

baserequirementsasfollows:

![](figures/p0166_fig0.png)


<a id="page-167"></a><!-- page:167 -->

#### DECISION F

#### DECISION G

## DECISION H

#### DECISIONE

#### CHOICE E1

From FCS_CKM_EXT.3.1:

- *select 256-bit

- select symmetric KEKs

#### CHOICEE2

From FCS_CKM_EXT.3.1:

- select asymmetric KEKs

- *for the 1st assignment, 128

From theFunctionalPackage for Transport LayerSecurity(TLS):

FromFCS_TLSS_EXT.1.3:

- *select secp384r1

- *select ECDHE parameters using elliptic curves[selection: secp256r1,secp384r1, secp521r1]andnoother curves

#### CHOICE F1

FromFCS_CKM.2.1/LOCKED:

- *selectPair-WiseKey Establishment Schemes Using Discrete Logarithm Cryptography

- select Elliptic curve-based key establishment schemes

#### CHOICEF2

FromFCS CKM.2.1/LOCKED:

- *selectRSA-basedkey establishmentschemes

FromFCS_COP.1.1/ENCRYPT:

> [!NOTE]
> FromFCS_RBG_EXT.1.2:
> * select 256bits
> From FDP DAR EXT.1.2:

#### CHOICE G1

From FIA_X509_EXT.2.2:

- *select allow the administrator to choose

#### CHOICEG2

From FIA_X509_EXT.2.2:

- select not accept the certificate

#### FromFMT_SMF.1.1:

```
Include 3in the ST From 4: * for the 1st assignment, assign all radios on TSF From 5: * for the 1st assignment, assign all audio or visual collection devices on TSF Include 19 in the ST Include 21 in the ST Include44intheST
```

## H.3 Personally-owned device for personal and enterprise use

Theconfigurationfor[USECASE3]Personally-owneddeviceforpersonalandenterpriseusemodifies the baserequirementsasfollows:

#### CHOICEH1

```
From FMT_SMF.1.1: From 3: * select on a per-app basis
```

#### CHOICE H2

FromFMT_SMF.1.1:

From 3:

- select on a per-group of applications processes basis

#### CHOICE H3

FromFMT_SMF.1.1:

From 3:

- select on a per-group of applications processes basis

- select on a per-app basis

#### CHOICE11

```
From FMT_SMF.1.1: From 5: * select on a per-app basis
```


<a id="page-168"></a><!-- page:168 -->

DECISIONI

#### CHOICE12

From FMT_SMF.1.1:

From 5:

- select on a per-group of applications processes basis

#### CHOICE 13

```
From FMT_SMF.1.1: From 5: * select on a per-app basis * select on a per-group of applications processes basis
```

```
From FMT SMF.1.1: Include17in the ST Include28intheST Include44intheST From FMT_SMF_EXT.2.1: *select remove Enterprise applications FromFDP_ACF_EXT.1.2: * select groups of applications ·Include FDP_ACF_EXT.2 in the ST
```

## H.4 Personally-owned device for personal and limited enterprise use

Theusecase[USECASE4]Personally-owneddeviceforpersonalandlimitedenterpriseusemakesno changes to thebase requirements.


<a id="page-169"></a><!-- page:169 -->

## Appendix I - Acronyms

| Acronym | Meaning |
| --- | --- |
| AEAD | Authenticated EncryptionwithAssociated Data |
| AES | Advanced Encryption Standard |
| ANSI | American National Standards Institute |
| AP | Application Processor |
| API | Application Programming Interface |
| ASLR | AddressSpaceLayoutRandomization |
| BAF | Biometric Authentication Factor |
| Base-PP | Base Protection Profile |
| BP | Baseband Processor |
| BR/EDR | (Bluetooth) Basic Rate/Enhanced Data Rate |
| BYOD | Bring Your Own Device |
| CA | Certificate Authority |
| CBC | Cipher Block Chaining |
| CC | Common Criteria |
| CCM | Counter with CBC-Message Authentication Code |
| CCMP | CCM Protocol |
| CEM | Common Evaluation Methodology |
| CMC | Certificate Management over Cryptographic Message Syntax (CMS) |
| cPP | Collaborative Protection Profile |
| CPU | Central Processing Unit |
| CRL | Certificate Revocation List |
| CSP | Critical SecurityParameter |
| DAR | Data At Rest |
| DEK | Data Encryption Key |
| DEK | Data Encryption Key |
| DEP | Data Execution Prevention |
| DH | Diffie-Hellman |
| DNS | Domain Name System |
| DSA | Digital Signature Algorithm |
| DTLS | Datagram Transport Layer Security |
| EAP | Extensible Authentication Protocol |
| EAPOL | EAP Over LAN |
| ECDH | Elliptic Curve Diffie Hellman |
| ECDSA | Elliptic Curve Digital Signature Algorithm |
| EEPROM | Electrically Erasable Programmable Read-Only Memory |
| EP | Extended Package |
| EST | Enrollment over Secure Transport |
| FEK | File Encryption Key |
| FFC | Finite Field Cryptography |


<a id="page-170"></a><!-- page:170 -->

| FIPS | FederalInformationProcessingStandards |
| --- | --- |
| FM | Frequency Modulation |
| FP | Functional Package |
| FQDN | Fully Qualified Domain Name |
| GCM | Galois CounterMode |
| GPS | Global Positioning System |
| GPU | Graphics Processing Unit |
| HDMI | High Definition Multimedia Interface |
| HMAC | Keyed-Hash Message Authentication Code |
| HTTPS | HyperText TransferProtocol Secure |
| IEEE | Institute of Electrical and Electronics Engineers |
| IP | Internet Protocol |
| IPC | Inter-Process Communication |
| IPsec | Internet Protocol Security |
| KAT | Known Answer Test |
| KDF | Key Derivation Function |
| KEK | Key Encryption Key |
| LE | (Bluetooth) Low Energy |
| LTE | Long Term Evolution |
| MD | Mobile Device |
| MDM | Mobile Device Management |
| MMI | Man-Machine Interface |
| MMS | Multimedia Messaging Service |
| MMU | Memory Management Unit |
| NFC | NearField Communication |
| NIST | National Institute of Standards and Technology |
| NTP | Network Time Protocol |
| NX | Never Execute |
| OCSP | Online Certificate StatusProtocol |
| OE | Operational Environment |
| OID | Object Identifier |
| OS | Operating System |
| OTA | Over the Air |
| PAE | Port Access Entity |
| PBKDF | Password-Based Key Derivation Function |
| PD | Protected Data |
| PIV | Personal Identity Verification |
| PMK | Pairwise Master Key |
| PP | Protection Profile |
| PP-Configuration | Protection Profile Configuration |
| PP-Module | ProtectionProfileModule |
| PRF | Pseudorandom Function |


<a id="page-171"></a><!-- page:171 -->

| PSK | Pre-Shared Key |
| --- | --- |
| PTK | Pairwise Temporal Key |
| RA | Registration Authority |
| RBG | Random Bit Generator |
| REK | Root Encryption Key |
| ROM | Read-only memory |
| RSA | Rivest Shamir Adleman Algorithm |
| SAFAR | System Authentication False Accept Rate |
| SAR | Security Assurance Requirement |
| SFR | Security Functional Requirement |
| SHA | Secure Hash Algorithm |
| SMS | Short Messaging Service |
| SoC | System On a Chip |
| SPI | Security Parameter Index |
| SSH | Secure Shell |
| SSID | Service Set Identifier |
| ST | Security Target |
| TLS | Transport Layer Security |
| TOE | Target of Evaluation |
| TSF | TOE Security Functionality |
| TSFI | TSF Interface |
| TSS | TOE Summary Specification |
| URI | UniformResourceIdentifier |
| USB | Universal Serial Bus |
| USSD | Unstructured Supplementary Service Data |
| VPN | Virtual Private Network |
| XCCDF | eXtensibleConfiguration ChecklistDescriptionFormat |
| XTS | XEX(XOR Encrypt XOR) Tweakable Block Cipher with Ciphertext Stealing |


<a id="page-172"></a><!-- page:172 -->

## AppendixJ - Bibliography

### Identifier Title

| [CC] | Common CriteriaforInformation TechnologySecurity Evaluation- |
| --- | --- |
| [CEM] | CommonEvaluationMethodologyforInformation TechnologySecurity-Evaluation Methodology,CCMB-2012-09-004,Version 3.1,Revision 5,April 2017. |


<a id="page-173"></a><!-- page:173 -->

## Appendix K - Acknowledgments

This protection profile was developed by the Mobility Technical Community with representatives from industry,U.S.Government agencies,Common Criteria Test Laboratories,and international Common Criteria schemes.TheNationalInformationAssurancePartnershipwishes to acknowledge and thank themembers of thisgroupwhosededicatedeffortscontributedsignificantlytothepublication.These organizationsinclude:

### U.S. Government

Defense Information Systems Agency (DISA) CyberSecurityDirectorate(CSD) NationalInformationAssurancePartnership(NIAP)

National Institute of Standards and Technology (NIST)

## InternationalCommonCriteriaSchemes

UKITSecurityEvaluationandCertificateScheme(NCSC)

AustralianInformationSecurityEvaluationProgram(AISEP) Canadian Common CriteriaEvaluation and CertificationScheme(CSEC) Information-technology Promotion Agency, Japan (IPA)

## Industry

Apple, Inc. BlackBerry LG Electronics, Inc. MicrosoftCorporation Motorola Solutions SamsungElectronics Co.,Ltd.

OtherMembers of theMobility Technical Community

#### CommonCriteriaTestLaboratories

EWA-Canada,Ltd. GossamerSecuritySolutions

