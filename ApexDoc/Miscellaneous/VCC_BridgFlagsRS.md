
VCC_BridgFlagsRS

## Constructors
### `public VCC_BridgFlagsRS()`
### `public VCC_BridgFlagsRS(VCC_BaseClient baseResponse)`
---
## Fields

### `public sites` → `List<FlagSite>`


---
## Classes
### FlagSite
#### Constructors
##### `public FlagSite()`
---
#### Fields

##### `public errorSection` → `VCC_BridgRSCommon`


##### `public results` → `FlagsResults`


---

### FlagsApprovedBy
#### Fields

##### `public code` → `String`


##### `public name` → `String`


---

### FlagsAssigned
#### Fields

##### `public value` → `String`


---

### FlagsCategory
#### Fields

##### `public value` → `String`


---

### FlagsContent
#### Fields

##### `public content` → `String`


---

### FlagsDocument
#### Fields

##### `public code` → `String`


##### `public name` → `String`


---

### FlagsFlag
#### Constructors
##### `public FlagsFlag()`
---
#### Fields

##### `public approvedBy` → `FlagsApprovedBy`


##### `public assigned` → `FlagsAssigned`


##### `public category` → `FlagsCategory`


##### `public content` → `FlagsContent`


##### `public document` → `FlagsDocument`


##### `public id` → `FlagsId`


##### `public name` → `FlagsName`


##### `public origSite` → `FlagsOrigSite`


##### `public ownSite` → `FlagsOwnSite`


##### `public reviewDue` → `FlagsReviewDue`


##### `public type` → `FlagsType`


---

### FlagsFlags
#### Constructors
##### `public FlagsFlags()`
---
#### Fields

##### `public flag` → `List&lt;FlagsFlag&gt;`


##### `public total` → `String`


---

### FlagsId
#### Fields

##### `public value` → `String`


---

### FlagsName
#### Fields

##### `public value` → `String`


---

### FlagsOrigSite
#### Fields

##### `public code` → `String`


##### `public name` → `String`


---

### FlagsOwnSite
#### Fields

##### `public code` → `String`


##### `public name` → `String`


---

### FlagsResults
#### Constructors
##### `public FlagsResults()`
---
#### Fields

##### `public flags` → `FlagsFlags`


##### `public timeZone` → `string`


##### `public version` → `string`


---

### FlagsReviewDue
#### Fields

##### `public value` → `String`


---

### FlagsType
#### Fields

##### `public value` → `String`


---

---
