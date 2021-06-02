**Use Case 5** is dedicated to information related to special vehicles (dynamic events).

The objective of this use case is to collect and publish information in real time on the location of special transports that have previously been authorized by DGT.

The aim is to send the x, y coordinates to the platform by the special vehicle to allow it to be detected by other vehicles beyond the direct line of sight.

All requests made to the API must be sent to the following URL (URL base):

> https://use-case-5-dev.cmobility30.es:8443

## Publication

This use case has a REST API for the publication (sending) of the data by the companies that request it. Details of this can be found in the following sections:

- General details for making a request:

> [General · (cmobility30.es)](https://gitlab.cmobility30.es/dgt3.0_eng/general/-/wikis/home)

- The details of the master tables and data that can compose the event:

> [Master Tables](publicacion/Master-Tables)

- The structure of the event can be seen here:

> [Event](publicacion/Event)

## Subscription

This use case also has a subscription service (reception) to the data for the companies that request it through the MQTT protocol. Below you can find the details of this:

**MQTT (MQ Telemetry Transport)** is a messaging protocol used as a simple and lightweight method to transfer data to / from low-power devices.

The protocol supports a single messaging pattern, the **Publish-Subscribe** pattern: each message is published on a topic that must be subscribed to in order to receive the information.

Subscription to the service of this use case must be through the topic:

> usecase5/events

In the topic, the events are published in JSON format. Here you can see an example:

```json
​​​​​​​​{
"beaconTypeId": 1,
"timestamp": "2021-06-02T13:34:56.747Z",
"lon": -4.304818,
"lat": 41.312456,
"eventTypeId": 1,
"speed": 85,
"provinceId": 40,
"road": "A-601",
"pk": 64.73,
"direction": "UP"
}​​​​​​​​
```

- beaconTypeId (integer number): beacon type identifier. 1 = Start, 2 = End, 3 = Intermediate, 4 = Perimeter

- timestamp * (UTC time): date and time in UTC format of when the event was generated. It must be a maximum of 30 seconds old with respect to UTC time. The date must end with the character 'Z' that marks that it is in UTC

- lon * (decimal number): longitude in WGS 84 coordinate system where the event was generated

- lat * (decimal number): latitude in WGS 84 coordinate system where the event was generated

- eventTypeId * (integer number): identifier of the event type. 1 = Start, 2 = End

- speed * (integer number): speed measured in kilometers per hour at which the element is at the moment it sends the event

- provinceId (integer number): identifier of the province where the event is generated according to the [INE](https://www.ine.es/daco/daco42/codmun/cod_provincia_estandar.htm)

- road (integer number): official name of the road where the event is generated

- pk (integer number): kilometer point where the event is generated

- direction (String): direction of the road where the event is generated. UP = Upward direction, DOWN = Downward direction, UNKNOWN = Unknown

See more information and a connection example [here](https://gitlab.cmobility30.es/dgt3.0_eng/general/-/wikis/MQTT).

#### Information available:

**Note:** *The information that is being published in the development environment is a simulation with non-real information that changes throughout the day, so that the consumer interface can be tested.*
