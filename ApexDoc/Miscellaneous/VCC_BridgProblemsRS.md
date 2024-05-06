
VCC_BridgProblemsRS

## Constructors
### `public VCC_BridgProblemsRS()`
### `public VCC_BridgProblemsRS(VCC_BaseClient baseResponse)`
---
## Fields

### `public sites` → `List<ProblemsSite>`


---
## Classes
### ProblemsAcuity
#### Fields

##### `public code` → `String`


##### `public name` → `String`


---

### ProblemsCodingSystem
#### Fields

##### `public value` → `String`


---

### ProblemsComment
#### Fields

##### `public commentText` → `String`


##### `public entered` → `String`


##### `public enteredBy` → `String`


##### `public id` → `String`


---

### ProblemsComments
#### Constructors
##### `public ProblemsComments()`
---
#### Fields

##### `public comment` → `List&lt;ProblemsComment&gt;`


---

### ProblemsEntered
#### Fields

##### `public value` → `String`


---

### ProblemsExposure
#### Fields

##### `public value` → `String`


---

### ProblemsExposures
#### Constructors
##### `public ProblemsExposures()`
---
#### Fields

##### `public exposure` → `List&lt;ProblemsExposure&gt;`


---

### ProblemsFacility
#### Fields

##### `public code` → `String`


##### `public name` → `String`


---

### ProblemsIcd
#### Fields

##### `public value` → `String`


---

### ProblemsIcdd
#### Fields

##### `public value` → `String`


---

### ProblemsId
#### Fields

##### `public value` → `String`


---

### ProblemsLocation
#### Fields

##### `public value` → `String`


---

### ProblemsName
#### Fields

##### `public value` → `String`


---

### ProblemsOnset
#### Fields

##### `public value` → `String`


---

### ProblemsProblem
#### Constructors
##### `public ProblemsProblem()`
---
#### Fields

##### `public acuity` → `ProblemsAcuity`


##### `public codingSystem` → `ProblemsCodingSystem`


##### `public comments` → `ProblemsComments`


##### `public entered` → `ProblemsEntered`


##### `public exposures` → `ProblemsExposures`


##### `public facility` → `ProblemsFacility`


##### `public icd` → `ProblemsIcd`


##### `public icdd` → `ProblemsIcdd`


##### `public id` → `ProblemsId`


##### `public location` → `ProblemsLocation`


##### `public name` → `ProblemsName`


##### `public onset` → `ProblemsOnset`


##### `public provider` → `ProblemsProvider`


##### `public removed` → `ProblemsRemoved`


##### `public resolved` → `ProblemsResolved`


##### `public sc` → `ProblemsSc`


##### `public sctc` → `ProblemsSctc`


##### `public sctd` → `ProblemsSctd`


##### `public sctt` → `ProblemsSctt`


##### `public service` → `ProblemsService`


##### `public status` → `ProblemsStatus`


##### `public unverified` → `ProblemsUnverified`


##### `public updated` → `ProblemsUpdated`


---

### ProblemsProblems
#### Constructors
##### `public ProblemsProblems()`
---
#### Fields

##### `public problem` → `List&lt;ProblemsProblem&gt;`


##### `public total` → `string`


---

### ProblemsProvider
#### Fields

##### `public code` → `String`


##### `public name` → `String`


---

### ProblemsRemoved
#### Fields

##### `public value` → `String`


---

### ProblemsResolved
#### Fields

##### `public value` → `String`


---

### ProblemsResults
#### Constructors
##### `public ProblemsResults()`
---
#### Fields

##### `public problems` → `ProblemsProblems`


##### `public timeZone` → `String`


##### `public version` → `String`


---

### ProblemsSc
#### Fields

##### `public value` → `String`


---

### ProblemsSctc
#### Fields

##### `public value` → `String`


---

### ProblemsSctd
#### Fields

##### `public value` → `String`


---

### ProblemsSctt
#### Fields

##### `public value` → `String`


---

### ProblemsService
#### Fields

##### `public value` → `String`


---

### ProblemsSite
#### Constructors
##### `public ProblemsSite()`
---
#### Fields

##### `public errorSection` → `VCC_BridgRSCommon`


##### `public isMaxRecordsError` → `Boolean`


##### `public results` → `ProblemsResults`


---

### ProblemsStatus
#### Fields

##### `public code` → `String`


##### `public name` → `String`


---

### ProblemsUnverified
#### Fields

##### `public value` → `String`


---

### ProblemsUpdated
#### Fields

##### `public value` → `String`


---

---
