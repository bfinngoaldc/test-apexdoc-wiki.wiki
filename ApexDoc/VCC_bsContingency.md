shifted to a new productions server if their current server is experiences issues or needs maintenance. This Apex Class takes Inputs from the VCC_BS_Server_Move Flow
for moving b+s Assigned Users to a different b+s Production Server.


**Author** Booz Allen Hamilton

## Fields

### `public division` → `String`


### `public newProdServerId` → `String`


### `public prodServerId` → `String`


---
## Methods
### `public static void bucherSuterServerMove(List<Inputs> inputs)`

`INVOCABLEMETHOD`

Method utilizes Inputs from Flow and Transfers b+s Users to Specified b+s Server(newBucherConfigServer)

#### Parameters

|Param|Description|
|---|---|
|`inputs`|inputs represents a list of properties set by the user in the flow|

### `private static void moveServersBasedOnOldProdServer(Id newProdServer, List<cnx__Connects_Configuration_Assignment__c> oldServerAssignments)`

Moves the users assigned B+S server to the new production server based on the users that have the old production server assigned

#### Parameters

|Param|Description|
|---|---|
|`newProdServer`|The new production server to move to|
|`oldServerAssignments`|The list of users that have the old production server assigned|

### `private static void moveServersBasedOnDivision(Id newProdServer, List<cnx__Connects_Configuration_Assignment__c> oldServerAssignments, String division)`

Moves the users assigned B+S server to the new production server based on the Division of the users that have the old production server assigned

#### Parameters

|Param|Description|
|---|---|
|`newProdServer`|The new production server to move to|
|`oldServerAssignments`|The list of users that have the old production server assigned|
|`division`|The divison field on the user object. Represents the user's VISN|

### `private static void doUpsert(List<cnx__Connects_Configuration_Assignment__c> newServerAssignments)`

Method that calls the dml for the new server assignments

#### Parameters

|Param|Description|
|---|---|
|`newServerAssignments`|Represents the list of new server assignments for the selected Users|

### `private static void extractInputs(List<Inputs> inputs)`

Method for extracting the inputs from the flow. If required parameters are null, it throws an exception

#### Parameters

|Param|Description|
|---|---|
|`inputs`|The inputs entered by the user in the VCC_BS_Server_Move Flow|

---
## Classes
### Inputs

Input values received from Flow

#### Fields

##### `public division` → `String`

`INVOCABLEVARIABLE` 

##### `public newProdServerId` → `String`

`INVOCABLEVARIABLE` 

##### `public prodServerId` → `String`

`INVOCABLEVARIABLE` 

---

---
