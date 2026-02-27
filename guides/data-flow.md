# Data flow

<figure><img src="../.gitbook/assets/CS Scale Anatomie.drawio.png" alt=""><figcaption><p>CS Scale Architecture Diagram</p></figcaption></figure>

As stated in the introduction of this documentation, the cs-scale-project-template initializes everything displayed in red in the CS Scale Architecture Diagram.&#x20;

The usual data entry of device data will be the IoT Hub. In some cases you will have another data entry, maybe a third party IoTHub or a polling mechanism. In these cases you would replace the IoTHub with your customer's data source.

When data is sent to the IoT Hub, the data transformation function is triggered. It receives all messages sent to the IoT Hub as bulks and is thereby used as the first entry point into the cloud. When you initialize a new cs-scale project without any modifications, the data transformation function will:

* transform the messages (assumed to be just objects with telemetry in key-value pairs) to the TSI data format.
* Afterwards it will copy the data from the TSI format and convert it into the Ux4IoT format.
* It will then send the tsi data and the ux4iot data to the tsi-input and the ux4iot-input eventhub respectively.

**It is very important to understand the problem of deviceIds vs assetURNs.**&#x20;

* A `deviceId` is the id of a device in the IoT Hub
* An `assetUrn` is the urn of an asset in Centersight

Since we want to subscribe to live data in the UI later on, we need to send message to the ux4iot service. This service expects messages as objects where telemetry is defined as standard key-value pairs. It also has different methods to determine the deviceId of the device that sent the message. However, the UI that will display the live data is part of Centersight, and therefore it will use the `assetUrn` to identify devices. Therefore, in the data transformation function, the `assetUrn` is used as the `deviceId` in messages forwarded to the ux4iot.

**Example:**

* Create a device in the IoT Hub called `testdevice`
* The provisioning function will create a new asset in Centersight with the assetUrn `urn:di:asset:testdevice`
* `testdevice` sends message to IoT Hub
* data transformation function consumes the message and transforms it to the TSI format
* data transformation function copies the messages for the TSI and transforms them into the ux4iot format:

{% code title="Message for Ux4iot" %}
```
{
    deviceId: assetUrn,
    _ts: 2023-05-03T10:30:00.123Z,
    ...restOfTheMessage
}
```
{% endcode %}

We explain this thoroughly here because this ID confusion has already led to very long debugging sessions in the past, so keep it in mind if you modify or extend the data-transformation function.
