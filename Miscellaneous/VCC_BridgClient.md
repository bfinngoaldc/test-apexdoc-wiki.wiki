
[VCC_BaseClient](./VCC_BaseClient.md)
 &gt; 
VCC_BridgClient

## Constructors
### `public VCC_BridgClient()`
### `public VCC_BridgClient(Id accountId)`
### `public VCC_BridgClient(Set<VCC_BaseClient.ClientOption> options)`
---
## Fields

### `public CLIENT_OPTIONS` → `Set<ClientOption>`

*Inherited*

### `private INVALID_REQUEST_MSG` → `String`


---
## Properties

### `public accountId` → `Id`


### `public appName` → `String`

*Inherited*

### `public callback` → `Callable`

*Inherited*

### `public serviceName` → `String`

*Inherited*

---
## Methods
### `protected override HTTPRequest createHttpRequest(String httpRequestMethod, Object requestBody)`

`TESTVISIBLE`
### `public VCC_BaseClient additionalSignersBase(VCC_BridgAdditionalSignersRQ rq)`
### `public VCC_BridgAdditionalSignersRS additionalSigners(VCC_BridgAdditionalSignersRQ rq)`
### `public VCC_BaseClient allergyBase(VCC_BridgAllergyRQ rq)`
### `public VCC_BridgAllergyRS allergy(VCC_BridgAllergyRQ rq)`
### `public VCC_BaseClient appointmentsBase(VCC_BridgAppointmentsRQ rq)`
### `public VCC_BridgAppointmentsRS appointments(VCC_BridgAppointmentsRQ rq)`
### `public VCC_BaseClient consultsBase(VCC_BridgConsultsRQ rq)`
### `public VCC_BridgConsultsRS consults(VCC_BridgConsultsRQ rq)`
### `public VCC_BaseClient flagsBase(VCC_BridgFlagsRQ rq)`
### `public VCC_BridgFlagsRS flags(VCC_BridgFlagsRQ rq)`
### `public VCC_BaseClient immunizationBase(VCC_BridgImmunizationRQ rq)`
### `public VCC_BridgImmunizationRS immunization(VCC_BridgImmunizationRQ rq)`
### `public VCC_BaseClient labsBase(VCC_BridgLabsRQ rq)`
### `public VCC_BridgLabsRS labs(VCC_BridgLabsRQ rq)`
### `public VCC_BaseClient medsBase(VCC_BridgMedsRQ rq)`
### `public VCC_BridgMedsRS meds(VCC_BridgMedsRQ rq)`
### `public VCC_BaseClient notesBase(VCC_BridgNotesRQ rq)`
### `public VCC_BridgNotesRS notes(VCC_BridgNotesRQ rq)`
### `public VCC_BaseClient ordersBase(VCC_BridgOrdersRQ rq)`
### `public VCC_BridgOrdersRS orders(VCC_BridgOrdersRQ rq)`
### `public VCC_BaseClient problemsBase(VCC_BridgProblemsRQ rq)`
### `public VCC_BridgProblemsRS problems(VCC_BridgProblemsRQ rq)`
### `public VCC_BaseClient radiologyExamsBase(VCC_BridgRadiologyExamsRQ rq)`
### `public VCC_BridgRadiologyExamsRS radiologyExams(VCC_BridgRadiologyExamsRQ rq)`
### `public VCC_BaseClient visitsBase(VCC_BridgVisitsRQ rq)`
### `public VCC_BridgVisitsRS visits(VCC_BridgVisitsRQ rq)`
### `public VCC_BaseClient vitalsBase(VCC_BridgVitalsRQ rq)`
### `public VCC_BridgVitalsRS vitals(VCC_BridgVitalsRQ rq)`
### `protected void setAppName(String appName)`

*Inherited*

### `protected void setServiceName(String serviceName)`

*Inherited*

### `protected BaseResponse send(HttpRequest req)`

*Inherited*

### `protected void handleStatusCode(BaseResponse baseResponse)`

*Inherited*

---
## Classes
### BridgClientException

**Inheritance**

BridgClientException


### InvalidRequestException

**Inheritance**

InvalidRequestException


---
