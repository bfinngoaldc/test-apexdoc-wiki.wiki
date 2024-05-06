
VCC_BridgConsultsRS

## Constructors
### `public VCC_BridgConsultsRS()`
### `public VCC_BridgConsultsRS(VCC_BaseClient baseResponse)`
---
## Fields

### `public isMaxRecordsError` → `Boolean`


### `public sites` → `List<ConsultsSite>`


---
## Classes
### ConsultsActivities
#### Fields

##### `public activity` → `String`


##### `public activityEntryDate` → `String`


##### `public comment` → `String`


---

### ConsultsConsult
#### Constructors
##### `public ConsultsConsult()`
---
#### Fields

##### `public documents` → `ConsultsDocuments`


##### `public facility` → `ConsultsFacility`


##### `public id` → `ConsultsId`


##### `public name` → `ConsultsName`


##### `public orderID` → `ConsultsOrderID`


##### `public procedure` → `ConsultsProcedure`


##### `public provDx` → `ConsultsProvDx`


##### `public provider` → `ConsultsProvider`


##### `public reason` → `ConsultsReason`


##### `public requestProcessingActivity` → `List&lt;ConsultsActivities&gt;`


##### `public requested` → `ConsultsRequested`


##### `public result` → `ConsultsResult`


##### `public service` → `ConsultsService`


##### `public status` → `ConsultsStatus`


##### `public type` → `ConsultsType`


##### `public urgency` → `ConsultsUrgency`


---

### ConsultsConsults
#### Constructors
##### `public ConsultsConsults()`
---
#### Fields

##### `public consult` → `List&lt;ConsultsConsult&gt;`


##### `public total` → `String`


---

### ConsultsDocument
#### Fields

##### `public content` → `String`


##### `public id` → `String`


##### `public localTitle` → `String`


##### `public nationalTitle` → `String`


##### `public vuid` → `String`


---

### ConsultsDocuments
#### Constructors
##### `public ConsultsDocuments()`
---
#### Fields

##### `public documents` → `List&lt;ConsultsDocument&gt;`


---

### ConsultsFacility
#### Fields

##### `public code` → `String`


##### `public name` → `String`


---

### ConsultsId
#### Fields

##### `public value` → `String`


---

### ConsultsName
#### Fields

##### `public value` → `String`


---

### ConsultsOrderID
#### Fields

##### `public value` → `String`


---

### ConsultsProcedure
#### Fields

##### `public value` → `String`


---

### ConsultsProvDx
#### Fields

##### `public value` → `String`


---

### ConsultsProvider
#### Fields

##### `public analogPager` → `String`


##### `public classification` → `String`


##### `public code` → `String`


##### `public email` → `String`


##### `public fax` → `String`


##### `public name` → `String`


##### `public officePhone` → `String`


##### `public providerType` → `String`


##### `public service` → `String`


##### `public specialization` → `String`


##### `public taxonomyCode` → `String`


---

### ConsultsReason
#### Fields

##### `public content` → `String`


---

### ConsultsRequested
#### Fields

##### `public value` → `String`


---

### ConsultsResult
#### Fields

##### `public result` → `String`


---

### ConsultsResults
#### Constructors
##### `public ConsultsResults()`
---
#### Fields

##### `public consults` → `ConsultsConsults`


##### `public timeZone` → `String`


##### `public version` → `String`


---

### ConsultsService
#### Fields

##### `public value` → `String`


---

### ConsultsSite
#### Constructors
##### `public ConsultsSite()`
---
#### Fields

##### `public errorSection` → `VCC_BridgRSCommon`


##### `public isMaxRecordsError` → `Boolean`


##### `public results` → `ConsultsResults`


---

### ConsultsStatus
#### Fields

##### `public value` → `String`


---

### ConsultsType
#### Fields

##### `public value` → `String`


---

### ConsultsUrgency
#### Fields

##### `public value` → `String`


---

---
