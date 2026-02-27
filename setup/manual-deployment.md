---
description: How to deploy infra, functions, requira and ui manually
---

# Manual Deployment

## Infra

In `mycustomer-infra` execute

```
$ ./deploy.azcli int
```

## Function-App

In `mycustomer-functions` execute

```
$ npm install && npm run build
$ func azure functionapp publish mycustomer-int-functions --typescript
```

## UI

In `mycustomer-ui` execute

{% code overflow="wrap" %}
```
$ npm install && npm run build
$ az storage blob upload-batch --connection-string $BLOB_STORAGE_CONNECTION_STRING --source ./dist --destination '$web' --destination-path=lib --overwrite
```
{% endcode %}

with `BLOB_STORAGE_CONNECTION_STRING` being the connection string of your storage account `mycustomerintstorage`&#x20;

## Requira

In `mycustomer-requira` create adjust the .env.int file with the following variables

{% code title=".env.int" lineNumbers="true" %}
```
CS_API_URL=https://mycustomer.ngint.centersightcloud.com/api
CS_API_TECHNICAL_USER=_mycustomer_requira_user
CS_API_TECHNICAL_USER_PASSWORD=xxx
UX4IOT_WEBSOCKET_URL=Endpoint=...;SharedAccessKey=...
```
{% endcode %}

Do not check this file into git since it contains your technical user password.

Execute

```
npm install && npm start int
```
