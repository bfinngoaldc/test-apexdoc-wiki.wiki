
**Inheritance**

VCC_BridgAllergyRS

## Constructors
### `public VCC_BridgAllergyRS()`
### `public VCC_BridgAllergyRS(VCC_BaseClient baseResponse)`
---
## Fields

### `public clinicalData` → `ClinicalData`


### `public isMaxRecordsError` → `Boolean`


---
## Classes
### AllergyAssessment
#### Constructors
##### `public AllergyAssessment()`
---
#### Fields

##### `public assessmentValue` → `VCC_BridgRSCommon`


##### `public author` → `PractitionerParticipationLite`


##### `public observationTime` → `VCC_BridgRSCommon`


##### `public patient` → `VCC_BridgRSCommon`


##### `public recordIdentifier` → `VCC_BridgRSCommon`


##### `public recordSource` → `VCC_BridgRSCommon`


##### `public recordUpdateTime` → `VCC_BridgRSCommon`


##### `public recordVersion` → `Integer`


##### `public status` → `String`


---

### AllergyCommentEvent
#### Constructors
##### `public AllergyCommentEvent()`
---
#### Fields

##### `public author` → `VCC_BridgRSCommon`


##### `public commentType` → `VCC_BridgRSCommon`


##### `public comments` → `List&lt;String&gt;`


##### `public date_s` → `VCC_BridgRSCommon`


---

### ClinicalData
#### Constructors
##### `public ClinicalData()`
---
#### Fields

##### `public errorSection` → `VCC_BridgRSCommon`


##### `public patient` → `List&lt;ClinicalDataPatient&gt;`


##### `public requestId` → `String`


##### `public templateId` → `String`


---

### ClinicalDataPatient
#### Constructors
##### `public ClinicalDataPatient()`
---
#### Fields

##### `public allergyAssessments` → `List&lt;AllergyAssessment&gt;`


##### `public intoleranceConditions` → `List&lt;IntoleranceCondition&gt;`


##### `public requestedExcludedIdentifiers` → `List&lt;VCC_BridgRSCommon.HL72PersonIdentifier&gt;`


##### `public requestedNationalId` → `String`


##### `public requestedResolvedIdentifiers` → `List&lt;VCC_BridgRSCommon.HL72PersonIdentifier&gt;`


##### `public resultantIdentifiers` → `List&lt;VCC_BridgRSCommon.HL72PersonIdentifier&gt;`


---

### DrugClass
#### Constructors
##### `public DrugClass()`
---
#### Fields

##### `public code` → `VCC_BridgRSCommon`


---

### DrugIngredient
#### Constructors
##### `public DrugIngredient()`
---
#### Fields

##### `public code` → `VCC_BridgRSCommon`


---

### IntoleranceCondition
#### Constructors
##### `public IntoleranceCondition()`
---
#### Fields

##### `public agent` → `VCC_BridgRSCommon`


##### `public allergyType` → `VCC_BridgRSCommon`


##### `public author` → `PractitionerParticipationLite`


##### `public chartMarker` → `List&lt;PractitionerParticipationLite&gt;`


##### `public commentEvents` → `List&lt;AllergyCommentEvent&gt;`


##### `public drugClass` → `List&lt;DrugClass&gt;`


##### `public drugIngredient` → `List&lt;DrugIngredient&gt;`


##### `public errorEnterer` → `PractitionerParticipationLite`


##### `public facilityIdentifier` → `VCC_BridgRSCommon`


##### `public gmrAllergyAgent` → `VCC_BridgRSCommon`


##### `public idBandMarker` → `List&lt;PractitionerParticipationLite&gt;`


##### `public informationSourceCategory` → `VCC_BridgRSCommon`


##### `public mechanism` → `VCC_BridgRSCommon`


##### `public observationTime` → `VCC_BridgRSCommon`


##### `public patient` → `VCC_BridgRSCommon`


##### `public reaction` → `List&lt;ReactionObservationEvent&gt;`


##### `public recordIdentifier` → `VCC_BridgRSCommon`


##### `public recordSource` → `VCC_BridgRSCommon`


##### `public recordUpdateTime` → `VCC_BridgRSCommon`


##### `public recordVersion` → `Integer`


##### `public severity` → `List&lt;VCC_BridgRSCommon.HL72Severity&gt;`


##### `public status` → `String`


##### `public verified` → `String`


##### `public verifier` → `PractitionerParticipationLite`


---

### PractitionerParticipationLite
#### Constructors
##### `public PractitionerParticipationLite()`
---
#### Fields

##### `public comment` → `String`


##### `public practitioner` → `VCC_BridgRSCommon`


##### `public time_s` → `VCC_BridgRSCommon`


---

### ReactionObservationEvent
#### Constructors
##### `public ReactionObservationEvent()`
---
#### Fields

##### `public author` → `PractitionerParticipationLite`


##### `public observationTime` → `VCC_BridgRSCommon`


##### `public reaction` → `VCC_BridgRSCommon`


---

---
