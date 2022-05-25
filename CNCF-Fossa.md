Work in Progress to record using CNCF Fossa to fulfil our license scanning requirement for onboarding

- Request from @jeefy in CNCF access to Fossa for Confidential Containers
- Accept invite to https://app.fossa.com/projects

## Setup connection between Fossa and Github Organisation

- [Integrating FOSSA with GitHub instructions](https://docs.fossa.com/docs/github)
- Add Projects

<img width="240" alt="FossaAddProject" src="https://user-images.githubusercontent.com/8748661/165549435-54f7f1f0-461f-474a-9647-d85e711d80ca.png">


- Quick Import from Github

From https://github.com/organizations/confidential-containers/settings/oauth_application_policy
- Connect with Service (Choosing Proceed without linking)
<img width="180" alt="Screenshot 2022-04-27 at 16 25 48" src="https://user-images.githubusercontent.com/8748661/165554293-ddbdd490-f324-44a4-8398-b5c76d6891ab.png">

- Ensure Fossa is an approved third party application for confidential containers

Fossa View

<img width="250" alt="Screenshot 2022-04-27 at 22 02 14" src="https://user-images.githubusercontent.com/8748661/165630729-096bca5f-b06f-4e94-9f52-e7f8341f61fc.png">

Github View

<img width="1477" alt="Screenshot 2022-04-27 at 22 02 24" src="https://user-images.githubusercontent.com/8748661/165630765-785984a1-0fc7-4361-a56b-a3ea55ec665b.png">

- Finally Authorise Fossa using your Github Account (??Should we eventually setup a service account for this??)

## Add a Project
- Add Projects

<img width="240" alt="FossaAddProject" src="https://user-images.githubusercontent.com/8748661/165549435-54f7f1f0-461f-474a-9647-d85e711d80ca.png">

- Quick Import - From Github
- select Confidential Container organization from drop down and should now see list of repositories
<img width="600" alt="Screenshot 2022-04-27 at 22 23 44" src="https://user-images.githubusercontent.com/8748661/165633607-16f3652d-2850-42c3-8e82-c10c80f9ab93.png">

- Check a repository and import

## Initial Repository License Status
### [image-rs](https://github.com/confidential-containers/image-rs)
- [Scan 29th April 2022](https://app.fossa.com/reports/2f5cd632-9856-4807-885f-d2d405f0913f)
  - [images-rs_issues.csv](https://github.com/confidential-containers/community/files/8597863/images-rs_issues.csv)

### [ocicrypt-rs](https://github.com/confidential-containers/ocicrypt-rs) 
- [Scan 30th April 2022](https://app.fossa.com/reports/52bcc8b8-7945-41f4-a16a-d5abad5b3bec)
  - [ocicrypt-rs_issues.csv](https://github.com/confidential-containers/community/files/8597870/ocicrypt-rs_issues.csv)

### [operator](https://github.com/confidential-containers/operator)
- [Scan 30th April 2022](https://app.fossa.com/projects/git%2Bgithub.com%2Fconfidential-containers%2Foperator?utm_source=share_link)
  - No Issues found

### [td-shim](https://github.com/confidential-containers/td-shim)
- [Scan 30th April 2022](https://app.fossa.com/reports/0014190f-ba5e-492f-8fa3-d0b17c8757fe)
  - [td-shim_issues.csv](https://github.com/confidential-containers/community/files/8597922/td-shim_issues.csv)

### [enclave-cc](https://github.com/confidential-containers/enclave-cc)
- [Scan 4th May 2022](https://app.fossa.com/projects/git%2Bgithub.com%2Fconfidential-containers%2Fenclave-cc?utm_source=share_link)
  - No Issues found

### [Attestation Agent](https://github.com/confidential-containers/attestation-agent)
- [Scan 4th May 2022](https://app.fossa.com/reports/fc5cc577-9dbd-41a5-911d-c587ea422997)
   - [attestation-agent_issues.csv](https://github.com/confidential-containers/community/files/8620115/attestation-agent_issues.csv)

### [Attestation Service](https://github.com/confidential-containers/attestation-service)
- [Scan 8th May 2022](https://app.fossa.com/reports/87dbb92a-d0fd-4b87-bf1f-aeea54b02222)
  - No Issues

### [kbs](https://github.com/confidential-containers/kbs)
- [Scan 8th May 2022](https://app.fossa.com/reports/2a37dd94-5219-4cba-9f44-6c956fb64a35)
  - No Issues found

### [simple-kbs](https://github.com/confidential-containers/simple-kbs)
- [Scan 8th May 2022](https://app.fossa.com/reports/489ce25c-10bf-4b6c-b108-d09d4be906fe)
  - No Issues found

### [cloud-api-adaptor](https://github.com/confidential-containers/cloud-api-adaptor)
- [Scan 8th May 2022](https://app.fossa.com/reports/adb84341-5ddd-4d57-9ab0-a89c7b10492a)
  - No Issues found

### [community](https://github.com/confidential-containers/community)
- [Scan 8th May 2022]()
  - No Issues found

### [.github](https://github.com/confidential-containers/.github)
- [Scan 8th May 2022]()
  - No Issues found

### [documentation](https://github.com/confidential-containers/documentation)
- [Scan 8th May 2022]()
  - No Issues found

## Other repos
- https://github.com/confidential-containers/tests-CCv0 (Working with kata community)
- https://github.com/confidential-containers/kata-containers-CCv0 (Working with kata community)
- https://github.com/confidential-containers/containerd (A CNCF project so will be OK)

# Addressing reported Issues
Suggest to use servicedesk (https://cncfservicedesk.atlassian.net/servicedesk) which I believe is available to maintainers.
- "File a Service Desk ticket with the topic of "Legal" (whatever that drop down is called) and cc @Amye Scavarda Perrin)"

I have examined further and actually the problem licenses are being found in a deep scan for license strings within the source code repo of the dependency. Amye guidance is that we should use service desk tickets which will route us to Legal guidance or interaction to resolve the fossa issues.

# Investigation into reported dependency issues
## afl (attestation-agent, image-rs, td-shim)
- Flagged: GPL-3.0-only in afl
- https://crates.io/crates/afl/0.12.0 Apache-2.0 license 
- https://github.com/rust-fuzz/afl.rs/blob/0.12.0/LICENSE Apache-2.0 license 
- Problem seems to come from files in submodule AFLplusplus which links to https://github.com/AFLplusplus/AFLplusplus/tree/143c9d175e9357ba548413ee7dcee6a8de23f733

## cortex-m-semihosting (attestation-agent, image-rs, ocicrypt-rs, td-shim)
- Flagged: GPL-2.0-only in cortex-m-semihosting
- https://crates.io/crates/cortex-m-semihosting/0.3.7 MIT or Apache 2.0 
- https://github.com/rust-embedded/cortex-m/tree/master/cortex-m-semihosting MIT or Apache 2.0 
- Problem seems to come from :- https://github.com/rust-embedded/cortex-m/blob/master/cortex-m-semihosting/src/lib.rs

## freetype-sys (attestation-agent, image-rs, ocicrypt-rs, td-shim)
- Flagged: GPL-2.0-only in freetype-sys
- https://crates.io/crates/freetype-sys/0.13.1 MIT license
- https://github.com/PistonDevelopers/freetype-sys/blob/master/LICENSE  MIT License
- Problem seems to be with https://github.com/PistonDevelopers/freetype-sys/blob/master/freetype2/docs/GPLv2.TXT
though
https://github.com/PistonDevelopers/freetype-sys/blob/master/freetype2/docs/LICENSE.TXT
suggests "This means  that *you* must choose  *one* of the  two licenses described
below," "The FreeType License" or "The GNU General Public License version 2"

## glommio (ocicrypt-rs)
- Flagged: LGPL-2.1-only in glommio
- Flagged: GPL-2.0-only in glommio
- https://crates.io/crates/glommio Apache 2.0 or MIT 
- https://github.com/DataDog/glommio Apache 2.0 or MIT 
- https://github.com/DataDog/glommio/tree/master/glommio has a submodule liburing . This seems to pull in LPGPL code

## gmp-mpfr-sys (attestation-agent, image-rs, ocicrypt-rs, td-shim)
- Flagged: LGPL-3.0-only in gmp-mpfr-sys
- Flagged: GPL-2.0-only in gmp-mpfr-sys
- Flagged: GPL-3.0-only in gmp-mpfr-sys
- https://crates.io/crates/gmp-mpfr-sys/1.4.7    LGPL-3.0-only
- Requires you to (effectively) disclose your source code if the library is statically linked to your project. Not triggered if dynamically linked or a separate process.
- https://gitlab.com/tspiteri/gmp-mpfr-sys    LGPL and GPL

## lz4-sys (td-shim)
- Flagged: GPL-2.0-only in lz4-sys
- https://crates.io/crates/lz4-sys/1.9.2 MIT License 
- https://github.com/10XGenomics/lz4-rs/blob/master/LICENSE MIT License 
- Problem seems to come from files in submodule liblz4 which links to https://github.com/lz4/lz4/tree/d44371841a2f1728a3f36839fd4b7e872d0927d3
  - liblz4/examples/COPYING
  - liblz4/programs/COPYING
  - liblz4/programs/README.md
  - liblz4/tests/COPYING
  - liblz4/tests/README.md

## lzma-sys (attestation-agent, image-rs, ocicrypt-rs, td-shim)
- Flagged: GPL-2.0-only in lzma-sys
- Flagged: LGPL-2.1-only in lzma-sys
- Flagged: GPL-3.0-only in lzma-sys
- https://crates.io/crates/lzma-sys/0.1.17 MIT or Apache 2.0
- https://github.com/alexcrichton/xz2-rs/tree/master/lzma-sys MIT or Apache 2.0
- Problem seems to come from submodule xz2-rs which links to https://github.com/xz-mirror/xz/tree/2327a461e1afce862c22269b80d3517801103c1b

## rug (attestation-agent, image-rs, ocicrypt-rs, td-shim)
- Flagged: GPL-3.0-only in rug
- Flagged: LGPL-3.0-only in rug
- https://crates.io/crates/rug/1.15.0 LGPL-3.0+ 
- https://gitlab.com/tspiteri/rug LPGL and GPL though README says "Rug is free software: you can redistribute it and/or modify it under the terms of the GNU Lesser General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version. See the full text of the GNU LGPL and GNU GPL for details." 
- Requires you to (effectively) disclose your source code if the library is statically linked to your project. Not triggered if dynamically linked or a separate process.

## sdl2-sys (td-shim)
- Flagged: GPL-3.0-only in sdl2-sys
- https://crates.io/crates/sdl2-sys/0.35.2 MIT 
- https://github.com/Rust-SDL2/rust-sdl2/blob/master/LICENSE MIT 
- https://github.com/Rust-SDL2/rust-sdl2/tree/master/sdl2-sys has a submodule SDL which links to https://github.com/libsdl-org/SDL/tree/a1e992b110b9adf3305a5ebb5514f0e970f7911e 
- This submodule seems to contain https://github.com/libsdl-org/SDL/blob/a1e992b110b9adf3305a5ebb5514f0e970f7911e/src/hidapi/LICENSE.txt which says "HIDAPI can be used under one of three licenses. 1. The GNU General Public License, version 3.0, in LICENSE-gpl3.txt 2. A BSD-Style License, in LICENSE-bsd.txt. 3. The more liberal original HIDAPI license. LICENSE-orig.txt" 

## servo-freetype-sys (attestation-agent, image-rs, ocicrypt-rs, td-shim)
- Flagged: GPL-2.0-only in servo-freetype-sys
- https://crates.io/crates/servo-freetype-sys FTL or GPL-2.0 
- https://github.com/servo/libfreetype2/blob/master/freetype2/docs/LICENSE.TXT This means that *you* must choose *one* of the two licenses described below The FreeType License, or The GNU General Public License version 2





