---
## Properties

### `public taggedVitalSignSetArrays` → `TaggedVitalSignSetArrays`


---
## Methods
### `public static vitalsSearchJSONWrapper parse(String json)`
### `public static void consumeObject(System parser)`
### `private static List<VitalSignSetTO> arrayOfVitalSignSetTO(System p)`
### `private static List<VitalSignTO> arrayOfVitalSignTO(System p)`
### `private static List<TaggedVitalSignSetArray> arrayOfTaggedVitalSignSetArray(System p)`
---
## Classes
### Arrays
#### Constructors
##### `public Arrays(JSONParser parser)`
---
#### Properties

##### `public taggedVitalSignSetArray` → `List&lt;TaggedVitalSignSetArray&gt;`


---

### Facility
#### Constructors
##### `public Facility(JSONParser parser)`
---
#### Properties

##### `public tag` → `String`


##### `public text` → `String`


---

### TaggedVitalSignSetArray
#### Constructors
##### `public TaggedVitalSignSetArray(JSONParser parser)`
---
#### Properties

##### `public count` → `Integer`


##### `public tag` → `String`


##### `public vitals` → `Vitals_Z`


---

### TaggedVitalSignSetArrays
#### Constructors
##### `public TaggedVitalSignSetArrays(JSONParser parser)`
---
#### Properties

##### `public arrays` → `Arrays`


##### `public count` → `Integer`


---

### Type
#### Constructors
##### `public Type(JSONParser parser)`
---
#### Properties

##### `public category` → `String`


##### `public name` → `String`


---

### VitalSignSetTO
#### Constructors
##### `public VitalSignSetTO(JSONParser parser)`
---
#### Properties

##### `public facility` → `Facility`


##### `public qualifiers` → `String`


##### `public timestamp` → `String`


##### `public units` → `String`


##### `public vitals` → `Vitals`


---

### VitalSignTO
#### Constructors
##### `public VitalSignTO(JSONParser parser)`
---
#### Properties

##### `public qualifiers` → `String`


##### `public type` → `Type`


##### `public units` → `String`


##### `public value1` → `String`


---

### Vitals
#### Constructors
##### `public Vitals(JSONParser parser)`
---
#### Properties

##### `public vitalSignTO` → `List&lt;VitalSignTO&gt;`


---

### Vitals_Z
#### Constructors
##### `public Vitals_Z(JSONParser parser)`
---
#### Properties

##### `public vitalSignSetTO` → `List&lt;VitalSignSetTO&gt;`


---

---
