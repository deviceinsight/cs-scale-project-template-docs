---
description: Basic Setup, Folder And Files Explanation
---

# Basic Project Structure

Find a suitable name for your customer. Since the customer name will be used in the names of the deployed services, preferably choose a name that does not include special characters. In the following, the name for the customer will be "mycustomer"

When you execute

{% code overflow="wrap" %}
```shell
npx --registry=https://npm.device-insight.com/repository/npm-all @deviceinsight/cs-scale-project-template mycustomer
```
{% endcode %}

it will generate the following folder structure

```
mycustomer
├── create-adx-service-principal.azcli
├── create-gitlab-service-principal.azcli
├── mycustomer-functions
├── mycustomer-infra
├── mycustomer-requira
├── mycustomer-tenant-setup
├── mycustomer-ui
├── .git
├── .gitignore
├── gitlab-ci-functions-yml
├── gitlab-ci-infra-yml
├── gitlab-ci-requira-yml
├── gitlab-ci-ui-yml
├── gitlab-ci-yml
├── README.md
└── tenant-creation.env
```

How to continue will be explained in the [next chapter](setting-up-a-cs-scale-environment.md)

#### mycustomer-functions

This folder contains the azure function app that already includes two functions necessary for the cs scale infrastructure. You can extend this function app with custom functions and link them to other services.

#### mycustomer-infra

This folder contains bicep files that describe the infrastructure to setup. The files are used to setup services that are already linked by connection strings according to the cs scale architecture.&#x20;

#### mycustomer-requira

Requira is a way to ensure that static centersight resources, such as asset, assetgroup, datapoint, unit definitions etc. can be recreated so that in case you need to create a new environment, you can create centersight resources via code.

**mycustomer-tenant-setup**

Node scripts to create the tenant in ng-environments and the gitlab repositories.

#### mycustomer-ui

This folder contains the custom-ui that is used to extend the basic scale-ui that centersight provides.&#x20;

### Scripts

#### create-gitlab-service-principal.azcli

This script creates a new service principal for either `int` `stage` or `prod` in Azure AD, adds it to the CI Service Principal Azure AD group and outputs the principal information to a file called `gitlab-principal-info.json`. This service principal is needed for your repositories later on.

#### create-adx-service-principal.azcli

This script creates a new service principal for the adx. The current infra setup will create the adx in a "common" resource group. It depends which environments will use that common adx. Normally you should use an adx for `int`,`stage` and a separate one for `prod`. The script will create the principal in Azure AD and outputs the principal information to a file called \`adx-principal-info-common.json\` . This service principal is needed so Centersight is able to query timeseries data from ADX later on. This script will also modify the environment parameter files in `mycustomer-infra/environments` for int and stage.



### Files

#### gitlab-ci-\*.yml

Gitlab CI configurations for each of the subfolders. They are included in the main .gitlab-ci.yml file of the repository. Change them as you like. They include a basic configuration for the stages: prepare, test, build, deploy

#### tenant-creation.env

Environment file for the get-cs-scale-encrypted-ticket.azcli script. You need to fill out the information beforehand in order to make the script work. It includes the environment variable for "MATTERMOST\_USERNAME" and "KEYSERVER\_PUBLIC\_KEY\_URL"

&#x20;
