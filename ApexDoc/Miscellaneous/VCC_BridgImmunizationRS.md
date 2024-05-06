
VCC_BridgImmunizationRS

## Constructors
### `public VCC_BridgImmunizationRS()`
### `public VCC_BridgImmunizationRS(VCC_BaseClient baseResponse)`
---
## Fields

### `public clinicalData` → `ImmunizationClinicalData`


### `public isMaxRecordsError` → `Boolean`


---
## Classes
### AdministeredImmunization
#### Fields

##### `public immunizationName` → `String`


##### `public immunizationShortName` → `String`


---

### CdsImmunizationErrorSection
#### Constructors
##### `public CdsImmunizationErrorSection()`
---
#### Fields

##### `public errors` → `VCC_BridgRSCommon`


##### `public fatalErrors` → `VCC_BridgRSCommon`


##### `public warnings` → `VCC_BridgRSCommon`


---

### Comments
#### Constructors
##### `public Comments()`
---
#### Fields

##### `private comments` → `List&lt;String&gt;`


---

### DataSource
#### Fields

##### `public sourceName` → `String`


---

### Diagnosis
#### Constructors
##### `public Diagnosis()`
---
#### Fields

##### `public icdCodes` → `IcdCodes`


##### `public snomedCodes` → `SnomedCodes`


---

### IcdCodes
#### Constructors
##### `public IcdCodes()`
---
#### Fields

##### `public icdCodes` → `List&lt;VCC_BridgRSCommon.VACode&gt;`


---

### ImmunizationClinicalData
#### Constructors
##### `public ImmunizationClinicalData()`
---
#### Fields

##### `public errorSection` → `CdsImmunizationErrorSection`


##### `public patients` → `Patients`


##### `public requestId` → `String`


##### `public templateId` → `String`


---

### ImmunizationClinicalDataPatient
#### Constructors
##### `public ImmunizationClinicalDataPatient()`
---
#### Fields

##### `public immunizationEvents` → `ImmunizationEvents`


##### `public requestedExcludedIdentifiers` → `VCC_BridgRSCommon`


##### `public requestedNationalId` → `String`


##### `public requestedResolvedIdentifiers` → `VCC_BridgRSCommon`


##### `public resultantIdentifiers` → `VCC_BridgRSCommon`


---

### ImmunizationEvent
#### Fields

##### `public auditTrail` → `String`


##### `public comments` → `String`


##### `public contraIndication` → `VCC_BridgRSCommon`


##### `public dataSource` → `DataSource`


##### `public date_s` → `VCC_BridgRSCommon`


##### `public diagnosis` → `Diagnosis`


##### `public diagnosis2` → `Diagnosis`


##### `public diagnosis3` → `Diagnosis`


##### `public diagnosis4` → `Diagnosis`


##### `public diagnosis5` → `Diagnosis`


##### `public diagnosis6` → `Diagnosis`


##### `public diagnosis7` → `Diagnosis`


##### `public diagnosis8` → `Diagnosis`


##### `public editedFlag` → `VCC_BridgRSCommon`


##### `public immunizationAdministered` → `AdministeredImmunization`


##### `public orderingProvider` → `VCC_BridgRSCommon`


##### `public patient` → `VCC_BridgRSCommon`


##### `public reactionObservationEvents` → `ReactionObservationEvents`


##### `public recordIdentifier` → `VCC_BridgRSCommon`


##### `public recordSource` → `VCC_BridgRSCommon`


##### `public recordUpdateTime` → `VCC_BridgRSCommon`


##### `public recordVersion` → `Integer`


##### `public remarks` → `Remarks`


##### `public series` → `VCC_BridgRSCommon`


##### `public softwarePackage` → `SoftwarePackage`


##### `public verified` → `VCC_BridgRSCommon`


##### `public visit` → `ImmunizationSkinTestVisit`


---

### ImmunizationEvents
#### Fields

##### `public immunizationEvent` → `List&lt;ImmunizationEvent&gt;`


---

### ImmunizationSkinTestVisit
#### Fields

##### `public cirnVisitId` → `VCC_BridgRSCommon`


##### `public comments` → `Comments`


##### `public serviceCategory` → `VCC_BridgRSCommon`


##### `public status` → `VCC_BridgRSCommon`


##### `public visitAdmitDate` → `VCC_BridgRSCommon`


##### `public visitCheckOutDate` → `VCC_BridgRSCommon`


##### `public visitDate` → `VCC_BridgRSCommon`


##### `public visitId` → `VCC_BridgRSCommon`


---

### Patients
#### Constructors
##### `public Patients()`
---
#### Fields

##### `public patient` → `List&lt;ImmunizationClinicalDataPatient&gt;`


---

### ReactionObservationEvents
#### Constructors
##### `public ReactionObservationEvents()`
---
#### Fields

##### `public reactionObservationEvent` → `List&lt;VCC_BridgAllergyRS.ReactionObservationEvent&gt;`


---

### Remarks
#### Constructors
##### `public Remarks()`
---
#### Fields

##### `public remark` → `List&lt;String&gt;`


---

### SnomedCodes
#### Constructors
##### `public SnomedCodes()`
---
#### Fields

##### `public snomedCode` → `List&lt;VCC_BridgRSCommon.VACode&gt;`


---

### SoftwarePackage
#### Fields

##### `public name` → `String`


---

---
