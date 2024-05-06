
Parser for meds response.


**Group** API - Bridg - Meds

## Fields

### `public sites` → `List<Site>`

`AURAENABLED` 

---
## Methods
### `public static String transformDate(String dateString)`
### `public static String transformLiteral(String dateString)`
### `public static String addMonthSearch(String dateString)`
---
## Classes
### Clinic
#### Fields

##### `public abbr` → `String`

`AURAENABLED` 

##### `public facility` → `String`

`AURAENABLED` 

##### `public name` → `String`

`AURAENABLED` 

##### `public siteAddress` → `String`

`AURAENABLED` 

---

### Conditions
#### Fields

##### `public condition` → `List&lt;String&gt;`

`AURAENABLED` 

##### `public conditionPercentage` → `List&lt;String&gt;`

`AURAENABLED` 

---

### DispenseUnitsPerDose
#### Fields

##### `public unit` → `List&lt;String&gt;`

`AURAENABLED` 

---

### DosageForm
#### Fields

##### `public conjunction` → `String`

`AURAENABLED` 

##### `public dispenseUnitsPerDose` → `DispenseUnitsPerDose`

`AURAENABLED` 

##### `public name` → `String`

`AURAENABLED` 

##### `public nouns` → `Nouns`

`AURAENABLED` 

##### `public verb` → `String`

`AURAENABLED` 

---

### Dose


#### Fields

##### `public dose` → `String`

`AURAENABLED` 

##### `public doseStart` → `String`

`AURAENABLED` 

##### `public doseStop` → `String`

`AURAENABLED` 

##### `public noun` → `String`

`AURAENABLED` 

##### `public route` → `String`

`AURAENABLED` 

##### `public schedule` → `String`

`AURAENABLED` 

##### `public units` → `String`

`AURAENABLED` 

##### `public unitsPerDose` → `String`

`AURAENABLED` 

---
#### Properties

##### `public formattedDoseStart` → `String`

`AURAENABLED` 

##### `public formattedDoseStop` → `String`

`AURAENABLED` 

---

### Drug
#### Fields

##### `public cmopId` → `String`

`AURAENABLED` 

##### `public deaSpeclHandling` → `String`

`AURAENABLED` 

##### `public id` → `String`

`AURAENABLED` 

##### `public name` → `String`

`AURAENABLED` 

---

### Ecme
#### Fields

##### `public ecmeNumber` → `String`

`AURAENABLED` 

##### `public reject` → `String`

`AURAENABLED` 

---

### Eligibility
#### Fields

##### `public abbr` → `String`

`AURAENABLED` 

##### `public id` → `String`

`AURAENABLED` 

##### `public name` → `String`

`AURAENABLED` 

##### `public printName` → `String`

`AURAENABLED` 

---

### Error
#### Constructors
##### `public Error(String displayMessage)`
---
#### Fields

##### `public displayMessage` → `String`

`AURAENABLED` 

---

### ErrorSection
#### Constructors
##### `public ErrorSection(List&lt;Error&gt; errors)`
---
#### Fields

##### `public errors` → `List&lt;Error&gt;`

`AURAENABLED` 

---

### LastCmopEvent
#### Fields

##### `public status` → `String`

`AURAENABLED` 

##### `public transmissionNumber` → `String`

`AURAENABLED` 

##### `public transmissionStatus` → `String`

`AURAENABLED` 

---

### Medication

`SUPPRESSWARNINGS`


#### Fields

##### `public IMO` → `MedsImo`

`AURAENABLED` 
`SUPPRESSWARNINGS` 

##### `public currentProvider` → `MedsCurrentProvider`

`AURAENABLED` 

##### `public daysSupply` → `MedsDaysSupply`

`AURAENABLED` 

##### `public doses` → `MedsDoses`

`AURAENABLED` 

##### `public expires` → `MedsExpires`

`AURAENABLED` 

##### `public facility` → `MedsFacility`

`AURAENABLED` 

##### `public fillCost` → `MedsFillCost`

`AURAENABLED` 

##### `public fills` → `MedsFills`

`AURAENABLED` 

##### `public fillsAllowed` → `MedsFillsAllowed`

`AURAENABLED` 

##### `public fillsRemaining` → `MedsFillsRemaining`

`AURAENABLED` 

##### `public form` → `MedsForm`

`AURAENABLED` 

##### `public id` → `MedsId`

`AURAENABLED` 

##### `public ivLimit` → `MedsIvLimit`

`AURAENABLED` 

##### `public lastFilled` → `MedsLastFilled`

`AURAENABLED` 

##### `public location` → `MedsLocation`

`AURAENABLED` 

##### `public medID` → `MedsMedId`

`AURAENABLED` 

##### `public name` → `MedsName`

`AURAENABLED` 

##### `public orderID` → `MedsOrderID`

`AURAENABLED` 

##### `public ordered` → `MedsOrdered`

`AURAENABLED` 

##### `public orderingProvider` → `MedsOrderingProvider`

`AURAENABLED` 

##### `public parent` → `MedsParent`

`AURAENABLED` 

##### `public pharmacist` → `MedsPharmacist`

`AURAENABLED` 

##### `public prescription` → `MedsPrescription`

`AURAENABLED` 

##### `public products` → `MedsProducts`

`AURAENABLED` 

##### `public ptInstructions` → `MedsPtInstructions`

`AURAENABLED` 

##### `public quantity` → `MedsQuantity`

`AURAENABLED` 

##### `public routing` → `MedsRouting`

`AURAENABLED` 

##### `public sig` → `MedsSig`

`AURAENABLED` 

##### `public start` → `MedsStart`

`AURAENABLED` 

##### `public status` → `MedsStatus`

`AURAENABLED` 

##### `public stop` → `MedsStop`

`AURAENABLED` 

##### `public supplemental` → `Supplemental`

`AURAENABLED` 

##### `public type` → `MedsType`

`AURAENABLED` 

##### `public vaStatus` → `MedsVaStatus`

`AURAENABLED` 

##### `public vaType` → `MedsVaType`

`AURAENABLED` 

---

### Meds
#### Constructors
##### `public Meds()`
---
#### Fields

##### `public formattedMed` → `List&lt;VCC_MedsListController.FormattedMed&gt;`

`AURAENABLED` 

##### `public med` → `List&lt;Medication&gt;`

`AURAENABLED` 

##### `public total` → `String`

`AURAENABLED` 

---

### MedsClass


#### Fields

##### `public code` → `String`

`AURAENABLED` 

##### `public name` → `String`

`AURAENABLED` 

##### `public vuid` → `String`

`AURAENABLED` 

---

### MedsCurrentProvider


#### Fields

##### `public analogPager` → `String`

`AURAENABLED` 

##### `public classification` → `String`

`AURAENABLED` 

##### `public code` → `String`

`AURAENABLED` 

##### `public email` → `String`

`AURAENABLED` 

##### `public fax` → `String`

`AURAENABLED` 

##### `public name` → `String`

`AURAENABLED` 

##### `public officePhone` → `String`

`AURAENABLED` 

##### `public providerType` → `String`

`AURAENABLED` 

##### `public service` → `String`

`AURAENABLED` 

##### `public specialization` → `String`

`AURAENABLED` 

##### `public taxonomyCode` → `String`

`AURAENABLED` 

---

### MedsDaysSupply


#### Fields

##### `public value` → `String`

`AURAENABLED` 

---

### MedsDoses


#### Fields

##### `public dose` → `List&lt;Dose&gt;`

`AURAENABLED` 

---

### MedsExpires


#### Fields

##### `public value` → `String`

`AURAENABLED` 

---
#### Properties

##### `public expiresMonthValue` → `String`

`AURAENABLED` 

##### `public formattedValue` → `String`

`AURAENABLED` 

---

### MedsFacility


#### Fields

##### `public code` → `String`

`AURAENABLED` 

##### `public name` → `String`

`AURAENABLED` 

---

### MedsFill


#### Fields

##### `public fillDate` → `String`

`AURAENABLED` 

##### `public fillDaysSupply` → `String`

`AURAENABLED` 

##### `public fillQuantity` → `String`

`AURAENABLED` 

##### `public fillRouting` → `String`

`AURAENABLED` 

##### `public partial` → `String`

`AURAENABLED` 

##### `public releaseDate` → `String`

`AURAENABLED` 

---
#### Properties

##### `public formattedFillDate` → `String`

`AURAENABLED` 

##### `public formattedReleaseDate` → `String`

`AURAENABLED` 

##### `public releaseDateMonth` → `String`

`AURAENABLED` 

---

### MedsFillCost


#### Fields

##### `public value` → `String`

`AURAENABLED` 

---

### MedsFills


#### Fields

##### `public fill` → `List&lt;MedsFill&gt;`

`AURAENABLED` 

---

### MedsFillsAllowed


#### Fields

##### `public value` → `String`

`AURAENABLED` 

---

### MedsFillsRemaining


#### Fields

##### `public value` → `String`

`AURAENABLED` 

---
#### Properties

##### `public formattedValue` → `Integer`

`AURAENABLED` 

---

### MedsForm


#### Fields

##### `public value` → `String`

`AURAENABLED` 

---

### MedsId


#### Fields

##### `public value` → `String`

`AURAENABLED` 

---

### MedsImo


#### Fields

##### `public value` → `String`

`AURAENABLED` 

---

### MedsIvLimit


#### Fields

##### `public value` → `String`

`AURAENABLED` 

---

### MedsLastFilled


#### Fields

##### `public value` → `String`

`AURAENABLED` 

---
#### Properties

##### `public formattedValue` → `String`

`AURAENABLED` 

##### `public valueMonth` → `String`

`AURAENABLED` 

---

### MedsLocation


#### Fields

##### `public code` → `String`

`AURAENABLED` 

##### `public name` → `String`

`AURAENABLED` 

---

### MedsMedId


#### Fields

##### `public value` → `String`

`AURAENABLED` 

---

### MedsName


#### Fields

##### `public value` → `String`

`AURAENABLED` 

---

### MedsOrdItem


#### Fields

##### `public code` → `String`

`AURAENABLED` 

##### `public name` → `String`

`AURAENABLED` 

---

### MedsOrderID


#### Fields

##### `public value` → `String`

`AURAENABLED` 

---

### MedsOrdered


#### Fields

##### `public value` → `String`

`AURAENABLED` 

---
#### Properties

##### `public formattedValue` → `String`

`AURAENABLED` 

---

### MedsOrderingProvider


#### Fields

##### `public analogPager` → `String`

`AURAENABLED` 

##### `public classification` → `String`

`AURAENABLED` 

##### `public code` → `String`

`AURAENABLED` 

##### `public email` → `String`

`AURAENABLED` 

##### `public fax` → `String`

`AURAENABLED` 

##### `public name` → `String`

`AURAENABLED` 

##### `public officePhone` → `String`

`AURAENABLED` 

##### `public providerType` → `String`

`AURAENABLED` 

##### `public service` → `String`

`AURAENABLED` 

##### `public specialization` → `String`

`AURAENABLED` 

##### `public taxonomyCode` → `String`

`AURAENABLED` 

---

### MedsParent


#### Fields

##### `public value` → `String`

`AURAENABLED` 

---

### MedsPharmacist


#### Fields

##### `public code` → `String`

`AURAENABLED` 

##### `public name` → `String`

`AURAENABLED` 

---

### MedsPrescription


#### Fields

##### `public value` → `String`

`AURAENABLED` 

---

### MedsProducts


#### Fields

##### `public product` → `List&lt;Product&gt;`

`AURAENABLED` 

---

### MedsPtInstructions


#### Fields

##### `public content` → `String`

`AURAENABLED` 

---

### MedsQuantity


#### Fields

##### `public value` → `String`

`AURAENABLED` 

---
#### Properties

##### `public formattedValue` → `Double`

`AURAENABLED` 

---

### MedsRouting


#### Fields

##### `public value` → `String`

`AURAENABLED` 

---

### MedsSig


#### Fields

##### `public content` → `String`

`AURAENABLED` 

---

### MedsStart


#### Fields

##### `public value` → `String`

`AURAENABLED` 

---
#### Properties

##### `public formattedValue` → `String`

`AURAENABLED` 

##### `public valueMonth` → `String`

`AURAENABLED` 

---

### MedsStatus


#### Fields

##### `public value` → `String`

`AURAENABLED` 

---

### MedsStop


#### Fields

##### `public value` → `String`

`AURAENABLED` 

---
#### Properties

##### `public formattedValue` → `String`

`AURAENABLED` 

---

### MedsType


#### Fields

##### `public value` → `String`

`AURAENABLED` 

---

### MedsVaGeneric


#### Fields

##### `public code` → `String`

`AURAENABLED` 

##### `public name` → `String`

`AURAENABLED` 

##### `public vuid` → `String`

`AURAENABLED` 

---

### MedsVaProduct


#### Fields

##### `public code` → `String`

`AURAENABLED` 

##### `public name` → `String`

`AURAENABLED` 

##### `public vuid` → `String`

`AURAENABLED` 

---

### MedsVaStatus


#### Fields

##### `public value` → `String`

`AURAENABLED` 

---

### MedsVaType


#### Fields

##### `public value` → `String`

`AURAENABLED` 

---

### NameIdAbbr
#### Fields

##### `public abbr` → `String`

`AURAENABLED` 

##### `public id` → `String`

`AURAENABLED` 

##### `public name` → `String`

`AURAENABLED` 

---

### NonVaMedFields
#### Fields

##### `public comments` → `List&lt;NonVaMedFieldsComments&gt;`

`AURAENABLED` 

##### `public documentedBy` → `NonVaMedFieldsDocumentedBy`

`AURAENABLED` 

##### `public genericDrugName` → `String`

`AURAENABLED` 

##### `public orderNumber` → `String`

`AURAENABLED` 

---

### NonVaMedFieldsComment
#### Fields

##### `public comment` → `String`

`AURAENABLED` 

---

### NonVaMedFieldsComments
#### Fields

##### `public comment` → `String`

`AURAENABLED` 

---

### NonVaMedFieldsDocumentedBy
#### Fields

##### `public documentedDate` → `NonVaMedFieldsDocumentedDate`

`AURAENABLED` 

##### `public practitioner` → `NonVaMedFieldsPractitioner`

`AURAENABLED` 

---

### NonVaMedFieldsDocumentedDate
#### Fields

##### `public literal` → `String`

`AURAENABLED` 

---
#### Properties

##### `public formattedDocumentedDate` → `String`

`AURAENABLED` 

---

### NonVaMedFieldsIdentifier
#### Fields

##### `public assigningAuthority` → `String`

`AURAENABLED` 

##### `public assigningFacility` → `String`

`AURAENABLED` 

##### `public identity` → `String`

`AURAENABLED` 

---

### NonVaMedFieldsName
#### Fields

##### `public family` → `String`

`AURAENABLED` 

##### `public given` → `String`

`AURAENABLED` 

##### `public middle` → `String`

`AURAENABLED` 

##### `public title` → `String`

`AURAENABLED` 

---

### NonVaMedFieldsPractitioner
#### Fields

##### `public idSourceTable` → `String`

`AURAENABLED` 

##### `public indentifier` → `NonVaMedFieldsIdentifier`

`AURAENABLED` 

##### `public name` → `NonVaMedFieldsName`

`AURAENABLED` 

---

### Nouns
#### Fields

##### `public noun` → `List&lt;String&gt;`

`AURAENABLED` 

---

### OrderableItem
#### Fields

##### `public dosageForm` → `DosageForm`

`AURAENABLED` 

##### `public name` → `String`

`AURAENABLED` 

---

### OutpatientRxFields
#### Fields

##### `public copayTransactionType` → `NameIdAbbr`

`AURAENABLED` 

##### `public drug` → `Drug`

`AURAENABLED` 

##### `public ecme` → `Ecme`

`AURAENABLED` 

##### `public id` → `String`

`AURAENABLED` 

##### `public indicationForUse` → `String`

`AURAENABLED` 

##### `public indicationForUseFlag` → `String`

`AURAENABLED` 

##### `public lastCmopEvent` → `LastCmopEvent`

`AURAENABLED` 

##### `public otherIndicationForUse` → `String`

`AURAENABLED` 

##### `public parkedInd` → `String`

`AURAENABLED` 

##### `public providerComments` → `ProviderComments`

`AURAENABLED` 

##### `public remarks` → `String`

`AURAENABLED` 

##### `public returnedToStock` → `String`

`AURAENABLED` 

##### `public rxNumber` → `String`

`AURAENABLED` 

##### `public rxPatientStatus` → `NameIdAbbr`

`AURAENABLED` 

##### `public titrationInd` → `String`

`AURAENABLED` 

---

### PendingMedFields
#### Fields

##### `public clinic` → `Clinic`

`AURAENABLED` 

##### `public cmopId` → `String`

`AURAENABLED` 

##### `public daysSupply` → `String`

`AURAENABLED` 

##### `public enteredBy` → `String`

`AURAENABLED` 

##### `public enteredByDEA` → `String`

`AURAENABLED` 

##### `public genericDrugName` → `String`

`AURAENABLED` 

##### `public id` → `String`

`AURAENABLED` 

##### `public loginDate` → `String`

`AURAENABLED` 

##### `public natureOfOrder` → `String`

`AURAENABLED` 

##### `public numberOfRefills` → `String`

`AURAENABLED` 

##### `public orderableItem` → `OrderableItem`

`AURAENABLED` 

##### `public pickupRouting` → `String`

`AURAENABLED` 

##### `public placerNumber` → `String`

`AURAENABLED` 

##### `public priority` → `String`

`AURAENABLED` 

##### `public provider` → `String`

`AURAENABLED` 

##### `public qty` → `String`

`AURAENABLED` 

---

### Product


#### Fields

##### `public code` → `String`

`AURAENABLED` 

##### `public concentration` → `String`

`AURAENABLED` 

##### `public name` → `String`

`AURAENABLED` 

##### `public ordItem` → `MedsOrdItem`

`AURAENABLED` 

##### `public order` → `String`

`AURAENABLED` 

##### `public role` → `String`

`AURAENABLED` 

##### `public vaGeneric` → `MedsVaGeneric`

`AURAENABLED` 

##### `public vaProduct` → `MedsVaProduct`

`AURAENABLED` 

---

### ProviderComments
#### Fields

##### `public text` → `List&lt;String&gt;`

`AURAENABLED` 

---

### Result
#### Fields

##### `public meds` → `Meds`

`AURAENABLED` 

---

### ServiceConnected
#### Fields

##### `public conditions` → `Conditions`

`AURAENABLED` 

##### `public percentage` → `String`

`AURAENABLED` 

---

### Site
#### Fields

##### `public errorSection` → `ErrorSection`

`AURAENABLED` 

##### `public results` → `Result`

`AURAENABLED` 

##### `public siteSupplemental` → `SiteSupplemental`

`AURAENABLED` 

---

### SiteSupplemental
#### Fields

##### `public badAddressIndicator` → `String`

`AURAENABLED` 

##### `public cap` → `String`

`AURAENABLED` 

##### `public dfn` → `String`

`AURAENABLED` 

##### `public eligibility` → `Eligibility`

`AURAENABLED` 

##### `public facility` → `String`

`AURAENABLED` 

##### `public mailStatus` → `String`

`AURAENABLED` 

##### `public mailStatusExpDate` → `String`

`AURAENABLED` 

##### `public serviceConnected` → `ServiceConnected`

`AURAENABLED` 

---

### Supplemental
#### Fields

##### `public nonVaMedFields` → `NonVaMedFields`

`AURAENABLED` 

##### `public outpatientRxFields` → `OutpatientRxFields`

`AURAENABLED` 

##### `public pendingMedFields` → `PendingMedFields`

`AURAENABLED` 

---

---
