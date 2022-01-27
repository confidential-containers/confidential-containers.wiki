# Glossary

> **Note:**
>
> Many terms not defined here are defined in the
> [Kata Containers glossary](https://github.com/kata-containers/kata-containers/wiki/Glossary).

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

[Attestation agent](https://github.com/confidential-containers/attestation-agent).
A user space authentication service. The Attestation Agent provides
secrets to guest user space after facilitating the measurement of the
guest. Usually these secrets are container decryption keys used by
[`ocicrypt-rs`](https://github.com/containers/ocicrypt-rs) to decrypt
confidential workloads. The Attestation Agent has a modular interface
that supports many different [Key Broker Clients](#kbc) (KBCs). KBCs
carry out secret provisioning in conjunction with a trusted
[Key Broker Server](#kbs) (KBS).

### AE

Authenticated Encryption.

### AEAD

[Authenticated Encryption](#ae)
with Associated Data assures the confidentiality and authenticity of the data.

Authenticated Encryption.
## B

## C

### CA

Certificate Authority.

### CC

[Confidential Containers](https://github.com/confidential-containers).

### CCC

[Confidential Computing Consortium](https://confidentialcomputing.io).

### CFV

Configuration Firmware Volume.

### CNCF

[Cloud Native Computing Foundation](https://www.cncf.io).

### CNS

Cloud Native Security.

### CSP

Cloud Service Provider or Cryptographic Service Provider.

## D

## E

### E2E

"End to end".

### EAA

Enclave Attestation Architecture.

### EFI

Extensible Firmware Interface.

### EHD

Enclave Held Data.

## F

### FV

Firmware Volume. See [CFV](#cfv).

### FW

Firmware.

## G

### GCM

Galois/Counter Mode.

### GOP

- Graphics Output Protocol.
- Guest Owner Proxy. Another term for [KBS](#kbs).

### GUID

Globally Unique Identifier.

## H

### HE

Homomorphic Encryption.

### HKD

Host Key Document. IBM specific host certificate.

### HSM

Hardware Security Module.

### HW-TEE

Hardware-based [TEE](#tee).

## I

### IAAS

Infrastructure as a Service.

### Image specification

The [OCI Image Format specification](https://github.com/opencontainers/image-spec/blob/main/spec.md).

### Intel SECL-DC

[Intel Security Libraries for Data Center](https://github.com/intel-secl).
An open-source remote attestation implementation.

### ISECL

See [Intel SECL-DC](#intel-secl-dc).

### ISV

Independent Software Vendor.

## J

## K

### Kata Containers

- [Kata Containers web site](https://katacontainers.io) 
- [Kata Containers code on GitHub](https://github.com/kata-containers)
- [Kata Containers glossary](https://github.com/kata-containers/kata-containers/wiki/Glossary)

### KBC

Key Broker Client. A KBC is a module of the [Attestation Agent](#aa)
and a client of a [KBS](#kbs). A KBC carries out whatever operations
are required from a guest to facilitate a measurement and receives
secrets from a trusted [KBS](#kbs). An _online_ KBC creates a
persistent secure connection with a KBS that can be used to receive
secrets for the duration of the guest. An _offline_ KBC does not have
a persistent secure connection and instead relies on secret material
injected at startup or provided via a secure boot image.
 
### KBS 

Key Broker Service. A trusted service that verifies guest measurements
and conditionally provides secrets to a [KBC](#kbc).

### KEK

Key Encryption Key.

### KMIP

[Key Management Interoperability Protocol](https://en.wikipedia.org/wiki/Key_Management_Interoperability_Protocol).

### KMS

Key Management Service.

### KPP

Key Provider Protocol.

## L

### LEK

Layer Encryption Key.

### LUKS

Linux Unified Key Setup. Linux disk encryption specification used by
`dm-crypt` and `cryptsetup`.

## M

### MIM

See [MITM](#mitm).

### MITM

Man In The Middle. A "bad actor" (malicious entity) attempting to
listen to and possibly modify a secure communication between two
parties.

## N

## O

### OEM

Original Equipment Manufacturer.

### OPA

[Open Policy Agent](https://www.openpolicyagent.org). Policy-based
control for cloud native environments.

### OVMF

[Open VM Firmware](https://wiki.ubuntu.com/UEFI/OVMF).
[UEFI](#uefi) firmware used by hypervisors.

## P

### PCR

Platform Configuration Register.

### PDH

Platform `Diffie-Hellman` Key.

### PKCS

A family of Public Key Cryptography Standards, and example being
PKCS#11.

### PKI

Public Key Infrastructure.

### PLBCO

Private Layer Block Cipher Options.

### PSP

Platform Security Processor.

## Q

## R

### RATS

[Remote Attestation Procedures](https://datatracker.ietf.org/doc/html/draft-ietf-rats-architecture-12.txt).

## S

### SEV

[AMD's Secure Encrypted Virtualization](https://developer.amd.com/sev).
Uses one key per virtual machine to isolate guests and the hypervisor
from one another.

### SEV-ES

[AMD's Secure Encrypted Virtualization-Encrypted State](https://developer.amd.com/sev).
Encrypts all CPU register contents when a VM stops running.

### SEV-SNP

AMD's Secure Nested Paging. SEV-SNP extends SEV-ES to provide integrity protection for memory pages.
Unlike SEV-ES, SEV-SNP provides an attestation report to the guest at runtime.

### SGX

See
[SGX in the Kata Containers Glossary](https://github.com/kata-containers/kata-containers/wiki/Glossary#sgx).

### SHA

Secure Hashing Algorithm. A family of cryptographic hash functions.

### SME

- [AMD's Secure Memory Encryption](https://developer.amd.com/sev).
  Uses a single key to encrypt system memory.
- Subject Matter Expert.
- Small / Medium sized Enterprise.

## T

### TB 

Trusted Boot.

### TDVF

[TDX](#tdx) Virtual Firmware.

### TCB

Trusted Computing Base.

### TD

Trust Domain.

### TDE

Transparent Data Encryption for databases.

### TDX

See
[TDX in the Kata Containers Glossary](https://github.com/kata-containers/kata-containers/wiki/Glossary#tdx).

### TEE

Trusted Execution Environment such as a [TPM](#tpm), [SGX](#sgx),
[TDX](#tdx) or [SEV](#sev).

### TLS

Transport Layer Security.

### TPM

Trusted Platform Module. A dedicated micro controller used to store
secrets such as cryptographic keys. A secure cryptographic processor.

### TXT

Intel's Trusted Execution Technology. A set of hardware extensions to
Intel processors and chipsets that allow the authenticity of a
system to be attested.

## U

### UEFI

Unified Extensible Firmware Interface.

### UUID

Universally Unique Identifier.

## V

### VPC

Virtual Private Cloud.

## W

## X

## Y

## Z

### `Zstandard`

A [compression algorithm](https://en.wikipedia.org/wiki/Zstandard).

### `zstd`

See [`Zstandard`](#zstandard).

---

[0-9](#0-9) |
[A](#a) | [B](#b) | [C](#c) | [D](#d) | [E](#e) | [F](#f) | [G](#g) |
[H](#h) | [I](#i) | [J](#j) | [K](#k) | [L](#l) | [M](#m) | [N](#n) |
[O](#o) | [P](#p) | [Q](#q) | [R](#r) | [S](#s) | [T](#t) | [U](#u) |
[V](#v) | [W](#w) | [X](#x) | [Y](#y) | [Z](#z)

---
