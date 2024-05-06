
VCC Appoint Modal.


**Inheritance**

[VCC_WrapperWithKeyword](../Miscellaneous/VCC_WrapperWithKeyword.md)
 &gt; 
VCC_AppointmentModal


**Author** Kumar Balan


**Group** API - Bridg - Appointments

## Fields

### `public appointmentsData` → `AppointmentsData`

`AURAENABLED` 

---
## Methods
### `public virtual Map<String,String> getKeywordTranslationMap()`

*Inherited*

---
## Classes
### Appointment
#### Fields

##### `public appointmentDateTime` → `AppointmentDateTime`

`AURAENABLED` 

##### `public appointmentStatus` → `AppointmentStatus`

`AURAENABLED` 

##### `public division` → `String`

`AURAENABLED` 

##### `public location` → `Location`

`AURAENABLED` 

##### `public other` → `String`

`AURAENABLED` 

##### `public providers` → `Providers`

`AURAENABLED` 

##### `public recordIdentifier` → `RecordIdentifier`

`AURAENABLED` 

##### `public service` → `String`

`AURAENABLED` 

---

### AppointmentDateTime
#### Properties

##### `public appointmentDateTime` → `DateTime`

`AURAENABLED` 

##### `public appointmentDateTimeStr` → `String`

`AURAENABLED` 

##### `public literal` → `Long`

`AURAENABLED` 

---

### AppointmentStatus
#### Fields

##### `public displayText` → `string`

`AURAENABLED` 

---

### Appointments
#### Fields

##### `public appointment` → `List&lt;Appointment&gt;`

`AURAENABLED` 

---

### AppointmentsData
#### Fields

##### `public patients` → `Patients`

`AURAENABLED` 

---

### Identifier
#### Fields

##### `public name` → `string`

`AURAENABLED` 

---

### Institution
#### Fields

##### `public identifier` → `Identifier`

`AURAENABLED` 

##### `public officialVAName` → `string`

`AURAENABLED` 

---

### Location
#### Fields

##### `public identifier` → `Identifier`

`AURAENABLED` 

##### `public institution` → `Institution`

`AURAENABLED` 

---

### Patient
#### Fields

##### `public appointments` → `Appointments`

`AURAENABLED` 

---

### Patients
#### Fields

##### `public patient` → `List&lt;Patient&gt;`

`AURAENABLED` 

---

### Provider
#### Fields

##### `public displayName` → `string`

`AURAENABLED` 

##### `public nameTitle` → `string`

`AURAENABLED` 

---

### Providers
#### Fields

##### `public provider` → `List&lt;Provider&gt;`

`AURAENABLED` 

---

### RecordIdentifier
#### Fields

##### `public identity` → `string`

`AURAENABLED` 

---

---
