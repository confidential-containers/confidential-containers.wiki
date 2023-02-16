# Glossary

> **Note:**
>
> Many terms not defined here are defined in the
> [Kata Containers glossary](https://github.com/kata-containers/kata-containers/wiki/Glossary).
>
> See also the [Acronyms](Acronyms) page.

---

[0-9](#0-9) |
[A](#a) | [B](#b) | [C](#c) | [D](#d) | [E](#e) | [F](#f) | [G](#g) |
[H](#h) | [I](#i) | [J](#j) | [K](#k) | [L](#l) | [M](#m) | [N](#n) |
[O](#o) | [P](#p) | [Q](#q) | [R](#r) | [S](#s) | [T](#t) | [U](#u) |
[V](#v) | [W](#w) | [X](#x) | [Y](#y) | [Z](#z)

---

## 0-9

## A

### Adjunct Processor

IBM Adjunct Processor (AP) is the bus used by IBM Crypto Express hardware security modules on IBM Z & LinuxONE (s390x).

### Asymmetric encryption

A form of cryptography that uses different keys for encryption and
decryption. See [Public Key Cryptography](#public-key-cryptography).

### Attestation

A process allowing to establish the identity or integrity of a computer
resource. In the case of confidential containers, attestation offers guarantees
to the owner about the [execution environment](#trusted-execution-environment)
as well as about the workload running in it.

See [Attestation agent](#attestation-agent).

### Attestation agent

A user space authentication service that runs as a daemon inside the
VM guest. It provides services to an [encrypted container
library](#encrypted-container-library) to help decrypt the encrypted
image layers.

The [Attestation Agent](https://github.com/confidential-containers/attestation-agent)
provides secrets to guest user space after facilitating the [measurement](#measurement) of the
guest. Usually these secrets are container decryption keys used by
the encrypted container library to decrypt confidential workloads.

The Attestation Agent has a modular interface that supports many
different [Key Broker Clients](#key-broker-client) (KBCs). KBCs carry
out secret provisioning in conjunction with a trusted
[Key Broker Service](#key-broker-service) (KBS):

- [Encryption](#encryption)

  A `GetResource` gRPC call to the agent results in it requesting
  one of the following resources:

  - Public keyring (the [Key Encryption Key](#key-encryption-key)) from the KBS.
  - [Policy File](#policy-file).
  - [`sigstore`](#sigstore).
  - Configuration file.

- [Decryption](#decryption)

  An [encrypted container library](#encrypted-container-library) makes an
  [`UnWrapKey`](#unwrapkey) `KeyProvider` gRPC call. The agent selects
  the appropriate [KBC](#key-broker-client) by looking at the name
  specified in the `UnwrapKey` call and uses this to call the
  appropriate KBS to decrypt the encrypted payload stored in the image
  layer annotation.

Decoupling the encrypted container library from the KBS implementations
provides flexibility since the agent can provide a generic, consistent
interface to potentially differing KBS implementations.

In [RATS](#remote-attestation-procedures) parlance, the AA is the _"attester"_.

See [Encrypted Container Image](#encrypted-container-image).

### Attestation server

A server, such as the [attestation agent](#attestation-agent), that
provides [attestation](#attestation) services.

### Attestation service

Verifies the [measurement](#measurement) provided to it by the
[key broker service](#key-broker-service).

In [RATS](#remote-attestation-procedures) parlance, the AS is the _"verifier"_.

### Authenticated Encryption

A [form of encryption](https://en.wikipedia.org/wiki/Authenticated_encryption)
that assures the confidentiality and authenticity of data.

### Authenticated Encryption with Associated Data

A form of [authenticated encryption](https://en.wikipedia.org/wiki/Authenticated_encryption#Authenticated_encryption_with_associated_data_(AEAD))
that allows the recipient to check the integrity of both the encrypted and unencrypted information in a message.

## B

## C

### CIA triad

The three desirable features of a secure system:

- Confidentiality
- Integrity
- Availability

### CIR

[Container Image Registry](Glossary#container-image-registry).

### Confidential Computing

A form of computing that [protects in-use data](https://spectrum.ieee.org/what-is-confidential-computing),
as opposed to data at rest (in persistent storage) or in transit (network communications).

See [Confidential Computing Technology](#confidential-computing-technology).

### Confidential Computing Architecture

Arm [confidential computing technology](#confidential-computing-technology).

### Confidential Computing Technology

| Vendor | Architecture | Technology |
|-|-|-|
| AMD | `x86_64`, `amd64` | [SEV-ES, SEV-SNP](#secure-encrypted-virtualization) |
| ARM | `aarch64` | [CCA](#confidential-computing-architecture) |
| IBM | Power (`ppc64le`) | [PEF](#protected-execution-facility) |
| IBM | Z & LinuxONE (`s390x`) | [SE](#secure-execution-for-linux) |
| Intel | `x86_64`, `amd64` | [SGX](#software-guard-extensions), [TDX](#trusted-domain-extensions) |

### Confidential Containers

An application of [confidential computing](#confidential-computing) to run containers.
[Confidential Containers](https://github.com/confidential-containers).

### Confidential Computing Consortium

The [Confidential Computing Consortium](https://confidentialcomputing.io) is a
community focused on projects securing data in use and accelerating the adoption
of confidential computing through open collaboration.

### Configuration Firmware Volume

In [Intel TDX Virtual Firmware](#tdx-virtual-firmware), a configuration volume
measured at runtime, to include all the provisioned data.

### Container Image Registry

A searchable collection of container images such as
https://hub.docker.com and https://quay.io. May be local or
accessible remotely.

### Container Image Signature File

The result of the [signing](#signing) process used to sign the
[Encrypted Container Image](#encrypted-container-image).

Contains two artefacts:

- JSON payload
- OpenPGP cryptographic signature of JSON payload created by signing
  the JSON payload using the owner's [private key](#private-key).

Once created, this will either live in a [registry](#registry) along
with the [Encrypted Container Image](#encrypted-container-image), or
in a [`sigstore`](#sigstore).

### Control Plane

The part of the system that starts and stops the [data plane](#data-plane).

### Cloud Native Computing Foundation

The [Cloud Native Computing Foundation](https://www.cncf.io) (CNCF) serves as
the vendor-neutral home for many of the fastest-growing open source projects,
including Kubernetes, Prometheus, and Envoy.

### Cloud Native Security

[Cloud Native Security](https://kubernetes.io/docs/concepts/security/overview/)
is the security framework in which confidential containers is being developed.

### Cloud Service Provider

Cloud service providers are companies that establish public clouds, manage
private clouds, or offer on-demand cloud computing components (also known as
cloud computing services) like Infrastructure-as-a-Service (IaaS),
Platform-as-a-Service (PaaS), and Software-as-a-Service(SaaS). Cloud services
can reduce business process costs when compared to on-premise IT.

Working with potentially untrusted infrastructure provided by cloud service
providers is an important design objective for confidential containers.

### Container Signature

Another name for the [Container Image Signature File](#container-image-signature-file).

### Container Storage Interface

Extensible volume layer for Kubernetes.

### Cryptographic Service Provider

A Cryptographic Service Provider provides encryption and decryption services,
possibly with the benefit of hardware acceleration.

## D

### Data Plane

The part of the system that processes data.

See [Control plane](#control-plane).

### Decryption

Generally refers to decoding the encrypted layers in an
[Encrypted Container Image](#encrypted-container-image).

Before the image can be decrypted it needs to be [pulled](#pull)
from an image [registry](#registry).

When the encrypted image is available locally, only the intended
recipient of the image will be able to decrypt it since the encrypted
layers of the image were created using the recipients
[public key](#public-key) and only the recipient has the corresponding
[private key](#private-key).

To perform the decryption, the
[Kata Containers agent](https://github.com/kata-containers/kata-containers/wiki/Glossary.md#agent),
via the [encrypted container library](#encrypted-container-library),
calls the [Attestation Agent](#attestation-agent)'s
[`UnwrapKey`](#unwrapkey) API for each layer in the image, specifying
the following details:

- [Key Broker Client](#key-broker-client) name
- [Key Broker Service](#key-broker-service) URI
- The Image layer annotation details.

The Attestation Agent then communicates these details to the
[KBS](Acronyms#kbs) and returns the decrypted
[PLBCO](Acronyms#plbco), including the [LEK](Acronyms#lek).

See also [Encryption](#encryption).

### DIE triad

An extension to the [CIA triad](#cia-triad) that adds the following
properties:

- Distributed
- Immutable
- Ephemeral 

### Distribution

Generally refers to uploading an
[Encrypted Container Image](#encrypted-container-image) to an image
repository.

### Docker Content Trust

[Alternative image validation technology](https://docs.docker.com/engine/security/trust)
to the [Encrypted Container Image](#encrypted-container-image) method.

## E

### Enclave

A secure set of resources. The term is used extensively when referring
to [Software Guard Extensions](#software-guard-extensions).

For more details, see the [definition](https://github.com/kata-containers/kata-containers/wiki/Glossary#enclave)
in the Kata Containers Glossary.

### Enclave Attestation Architecture

A set of mechanisms, initially defined in [Inclavare Containers](https://inclavare-containers.io/en/),
to perform [attestation](#attestation) across enclaves.

Allows a secure and trusted [TLS](Acronyms#tls) channel to be
established between the Key Broker Client ([KBC](Acronyms#kbc)) and
the Key Broker Service ([KBS](Acronyms#kbs)). The TLS channel is used
to send the decryption key of the encryption container image.

### Encrypted Container Image

A container image based on the [OCI](Acronyms#oci)
[image specification](#image-specification) but with the addition of
encrypted layer metadata.

> **Notes:**
>
> - In the context of [Confidential Containers](#confidential-containers),
>   the image only exists in the context of the [enclave](#enclave) /
>   [Container](https://github.com/kata-containers/kata-containers/wiki/Glossary#container):
>   it is not accessible from the host environment.
> - An "encrypted image" has to contain at least one encrypted layer,
>   but may also contain any number of _unencrypted_ layers.

See [Encryption](#encryption) and [Decryption](#decryption).

### Encrypted Container Library

Projects such as
[`ocicrypt`](https://github.com/containers/ocicrypt) and
[`ocicrypt-rs`](https://github.com/containers/ocicrypt-rs) that
implement the encrypted layer media type of the
[OCI image specification](#image-specification).

### Encryption

Generally refers to encoding one or more layers in an
[Encrypted Container Image](#encrypted-container-image).

Steps:

- A [symmetric key](#symmetric-key) is generated.

- The symmetric key is used to encrypt the relevant image layer(s)
  to create an [Encrypted Container Image](#encrypted-container-image).

  This is handled by the 
  [Kata Containers agent](https://github.com/kata-containers/kata-containers/wiki/Glossary.md#agent)
  calling the [Attestation Agent](#attestation-agent)'s
  [`WrapKey`](#wrapkey) API for each layer in the image.

  The Attestation Agent communicates the request to the [KBS](Acronyms#kbs) which encrypts the
  [PLBCO](Acronyms#plbco) using the [KEK](Acronyms#kek).

- The symmetric key is then [wrapped](#wrapped-key)
  using KEK, which is owned by the intended recipient of the image.

- The wrapped key is added to the container image manifest

  The key becomes part of the encrypted [PLBCO](Acronyms#plbco).

The encrypted image and the wrapped key can then be uploaded to a public
registry ([distribution](#distribution)).

See also [Decryption](#decryption).

### Extensible Firmware Interface

The [Extensible Firmware Interface](https://en.wikipedia.org/wiki/Unified_Extensible_Firmware_Interface#Intel_EFI)
(EFI) is the original Intel portable platform firmware for Itanium and x86,
which evolved into [UEFI](https://en.wikipedia.org/wiki/Unified_Extensible_Firmware_Interface))

### Enclave Held Data

A part of the [quote](#quote) being send during [attestation](#attestation).

## F

### Firmware Volume

A storage volume accessible by the firmware. See [Configuration Firmware Volume](#configuration-firmware-volume)

### Firmware

[Firmware](https://en.wikipedia.org/wiki/Firmware) is low-level control software
for a particular device or platform. In the case of confidential containers, two
pieces of firmware are particularly relevant: the host platform firmware, which
provides services necessary to establish a
[trusted execution environment](#trusted-execution-environment), and the guest
firmware, part of the initial guest boot sequence, which, depending on the
platform, may need to provide secrets to the guest or be part of the
[measured](#measurement) payload during [attestation](#attestation).

## G

### Galois/Counter Mode

TODO: Add explanation of relevance for CC.

### Gramine

A [`libOS`](#library-os) for [Software Guard Extensions](#software-guard-extensions).

See:

- https://github.com/gramineproject

### Gramine Shielded Containers

[GSC](https://github.com/gramineproject/gsc) refers to containers
protected by [Intel SGX](#software-guard-extensions)
[enclaves](#enclave) using the [Gramine](#gramine)
[Library OS](#library-os).

### Graphics Output Protocol

TODO: Add explanation of relevance for CC.

### Guest Owner Proxy

Another term for [Key broker service](#key-broker-service).

## H

### Homomorphic Encryption

A type of [encryption](#encryption) that allows operations to be
performed on the encrypted data without decrypting it first.

TODO: Add explanation of relevance for CC.

### Host Key Document

IBM-specific host certificate.

### Hardware Security Module

A physical device that safeguards and/or manages cryptographic keys, and
provides cryptographic processing, typically to protect the keys against
tampering or to enforce specific cryptographic protocols.

### HW-TEE

Hardware-based [trusted execution environment](#trusted-execution-environment).

## I

### Infrastructure as a Service.

TODO: Add explanation of relevance for CC.

### Image specification

In the context of confidential containers, this usually refers to the
[OCI Image Format specification](https://github.com/opencontainers/image-spec/blob/main/spec.md).

### Intel Security Libraries for the Data Center

[Intel Security Libraries for Data Center](https://github.com/intel-secl), also
known as SECL-DC or ISECL, is an open-source remote attestation implementation.

### Independent Software Vendor

TODO: Add explanation of relevance for CC.

## J

## K

### Kata Containers

An implementation of a container runtime that uses virtualization to provide
additional isolation. There is a significant overlap both in terms of code and
community between Kata Containers and Confidential Containers.

- [Kata Containers web site](https://katacontainers.io)
- [Kata Containers code on GitHub](https://github.com/kata-containers)
- [Kata Containers glossary](https://github.com/kata-containers/kata-containers/wiki/Glossary)

### Key Broker Client

A Key Broker Client (KBC) is a module of the
[Attestation Agent](#attestation-agent)
and a client of a [Key Broker Service](#key-broker-service) (KBS).
 A KBC carries out whatever operations
are required from a guest to facilitate a measurement and receives
secrets from a trusted [KBS](Acronyms#kbs).

- An _online_ KBC creates a
  persistent secure connection with a KBS that can be used to receive
  secrets for the duration of the guest.

- An _offline_ KBC does not have
  a persistent secure connection and instead relies on secret material
  injected at startup or provided via a secure boot image.

### Key Broker Client instance

A specific instance of the

An instantiated [Key Broker Client](#key-broker-client) object that
exists in the [Attestation Agent](#attestation-agent) and which
actually handles [`UnWrapKey`] requests.

### Key Broker Service

A Key Broker Service (KBS) is a trusted service that verifies guest measurements
and conditionally provides secrets to a [Key Broker Client](#key-broker-client).
Note that this can also be called "Key Broker Server" or
[Guest Owner Proxy](#guest-owner-proxy).

In [RATS](#remote-attestation-procedures) parlance, the KBS is the _"relying party"_.

The KBS:

- Provides services to the [attestation agent](#attestation-agent).
- Sends the [measurement](#measurement) to the [Attestation service](#attestation-service)
  which verifies it.
- Requests a key from the [key management service](#key-management-service).
- Returns the key to the attestation agent.

### Key Broker Service protocol

The protocol used by the [Key Broker Service](#key-broker-service) and
[Key Broker Client](#key-broker-client) to communicate. Examples are:

- [EAA](Acronyms#eaa)
- [GOP](Acronyms#gop)
- [ISECL](Acronyms#isecl)

### Key Encryption Key

The [KEK](Acronyms#kek) is the public key used to encrypt the
[symmetric key](#symmetric-key) which is used to
[encrypt](#encryption) and [decrypt](#decryption) an
[image](#encrypted-container-image).

See [Encrypted Container Image](#encrypted-container-image).

### Key Management Interoperability Protocol

The [Key Management Interoperability Protocol](https://en.wikipedia.org/wiki/Key_Management_Interoperability_Protocol)
is an extensible communication protocol to exchange cryptographic keys with a
[key management service](#key-management-service) server.

### Key Management Service

A [key management](https://en.wikipedia.org/wiki/Key_management) service
facilitates the storage, management and exchange of cryptographic keys.

### Key Provider Program

An application that implements the
[Key Provider Protocol](#key-provider-protocol).

### Key Provider Protocol

The [Key Provider Protocol](https://github.com/containers/ocicrypt/blob/main/docs/keyprovider.md)
provides a protocol for handling [Wrapped keys](#wrapped-key). It
defines the following APIs:

- [`WrapKey`](#wrapkey)
- [`UnWrapKey`](#unwrapkey)

### Key Provider Service

An application, such as the [Attestation Agent](#attestation-agent),
that implements the [Key Provider Protocol](#key-provider-protocol) API.

## L

### Layer Encryption Key

In the encrypted [image specification](#image-specification), the Layer
Encryption Key is an encryption key specific to each individual layer in the
[Encrypted Container Image](#encrypted-container-image).

### Library OS

A "`libOS`" is a lightweight "runtime" for applications running inside an
[Enclave](#enclave). It is usually implemented as a shared library and
provides support for `libc` and system calls.

An example is [Gramine](#gramine).

### Linux Unified Key Setup

[Linux Unified Key Setup](https://en.wikipedia.org/wiki/Linux_Unified_Key_Setup) (LUKS)
is the Linux disk encryption specification used by `dm-crypt` and `cryptsetup`.
Confidential containers will use LUKS for in-guest storage, in order to ensure
that data at rest remains inaccessible to the host.

### Local attestation

[Attestation](#attestation) between two parties on the same physical
hardware system.

The opposite of [Remote attestation](#remote-attestation).

## M

### Man-in-the-middle

A kind of attack where a "bad actor" (malicious entity) attempts to listen to
and possibly modify a secure communication between two parties.

### Measurement

A [signed](#signing) document that provides "evidence" of the system (details of a system
artefact, such as an [SGX](Acronyms#sgx) [enclave](#enclave)).

## N

## O

### Original Equipment Manufacturer

TODO: Add explanation of relevance for CC.

### Open Policy Agent

The [Open Policy Agent](https://www.openpolicyagent.org) is a policy-based
control for cloud native environments.

### Open VM firmware

[Open VM Firmware](https://wiki.ubuntu.com/UEFI/OVMF) is a specific
[UEFI](#unified-extensible-firmware-interface) firmware used by hypervisors.

## P

### Platform Adaptation Layer

Functions provided by [Gramine](#Gramine)'s libOS that provide host
ABI support for workloads running inside an
[SGX](#software-guard-extensions) enclave.

### Platform Configuration Register

TODO: Add explanation.

### Platform Diffie-Hellman Key

TODO: Add explanation.

### Policy File

A JSON file called `policy.json` which is a required artefact that
specifies how [Encrypted Container Images](#encrypted-container-image)
are [pulled](#pull) from a [registry](#registry).

### Privacy Enhanced Mail

A [`base64` (ASCII) encoded digital signature](https://en.wikipedia.org/wiki/Privacy-Enhanced_Mail).

### Platform Endorsement Key

On [AMD SEV](Acronyms#sev), the firmware identifies itself by an asymmetric signing key generated during the one-time configuration steps taken before the platform may be put into production. This key is called the Platform Endorsement Key (PEK) and is used to sign the Platform Diffie-Hellman key (PDH). By signing this key, the firmware authenticates the cryptographic contexts built with the PDH. Reference: section 1.2.2 of [Secure Encrypted virtualization API](https://www.amd.com/system/files/TechDocs/55766_SEV-KM_API_Specification.pdf)

### Protected Container Image

An [Encrypted Container Image](#encrypted-container-image) that has
also been [signed](#signing).

### Protected Execution Facility

IBM Power 9 feature that enables [SVM](Acronyms#svm)'s.

### Public Key Cryptographic Standard

### Public Key cryptography

See [public key](#public-key) and [private key](#private-key).

### Public Key Infrastructure

PKI is a system for managing digital certificates.

### Pull

Refers to downloading an image from a [registry](#registry).

### Private key

The secret half of an public key cryptography asymmetric key pair that
must **never** be shared with other parties. Used for [signing](#signing).

### Public key

The non-private half of an public key cryptography asymmetric key
pair that can be shared publicly to any number of parties. Used for
checking a file signed with a [private key](#private-key) and
encrypting files to send to the owner of the private key.

### Private Layer Block Cipher Options

A JSON object defined in the [encrypted image format](https://github.com/opencontainers/image-spec/pull/775/files)
that is used to convey private metadata about [layer encryption](#layer-encryption-key).
It is part of a container image's layer annotation.

### Public Layer Block Cipher Options

A JSON object defined in the [encrypted image format](https://github.com/opencontainers/image-spec/pull/775/files)
that is used to store public metadata about [layer encryption](#layer-encryption-key).

### Platform Security Processor.

## Q

### Quote

TODO: Add explanation.

## R

### Registry

See [Container Image Registry](#container-image-registry).

### Remote attestation

[Attestation](#attestation) between two parties on different physical
hardware systems.

The opposite of [Local attestation](#local-attestation).

### Remote Attestation procedures

[Remote Attestation Procedures](https://datatracker.ietf.org/doc/html/draft-ietf-rats-architecture-12.txt)
(RATS) is an [IETF](https://www.ietf.org) specification that defines
how a remote entity can assess the trustworthiness of a particular peer.

### Request Challenge Attestation Response

Method used by the
[Key Broker Service](#key-broker-service) (KBS) to facilitate guest attestation and secret injection.

## S

### Secure Code Execution

A [Trusted Execution Environment](#trusted-execution-environment) that
allows code to be executed privately and in a tamper proof manner.

See [Confidential Computing Technology](#confidential-computing-technology)
and [Software Guard Extension](#software-guard-extensions).

### Secure Execution for Linux

IBM SE is a hardware-based security technology built into IBM Z & LinuxONE systems.

### Signature Claim File

Another name for the
[Container Image Signature File](#container-image-signature-file).

### `Sigstore`

A [signature store](https://github.com/containers/image/blob/main/docs/containers-registries.d.5.md).
This may be a container [registry](#registry) or a separate storage facility (even a local directory).

### Secure Encrypted Virtualization

[AMD's Secure Encrypted Virtualization](https://developer.amd.com/sev) (SEV)
provides memory encryption, using one key per virtual machine to isolate guests
and the hypervisor from one another.

Two variants relevant to confidential variants are:

- **SEV-ES** [AMD's Secure Encrypted Virtualization-Encrypted State](https://www.amd.com/system/files/TechDocs/Protecting%20VM%20Register%20State%20with%20SEV-ES.pdf)
Adds CPU state integrity protection to SEV by encrypting all CPU register
contents in the hypervisor-accessible state.

- **SEV-SNP** [AMD's Secure Encrypted Virtualization Secure Nested Paging](https://www.amd.com/system/files/TechDocs/SEV-SNP-strengthening-vm-isolation-with-integrity-protection-and-more.pdf).
SEV-SNP extends SEV-ES to provide integrity protection for memory pages,
interrupts and more.
Unlike SEV-ES, SEV-SNP provides an attestation report to the guest at runtime.

### Secure Virtual Machine

A secured [VM](https://github.com/kata-containers/kata-containers/wiki/Glossary#vm).

### Signing

Adding a digital signature to a file (which may be in binary or ASCII
armored format). The signature is a hash of the original data that is
then encrypted using the [private key](#private-key).

This is useful since if it is possible to decrypt the signature with a
copy of the [public key](#public-key), this proves the unencrypted
file must have been encrypted with the private key, which proves the
unencrypted version of the file must have originated from the holder
of the private key.

### Software Guard Extensions

[Intel Software Guard Extensions](https://www.intel.com/content/www/us/en/developer/tools/software-guard-extensions/overview.html) (SGX),
see also [SGX in the Kata Containers Glossary](https://github.com/kata-containers/kata-containers/wiki/Glossary#sgx).

### Secure Hash Algorithm

A secure hash algorithm (SHA) is a family of cryptographically-secure hash functions.

### Secure Memory Encryption

TODO: Add explanation of relevance for CC.

### Symmetric encryption

A form of cryptographic encryption which uses the same (symmetric) [key](#symmetric-key) for
encryption as decryption. An example is AES.

### Symmetric key

A cryptographic key that is used for both encryption and decryption.
Note the difference between this key and a [public key](#public-key)
or [private key](#private-key): if you possess the symmetric key, you
have "full control" over encryption and decryption.

In the context of Confidential Containers, a [wrapped symmetric key](#wrapped-key) is used to
[encrypt](#encryption) and [decrypt](#decryption) an
[image](#encrypted-container-image): the underlying
symmetric key is protected since it is encoded with the [Key Encryption Key](#key-encryption-key).

See also: [Encryption](#encryption).

## T

### Target Core Mailbox

A Linux kernel `iSCSI` target (server):

- https://docs.kernel.org/target/tcmu-design.html

### Target Core Mailbox in Userspace

[TCM](Acronyms#tcm) in Userspace. A UIO `iSCSI` target (server).

### Tenant

The process which "owns" or lives inside the
[container](https://github.com/kata-containers/kata-containers/wiki/Glossary#container).

### Transparent Data Encryption

[Transparent Data Encryption](https://en.wikipedia.org/wiki/Transparent_data_encryption)
TODO: Add explanation of relevance for CC.

### Trusted Boot

### TDX Virtual Firmware

### Trust Domain
A virtual machine protected by [Intel(r) Trust Domain Extensions](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-trust-domain-extensions.html)

### Trust Domain Extensions

[Trust Domain Extensions](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-trust-domain-extensions.html) (TDX) is
one of Intel's core technology for [confidential computing](#confidential-computing). See
[TDX in the Kata Containers Glossary](https://github.com/kata-containers/kata-containers/wiki/Glossary#tdx).

### Trusted Domain Extensions

Trust Domain Extensions is sometimes miswritten as _Trusted_ rather than _Trust_.
See [TDX in the Kata Containers Glossary](https://github.com/kata-containers/kata-containers/wiki/Glossary#tdx).

### Trusted Computing Base
The amount of the system relied on for secure operation of the workload in question.
See [Trusted Computing Base](https://en.wikipedia.org/wiki/Trusted_computing_base).

### Trusted Execution Environment

A [Trusted Execution Environment](https://en.wikipedia.org/wiki/Trusted_execution_environment) (TEE)
is a secure partitioning of memory and compute.
It is implemented through technologies like [SGX](Acronyms#sgx), [TDX](Acronyms#tdx) or [SEV](Acronyms#sev).

### Transport Layer Security

Cryptographic protocol used to provide a secure channel over a
computer network. Used by the
[Enclave Attestation Architecture](#enclave-attestation-architecture).

### Trusted Platform Module

A [trusted platform module](https://en.wikipedia.org/wiki/Trusted_Platform_Module) (TPM)
is a dedicated secure cryptoprocessor or microcontroller used to store secrets
such as cryptographic keys.

### Trusted Execution Technology

Intel's [Trusted Execution Technology](https://en.wikipedia.org/wiki/Trusted_Execution_Technology) (TXT)
is a set of hardware extensions to Intel processors and chipsets that allow the authenticity of a
system to be attested.

## U

### `UnWrapKey`

A [Key Provider Protocol](#key-provider-protocol) API that
unwraps (or unpacks) a [wrapped key](#wrapped-key) as part of the
[decryption](#decryption) process.

### Userspace I/O

Linux kernel feature that allows device drivers to be run outside the kernel:

- https://docs.kernel.org/driver-api/uio-howto.html

### Unified Extensible Firmware Interface

[Unified Extensible Firmware Interface](https://en.wikipedia.org/wiki/Unified_Extensible_Firmware_Interface)
(UEFI) is a standardized version of EFI.

### Universally Unique Identifier

TODO: Add explanation of relevance for CC.

## V

### Virtual Private Cloud

TODO: Add explanation of relevance for CC.

## W

### `WrapKey`

A [Key Provider Protocol](#key-provider-protocol) API that
[wraps a key](#wrapped-key) as part of the [encryption](#encryption) process.

### Wrapped key

A cryptographic key that has been encrypted using another [private key](#private-key).
The protocol used is defined by the [Key Provider Protocol](#key-provider-protocol).

## X

## Y

## Z

### `Zstandard`

A [compression algorithm](https://en.wikipedia.org/wiki/Zstandard)
also referred to as `zstd`, used by the
[`image-rs`](https://github.com/confidential-containers/image-rs)
project to handle [compressed container image layers](#image-specification).

### `zstd`

See [`Zstandard`](#zstandard).

---

[0-9](#0-9) |
[A](#a) | [B](#b) | [C](#c) | [D](#d) | [E](#e) | [F](#f) | [G](#g) |
[H](#h) | [I](#i) | [J](#j) | [K](#k) | [L](#l) | [M](#m) | [N](#n) |
[O](#o) | [P](#p) | [Q](#q) | [R](#r) | [S](#s) | [T](#t) | [U](#u) |
[V](#v) | [W](#w) | [X](#x) | [Y](#y) | [Z](#z)

---
