
VCC_BridgRadiologyExamsRS

## Constructors
### `public VCC_BridgRadiologyExamsRS()`
### `public VCC_BridgRadiologyExamsRS(VCC_BaseClient baseResponse)`
---
## Fields

### `public isMaxRecordsError` → `Boolean`


### `public sites` → `List<ExamSite>`


---
## Classes
### Contentwrap
#### Fields

##### `public content` → `String`


---

### ExamSite
#### Constructors
##### `public ExamSite()`
---
#### Fields

##### `public errorSection` → `VCC_BridgRSCommon`


##### `public results` → `ExamSiteResults`


---

### ExamSiteResults
#### Constructors
##### `public ExamSiteResults()`
---
#### Fields

##### `public radiologyExams` → `Exams`


---

### Exams
#### Constructors
##### `public Exams()`
---
#### Fields

##### `public radiology` → `List&lt;RadiologyExam&gt;`


##### `public total` → `String`


---

### RadiologyExam
#### Constructors
##### `public RadiologyExam()`
---
#### Fields

##### `public case_s` → `RadiologyExamsCase`


##### `public category` → `RadiologyExamsCategory`


##### `public dateTime_s` → `RadiologyExamsDateTime`


##### `public documents` → `RadiologyExamsDocuments`


##### `public encounter` → `RadiologyExamsEncounter`


##### `public facility` → `RadiologyExamsFacility`


##### `public hasImages` → `RadiologyExamsHasImages`


##### `public id` → `RadiologyExamsId`


##### `public imagingType` → `RadiologyExamsImagingType`


##### `public interpretation` → `RadiologyExamsInterpretation`


##### `public location` → `RadiologyExamsLocation`


##### `public modifiers` → `RadiologyExamsModifiers`


##### `public name` → `RadiologyExamsName`


##### `public order` → `RadiologyExamsOrder`


##### `public provider` → `RadiologyExamsProvider`


##### `public status` → `RadiologyExamsStatus`


##### `public type` → `RadiologyExamsType`


##### `public urgency` → `RadiologyExamsUrgency`


---

### RadiologyExamDocument
#### Fields

##### `public content` → `Contentwrap`


##### `public id` → `String`


##### `public localTitle` → `String`


##### `public nationalTitle` → `String`


##### `public status` → `String`


##### `public vuid` → `String`


---

### RadiologyExamModifier
#### Fields

##### `public code` → `String`


##### `public name` → `String`


---

### RadiologyExamsCase
#### Fields

##### `public value` → `String`


---

### RadiologyExamsCategory
#### Fields

##### `public value` → `String`


---

### RadiologyExamsDateTime
#### Fields

##### `public value` → `String`


---

### RadiologyExamsDocuments
#### Constructors
##### `public RadiologyExamsDocuments()`
---
#### Fields

##### `public document` → `List&lt;RadiologyExamDocument&gt;`


---

### RadiologyExamsEncounter
#### Fields

##### `public value` → `String`


---

### RadiologyExamsFacility
#### Fields

##### `public code` → `String`


##### `public name` → `String`


---

### RadiologyExamsHasImages
#### Fields

##### `public value` → `String`


---

### RadiologyExamsId
#### Fields

##### `public value` → `String`


---

### RadiologyExamsImagingType
#### Fields

##### `public code` → `String`


##### `public name` → `String`


---

### RadiologyExamsInterpretation
#### Fields

##### `public value` → `String`


---

### RadiologyExamsLocation
#### Fields

##### `public code` → `String`


##### `public name` → `String`


---

### RadiologyExamsModifiers
#### Fields

##### `public modifier` → `List&lt;RadiologyExamModifier&gt;`


---

### RadiologyExamsName
#### Fields

##### `public value` → `String`


---

### RadiologyExamsOrder
#### Fields

##### `public code` → `String`


##### `public name` → `String`


---

### RadiologyExamsProvider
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

### RadiologyExamsStatus
#### Fields

##### `public value` → `String`


---

### RadiologyExamsType
#### Fields

##### `public code` → `String`


##### `public name` → `String`


---

### RadiologyExamsUrgency
#### Fields

##### `public value` → `String`


---

---
