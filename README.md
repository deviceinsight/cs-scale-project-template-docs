---
description: A starter kit for CS Scale Projects
---

# CS Scale Project Template

<figure><img src=".gitbook/assets/CS Scale Anatomie.drawio.png" alt=""><figcaption><p>CS Scale Architecture Diagram</p></figcaption></figure>

CS Scale is an architecture consisting of services of Centersight and Azure. It is used as a reference for projects, that have use-cases in asset management, telemetry, alerting and specific customer use-cases.

In order to accelerate the process of setting up the entire infrastructure as seen in the upper diagram, we've created a tool that does the initial part for you, so that you can quickly start implementing your customer's use-cases.&#x20;

The CS Scale Project Template is used to create the infrastructure highlighted in red in the architecture diagram. The rest of the diagram are services of Centersight, as well as commonly used features for Centersight, such as datapoint indexing and alerting.

The following documentation describes how to initially set up a cs scale project, explain how azure and Centersight are working together and hint at different pitfalls along the way.&#x20;

#### Goal

After following the instructions of this document, you will have a complete cs-scale setup with your first device created in your iothub, sending data live to your custom ui
