
A configurable class/sObject instance stub that utilizes the Salesforce Stub API to return values from a method or
throw a specific exception.
Because the Stub API requires one method to handle all invocations and the Reflection API does not provide a means of
invoking methods by name, it is not possible to stub out individual methods.
A stub will throw a NoReturnValueException from all non-void methods not configured explicitly to avoid unexpected
NullPointerExceptions.


**Implemented types**

[StubProvider](StubProvider)

## Constructors
### `public VCC_DAS_Stub(Type typeToMock)`

Constructor.

#### Parameters

|Param|Description|
|---|---|
|`typeToMock`|The class/SObject type that will be mocked by this stub|

---
## Fields

### `public MOCK_EXCEPTION` → `MockException`


---
## Properties

### `public exceptions` → `Map<String,Exception>`


### `public instance` → `Object`


### `public invokedMethods` → `Set<String>`


### `public returnValues` → `Map<String,Object>`


### `public type` → `Type`


---
## Methods
### `public Object handleMethodCall(Object stubbedObject, String stubbedMethodName, Type returnType, List<Type> listOfParamTypes, List<String> listOfParamNames, List<Object> listOfArgs)`

Handles a stubbed method call, per the StubProvider interface, by throwing an exception or returning a value, depending on what was configured for the method. If both a return value and exception have been set, the exception takes precedence.

#### Parameters

|Param|Description|
|---|---|
|`stubbedObject`|The stubbed object on which a method was invoked|
|`stubbedMethodName`|The name of the method that was invoked|
|`returnType`|The return type of the method that was invoked|
|`listOfParamTypes`|An ordered list of parameter types on the method that was invoked|
|`listOfParamNames`|An ordered list of parameter names on the method that was invoked|
|`listOfArgs`|An ordered list of arguments passed to the method|

### `public void setReturnValue(String methodName, Object returnValue)`

Sets the value to be returned from a specific stubbed method.

#### Parameters

|Param|Description|
|---|---|
|`methodName`|The name of a method|
|`returnValue`|The value to return from the specified method when invoked|

### `public void setException(String methodName)`

Configures a specified method to throw the default mock exception.

#### Parameters

|Param|Description|
|---|---|
|`methodName`|The name of a method|

### `public void setException(String methodName, Exception exceptionToThrow)`

Sets the exception to be thrown from a specific stubbed method.

#### Parameters

|Param|Description|
|---|---|
|`methodName`|The name of a method|
|`exceptionToThrow`|The exception to be thrown from the specified method when invoked|

### `public void assertInvoked(String methodName)`

Asserts that a method with the given name has been invoked.

#### Parameters

|Param|Description|
|---|---|
|`methodName`|The name of the method in question|

### `public void assertNotInvoked(String methodName)`

Asserts that a method with the given name has not been invoked.

#### Parameters

|Param|Description|
|---|---|
|`methodName`|The name of the method in question|

---
## Classes
### MethodInvokedException

**Inheritance**

MethodInvokedException


### MethodNotInvokedException

**Inheritance**

MethodNotInvokedException


### MockException

**Inheritance**

MockException


### NoReturnValueException

**Inheritance**

NoReturnValueException


---
