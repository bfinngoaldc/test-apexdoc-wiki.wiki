### `public VCC_Deserializer(System deserializationType)`
### `public VCC_Deserializer(String jsonString, System deserializationType)`
---
## Fields

### `private INTERFACE_EXCEPTION_MSG` → `String`


### `private PARAMETER_EXCEPTION_MSG` → `String`


---
## Properties

### `public deserializationType` → `System`


### `public jsonString` → `String`


### `public outcome` → `VCC_DeserializationOutcome`


---
## Methods
### `public VCC_DeserializationOutcome deserializeStrictInto(Object deserializationTarget)`
### `public VCC_DeserializationOutcome deserializeInto(Object deserializationTarget)`
### `public Object deserialize(Boolean useStrictDeserialization)`
### `private Object deserializeStrict()`
### `private Object deserializeUnstrict()`
### `private void parameterCheck()`
### `private void interfaceCheck(Object deserializationTarget)`
### `private Boolean isImplementingInterface(Object deserializationTarget)`
---
## Classes
### LockedException

**Inheritance**

LockedException


### MissingInterfaceException

**Inheritance**

MissingInterfaceException


### MissingParameterException

**Inheritance**

MissingParameterException


---
