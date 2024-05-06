
## Methods
### `public static VCC_Model getSettings(String dataType)`

`AURAENABLED`

getSettings retrieves workstream settings and based on dataType populates start date, end date, and duration in months values and stores in the VCC_Model Object.

#### Parameters

|Param|Description|
|---|---|
|`dataType`|String representing dataType|

#### Returns

|Type|Description|
|---|---|
|`VCC_Model`|`VCC_Model` Object Storing startDate EndDate durationInMonths|

### `public static VCC_Workstream_Settings__mdt getWorkstreamSettings()`

`AURAENABLED`

getWorkstreamSettings checks permissionSetGroup by User and sees what workstream user belongs too.

#### Returns

|Type|Description|
|---|---|
|`VCC_Workstream_Settings__mdt`|`VCC_Workstream_Settings__mdt` according to permissionsetGroup as it relates to the users Workstream|

---
## Classes
### VCC_Model

Creates VCC_Model object with getter and setter properties that sets type, startDate, endDate, durationInMonths in the VCC_Model object

#### Constructors
##### `public VCC_Model(String type, Datetime startDate, Datetime endDate, Integer durationInMonths)`

Initializes a new instance of the VCC_Model class with specified details. This constructor sets the model's type, start date, end date, and duration in months based on the provided arguments. The start date and end date are formatted as strings in the "MM/dd/yyyy" format for consistency and ease of use.

###### Parameters

|Param|Description|
|---|---|
|`type`|The type of the model, indicating the category of the VCC model.|
|`startDate`|The start date of the model's effective period, provided as a Datetime object and formatted as a string.|
|`endDate`|The end date of the model's effective period, provided as a Datetime object and formatted as a string.|
|`durationInMonths`|The duration of the model's effective period in months, provided as an Integer.|

---
#### Properties

##### `public durationInMonths` → `Integer`

`AURAENABLED` 

getter/setter class property Integer for setting durationInMonths

##### `public endDate` → `String`

`AURAENABLED` 

getter/setter class property String for setting endDate

##### `public startDate` → `String`

`AURAENABLED` 

getter/setter class property String for setting startDate

##### `public type` → `String`

`AURAENABLED` 

getter/setter class property String for setting type

---

---
