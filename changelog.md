# Changelog

## 0.20.0

* Add customer name validation and new option --unsafe to skip the validation to avoid errors in deployments
* Add cleanup script to remove the gitlab token after it has been used

## 0.19.0

* Remove autoscale options of adx
* Add one main-data-input event hub to serve as input for data-transform
* Add geoposition eventhub input for adx

## 0.18.0

* Fix websocketUrl custom resource provider of ux4iot when getting environment variables for gitlab&#x20;
* Small renaming bugfixes

## 0.17.0

* Adjust variable naming in bicep files for adx service principal
* Deploy adx with basic tier at first
* Move global config files to tenant-creation.env

## 0.16.0

* Fix ingress hostname of tenant-keeper template
* Fix formatting in tenant-keeper template
* Improvements to encryption and variables (thanks @dwi)

## 0.15.0

* Automate gitlab repository creation
* Automate ng-environments tenant creation
* Fix small bugs when outputting template files, creating scripts in subfolders and multi repository setup
* Update requira project to use multi environment setup

## 0.14.0

* Replace deprecated TSI Service with the Azure Data Explorer (ADX)
* Add new tenant management api to create tenants in ng-environments
* Adjust infra to use a multi resource group setup (ADX and Function App Service Plan are now in a common resource group)
* Add option to choose between mono- and multirepository setup regarding gitlab-ci

## 0.13.0

* Add latest ux4iot version and update core team public keys

## 0.12.0

* Remove trailing slash from tenant ui url in ticket template

## 0.11.0

* Update product team public keys
* Add warning when encrypted messages might contain no value (due to problems with ux4iot)
* Fix tsi-principal not being referenced correctly when creating encrypted cs-scale tickets

## 0.10.0

* Update README with version and official documentation
* Add correct FUNCTIONAPP\_NAME placeholder in function app scripts
* Include environment in principal output files
* Use emptystring for technical user information

## 0.9.1

* fix data-transform function forwarding the device id instead of the asset urn
* fix gitignore files not being properly created
* fix ticket template not being properly displayed in jira when copy/pasting
* fix technical user not having the correct authorities to do jobs in requira and functions
* fix CS\_API\_URL format that was used in functions
* fix typescript errors in requira
* improve gitlab ci pipelines for all submodules
* set deployed function-app extension version to 4 and node default version to 16

## 0.8.0

* fix cs-scale-project-template failing with "object reference not set to an instance of an object" because `Microsoft.Web/serverfarms@2021-02-01` now needs `properties: {}` to be defined. (@project teams, you might want to update your templates too, since they currently work on deployed serverfarms but not if you want to deploy your environment from scratch)

## 0.7.0

* Outsource service plan as a module

## 0.6.0

* fix ux4iot not receiving data after correct setup
* fix a few naming conventions
* add a new dedicated eventhub for ux4iot
* add minimum requirements for used commands in scripts (jq, az, grep)

## 0.5.0

* Use small ux4iot sku

## 0.4.1

* Fix gitignore being renamed to npmignore on publish

## 0.4.0

* Update data-transform function to use cardinality `many`

## 0.3.0

* Add possibility to define storage sku for each environment
* Minor fixes for tags, gitignore template file and server url
* use correct variable for customer variable in ticket template

## 0.2.2

* Define subscription for deployment group creation

## 0.2.0

* creation script update and refactoring

## 0.1.0 - 0.1.6

Creating cs-scale-project-template
