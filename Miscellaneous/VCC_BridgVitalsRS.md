
VCC_BridgVitalsRS

## Constructors
### `public VCC_BridgVitalsRS()`
### `public VCC_BridgVitalsRS(VCC_BaseClient baseResponse)`
---
## Fields

### `public sites` → `List<VitalsSite>`


---
## Classes
### VitalsEntered
#### Fields

##### `public value` → `String`


---

### VitalsFacility
#### Fields

##### `public code` → `String`


##### `public name` → `String`


---

### VitalsLocation
#### Fields

##### `public code` → `String`


##### `public name` → `String`


---

### VitalsMeasurement
#### Constructors
##### `public VitalsMeasurement()`
---
#### Fields

##### `public bmi` → `String`


##### `public high` → `String`


##### `public id` → `String`


##### `public low` → `String`


##### `public metricUnits` → `String`


##### `public metricValue` → `String`


##### `public name` → `String`


##### `public qualifiers` → `VitalsQualifiers`


##### `public units` → `String`


##### `public value` → `String`


##### `public vuid` → `String`


---

### VitalsMeasurements
#### Constructors
##### `public VitalsMeasurements()`
---
#### Fields

##### `public measurement` → `List&lt;VitalsMeasurement&gt;`


---

### VitalsQualifier
#### Fields

##### `public name` → `String`


##### `public vuid` → `String`


---

### VitalsQualifiers
#### Constructors
##### `public VitalsQualifiers()`
---
#### Fields

##### `public qualifier` → `List&lt;VitalsQualifier&gt;`


---

### VitalsRemoved
#### Fields

##### `public value` → `String`


---

### VitalsResults
#### Constructors
##### `public VitalsResults()`
---
#### Fields

##### `public timeZone` → `String`


##### `public version` → `String`


##### `public vitals` → `VitalsVitals`


---

### VitalsSite
#### Constructors
##### `public VitalsSite()`
---
#### Fields

##### `public errorSection` → `VCC_BridgRSCommon`


##### `public isMaxRecordsError` → `Boolean`


##### `public results` → `VitalsResults`


---

### VitalsTaken
#### Fields

##### `public value` → `String`


---

### VitalsVital
#### Constructors
##### `public VitalsVital()`
---
#### Fields

##### `public entered` → `VitalsEntered`


##### `public facility` → `VitalsFacility`


##### `public location` → `VitalsLocation`


##### `public measurements` → `VitalsMeasurements`


##### `public removed` → `List&lt;VitalsRemoved&gt;`


##### `public taken` → `VitalsTaken`


---

### VitalsVitals
#### Constructors
##### `public VitalsVitals()`
---
#### Fields

##### `public total` → `String`


##### `public vital` → `List&lt;VitalsVital&gt;`


---

---
