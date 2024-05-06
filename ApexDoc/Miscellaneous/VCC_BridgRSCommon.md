#### Fields

##### `public displayMessage` → `String`


##### `public errorCode` → `String`


##### `public errorId` → `String`


##### `public exceptionMessage` → `String`


##### `public exception_s` → `String`


---

### CdsErrorSection
#### Constructors
##### `public CdsErrorSection()`
---
#### Fields

##### `public errors` → `List&lt;CdsError&gt;`


##### `public fatalErrors` → `List&lt;CdsError&gt;`


##### `public warnings` → `List&lt;CdsError&gt;`


---

### Errors
#### Constructors
##### `public Errors()`
---
#### Fields

##### `public error` → `List&lt;PathwaysError&gt;`


---

### FatalErrors
#### Constructors
##### `public FatalErrors()`
---
#### Fields

##### `public fatalError` → `List&lt;PathwaysError&gt;`


---

### FpdsError
#### Fields

##### `public displayMessage` → `String`


##### `public errorCode` → `String`


##### `public errorId` → `String`


##### `public exceptionMessage` → `String`


##### `public exception_s` → `String`


---

### FpdsErrorSection
#### Constructors
##### `public FpdsErrorSection()`
---
#### Fields

##### `public errors` → `List&lt;FpdsError&gt;`


##### `public fatalErrors` → `List&lt;FpdsError&gt;`


##### `public warnings` → `List&lt;FpdsError&gt;`


---

### HL72CodedElement
#### Fields

##### `public alternateCode` → `String`


##### `public alternateCodingSystem` → `String`


##### `public alternateDisplayText` → `String`


##### `public code` → `String`


##### `public codingSystem` → `String`


##### `public displayText` → `String`


---

### HL72CodedElementLite
#### Fields

##### `public code` → `String`


##### `public codingSystem` → `String`


##### `public displayText` → `String`


---

### HL72EntityIdentifier
#### Fields

##### `public identity` → `String`


##### `public namespaceId` → `String`


##### `public universalId` → `String`


##### `public universalIdType` → `String`


---

### HL72FacilityIdentifier
#### Fields

##### `public namespaceId` → `String`


##### `public universalId` → `String`


##### `public universalIdType` → `String`


---

### HL72OrganizationIdentifier
#### Fields

##### `public assigningAuthority` → `String`


##### `public identity` → `String`


##### `public name` → `String`


---

### HL72PersonIdentifier
#### Fields

##### `public assigningAuthority` → `String`


##### `public assigningFacility` → `String`


##### `public identity` → `String`


---

### HL72PersonName
#### Fields

##### `public displayName` → `String`


##### `public family` → `String`


##### `public given` → `String`


##### `public middle` → `String`


##### `public prefix` → `String`


##### `public suffix` → `String`


##### `public title` → `String`


---

### HL72Severity
#### Fields

##### `public value` → `HL72CodedElementLite`


---

### HospitalLocation
#### Constructors
##### `public HospitalLocation()`
---
#### Fields

##### `public identifier` → `HL72OrganizationIdentifier`


##### `public institution` → `Institution`


##### `public telephone` → `String`


---

### Institution
#### Constructors
##### `public Institution()`
---
#### Fields

##### `public identifier` → `HL72OrganizationIdentifier`


##### `public officialVAName` → `String`


##### `public shortName` → `String`


##### `public stationNumber` → `String`


---

### PathwaysError
#### Fields

##### `public displayMessage` → `String`


##### `public errorCode` → `String`


##### `public errorId` → `String`


##### `public exceptionMessage` → `String`


##### `public exception_s` → `String`


---

### PathwaysErrorSection
#### Fields

##### `public errors` → `Errors`


##### `public fatalErrors` → `FatalErrors`


##### `public warnings` → `Warnings`


---

### PatientLite
#### Constructors
##### `public PatientLite()`
---
#### Fields

##### `public identifier` → `HL72PersonIdentifier`


##### `public name` → `HL72PersonName`


---

### PointInTime
#### Fields

##### `public literal` → `String`


---

### PractitionerLite
#### Constructors
##### `public PractitionerLite()`
---
#### Fields

##### `public idSourceTable` → `String`


##### `public identifier` → `HL72PersonIdentifier`


##### `public name` → `HL72PersonName`


---

### ProviderType
#### Fields

##### `public defaultProvider` → `String`


##### `public displayName` → `String`


##### `public nameFamily` → `String`


##### `public nameGiven` → `String`


##### `public nameMiddle` → `String`


##### `public namePrefix` → `String`


##### `public nameSuffix` → `String`


##### `public nameTitle` → `String`


---

### ProvidersType
#### Constructors
##### `public ProvidersType()`
---
#### Fields

##### `public provider` → `List&lt;ProviderType&gt;`


---

### RequestedExcludedIdentifiers
#### Constructors
##### `public RequestedExcludedIdentifiers()`
---
#### Fields

##### `public requestedExcludedIdentifier` → `List&lt;HL72PersonIdentifier&gt;`


---

### RequestedResolvedIdentifiers
#### Constructors
##### `public RequestedResolvedIdentifiers()`
---
#### Fields

##### `public requestedResolvedIdentifier` → `List&lt;HL72PersonIdentifier&gt;`


---

### ResultantIdentifiers
#### Constructors
##### `public ResultantIdentifiers()`
---
#### Fields

##### `public resultantIdentifier` → `List&lt;HL72PersonIdentifier&gt;`


---

### TimeInterval
#### Constructors
##### `public TimeInterval()`
---
#### Fields

##### `public high` → `PointInTime`


##### `public low` → `PointInTime`


##### `public width` → `PointInTime`


---

### VACode
#### Fields

##### `public alternateCode` → `String`


##### `public alternateCodingSystem` → `String`


##### `public alternateCodingSystemVersion` → `Double`


##### `public alternateDisplayText` → `String`


##### `public alternateReason` → `String`


##### `public conceptVuid` → `String`


##### `public designationVuid` → `String`


##### `public displayText` → `String`


##### `public valueSetVuid` → `String`


---

### Warnings
#### Constructors
##### `public Warnings()`
---
#### Fields

##### `public warning` → `List&lt;PathwaysError&gt;`


---

---
