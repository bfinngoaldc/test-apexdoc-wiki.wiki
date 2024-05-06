### `public VCC_HeartbeatTemplate(VCC_Heartbeat_Template__c record)`
---
## Properties

### `public dataTypes` → `List<Option>`


### `public description` → `string`


### `public endpoint` → `string`


### `public expectedResponse` → `string`


### `public headers` → `List<Option>`


### `public id` → `string`


### `public method` → `string`


### `public methods` → `List<Option>`


### `public name` → `string`


### `public params` → `List<Parameter>`


### `public passwordHeader` → `string`


### `public path` → `string`


### `public schedule` → `string`


### `public schedules` → `List<Option>`


---
## Methods
### `public void getDataTypes()`
### `public void getMethods()`
### `public void getSchedules()`
---
## Classes
### Option
#### Constructors
##### `public Option(string lbl, string val)`
---
#### Properties

##### `public label` → `string`


##### `public value` → `string`


---

### Param
#### Constructors
##### `public Param()`
---
#### Properties

##### `public format` → `string`


##### `public name` → `string`


##### `public type` → `string`


##### `public value` → `string`


---

### Parameter
#### Constructors
##### `public Parameter()`
##### `public Parameter(VCC_Heartbeat_Template_Parameter__c param, integer ctr)`
---
#### Properties

##### `public dataType` → `string`


##### `public defaultValue` → `string`


##### `public description` → `string`


##### `public format` → `string`


##### `public isRequired` → `boolean`


##### `public name` → `string`


##### `public row` → `string`


##### `public type` → `string`


##### `public value` → `string`


---

### TestResult
#### Constructors
##### `public TestResult()`
---
#### Properties

##### `public message` → `string`


##### `public status` → `integer`


##### `public success` → `boolean`


---

### TestRunInfo
#### Constructors
##### `public TestRunInfo()`
---
#### Properties

##### `public endpoint` → `string`


##### `public expectedResponse` → `string`


##### `public id` → `string`


##### `public method` → `string`


##### `public params` → `List&lt;Param&gt;`


##### `public path` → `string`


##### `public schedule` → `string`


---

---
