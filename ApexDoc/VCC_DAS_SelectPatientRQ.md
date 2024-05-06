
**Inheritance**

[VCC_DAS_BaseRQ](./VCC_DAS_BaseRQ.md)
 &gt; 
VCC_DAS_SelectPatientRQ

## Constructors
### `public VCC_DAS_SelectPatientRQ()`
### `public VCC_DAS_SelectPatientRQ(String providerLoginSiteCode, String providerName, String providerUserId, String patientLocalPid, String patientLocalSiteId)`
### `public VCC_DAS_SelectPatientRQ(String providerLoginSiteCode, String providerName, String providerUserId, List<String> patientLocalPid, String patientLocalSiteId)`
---
## Fields

### `public patientLocalPid` → `List<String>`


---
## Properties

### `public patientLocalSiteId` → `String`


### `public providerLoginSiteCode` → `String`


### `public providerName` → `String`


### `public providerUserId` → `String`


---
## Methods
### `public override Boolean isValid()`
### `protected String propertyGetter(String value)`

*Inherited*


DAS does not like null values and always expects a string of some kind. This method is used in the setters of all RQ class properties

---
