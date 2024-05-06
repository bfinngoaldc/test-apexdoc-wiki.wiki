
Author:Jaren Yach
Created Date 05/04/2022
Purpose: Class is for mocking method calls in unit tests


**Implemented types**

[System.StubProvider](System.StubProvider)

## Constructors
### `public MockProvider()`
---
## Fields

### `private isSettingMockValue` → `Boolean`


### `private mockReturnValues` → `Map<String,Object>`


### `private serializedMethodCall` → `String`


---
## Methods
### `public Object createMock(Type typeToMock)`
### `private void startSettingMockValue()`
### `private void stopSettingMockValue()`
### `public MockProvider setMock()`
### `public void mockReturnValue(Object returnValue, Object mockReturnValue)`
### `public Object handleMethodCall(Object stubbedObject, String stubbedMethodName, Type returnType, List<Type> listOfParamTypes, List<String> listOfParamNames, List<Object> listOfArgs)`
### `private String serializeMethodCall(String stubbedMethodName, List<Object> listOfArgs)`
---
