
**Inheritance**

VCC_BridgOrdersRS

## Constructors
### `public VCC_BridgOrdersRS()`
### `public VCC_BridgOrdersRS(VCC_BaseClient baseResponse)`
---
## Fields

### `public isMaxRecordsError` → `Boolean`


### `public sites` → `List<OrdersSite>`


---
## Classes
### OrdersAcknowledgement
#### Fields

##### `public code` → `String`


##### `public date_s` → `String`


##### `public name` → `String`


---

### OrdersAcknowledgements
#### Constructors
##### `public OrdersAcknowledgements()`
---
#### Fields

##### `public acknowledgement` → `List&lt;OrdersAcknowledgement&gt;`


---

### OrdersCodingSystem
#### Fields

##### `public code` → `String`


##### `public name` → `String`


---

### OrdersContent
#### Fields

##### `public content` → `String`


---

### OrdersDiscontinued
#### Fields

##### `public byName` → `String`


##### `public by_s` → `String`


##### `public date_s` → `String`


##### `public reason` → `String`


---

### OrdersEntered
#### Fields

##### `public value` → `String`


---

### OrdersFacility
#### Fields

##### `public code` → `String`


##### `public name` → `String`


---

### OrdersGroup
#### Fields

##### `public value` → `String`


---

### OrdersId
#### Fields

##### `public value` → `String`


---

### OrdersLocation
#### Fields

##### `public code` → `String`


##### `public name` → `String`


---

### OrdersName
#### Fields

##### `public code` → `String`


##### `public name` → `String`


---

### OrdersOrder
#### Constructors
##### `public OrdersOrder()`
---
#### Fields

##### `public acknowledgements` → `OrdersAcknowledgements`


##### `public codingSystem` → `OrdersCodingSystem`


##### `public content` → `OrdersContent`


##### `public discontinued` → `OrdersDiscontinued`


##### `public entered` → `OrdersEntered`


##### `public facility` → `OrdersFacility`


##### `public group_s` → `OrdersGroup`


##### `public id` → `OrdersId`


##### `public location` → `OrdersLocation`


##### `public name` → `OrdersName`


##### `public provider` → `OrdersProvider`


##### `public released` → `OrdersReleased`


##### `public resultID` → `OrdersResultID`


##### `public service` → `OrdersService`


##### `public signatureStatus` → `OrdersSignatureStatus`


##### `public signed` → `OrdersSigned`


##### `public signer` → `OrdersSigner`


##### `public start` → `OrdersStart`


##### `public status` → `OrdersStatus`


##### `public stop` → `OrdersStop`


##### `public supplemental` → `OrdersSupplemental`


##### `public type` → `OrdersType`


##### `public vuid` → `OrdersVuid`


---

### OrdersOrders
#### Constructors
##### `public OrdersOrders()`
---
#### Fields

##### `public order` → `List&lt;OrdersOrder&gt;`


##### `public total` → `string`


---

### OrdersPendingMedFields
#### Fields

##### `public flag` → `String`


##### `public flaggedBy` → `String`


##### `public flaggedDate` → `String`


##### `public flaggedReason` → `String`


##### `public placeNumber` → `String`


##### `public relatedInstitution` → `String`


---

### OrdersProvider
#### Fields

##### `public Specialization` → `String`


##### `public analogPager` → `String`


##### `public classification` → `String`


##### `public code` → `String`


##### `public email` → `String`


##### `public fax` → `String`


##### `public name` → `String`


##### `public officePhone` → `String`


##### `public providerType` → `String`


##### `public service` → `String`


##### `public taxonomyCode` → `String`


---

### OrdersReleased
#### Fields

##### `public value` → `String`


---

### OrdersResultID
#### Fields

##### `public value` → `String`


---

### OrdersResults
#### Constructors
##### `public OrdersResults()`
---
#### Fields

##### `public orders` → `OrdersOrders`


##### `public timeZone` → `String`


##### `public version` → `String`


---

### OrdersService
#### Fields

##### `public value` → `String`


---

### OrdersSignatureStatus
#### Fields

##### `public value` → `String`


enum [ ON CHART w/written orders, ELECTRONIC, NOT SIGNED, NOT REQUIRED, \ ON CHART w/printed orders, NOT REQUIRED due to cancel/lapse, SERVICE CORRECTION to signed order, DIGITALLY SIGNED, ON PARENT order ]

---

### OrdersSigned
#### Fields

##### `public value` → `String`


---

### OrdersSigner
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

### OrdersSite
#### Constructors
##### `public OrdersSite()`
---
#### Fields

##### `public errorSection` → `VCC_BridgRSCommon`


##### `public results` → `OrdersResults`


---

### OrdersStart
#### Fields

##### `public value` → `String`


---

### OrdersStatus
#### Fields

##### `public code` → `String`


##### `public name` → `String`


##### `public vuid` → `String`


---

### OrdersStop
#### Fields

##### `public value` → `String`


---

### OrdersSupplemental
#### Fields

##### `public pendingMedFields` → `OrdersPendingMedFields`


---

### OrdersType
#### Fields

##### `public value` → `String`


---

### OrdersVuid
#### Fields

##### `public value` → `String`


---

---
