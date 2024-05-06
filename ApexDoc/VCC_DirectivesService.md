### `private privateInstance` → `VCC_DirectivesService`

`TESTVISIBLE` 

---
## Properties

### `public instance` → `VCC_DirectivesService`


---
## Methods
### `private static VCC_Stub stub()`

`TESTVISIBLE`
### `public List<Site> getDirectives(VCC_BridgNotesRQ bridgNotesRq)`
### `private List<Site> getDirectives(VCC_BridgNotesRQ bridgNotesRq, VCC_BridgClient bridgClient)`

`TESTVISIBLE`
### `public Boolean isDirective(VCC_BridgNotesRS documentItem)`
---
## Classes
### DirectivesServiceException

**Inheritance**

DirectivesServiceException


### Site

A somewhat 'flattened' version of VCC_BridgNotesRS.DocumentSite that
includes a method to add directives, and a couple properties to
determine if there are more notes at the particular 'DocumentSite'
Dev Note (Patrick S.):
I found that, at least in QA environments, its possible to see notes
for more than one site (ex. Notes from 982 and 541) under the
same DocumentSite object. API team says it may be because 982 is a test
site that was cloned from 541.
tl;dr It's a little confusing to call this a 'site'. It might be more accurate
to refer to it as a 'system'. That's why I included domain and systemId properties.

#### Constructors
##### `public Site()`
---
#### Fields

##### `public domain` → `String`


##### `public errors` → `List&lt;VCC_BridgRSCommon.FpdsError&gt;`


##### `public facilityIdToDirectivesMap` → `Map&lt;VCC_FacilityService.FacilityId,List&lt;VCC_BridgNotesRS.DocumentItem&gt;&gt;`


##### `public facilityNumberSet` → `Set&lt;String&gt;`


##### `public isMaxRecordsError` → `Boolean`


##### `public maxRequested` → `Long`


##### `public minDate` → `Datetime`


##### `public systemId` → `String`


##### `public totalItems` → `Long`


---
#### Properties

##### `public hasMore` → `Boolean`


---
#### Methods
##### `public void addDirective(VCC_FacilityService facilityId, VCC_BridgNotesRS directive)`
---

---
