
`AURAENABLED`
### `public static String createTriage(String vetSelect, String triageStatus)`

`AURAENABLED`
### `private static String getPatientLocalPid(List<Object> medicalCenterFacilitiesList)`
### `public static PatientMessagesResponseWrap patientFlagMessages(String triageId)`

`AURAENABLED`
### `public static VitalsResponseWrap historicVitals(String triageId)`

`AURAENABLED`
### `public static String buildNote(Triage__c tri)`

`AURAENABLED`
### `public static List<String> writeNote(List<triage__c> triage)`

`INVOCABLEMETHOD`
### `private static String getEncounterString(triage__c tri)`

`TESTVISIBLE`
### `public static HttpRequest buildHttpRequest(String endpoint)`
### `private static HttpResponse makeVdifCallout(String path, String facilityId, String PatientLocalPid)`
### `private static HttpResponse makeVdifCalloutToWriteNote(String path, String facilityId, String PatientLocalPid, String note, String encounterString, String titleIEN)`
### `private static HttpResponse makeVdifCalloutToSaveNoteAndEncounter(String path, String patientName, String facilityId, String PatientLocalPid, String locationIEN, String titleIEN, String eAndMCode, String ICD10Code)`
### `private static String getIAMToken(String AccessRefresh)`

`TESTVISIBLE`
### `private static String parseNoteText(String unparsedText)`

`TESTVISIBLE`
---
## Classes
### PatientMessagesResponseWrap
#### Constructors
##### `public PatientMessagesResponseWrap(String s, String pm)`
---
#### Properties

##### `public patientMessage` → `String`

`AURAENABLED` 

##### `public status` → `String`

`AURAENABLED` 

---

### ResponseWrap
#### Constructors
##### `public ResponseWrap(String s, String b, String et)`
---
#### Properties

##### `public body` → `String`

`AURAENABLED` 

##### `public errorType` → `String`

`AURAENABLED` 

##### `public status` → `String`

`AURAENABLED` 

---

### VitalsResponseWrap
#### Constructors
##### `public VitalsResponseWrap(String s, List&lt;Map&lt;String,String&gt;&gt; vb)`
---
#### Properties

##### `public status` → `String`

`AURAENABLED` 

##### `public vitalsBody` → `List&lt;Map&lt;String,String&gt;&gt;`

`AURAENABLED` 

---

### cipTriageHandlerException

**Inheritance**

cipTriageHandlerException


### writeNoteResult
#### Fields

##### `public noteIdList` → `List&lt;String&gt;`

`INVOCABLEVARIABLE` 

---

---
