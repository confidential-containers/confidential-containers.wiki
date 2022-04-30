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
- [Scan 30th April 2022] (https://app.fossa.com/projects/git%2Bgithub.com%2Fconfidential-containers%2Foperator?utm_source=share_link)
  - No Issues found

### [td-shim](https://github.com/confidential-containers/td-shim)
- [Scan 30th April 2022](https://app.fossa.com/reports/0014190f-ba5e-492f-8fa3-d0b17c8757fe)
  - [td-shim_issues.csv](https://github.com/confidential-containers/community/files/8597922/td-shim_issues.csv)







