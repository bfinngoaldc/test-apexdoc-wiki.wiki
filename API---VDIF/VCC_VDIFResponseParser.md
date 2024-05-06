
Parser class, primarily for use in Apex JSON.deserialize;


**Author** Patrick Skamarak


**Since** 7/29/2021


**Group** API - VDIF


**See** [VCC_VdifService](./VCC_VdifService.md)

## Fields

### `public exceptionMessage` → `String`

`AURAENABLED` 

### `public exceptionOccurred` → `Boolean`

`AURAENABLED` 

### `public noteResultTO` → `NoteResultTO`

`AURAENABLED` 

### `public patientTO` → `PatientTO`

`AURAENABLED` 

### `public taggedProviderArray` → `TaggedProviderArray`

`AURAENABLED` 

### `public taggedTextArray` → `TaggedTextArray`

`AURAENABLED` 

### `public textTO` → `TextTO`

`AURAENABLED` 

---
## Classes
### AddressTO
#### Fields

##### `public city` → `String`


##### `public country` → `String`


##### `public county` → `String`


##### `public description` → `String`


##### `public fault` → `Fault`


##### `public state` → `String`


##### `public streetAddress1` → `String`


##### `public streetAddress2` → `String`


##### `public streetAddress3` → `String`


##### `public type` → `String`


##### `public zipcode` → `String`


---

### ArrayOfaddressTOAddressTO
#### Fields

##### `public addressTO` → `List&lt;AddressTO&gt;`


---

### ArrayOfdemographicNamesItemString
#### Fields

##### `private demographicNamesItem` → `List&lt;String&gt;`


---

### ArrayOfemailAddressesItemString
#### Fields

##### `private emailAddressesItem` → `List&lt;String&gt;`


---

### ArrayOfphoneNumTOPhoneNumTO
#### Fields

##### `public phoneNumTO` → `List&lt;PhoneNumTO&gt;`


---

### ArrayOfproviderTOProviderTO
#### Fields

##### `public providerTO` → `List&lt;ProviderTO&gt;`


---

### ArrayOfsiteTOSiteTO
#### Fields

##### `public siteTO` → `List&lt;SiteTO&gt;`


---

### ArrayOftaggedTextTaggedText
#### Fields

##### `private taggedText` → `List&lt;TaggedText&gt;`


---

### ArrayOftimeSlotTOTimeSlotTO
#### Fields

##### `public timeSlotTO` → `List&lt;TimeSlotTO&gt;`


---

### DataSourceArray
#### Fields

##### `public count` → `Long`


##### `public dataSourceTo` → `DataSourceTO`


##### `public fault` → `Fault`


---

### DataSourceTO
#### Fields

##### `public context` → `String`


##### `public description` → `String`


##### `public fault` → `Fault`


##### `public modality` → `String`


##### `public port` → `Integer`


##### `public protocol` → `String`


##### `public provider` → `String`


##### `public siteId` → `TaggedText`


##### `public status` → `String`


##### `public testSource` → `Boolean`


##### `public timeout` → `Integer`


##### `public vendor` → `String`


##### `public version` → `String`


##### `public welcomeMessage` → `String`


---

### DemographicSetTO
#### Fields

##### `public addresses` → `ArrayOfaddressTOAddressTO`


##### `public demographicNames` → `ArrayOfdemographicNamesItemString`


##### `public emailAddresses` → `ArrayOfemailAddressesItemString`


##### `public phones` → `ArrayOfphoneNumTOPhoneNumTO`


##### `public tag` → `String`


---

### Fault
#### Fields

##### `public innerMessage` → `String`


##### `public innerStackTrace` → `String`


##### `public innerType` → `String`


##### `public message` → `String`


##### `public stackTrace` → `String`


##### `public suggestion` → `String`


##### `public type` → `String`


---

### HospitalLocationTo
#### Fields

##### `public appointmentLength` → `String`


##### `public appointmentTimestamp` → `String`


##### `public askForCheckIn` → `Boolean`


##### `public availability` → `TimeSlotArray`


##### `public bed` → `String`


##### `public building` → `String`


##### `public clinicDisplayStartTime` → `String`


##### `public creditStopCode` → `TaggedText`


##### `public department` → `TaggedText`


##### `public displayIncrements` → `String`


##### `public facility` → `SiteTO`


##### `public fault` → `Fault`


##### `public floor` → `String`


##### `public id` → `String`


##### `public maxOverbooksPerDay` → `String`


##### `public name` → `String`


##### `public phone` → `String`


##### `public physicalLocation` → `String`


##### `public prohibitAccessToClinic` → `String`


##### `public room` → `String`


##### `public service` → `TaggedText`


##### `public specialty` → `TaggedText`


##### `public status` → `String`


##### `public stopCode` → `TaggedText`


##### `public type` → `String`


---

### NoteResultTO
#### Fields

##### `public explanation` → `String`


##### `public fault` → `Fault`


##### `public id` → `String`


##### `public lastPageRecd` → `Integer`


##### `public totalPages` → `Integer`


---

### PatientTO
#### Fields

##### `public activeInsurance` → `String`


##### `public admitTimestamp` → `String`


##### `public age` → `Long`


##### `public birthPlace` → `String`


##### `public cellPhone` → `PhoneNumTO`


##### `public cmorSiteId` → `String`


##### `public confidentiality` → `TaggedText`


##### `public currentMeansStatus` → `String`


##### `public cwad` → `String`


##### `public deceasedDate` → `String`


##### `public demographics` → `DemographicSetTO`


##### `public dob` → `String`


##### `public eligibilityCode` → `String`


##### `public employerName` → `String`


##### `public employmentStatus` → `String`


##### `public ethnicity` → `String`


##### `public fault` → `Fault`


##### `public gender` → `String`


##### `public hasInsurance` → `Boolean`


##### `public homeAddress` → `AddressTO`


##### `public homePhone` → `PhoneNumTO`


##### `public inpatient` → `Boolean`


##### `public isLocallyAssignedMpiPid` → `Boolean`


##### `public isTestPatient` → `Boolean`


##### `public isVeteran` → `Boolean`


##### `public localPid` → `String`


##### `public location` → `HospitalLocationTo`


##### `public maritalStatus` → `String`


##### `public mpiChecksum` → `String`


##### `public mpiPid` → `String`


##### `public name` → `String`


##### `public needsMeansTest` → `Boolean`


##### `public occupation` → `String`


##### `public patientFlags` → `TaggedTextArray`


##### `public patientName` → `String`


##### `public patientType` → `String`


##### `public preferredFacility` → `TaggedText`


##### `public relationships` → `PersonArray`


##### `public religion` → `String`


##### `public restricted` → `Boolean`


##### `public scPercent` → `String`


##### `public sitePids` → `TaggedTextArray`


##### `public sites` → `SiteArray`


##### `public ssn` → `String`


##### `public team` → `Team`


##### `public type` → `String`


##### `public vendorPid` → `String`


##### `public visitrelatedTos` → `VisitRelatedTO`


---

### PersonArray
#### Fields

##### `public personTO` → `List&lt;PersonTO&gt;`


---

### PersonTO
#### Fields

##### `public age` → `Long`


##### `public birthPlace` → `String`


##### `public cellPhone` → `PhoneNumTO`


##### `public demographics` → `DemographicSetTO`


##### `public dob` → `String`


##### `public ethnicity` → `String`


##### `public fault` → `Fault`


##### `public gender` → `String`


##### `public homeAddress` → `AddressTO`


##### `public homePhone` → `PhoneNumTO`


##### `public maritalStatus` → `String`


##### `public name` → `String`


##### `public religion` → `String`


##### `public ssn` → `String`


##### `public type` → `String`


---

### PhoneNumTO
#### Fields

##### `public areaCode` → `String`


##### `public description` → `String`


##### `public exchange` → `String`


##### `public fault` → `Fault`


##### `public phoneNum` → `String`


##### `public type` → `String`


---

### ProviderTO
#### Fields

##### `public duz` → `String`


##### `public fault` → `Fault`


##### `public loginSiteCode` → `String`


##### `public providername` → `String`


##### `public providertitle` → `String`


---

### SiteArray
#### Fields

##### `public count` → `Long`


##### `public fault` → `Fault`


##### `public sites` → `ArrayOfsiteTOSiteTO`


---

### SiteTO
#### Fields

##### `public address` → `String`


##### `public childSites` → `SiteArray`


##### `public city` → `String`


##### `public dataSources` → `DataSourceArray`


##### `public displayName` → `String`


##### `public fault` → `Fault`


##### `public lastEventReason` → `String`


##### `public lastEventTimestamp` → `String`


##### `public moniker` → `String`


##### `public name` → `String`


##### `public parentSiteId` → `String`


##### `public pid` → `String`


##### `public regionID` → `String`


##### `public siteType` → `String`


##### `public sitecode` → `String`


##### `public state` → `String`


##### `public systemName` → `String`


##### `public uid` → `String`


---

### TaggedProviderArray
#### Fields

##### `public count` → `Long`


##### `public fault` → `Fault`


##### `public providers` → `ArrayOfproviderTOProviderTO`


##### `public tag` → `String`


---

### TaggedText
#### Fields

##### `public fault` → `Fault`


##### `public tag` → `String`


##### `public text` → `String`


---

### TaggedTextArray
#### Fields

##### `public count` → `Long`


##### `public fault` → `Fault`


##### `public results` → `ArrayOftaggedTextTaggedText`


##### `public tag` → `String`


##### `public textOnly` → `Boolean`


---

### Team
#### Fields

##### `public attendingName` → `String`


##### `public name` → `String`


##### `public pcpname` → `String`


##### `public team` → `String`


---

### TextTO
#### Fields

##### `public fault` → `Fault`


##### `public text` → `String`


---

### TimeSlotArray
#### Fields

##### `public count` → `Long`


##### `public fault` → `Fault`


##### `public slots` → `ArrayOftimeSlotTOTimeSlotTO`


##### `public tag` → `String`


---

### TimeSlotTO
#### Fields

##### `public available` → `Boolean`


##### `public endValue` → `String`


##### `public fault` → `Fault`


##### `public start` → `String`


##### `public text` → `String`


---

### VisitRelatedTO
#### Fields

##### `public agentorangeExposure` → `Boolean`


##### `public combatVeteran` → `Boolean`


##### `public headandneckCancer` → `Boolean`


##### `public ionizingradiationExposure` → `Boolean`


##### `public mst` → `Boolean`


##### `public persiangulfExposure` → `Boolean`


##### `public serviceConnected` → `Boolean`


##### `public shipboardhazardandDefence` → `Boolean`


##### `public southwestasiaConditions` → `Boolean`


---

---
