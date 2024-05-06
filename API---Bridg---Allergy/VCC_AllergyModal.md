
Allergy model class.


**Inheritance**

[VCC_WrapperWithKeyword](../Miscellaneous/VCC_WrapperWithKeyword.md)
 &gt; 
VCC_AllergyModal


**Author** Kumar Balan


**Group** API - Bridg - Allergy

## Fields

### `public clinicalData` → `ClinicalData`

`AURAENABLED` 

---
## Methods
### `public override Map<String,String> getKeywordTranslationMap()`

Translates keywords.

#### Returns

|Type|Description|
|---|---|
|`Map<String,String>`|Map<String, String>|

---
## Classes
### Agent

Agent inner class.

#### Fields

##### `public code` → `String`

`AURAENABLED` 

---

### AllergyType

CommentType inner class.

#### Fields

##### `public code` → `String`


##### `public codingSystem` → `String`


##### `public displayText` → `String`

`AURAENABLED` 

---

### Author

Author inner class.

#### Fields

##### `public name` → `Name`

`AURAENABLED` 

---

### Author_Y

Constructor.

#### Fields

##### `public comment` → `String`


##### `public practitioner` → `Author`

`AURAENABLED` 

---

### Author_Z

Author_Z inner class.

#### Fields

##### `public practitioner` → `Author`

`AURAENABLED` 

---

### ChartMarker

ChartMarker inner class.

#### Fields

##### `public practitioner` → `Author`

`AURAENABLED` 

##### `public timeVal` → `ObservationDateTime`

`AURAENABLED` 

---

### ClinicalData

ClinicalData inner class.

#### Fields

##### `public patient` → `List&lt;Patient_Z&gt;`

`AURAENABLED` 

##### `public requestId` → `String`


##### `public templateId` → `String`


---

### Code

CommentType inner class.

#### Fields

##### `public alternateCode` → `String`

`AURAENABLED` 

##### `public alternateCodingSystem` → `String`

`AURAENABLED` 

##### `public alternateDisplayText` → `String`

`AURAENABLED` 

##### `public code` → `String`

`AURAENABLED` 

##### `public codingSystem` → `String`

`AURAENABLED` 

##### `public displayText` → `String`

`AURAENABLED` 

---

### CommentEvent

CommentType inner class.

#### Fields

##### `public comments` → `List&lt;string&gt;`

`AURAENABLED` 

##### `public displayText` → `String`

`AURAENABLED` 

---

### CommentType

CommentType inner class.

#### Fields

##### `public code` → `String`


##### `public codingSystem` → `String`


##### `public displayText` → `String`

`AURAENABLED` 

---

### DateTimeVar

CommentType inner class.

#### Fields

##### `public literal` → `String`

`AURAENABLED` 

---

### DrugClass

DrugClass inner class.

#### Fields

##### `public code` → `Code`

`AURAENABLED` 

---

### FacilityIdentifier

CommentType inner class.

#### Fields

##### `public name` → `String`

`AURAENABLED` 

---

### IntoleranceConditions

IntoleranceConditions inner class.

#### Fields

##### `public agent` → `Agent`

`AURAENABLED` 

##### `public allergyType` → `AllergyType`

`AURAENABLED` 

##### `public author` → `Author_Y`

`AURAENABLED` 

##### `public chartMarker` → `List&lt;ChartMarker&gt;`

`AURAENABLED` 

##### `public commentEvents` → `List&lt;CommentEvent&gt;`

`AURAENABLED` 

##### `public drugClass` → `List&lt;DrugClass&gt;`

`AURAENABLED` 

##### `public facilityIdentifier` → `FacilityIdentifier`

`AURAENABLED` 

##### `public informationSourceCategory` → `CommentType`

`AURAENABLED` 

##### `public mechanism` → `Mechanism`

`AURAENABLED` 

##### `public observationTime` → `ObservationDateTime`

`AURAENABLED` 

##### `public reaction` → `List&lt;Reaction&gt;`

`AURAENABLED` 

##### `public status` → `String`

`AURAENABLED` 

##### `public verifier` → `Verifier`

`AURAENABLED` 

---

### Mechanism

CommentType inner class.

#### Fields

##### `public displayText` → `String`

`AURAENABLED` 

---

### Name

Name inner class.

#### Fields

##### `public displayName` → `String`

`AURAENABLED` 

##### `public family` → `String`

`AURAENABLED` 

##### `public given` → `String`

`AURAENABLED` 

##### `public title` → `String`

`AURAENABLED` 

---

### ObservationDateTime

ObservationDateTime inner class.

#### Fields

##### `public onsetDate` → `Date`

`AURAENABLED` 

##### `public onsetDateStr` → `String`

`AURAENABLED` 

##### `public onsetTimeStr` → `String`

`AURAENABLED` 

---
#### Properties

##### `public literal` → `String`

`AURAENABLED` 

Overrides setter to format date/time.

---

### Patient_Z

Patient_Z inner class.

#### Fields

##### `public intoleranceConditions` → `List&lt;IntoleranceConditions&gt;`

`AURAENABLED` 

---

### Reaction

CommentType inner class.

#### Fields

##### `public author` → `Author_Z`


##### `public observationTime` → `ObservationDateTime`

`AURAENABLED` 

##### `public reaction` → `CommentType`

`AURAENABLED` 

---

### RecordIdentifier

RecordIdentifier inner class.

#### Fields

##### `public identity` → `String`

`AURAENABLED` 

---

### Verifier

CommentType inner class.

#### Fields

##### `public comment` → `String`

`AURAENABLED` 

##### `public dateTimeVar` → `DateTimeVar`

`AURAENABLED` 

##### `public practitioner` → `Author`

`AURAENABLED` 

---

---
