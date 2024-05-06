
VCC_BridgNotesRS

## Constructors
### `public VCC_BridgNotesRS()`
### `public VCC_BridgNotesRS(VCC_BaseClient baseResponse)`
---
## Fields

### `public isMaxRecordsError` → `Boolean`


### `public sites` → `List<DocumentSite>`


---
## Classes
### DocumentClinician
#### Fields

##### `public name` → `String`


##### `public role` → `String`


##### `public signature` → `String`


##### `public signedDateTime` → `String`


##### `public uid` → `String`


---

### DocumentDataClass
#### Constructors
##### `public DocumentDataClass()`
---
#### Fields

##### `public items` → `List&lt;DocumentItem&gt;`


##### `public totalItems` → `string`


##### `public updated` → `string`


---

### DocumentItem
#### Constructors
##### `public DocumentItem()`
---
#### Fields

##### `public attendingName` → `String`


##### `public attendingUid` → `String`


##### `public documentClass` → `String`


##### `public documentTypeCode` → `String`


##### `public documentTypeName` → `String`


##### `public encounterName` → `String`


##### `public encounterUid` → `String`


##### `public entered` → `String`


##### `public facilityCode` → `String`


##### `public facilityName` → `String`


##### `public images` → `String`


##### `public localId` → `String`


##### `public localTitle` → `String`


##### `public nationalTitle` → `DocumentNationalTitle`


##### `public nationalTitleRole` → `DocumentNationalTitleRole`


##### `public nationalTitleService` → `DocumentNationalTitleService`


##### `public nationalTitleSetting` → `DocumentNationalTitleSetting`


##### `public nationalTitleSubject` → `DocumentNationalTitleSubject`


##### `public nationalTitleType` → `DocumentNationalTitleType`


##### `public parent` → `String`


##### `public referenceDateTime` → `String`


##### `public statusName` → `String`


##### `public text` → `List&lt;DocumentText&gt;`


##### `public uid` → `String`


##### `public urgency` → `String`


---

### DocumentNationalTitle
#### Fields

##### `public title` → `String`


##### `public vuid` → `String`


---

### DocumentNationalTitleRole
#### Fields

##### `public role` → `String`


##### `public vuid` → `String`


---

### DocumentNationalTitleService
#### Fields

##### `public service` → `String`


##### `public vuid` → `String`


---

### DocumentNationalTitleSetting
#### Fields

##### `public setting` → `String`


##### `public vuid` → `String`


---

### DocumentNationalTitleSubject
#### Fields

##### `public subject` → `String`


##### `public vuid` → `String`


---

### DocumentNationalTitleType
#### Fields

##### `public type` → `String`


##### `public vuid` → `String`


---

### DocumentParams
#### Fields

##### `public domain` → `String`


##### `public systemId` → `String`


---

### DocumentSite
#### Constructors
##### `public DocumentSite()`
---
#### Fields

##### `public apiVersion` → `String`


##### `public data` → `DocumentDataClass`


##### `public errorSection` → `VCC_BridgRSCommon`


##### `public params` → `DocumentParams`


---

### DocumentText
#### Constructors
##### `public DocumentText()`
---
#### Fields

##### `public clinicians` → `List&lt;DocumentClinician&gt;`


##### `public content` → `String`


##### `public dateTime_s` → `String`


##### `public status` → `String`


##### `public uid` → `String`


---

---
