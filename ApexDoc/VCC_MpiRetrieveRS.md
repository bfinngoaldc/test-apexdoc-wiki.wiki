---
## Fields

### `public identityMatchThreshold` → `String`


### `public potentialDuplicateThreshold` → `String`


### `public vets` → `List<MpiResponse>`


---
## Classes
### Address
#### Fields

##### `public addressChangeDateTime` → `String`


##### `public addressTypeCode` → `String`


##### `public city` → `String`


##### `public country` → `String`


##### `public postalCode` → `String`


##### `public state` → `String`


##### `public streetAddress` → `String`


##### `public streetAddress2` → `String`


##### `public streetAddress3` → `String`


---

### CorrelatedId
#### Fields

##### `public idStatus` → `String`


##### `public idType` → `String`


idType: [ BOSS_ID, ICN_ID, VA_IAM_PROVISIONING_SECURITY_ID_SEC_ID, DOD_EDIPI_ID, CORP_ID, BIRLS_ID, MHV_USER_ID, VHIC_CARD_ID, PIV_ID, VA_AD, NWHIN_ID, CP_AND_E_ID, CERNER_ID, CMS_NATIONAL_PROVIDER_INDEX_NPI_ID, ID_ME, USACCESS_PIV, USA_STAFFING, VA_SALESFORCE, VHA_CORRELATED_SYSTEMS_ID, OTHER ]

##### `public longId` → `String`


##### `public shortId` → `String`


---

### MedicalCenterFacility
#### Fields

##### `public facilityId` → `String`


##### `public personId` → `String`


---

### MpiRelationship
#### Fields

##### `public direction` → `String`


##### `public displayName` → `String`


##### `public effectiveTime` → `String`


##### `public icn` → `String`


This list will be empty when performing a Search. It will be populated when performing a Retrieve, if there are any relationships

##### `public name` → `String`


A value of 'QUAL' means that the icn you searched is the Veteran in the relationship. A value of 'PRS' means that the icn you searched is the Caregiver in the relationship.

##### `public relationshipType` → `String`


##### `public statusCode` → `String`


---

### MpiResponse
#### Constructors
##### `public MpiResponse()`
---
#### Fields

##### `public address` → `Address`


##### `public brlsFilenumber` → `String`


##### `public cityOfBirth` → `String`


##### `public corpId` → `String`


##### `public correlatedIds` → `List&lt;CorrelatedId&gt;`


##### `public dob` → `String`


##### `public dod` → `String`


##### `public edipi` → `String`


##### `public firstName` → `String`


##### `public gender` → `String`


##### `public icn` → `String`


##### `public lastName` → `String`


##### `public medicalCenterFacilities` → `List&lt;MedicalCenterFacility&gt;`


##### `public middleName` → `String`


##### `public mothersMaidenName` → `String`


##### `public mviIipt` → `String`


##### `public mviToken` → `String`


##### `public personType` → `String`


##### `public phoneNumber` → `List&lt;PhoneNumber&gt;`


##### `public prefixName` → `String`


##### `public queryMatchObservation` → `String`


##### `public relationships` → `List&lt;MpiRelationship&gt;`


##### `public salesforceId` → `String`


##### `public ssn` → `String`


##### `public stateOfBirth` → `String`


##### `public suffixName` → `String`


##### `public vet360Id` → `String`


---

### PhoneNumber
#### Fields

##### `public use` → `String`


##### `public value` → `String`


---

---
