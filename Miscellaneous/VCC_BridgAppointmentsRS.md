
VCC_BridgAppointmentsRS

## Constructors
### `public VCC_BridgAppointmentsRS()`
### `public VCC_BridgAppointmentsRS(VCC_BaseClient baseResponse)`
---
## Fields

### `public appointmentsData` → `AppointmentsData`


### `public isMaxRecordsError` → `Boolean`


---
## Classes
### Appointment
#### Constructors
##### `public Appointment()`
---
#### Fields

##### `public allowDirectPatientScheduling` → `String`


##### `public appointmentDateTime` → `VCC_BridgRSCommon`


##### `public appointmentStatus` → `VCC_BridgRSCommon`


##### `public appointmentType` → `VCC_BridgRSCommon`


##### `public clinicMeetsAtThisFacility` → `String`


##### `public displayClinicApptToPatient` → `String`


##### `public division` → `String`


##### `public ekgDateTime` → `VCC_BridgRSCommon`


##### `public labDateTime` → `VCC_BridgRSCommon`


##### `public location` → `VCC_BridgRSCommon`


##### `public locationPatientFriendlyName` → `String`


##### `public other` → `String`


##### `public patient` → `VCC_BridgRSCommon`


##### `public providers` → `VCC_BridgRSCommon`


##### `public recordIdentifier` → `VCC_BridgRSCommon`


##### `public recordSource` → `VCC_BridgRSCommon`


##### `public recordUpdateTime` → `VCC_BridgRSCommon`


##### `public recordVersion` → `Integer`


##### `public service` → `String`


##### `public status` → `VCC_BridgRSCommon`


##### `public telephoneExtension` → `String`


##### `public xrayDateTime` → `VCC_BridgRSCommon`


---

### Appointments
#### Constructors
##### `public Appointments()`
---
#### Fields

##### `public appointment` → `List&lt;Appointment&gt;`


---

### AppointmentsData
#### Constructors
##### `public AppointmentsData()`
---
#### Fields

##### `public errorSection` → `VCC_BridgRSCommon`


##### `public patients` → `Patients`


##### `public requestId` → `String`


##### `public templateId` → `String`


---

### AppointmentsDataPatient
#### Constructors
##### `public AppointmentsDataPatient()`
---
#### Fields

##### `public appointments` → `Appointments`


##### `public requestedExcludedIdentifiers` → `VCC_BridgRSCommon`


##### `public requestedNationalId` → `String`


##### `public requestedResolvedIdentifiers` → `VCC_BridgRSCommon`


##### `public resultantIdentifiers` → `VCC_BridgRSCommon`


---

### Patients
#### Constructors
##### `public Patients()`
---
#### Fields

##### `private patient` → `List&lt;AppointmentsDataPatient&gt;`


---

---
