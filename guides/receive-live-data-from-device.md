# Receive Live Data from Device

After all repositories are set up and the pipelines are running successfully you are done with the cs-scale project setup. To validate the data flow, you can create a first device in the IoT Hub and send example data. You will also need to create a couple of resources in Centersight for your data to be displayed properly.

### Create a device and send data

Search the azure portal for your created IoT Hub on int `mycustomer-int-iothub` . Under "Device Management" in the sidebar click on "Devices" and create a new device. This also creates a new Asset in Centersight, since the azure function `device-lifecycle-handle` in your azure function app listens to device creation and deletion events.

&#x20;Copy the connection string of your IoT Hub device and use it to send messages. There are a couple of different tools like the iothub-vscode extension, or command line tools to send example messages.

### Create an asset definition using requira

Open to `mycustomer/mycustomer-requira/src/configurations/asset-definitions.ts` and add an asset definition to the `requiredAssetDefinitions` array. For example:

```typescript
const requiredAssetDefinitions: AssetDefinitionNew[] = [
  {
    name: 'testdefinition',
    datapoints: [],
    properties: [],
    staticProperties: [],
  },
];
```

Run `npm start` in `mycustomer/mycustomer-requira` to create the asset definition. Go to your int environment on https://mycustomer.ngint.centersightcloud.com/portaladmin/assetdefinitions and create a new datapoint with datatype `DOUBLE` on your created asset definition.

Go to your asset and assign the asset definition to it. &#x20;

### Verify data is visualized in the UI

Go to the trend module ("Datapoints" sidebar item on the asset page) and click on your datapoint, you should see chart data, as well as values for "Current value" and "Current timestamp". This means that the connections to ux4iot and TSI is setup correctly and your cs scale project can be extended. &#x20;
