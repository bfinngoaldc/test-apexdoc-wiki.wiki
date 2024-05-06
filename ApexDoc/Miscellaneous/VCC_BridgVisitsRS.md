
VCC_BridgVisitsRS

## Constructors
### `public VCC_BridgVisitsRS()`
### `public VCC_BridgVisitsRS(VCC_BaseClient baseResponse)`
---
## Fields

### `public isMaxRecordsError` → `Boolean`


### `public sites` → `List<VisitSite>`


---
## Classes
### VisitDataClass
#### Constructors
##### `public VisitDataClass()`
---
#### Fields

##### `public items` → `List&lt;VisitItem&gt;`


##### `public totalItems` → `String`


##### `public updated` → `String`


---

### VisitDocument
#### Fields

##### `public localTitle` → `String`


##### `public nationalTitle` → `String`


##### `public uid` → `String`


---

### VisitItem
#### Constructors
##### `public VisitItem()`
---
#### Fields

##### `public categoryCode` → `String`


##### `public categoryName` → `String`


##### `public checkOut` → `String`


##### `public current` → `String`


##### `public dateTime_s` → `String`


##### `public documents` → `List&lt;VisitDocument&gt;`


##### `public facilityCode` → `String`


##### `public facilityName` → `String`


##### `public localId` → `String`


##### `public locationName` → `String`


##### `public locationUid` → `String`


##### `public movements` → `List&lt;VisitMovement&gt;`


##### `public patientClassCode` → `String`


##### `public patientClassName` → `String`


##### `public providers` → `List&lt;VisitProvider&gt;`


##### `public reasonName` → `String`


##### `public reasonUid` → `String`


##### `public roomBed` → `String`


##### `public service` → `String`


##### `public specialty` → `String`


##### `public stay` → `VisitStay`


##### `public stopCodeName` → `String`


##### `public stopCodeUid` → `String`


##### `public summary` → `String`


##### `public typeName` → `String`


##### `public uid` → `String`


---

### VisitMovement
#### Fields

##### `public dateAndTime` → `String`


##### `public localId` → `String`


##### `public locationName` → `String`


##### `public locationUid` → `String`


##### `public movementType` → `String`


##### `public providerName` → `String`


##### `public providerUid` → `String`


##### `public specialty` → `String`


---

### VisitParams
#### Fields

##### `public domain` → `String`


##### `public systemId` → `String`


---

### VisitProvider
#### Constructors
##### `public VisitProvider()`
---
#### Fields

##### `public primary` → `Boolean`


##### `public providerName` → `String`


##### `public providerUid` → `String`


##### `public role` → `String`


---

### VisitSite
#### Constructors
##### `public VisitSite()`
---
#### Fields

##### `public apiVersion` → `String`


##### `public data` → `VisitDataClass`


##### `public errorSection` → `VCC_BridgRSCommon`


##### `public params` → `VisitParams`


---

### VisitStay
#### Fields

##### `public arrivalDateTime` → `String`


##### `public dischargeDateTime` → `String`


---

---
