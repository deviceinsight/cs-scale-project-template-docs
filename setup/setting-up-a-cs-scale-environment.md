---
description: >-
  Steps required to setup resources, service principals, passwords and
  connection strings
---

# Setting up a CS Scale Environment

This setup guide will focus on the `int` environment. The tenant name will be `mycustomer`.

## TL;DR

1. Execute `npx --registry=https://npm.device-insight.com/repository/npm-all @deviceinsight/cs-scale-project-template mycustomer`
2. Execute `./create-adx-service-principal.azcli`
3. Execute `./deploy.azcli int` in `./mycustomer-infra` (takes around 15 minutes)
4. Execute `./create-gitlab-service-principal.azcli int`
5. Fill out `./tenant-creation.env` in `./`
6. Execute `npm install` in `./mycustomer-tenant-setup`
7. [Create a personal access token in gitlab](https://gitlab.device-insight.com/-/profile/personal_access_tokens) with "api" permissions
8. Copy the personal access token to `./mycustomer-tenant-setup/.env` into `<<<YOUR_TOKEN>>>`
9. Execute `npm run start:tenantcreation int` in `./mycustomer-tenant-setup`
10. Wait for the product team to merge your MR.
11. Copy the username and password from the received mattermost message to `./mycustomer-infra/environments/int.json`to the value fields of the keys `CS_API_TECHNICAL_USER` and `CS_API_TECHNICAL_USER_PASSWORD` respectively.&#x20;
12. Execute `npm run start:repositorysetup int` in `./mycustomer-tenant-setup`
13. Execute `git add . && git commit -m 'Initial commit' && git push -u origin main` in `./`. Careful, this command will also commit and push the technical user password. If you do not want that, you will need to create a keyvault or use sops in your repository.
14. Execute `npm run start:cleanup` in `./mycustomer-tenant-setup` (this will remove the gitlab token env variable from your .env file

After this you will have a working core cs-scale mono repository setup with a gitlab project, having all necessary CI variables. **You can see if everything worked, once the pipeline in your gitlab project for `mycustomer` succeeds.**&#x20;

## Setup Explanation

### 1. Run the template

Run

{% code overflow="wrap" %}
```
npx --registry=https://npm.device-insight.com/repository/npm-all @deviceinsight/cs-scale-project-template mycustomer
```
{% endcode %}

### 2. Create the adx service principal

Run

```
./create-adx-service-principal.azcli
```

This will create a file called `adx-principal-info-common.json` . It contains the service principal information, including the password of the principal. You can ignore this file for now.

{% hint style="warning" %}
This script is not idempotent. If you execute `create-adx-service-principal.azcli` again, azure will overwrite the secret of the principal.&#x20;
{% endhint %}

This will also adjust the files in&#x20;

* `mycustomer-infra/environments/int.json`&#x20;
* `mycustomer-infra/environments/stage.json`

to include the service principal display name and the object id. You will need these two parameters for deploying an adx.

### **3. Deploy cs-scale**

Go to `./mycustomer-infra`

Run

```
$ ./deploy.azcli int
```

This script will create two resource groups (by default in the DI Staging and Testing subscription).

* customer-mycustomer-int
* customer-mycustomer-common

customer-mycustomer-int will contain all environment specific services like the iothub, input output eventhubs, azure function app, storage accounts etc.

customer-mycustomer-common will contain two services:&#x20;

* the app service plan (used to connect to all function apps across your environments)
* the Azure data explorer (used to store telemetry data for int and stage environments)

The reason the adx is not deployed per environment, is the high cost and SLAs. As you will probably only need a adx in the "dev tier" option, you can share one adx (\~160€/month) across all of your environments that are not "prod". For the "prod" environment you might want to have a single adx with a specific tier to handle the customers production requirements. Therefore we omit the setup for the adx on prod.

{% hint style="danger" %}
We tried to not give you any restrictions or "recommendations" regarding the prod environment. Setting up a production environment should be a task on its own, where you control all of the parameters and you can choose which service you want to include.&#x20;

When setting up the prod environment, you should add all necessary files, parameters, pipelines, etc yourself, so you have complete understanding of everything that's executed. &#x20;

**The cs-scale-project-template gives you a template for the core cs-scale setup. Not a versioned production ready application.**&#x20;
{% endhint %}

{% hint style="info" %}
If you want to use custom apps in your project (the ones that show up in the sidebar of the cs-scale UI), you must enable the _static website_ feature of your storage account. This allows you to host them from there. Unfortunately, [enabling this feature from bicep is a bit complicated](https://github.com/Azure/bicep/discussions/10337), so you have to do it manually.

Find the storage account resource named `<project><env>storage` and search for _static website_ in its sidebar. Then, set the option to _enabled_.
{% endhint %}

### **4. Create a gitlab service principal for `int`**

Run

```
$ ./create-gitlab-service-principal.azcli int
```

There might be authorization issues, because this service principal needs owner access to both resource groups that were previously created. If you have problems with that please do not hesitate and [notify us in our CAT channel immediately](https://neutrino.device-insight.com/deviceinsight/channels/cat-public) to create the principal for you.

###

### **5. Run the tenant-setup**

#### **Fill out `tenant-creation.env`**

Before you have a running cs-scale, you will need to register your tenant at the product team repository. In order to do that, enter your mattermost abbreviation and the url to your public ssh key into `./mycustomer/tenant-creation.env`. If you haven't uploaded your public key yet, visit [https://keys.openpgp.org/](https://keys.openpgp.org/) and upload the key from `~/.ssh/id_rsa.pub`.

#### Execute the tenant-setup

In `./mycustomer-tenant-setup` run

```
npm install
```

Create a personal access token [in gitlab](https://gitlab.device-insight.com/-/profile/personal_access_tokens) with "api" permissions and also set a expiry date if you want. You will only need this personal access token to setup the repositories and create the tenant for each environment:

<figure><img src="../.gitbook/assets/image.png" alt="" width="375"><figcaption><p>Personal Access Token Creation Page</p></figcaption></figure>

Copy the personal access token to `./mycustomer-tenant-setup/.env` into `<<<YOUR_TOKEN>>>`

In `./mycustomer-tenant-setup` run

```
npm run start:tenantcreation int
```

This script will&#x20;

* fetch all necessary connection strings and variables from your just deployed infrastructure
* checkout the repository `ng-environments` from gitlab (your gitlab account will need to have access to ng-environments)
* create a merge request including a tenant-creation.yml file
* write the tenant-creation.yml file into the `./mycustomer-tenant-setup` directory.&#x20;

{% hint style="info" %}
`./mycustomer-tenant-setup` is a node script that can execute two separate things. One is the tenant creation, the other is the gitlab repository setup. In this folder are two scripts:

* `get-environment-variables.azcli`
* `get-tenant-creation-config.azcli`

**you can execute these two scripts manually.**

`get-environment-variables.azcli` will give you a JSON file as output that includes all variables that you need for your gitlab-ci pipeline.

`get-tenant-creation-config.azcli` will give you the tenant-creation.yml config file that you need to create a new tenant in `ng-environments`

This is important if you want to make adjustments to your tenant before the product team presses "merge" ;)
{% endhint %}

#### The tenant-creation yml file

The output of the script `./mycustomer-tenant-setup/get-tenant-creation-config.azcli` will be similar to the following:

```yaml
apiVersion: centersight.deviceinsight.com/v1
kind: Tenant
metadata:
  name: mycustomer-tenantspec
  namespace: ng-int
spec:
  tenantName: mycustomer
  admin:
    mattermostUsername: "@jro"
    pgpPublicKey:
      downloadUrl: https://keys.openpgp.org/vks/v1/by-fingerprint/A686B994F52BEE8C84DDF1B7E98F171E014B6C1C
  customUi:
    host: https://exampleintstorage.z6.web.core.windows.net
    protocol: HTTPS
  adx:
    uri: https://mycustomer-common-adx.westeurope.kusto.windows.net
    databaseName: data-int
    deduplication: false
    servicePrincipal:
      authorityId: 8a12626e-40bc-44f1-8955-e4782cebfbc1
      clientId: d408b7f9-a7b0-4e8e-a3e8-2c59c44723a5
      clientSecret: SECRET
  ux4iot:
    connectionString: SECRET
  systemUsers:
    - authorities:
      - ACCESS_TO_ALL_ASSETS
      - ACCESS_TO_ALL_ASSET_GROUPS
      - ACCESS_TO_ALL_NOTIFICATION_TEMPLATES
      - ASSIGN_ALL_AUTHORITIES
      - CREATE_ASSET
      - READ_ASSET
      ...
      system: true
      usernameSuffix: requira
```

{% hint style="info" %}
Visit the [tenant keeper docs](https://gitlab.device-insight.com/ng/tenant-keeper/-/blob/develop/README.adoc#user-content-creating-or-updating-a-tenant) for more information about what information you can include.&#x20;
{% endhint %}

Wait for the product team to merge your created MR. After the MR is merged you will receive a message via mattermost that includes

* your tenant base URL
* your tenant admin user and password with full rights to your tenant to login to the UI and create other users.&#x20;
* your tenant technical user and password with the defined rights in the `mycustomer-tenant.yml` file of the MR.

Copy the technical username and password from the mattermost message to `./mycustomer-infra/environments/int.json` into the value fields of the keys `CS_API_TECHNICAL_USER` and `CS_API_TECHNICAL_USER_PASSWORD` respectively.&#x20;

{% hint style="danger" %}
We currently have the technical user password added as plaintext to the code. In a production setting you will need to setup a secure way to inject the passwords into the bicep files. We didn't want to predefine the way you use to handle secrets, since you as a project team will be responsible in the end.&#x20;

There are already example projects that use different ways to handle their secrets.

* The [GDS Project](https://gitlab.device-insight.com/gds/gds-infrastructure) uses [Sops](https://github.com/mozilla/sops) for secrets in bicep files
* The [Magirus Project](https://gitlab.device-insight.com/magirus/azure-infrastructure) uses an [existing Keyvault](https://gitlab.device-insight.com/magirus/azure-infrastructure/-/blob/develop/main.bicep#L259-263) for secrets in bicep files

Or use your own way to manage secrets.

**If you commit in the next step, the environment file `int.json` will include your technical user password!**
{% endhint %}

### 6. Create the gitlab repository

In `./mycustomer-tenant-setup` run

```
npm run start:repositorysetup
```

In `./` run

```
$ git add .
$ git commit -m 'Initial commit'
$ git push -u origin main
```

**After the pipeline in the repository succeeds, all projects are deployed. Your tenant is now setup successfully on environment `int`** :tada:
