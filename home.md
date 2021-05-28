**Use Case 5** is dedicated to information related to special vehicles (dynamic events).

The objective of this use case is to collect and publish information in real time on the location of special transports that have previously been authorized by DGT.

The aim is to send the x, y coordinates to the platform by the special vehicle to allow it to be detected by other vehicles beyond the direct line of sight.

All requests made to the API must be sent to the following URL (URL base):

> https://use-case-5-dev.cmobility30.es:8443

## Publication

To **publish** information, a REST API is available:

- General details for making a request:

> [General · (cmobility30.es)](https://gitlab.cmobility30.es/dgt3.0_eng/general/-/wikis/home)

- The details of the master tables and data that can compose the event:

> [Master Tables](publicacion/Master-Tables)

- The structure of the event can be seen here:

> [Event](publicacion/Event)

## Subscription

The service subscription part of use case 5 will be done using the MQTT protocol.

**MQTT (MQ Telemetry Transport)** is a messaging protocol used as a simple and lightweight method to transfer data to / from low-power devices.

The protocol supports a single messaging pattern, the **Publish-Subscribe** pattern: each message is published on a topic that must be subscribed to in order to receive the information.

Subscription to the service of this use case must be through the topic:

> usecase5/events

See more information and a connection example [here](https://gitlab.cmobility30.es/dgt3.0_eng/general/-/wikis/MQTT).

#### Information available:

The information that is being published in the development environment is a simulation with non-real information that changes throughout the day. So that the consumer interface can be tested.
