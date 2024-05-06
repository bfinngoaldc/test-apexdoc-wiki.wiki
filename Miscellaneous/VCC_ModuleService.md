In this case a module is defined as an apex class that can be stubbed**.
At time of writing, the following apex elements cannot be mocked/stubbed:
     Static methods (including future methods)
     Private methods
     Properties (getters and setters)
     Triggers
     Inner classes
     System types
     Classes that implement the Batchable interface
     Classes that have only private constructors
**There are things that this service cannot detect (not without significan cpu overehead)
like private/static methods & getters/setters. Classes that contain those can still be
stubbed, but those particular pieces of code cannot be mocked to my knowledge.


**Author** Patrick Skamarak


**Since** 02/16/2023

## Fields

### `private BAD_CONSTRUCTION` → `String`

`TESTVISIBLE` 

### `private DOES_NOT_IMPLEMENT_MODULE_INTERFACE` → `String`

`TESTVISIBLE` 

### `private FAILED_INSTANTIATION` → `String`

`TESTVISIBLE` 

### `private MODULE_EXCEPTION_MESSAGE_TEMPLATE` → `String`


Exception Messages Start

### `private NO_INNER_CLASS_MODULE` → `String`

`TESTVISIBLE` 

### `private NO_SYSTEM_BATCHABLE_MODULE` → `String`

`TESTVISIBLE` 

### `private allowConstruction` → `Boolean`


### `private moduleCache` → `Map<Type,Object>`


Exception Messages End

---
## Methods
### `private static VCC_Stub stubModule(Type type)`

`TESTVISIBLE`
### `public static Object getModule(Type moduleType)`
### `public static Object getModule(Type moduleType, Boolean useCache)`
### `private static Object validateAndInstantiate(Type moduleType)`

`TESTVISIBLE`

Validates the given Type as a Module and creates a new instance of it.

### `public static void raiseException(String msg)`
---
## Classes
### Module

**Implemented types**

[ModuleInterface](ModuleInterface)

#### Constructors
##### `public Module()`
---

### ModuleServiceException

**Inheritance**

ModuleServiceException


---
## Interfaces
### ModuleInterface

