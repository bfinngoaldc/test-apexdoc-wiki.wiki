
VCC_BridgAdditionalSignersRS

## Constructors
### `public VCC_BridgAdditionalSignersRS()`
### `public VCC_BridgAdditionalSignersRS(VCC_BaseClient baseResponse)`
---
## Properties

### `public additionalSignersStatus` → `AdditionalSignersStatus`


---
## Classes
### ASErrors
#### Fields

##### `public displayMessage` → `String`


##### `public errorCode` → `String`


##### `public errorID` → `string`


##### `public exceptionMessage` → `String`


##### `public exception_s` → `String`


---

### AdditionalSigner
#### Constructors
##### `public AdditionalSigner()`
---
#### Fields

##### `public cosignatureNeeded` → `String`


##### `public expectedSigner` → `VCC_BridgRSCommon`


##### `public signatureDate` → `VCC_BridgRSCommon`


##### `public signedBySurrogate` → `String`


##### `public signer` → `ManagedPractitionerParticipationLite`


---

### AdditionalSigners
#### Constructors
##### `public AdditionalSigners()`
---
#### Fields

##### `public additionalSigner` → `List&lt;AdditionalSigner&gt;`


---

### AdditionalSignersStatus
#### Fields

##### `public errorSection` → `ErrorSection`


##### `public patient` → `Patient`


---

### ClinicalDocumentSigner
#### Constructors
##### `public ClinicalDocumentSigner()`
---
#### Fields

##### `public additionalSigners` → `AdditionalSigners`


##### `public documentNumber` → `string`


##### `public error` → `string`


---

### ClinicalDocumentSigners
#### Constructors
##### `public ClinicalDocumentSigners()`
---
#### Fields

##### `public clinicalDocumentSigner` → `List&lt;ClinicalDocumentSigner&gt;`


---

### ErrorSection
#### Fields

##### `public errors` → `Errors`


##### `public fatalErrors` → `FatalErrors`


##### `public warnings` → `Warnings`


---

### Errors
#### Constructors
##### `public Errors()`
---
#### Fields

##### `public error` → `List&lt;ASErrors&gt;`


---

### FatalErrors
#### Constructors
##### `public FatalErrors()`
---
#### Fields

##### `public fatalError` → `List&lt;ASErrors&gt;`


---

### IncludedIdentifierType
#### Fields

##### `public requestedIncludedIdentifier` → `VCC_BridgRSCommon`


---

### ManagedPractitionerParticipationLite
#### Constructors
##### `public ManagedPractitionerParticipationLite()`
---
#### Fields

##### `public participationDate` → `VCC_BridgRSCommon`


##### `public participationType` → `String`


##### `public practitioner` → `VCC_BridgRSCommon`


##### `public signatureBlockName` → `String`


##### `public signatureBlockTitle` → `String`


##### `public signatureMode` → `VCC_BridgRSCommon`


---

### Patient
#### Fields

##### `public clinicalDocumentSigners` → `ClinicalDocumentSigners`


##### `public requestedIncludedIdentifiers` → `IncludedIdentifierType`


##### `public requestedNationalId` → `String`


##### `public requestedResolvedIdentifiers` → `ResolvedIdentifierType`


##### `public resultantIdentifiers` → `ResultantIdentifierType`


---

### ResolvedIdentifierType
#### Fields

##### `public requestedResolvedIdentifier` → `VCC_BridgRSCommon`


---

### ResultantIdentifierType
#### Fields

##### `public resultantIdentifier` → `VCC_BridgRSCommon`


---

### Warnings
#### Constructors
##### `public Warnings()`
---
#### Fields

##### `public warning` → `List&lt;ASErrors&gt;`


---

---
