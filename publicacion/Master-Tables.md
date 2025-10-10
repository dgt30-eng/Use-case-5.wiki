These endpoints return information about the types of data that can make up the event.

#### Beacon Types

- Method: GET

- URL: {baseUrl}/masterTables/v1/**beaconTypes**

- Returns list of elements (id, name)
  
  ```json
  [
      {
          "id": 1,
          "name": "Start"
      },
      {
          "id": 2,
          "name": "End"
      },
      {
          "id": 3,
          "name": "Intermediate"
      },
      {
          "id": 4,
          "name": "Perimeter"
      }
  ]
  ```

#### Event Types

- Method: GET

- URL: {baseUrl}/masterTables/v1/**eventTypes**

- Returns list of elements (id, name)
  
  ```json
  [
      {
          "id": 1,
          "name": "Activation"
      },
      {
          "id": 2,
          "name": "Actived"
      },
      {
          "id": 3,
          "name": "Deactivation"
      }
  ]
  ```

#### Device Types

- Method: GET

- URL: {baseUrl}/masterTables/v1/**deviceTypes**

- Returns list of elements (id, name)
  
  ```json
  [
      {
          "id": 1,
          "name": "V2"
      },
      {
          "id": 2,
          "name": "Aspa-Flecha"
      }
  ]
  ```
