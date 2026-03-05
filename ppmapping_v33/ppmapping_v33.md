---
source: ppmapping_v33/ppmapping_v33.pdf
total_pages: 27
generated: 2026-03-05
---

<a id="page-1"></a><!-- page:1 -->

### Mapping Between Protection Profile for Mobile Device Fundamentals, Version 3.3, 9 September 2022 and NISTSP800-53Revision5

### Important Caveats

- Product vs. System.The Common Criteria is designed for the evaluation of products; the Risk ManagementFramework(NISTSP800-37Revision2,DOD8510.01)and associated control/controlinterpretations(NiSTSP800-53Revision5,CNSSINo1253)areusedforthe thesystemcontext.Productsmaysupportasystemsatisfyingparticularcontrols,buttypically satisfactionalsorequirestheimplementationofoperationalprocedures;further，giventhat theoverallsystemcontext.

- GranularityofSFRsvscontrols.ItisimportanttorememberthattheSecurityFunctional Requirements (SFRs) and the Security and Privacy Controls (Controls) are at completely different levels of abstractions. SFRs can be very low level, specifying internal characteristics and behaviors ofgivenfunctions.Evenwhenbroader,SFRsarerestricted to a specificproduct.Controls,onthe writ large, broadly across the large number of devices, components and products that make up the system and achieve the overall mission.A low-level SFR may contribute in some small way towardsthesatisfactionofacontrol,butitrarelysatisfiesthecontrolinisolationandshouldnot be interpreted as doing so. More often, the combination of SFRs that define the security functionality of a product may serve to support just a single control, and looking at the finer level ofdetail maynotbeasuseful,suchasthelow-leveldetailsofprotocolimplementations.When looking at these mappings, it is important to remember the differences in levels of abstraction; in particular, it is important not to read more into an SFR to Control mapping than a contribution of somelevelofsupport.

- SA-4(7). Perhaps it is needless to say, but satisfaction of any NIAP PP supports system satisfaction of SA-4(7), which is the implementation of CNSSP No 11.

- Systemcontextofsupported controls.ForaconformantTOEtosupportthesecontrolsinthe context of an information system,the selections and assignments completed in the ToE's theTOE's abilitytogenerateauditrecordsonlysupportsAU-2totheextentthattheTOE'saudit records are included in the set of"organization-defined auditable events"assigned by that control.ThesecuritycontrolassessormustcomparetheToE'sfunctionalclaimstothebehavior required for the system to determine the extent to which the applicable controls are supported.


<a id="page-2"></a><!-- page:2 -->

| Common Criteria Version 3.xSFR | Common Criteria Version 3.xSFR | NISTSP800-53Revision5 Control Supports | NISTSP800-53Revision5 Control Supports | Comments and Observations |
| --- | --- | --- | --- | --- |
| Mandatory Requirements (presented alphabetically) | Mandatory Requirements (presented alphabetically) | Mandatory Requirements (presented alphabetically) | Mandatory Requirements (presented alphabetically) | Mandatory Requirements (presented alphabetically) |
| FAU_GEN.1 | AuditData Generation | AU-2 | Event Logging | AconformantTOEhas the ability to generate auditrecordsforvarious events.The TOE supports the enforcementofthe control if its auditable eventsareconsistent with the assignments chosenforthecontrol and if the TOE's audit log is part of the overall system's auditing. |
| FAU_GEN.1 | AuditData Generation | AU-3 | Contentof Audit Records | A conformant TOEwill ensurethatauditrecords include date, type, outcome, and subject identity data. The TOE supports the enforcementofthe control if its auditable events are consistent with the assignments chosen forthe control and if the TOE's audit log is part of the overall |
| FAU_GEN.1 | AuditData Generation | AU-3(1) | Content of Audit Records: Additional Audit Information | system's auditing. A conformant TOE will generate audit informationforsome auditable events beyond what is mandated in AU- 3. This may ormay not be sufficientto satisfy this control based on the additional audit information required by the organization.TheTOE supports the enforcementofthe control if its auditable events are consistent withtheassignments chosen forthe control and if the TOE's audit log is part of the overall system's auditing. |
| FAU_GEN.1 | AuditData Generation | AU-12 | Audit Record Generation | A conformant TOE has the abilitytogenerate audit logs.The TOE |


<a id="page-3"></a><!-- page:3 -->

| Common Criteria Version 3.x SFR | Common Criteria Version 3.x SFR | NISTSP800-53Revision5 Control Supports | NISTSP800-53Revision5 Control Supports | Comments and Observations |
| --- | --- | --- | --- | --- |
|  |  |  |  | supports the enforcementofthe control if its auditable events are consistent with the assignments chosen forthe control and if theTOE'sauditlog is part of the overall system's auditing. |
| FAU_SAR.1 | Audit Review | AU-6(7) | Audit Record Review, Analysis, and Reporting: Permitted Actions | A conformant TOE will allow designation of permitted actions to theirrespective roles. |
| FAU_SAR.1 | Audit Review | AU-7 | Audit Record Reduction and Report Generation | A conformant TOE provides audit review mechanisms to administrators. |
| FAU_STG.1 | AuditStorage Protection | AU-9 | Protection of Audit Information | A conformant TOE has the ability toprevent unauthorized modification and deletion of audit records. |
| FAU_STG.4 | PreventionofAudit Data Loss | AU-5 | Response to Audit Logging Process Failures | A conformant TOE has the ability to react in a specific manner when the allocated audit storage space is full, which supports part (b) of the control. |
| FCS_CKM.1 | Cryptographic Key Generation | SC-12 | Cryptographic Key Establishment and Management | Theabilityof theTOEto generatesymmetricand asymmetric keys satisfiesthe key generation portion of this control. |
| FCS_CKM.1 | Cryptographic Key Generation | SC-12(3) | Cryptographic Key Establishment and Management: Asymmetric Keys | A conformant TOE's ensures that generated asymmetric keys provide an appropriate level of security. |
| FCS_CKM.2/UNLOCKED | Cryptographic Key Establishment | SC-12 | Cryptographic Key Establishmentand Management | A conformant TOE supports this control by providing a key establishmentfunction. |
| FCS_CKM.2/UNLOCKED | Cryptographic Key Establishment | SC-12(3) | Cryptographic Key Establishment and Management: Asymmetric Keys | A conformant TOE supports the production of asymmetric keys by providing a key establishmentfunction. |


<a id="page-4"></a><!-- page:4 -->

| Common Criteria Version3.xSFR | Common Criteria Version3.xSFR | NISTSP800-53Revision5 Control Supports | NISTSP800-53Revision5 Control Supports | Comments and Observations |
| --- | --- | --- | --- | --- |
| FCS_CKM.2/LOCKED | Cryptographic Key Establishment | SC-12 | Cryptographic Key Establishment and Management | A conformant TOE supports this control by providing a key establishmentfunction. |
| FCS_CKM_EXT.1 | Cryptographic Key Support | SC-12 | Cryptographic Key Establishment and Management | A conformantTOEusesa REKtoensuresecurekey storage, satisfying the key storage portion of this control. |
| FCS_CKM_EXT.2 | Cryptographic Key Random Generation | SC-12(2) | Cryptographic Key Establishment and Management: Symmetric Keys | A conformant TOEwill support theproduction of symmetric keys by ensuring thatsufficient entropyismadeavailable tothekeygeneration function when a (symmetric) DEK is generated. |
| FCS_CKM_EXT.3 | Cryptographic Key Generation | SC-12 | Cryptographic Key Establishment and Management | A conformant TOE provides a key generation function throughsome combination of password-based key derivationand other methods. |
| FCS_CKM_EXT.3 | Cryptographic Key Generation | SC-12(2) or SC- 12(3) | Cryptographic Key Establishment and Management: Symmetric Keys -or- Cryptographic Key Establishment and Management: AsymmetricKeys | A conformant TOE may support either or both of these controls, depending onwhether the TSF uses symmetric KEKs, asymmetric KEKs, or both. |
| FCS_CKM_EXT.4 | Key Destruction | SC-12 | Cryptographic Key Establishment and Management | A conformant TOE has the abilitytosecurely destroy cryptographic keys. |
| FCS_CKM_EXT.5 | TSF Wipe | AC-7(2) | Unsuccessful Logon Attempts: Purge or WipeMobile Device | The TOE supports the enforcement ofthis control by providing a wipe mechanism that can be invoked in response to excessive authenticationfailures. Note that the actual triggerforcausing the wipe eventin this |


<a id="page-5"></a><!-- page:5 -->

| CommonCriteriaVersion3.xSFR | CommonCriteriaVersion3.xSFR | NISTSP800-53Revision5 Control Supports | NISTSP800-53Revision5 Control Supports | Comments and Observations |
| --- | --- | --- | --- | --- |
|  |  |  |  | situationis defined as FIA_AFL_EXT.1. |
|  |  | MP-6 | Media Sanitization | A conformantTOE supports this control by providing an interface to wipe TSF data. |
|  |  | MP-6(8) | Media Sanitization: Remote Purging or Wiping of Information | This control is supported through the existence of a wipe mechanism that canbe engaged remotely undercertain conditions (i.e.if the mobile device is enrolled with an MDM). Note that implementation of this SFRmeans that the interface to perform the wipe operation exists; an environmental component must enforce the control |
| FCS_CKM_EXT.6 | Salt Generation | SC-12 | Cryptographic Key Establishment and Management | through invoking it. A conformant TOE generates salts in support of various key generationand establishment functions. |
| FCS_COP.1/CONDITION | Cryptographic Operation | SC-13 | Cryptographic Protection | AconformantTOEhas the ability to perform password-based key derivation using NSA- approved and FIPS- validated algorithms. |
| FCS_COP.1/ENCRYPT | Cryptographic Operation | SC-13 | Cryptographic Protection | A conformant TOEhas the ability toperform symmetricencryption and decryption using NSA-approved and FIPS- validated algorithms. |
| FCS_COP.1/HASH | Cryptographic Operation | SC-13 | Cryptographic Protection | A conformantTOEhas the ability to perform cryptographic hashing using NSA-approved and FIPS-validated algorithms. |


<a id="page-6"></a><!-- page:6 -->

| CommonCriteriaVersion3.xSFR | CommonCriteriaVersion3.xSFR | NISTSP800-53Revision5 Control Supports | NISTSP800-53Revision5 Control Supports | Comments and Observations |
| --- | --- | --- | --- | --- |
| FCS_COP.1/KEYHMAC | Cryptographic Operation | SC-13 | Cryptographic Protection | A conformant TOE has the abilitytoperform keyed-hash message authentication using NSA-approved and FIPS- validatedalgorithms. |
| FCS_COP.1/SIGN | Cryptographic Operation | SC-13 | Cryptographic Protection | A conformant TOE has the ability to perform cryptographic signing using NSA-approved and FIPS-validated algorithms. |
| FCS_HTTPS_EXT.1 | HTTPS Protocol | SC-8 | Transmission Confidentiality and Integrity | A conformant TOE has the ability toensure the confidentiality and integrity of information transmittedbetweenthe TOEandanothertrusted IT product. |
| FCS_HTTPS_EXT.1 | HTTPS Protocol | SC-8(1) | Transmission Confidentiality and Integrity: Cryptographic Protection | The TOE supports a cryptographic method of protecting data in transit. |
| FCS_IV_EXT.1 | InitializationVector Generation | SC-12 | Cryptographic Key Establishment and Management | A conformant TOEhas the abilitytogenerate initializationvectorsthat ensurethe secure operation of cryptographicfunctions. |
| FCS_RBG_EXT.1 | Random Bit Generation | SC-12 | Cryptographic Key Establishment and Management | A conformant TOE's use of an appropriate DRBG ensures thatgenerated keys provide an appropriate level of security. |
| FCS_SRV_EXT.1 | Cryptographic AlgorithmServices | SC-13 | Cryptographic Protection | A conformant TOE supports this control by providing an interface to the cryptographic servicesprovided by the TSF,which can then be used forvarious cryptographic operations. |
| FCS_STG_EXT.1 | Cryptographic Key Storage | AC-3(11) | Access Enforcement: Restrict Access to Specific Information Types | A conformant TOE restricts accesstothekey storage repository, which supports this control if sucharepository is identified by the organization as requiring |


<a id="page-7"></a><!-- page:7 -->

| CommonCriteriaVersion3.xSFR | CommonCriteriaVersion3.xSFR | NISTSP800-53Revision5 Control Supports | NISTSP800-53Revision5 Control Supports | Comments and Observations |
| --- | --- | --- | --- | --- |
|  |  |  |  | restricted access. |
|  |  | SC-12 | Cryptographic Key Establishment and Management | A conformantTOEhas the ability to securely store cryptographic keys. |
|  |  | SC-28(3) | Protection of Information at Rest: Cryptographic Keys | A conformant TOE has the abilitytosecurely store cryptographic keys. |
| FCS_STG_EXT.2 | Encrypted Cryptographic Key Storage | SC-12 | Cryptographic Key Establishment and Management | A conformant TOEwill use a keyhierarchy to ensurethesecure storage of cryptographic keys. |
| FCS_STG_EXT.2 | Encrypted Cryptographic Key Storage | SC-28(1) | Protection of Information at Rest: Cryptographic Protection | A conformant TOEwill use encryption to ensure thesecurity ofstored cryptographic data at rest. |
| FCS_STG_EXT.2 | Encrypted Cryptographic Key Storage | SC-28(3) | Protection of Information at Rest: Cryptographic Keys | A conformant TOE has the abilitytosecurely store cryptographic keys. |
| FCS_STG_EXT.3 | Integrity of Encrypted Key Storage | SC-28(3) | Protection of Information at Rest: Cryptographic Keys | A conformant TOE has the abilitytosecurely store cryptographic keys. |
| FCS_STG_EXT.3 | Integrity of Encrypted Key Storage | SI-7(6) | Software, Firmware, and Information Integrity: Cryptographic Protection | A conformant TOE uses cryptographic methods to ensure theintegrity of stored data. |
| FDP_ACF_EXT.1 | Access Control for System Services | AC-3 | Access Enforcement | A conformant TOE can provide a mechanism/access policy torestrict access to system services and stored data by applications or groups of applications. This supports the control provided that the restrictions that canbe enforced bythe TSF are consistent with organizational policies as defined by AC-1. |


<a id="page-8"></a><!-- page:8 -->

| CommonCriteriaVersion3.xSFR | CommonCriteriaVersion3.xSFR | NISTSP800-53Revision5 Control Supports | NISTSP800-53Revision5 Control Supports | Comments and Observations |
| --- | --- | --- | --- | --- |
|  |  | AC-3(12) | Access Enforcement: Assert and Enforce Application Access | A conformant TOE supports an access controlpolicytolimitthe system services that applications can access. |
|  |  | AC-6 | Least Privilege | A conformant TOE supports this control by providing the ability to restrictsystem services and data to its applications to the minimum set required for their use. |
| FDP_DAR_EXT.1 | Protected Data Encryption | AC-19(5) | Access Control for Mobile Devices: Full Device or Container- based Encryption | The device storage is encrypted using a DEK. |
| FDP_DAR_EXT.1 | Protected Data Encryption | SC-28 | Protection of Information at Rest | A conformant TOE provides a method to protect information at rest. |
| FDP_DAR_EXT.1 | Protected Data Encryption | SC-28(1) | Protection of Information at Rest: Cryptographic Protection | The specificmethod used by the TOEto protect information at rest is encrypted storage. |
| FDP_DAR_EXT.2 | Sensitive Data Encryption | AC-3 | Access Enforcement | A conformant TOE supports this control by providing a mechanism to markcertain data as sensitive.Note however thatthissupport relies on this behavior being part of the organization's access control policies as defined by AC-1. |
| FDP_DAR_EXT.2 | Sensitive Data Encryption | AC-3(11) | Access Enforcement: Restrict Access to Specific Information Types | A conformant TOE supports this control by providing a mechanism to encryptsensitive data when the TOE is in its locked state.Sensitive datamayincludespecific repositories and their contents, so the control is satisfied to the extent that these arelisted as repositories that the organization protects. |
| FDP_DAR_EXT.2 | Sensitive Data Encryption | SC-12 | Cryptographic | A conformant TOE can |


<a id="page-9"></a><!-- page:9 -->

| CommonCriteriaVersion3.xSFR | CommonCriteriaVersion3.xSFR | NISTSP800-53Revision5 Control Supports | NISTSP800-53Revision5 Control Supports | Comments and Observations |
| --- | --- | --- | --- | --- |
|  |  | SC-28 | Key Establishment and Management | use this functionality in ordertomeet organizational requirementsforsecure key storage.Specifically, cryptographicstorage(as defined by FCS_STG_EXT.2)is the methodbywhichstored key data is protected. |
|  |  |  | Protection of Information at Rest | The TOE supports this control by providing a method to define the specific information at rest that should be protected. |
|  |  | SC-28(1) | Protectionof Information at Rest: Cryptographic Protection | The TOE supports this control by providing a cryptographic mechanismthatcanbe used toprotectsensitive data. |
| FDP_IFC_EXT.1 | Subset Information Flow Control | AC-17(2) | RemoteAccess: Protection of Confidentiality and Integrity Using Encryption | The SFR allows a conformant TOE to implementsecure remote access using a VPN. |
| FDP_IFC_EXT.1 | Subset Information Flow Control | SC-7(7) | Boundary Protection:Split Tunneling for Remote Devices | A conformant TOE preventssplit tunneling by requiring all traffic to flow through the VPN client. |
| FDP_IFC_EXT.1 | Subset Information Flow Control | SC-8 | Transmission Confidentiality and Integrity | A conformant TOE supports this control by securing data in transit. |
| FDP_IFC_EXT.1 | Subset Information Flow Control | SC-8(1) | Transmission Confidentiality and Integrity: Cryptographic Protection | The TSF's method of securingdataintransitis through theuseof an IPsec VPN. |
| FDP_STG_EXT.1 | User Data Storage | AC-3(11) | Access Enforcement: Restrict Access to Specific Information Types | A conformant TOE restrictsaccesstothe trust anchor database, whichsupports this control if such a repository is identified by theorganizationas requiring restricted access. |
| FDP_STG_EXT.1 | User Data Storage | SC-12 | Cryptographic Key Establishment | A conformant TOE supports this control by securing the contents of |


<a id="page-10"></a><!-- page:10 -->

| CommonCriteriaVersion3.xSFR | CommonCriteriaVersion3.xSFR | NISTSP800-53Revision5 Control Supports | NISTSP800-53Revision5 Control Supports | Comments and Observations |
| --- | --- | --- | --- | --- |
|  |  |  | and Management | the Trust Anchor Database,which contains private key data. |
| FDP_UPC_EXT.1/APPS | Inter-TSFUserData Transfer Protection (Applications) | AC-4(21) | Information Flow Enforcement: Physical or Logical Separation of Information Flows | AconformantTOEallows informationflows tobe separated based on the protocols and/or radios used bydifferent applications on the device. |
| FDP_UPC_EXT.1/APPS | Inter-TSFUserData Transfer Protection (Applications) | SC-8 | Transmission Confidentiality and Integrity | A conformant TOEwill support this control by providing a protected communication channel between mobile applications and remote trusted IT products. |
| FDP_UPC_EXT.1/APPS | Inter-TSFUserData Transfer Protection (Applications) | SC-8(1) | Transmission Confidentiality and Integrity: Cryptographic Protection | Theprotected communications implementedbytheTOE use cryptographic methodstosecure data in transit. |
| FDP_UPC_EXT.1/APPS | Inter-TSFUserData Transfer Protection (Applications) | SC-11 | Trusted Path | A conformant TOE supports this control by providinga trusted path from the user ofthe devicetoremotetrusted ITproductsthroughuser- facing applications. |
| FIA_AFL_EXT.1 | Authentication Failure Handling | AC-7 | Unsuccessful Logon Attempts | A conformant TOEhas the abilityto detect whena defined number of unsuccessful authentication attempts occur and take some action based on this. |
| FIA_AFL_EXT.1 | Authentication Failure Handling | AC-7(2) | Unsuccessful Logon Attempts: Purge or Wipe MobileDevice | A conformant TOE has the ability to wipe all protected data once the defined number of unsuccessful authentication attempts has been reached. |
| FIA_PMG_EXT.1 | Password Management | IA-5(1) | Authenticator Management: Password-Based Authentication | A conformant TOEwill have the ability to enforce some minimum password complexity requirements,although they are not identical to |


<a id="page-11"></a><!-- page:11 -->

| CommonCriteriaVersion3.xSFR | CommonCriteriaVersion3.xSFR | NISTSP800-53Revision5 Control Supports | NISTSP800-53Revision5 Control Supports | Comments and Observations |
| --- | --- | --- | --- | --- |
|  |  |  |  | CNSS or DoD requirementsortothose specified in part (f) and (h) of this control. |
| FIA_TRT_EXT.1 | Authentication Throttling | AC-7 | Unsuccessful Logon Attempts | A conformant TOE supports this control by enforcing a delay betweenunsuccessful authentication attempts. |
| FIA_UAU.5 | Multiple Authentication Mechanisms | IA-2 | Identification and Authentication (Organizational Users) | A conformant TOEwill require user identification and authentication before permitting access to the mobile device. |
| FIA_UAU.5 | Multiple Authentication Mechanisms | IA-2(1) | Identification and Authentication (Organizational Users): Multi- Factor Authentication to Privileged Accounts | A conformant TOE may provide multi-factor authenticationinorder to access the mobile device. |
| FIA_UAU.5 | Multiple Authentication Mechanisms | IA-2(2) | Identification and Authentication (Organizational Users): Multi- Factor Authentication to Non- Privileged Accounts | A conformant TOE may provide multi-factor authenticationin order to access the mobile device. |
| FIA_UAU.5 | Multiple Authentication Mechanisms | IA-5(12) | Authenticator Management: Biometric Authentication Performance | A conformant TOE may offer biometric verification as a form of authentication. |
| FIA_UAU.6/CREDENTIAL | Re-Authenticating (Credential Change) | IA-11 | Re- Authentication | A conformant TOE supports this control by requiring re- authentication upon change of any authentication factor. Note that this controlis only supported to the extentthatthisbehavior represents an ‘organization-defined' situationforittooccur. |
| FIA_UAU.6/LOCKED | Re-Authenticating | AC-11 | Device Lock | A compliant TOE |


<a id="page-12"></a><!-- page:12 -->

| CommonCriteriaVersion3.xSFR | CommonCriteriaVersion3.xSFR | NISTSP800-53Revision5 Control Supports | NISTSP800-53Revision5 Control Supports | Comments and Observations |
| --- | --- | --- | --- | --- |
|  | TSF Lock) |  |  | supportsthis control by requiring user re- authentication following a TSF initiated lock or user initiated lock condition. |
| FIA_UAU.7 | Protected Authentication Feedback | IA-6 | Authentication Feedback | The TOE is required to provide obscured feedbackto theuser whileauthenticationisin progress. |
| FIA_UAU_EXT.1 | Authenticationfor Cryptographic Operation | SC-28 | Protection of Information at Rest | A compliant TOE supports this control by protecting information at rest until the device user is authenticated. |
| FIA_UAU_EXT.1 | Authenticationfor Cryptographic Operation | SC-28(1) | Protection of Information at Rest: Cryptographic Protection | A compliant TOE supports this control by enforcing cryptographic protectionof information atrest. |
| FIA_UAU_EXT.2 | Timing of Authentication | AC-14 | Permitted ActionsWithout Identification of Authentication | A conformant TOE will define a list of actions that are permitted prior to authentication. |
| FIA_X509_EXT.1 | X.509Validation of Certificates | IA-5(2) | Authenticator Management: Public Key-Based Authentication | A conformant TOE has the abilitytovalidate certificate path and status. |
| FIA_X509_EXT.1 | X.509Validation of Certificates | SC-23(5) | Session Authenticity: Allowed Certificate Authorities | A conformant TOE supports this control becausetheSFRrequires the certificatepath to terminate with a certificatein the trust anchor database.This meansthattheTSFhas the capability torejecta certificate based onits issuer not being trusted. This allows the TOE to conform to an organizational policy to acceptonlythose certificatesthat are signed by a trusted issuer,as long as those issuers are designated in the system astrust anchors. |
| FIA_X509_EXT.2 | X509 Certificate Authentication | AC-18(1) | Wireless Access: Authentication | A conformant TOE supportsthe |


<a id="page-13"></a><!-- page:13 -->

| CommonCriteriaVersion3.xSFR | CommonCriteriaVersion3.xSFR | NISTSP800-53Revision5 Control Supports | NISTSP800-53Revision5 Control Supports | Comments and Observations |
| --- | --- | --- | --- | --- |
|  |  |  | and Encryption | authenticationportionof this control by requiring X.509 authentication for remotetrusted communications. |
|  |  | CM-14 | Signed Components | (selection-dependent)A conformant TOE may support this control by requiring the use of X.509 certificates for update integrity verification, depending on selections made. |
|  |  | IA-3 -or- IA-9 | Device Identification and Authentication -or- Service Identification and Authentication | A conformant TOE supports one ofthese controls by using X.509 certificates to authenticateremote entitieswithwhichthe TSF attemptsto connect to via a trusted protocol. Which control is supported depends on whetherthepresented certificaterepresentsa deviceoraservice runningonaparticular device (e.g. in a case wherea single device has differentcertificates used for different services). |
|  |  | IA-3(1) | Device Identification and Authentication: Cryptographic Bidirectional Authentication | (selection-dependent)A conformant TOE may support this control if the TSF uses X.509 authentication fora trusted channel that requires client authentication,such as mutually-authenticated TLS. |
|  |  | SI-7(15) | Software, Firmware, and Information Integrity:Code Authentication | (selection-dependent)A conformantTOEmayuse X.509 certificates to authenticatesoftware updates to theTOE, dependingonselections made. |
| FIA_X509_EXT.3 | RequestValidation of Certificates | IA-5(2) | Authenticator Management: Public Key-Based Authentication | A conformant TOE supports this control in part by providing an interfacetoperform |


<a id="page-14"></a><!-- page:14 -->

| CommonCriteriaVersion3.xSFR | CommonCriteriaVersion3.xSFR | NISTSP800-53Revision5 Control Supports | NISTSP800-53Revision5 Control Supports | Comments and Observations |
| --- | --- | --- | --- | --- |
|  |  |  |  | certificatevalidation. |
| FMT_MOF_EXT.1 | Management of Security Functions Behavior | AC-3 | Access Enforcement | A conformant TOE supports this control by providing access control restrictions to various functions.Note that the extent of support dependsontheextent towhichthisbehavioris captured in the organizational access control policies defined by AC-1. |
| FMT_MOF_EXT.1 | Management of Security Functions Behavior | AC-3(7) | Access Enforcement: Role-Based Access Control | A conformant TOE supports this control by providing different role-based levels of management functionality to users, administrators, and MDM. |
| FMT_MOF_EXT.1 | Management of Security Functions Behavior | AC-6 | Least Privilege | A conformant TOE supports the concept of least privilege by limiting device management functions to only the rolesthatareneededto perform them. |
| FMT_MOF_EXT.1 | Management of Security Functions Behavior | AC-6(1) | Least Privilege: Authorize Access to Security Functions | A conformant TOEwill enforce access restrictionssuchthat users are not granted excessiveadministrative privileges to manage the TSF. |
| FMT_MOF_EXT.1 | Management of Security Functions Behavior | AC-6(10) | Least Privilege: Prohibit Non- Privileged Users from Executing Privileged Functions | A conformant TOE supports this control by definingsome management functionality as privileged such that ordinary users cannot perform thesefunctions. |
| FMT_SMF.1 | Specification of Management Functions | AC-2(5) | Account Management: Inactivity Logout | If optional functionality for configuration of screen lock and/or remote connection inactivity timeoutis selected,a conformant TOEhas the ability to enforceinactivitylogout mechanisms. |


<a id="page-15"></a><!-- page:15 -->

| CommonCriteriaVersion3.xSFR | NISTSP800-53Revision5 Control Supports | NISTSP800-53Revision5 Control Supports | Comments and Observations |
| --- | --- | --- | --- |
|  | AC-14 | Permitted Actionswithout Identification or Authentication | The ability of a conformant TOE to configure the unauthenticatedservices that are availabletoit allowsforthe implementationof an access control policy. |
|  | AC-17 | Remote Access | If optional functionality for configuration of a remote management serveris selected,a conformant TOE has the abilitytoimplement remote access in accordance with an organizational policy. |
|  | AU-4 | Audit Log Storage Capacity | Ifoptionalfunctionality for configurationof audit storage capacity is selected,a conformant TOEwill have the ability to satisfy this control. |
|  | AU-4(1) | Audit Log Storage Capacity: Transfer to Alternate Storage | Ifoptionalfunctionality for configuration of remote audit/logging serveris selected,a conformantTOEhasthe abilityto offloadaudit data to alternate storage. |
|  | AU-9(4) | Protection of Audit Information: Accessby Subset of Privileged Users | This will allow a conformant TOE to assign responsibilities for management ofthe audit data. |
|  | AU-12 | Audit Record Generation | If optional functionality for configuration ofaudit rules is selected,a conformantTOEsatisfies the controlrelated to theabilitytoselectthe events audited bythe system. |
|  | CM-6 | Configuration Settings | A conformant TOE may satisfy one or more optional capabilities definedinthisSFR.In general, a conformant TOE will satisfy this controlto theextentthat |


<a id="page-16"></a><!-- page:16 -->

| CommonCriteriaVersion3.xSFR | NISTSP800-53Revision5 Control Supports | NISTSP800-53Revision5 Control Supports | Comments and Observations |
| --- | --- | --- | --- |
|  |  |  | theTOEprovides a method to configure its behaviorinaccordance withSTIGs or other organizational requirements.Specific additional controls may be supported depending on the functionality claimed by the TOE;the security controlassessor mustreviewwhathas beenselectedin the Security Target and determine what additional support is provided, if any. |
|  | CM-11 | User-Installed Software | A conformant TOEwill provide the ability to enforcerestrictions on thesoftwarethatusers caninstallon themobile |
|  | IA-4 | Identifier Management | device. If the optional managementfunction for directory server configuration is selected, a conformant TOE has the ability to support identifier management throughconnectionto a centralized directory server. |
|  | IA-5 | Authenticator Management | If management functions for the composition of user/administrator passwords are selected, a conformant TOE has mechanisms used to ensure strength of secrets for passwords. |
|  | SC-7 | Boundary Protection | Ifoptional management functionality for enabling/disablinguseof externalinterfaces is selected,a conformant TOE has the ability to ensure thatconnectivity to it occurs only through managed and monitored interfaces. |
|  | SC-7(14) | Boundary | If optional management |


<a id="page-17"></a><!-- page:17 -->

| CommonCriteriaVersion3.xSFR | CommonCriteriaVersion3.xSFR | NISTSP800-53Revision5 Control Supports | NISTSP800-53Revision5 Control Supports | Comments and Observations |
| --- | --- | --- | --- | --- |
|  |  |  | Protection: Protect Against Unauthorized Physical Connections | functionalityforthe abilitytoenable/disable use of USB ports is selected,a conformant TOE has the ability to restrictphysicalaccessto the information system. |
| FMT_SMF_EXT.2 | Specification of Remediation Actions | MP-6(8) | Media Sanitization: Remote Purging or Wiping of Information | A conformant TOE supports this control by providing the ability to perform a wipe of enterprise data upon un- enrollmentofthemobile device. |
| FPT_AEX_EXT.1 | Application Address Space Layout Randomization | SI-16 | Memory Protection | A conformant TOEwill provideASLR and for the base address of any user-space memory to consist of at least8 unpredictablebits that addresses the control's broaderrequirementfor memoryprotection. |
| FPT_AEX_EXT.2 | MemoryPage Permissions | SI-16 | Memory Protection | A conformant TOEwill have the ability to enforce read, write and executepermissions on everypage of physical memorythataddresses thecontrol'sbroader requirement for memory protection. |
| FPT_AEX_EXT.3 | Stack Overflow Protection | SI-16 | Memory Protection | A conformant TOE has the ability toprevent unauthorized code execution. |
| FPT_AEX_EXT.4 | Domain Isolation | SC-39 | Process Isolation | TheTOE's enforced isolation of address spaces between applications is addressed by this control.The isolationof address spaces also serves to protect processes against modification by other processes. |
| FPT_AEX_EXT.4 | Domain Isolation | SC-3 | Security Function Isolation | A conformant TOE has the ability to isolate non- securityfrom security functions in order to prevent any tampering or unauthorized access. |


<a id="page-18"></a><!-- page:18 -->

| CommonCriteriaVersion3.xSFR | CommonCriteriaVersion3.xSFR | NISTSP800-53Revision5 Control Supports | NISTSP800-53Revision5 Control Supports | Comments and Observations |
| --- | --- | --- | --- | --- |
| FPT_JTA_EXT.1 | JTAG Disablement | SI-16 | Memory Protection | A conformant TOE supports this control by preventing unauthorized accessto system memory through aJTAG interface. |
| FPT_KST_EXT.1 | Key Storage | AC-3(11) | Access Enforcement: Restrict Access to Specific Information Types | A conformant TOE stores key data in such a way that itis neverplaced in readablepersistent storage asplaintext.This supports the control by ensuring that key data is always stored in a locationwhere access to it can be restricted. |
| FPT_KST_EXT.1 | Key Storage | SC-12 | Cryptographic Key Establishment and Management | A conformant TOE supports the key storage portion of this control by ensuring that cryptographic key data is not stored insecurely. |
| FPT_KST_EXT.1 | Key Storage | SC-28 | Protection of Information at Rest | A conformant TOE can support this control if the organizationdefines key data as information at rest that is subject to protection. |
| FPT_KST_EXT.2 | No Key Transmission | IA-5 | Authenticator Management | A conformant TOE supports part (g) of this control by ensuring that any secret key data that may be used as part of anauthenticatorisnot transmittedoutsidethe TOE boundary. |
| FPT_KST_EXT.2 | No Key Transmission | SC-12 | Cryptographic Key Establishment and Management | A conformant TOE supports the key storage portion of this control by ensuring that cryptographic key data is nottransmittedoutside the TOE boundary. |
| FPT_KST_EXT.3 | No Plaintext Key Export | IA-5 | Authenticator Management | A conformant TOE supports part (g)ofthis control by ensuring that any secretkey data that may be used as part of an authenticator is not exported from the TOE. |
| FPT_KST_EXT.3 | No Plaintext Key Export | SC-12 | Cryptographic Key | A conformant TOE supportsthekey storage |


<a id="page-19"></a><!-- page:19 -->

| CommonCriteriaVersion3.xSFR | CommonCriteriaVersion3.xSFR | NISTSP800-53Revision5 Control Supports | NISTSP800-53Revision5 Control Supports | Comments and Observations |
| --- | --- | --- | --- | --- |
|  |  |  | Establishment and Management | portion of this control by ensuring that cryptographic key data is not exported from the TOE. |
| FPT_NOT_EXT.1 | Self-Test Notification | SI-6 | Security and Privacy Function Verification | A conformant TOE may support part (c) of this control if the SFR selectionincludes notifying the administrator of a self- test failure.By transitioning to a non- operational mode.The TSF also satisfies part (d) of thiscontrol through implementation of a failure response. |
| FPT_NOT_EXT.1 | Self-Test Notification | SI-7(8) | Software, Firmware,and Information Integrity: Auditing Capability for Significant Events | (selection-dependent)A conformant TOE may have the abilityto audit failed integrity tests depending on the selections made in this SFR.Note that the SFR applies to all self-test failures in general, but onlythoserelatedto integrity apply to this control. |
| FPT_NOT_EXT.1 | Self-Test Notification | SC-24 | Fail in Known State | (selection-dependent) A conformant TOE will transitionintothelocked stateuponthedetection of a self-test failure and potentiallyotherfailures depending on the selections made in this SFR. |
| FPT_STM.1 | Reliable Time Stamps | AU-8 | Time Stamps | A conformant can generate and use time stampsaddresses the actionsdefined in this control. |
| FPT_STM.1 | Reliable Time Stamps | SC-45 | System time Synchronization | A conformant TOE can synchronize theTOE's internalclockwith an NTPserver or carrier network clock. |
| FPT_TST_EXT.1 | TSF Cryptographic Functionality | SI-6 | Security and Privacy Function Verification | A conformant TOE has theabilitytoverifythe correct operation of its |


<a id="page-20"></a><!-- page:20 -->

| CommonCriteriaVersion3.xSFR | CommonCriteriaVersion3.xSFR | NISTSP800-53Revision5 Control Supports | NISTSP800-53Revision5 Control Supports | Comments and Observations |
| --- | --- | --- | --- | --- |
|  | Testing |  |  | cryptographic functionality. |
| FPT_TST_EXT.2/PREKER NEL | TSF Integrity Checking (Pre- Kernel) | SI-7 | Software, Firmware, and Information Integrity | A conformant TOE has theabilitytoverifythe integrityof theTOE's software components thatcanbeconsidereda subset of the actions availableforselection and assignmentin the SFR. |
| FPT_TST_EXT.2/PREKER NEL | TSF Integrity Checking (Pre- Kernel) | SI-7(1) | Software, Firmware, and Information Integrity: Integrity Checks | A conformant TOE has the ability toverify the integrity of theboot chain priorto execution. |
| FPT_TST_EXT.2/PREKER NEL | TSF Integrity Checking (Pre- Kernel) | SI-7(6) | Software, Firmware, and Information Integrity: Cryptographic Protection | A conformant TOE has theabilitytoimplement cryptographic mechanisms to detect unauthorized change. |
| FPT_TST_EXT.2/PREKER NEL | TSF Integrity Checking (Pre- Kernel) | SI-7(9) | Software, Firmware, and Information Integrity: Verify Boot Process | A conformant TOEhas the abilitytoverify the integrity of the boot process. |
| FPT_TUD_EXT.1 | TSF Version Query | CM-8 | System Component Inventory | A conformant TOE supports this control to theextent thatit unambiguouslyidentify itself and any installed applications, which can be used as inputs when defining a component inventory. |
| FPT_TUD_EXT.2 | TSF Update Verification | CM-14 | Signed Components | A conformant TOEhas theabilitytorequirethat third-party applications running on it use signed updates. |
| FPT_TUD_EXT.2 | TSF Update Verification | SI-7(1) | Software, Firmware, and Information Integrity: Integrity Checks | A conformant TOEhas the abilitytoverify the integrity of updates to itself. |
| FPT_TUD_EXT.3 | Application Signing | CM-14 | Signed Components | A conformant TOEwill ensurethatupdatesare not installed unless a valid code signing certificate is provided. |
| FPT_TUD_EXT.3 | Application Signing | SI-7(15) | Software, | A conformant TOEwill |


<a id="page-21"></a><!-- page:21 -->

| CommonCriteriaVersion3.xSFR | CommonCriteriaVersion3.xSFR | NISTSP800-53Revision5 Control Supports | NISTSP800-53Revision5 Control Supports | Comments and Observations |
| --- | --- | --- | --- | --- |
|  |  |  | Firmware, and Information Integrity: Code Authentication | ensure that updates are not installed unless a valid code signing certificate is provided. |
| FTA_SSL_EXT.1 | TSF- and User- Initiated Locked State | AC-11 | Device Lock | A conformant TOE has the ability toinitiate a device lock after a defined period of time or upon userrequest |
| FTA_SSL_EXT.1 | TSF- and User- Initiated Locked State | AC-11(1) | Device Lock: Pattern-Hiding Displays | A conformant TOEhas the ability obfuscate the display when inthe locked state. |
| FTA_TAB.1 | DefaultTOEAccess Banners | AC-8 | SystemUse Notification | TheTOE displays an advisory warningto the user prior to authentication. |
| FTA_TAB.1 | DefaultTOEAccess Banners | PL-4 | Rules of Behavior | TheTOE displays an advisory warning to the user prior to authentication to identify the rules that describetheir responsibilities and expected behaviorfor information and system usage, security,and privacy. |
| FTP_ITC_EXT.1 | Trusted Channel Communication | IA-3 | Device Identification and Authentication | A conformant TOE supports this control by providing 802.1X as a method of device authentication over a WLAN. |
| FTP_ITC_EXT.1 | Trusted Channel Communication | IA-3(1) | Device Identification and Authentication: Cryptographic Bidirectional Authentication | The use of EAP-TLS as part of establishing WLANcommunications allowsaconformantTOE tosupport thiscontrol by providing cryptographic bidirectional authenticationfor wireless devices. |
| FTP_ITC_EXT.1 | Trusted Channel Communication | SC-8 | Transmission Confidentiality and Integrity | A conformant TOE has theabilitytoensurethe confidentiality and integrity ofinformation transmittedbetweenthe TOEand anothertrusted IT product. |
| FTP_ITC_EXT.1 | Trusted Channel Communication | SC-8(1) | Transmission Confidentiality | The use of the cryptographic protocols |


<a id="page-22"></a><!-- page:22 -->

| CommonCriteriaVersion3.xSFR | CommonCriteriaVersion3.xSFR | NISTSP800-53Revision5 Control Supports | NISTSP800-53Revision5 Control Supports | Comments and Observations |
| --- | --- | --- | --- | --- |
|  |  |  | and Integrity: Cryptographic Protection | specified in the SFR ensuresthe confidentiality and integrityofinformation transmittedbetweenthe TOEandanother trusted IT product. |
| Optional Requirements (presented alphabetically) | Optional Requirements (presented alphabetically) | Optional Requirements (presented alphabetically) | Optional Requirements (presented alphabetically) | Optional Requirements (presented alphabetically) |
| FIA_UAU_EXT.4 | Secondary User Authentication | IA-2(1) | Identification and Authentication (Organizational Users): Multi-Factor Authentication to Privileged Accounts | AconformantTOEhas the ability to implement access control policies thatprohibit access to Enterpriseresources until a secondary authentication factoris provided by the user. |
| FIA_UAU_EXT.4 | Secondary User Authentication | IA-2(2) | Identification and Authentication (Organizational Users): Multi-Factor Authentication to Non- Privileged | A conformant TOE has theabilitytoimplement access control policies that prohibit access to Enterprise resources until a secondary authenticationfactoris provided by the user. |
| Accounts Objective Requirements(presented alphabetically) | Accounts Objective Requirements(presented alphabetically) | Accounts Objective Requirements(presented alphabetically) | Accounts Objective Requirements(presented alphabetically) | Accounts Objective Requirements(presented alphabetically) |
| FAU_SEL.1 | Selective Audit | AU-12 | Audit Record Generation | A conformant TOE has the ability to support part (b) of this control by providing a mechanism todeterminethesetof auditable eventsthat result in the generation ofaudit records. |
| FCS_RBG_EXT.2 | Random Bit GeneratorState Preservation | SC-12 | Cryptographic Key Establishment and Management | A conformant TOE supports the key generationfunction of this control through its handlingofrandombit generation. |
| FCS_RBG_EXT.3 | Support for Personalization String | SC-12 | Cryptographic Key Establishment and Management | A conformant TOE's preservation of its DRBG statebetweenpower cycles provides assurance ofavailability for random bit generationservices. |
| FCS_SRV_EXT.2 | Cryptographic Key StorageServices | SC-13 | Cryptographic Protection | A conformant TOE has the ability to perform encryption and decryption aswell as |


<a id="page-23"></a><!-- page:23 -->

| CommonCriteriaVersion3.xSFR | CommonCriteriaVersion3.xSFR | NISTSP800-53Revision5 Control Supports | NISTSP800-53Revision5 Control Supports | Comments and Observations |
| --- | --- | --- | --- | --- |
|  |  |  |  | cryptographichashing and cryptographic signature services using NSA-approved and FIPS- validated algorithms. |
| FDP_ACF_EXT.3 | SecurityAttribute Based Access Control | AC-3 | Access Enforcement | A conformant TOE supports this control by preventing simultaneous write andexecute permissions except in specific cases. This supports the control provided that enforcementofthese restrictionsis consistent with organizational policies as defined by AC-1. |
| FDP_BCK_EXT.1 | Application Backup | N/A | N/A | WhileNIST SP 800-53 includes controls for the backupofinformation system data, there is no securitycontrolforthe abilitytodeliberately excludeitemsfromthe backup function. |
| FDP_BLT_EXT.1 | Limitation of Bluetooth Device Access | AC-3 | Access Enforcement | A conformant TOE can enforce accesscontrol on the Bluetooth interface by limiting its use to certain applications only. This supports the control provided that enforcementofthese restrictionsisconsistent with organizational policies as defined by AC-1. |
| FDP_BLT_EXT.1 | Limitation of Bluetooth Device Access | AC-18 | Wireless Access | A conformantTOE requires a service to be authorizedbeforeitcan communicate with a paired Bluetoothdevice. |
| FDP_BLT_EXT.1 | Limitation of Bluetooth Device Access | IA-9 | Service Identification and Authentication | A conformant TOE supportsidentificationof servicesby limiting the services thatcan invoke the Bluetoothinterface. |
| FIA_X509_EXT.4 | X509 Certificate Enrollment | AC-18(1) | Wireless Access: Authentication and Encryption | A conformant TOE supportsthe authenticationportionof |


<a id="page-24"></a><!-- page:24 -->

| CommonCriteriaVersion3.xSFR | CommonCriteriaVersion3.xSFR | NISTSP800-53Revision5 Control Supports | NISTSP800-53Revision5 Control Supports | Comments and Observations |
| --- | --- | --- | --- | --- |
|  |  |  |  | this control by supportingenrollmentof certificates that are subsequentlyused for authentication. |
|  |  | IA-5 | Authenticator Management | A conformant TOE has the ability torequest certificateenrollment whichserves as initial authenticator content, satisfying part (b) of this control. |
|  |  | IA-5(2) | Authenticator Management: Public Key-Based Authentication | A conformantTOEwill validatecertificate responses,satisfyingpart (a) of this control. |
| FIA_X509_EXT.5 | X509 Certificate Requests | IA-5 | Authenticator Management | A conformant TOE has theabilitytogenerate certificaterequest messages that can be used to establish initial authenticator content, satisfying part (b) of this control. |
| FIA_X509_EXT.5 | X509 Certificate Requests | IA-5(2) | Authenticator Management: Public Key-Based Authentication | A conformantTOEwill validatecertificate responses,satisfying part (a) of this control. |
| FMT_SMF_EXT.3 | Current Administrator | AC-6(7) | Least Privilege: Review ofUser Privileges | A conformant TOE will provide the ability to enumeratethe administrators of the TOE and the privileges assigned to them. |
| FPT_AEX_EXT.5 | Kernel Address Space Layout Randomization | SI-16 | Memory Protection | A conformant TOEwill provide ASLR and for the base address of any user-spacememoryto consist of at least 8 unpredictablebits that addresses the control's broaderrequirementfor memory protection. |
| FPT_AEX_EXT.6 | Write orExecute Memory Page Permissions | SI-16 | Memory Protection | A conformant TOE will have the ability to enforce read,write and execute permissions on every page of physical memorythataddresses the control'sbroader requirement for memory protection. |


<a id="page-25"></a><!-- page:25 -->

| CommonCriteriaVersion3.xSFR | CommonCriteriaVersion3.xSFR | NISTSP800-53Revision5 Control Supports | NISTSP800-53Revision5 Control Supports | Comments and Observations |
| --- | --- | --- | --- | --- |
| FPT_AEX_EXT.7 | Heap Overflow Protection | N/A | N/A | There is no control that specifically relates to buffer overflow. |
| FPT_BBD_EXT.1 | Application Processor Mediation | SC-3(1) | Security Function Isolation: Hardware Separation | A conformant TOE will separatebaseband processor codefrom accessing application processorresources. |
| FPT_BLT_EXT.1 | Limitation of Bluetooth Profile Support | IA-3 | Device Identification and Authentication | A conformantTOE supports this control by providing a method to limit thedevicesthatare permitted tobe authenticatedoverthe Bluetooth interface. |
| FPT_NOT_EXT.2 | Software Integrity Verification | IA-3(4) | Device Identification and Authentication: Device Attestation | A conformant TOE will provide software integrityverification values as a method of device attestation. |
| FPT_TST_EXT.2/ POSTKERNEL | TSFIntegrity Checking (Post- Kernel) | SI-7 | Software, Firmware, and Information Integrity | A conformant TOE has theabilitytoverifythe integrityof theTOE's software components thatcanbe considered a subset of the actions availableforselection and assignmentin the SFR. |
| FPT_TST_EXT.2/ POSTKERNEL | TSFIntegrity Checking (Post- Kernel) | SI-7(1) | Software, Firmware, and Information Integrity: Integrity Checks | A conformantTOEhas theabilitytoverifythe integrityofexecutable codepriorto execution. |
| FPT_TST_EXT.2/ POSTKERNEL | TSFIntegrity Checking (Post- Kernel) | SI-7(6) | Software, Firmware, and Information Integrity: Cryptographic Protection | A conformant TOEhas theabilitytoimplement cryptographic mechanismsto detect unauthorized change. |
| FPT_TUD_EXT.5 | Application Verification | CM-14 | Signed Components | A conformant TOEwill require an x.509v3 certificate in orderto permit theinstallationof mobile applications. |
| FPT_TUD_EXT.6 | Trusted Update Verification | N/A | N/A | WhileNIST SP 800-53 includes controlsfor software updates,there is no security control to ensurethatacurrentor later version is installed |


<a id="page-26"></a><!-- page:26 -->

| CommonCriteriaVersion3.xSFR | CommonCriteriaVersion3.xSFR | NISTSP800-53Revision5 Control Supports | NISTSP800-53Revision5 Control Supports | Comments and Observations |
| --- | --- | --- | --- | --- |
|  |  |  |  | other than the current version. |
| Implementation-Based Requirements (presented alphabetically) | Implementation-Based Requirements (presented alphabetically) | Implementation-Based Requirements (presented alphabetically) | Implementation-Based Requirements (presented alphabetically) | Implementation-Based Requirements (presented alphabetically) |
| FDP_UPC_EXT.1/BLUET OOTH | Inter-TSFUserData Transfer Protection (Bluetooth) | AC-18 | WirelessAccess | A conformantTOEhas the ability to communicate with a paired Bluetooth device. The extent towhich this functionality satisfies the controlisbased on the extenttowhich the supported Bluetooth functionality aligns with organizational policies for wireless access. |
| Selection-Based Requirements(presented alphabetically) | Selection-Based Requirements(presented alphabetically) | Selection-Based Requirements(presented alphabetically) | Selection-Based Requirements(presented alphabetically) | Selection-Based Requirements(presented alphabetically) |
| FCS_CKM_EXT.7 | Cryptographic Key Support (REK) | SC-12 | Cryptographic Key Establishment and Management | If consistent with organizational requirements, a conformant TOE supports the key management portion of this control through ensuring appropriate measuresforthe generation and storage of its REK. |
| FDP_ACF_EXT.2 | Access Controlfor System Resources | AC-3(11) | Access Enforcement: Restrict Access to Specific Information Types | A conformant TOE supports this control by enforcing access control against system repositories.The control is supported to the extentthatthese repositories align with thosespecifiedbythe organizationasrequiring access control. |
| FPT_TST_EXT.3 | TSF Integrity Testing | CM-14 | Signed Components | A conformant TOE will ensure that code is not executed unless avalid code signing certificate is provided. |
| FPT_TST_EXT.3 | TSF Integrity Testing | SI-7(15) | Software, Firmware, and Information Integrity: Code Authentication | A conformant TOE will ensurethatcodeisnot executed unless avalid code signing certificate is provided. |
| FPT_TUD_EXT.4 | Trusted Update Verification | CM-14 | Signed Components | A conformant TOE will require an x.509v3 certificate in order to permit the installation of |


<a id="page-27"></a><!-- page:27 -->

| CommonCriteriaVersion3.xSFR | NISTSP800-53Revision5 ControlSupports | Commentsand Observations |
| --- | --- | --- |
|  |  | mobileapplications. |

