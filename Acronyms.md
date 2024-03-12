# Acronyms

> **Note:**
>
> Many terms not defined here are defined in the
> [Kata Containers glossary](https://github.com/kata-containers/kata-containers/wiki/Glossary).
>
> See also the [Glossary](Glossary) page.

---

[0-9](#0-9) |
[A](#a) | [B](#b) | [C](#c) | [D](#d) | [E](#e) | [F](#f) | [G](#g) |
[H](#h) | [I](#i) | [J](#j) | [K](#k) | [L](#l) | [M](#m) | [N](#n) |
[O](#o) | [P](#p) | [Q](#q) | [R](#r) | [S](#s) | [T](#t) | [U](#u) |
[V](#v) | [W](#w) | [X](#x) | [Y](#y) | [Z](#z)

---

## 0-9

## A

### AA

[Attestation agent](Glossary#attestation-agent).

### AE

[Authenticated Encryption](https://en.wikipedia.org/wiki/Authenticated_encryption).

### AEAD

[Authenticated encryption with associated data](https://en.wikipedia.org/wiki/Authenticated_encryption).

### AEK

Algorithm Encryption Key.

### ARK

AMD Root Key

### ASK

AMD SEV Key

### AP

IBM [Adjunct Processor](Glossary#adjunct-processor).

### AS

- [Attestation server](Glossary#attestation-server).
- [Attestation service](Glossary#attestation-service).

## B

## C

### CA

[Certificate Authority](https://en.wikipedia.org/wiki/Certificate_authority).

### CC

[Confidential Computing](https://github.com/confidential-containers) or
[Confidential Containers](https://github.com/confidential-containers).

### CCA

ARM [Confidential Computing Architecture](Glossary#confidential-computing-architecture).

### CCC

[Confidential Computing Consortium](https://confidentialcomputing.io).

### CDH

Confidential Data Hub.

### CEK

AMD [Chip Endorsement Key](https://www.amd.com/system/files/TechDocs/55766_SEV-KM_API_Specification.pdf). See also [VCEK](#vcek)

### CFV

[Configuration Firmware Volume](Glossary#cfv).

### CNCF

[Cloud Native Computing Foundation](https://www.cncf.io).

### CNS

[Cloud Native Security](https://kubernetes.io/docs/concepts/security/overview).

### COCO

Another term for [CC](#cc).

## CRL

[Certificate Revocation List](https://www.ietf.org/rfc/rfc3279.txt)

### CSI

[Container Storage Interface](Glossary#container-storage-interface).

### CSP

[Cloud Service Provider](https://www.redhat.com/en/topics/cloud-computing/what-are-cloud-providers) or [Cryptographic Service Provider](https://www.easytechjunkie.com/what-is-a-cryptographic-service-provider.htm).

### CVM

Confidential Virtual Machine (VM).

## D

### DCT

[Docker Content Trust](Glossary#docker-content-trust).

### DSS

[Digital Signature Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf)

## E

### E2E

[End to end](https://en.wikipedia.org/wiki/End-to-end).

### EAA

[Enclave Attestation Architecture](Glossary#enclave-attestation-architecture).

### ECDSA

[Elliptical Curve Digital Signature Algorithm](https://en.wikipedia.org/wiki/Elliptic_Curve_Digital_Signature_Algorithm)

### EFI

[Extensible Firmware Interface](https://en.wikipedia.org/wiki/Unified_Extensible_Firmware_Interface).

### EHD

[Enclave Held Data](Glossary#enclave-held-data).

### ES

See [SEV-ES](#sev-es)

## F

### FIPS

[Federal Information Processing Standards](https://en.wikipedia.org/wiki/Federal_Information_Processing_Standards)

### FV

Firmware Volume, See [Configuration Firmware Volume](Glossary#configuration-firmware-volume).

### FW

Firmware.

## G

### GCM

[Galois/Counter Mode](https://en.wikipedia.org/wiki/Galois/Counter_Mode).

### GODH

Guest Owner's Diffie-Hellman, a terminology used notably by [sevctl](https://github.com/platten/sevctl/blob/main/README.md).

### GOP

[Guest owner proxy](Glossary#guest-owner-proxy), another term for [Key Broker Service](Glossary#key-broker-service). In the context of EFI firmware, refers to [Graphics output protocol](https://edk2-docs.gitbook.io/edk-ii-uefi-driver-writer-s-guide/23_graphics_driver_design_guidelines/232_graphics_output_protocol_implementation).

### GSC

[Gramine Shielded Containers](Glossary#gramine-shielded-containers).

### GUID

[Globally Unique Identifier](https://en.wikipedia.org/wiki/Universally_unique_identifier).

See also [UUID](#uuid).

## H

### HE

[Homomorphic encryption](https://en.wikipedia.org/wiki/Homomorphic_encryption).

### HKD

[Host key document](https://www.ibm.com/docs/linuxonibm/com.ibm.linux.z.lxse/lxse_t_verify.html), IBM-specific host certificate.

### HSM

[Hardware security module](https://csrc.nist.gov/glossary/term/Hardware_Security_Module_HSM).

### HW-TEE

Hardware-based [trusted execution environment](Glossary#trusted-execution-environment).

## I

### IAAS

Infrastructure as a Service.

### ISECL

[Intel Security Libraries for the Data Center](Glossary#intel-security-libraries-for-the-data-center).

### ISV

[Independent Software Vendor](https://en.wikipedia.org/wiki/Independent_software_vendor).

## J

## K

### KBC

[Key broker client](Glossary#key-broker-client).

### KBS

[Key broker service](Glossary#key-broker-service).

### KDS

AMD [Key Derivation Service](https://www.amd.com/system/files/TechDocs/57230.pdf), allowing cloud providers to generate keys for their customers.

### KEK

[Key Encryption Key](Glossary#key-encryption-key).

### KMIP

[Key Management Interoperability Protocol](https://en.wikipedia.org/wiki/Key_Management_Interoperability_Protocol).

### KMS

[Key Management Service](Glossary#key-management-service).

### KPP

[Key Provider Protocol](https://github.com/containers/ocicrypt/blob/main/docs/keyprovider.md).

## L

### LA

[Local attestation](Glossary#local-attestation).

### LEK

[Layer Encryption Key](Glossary#layer-encryption-key).

### LUKS

[Linux Unified Key Setup](https://en.wikipedia.org/wiki/Linux_Unified_Key_Setup),
Linux disk encryption specification used by `dm-crypt` and `cryptsetup`.

## M

### MIM

Alternate form for [MITM](#mitm).

### MITM

[Man in the middle](https://en.wikipedia.org/wiki/Man-in-the-middle_attack) or,
more infrequently, [Meet in the middle](https://en.wikipedia.org/wiki/Meet-in-the-middle_attack),
two forms of attack.

## N

## O

### OCA

[Owner's Certificate Authority](https://github.com/virtee/sevctl), a certificate and key provided used to provision AMD SEV systems.

### OEM

[Original Equipment Manufacturer](https://en.wikipedia.org/wiki/Original_equipment_manufacturer).

### OPA

[Open Policy Agent](https://www.openpolicyagent.org),
policy-based control for cloud native environments.

### OVMF

[Open VM Firmware](https://wiki.ubuntu.com/UEFI/OVMF),
[UEFI](#uefi) firmware used by hypervisors.

## P

### PAL

[Platform Adaptation Layer](Glossary#platform-adaptation-layer).

### PCR

[Platform Configuration Register](Glossary#platform-configuration-register).

### PDH

[Platform Diffie-Hellman Key](Glossary#platform-diffie-hellman-key).

### PEF

[Protected Execution Facility](Glossary#protected-execution-facility).

### PEK

AMD [Platform Endorsement Key](Glossary#platform-endorsement-key), an asymetric signing key generated during one-time configuration, used to sign the [PDH](#pdh).

### PEM

[Privacy Enhanced Mail](Glossary#privacy-enhanced-mail).

### PKCS

[Public Key Cryptography Standards](https://en.wikipedia.org/wiki/PKCS).

### PKI

[Public Key Infrastructure](https://en.wikipedia.org/wiki/Public_key_infrastructure).

### PLBCO

[Private Layer Block Cipher Options](Glossary#private-layer-block-cipher-option).

### PSP

[Platform Security Processor](Glossary#platform-security-processor).

## Q

### QGS

[SGX](Glossary#software-guard-extensions) Quote Generation Service / Quote Generation Server.

## R

### RA

[Remote attestation](Glossary#remote-attestation).

### RATS

[Remote Attestation Procedures](https://datatracker.ietf.org/doc/html/draft-ietf-rats-architecture-12.txt).

### RCAR

[Request Challenge Attestation Response](Glossary#request-challenge-attestation-response).

### RTMR

[Runtime measurement register](https://docs.kernel.org/x86/tdx.html#attestation).

## S

### SCE

[Secure Code Execution](Glossary#secure-code-execution).

### SE

IBM [Secure Execution](Glossary#secure-execution-for-linux).

### SECL-DC

[Intel Security Libraries for the Data Center](Glossary#intel-security-libraries-for-the-data-center).

### SEV

[AMD's Secure Encrypted Virtualization](https://developer.amd.com/sev).
Provides memory encryption, using one key per virtual machine to isolate guests
and the hypervisor from one another.

### SEV-ES

[AMD's Secure Encrypted Virtualization-Encrypted State](https://www.amd.com/system/files/TechDocs/Protecting%20VM%20Register%20State%20with%20SEV-ES.pdf)
Adds CPU state integrity protection to SEV by encrypting all CPU register
contents in the hypervisor-accessible state.

### SEV-SNP

[AMD's Secure Encrypted Virtualization Secure Nested Paging](https://www.amd.com/system/files/TechDocs/SEV-SNP-strengthening-vm-isolation-with-integrity-protection-and-more.pdf).
SEV-SNP extends [SEV-ES](#sev-es) to provide integrity protection for memory pages,
interrupts and more.

Unlike SEV-ES, SEV-SNP provides an attestation report to the guest at runtime.

### SGX

[Intel Software Guard Extensions](https://www.intel.com/content/www/us/en/developer/tools/software-guard-extensions/overview.html).

See also [SGX in the Kata Containers Glossary](https://github.com/kata-containers/kata-containers/wiki/Glossary#sgx).

### SHA

[Secure Hash Algorithm](https://en.wikipedia.org/wiki/Secure_Hash_Algorithms),
a family of cryptographically secure hash functions.

### SME

[AMD's Secure Memory Encryption](https://developer.amd.com/wordpress/media/2013/12/AMD_Memory_Encryption_Whitepaper_v7-Public.pdf).
Traditionally, this can also refer to [Subject Matter Expert](https://en.wikipedia.org/wiki/Subject-matter_expert)
or [Small / Medium sized Enterprise](https://en.wikipedia.org/wiki/Small_and_medium-sized_enterprises).

### SNP

See [SEV-SNP](#sev-snp)

### SVM

[Secure Virtual Machine](Glossary#secure-virtual-machine).

### SVSM

[Secure VM Service Module](https://lore.kernel.org/linux-coco/ca480b3f-be7c-4c78-a69e-06771e578308@amd.com), services taking advantage of [VMPL](#vmpl) to 

## T

### TB

[Trusted Boot](Glossary#trusted-boot).

### TCB

[Trusted Computing Base](Glossary#trusted-computing-base).

### TCM

[Target Core Mailbox](Glossary#target-core-mailbox).

### TCMU

[Target Core Mailbox in Userspace](Glossary#target-core-mailbox-in-userspace).

### TD

[Trust Domain](Glossary#trust-domain).

### TDE

[Transparent Data Encryption](https://en.wikipedia.org/wiki/Transparent_data_encryption).

### TDVF

[TDX Virtual Firmware](Glossary#tdx-virtual-firmware).

### TDX

[Intel Trusted Domain Extensions](Glossary#trusted-domain-extensions).

### TEE

[Trusted Execution Environment](https://en.wikipedia.org/wiki/Trusted_execution_environment),
such as can be provided by a [TPM](#tpm), [SGX](#sgx), [TDX](#tdx) or [SEV](#sev).

### TLS

[Transport Layer Security](https://en.wikipedia.org/wiki/Transport_Layer_Security).

### TPM

[Trusted platform module](https://en.wikipedia.org/wiki/Trusted_Platform_Module),
a dedicated micro controller used to store secrets such as cryptographic keys,
a secure cryptographic processor.

### TSM

[TEE](#tee) Security Manager.

### TVM

Trusted Virtual Machine (VM).

### TXT

[Intel Trusted Execution Technology](https://en.wikipedia.org/wiki/Trusted_Execution_Technology),
a set of hardware extensions to Intel processors and chipsets that allow the
authenticity of a system to be attested.

## U

### UEFI

[Unified Extensible Firmware Interface](https://en.wikipedia.org/wiki/Unified_Extensible_Firmware_Interface),
a standardized version of EFI.

### UIO

[Userspace I/O](Glossary#userspace-io).

### UPM

Unmapped Private Memory.

### UUID

[Universally Unique Identifier](https://en.wikipedia.org/wiki/Universally_unique_identifier).

See also [GUID](#guid).

## V

### VCEK

AMD [Versioned Chip Endorsement Key](https://www.amd.com/system/files/TechDocs/57230.pdf), derived from a chip-unique seed. See also [CEK](#cek)

### VLEK

AMD [Versioned Loaded Endorsement Key](https://www.amd.com/system/files/TechDocs/56860.pdf), derived from seed in Key Derivation Service (KDS), typically given to cloud provider.

### VPC

[Virtual Private Cloud](https://en.wikipedia.org/wiki/Virtual_private_cloud).

### VMPL

[Virtual Machine Privilege Level](https://www.amd.com/system/files/TechDocs/SEV-SNP-strengthening-vm-isolation-with-integrity-protection-and-more.pdf), a new optional feature in [AMD-SEV](#amd-sev) which allows a guest virtual machine to divide its address space into four levels, which can be used to provide hardware-isolated abstraction layers within a VM. See [SVSM](#svsm) for an application

## W

## X

## Y

## Z

### `zstd`

[`Zstandard`](Glossary#zstandard).

---

[0-9](#0-9) |
[A](#a) | [B](#b) | [C](#c) | [D](#d) | [E](#e) | [F](#f) | [G](#g) |
[H](#h) | [I](#i) | [J](#j) | [K](#k) | [L](#l) | [M](#m) | [N](#n) |
[O](#o) | [P](#p) | [Q](#q) | [R](#r) | [S](#s) | [T](#t) | [U](#u) |
[V](#v) | [W](#w) | [X](#x) | [Y](#y) | [Z](#z)

---
