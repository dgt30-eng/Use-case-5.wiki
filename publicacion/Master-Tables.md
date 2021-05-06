These endpoints return information about the types of data that can make up the event.

#### Beacon Types

- Method: GET

- URL: {baseUrl}/masterTables/v1/**beaconTypes**

- Returns list of elements (id, name)
  
  ```json
  [
      {
          "id": 1,
          "name": "Vehiculo grandes dimensiones"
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
          "name": "Start"
      },
      {
          "id": 2,
          "name": "End"
      } 
  ]
  ```

#### Information Quality Types

- Method: GET

- URL: {baseUrl}/masterTables/v1/**informationQualities**

- Returns list of elements (id, name)
  
  ```json
  [
      {
          "id": 1,
          "name": "Good"
      },
      {
          "id": 2,
          "name": "Bad"
      }
  ]
  ```

#### Tables with changes

- Here you can find the list of master tables that have had changes in their data and the date of their last modification to have a control of these.

- Method: GET

- URL: {baseUrl}/masterTables/v1/**changeTables**

- Returns list of elements (id, name, changedTimestamp)
  
  ```json
  [
      {
          "id": 1,
          "name": "event_types",
          "changedTimestamp": "2021-03-23T10:48:20.429"
      },
      {
          "id": 2,
          "name": "information_qualities",
          "changedTimestamp": "2021-03-23T10:48:20.429"
      }
  ]
  ```
