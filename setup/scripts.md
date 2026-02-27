---
description: Explanation what specific scripts do
---

# Scripts

### &#x20;./`mycustomer-tenant-setup/get-tenant-creation-config.azcli <env>`

This script will fetch and add the gpg public key of the tenant-keeper to your local gpg keys and fetch all necessary connection strings and variables that are needed to connect your previously deployed azure infrastructure to centersight services (like ux4iot-security service and adx-integration service). It will also include the authorities of a technical user for your centersight tenant. This technical should be used later in your function app and requira.&#x20;

The file should be named `<tenant-name>.yml` and put into the folder `k8s/infrastructure/<environment>/tenants`. The environment should be one of:

* `int`
* `stage`
* `prod`

## `./mycustomer-tenant-setup/get-environment-variables.azcli <env>`

This script will fetch the following variables:

````
```
{
  BLOB_STORAGE_CONNECTION_STRING: string;
  FUNCTION_APP_NAME: string;
  CS_API_URL: string;
  CS_API_TECHNICAL_USER: string;
  CS_API_TECHNICAL_USER_PASSWORD: string;
  SERVICE_PRINCIPAL_TENANT: string;
  SERVICE_PRINCIPAL_USER: string;
  SERVICE_PRINCIPAL_PASSWORD_BASE64: string;
  UX4IOT_WEBSOCKET_URL: string;
};
```
````

These variables are going to be entered into respective gitlab repositories. By default you will have a monorepository. Then, all of these variables will be added to the CI/CD Variables in your customer project on gitlab on environment `<env>` .&#x20;

However the cs-scale-project-template can be executed with the option `--multirepo` which will setup the gitlab-ci.yml files differently so that every created subfolder will have its own pipeline. In the case of a multirepository, these are the variables that every repository needs:

```
  UI Repository
    Gitlab environment specific
      BLOB_STORAGE_CONNECTION_STRING=${STORAGE_CONNECTION_STRING}


  Functions Repository
    NOT Gitlab environment specific
      SERVICE_PRINCIPAL_TENANT=$TENANT_ID

    Gitlab environment specific
      FUNCTIONAPP_NAME=$FUNCTION_APP_NAME
      SERVICE_PRINCIPAL_USER= -> output from ./create-gitlab-service-principal.azcli ${environment} or in gitlab-principal-info-${environment}.json as "GITLAB_SP_APPID" if already executed
      SERVICE_PRINCIPAL_PASSWORD= -> output from ./create-gitlab-service-principal.azcli ${environment} or in gitlab-principal-info-${environment}.json as "GITLAB_SP_PASSWORD" if already executed


  Infra Repository
    NOT Gitlab environment specific
      SERVICE_PRINCIPAL_TENANT=$TENANT_ID

    Gitlab environment specific
      SERVICE_PRINCIPAL_USER= -> output from ./create-gitlab-service-principal.azcli ${environment} or in gitlab-principal-info-${environment}.json as "GITLAB_SP_APPID" if already executed
      SERVICE_PRINCIPAL_PASSWORD= -> output from ./create-gitlab-service-principal.azcli ${environment} or in gitlab-principal-info-${environment}.json as "GITLAB_SP_PASSWORD" if already executed


  Requira Repository
    Gitlab environment specific
      CS_API_URL=https://${customer}.${api_url_environment}.centersightcloud.com/api/
      CS_API_TECHNICAL_USER= -> cs technical user name
      CS_API_TECHNICAL_USER_PASSWORD= -> cs technical user password
```

{% hint style="danger" %}
"Gitlab environment specific" means that there's a environment scope necessary.
{% endhint %}

How the function-app, infrastructure and ui are deployed and how the requira can be run can be found in the `.gitlab-ci.yml` files. You can now deploy everything manually via the console or you can setup all git repositories and let the gitlab-ci pipelines do the deployment jobs for you.&#x20;
