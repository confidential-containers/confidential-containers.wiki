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

I have examined further and I am not sure it is a multiple license issue but rather that the deep scan is finding matches for license strings in some files within the source code repo of the dependency. Amye has been out of office until today Wed 25th May but I have reached out for further guidance.

