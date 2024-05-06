
**Inheritance**

VCC_VdifSelectPatientRS

## Constructors
### `public VCC_VdifSelectPatientRS()`
### `public VCC_VdifSelectPatientRS(VCC_BaseClient baseResponse)`
---
## Fields

### `public patientTO` → `PatientTO`


### `public patientTOList` → `List<VCC_VdifSelectPatientRS>`


---
## Classes
### AddressTO
#### Constructors
##### `public AddressTO()`
---
#### Fields

##### `public city` → `String`


##### `public country` → `String`


##### `public county` → `String`


##### `public description` → `String`


##### `public fault` → `VCC_VdifRSCommon`


##### `public state` → `String`


##### `public streetAddress1` → `String`


##### `public streetAddress2` → `String`


##### `public streetAddress3` → `String`


##### `public type` → `String`


##### `public zipcode` → `String`


---

### ArrayOfAddressTO
#### Constructors
##### `public ArrayOfAddressTO()`
---
#### Fields

##### `public addressTO` → `List&lt;AddressTO&gt;`


---

### ArrayOfDemographicNames
#### Constructors
##### `public ArrayOfDemographicNames()`
---
#### Fields

##### `public demographicNamesItem` → `List&lt;String&gt;`


---

### ArrayOfEmailAddresses
#### Constructors
##### `public ArrayOfEmailAddresses()`
---
#### Fields

##### `public emailAddressesItem` → `List&lt;String&gt;`


---

### ArrayOfPersonTO
#### Constructors
##### `public ArrayOfPersonTO()`
---
#### Fields

##### `public personTO` → `List&lt;PersonTO&gt;`


---

### ArrayOfPhoneNumTO
#### Constructors
##### `public ArrayOfPhoneNumTO()`
---
#### Fields

##### `public phoneNumTO` → `List&lt;PhoneNumTO&gt;`


---

### ArrayOfSiteTO
#### Constructors
##### `public ArrayOfSiteTO()`
---
#### Fields

##### `public siteTO` → `List&lt;SiteTO&gt;`


---

### ArrayOfTimeSlotTO
#### Constructors
##### `public ArrayOfTimeSlotTO()`
---
#### Fields

##### `public timeSlotTO` → `List&lt;TimeSlotTO&gt;`


---

### DataSourceArray
#### Constructors
##### `public DataSourceArray()`
---
#### Fields

##### `public count` → `Long`


##### `public dataSourceTO` → `DataSourceTO`


##### `public fault` → `VCC_VdifRSCommon`


---

### DataSourceTO
#### Constructors
##### `public DataSourceTO()`
---
#### Fields

##### `public context` → `String`


##### `public description` → `String`


##### `public fault` → `VCC_VdifRSCommon`


##### `public modality` → `String`


##### `public port` → `Integer`


##### `public protocol` → `String`


##### `public provider` → `String`


##### `public siteId` → `VCC_VdifRSCommon`


##### `public status` → `String`


##### `public testSource` → `Boolean`


##### `public timeout` → `Integer`


##### `public vendor` → `String`


##### `public version` → `String`


##### `public welcomeMessage` → `String`


---

### DemographicSetTO
#### Constructors
##### `public DemographicSetTO()`
---
#### Fields

##### `public addresses` → `ArrayOfAddressTO`


##### `public demographicNames` → `ArrayOfDemographicNames`


##### `public emailAddresses` → `ArrayOfEmailAddresses`


##### `public phones` → `ArrayOfPhoneNumTO`


##### `public tag` → `String`


---

### HospitalLocationTO
#### Constructors
##### `public HospitalLocationTO()`
---
#### Fields

##### `public appointmentLength` → `String`


##### `public appointmentTimestamp` → `String`


##### `public askForCheckIn` → `boolean`


##### `public availability` → `TimeSlotArray`


##### `public bed` → `String`


##### `public building` → `String`


##### `public clinicDisplayStartTime` → `String`


##### `public creditStopCode` → `VCC_VdifRSCommon`


##### `public department` → `VCC_VdifRSCommon`


##### `public displayIncrements` → `String`


##### `public facility` → `SiteTO`


##### `public fault` → `VCC_VdifRSCommon`


##### `public floor` → `String`


##### `public id` → `String`


##### `public maxOverbooksPerDay` → `String`


##### `public name` → `String`


##### `public phone` → `String`


##### `public physicalLocation` → `String`


##### `public prohibitAccessToClinic` → `String`


##### `public room` → `String`


##### `public service` → `VCC_VdifRSCommon`


##### `public specialty` → `VCC_VdifRSCommon`


##### `public status` → `String`


##### `public stopCode` → `VCC_VdifRSCommon`


##### `public type` → `String`


---

### PatientTO
#### Constructors
##### `public PatientTO()`
---
#### Fields

##### `public activeInsurance` → `String`


##### `public admitTimestamp` → `String`


##### `public age` → `Long`


##### `public birthPlace` → `String`


##### `public cellPhone` → `PhoneNumTO`


##### `public cmorSiteId` → `String`


##### `public confidentiality` → `VCC_VdifRSCommon`


##### `public currentMeansStatus` → `String`


##### `public cwad` → `String`


##### `public deceasedDate` → `String`


##### `public demographics` → `DemographicSetTO`


##### `public dob` → `String`


##### `public eligibilityCode` → `String`


##### `public employerName` → `String`


##### `public employmentStatus` → `String`


##### `public ethnicity` → `String`


##### `public fault` → `VCC_VdifRSCommon`


##### `public gender` → `String`


##### `public hasInsurance` → `Boolean`


##### `public homeAddress` → `AddressTO`


##### `public homePhone` → `PhoneNumTO`


##### `public inpatient` → `Boolean`


##### `public isLocallyAssignedMpiPid` → `Boolean`


##### `public isTestPatient` → `Boolean`


##### `public isVeteran` → `Boolean`


##### `public localPid` → `String`


##### `public location` → `HospitalLocationTO`


##### `public maritalStatus` → `String`


##### `public mpiChecksum` → `String`


##### `public mpiPid` → `String`


##### `public name` → `String`


##### `public needsMeansTest` → `Boolean`


##### `public occupation` → `String`


##### `public patientFlags` → `VCC_VdifRSCommon`


##### `public patientName` → `String`


##### `public patientType` → `String`


##### `public preferredFacility` → `VCC_VdifRSCommon`


##### `public relationships` → `PersonArray`


##### `public religion` → `String`


##### `public restricted` → `Boolean`


##### `public scPercent` → `String`


##### `public serviceConnected` → `Boolean`


##### `public sitePids` → `VCC_VdifRSCommon`


##### `public sites` → `SiteArray`


##### `public ssn` → `String`


##### `public team` → `Team`


##### `public type` → `String`


##### `public vendorPid` → `String`


##### `public visitrelatedTos` → `VisitRelatedTO`


---

### PersonArray
#### Constructors
##### `public PersonArray()`
---
#### Fields

##### `public count` → `Long`


##### `public fault` → `VCC_VdifRSCommon`


##### `public persons` → `ArrayOfPersonTO`


---

### PersonTO
#### Constructors
##### `public PersonTO()`
---
#### Fields

##### `public age` → `Long`


##### `public birthPlace` → `String`


##### `public cellPhone` → `PhoneNumTO`


##### `public demographics` → `DemographicSetTO`


##### `public dob` → `String`


##### `public ethnicity` → `String`


##### `public fault` → `VCC_VdifRSCommon`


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
#### Constructors
##### `public PhoneNumTO()`
---
#### Fields

##### `public areaCode` → `String`


##### `public description` → `String`


##### `public exchange` → `String`


##### `public fault` → `VCC_VdifRSCommon`


##### `public number_s` → `String`


##### `public type` → `String`


---

### SiteArray
#### Constructors
##### `public SiteArray()`
---
#### Fields

##### `public count` → `Long`


##### `public fault` → `VCC_VdifRSCommon`


##### `public sites` → `ArrayOfSiteTO`


---

### SiteTO
#### Constructors
##### `public SiteTO()`
---
#### Fields

##### `public address` → `String`


##### `public childSites` → `SiteArray`


##### `public city` → `String`


##### `public dataSources` → `DataSourceArray`


##### `public displayName` → `String`


##### `public fault` → `VCC_VdifRSCommon`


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

### Team
#### Fields

##### `public attendingName` → `String`


##### `public name` → `String`


##### `public pcpname` → `String`


##### `public team` → `String`


---

### TimeSlotArray
#### Constructors
##### `public TimeSlotArray()`
---
#### Fields

##### `public count` → `Long`


##### `public fault` → `VCC_VdifRSCommon`


##### `public slots` → `ArrayOfTimeSlotTO`


##### `public tag` → `String`


---

### TimeSlotTO
#### Constructors
##### `public TimeSlotTO()`
---
#### Fields

##### `public available` → `Boolean`


##### `public end_s` → `String`


##### `public fault` → `VCC_VdifRSCommon`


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
