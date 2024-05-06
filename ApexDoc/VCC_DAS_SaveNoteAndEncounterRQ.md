
[VCC_DAS_BaseRQ](./VCC_DAS_BaseRQ.md)
 &gt; 
VCC_DAS_SaveNoteAndEncounterRQ

## Constructors
### `public VCC_DAS_SaveNoteAndEncounterRQ()`
---
## Fields

### `public supplementalParameters` → `List<String>`


---
## Properties

### `public noteAndEncounterDiagnoses` → `String`


### `public noteAndEncounterLocationIen` → `String`


### `public noteAndEncounterNoteTitleIen` → `String`


### `public noteAndEncounterProcedures` → `String`


### `public noteAndEncounterServiceCategory` → `String`


### `public noteAndEncounterVisitRelatedTos` → `String`


### `public patientLocalPid` → `String`


### `public patientLocalSiteId` → `String`


### `public patientName` → `String`


### `public providerUserId` → `String`


---
## Methods
### `public override Boolean isValid()`
### `protected String propertyGetter(String value)`

*Inherited*


DAS does not like null values and always expects a string of some kind. This method is used in the setters of all RQ class properties

---
