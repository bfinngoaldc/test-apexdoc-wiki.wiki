
**Inheritance**

VCC_BridgMedsRS

## Constructors
### `public VCC_BridgMedsRS()`
### `public VCC_BridgMedsRS(VCC_BaseClient baseResponse)`
---
## Fields

### `public isMaxRecordsError` → `Boolean`


### `public sites` → `List<MedsSite>`


---
## Classes
### Clinic
#### Fields

##### `public abbr` → `String`


##### `public facility` → `String`


##### `public name` → `String`


##### `public siteAddress` → `String`


---

### Conditions
#### Fields

##### `public condition` → `List&lt;String&gt;`


##### `public conditionPercentage` → `List&lt;String&gt;`


---

### DispenseUnitsPerDose
#### Fields

##### `public unit` → `List&lt;String&gt;`


---

### DosageForm
#### Fields

##### `public conjunction` → `String`


##### `public dispenseUnitsPerDose` → `DispenseUnitsPerDose`


##### `public name` → `String`


##### `public nouns` → `Nouns`


##### `public verb` → `String`


---

### Drug
#### Fields

##### `public cmopId` → `String`


##### `public deaSpeclHandling` → `String`


##### `public id` → `String`


##### `public name` → `String`


---

### Ecme
#### Fields

##### `public ecmeNumber` → `String`

`SUPPRESSWARNINGS` 

##### `public reject` → `String`


---

### Eligibility
#### Fields

##### `public abbr` → `String`


##### `public id` → `String`


##### `public name` → `String`


##### `public printName` → `String`


---

### LastCmopEvent
#### Fields

##### `public status` → `String`


##### `public transmissionNumber` → `String`


##### `public transmissionStatus` → `String`


---

### MedsClass
#### Fields

##### `public code` → `String`


##### `public name` → `String`


##### `public vuid` → `String`


---

### MedsCurrentProvider
#### Fields

##### `public analogPager` → `String`


##### `public classification` → `String`


##### `public code` → `String`


##### `public email` → `String`


##### `public fax` → `String`


##### `public name` → `String`


##### `public officePhone` → `String`


##### `public providerType` → `String`


##### `public service` → `String`


##### `public specialization` → `String`


##### `public taxonomyCode` → `String`


---

### MedsDaysSupply
#### Fields

##### `public value` → `String`


---

### MedsDose
#### Fields

##### `public conjunction` → `String`


##### `public dose` → `String`


##### `public doseStart` → `String`


##### `public doseStop` → `String`


##### `public duration` → `String`


##### `public noun` → `String`


##### `public order` → `String`


##### `public route` → `String`


##### `public schedule` → `String`


##### `public units` → `String`


##### `public unitsPerDose` → `String`


---

### MedsDoses
#### Constructors
##### `public MedsDoses()`
---
#### Fields

##### `public dose` → `List&lt;MedsDose&gt;`


---

### MedsExpires
#### Fields

##### `public value` → `String`


---

### MedsFacility
#### Fields

##### `public code` → `String`


##### `public name` → `String`


---

### MedsFill
#### Fields

##### `public fillDate` → `String`


##### `public fillDaysSupply` → `String`


##### `public fillQuantity` → `String`


##### `public fillRouting` → `String`


##### `public partial` → `String`


##### `public releaseDate` → `String`


---

### MedsFillCost
#### Fields

##### `public value` → `String`


---

### MedsFills
#### Constructors
##### `public MedsFills()`
---
#### Fields

##### `public fill` → `List&lt;MedsFill&gt;`


---

### MedsFillsAllowed
#### Fields

##### `public value` → `String`


---

### MedsFillsRemaining
#### Fields

##### `public value` → `String`


---

### MedsForm
#### Fields

##### `public value` → `String`


---

### MedsId
#### Fields

##### `public value` → `String`


---

### MedsImo
#### Fields

##### `public value` → `String`


---

### MedsIvLimit
#### Fields

##### `public value` → `String`


---

### MedsLastFilled
#### Fields

##### `public value` → `String`


---

### MedsLocation
#### Fields

##### `public code` → `String`


##### `public name` → `String`


---

### MedsMed

`SUPPRESSWARNINGS`
#### Constructors
##### `public MedsMed()`
---
#### Fields

##### `public IMO` → `MedsImo`

`SUPPRESSWARNINGS` 

##### `public currentProvider` → `MedsCurrentProvider`


##### `public daysSupply` → `MedsDaysSupply`


##### `public doses` → `MedsDoses`


##### `public expires` → `MedsExpires`


##### `public facility` → `MedsFacility`


##### `public fillCost` → `MedsFillCost`


##### `public fills` → `MedsFills`


##### `public fillsAllowed` → `MedsFillsAllowed`


##### `public fillsRemaining` → `MedsFillsRemaining`


##### `public form` → `MedsForm`


##### `public id` → `MedsId`


##### `public ivLimit` → `MedsIvLimit`


##### `public lastFilled` → `MedsLastFilled`


##### `public location` → `MedsLocation`


##### `public medID` → `MedsMedId`


##### `public name` → `MedsName`


##### `public orderID` → `MedsOrderID`


##### `public ordered` → `MedsOrdered`


##### `public orderingProvider` → `MedsOrderingProvider`


##### `public parent` → `MedsParent`


##### `public pharmacist` → `MedsPharmacist`


##### `public prescription` → `MedsPrescription`


##### `public products` → `MedsProducts`


##### `public ptInstructions` → `MedsPtInstructions`


##### `public quantity` → `MedsQuantity`


##### `public routing` → `MedsRouting`


##### `public sig` → `MedsSig`


##### `public start` → `MedsStart`


##### `public status` → `MedsStatus`


##### `public stop` → `MedsStop`


##### `public supplemental` → `Supplemental`


##### `public type` → `MedsType`


##### `public vaStatus` → `MedsVaStatus`


##### `public vaType` → `MedsVaType`


---

### MedsMedId
#### Fields

##### `public value` → `String`


---

### MedsMeds
#### Constructors
##### `public MedsMeds()`
---
#### Fields

##### `public med` → `List&lt;MedsMed&gt;`


##### `public total` → `String`


---

### MedsName
#### Fields

##### `public value` → `String`


---

### MedsOrdItem
#### Fields

##### `public code` → `String`


##### `public name` → `String`


---

### MedsOrderID
#### Fields

##### `public value` → `String`


---

### MedsOrdered
#### Fields

##### `public value` → `String`


---

### MedsOrderingProvider
#### Fields

##### `public analogPager` → `String`


##### `public classification` → `String`


##### `public code` → `String`


##### `public email` → `String`


##### `public fax` → `String`


##### `public name` → `String`


##### `public officePhone` → `String`


##### `public providerType` → `String`


##### `public service` → `String`


##### `public specialization` → `String`


##### `public taxonomyCode` → `String`


---

### MedsParent
#### Fields

##### `public value` → `String`


---

### MedsPharmacist
#### Fields

##### `public code` → `String`


##### `public name` → `String`


---

### MedsPrescription
#### Fields

##### `public value` → `String`


---

### MedsProduct
#### Constructors
##### `public MedsProduct()`
---
#### Fields

##### `public class_s` → `MedsClass`

`SUPPRESSWARNINGS` 

##### `public code` → `string`


##### `public concentration` → `string`


##### `public name` → `string`


##### `public ordItem` → `MedsOrdItem`


##### `public order` → `string`


##### `public role` → `string`


##### `public vaGeneric` → `MedsVaGeneric`


##### `public vaProduct` → `MedsVaProduct`


---

### MedsProducts
#### Constructors
##### `public MedsProducts()`
---
#### Fields

##### `public product` → `List&lt;MedsProduct&gt;`


---

### MedsPtInstructions
#### Fields

##### `public content` → `String`


---

### MedsQuantity
#### Fields

##### `public value` → `String`


---

### MedsResults
#### Constructors
##### `public MedsResults()`
---
#### Fields

##### `public meds` → `MedsMeds`


##### `public timeZone` → `String`


##### `public version` → `String`


---

### MedsRouting
#### Fields

##### `public value` → `String`


---

### MedsSig
#### Fields

##### `public content` → `String`


---

### MedsSite
#### Constructors
##### `public MedsSite()`
---
#### Fields

##### `public errorSection` → `VCC_BridgRSCommon`


##### `public results` → `MedsResults`


##### `public siteSupplemental` → `SiteSupplemental`


---

### MedsStart
#### Fields

##### `public value` → `String`


---

### MedsStatus
#### Fields

##### `public value` → `String`


---

### MedsStop
#### Fields

##### `public value` → `String`


---

### MedsType
#### Fields

##### `public value` → `String`


---

### MedsVaGeneric
#### Fields

##### `public code` → `String`


##### `public name` → `String`


##### `public vuid` → `String`


---

### MedsVaProduct
#### Fields

##### `public code` → `String`


##### `public name` → `String`


##### `public vuid` → `String`


---

### MedsVaStatus
#### Fields

##### `public value` → `String`


---

### MedsVaType
#### Fields

##### `public value` → `String`


---

### NameIdAbbr
#### Fields

##### `public abbr` → `String`


##### `public id` → `String`


##### `public name` → `String`


---

### NonVaMedFields
#### Fields

##### `public comments` → `List&lt;NonVaMedFieldsComments&gt;`


##### `public documentedBy` → `NonVaMedFieldsDocumentedBy`


##### `public genericDrugName` → `String`


##### `public orderNumber` → `String`


---

### NonVaMedFieldsComment
#### Fields

##### `public comment` → `String`


---

### NonVaMedFieldsComments
#### Fields

##### `public comment` → `String`


---

### NonVaMedFieldsDocumentedBy
#### Fields

##### `public documentedDate` → `NonVaMedFieldsDocumentedDate`


##### `public practitioner` → `NonVaMedFieldsPractitioner`


---

### NonVaMedFieldsDocumentedDate
#### Fields

##### `public literal` → `String`


---

### NonVaMedFieldsIdentifier
#### Fields

##### `public assigningAuthority` → `String`


##### `public assigningFacility` → `String`


##### `public identity` → `String`


---

### NonVaMedFieldsName
#### Fields

##### `public family` → `String`


##### `public given` → `String`


##### `public middle` → `String`


##### `public title` → `String`


---

### NonVaMedFieldsPractitioner
#### Fields

##### `public idSourceTable` → `String`


##### `public indentifier` → `NonVaMedFieldsIdentifier`


##### `public name` → `NonVaMedFieldsName`


---

### Nouns
#### Fields

##### `public noun` → `List&lt;String&gt;`


---

### OrderableItem
#### Fields

##### `public dosageForm` → `DosageForm`


##### `public name` → `String`


---

### OutpatientRxFields
#### Fields

##### `public copayTransactionType` → `NameIdAbbr`


##### `public drug` → `Drug`


##### `public ecme` → `Ecme`


##### `public id` → `String`


##### `public indicationForUse` → `String`


##### `public indicationForUseFlag` → `String`


##### `public lastCmopEvent` → `LastCmopEvent`


##### `public otherIndicationForUse` → `String`


##### `public parkedInd` → `String`


##### `public providerComments` → `ProviderComments`


##### `public remarks` → `String`


##### `public returnedToStock` → `String`


##### `public rxNumber` → `String`


##### `public rxPatientStatus` → `NameIdAbbr`


##### `public titrationInd` → `String`


---

### PendingMedFields

`SUPPRESSWARNINGS`
#### Fields

##### `public clinic` → `Clinic`


##### `public cmopId` → `String`


##### `public daysSupply` → `String`


##### `public enteredBy` → `String`


##### `public enteredByDEA` → `String`


##### `public genericDrugName` → `String`


##### `public id` → `String`


##### `public loginDate` → `String`


##### `public natureOfOrder` → `String`


##### `public numberOfRefills` → `String`


##### `public orderableItem` → `OrderableItem`


##### `public pickupRouting` → `String`


##### `public placerNumber` → `String`


##### `public priority` → `String`


##### `public provider` → `String`


##### `public qty` → `String`


---

### ProviderComments
#### Fields

##### `public text` → `List&lt;String&gt;`


---

### ServiceConnected
#### Fields

##### `public conditions` → `Conditions`


##### `public percentage` → `String`


---

### SiteSupplemental
#### Fields

##### `public badAddressIndicator` → `String`


##### `public cap` → `String`


##### `public dfn` → `String`


##### `public eligibility` → `Eligibility`


##### `public facility` → `String`


##### `public mailStatus` → `String`


##### `public mailStatusExpDate` → `String`


##### `public serviceConnected` → `ServiceConnected`


---

### Supplemental
#### Fields

##### `public nonVaMedFields` → `NonVaMedFields`


##### `public outpatientRxFields` → `OutpatientRxFields`


##### `public pendingMedFields` → `PendingMedFields`


---

---
