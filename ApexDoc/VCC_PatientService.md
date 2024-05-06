
## Methods
### `public static String getVitalsAsString(String accountId, String clientObject)`
### `public static String getLocalPidForSite(Id accountId, String siteCode)`
### `public static String getLocalPidForSite(String icn, String siteCode)`
### `public static List<VCC_PatientVisit> getVisitsByDate(String MVI_Id, String startDate, String stopDate)`
### `public static List<VCC_PatientVisit> getVisitsByDate(String MVI_Id, DateTime startDate, DateTime stopDate)`
### `public static List<VCC_PatientVisit> getAllVisits(String MVI_Id)`
### `public static List<VCC_PatientAllergy> getAllergies(String MVI_Id)`
### `public static String getVitalsAsString(String accountId)`
### `public static String getAdditionalSignersBridg(Map<String,Object> params)`
### `public static VCC_VdifSelectPatientRS getVisitRelatedTos(VCC_Vdif_PatientAndProviderParams patientAndProviderParams)`

`AURAENABLED`
### `public static List<PatientToAura> getSELECTPatientData(String providerLoginSiteCode, String providerName, String providerUserId, List<String> patientLocalPid, String patientLocalSiteId)`

`AURAENABLED`
---
## Classes
### PatientServiceException

**Inheritance**

PatientServiceException


### PatientToAura
#### Constructors
##### `public PatientToAura(VCC_VdifSelectPatientRS patientTo)`
##### `public PatientToAura(VCC_DAS_SelectPatientRS patientTo)`
---
#### Properties

##### `public dob` → `String`

`AURAENABLED` 

##### `public gender` → `String`

`AURAENABLED` 

##### `public inpatient` → `Boolean`

`AURAENABLED` 

##### `public isVeteran` → `Boolean`

`AURAENABLED` 

##### `public maritalStatus` → `String`

`AURAENABLED` 

##### `public name` → `String`

`AURAENABLED` 

##### `public patientId` → `String`

`AURAENABLED` 

##### `public patientType` → `String`

`AURAENABLED` 

##### `public serviceConnected` → `Boolean`

`AURAENABLED` 

##### `public ssn` → `String`

`AURAENABLED` 

---

---
