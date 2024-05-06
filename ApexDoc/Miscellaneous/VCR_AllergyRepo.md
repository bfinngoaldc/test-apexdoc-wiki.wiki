

**Author** Booz Allen


**TestVisible**     private static final String APPNAME = 'VAHC';


**TestVisible**     private static VCR_AllergyRepo allergyRepo {         get {             if (allergyRepo == null) {                 allergyRepo = new VCR_AllergyRepo();             }             return allergyRepo;         }         set;    }


**AuraEnabled**     public static VTC_DataModel getVTCDataModel(String icn) {         try {             return allergyRepo.getAllergies(APPNAME, icn);         } catch (Exception e) {             Logger.error(APPNAME + ' ' + e.getStackTraceString());             throw new AuraHandledException(e.getMessage());         } finally {             Logger.saveLog();         }     } }

## Fields

### `private patientService` → `VTC_PatientService`

`TESTVISIBLE` 

Static instance of the callable VTC Patient Service.

---
## Methods
### `public VTC_DataModel getAllergies(String application, String icn)`

Get Allergies data for the given application & Patient (identified by icn) from the configured provider

#### Parameters

|Param|Description|
|---|---|
|`application`|- The application making the request|
|`icn`|- The ICN of the patient|

#### Returns

|Type|Description|
|---|---|
|`VTC_DataModel`|VTC_DataModel|

---
